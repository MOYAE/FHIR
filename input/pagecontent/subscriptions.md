## Subscriptions

How a partner system is told that something changed in Moyae, without polling for it.

Moyae implements the core FHIR R4 [`Subscription`](https://hl7.org/fhir/R4/subscription.html) resource with a `rest-hook` channel. It does not use R5 topics or the Subscriptions Backport guide. One Moyae extension on `Subscription.channel` lets the subscriber say which measurements it wants delivered with a finished visit, so a single notification is enough to show a result.

This page has three parts and keeps them apart:

* [Getting connected](#connect) is how a partner backend gets a token and makes its first calls.
* [What the API does today](#today) is what a subscription does on the sandbox now.
* [The connectathon profile](#connectathon) is a **draft** agreed with partners for the January 2027 FHIR connectathon. It is not implemented yet and may still change.

### The flow
{: #flow }

<img src="subscription-flow.svg" alt="Sequence diagram of the subscription flow, steps 1 to 12 as listed in the table below" style="max-width:100%"/>

| Step | Who | What happens |
|---|---|---|
| 1 | Subscriber to Moyae | The subscriber's backend service gets a token with SMART Backend Services and creates a `Subscription` for finished Encounters (created or updated). |
| 2 | Moyae | Front desk stores the Patient and the Appointment in the EMR. |
| 3 | Subscriber to Moyae | The subscriber periodically searches today's Appointments with the Patient included: `GET /fhir/Appointment?date=<today>&_include=Appointment:patient`. |
| 4 | Subscriber | Matches the Patient against its own FHIR server (`Patient/$match`) and creates the record if there is none. |
| 5 | Viewer | Retrieves and displays the Patient. |
| 6 | Moyae | During the exam, refraction and visual acuity are stored. |
| 7 | Moyae | The Encounter for the visit is created and later finished. |
| 8 | Moyae to subscriber | Moyae POSTs a notification Bundle to the subscription endpoint. |
| 9 | Subscriber | Matches the Patient again if it is not known yet. |
| 10 | Subscriber | Validates the Bundle against the requested profiles. |
| 11 | Subscriber | POSTs the transaction Bundle to its own FHIR server. |
| 12 | Viewer | Retrieves and displays the measurements. |

Steps 3 to 5 are plain search and work without any subscription. They give the subscriber the day's patients before any result exists. Steps 8 to 12 are the subscription.

### Getting connected
{: #connect }

Access is by invitation. Moyae registers the partner's system app once, with its scopes and the practice it may read, and sends a one-time link. Whoever opens the link first sees the `client_id` and `client_secret` once; if the secret is lost, Moyae rotates it and the old one stops working. Everything after that is done by the partner's backend, with nobody at Moyae involved.

| | Sandbox |
|---|---|
| FHIR base (R4) | `https://api.moyae-dev.com/fhir` |
| Token endpoint | `https://api.moyae-dev.com/fhir/token` |
| Discovery | `https://api.moyae-dev.com/fhir/.well-known/smart-configuration` |
| CapabilityStatement | `https://api.moyae-dev.com/fhir/metadata` |

**1. Get a token.** `client_credentials`, with the secret as HTTP Basic or as `client_secret` in the form body. The token is a Bearer token valid for 24 hours; reuse it until shortly before it expires.

```
curl -X POST https://api.moyae-dev.com/fhir/token \
  -u "$CLIENT_ID:$CLIENT_SECRET" \
  -d grant_type=client_credentials
```

```json
{ "access_token": "...", "token_type": "Bearer", "expires_in": 86400, "scope": "system/Patient.read system/Encounter.read ..." }
```

**2. Read.** Any search the app's scopes allow. A type outside them answers `403` with an `OperationOutcome`.

```
curl -H "Authorization: Bearer $TOKEN" \
  "https://api.moyae-dev.com/fhir/Appointment?date=2026-12-07"
```

**3. Subscribe.** `POST /fhir/Subscription` with the same token, as shown in the next section. The subscription is active as soon as the call returns `201`.

**What a receiver should do.**

* Check `X-Subscription-Secret` on every call and reject anything else.
* Answer `2xx` within a couple of seconds and do the work afterwards. A slow answer is retried and arrives twice.
* Be idempotent: key on resource id and `meta.versionId`. The same version can arrive more than once.
* Filter on `status` itself; see the limits below.
* After any downtime, catch up with a search, and read the subscription back to check it is still `active`.

### What the API does today
{: #today }

**Who may subscribe.** System apps only: a SMART Backend Services client (`client_credentials`) holding `system/Subscription.write` plus a read scope for the resource type in the criteria. A subscription belongs to the app that created it and covers one practice.

**Create.** `POST /fhir/Subscription`

```json
{
  "resourceType": "Subscription",
  "status": "requested",
  "reason": "Get notified of appointments",
  "criteria": "Appointment",
  "channel": {
    "type": "rest-hook",
    "endpoint": "https://partner.example/moyae-hooks/123",
    "payload": "application/fhir+json",
    "header": ["X-Subscription-Secret: <your secret>"]
  }
}
```

* `channel.type` must be `rest-hook` and `channel.endpoint` must be `https`.
* `criteria` must start with a resource type the app can read.
* If no `X-Subscription-Secret` header is supplied, Moyae creates one and returns it once, in the `channel.header` of the created resource.
* `GET /fhir/Subscription`, `GET /fhir/Subscription/{id}` and `DELETE /fhir/Subscription/{id}` manage the app's own subscriptions.

**Notification.** On every create or update of a resource of the subscribed type in that practice, Moyae POSTs the current version of that one resource to the endpoint:

```
POST <endpoint>
Content-Type: application/fhir+json
X-Subscription-Id: <Subscription.id>
X-Subscription-Secret: <secret>

{ "resourceType": "Appointment", "id": "...", ... }
```

**Limits to plan for today.**

* Only the resource type in `criteria` is applied. Search parameters after the `?` are stored but not evaluated, so the receiver gets every write of that type and filters for itself.
* The body is the single resource, not a Bundle.
* There is no delete notification. A resource removed in the EMR arrives as an update with `status` `entered-in-error`; treat that as a delete.
* The body is the resource as it is at delivery time, not as it was at the change. A retry, or a delivery that waited, carries the latest version, so intermediate versions can be skipped.
* Only `X-Subscription-Secret` is kept from `channel.header`. Other headers are not replayed.
* Any type the app can read is accepted in `criteria` today. That is being narrowed to the two events in [What you will be able to subscribe to](#events); a subscription to results such as `Observation` will be refused. Build on those two events.

**Delivery.** At least once, so receivers must be idempotent (key on resource id and `meta.versionId`). Any 2xx answer within 15 seconds is success. A failed delivery is retried up to 8 times with exponential backoff starting at 5 seconds. After 20 failed deliveries in a row the subscription moves to `status = error` with the last failure in `Subscription.error`; delete it, create a new one and catch up with a search. Retries count towards the 20, so an endpoint that is down while a clinic is busy can reach it within minutes.

### Catching up after a missed notification
{: #reconcile }

A notification is a prompt, not the record. A receiver cannot notice one that never arrived, so treat the search as the source of truth and run it on a schedule (for example every 15 minutes, and once at the end of the day) as well as after any outage.

```
GET /fhir/Encounter?status=finished&_lastUpdated=ge2026-12-06T00:00:00Z&_sort=-_lastUpdated
Authorization: Bearer <token>
```

* `_lastUpdated` finds both new and amended encounters since the last successful check. Keep the time of that check and ask from there.
* `date` searches by the encounter's period. An encounter with no end to its period matches every later date, so `date=<today>` can return old encounters; prefer `_lastUpdated`.
* Results are paged. Follow the `next` link until there is none. `Bundle.total` is not returned.
* The status code is R4 `finished`. A search for `completed` answers `200` with no entries, not an error.
* Each result is the encounter as stored. Read its measurements with `Observation?encounter=<id>`.

### What you will be able to subscribe to
{: #events }

Not shipped yet; this is the design the connectathon work is being built to.

A subscription is for a clinic event that happens about once per patient per visit, not for every save of a resource. Results are saved many times while a visit is in progress, so a subscription to `Observation` (or conditions, medications, documents) would deliver half-finished values by the hundred. Those types stay readable by search.

| `criteria` | Fires | Notification |
|---|---|---|
| `Appointment?status=arrived` | Once, when the patient is checked in. | A Bundle with the Appointment and its Patient. |
| `Encounter?status=finished` | Once, when the visit is signed, and again only if a result in it is amended. | A Bundle with the Patient, the Encounter and the requested measurements, as described in the next section. |

Anything else in `criteria` will be answered with `400` and an `OperationOutcome` that names the two supported events. A requested guide, or a `select-profile-by-code` value, that Moyae does not know will be refused the same way, so a typing mistake shows up when subscribing and not as silence afterwards.

### The connectathon profile (draft)
{: #connectathon }

Target: January 2027 FHIR connectathon, with Moyae as the server. Everything in this section is the agreed design, not shipped behaviour.

The subscriber creates one subscription for finished visits and names the implementation guide it wants the measurements in. The day's patients and appointments are read by search (steps 3 to 5 of the flow), not by subscription.

```json
{
  "resourceType": "Subscription",
  "status": "requested",
  "reason": "Get notified of finalized encounters",
  "criteria": "Encounter?status=finished",
  "extension": [
    {
      "url": "<extension defined by the requested guide>",
      "valueCanonical": "<ImplementationGuide canonical>|<version>"
    }
  ],
  "channel": {
    "type": "rest-hook",
    "endpoint": "https://partner.example/moyae-hooks/123",
    "payload": "application/fhir+json",
    "header": ["Authorization: Bearer <token>"],
    "extension": [
      {
        "url": "https://moyae.com/fhir/StructureDefinition/select-profile-by-code",
        "valueString": "Observation?code=http://snomed.info/sct|251794006"
      },
      {
        "url": "https://moyae.com/fhir/StructureDefinition/select-profile-by-code",
        "valueString": "Observation?code=http://snomed.info/sct|363983007"
      },
      {
        "url": "https://moyae.com/fhir/StructureDefinition/select-profile-by-code",
        "valueString": "Observation?code=http://snomed.info/sct|41633001"
      }
    ]
  }
}
```

**What each part asks for.**

| Element | Meaning |
|---|---|
| `criteria` | The trigger. Unlike today, the status is applied: only a finished Encounter fires a notification. |
| `Subscription.extension` (requested guide) | A canonical reference to the implementation guide whose shapes the subscriber wants. Moyae converts its stored measurements to that guide's profiles before sending. The extension is defined by the requested guide, not by Moyae. A guide Moyae has not loaded is refused when the subscription is created. |
| [`select-profile-by-code`](StructureDefinition-select-profile-by-code.html) | Repeatable. A search string on `Observation.code`. The code picks the profile of the requested guide that introduces it. In the example: refraction (`251794006`), visual acuity (`363983007`) and intraocular pressure (`41633001`). With none, every profile of the guide that Moyae can fill is sent. |
| `channel.header` | Every header is stored and sent with each notification, so the subscriber can protect its endpoint with its own `Authorization` value. |

**Notification.** One `POST` to the endpoint whose body is a `Bundle` of type `transaction`, so the receiver can validate it and forward it to its own FHIR server unchanged. It contains:

1. the finished Encounter,
2. its Patient,
3. the measurements recorded in that Encounter that match a `select-profile-by-code`, as Observations in the shape of the requested guide.

Every entry is a `PUT` by id, so a repeated delivery overwrites and does not duplicate. A measurement recorded for both eyes in one exam entry becomes one Observation per eye. A measurement that cannot meet the requested profile is left out and is not sent in another shape. When a finished Encounter is saved again with nothing changed, nothing is sent; when a measurement is amended, the Bundle is sent again.

**Open points.** These are not settled and will be decided before the connectathon:

* Whether the Patient belongs in the Bundle or the subscriber prefers the Observations alone.
* How to say that one eye was not measured, where the requested guide requires a value.
* Which endpoint origins a system app may register.

Feedback on this draft: [partnerships@moyae.com](mailto:partnerships@moyae.com).
