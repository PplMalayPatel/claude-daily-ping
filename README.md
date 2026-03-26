# claude-daily-ping

Schedules a daily Claude ping at 7AM (local time) to pre-start the 5-hour usage window. By the time you sit down to work ~4 hours later, the window is nearly reset.

## Requirements

- macOS
- [Claude Code CLI](https://claude.ai/code) installed

## Install

```bash
./setup.sh
```

## Options

```bash
./setup.sh --time 6      # run at 6AM instead of 7AM
./setup.sh --uninstall   # remove the scheduled job
```

## Verify it works

```bash
# Test immediately (don't wait until tomorrow)
launchctl start com.claude.daily-ping

# Check the log
cat ~/.claude/daily-ping.log

# Confirm it's loaded
launchctl list | grep claude
```

## How it works

- Creates a small ping script at `~/.claude/daily-ping.sh`
- Registers a macOS `launchd` agent at `~/Library/LaunchAgents/com.claude.daily-ping.plist`
- `launchd` handles sleep/wake — if your Mac was asleep at 7AM, the job runs when it wakes up
- Uses the Haiku model to minimize token usage
- Logs output to `~/.claude/daily-ping.log`
