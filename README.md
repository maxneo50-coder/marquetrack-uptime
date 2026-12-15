# marquetrack-uptime

Public repo that runs the MarqueTrack uptime check every 10 minutes. It is public on purpose: public repos use no GitHub Actions minutes. The logs only show ok/down for three public addresses; secrets stay hidden.

If the website, the landlords page or sign-in stays down for about 2 minutes, the run fails and the MarqueTrack Ops bot sends a Telegram message (one when it goes down, one when it is back).

## Secrets to add

Settings > Secrets and variables > Actions > New repository secret:

- `TELEGRAM_OPS_BOT_TOKEN`
- `TELEGRAM_OPS_CHAT_ID`

Without them the check still runs but sends no message.

## Fake-outage test

Actions > Uptime > Run workflow > tick `simulate_down` > Run workflow.

A 4th check that must fail is added, so you get a Telegram message starting "TEST: 🔴". Run the workflow again normally (or wait for the next scheduled run) and you get the 🟢 back message.

## Keep-alive

GitHub switches off scheduled workflows in a public repo after 60 days with no activity. Once a day the workflow re-enables itself.
