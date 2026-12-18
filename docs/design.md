# Design

## The question

A player-hosted server listens on a TCP port (default 20545). Joiners over TCP or UPnP
reach it only if the port is reachable from the internet. The host cannot test that from
their own machine: a connection to their own public IP says nothing about the router's
forwarding. So the mod asks an outside service, `https://ifconfig.co/port/<n>`, which
connects back to the **caller's** public IP. The request therefore has to come from the
machine that runs the server.

## Who sees the indicator

Three conditions, all required:

1. **This client started the server.** `is_local_game` and `game_server_type === 'local'`
   are also true for a player who joins someone else's player-hosted game
   (`server_browser.js`, `helpers.js`), so they cannot answer this. Every start and join
   passes through `connect_to_game`, where `local_host.js` writes the session key
   `lobbyportcheck_local_host` from `action=start&local=true`. It writes on every load,
   so a later join clears the flag, and the transport with it (see States). AI skirmish takes the same route
   (`start.js` `navToAISkirmish`) and is not special-cased: its lobby starts Private and
   the host can open it to humans.
2. **This client is the game creator** (`model.isGameCreator`). After a host transfer the
   old host still runs the server but can no longer change privacy, and the new host does
   not run it, so neither sees the indicator.
3. The stock `.toolbar_user_mgmt` is `visible: canChangeSettings`, which already hides
   the row from everyone else.

A reconnect reaches `connect_to_game` without `action=start`, which clears the flag. The
host then sees no indicator until the next start. That fails safe.

### Galactic War co-op

"Call for Reinforcements" (`openToCoop`) starts a local `gw_campaign` server through
`connect_to_game` with `action=start&local=true`, and so does the host side of the
Continue War restart (`gw_campaign_restart_loading.js`). A viewer joins without it. So
condition 1 carries over unchanged. Condition 2 is `isCampaignHost()` and
`gwCampaignActive()`: the lobby panel (`#gw-campaign-settings`) shows only while the
session is connected, and a viewer has no host role. Private is `visibilityMode()` of
`'private'`. The GW lobby has no Friends option.

## Scenes

The two lobbies share everything except four facts, which each scene's `port_check.js`
passes to `lobbyPortCheck` in `shared/port_check.js`: who the creator is, whether the
lobby is private, whether to wait for UPnP, and where the indicator goes.

## States

`port_check_core.js` holds the decisions with no DOM or engine access, so Node can test
it. `decideState` returns `hidden`, `private`, `steam` or `check`, in that order of
precedence. `check` resolves to `checking`, then `open`, `closed`, `unknown` or `ipv6`.

- **STEAM transport:** Steam carries the connection, so no port needs to be open, and
  the mod does not check. The transport is the one the server started with. In
  `connect_to_game`, `local_host.js` records it in the session key
  `lobbyportcheck_transport` the way `api.net.startGame` picks it: `local_host_transport`
  from the JSON in the `params` URL parameter, else `api.net.effectiveLocalHostTransport()`.
  Any value other than exactly `TCP` or `STEAM` is recorded as `UPNP`, because stock
  `transportToNetworkFlags` starts the server with UPnP for it.
  The two differ in Galactic War. `gw_play` and `gw_campaign_restart_loading` pass the
  Local Host Networking setting as `gw_play` read it at load, and `gw_play` docks the
  Settings panel, while only `start.js` copies the setting into the session key
  `server_local_host_transport` that `effectiveLocalHostTransport()` reads. A change on
  the war map therefore reaches the co-op server before it reaches the session key.
  `effectiveLocalHostTransport()` turns `STEAM` into `UPNP` when `api.steam.hasClient()`
  is false, but `params` is used as given, and the mod records it unchanged. Measured on
  2026-11-27 (CEF, build 124739) on a client with no Steam client: a `gw_campaign` server
  started with `STEAM` ran Steam networking (`--enable-steam-networking`, a Steam game
  server ID and a Steam P2P listener).
- **Friends and Public** both decide `check`, so switching between them changes nothing
  and sends no request. Private to either one does.
- **Transient Private:** stock `setPublicGame` and `setFriendsOnlyGame` clear one flag
  before they set the other, so `isHiddenGame` is true for a moment on every Friends to
  Public switch. The decision is acted on a tick later (`_.defer`), and only when the
  settled value differs from the last one acted on. Without that, Friends to Public sent
  a request and flashed "Private" for a frame.
- **Debounce:** entering `check` shows `checking` at once and sends the request after 1 s
  of quiet, so quick toggling sends one request.
- **Scene load:** the indicator starts as `hidden` on every load of either lobby, because
  the client is not the creator yet. `new_game` learns it from the server's `players`
  message, and `gw_play` from the co-op connection (`gwCampaignConnected` starts false).
  A lobby that is already open therefore enters `check` through the debounce, like any
  other change. The load-time `scheduleCheck()` in `shared/port_check.js` covers a
  decision of `check` at load, which neither scene produces today. It must stay
  debounced: scene mods load before `app.registerWithCoherent` defines
  `model.send_message`, so the UPnP wait cannot run during the load. A GW co-op lobby is
  nearly always open when the connection arrives: the `gw_campaign` server starts Public
  and `visibilityMode` starts `'public'`.
