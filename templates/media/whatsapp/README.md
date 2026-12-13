# WhatsApp webhook (Evolution API)

Sends Zabbix alerts to WhatsApp through an [Evolution API](https://github.com/EvolutionAPI/evolution-api) instance.
It is a **Webhook** media type: the JavaScript runs inside Zabbix server, so nothing has to be
installed or copied to the server. It follows the same rules as `whatsapp_sender.py`
(`POST {base_url}/message/sendText/{instance}` with the `apikey` header).

## Setup

1. **Alerts → Media types → Import**, choose `media_whatsapp.yaml`.

2. Open the "WhatsApp" media type and fill in the parameters:

   | Parameter | Value |
   |-----------|-------|
   | `base_url` | Evolution API address, e.g. `http://192.168.1.10:8080` |
   | `api_key` | Evolution API key |
   | `instance` | Evolution API instance name |
   | `country_code` | Prefix for local numbers that start with `0` (`20` = Egypt) |
   | `http_proxy` | Optional proxy, leave empty if not needed |

   Leave `send_to`, `alert_subject` and `alert_message` as they are.

3. **Users → Users → (user) → Media → Add**: type `WhatsApp`, "Send to" the phone number.

4. **Alerts → Actions → Trigger actions**: enable an action that sends to this user, for example
   "Report problems to Zabbix administrators" (disabled on a fresh install).

5. Test it with the **Test** button in the media type list.

## "Send to" format

- International: `201012345678`, `+20 101 234 5678`, `00201012345678`
- Local (gets the `country_code` prefix): `01012345678`
- Group: `120363000000000000@g.us`
- Several recipients: separate with `,` or `;`

## Troubleshooting

A failed send shows the reason (e.g. `Sending failed: 201012345678: HTTP 401: ...`) in
**Reports → Action log**. Zabbix retries the alert according to the media type's "Attempts" setting.
With `DebugLevel=4` the server log shows each request as `[ WhatsApp Webhook ]`.
