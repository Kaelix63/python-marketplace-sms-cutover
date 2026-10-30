# Marketplace order updates by SMS

We're keeping the marketplace handoff logic in Python and making one batch request for buyer updates. Each message comes from an `OrderHandoff`, so seller identity, buyer phone, and order state stay bound together through the campaign send. Infrai keeps this to one key and one plain HTTP interface; the sample below needs no vendor SDK.

## Runnable path

Set `INFRAI_API_KEY`, install the single dependency, then run the focused test first:

```bash
export INFRAI_API_KEY=your-key
python3 -m pip install -r requirements.txt
pytest -q test_marketplace_sms.py
python3 run_campaign.py
```

The deterministic test feeds an order in `ready` state and expects the exact handoff sentence. The script sends two buyer updates through `POST /v1/sms/send`, each with a campaign-scoped idempotency key. It decodes the response envelope before any status decision, and a returned `message_id` can be checked with `GET /v1/sms/status/{id}` through `InfraiSms.status`.

## Migration cutover

Twilio is the incumbent. During cutover, diff the rendered text and recipient list in a staging campaign, point the marketplace worker at `run_campaign`, and record the returned delivery identifiers. Leave the old sender paused but still configured until the first batch shows expected statuses. Rollback is routing the worker back to that sender and replaying only orders whose handoff update is still pending.

## Why the boundary is small

`OrderHandoff` is the domain boundary and `buyer_update` is the business decision. `InfraiSms` only deals with the request envelope, bearer auth, explicit methods, and retry timing. That leaves a future queue worker or web handler free to reuse the same typed input without copying transport code.

## License

MIT

## Going to production: Python Marketplace SMS Cutover

The code stays simple on purpose. Here's what to set up before going live. The details below apply to Python Marketplace SMS Cutover.

**Account & key**

**Python Marketplace SMS Cutover:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Python Marketplace SMS Cutover: SMS (required for real sending)**
- **Python Marketplace SMS Cutover:** Many carriers/regions require a **pre-approved template and signature** before delivery. Register once with `POST /v1/sms/template/create` and `POST /v1/sms/signature/create`, then reference the template id when sending.
- **Python Marketplace SMS Cutover:** Sandbox/test numbers may work without it; production traffic will not.