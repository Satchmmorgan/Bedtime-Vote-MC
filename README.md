# Bedtime-Vote-MC
This mod allows players to circumvent the vanilla night skipping process using a voting system where players vote to skip the night or not. This is a client side mod, and is only required to be downloaded by the host, so other players on the server do not need to worry about downloading to be able to join the server or click on votes.

## Features

- Starts a vote when a player sleeps in a bed.
- Clickable **`[Yes]`** and **`[No]`** buttons in chat, plus `/bedvote` commands.
- Sleepers count as yes votes and stay in bed while the vote runs.
- All online non-spectator players are counted (survival, adventure, and
  creative by default).
- Passes when yes votes reach `ceil(totalPlayers × 49 / 100)`.
- Failed votes announce the result, wait 15 seconds, then automatically try
  again if someone is still sleeping.
- Skips the night with Minecraft 26.3's clock API and clears rain/thunder the
  same way vanilla does.
- Respects the `advance_time` and `advance_weather` game rules.
- The sleeper can get out of bed to cancel the vote.

## Requirements

| Component | Version |
|---|---|
| Minecraft Java Edition | 26.4 |
| Fabric Loader | 0.20.1 or newer |
| Fabric API | 0.165.2+26.3 or newer |
| Java | 25+ |

## Installation

1. Install Fabric Loader for Minecraft 26.3 on the server.
2. Put [Fabric API](https://modrinth.com/mod/fabric-api) in the server's `mods/` folder.
3. Put `bedtime-1.0.0.jar` in the same `mods/` folder.
4. Start the server.

The mod is server-side. Players joining with an unmodified vanilla client can
vote normally. It also works in single-player and LAN worlds because those use
an integrated server.


## Commands

| Command | Who | Description |
|---|---|---|
| `/bedvote yes` | Everyone eligible | Vote yes. |
| `/bedvote no` | Everyone eligible | Vote no. |
| `/bedvote status` | Everyone | Show the current vote or cooldown state. |
| `/bedvote` | Everyone | Same as `/bedvote status`. |
| `/bedvote cancel` | Permission level 2 | Cancel the current vote and start the cooldown. |
| `/bedvote reload` | Permission level 2 | Reload `config/bedtime.json`. |

Spectators are never part of the vote and cannot vote. If
`"includeCreative": false` is set, creative players are excluded too.


## Configuration

On first launch the mod creates `config/bedtime.json`:

```json
{
  "voteDurationSeconds": 15,
  "cooldownSeconds": 15,
  "thresholdPercent": 51,
  "includeCreative": true,
  "_comment": "Sleepers count as yes votes. thresholdPercent is a percentage of all online non-spectator players; required yes votes are rounded up."
}
```

| Option | Default | Range | Description |
|---|---:|---:|---|
| `voteDurationSeconds` | 15 | 1–600 | How long a vote stays open. |
| `cooldownSeconds` | 15 | 0–600 | Delay after a failed vote before retrying. |
| `thresholdPercent` | 51 | 1–100 | Percentage of players that must count as yes. |
| `includeCreative` | true | true/false | Count creative players and let them vote. |

Invalid values fall back to defaults or are clamped to the allowed range. Run
`/bedvote reload` after editing the file; a vote that is already open keeps its
original end time, but the new threshold applies on the next tally.


## Behavior notes

- The mod takes over night skipping, so vanilla's automatic sleep skip is
  disabled while it is installed. The `playersSleepingPercentage` game rule no
  longer controls skipping.
- If `advance_time` is disabled, players are still woken after a successful vote
  but the clock does not move.
- If `advance_weather` is disabled, rain and thunder are not cleared.
- Vote state is not saved. Restarting the server cancels any active vote.
- Messages are English-only in this version so vanilla clients can read them.
