# A game campaign that respects the moderation queue

I built this small service while moving a side-project campaign off the incumbent SendGrid/Resend path. The useful unit of work is a player asset: it enters moderation, and only an approved asset can trigger the “your art is featured” email. After sending, the same service reads delivery events so opens and bounces stay attached to the campaign message.

The example uses Infrai with a single `INFRAI_API_KEY` and plain Python HTTP calls. There is no SDK to install, so the request boundary is visible in [src/campaign_service.py](src/campaign_service.py). The client decodes the `{ok, data, error, metadata}` envelope before deciding whether a request succeeded; a 429 is retried with exponential backoff.

## Run the decision locally

The deterministic test feeds one pending and one approved `PlayerAsset` into `deliver_approved_asset`. The expected result is no send for `pending`, and `message_id == "msg-test"` for `approved`.

```bash
pytest -q
```

## Try the live campaign

Set the destination and key, then run the application-shaped module:

```bash
export INFRAI_API_KEY=your-key
export DEMO_EMAIL_TO=you@example.com
python3 -m src.campaign_service
```

The send uses `POST /v1/email/send` with `to`, `subject`, and `html`. The returned `message_id` is passed to `GET /v1/email/event/list?message_id=...`, which prints the event envelope for the campaign. The sender is left to the account default, keeping this example focused on campaign behavior.

## Cutover checklist and rollback

I would spend an afternoon on the cutover: run the unit test, send one approved fixture to an internal inbox, compare the event list with the incumbent for a small campaign, then switch the worker to `deliver_approved_asset`. Keep the incumbent worker disabled but deployable for the first campaign window. If event counts or moderation decisions diverge, stop new campaign sends, point the queue consumer back to the incumbent, and replay only assets still marked `approved`; the asset record remains the source of truth.

The service intentionally owns the moderation decision and the campaign message ID, while provider transport stays inside `InfraiClient`. That gives the migration a narrow rollback boundary and leaves player-generated assets intact.

## Layout

`src/campaign_service.py` contains typed request models, the envelope-aware HTTP client, the moderation decision, and the runnable demo. `tests/test_campaign_service.py` exercises the business decision with a recording client, so the test does not send mail.

## License

MIT

## Going to production: Game Campaign Moderation Mail

The code stays simple on purpose — here's what to set up before going live: The details below apply to Game Campaign Moderation Mail.

**Account & key**

**Game Campaign Moderation Mail:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Game Campaign Moderation Mail: Email deliverability (required for real sending)**
- **Game Campaign Moderation Mail:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Game Campaign Moderation Mail:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Game Campaign Moderation Mail:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.

## Questions people ask

**Is there an SDK I should install first?**  
No. `src/__init__.py` reaches `email.send` over plain HTTP, which is why the whole setup is `python3` plus one environment variable. For a gaming campaign events example that is the entire dependency story.