- **Stale responses:** every change of decision and every request bumps a token. A
  response whose token is no longer current, or that arrives while the decision is not
  `check`, is dropped, and is not stored for re-use.
- **UPnP:** with the `UPNP` transport the server asks the router to forward the port
  after it starts listening, and `upnp_status` (stock `requestUPNPStatus`) answers `""`
  until the router replies. The check asks for that status first, once a second, and
  sends the request when the answer is not empty (`OK` or an error text) or after 10
  tries. An error does not stop the check: the host can still have a manual forward.
  Measured on 2026-09-24: the server gives up UPnP discovery after 2 s and the mapping
  then takes 45 to 110 ms. The status is ready 1.3 to 1.8 s before the lobby scene
  loads, so the wait costs one round trip in practice. It guards against routers that are slower.
  `gw_play` does not wait. The `gw_campaign` server has no `upnp_status` handler, and
  `server_utils.js` drops a message it has no handler for without a response, so the wait
  would never end. In GW the server starts in `connect_to_game` and the loading scene runs
  before `gw_play`, so the mapping has normally finished before the check.
- **Bind:** a local server listens on `127.0.0.1` only while the lobby is Private, and
  binds `0.0.0.0` within about 20 ms of the first non-private settings message. The 1 s
  debounce covers that.
- **Rate limit:** ifconfig.co asks automated clients for no more than one request a
  minute, and may answer 429 or drop requests beyond that. The session key
  `lobbyportcheck_last_check` holds the port, the transport, the time of the last request
  and its result, so it survives scene changes. `planCheck` decides what a check does:
  within 60 s of the last request, a check for the same port and transport shows the
  stored result and sends nothing. With no stored result (the request was still running
  when the scene changed, or its response was dropped as stale), or for another port or
  transport, the check shows Checking and sends when the 60 s are up. The time is taken
  when the request is sent, after any UPnP wait. An `unknown` result is reused like any
  other, so a 429 does not cause more requests. A stored time less than 60 s in the
  future (the clock was set back) counts as inside the minute: checks reuse its result,
  or wait, until a minute after that stored time. One further ahead is ignored, so a
  large clock change cannot block checks.
- **Re-check:** a result stays until the decision changes or the lobby scene loads again.
  Each load starts at `hidden` (above), so an open lobby checks again: in `new_game` after
  Browse systems and back, and in `gw_play` on each return to the war map. Within a
  minute of the last request that check reuses its result. A host who fixes the router
  or firewall with the lobby open waits a minute, then sets it to Private and back to
  re-check, as the README says.

`interpretResponse` returns `open` or `closed` only for HTTP 200 with an object body whose
`port` equals the port asked about and whose `reachable` is a boolean. Anything else,
including timeouts (10 s), 429 rate limiting and no network, is `unknown`. An `unknown`
never claims anything about the port.

A usable body whose `ip` is a string that contains `:` is `ipv6`, whatever `reachable`
says. ifconfig.co runs echoip, whose `/port/` handler dials the address that sent the
request, and ifconfig.co has IPv6 addresses, so a host with IPv6 can send the request
over IPv6. The PA server listens on IPv4 only (one `0.0.0.0` listener while the lobby is
open, measured 2026-11-27), so a result for an IPv6 address says nothing about the port
that players reach. A browser request cannot choose IPv4, and ifconfig.co has had no
IPv4-only hostname since 2018. A body with no `ip`, or a non-string `ip`, is read from
`reachable` as before. Like `unknown`, `ipv6` claims nothing about the port, but its
words tell the host that checking again will not help.

The port comes from the session key `gamePort`, which `connect_to_game.js` sets from the
server's `ServerPort`. A missing or invalid value falls back to 20545.

## Placement

In `new_game` the indicator has its own right-aligned line, inserted after `.toolbar_user_mgmt` in the
same `td.controls` cell. It does not go in the toolbar row itself: that row is a fixed
48px with Add Slot floated left and the Tag picker and privacy toggles floated right,
and the stock "Tag:" label sits `position: absolute` 40px outside its group. At 1904px
wide only about 16px is spare, so any indicator there pushes "Tag:" into Add Slot, and
less wide windows have less room. The extra line takes its height from the roster below,
whose cell is `height: 100%`. `loadSceneMods('new_game')` runs before `ko.applyBindings`,
so the inserted markup is bound with the rest of the page.

In `gw_play` the indicator is a row of the co-op lobby panel, inserted after
`.gw-settings-title-row` and so before `.gw-settings-privacy-row` ("Open to:"). It copies
those rows' padding and divider. `gw_play` also loads scene mods before
`ko.applyBindings`.

## Accessibility (WCAG 2.2 AAA)

- **1.4.1 Use of colour:** each state has its own words, and each check result its own
  glyph, except `ipv6`, which shares Unknown's `?` and colour because neither says
  anything about the port. The glyph is `aria-hidden`; the words carry the meaning.
