# Legion TD Community Enhanced 1.2.0

This public ranking pilot pairs the Warcraft III map **1.2.0** with **LTDCE Ranking 0.1** for macOS and a Windows 11 x64 preview.

## Map and ranking

- The map publishes the starting roster and match result so the host app can register eligible games. Guests can play using the map alone.
- An allied votekick against a low-contributing teammate requires every other active teammate. Other votes require five active players, excluding the target.
- Ranking profiles show counted matches and win rate, calculated as wins divided by counted matches. The pilot counts decisive games reported by an approved host. Draws, departures and unclear results stay pending.

## Companion app

- The app announces win rate and total games in the lobby chat. It announces the host first and waits for that message to appear before announcing other players.
- Each player is announced once per stay in the lobby. A confirmed departure and return allows another announcement. An account without recorded games appears as `No ranking yet`.
- The map emits opening and result data that the companion can read from the host's Warcraft III window. The companion keeps queued results encrypted on disk and retries temporary upload failures.

## Setup

1. Download the `.w3x` file and select **Legion TD Community Enhanced 1.2.0** in Warcraft III custom games. Everyone in the lobby should use the same map.
2. Extract the companion for your platform. On macOS 14 or newer, open **LTDCE Ranking.app**. On Windows 11, run **LTDCE Ranking.exe** with the bundled `_internal` folder next to it. Both are portable and include their dependencies. The macOS app is ad-hoc signed and the Windows preview is unsigned.
3. The host needs an approved host credential. In **Host Settings**, save your ranking account ID, then click **Start** and link your lobby name to that ID. On macOS, grant Screen Recording and Accessibility when requested. The app reuses confirmed player accounts.

The map and companion passed automated checks. Sending announcements and confirming their delivery in a live multiplayer lobby remain to be verified. The pilot mode is `PHCCX1EZLG`.

| Download | SHA-256 |
| --- | --- |
| `Legion_TD_Community_Enhanced_1.2.0.w3x` | `c8dcdd7d5966a5482a958e7292c606f2be5ecdde94cd506b96dd0e64e8fc0cad` |
| `LTDCE-Ranking-macOS-0.1.zip` | `f3e4711e9d50c2ab874917abd9ea6c4e5d7cfd87823567e3940ed18a14e5b401` |
| `LTDCE-Ranking-Windows-0.1-x64.zip` | `968b9a0fe5dd165c29bcfd80ba3861e72915d79143cc6e3263d99a11af9d5045` |

Original Legion TD map by Lisk. Base map by Team OZE.
