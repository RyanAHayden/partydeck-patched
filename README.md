# PartyDeck, patched

Builds of [PartyDeck](https://github.com/partydeck/partydeck) with a few small fixes. A GitHub Actions workflow
checks for a new official release every hour, applies the patches below, and publishes both release files from
[Releases](../../releases):

- `partydeck-SteamOS-x86_64.tar.gz`, for SteamOS (Steam Deck)
- `partydeck-anylinux-x86_64.AppImage`, for other Linux distributions

Only PartyDeck's main program is rebuilt, and its KWin splitscreen scripts replaced, in the same SteamOS build image upstream uses. Everything else in the
two files is exactly what the official release ships.

## Changes

| Patch | What it changes |
|---|---|
| [`1-auto-profile`](patches/1-auto-profile.patch) | Adds the setting "Give new players an unused profile" (off by default). When it's on, a new player gets the first saved profile no other player is using, and becomes a guest only once every profile is taken. You can still switch profiles by hand. |
| [`2-no-vsync`](patches/2-no-vsync.patch) | Turns vsync off for PartyDeck's own window. With vsync on, the window freezes whenever it has focus but isn't visible (another workspace, or under the games), and the desktop reports it as not responding. Redraws were already capped at 30 fps. |
| [`3-fit-window`](patches/3-fit-window.patch) | In fullscreen, sizes the interface to the window's real height instead of the monitor's. The interface was too big when the window is smaller than the monitor, such as `--kwin` with desktop scaling or a tiled window. |
| [`4-no-lockscreen`](patches/4-no-lockscreen.patch) | Starts `--kwin`'s nested KWin without its lock screen. It followed the login session's lock signal, so when the desktop locked (idle, or after sleep) the nested session locked too and put every player's game behind a password prompt. |
| [`5-player-order`](patches/5-player-order.patch) | Splitscreen places the games in player order. It placed them in the order their windows appeared, so a game that started faster could take player 1's spot. |
| [`6-hotplug`](patches/6-hotplug.patch) | Controllers plugged in while PartyDeck is open show up by themselves, without the 🎮🔄 button (which also removed every player). Players keep their controllers; a player whose controllers are all unplugged is removed. |
| [`7-three-player-size`](patches/7-three-player-size.patch) | With three players, player 1 renders at the size of the whole top half the splitscreen gives them (such as 3840x1080), not a quarter of the screen stretched to fit. |
| [`8-kbm-filter`](patches/8-kbm-filter.patch) | The controller filter (such as "Only Steam Input") applies to controllers only. It also hid every mouse and keyboard, so with it set no player could use one. |

## Updating

The release tag is the official version plus a hash of the patches and the build workflow, such as `v0.8.7-f-p1a2b3c4`. A new tag
means a new upstream release or a change here. To always run the newest build, download
`releases/latest/download/<file name>` from this repository before starting PartyDeck.

PartyDeck's own "update available" notice tracks the official releases, so it can appear for up to an hour
before the matching patched build exists.

## License

PartyDeck is MIT-licensed (copyright wunner); the releases carry its original `LICENSE` and third-party notices.
The patches here are under the same license.