- **1.4.6 / 1.4.11 contrast:** the indicator draws its own solid `#000` background, so its
  contrast does not depend on the lobby art behind it. `test/contrast.test.js` reads
  `port_check.css` and fails below 7:1 for text or 3:1 for the border. Current values:

  | Use          | Colour    | Ratio on `#000` |
  | ------------ | --------- | --------------- |
  | Neutral text | `#e0e0e0` | 15.91:1         |
  | Open         | `#6ee07a` | 12.61:1         |
  | Closed       | `#ff8a80` | 9.20:1          |
  | Unknown/IPv6 | `#ffd54f` | 14.88:1         |
  | Border       | `#808080` | 5.32:1          |

- **1.4.12 text spacing:** no fixed height; the label does not wrap.
- **1.4.13 content on hover:** the only tooltip is the user-agent `title`, which repeats
  the visible text. Nothing needs hover.
- **2.2.2 / 2.3.3 motion:** no animation, transition or flashing. "Checking" is static.
- **3.1.5 reading level:** plain wording, wrapped in `loc("!LOC:…")` so Mod Translations
  can supply translations.
- **4.1.3 status messages:** `role="status"`, `aria-live="polite"`, `aria-atomic="true"`.
  No screen reader reaches the page on either backend today. Coherent UI has none, and
  on CEF a probe on 2026-11-23 found that UI Automation sees PA's window with no
  descendants. The roles keep the indicator ready if PA exposes CEF's accessibility tree.
- The indicator is not interactive, so target size and focus criteria do not apply.

## Privacy

The request goes to ifconfig.co, which sees the host's public IP. The mod never shows the
IP (streamers). The README says so.

## Engine behaviour this relies on

Both checked in game on 2026-09-24 (Coherent UI, build 124674). The cross-origin request
was checked again on 2026-11-27 (CEF, build 124739).

- **Cross-origin request.** ifconfig.co sends no `Access-Control-Allow-Origin` header,
  so a browser that applies CORS to the lobby's `coui://` origin would hide every
  response and each check would show Unknown. Neither backend does. On Coherent UI an XHR
  from the lobby got status 200 with the JSON body, and the indicator went from Checking
  to Closed. On CEF the same request from a `coui://ui` page got status 200 with a
  readable body, and an AI skirmish lobby went from Checking to Closed in 3.1 s.
- **Glyphs.** Verdana has no `✔` or `✖`, and the engine takes them from a fallback font.
  At 130px in the indicator's font, both measure 132.5px against 130px for a missing
  glyph (U+E000), and a canvas render in the lobby draws all five glyphs. This is not
  checked on CEF. The words still carry each state if an engine loses the fallback.

## Tooling and the Chromium 150 constraint

PA renders its UI with CEF (Chromium 150), and a parse error takes out the whole script.

- `eslint.config.mjs` bans everything after ES2026, the newest edition Chromium 150 runs
  in full, with es-x's `no-new-in-esnext` rules, and `ecmaVersion: 2026` makes newer
  syntax a parse error. It also bans a top-level `let`, `const` or `class`: every script
  in a scene shares one global scope, so a name another script also declares is a
  SyntaxError.
- `stylelint.config.mjs` and `.browserslistrc` check CSS against `chrome 150`: the
  `stylelint-no-unsupported-browser-features` plugin checks each declaration, and
  hand-written lists ban the few features that never shipped in Blink. The CSS was
  written for Chrome 40, so the notation rules that would rewrite it stay relaxed.
- The `port_check.js` files and `local_host.js` are engine and DOM wiring that Node cannot load, so
  Sonar excludes them from coverage. The logic they call is in `port_check_core.js`,
  which the tests measure against an 80% line floor.

## Verification in game

`npm run verify` cannot see the engine. In game, with the mod enabled:

1. Multiplayer, Create Game (local): the lobby shows "Private: port not checked".
2. Public: Checking, then Open, Closed or Unknown.
3. Friends to Public sends no request. Public to Private to Public within a minute of
   the last request shows the stored result with no request; after a minute it checks
   again.
4. `server_local_host_transport` set to `STEAM`: "Steam networking: no open port needed".
5. The service unreachable: Unknown.
6. A joining client sees no indicator, including after a host transfer.
7. AI skirmish: starts Private; Public checks as in a multiplayer lobby.
8. `UPNP` transport with `upnp_status` held at `""`: Checking stays until the status
   arrives or 10 tries pass, then the check runs.
9. Galactic War, Call for Reinforcements: the panel shows the indicator between Title and
   Open to:, Checking, then Open, Closed or Unknown. Private, then Public, checks again.
10. Galactic War with the `UPNP` transport: the check does not stay on Checking.
11. A viewer who joins the co-op session sees no indicator.
12. Browse systems and back within a minute of the last request: the stored result
    shows with no request. A scene change while a request runs: the next check waits
    until a minute after that request, then sends.
13. Galactic War, Local Host Networking changed on the war map without a visit to the
    main menu, then Call for Reinforcements after `gw_play` loads again: the indicator
    follows the new setting, not `server_local_host_transport`.
14. A response whose `ip` is an IPv6 address: "IPv6 connection: port 20545 not checked"
    in the Unknown colour, reused like any other result within the minute.
