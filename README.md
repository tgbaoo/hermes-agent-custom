# Hermes Agent — Custom Tools & Profiles

Export của Tran John.

## Contents

- `patches/` — 5 patches (observation vault, delegate learner, simulation, batch experiment, footer fixes)
- `profiles/` — Exported Hermes profiles (dailynews bot, default config + cron)
- `full-backup.zip` — Full export bundle (7.3 MB)

## Setup on new machine

### 1. Install Hermes
```bash
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
```

### 2. Apply patches (code changes)
```bash
cd ~/.hermes/hermes-agent
git am /path/to/hermes-obs-del/patches/*.patch
```

### 3. Import profiles
```bash
hermes profile import profiles/dailynews-profile.tar.gz
hermes profile import profiles/default-profile.tar.gz
```

### 4. Configure
- Set `OPENCODE_GO_API_KEY` in `~/.hermes/.env`
- Set `TELEGRAM_BOT_TOKEN` for dailynews in `profiles/dailynews/.env`
- Run: `hermes gateway run` (main) and `hermes --profile dailynews gateway run`
