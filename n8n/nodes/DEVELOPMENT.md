# Developer notes for n8n-nodes-anymoment

This file is for people changing the node package. It is not part of the npm tarball (`files` includes only `dist`). End users should start with the README.

## Credentials

The **AnyMoment API** credential sends the key as `Authorization: Bearer`. The credential test is `GET /calendars?limit=1` and needs `calendars:read`. Rule operations need `events:read` and `events:write`. The trigger also needs `webhooks:manage`.

A key limited to one calendar can list calendars and manage that calendar's subscriptions. It cannot call `GET /events`. On the Rule resource, use **By ID** for that kind of key.

API keys cannot create calendars (`POST /calendars` is not allowed for an API key).

## Trigger lifecycle

On activate, `webhookMethods` checks for an existing subscription on the same URL that already includes `occurrence.due`. If none exists it creates one. On deactivate it deletes that subscription. The rule itself stays, so the next activate updates it instead of leaving a duplicate. If that rule was deleted in AnyMoment, the next activate creates it again. A 409 from linking a rule that is already on the calendar is treated as success. If creating the subscription fails after this activation created the rule, that new rule is deleted.

**Create From Fields** posts a monthly rule with:

- Schedule type: last business day, nth business day, day of month, or day of week.
- Interval, start time, time zone, all-day flag.
- Roll: none, forward, backward, nearest, or skip.
- Business calendar: country, subdivision, weekend days (Monday is 0), extra closure dates, extra workdays.

The trigger then links the rule to the calendar (`POST /calendars/{id}/events/{id}`) and subscribes that calendar to `occurrence.due`.

**Existing Rule** only creates the subscription and the calendar link.

## Signatures and payload

The node checks `X-AnyMoment-Signature` against the raw request body. A bad signature answers 401 and does not start the workflow. The default clock window is 300 seconds. Set it to 0 to check the signature and ignore the clock.

The signed message is `timestamp + "." + raw body`. The body is compact JSON with sorted keys, UTF-8. Re-encoding the JSON will not match. The headers are `X-AnyMoment-Signature`, `X-AnyMoment-Timestamp`, and `X-AnyMoment-Delivery`. The delivery id is not part of the signature.

If you leave the credential secret empty, AnyMoment may generate one on subscription create. That generated secret is stored in the workflow's static data, not in the workflow export. A secret you supply is stored by the service and is not returned on later list or get calls.

The version 1 `occurrence.due` body fields, in signed key order, are `calendar_id`, `change_type`, `event`, `event_id`, `occurrence_time`, and `version`. `event` is `description`, `id`, `is_active`, `location`, `name`, `timezone`. `occurrence_time` is UTC for `occurrence.due` and null for the other types. `version` is 1. The trigger spreads that body and adds `deliveryId` and `signatureValid`.

`event_types` on a subscription is an open array of strings. The values the API sends are `event.created`, `event.updated`, `event.deleted`, and `occurrence.due`. The trigger subscribes to `occurrence.due` only.

`recurrence` is an integer enum `0` to `7` with no labels. Monthly rules in this node send `2`. The value `7` has no label in the recurrence guide.

There is no preview endpoint for a structured rule that has not been saved. **Preview Next Dates** reads saved instances from now across the look-ahead window and keeps the first N dates.

The API source caps `occurrence_offset_seconds` at plus or minus 7 days and secrets at 16 to 256 characters. The node sends the values through and does not invent those limits as validation.

`occurrence.due` is queued for about the next 48 hours and sent at the occurrence start plus the offset. A monthly rule may show nothing until that window. A 4xx other than 408 or 429 is treated as permanent. Other failures retry, up to 8 attempts.

Production requires `x-auth-token` unless `Authorization: Bearer` carries an API key (the credential uses Bearer).

## Publishing

The package is published from `.github/workflows/n8n-node-publish.yml`. In GitHub Actions, `n8n-node prerelease` (the `prepublishOnly` hook) requires `RELEASE_MODE=true`. Do not remove `prepublishOnly` from `package.json`.
