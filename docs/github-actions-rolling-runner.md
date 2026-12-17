# GitHub Actions rolling runner

This repository now has an optional Ubuntu runner for the Telegram bot. It is separate from the existing Windows RDP workflow.

## Start

Open **Actions → Linux Bot Runner (Rolling) → Run workflow** on the `main` branch. Choose the Telegram download connection count and DC, then start it. The watchdog also starts the Linux runner if no queued or active Linux run is found.

## GitHub Actions secrets

Required:
- `BOT_TOKEN`
- `TELEGRAM_API_ID`
- `TELEGRAM_API_HASH`
- `S3_ACCESS_KEY_ID`
- `S3_SECRET_ACCESS_KEY`
- `S3_BUCKET`

Optional:
- `S3_ENDPOINT_URL` (when omitted, the app derives the Fil.one endpoint from `S3_REGION`; this workflow sets `eu-west-1`)

The Linux runner does not need `RDP_PASSWORD` or `TAILSCALE_AUTHKEY`. Keep those for the existing Windows RDP workflow only.

## Rotation and single-poller behavior

The bot process is given a 330-minute rotation window inside a 350-minute job limit. When that window ends normally, the workflow queues its next run using the workflow-scoped `GITHUB_TOKEN`. A watchdog checks every 15 minutes and starts a run if none is queued or active.

The Linux runner, existing Windows bot-only runner, and Windows RDP runner share one concurrency group so they do not intentionally poll Telegram at the same time. Do not run another copy of this bot outside these workflows with the same bot token.

A rotation can interrupt a transfer that is still in progress at the time the runner is stopped. This design improves automatic recovery but is not a guaranteed 24/7 service; GitHub scheduled starts can be delayed, and GitHub-hosted jobs have hard time limits.

## Storage and links

Files uploaded to the S3 bucket remain in the bucket after a runner stops. Presigned download URLs are time-limited; this workflow uses a seven-day expiry. This does not make the API's permanent `/d/{token}` endpoint available without a separately hosted API and persistent database.
