# n8n-nodes-anymoment

These n8n nodes connect a self-hosted n8n workflow to [AnyMoment](https://anymoment.sineways.tech/?ref=n8n-node), so a schedule you already think of in ordinary language, such as the last working day of each month, can start a workflow on that day. They are for people who run n8n and want a reminder, a report, or another job to run when that moment arrives, without writing a cron expression that cannot pick a business day.

## What you need

- An [AnyMoment](https://anymoment.sineways.tech/?ref=n8n-node) account, and at least one calendar in the app. An API key cannot create calendars, so create the calendar in AnyMoment first.
- An API key from AnyMoment Settings. For the trigger and the usual rule actions, the key needs **See events**, **Create and edit events**, **See calendars**, and **Receive updates**.
- A self-hosted n8n instance. Installing this package from Settings is limited to Owner and Admin users, as n8n documents for GUI installation of community nodes. This package is published on npm. It is not listed as a verified community node yet, so the n8n Cloud "More from the community" install path may not apply.
- There is a free 30-day trial. Outgoing webhooks need Pro after the trial. The trigger node shows this notice as well.

## Quick start

### In AnyMoment: calendar and API key

1. Sign in at [AnyMoment](https://anymoment.sineways.tech/?ref=n8n-node).
2. If you do not already have a calendar, open **My calendars** in the sidebar, click the plus button (it is labeled **Create calendar**), fill in **Name** in the **New Calendar** dialog, and click **Create Calendar**.
3. Open your account menu by clicking your avatar or the account row in the sidebar, then click **Settings**.
4. Open the **Account & plan** section. Under **API keys**, click **New key**.
5. Give the key a name you will recognize, such as `n8n`. None of the three access presets includes both event editing and webhook updates, so click **Choose permissions individually** and turn on **See events**, **Create and edit events**, **See calendars**, and **Receive updates**. Choose **All calendars** or **Choose calendars**, set **Expiry** if you want one, then click **Create key**.
6. On **Copy this key now**, copy the key and store it somewhere safe. The full key is shown only once. It is sent later as `Authorization: Bearer`. Then click **I've saved this key**. If you lose it, use **Replace** on that key to get a new one.

### In n8n: install, credentials, trigger, and a test action

7. In n8n, go to **Settings > Community Nodes**, select **Install**, enter `n8n-nodes-anymoment` in **Enter npm package name**, select **I understand the risks of installing unverified code from a public source**, then select **Install**.
8. In a workflow, add **AnyMoment Trigger**. Create an **AnyMoment API** credential, paste the key into **API Key**, leave **Webhook Signing Secret** empty unless you already have a secret, keep the default **Base URL**, and save. The credential test calls the calendars list and needs **See calendars**.
9. In the trigger, choose that calendar. Leave **Rule Source** on **Create From Fields** and **Monthly Type** on **Last Business Day**. The default **Rule Name** is `Month-end close`; change it if you want a different name. Set **Time Zone** (the default is `UTC`) and **Country** for public holidays (the default is `US`; use a two-letter code such as `GB`). Activate the workflow. The trigger creates the rule, links it to the calendar, and subscribes this n8n URL to `occurrence.due`.
10. Add an **AnyMoment** node, set **Resource** to **Rule** and **Operation** to **Preview Next Dates**, point it at the same rule, and run that step. You should see the upcoming dates before the first webhook arrives. Then add the node that should run on the day, such as email or Slack.

You do not have to create the monthly rule in the AnyMoment editor first. The trigger can create it when the workflow is activated. If the rule already exists, set **Rule Source** to **Existing Rule** and select it.

## What `occurrence.due` means

AnyMoment stores a rule, such as "last business day of each month at 09:00, skipping weekends and holidays." When that date and time arrive, AnyMoment sends `occurrence.due` to n8n. Your workflow then runs.

Example: on the last business day of each month, AnyMoment fires `occurrence.due` and your n8n workflow sends the payroll reminder.

The other event names you may see on a subscription are `event.created`, `event.updated`, and `event.deleted`. Those fire when a rule is created, changed, or deleted. The **AnyMoment Trigger** node in this package listens for `occurrence.due` only.

A monthly last-business-day rule will not call n8n until that day (AnyMoment queues `occurrence.due` for about the next 48 hours). Use **Preview Next Dates** to check the dates first. After a delivery exists, the **AnyMoment** node can **Replay Delivery** to send the same payload again.

When a signed `occurrence.due` arrives, the trigger starts the workflow with a JSON item like this (ids shortened). The body fields are the version 1 payload AnyMoment sends. The trigger adds `deliveryId` and `signatureValid`.

```json
{
  "calendar_id": "11111111-1111-1111-1111-111111111111",
  "change_type": "occurrence.due",
  "event": {
    "description": null,
    "id": "22222222-2222-2222-2222-222222222222",
    "is_active": true,
    "location": null,
    "name": "Month-end close",
    "timezone": "Europe/Madrid"
  },
  "event_id": "22222222-2222-2222-2222-222222222222",
  "occurrence_time": "2026-11-30T08:00:00+00:00",
  "version": 1,
  "deliveryId": "33333333-3333-3333-3333-333333333333",
  "signatureValid": true
}
```

- `change_type`: why this delivery was sent. For this trigger it is `occurrence.due`.
- `event.name`: the rule name, such as "Month-end close" or "Payroll reminder".
- `occurrence_time`: when this occurrence is due, in UTC.
- `event.timezone`: the time zone the rule was stored with.
- `calendar_id` and `event_id`: which calendar and rule this belongs to.
- `deliveryId`: this delivery attempt, from the `X-AnyMoment-Delivery` header.
- `signatureValid`: `true` only when the trigger has already checked the signature. A bad signature answers 401 and does not start the workflow.

## Examples

**Payroll reminder on the last business day.** Follow the Quick start with **Last Business Day** and a name such as `Payroll reminder`. After **Preview Next Dates** looks right, add a Slack, email, or similar node that tells the team payroll is due today.

**First working day report.** Same setup, but set **Monthly Type** to **Nth Business Day**, **Which Business Day** to `1`, and leave **Count From the End** off. On the first working day of the month, `occurrence.due` can start a report workflow.

**Close the books a few hours early.** Keep **Last Business Day**, and set **Occurrence Offset (Seconds)** to a negative number if you want AnyMoment to send the webhook before the occurrence time (for example, `-7200` is two hours early). The service caps this at seven days either way.

## What each node does

### AnyMoment Trigger

| | |
| --- | --- |
| What it does | Starts the workflow when AnyMoment sends `occurrence.due` for a business-day rule. |
| On activate | Creates or updates the rule if you chose **Create From Fields**, links it to the calendar, and creates an `occurrence.due` subscription to this workflow's webhook URL. |
| On deactivate | Deletes that subscription. The rule stays in AnyMoment. |
| Signature | Checks `X-AnyMoment-Signature` against the raw body. A mismatch answers 401 and does not start the workflow. |

### AnyMoment node, Resource: Rule

| Operation | What it does |
| --- | --- |
| Preview Next Dates | Returns the next dates of a saved rule, so you can check them before the first webhook. |
| Create | Creates a monthly rule from the same fields as the trigger, and can add it to a calendar. |
| Get / Get Many | Reads one rule, or lists rules. A key limited to certain calendars cannot list all rules. Use **By ID** in that case. |
| Get Next Instance | Returns the next occurrence of a saved rule. |
| Delete | Deletes a rule. |

### AnyMoment node, Resource: Subscription

| Operation | What it does |
| --- | --- |
| Get Many / Get / Create / Delete | Lists, reads, creates, or deletes a calendar webhook subscription. List and get do not return the signing secret. |
| Get Many Deliveries | Lists delivery attempts for one subscription, newest first. |
| Replay Delivery | Queues a new delivery with the same payload, useful after you already have a delivery to retry. |

## Troubleshooting

- The credential test fails. Confirm the key is the full value you copied, it has **See calendars**, and it has not been revoked or expired. In AnyMoment you can **Replace** or **Revoke** a key under **API keys**.
- The calendar list in the node is empty. Create the calendar in AnyMoment first, and allow that calendar on the key.
- The workflow activates but no webhook arrives on the day. Confirm the account still has webhook access after the trial, and that **Preview Next Dates** shows a date that is actually due. AnyMoment queues `occurrence.due` for about the next 48 hours, so a date further out will wait.
- A delivery reaches n8n but the workflow does not start, or you see 401. The trigger rejected the signature or the raw body was missing. Leave **Webhook Signing Secret** empty if you let AnyMoment generate the secret, and do not re-encode the JSON.
- **Get Many** rules fails with a calendar-limited key. Use **By ID** instead of **From List**.
- You need to test the webhook before the next occurrence. After a delivery exists, use **Replay Delivery**. There is no webhook screen in the AnyMoment app for sending a test call by hand.

## Privacy and security

The API key is stored in the n8n **AnyMoment API** credential and is sent only to your **Base URL** (the hosted API is `https://api.anymoment.sineways.tech`) as `Authorization: Bearer`. Treat the key like a password. You can revoke or replace it in AnyMoment under **Settings > Account & plan > API keys**.

If you leave **Webhook Signing Secret** empty, AnyMoment generates a secret when the trigger creates the subscription. That generated secret is stored in the workflow's static data on the n8n instance, not in the workflow export.

Each `occurrence.due` item includes the rule name and, if present, description and location, plus identifiers and the occurrence time. Later nodes in the workflow can see that data. Community nodes installed from npm are unverified code, as n8n explains in its community node documentation.

