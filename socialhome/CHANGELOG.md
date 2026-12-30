# Changelog

## 2026.12.30

Bumps the bundled Social Home server from `2026.12.13` to
[`2026.12.30`](https://github.com/social-home-io/socialhome/releases/tag/2026.12.30);
HA integration stays at `2026.9.11`. Signing someone out now ends
everything they have open, password guessing no longer locks out a
family's own devices, and messages to other households survive proxy
timeouts.

## 2026.12.14

Bumps the bundled Social Home server from `2026.12.12` to
[`2026.12.13`](https://github.com/social-home-io/socialhome/releases/tag/2026.12.13);
HA integration stays at `2026.9.11`. WebRTC data channels get faster and
safer with refreshed aiolibdatachannel and nbjson libraries.

## 2026.12.12

Bumps the bundled Social Home server from `2026.12.1` to
[`2026.12.12`](https://github.com/social-home-io/socialhome/releases/tag/2026.12.12);
HA integration stays at `2026.9.11`. Security and sync fixes: protected
accounts keep their DMs private, mesh relays stop stalling each other,
and deleted space media is finally freed everywhere.

## 2026.12.1

Bumps the bundled Social Home server from `2026.11.29` to
[`2026.12.1`](https://github.com/social-home-io/socialhome/releases/tag/2026.12.1);
HA integration stays at `2026.9.11`. A fix-heavy release: spaces fill
right after you join and stop cleanly when you leave, mesh messages
route around a downed relay, and calendar invites keep their answers.

## 2026.11.29

Bumps the bundled Social Home server from `2026.11.23` to
[`2026.11.29`](https://github.com/social-home-io/socialhome/releases/tag/2026.11.29);
HA integration stays at `2026.9.11`. You can now follow any public or
global space with a read-only seat and step up to member later, and
choose how far your moments travel.

## 2026.11.23

Bumps the bundled Social Home server from `2026.11.21` to
[`2026.11.23`](https://github.com/social-home-io/socialhome/releases/tag/2026.11.23);
HA integration stays at `2026.9.11`. Spaces now show whether your
household has everything from them and let you catch up while the host
is offline, and invite QR codes scan again.

## 2026.11.21

Bumps the bundled Social Home server from `2026.11.19` to
[`2026.11.21`](https://github.com/social-home-io/socialhome/releases/tag/2026.11.21);
HA integration stays at `2026.9.11`. Spaces now spread posts across
every group federation server a household is connected to and fail over
when one is down, and busy communities no longer hit rate limits while
loading or federating.

## 2026.11.19

Bumps the bundled Social Home server from `2026.11.7` to
[`2026.11.19`](https://github.com/social-home-io/socialhome/releases/tag/2026.11.19);
HA integration stays at `2026.9.11`. Households reached through a group
federation server now take part in spaces in full — anonymous per-space
mailboxes, full-size pictures and large pages — and members always post
through a GFS anonymously, replacing the trusted / strict publish modes.

## 2026.11.7

Bumps the bundled Social Home server from `2026.11.2` to
[`2026.11.7`](https://github.com/social-home-io/socialhome/releases/tag/2026.11.7);
HA integration stays at `2026.9.11`. Spaces get an encrypted, short-lived
media cache so pictures reach every member — link-joined, follower, or
reached only through another household — with inbound files size-capped
and each household limited to delivering its own posts' pictures.

## 2026.11.2

Bumps the bundled Social Home server from `2026.11.1` to
[`2026.11.2`](https://github.com/social-home-io/socialhome/releases/tag/2026.11.2);
HA integration stays at `2026.9.11`. The photo gallery grows up: bulk
uploads from your phone, swipe-and-zoom viewing, per-album links, search,
favourites, private albums, a 30-day trash with undo, and an idle wall
tablet that turns into a photo frame.

## 2026.11.1

Bumps the bundled Social Home server from `2026.10.31` to
[`2026.11.1`](https://github.com/social-home-io/socialhome/releases/tag/2026.11.1);
HA integration stays at `2026.9.11`. Groups and spaces can now share one
game with a joint lobby and chat, the Apps page gains a Store, and a new
gift-draw app keeps every match secret from everyone, organiser included.

## 2026.10.31

Bumps the bundled Social Home server from `2026.10.30` to
[`2026.10.31`](https://github.com/social-home-io/socialhome/releases/tag/2026.10.31);
HA integration stays at `2026.9.11`. Games now tell you when it's your
turn, game notifications use the app's name in your language, and a
declined game invite no longer comes back when its app is turned on.

## 2026.10.30

Bumps the bundled Social Home server from `2026.10.29` to
[`2026.10.30`](https://github.com/social-home-io/socialhome/releases/tag/2026.10.30);
HA integration stays at `2026.9.11`. Apps are reworked: new apps are
announced to the household, you can see what an app can do before
adding it, updates ask before taking new permissions, and invites always
go through Social Home.

## 2026.10.29

Bumps the bundled Social Home server from `2026.10.27` to
[`2026.10.29`](https://github.com/social-home-io/socialhome/releases/tag/2026.10.29);
HA integration stays at `2026.9.11`. Notifications are reworked: a
single settings page, replies instead of every comment, grouped space
posts, and Home Assistant automations only see your notifications and
presence once you opt in.

## 2026.10.27

Bumps the bundled Social Home server from `2026.10.24` to
[`2026.10.27`](https://github.com/social-home-io/socialhome/releases/tag/2026.10.27);
HA integration stays at `2026.9.11`. Moments gain a per-follower
retention choice, saved moments, archive, and deletes that reach every
copy; Highlights get a single composer, a day-by-day archive, and
pause / react / reply while watching, with several audience leaks
closed.

## 2026.10.24

Bumps the bundled Social Home server from `2026.10.20` to
[`2026.10.24`](https://github.com/social-home-io/socialhome/releases/tag/2026.10.24);
HA integration stays at `2026.9.11`. Public posts reach followers
compressed and far smaller, space sync stops resending unchanged
rosters, pictures and history, and shared locations update and
disappear promptly on every map.

## 2026.10.20

Bumps the bundled Social Home server from `2026.10.17` to
[`2026.10.20`](https://github.com/social-home-io/socialhome/releases/tag/2026.10.20);
HA integration stays at `2026.9.11`. Spaces are reworked: one Spaces
page with Discover, a hero landing per space with Month and Week
calendar views, local communities only nearby households can join,
and private spaces no longer leak posts, members or their existence
to outsiders.

## 2026.10.17

Bumps the bundled Social Home server from `2026.10.16` to
[`2026.10.17`](https://github.com/social-home-io/socialhome/releases/tag/2026.10.17);
HA integration stays at `2026.9.11`. A second incoming call can be
answered after declining the first, live updates work in Firefox when
a page is opened directly, and keyboard and screen-reader navigation
is cleaner across the calendar, menus and comment sheet.

## 2026.10.16

Bumps the bundled Social Home server from `2026.10.14` to
[`2026.10.16`](https://github.com/social-home-io/socialhome/releases/tag/2026.10.16);
HA integration stays at `2026.9.11`. Friends now shows what everyone
is up to, tapping anyone opens their profile, and blocks reliably
hide a child's status, picture and messages from the blocked person.

## 2026.10.15

Bumps the bundled Social Home server from `2026.10.13` to
[`2026.10.14`](https://github.com/social-home-io/socialhome/releases/tag/2026.10.14);
HA integration stays at `2026.9.11`. Wall panels can now pair with
the household dashboard by short code, are discovered through Home
Assistant and connected with one tap, lock with the household PIN,
and can be locked from HA automations.

## 2026.10.13

Bumps the bundled Social Home server from `2026.10.11` to
[`2026.10.13`](https://github.com/social-home-io/socialhome/releases/tag/2026.10.13);
HA integration stays at `2026.9.11`. Adds the household wall-tablet
dashboard: the add-on now declares port `8100/tcp` (published on host
port 8100 by default; nothing listens until an admin turns the
dashboard on under Admin › Dashboard), and the server picks up the
mapped host port automatically. Upstream also brings households their
own zones synced with Home Assistant, a redesigned Connections page and
map, and stops writing tokens to the access log.

## 2026.10.11

Bumps the bundled Social Home server from `2026.10.9` to
[`2026.10.11`](https://github.com/social-home-io/socialhome/releases/tag/2026.10.11);
HA integration stays at `2026.9.11`. Space owners now pick which
GFSs list a space, members reach every one of them, and comments
that arrive before their post are held instead of lost.

## 2026.10.9

Bumps the bundled Social Home server from `2026.10.8.1` to
[`2026.10.9`](https://github.com/social-home-io/socialhome/releases/tag/2026.10.9);
HA integration stays at `2026.9.11`. Every household and space now
has a shared chat, and space sync only sends what changed and
carries deletes to households that missed them.

## 2026.10.8

Bumps the bundled Social Home server from `2026.10.7` to
[`2026.10.8.1`](https://github.com/social-home-io/socialhome/releases/tag/2026.10.8.1);
HA integration stays at `2026.9.11`. Paired households can now
reach each other and pair through the GFS relay when no direct
path exists, and uploaded highlights and moments reach other
households again.

## 2026.10.7

Bumps the bundled Social Home server from `2026.10.4` to
[`2026.10.7`](https://github.com/social-home-io/socialhome/releases/tag/2026.10.7);
HA integration stays at `2026.9.11`. The GFS no longer stores
household addresses, gallery pictures and backup restores over
1 MB work again, and pairing failures are announced and focused.

## 2026.10.4

Bumps the bundled Social Home server from `2026.10.2` to
[`2026.10.4`](https://github.com/social-home-io/socialhome/releases/tag/2026.10.4);
HA integration stays at `2026.9.11`. Space members can now post,
comment and react through the connection server without the host
being online, onboarding offers an opt-in GFS connection, and
invites and space settings are translated.

## 2026.10.2

Bumps the bundled Social Home server from `2026.10.1` to
[`2026.10.2`](https://github.com/social-home-io/socialhome/releases/tag/2026.10.2);
HA integration stays at `2026.9.11`. Adds drag-and-drop task boards
and a space Moderator role for review-gated content, plus dark-mode
contrast and shopping-list/task-list fixes.

## 2026.10.1

Bumps the bundled Social Home server from `2026.9.29` to
[`2026.10.1`](https://github.com/social-home-io/socialhome/releases/tag/2026.10.1);
HA integration stays at `2026.9.11`. Adds Timetables — school-style
weekly class schedules with photos, shareable across spaces and
shown on today's calendar — plus a Monday/Sunday week-start option
and language-picker and light-mode button fixes.

## 2026.9.29

Bumps the bundled Social Home server from `2026.9.19.1` to
[`2026.9.29`](https://github.com/social-home-io/socialhome/releases/tag/2026.9.29);
HA integration stays at `2026.9.11`. Voice and video calls now
connect reliably, and this release closes numerous federation
security holes around cross-household data access.

## 2026.9.19.1

Bumps the bundled Social Home server from `2026.9.19` to
[`2026.9.19.1`](https://github.com/social-home-io/socialhome/releases/tag/2026.9.19.1);
HA integration stays at `2026.9.11`. Join requests now show a
remote applicant's name instead of a raw id, and invite links no
longer fail on a clustered connection server.

## 2026.9.19

Bumps the bundled Social Home server from `2026.9.18` to
[`2026.9.19`](https://github.com/social-home-io/socialhome/releases/tag/2026.9.19);
HA integration stays at `2026.9.11`. Read-only Follower links let
you share a space with a stranger, and a space is only publicly
readable once its owner says so.

## 2026.9.18

Bumps the bundled Social Home server from `2026.9.17` to
[`2026.9.18`](https://github.com/social-home-io/socialhome/releases/tag/2026.9.18);
HA integration stays at `2026.9.11`. A restarted household keeps
its mesh-routed traffic, and connection servers no longer see
which household posted to a public space.

## 2026.9.17

Bumps the bundled Social Home server from `2026.9.15.1` to
[`2026.9.17`](https://github.com/social-home-io/socialhome/releases/tag/2026.9.17);
HA integration stays at `2026.9.11`. Spaces discovered on a global
server can now be joined and read, and only a space's owner can
delist or unsubscribe from it.

## 2026.9.15.1

Bumps the bundled Social Home server from `2026.9.15` to
[`2026.9.15.1`](https://github.com/social-home-io/socialhome/releases/tag/2026.9.15.1);
HA integration stays at `2026.9.11`. Households behind a relay
connect over WebRTC again.

## 2026.9.15

Bumps the bundled Social Home server from `2026.9.11` to
[`2026.9.15`](https://github.com/social-home-io/socialhome/releases/tag/2026.9.15);
HA integration stays at `2026.9.11`. Maps load again, adding a
household member to an existing event actually adds them, and
duplicate shops on the shopping list collapse into one.

## 2026.9.11

Bumps the bundled Social Home server from `2026.9.10` to
[`2026.9.11`](https://github.com/social-home-io/socialhome/releases/tag/2026.9.11);
HA integration moves from `2026.5.23` to
[`2026.9.11`](https://github.com/social-home-io/ha-integration/releases/tag/2026.9.11).
Peers now show when they were last reachable and admins can export
diagnostics; the integration keeps the federation inbox answering
even when add-on setup fails, so peers stop giving up on delivery.

## 2026.9.10

Bumps the bundled Social Home server from `2026.6.16` to
[`2026.9.10`](https://github.com/social-home-io/socialhome/releases/tag/2026.9.10);
HA integration stays at `2026.5.23`. Admins can set the external
URL from the Federation page; also fixes mesh space-sync delivery,
DM threads blanking on stale replies, and multi-day calendar
events only showing on their first day.

## 2026.6.16

Bumps the bundled Social Home server from `2026.6.12` to
[`2026.6.16`](https://github.com/social-home-io/socialhome/releases/tag/2026.6.16);
HA integration stays at `2026.5.23`. Adds Recovery Kits (restore
household identity on fresh hardware) and rebuilds user identity
around UUIDs with a separate `@handle`, letting people change
households without losing their social graph.

## 2026.6.12

Bumps the bundled Social Home server from `2026.6.11.1` to
[`2026.6.12`](https://github.com/social-home-io/socialhome/releases/tag/2026.6.12);
HA integration stays at `2026.5.23`. Fixes GFS reconnect status
(home showed `connected` while the GFS saw no client) and a
missing vite chunk that left GFS admin / public pages blank.

## 2026.6.11.1

Bumps the bundled Social Home server from `2026.6.11` to
[`2026.6.11.1`](https://github.com/social-home-io/socialhome/releases/tag/2026.6.11.1);
HA integration stays at `2026.5.23`. Adds a four-tier
space-create dialog (optional public location + discovery
categories) and a GFS cluster overview showing nodes, status,
and connected clients.

## 2026.6.11

Bumps the bundled Social Home server from `2026.6.8.1` to
[`2026.6.11`](https://github.com/social-home-io/socialhome/releases/tag/2026.6.11);
HA integration stays at `2026.5.23`. Spaces keep running while
the owner is offline — delegated admins can invite, moderate
(forward-secret rekey), and edit config, and members' public
posts still reach subscribers; also hardens the federation /
GFS relay path against spoofing and MITM.

## 2026.6.8.1

Bumps the bundled Social Home server from `2026.6.8` to
[`2026.6.8.1`](https://github.com/social-home-io/socialhome/releases/tag/2026.6.8.1);
HA integration stays at `2026.5.23`. Fixes space-browser remote
join/subscribe across federation + GFS, shows real storage usage
(was always 0 B), and bounds several previously-unbounded tables
(federation outbox, auth audit, notifications retention).

## 2026.6.8

Bumps the bundled Social Home server from `2026.6.6.1` to
[`2026.6.8`](https://github.com/social-home-io/socialhome/releases/tag/2026.6.8);
HA integration stays at `2026.5.23`. Recovers federation events
lost to peers offline more than 5 minutes (re-sign on
redelivery), keeps a read-only archive when a space is
dissolved, and reconciles stale spaces on reconnect instead of
leaving orphaned stubs.

## 2026.6.6.1

Bumps the bundled Social Home server from `2026.6.6` to
[`2026.6.6.1`](https://github.com/social-home-io/socialhome/releases/tag/2026.6.6.1);
HA integration stays at `2026.5.23`. Fixes HA mobile_app push
delivery and the connect-to-GFS flow under ingress, restores
publishing a space to a global server, and adds shared
household-event editing across members.

## 2026.6.6

Bumps the bundled Social Home server from `2026.6.5.2` to
[`2026.6.6`](https://github.com/social-home-io/socialhome/releases/tag/2026.6.6);
HA integration stays at `2026.5.23`. Adds a hooks +
signal-in-render lint pass (and ships the bug fixes it found),
and re-adopts vite 8 now that the boot-loop fix from `2026.6.5.2`
makes it safe.

## 2026.6.5.2

Bumps the bundled Social Home server from `2026.6.4.2` to
[`2026.6.5.2`](https://github.com/social-home-io/socialhome/releases/tag/2026.6.5.2);
HA integration stays at `2026.5.23`. Fixes the SPA freeze behind
HA ingress (vite ^7), fixes a tab freeze when navigating to a
not-yet-loaded page, and patches toggles + loading states that
silently reset themselves.

## 2026.6.4.2

Bumps the bundled Social Home server from `2026.6.4.1` to
[`2026.6.4.2`](https://github.com/social-home-io/socialhome/releases/tag/2026.6.4.2);
HA integration stays at `2026.5.23`. Transcodes videos in the
background so uploads return instantly (with real posters across
feed, DMs, and momentum) and adds an editable, federated
household name with space-style settings.

## 2026.6.4.1

Bumps the bundled Social Home server from `2026.6.4` to
[`2026.6.4.1`](https://github.com/social-home-io/socialhome/releases/tag/2026.6.4.1);
HA integration stays at `2026.5.23`. Surfaces federation
peer-protocol health to admins (lagging peers, stale member
households), adds active resync, and replays app invites that
arrived while the app was closed.

## 2026.6.4

Bumps the bundled Social Home server from `2026.6.3.2` to
[`2026.6.4`](https://github.com/social-home-io/socialhome/releases/tag/2026.6.4);
HA integration stays at `2026.5.23`. Polishes the Apps dashboard
(tabs + admin menu), refines the per-app age gate (DOB autofill,
hidden when child protection is off), and adds map-located
Public space creation.

## 2026.6.3.2

Bumps the bundled Social Home server from `2026.6.3.1` to
[`2026.6.3.2`](https://github.com/social-home-io/socialhome/releases/tag/2026.6.3.2);
HA integration stays at `2026.5.23`. Adds age-gate /
child-protection enforcement across apps and spaces (federated to
member households) and ships person-to-person Chess with
contacts, challenge notifications, and presence.

## 2026.6.3.1

Bumps the bundled Social Home server from `2026.6.3` to
[`2026.6.3.1`](https://github.com/social-home-io/socialhome/releases/tag/2026.6.3.1);
HA integration stays at `2026.5.23`. Adds Social Home Apps
update check + apply, and installs app bundles into a dedicated
`<data_dir>/apps` directory.

## 2026.6.3

Bumps the bundled Social Home server from `2026.6.1` to
[`2026.6.3`](https://github.com/social-home-io/socialhome/releases/tag/2026.6.3);
HA integration stays at `2026.5.23`. Introduces Social Home Apps
(sandboxed runtime, per-user storage, federated app-to-app
messaging) and adds GFS-relay fallback for highlights plus a
shareable public moments index.

## 2026.6.1

Bumps the bundled Social Home server from `2026.5.31` to
[`2026.6.1`](https://github.com/social-home-io/socialhome/releases/tag/2026.6.1);
HA integration stays at `2026.5.23`. Adds space branding (cover
header, uploadable icon, theme — federated to peers), multi-admin
quorum for dissolving and publishing spaces, and per-space
toggles for which post types appear in the feed.

## 2026.5.31

Bumps the bundled Social Home server from `2026.5.24.3` to
[`2026.5.31`](https://github.com/social-home-io/socialhome/releases/tag/2026.5.31);
HA integration stays at `2026.5.23`. Adds a soft, reversible
space Archive (federated read-only) and shifts DM/space media
over a dedicated binary DataChannel for faster transfers.

## 2026.5.24.3

Bumps the bundled Social Home server from `2026.5.24.2` to
[`2026.5.24.3`](https://github.com/social-home-io/socialhome/releases/tag/2026.5.24.3);
HA integration stays at `2026.5.23`. Admin-initiated "add
member" now requires the invitee's consent (no silent adds), and
the space member list falls back to the household avatar when a
per-user avatar isn't set.

## 2026.5.24.2

Bumps the bundled Social Home server from `2026.5.24.1` to
[`2026.5.24.2`](https://github.com/social-home-io/socialhome/releases/tag/2026.5.24.2);
HA integration stays at `2026.5.23`. Sync state machine now
emits `DIRECT_READY` / `DIRECT_FAILED` events and falls back to
HTTPS chunks when the direct transport is unavailable.

## 2026.5.24.1

Bumps the bundled Social Home server from `2026.5.24` to
[`2026.5.24.1`](https://github.com/social-home-io/socialhome/releases/tag/2026.5.24.1);
HA integration stays at `2026.5.23`. Renders cross-household
avatars on the space map and fixes photo upload on the HA
Android app.

## 2026.5.24

Bumps the bundled Social Home server from `2026.5.23.2` to
[`2026.5.24`](https://github.com/social-home-io/socialhome/releases/tag/2026.5.24);
HA integration stays at `2026.5.23`. Fills in missing post
`DELETE` / `PATCH` and comments `GET` routes, federates space
config changes in realtime, stops event-derived posts firing
twice, and surfaces cross-household nicknames + pictures in the
member list.

## 2026.5.23.2

Bumps the bundled Social Home server from `2026.5.23.1` to
[`2026.5.23.2`](https://github.com/social-home-io/socialhome/releases/tag/2026.5.23.2);
HA integration stays at `2026.5.23`. Extends cross-household
federation to virtually every space surface — pages, bazaar
listings and bids, stickies, tasks, zones, polls, schedules,
location updates, and member avatars; fixes a duplicate-comment
outbound bug.

## 2026.5.23.1

Bumps the bundled Social Home server from `2026.5.23` to
[`2026.5.23.1`](https://github.com/social-home-io/socialhome/releases/tag/2026.5.23.1);
HA integration stays at `2026.5.23`. Federates picture / video /
gallery / listing bytes to remote members (not just metadata),
fixes HEIC uploads from the HA Android Companion, and shows
remote members on the space map; addon image adds `libheif` for
the HEIC decode path.

## 2026.5.23

Bumps the bundled Social Home server from `2026.5.22.2` to
[`2026.5.23`](https://github.com/social-home-io/socialhome/releases/tag/2026.5.23);
HA integration moves from `2026.5.18` to
[`2026.5.23`](https://github.com/social-home-io/ha-integration/releases/tag/2026.5.23).
Cross-household spaces now work end-to-end — Safari Accept,
member roster, content key on accept, federated post lifecycle,
and member-kick epoch rotation; the integration drops the
redundant ICE-server push since the backend reads HA Core's
provider directly.

## 2026.5.22.1

Bumps the bundled Social Home server from `2026.5.22.1` to
[`2026.5.22.2`](https://github.com/social-home-io/socialhome/releases/tag/2026.5.22.2);
HA integration stays at `2026.5.18`. Re-enables the composer
Post button after image upload, adds household members to the
space invite picker, and restores the mobile space-settings
icon; federation transport drain survives polite-rollback PC
swaps.

## 2026.5.22

Bumps the bundled Social Home server from `2026.5.21.2` to
[`2026.5.22.1`](https://github.com/social-home-io/socialhome/releases/tag/2026.5.22.1);
HA integration stays at `2026.5.18`. Adds federation mesh
routing with E2E-encrypted `SPACE_ROUTED` envelopes and
cross-instance space-invite redemption; restores the highlights
public viewer; fixes the RTC perfect-negotiation IntEnum
mismatch that broke handshakes.

## 2026.5.21.2

Bumps the bundled Social Home server from `2026.5.21.1` to
[`2026.5.21.2`](https://github.com/social-home-io/socialhome/releases/tag/2026.5.21.2);
HA integration stays at `2026.5.18`. Adds personal aliases for
friends, a header-button "Join with code" dialog, and a
mobile-friendly space tab strip overflow; polishes the Zones map
(z-index, legend, tap popup, ghost circles).

## 2026.5.21.1

Bumps the bundled Social Home server from `2026.5.21` to
[`2026.5.21.1`](https://github.com/social-home-io/socialhome/releases/tag/2026.5.21.1);
HA integration stays at `2026.5.18`. Adds cross-household space
invites (peer-member picker, invite codes, ingress-aware links,
QR), per-space admin gates for pages / calendar / tasks /
stickies / gallery, a per-space share-my-location toggle, and
WebRTC perfect-negotiation glare resolution.

## 2026.5.21

Bumps the bundled Social Home server from `2026.5.20` to
[`2026.5.21`](https://github.com/social-home-io/socialhome/releases/tag/2026.5.21);
HA integration stays at `2026.5.18`. Adds a desktop reaction
button on DMs and `@` store autocomplete in shopping; isolates
the LocationMap stacking context so the sidebar stays on top;
quiets false-positive DM gap warnings.

## 2026.5.20

Bumps the bundled Social Home server from `2026.5.19.1` to
[`2026.5.20`](https://github.com/social-home-io/socialhome/releases/tag/2026.5.20);
HA integration stays at `2026.5.18`. Adds online/idle/offline
indicators for remote friends and unifies household + user
preferences in one table; fixes the FederationMap floating over
the sidebar plus several pairing / WebRTC reliability bugs.

## 2026.5.19

Bumps the bundled Social Home server from `2026.5.18.2` to
[`2026.5.19.1`](https://github.com/social-home-io/socialhome/releases/tag/2026.5.19.1);
HA integration stays at `2026.5.18`. Adds cross-household polish
— local aliases for paired peers, cross-house 1:1 DMs, transport
indicators (⚡ direct / ☁ fallback), a Connections → Map tab,
and a per-pair share-home toggle in the pairing wizard.

## 2026.5.18.3

Social Home server stays at `2026.5.18.2`; HA integration moves
from `2026.5.11.4` to
[`2026.5.18`](https://github.com/social-home-io/ha-integration/releases/tag/2026.5.18).
The integration's federation inbox proxy now forwards the
add-on's `Content-Type` via headers instead of `content_type=`,
so remote peers see the add-on's real status code and HAOS
federation no longer loops on 500s — completing the
HAOS↔HAOS pairing path started in `2026.5.18.2`.

## 2026.5.18.2

Bumps the bundled Social Home server from `2026.5.18.1` to
[`2026.5.18.2`](https://github.com/social-home-io/socialhome/releases/tag/2026.5.18.2);
HA integration stays at `2026.5.11.4`. Routes the pairing
peer-accept/confirm step through the federation inbox URL so the
handshake completes under HAOS, and auto-prunes expired pending
handshakes plus orphaned `PENDING` instances.

## 2026.5.18.1

Bumps the bundled Social Home server from `2026.5.18` to
[`2026.5.18.1`](https://github.com/social-home-io/socialhome/releases/tag/2026.5.18.1);
HA integration stays at `2026.5.11.4`. Fixes the HA/HAOS pairing
QR to append `/api/socialhome/inbox` to the pushed base URL, and
restores the unusable +New store… input in the shopping store
picker on desktop.

## 2026.5.18

Bumps the bundled Social Home server from `2026.5.17` to
[`2026.5.18`](https://github.com/social-home-io/socialhome/releases/tag/2026.5.18);
HA integration stays at `2026.5.11.4`. Tasks now group by status
with colored sections and drag-and-drop reordering, and pairing
falls back to a `socialhome://` copy/paste link when scanning a QR
isn't an option.

## 2026.5.17

Bumps the bundled Social Home server from `2026.5.16` to
[`2026.5.17`](https://github.com/social-home-io/socialhome/releases/tag/2026.5.17);
HA integration stays at `2026.5.11.4`. Shopping list now lets you
drag items between stores with a one-tap store picker, and DM
media, image processing, and schedulers no longer block the event
loop on large attachments.

## 2026.5.16

Bumps the bundled Social Home server from `2026.5.15` to `2026.5.16`;
HA integration stays at `2026.5.11.4`. DM bubbles gain a long-press
action menu with swipe-to-reply and per-message reactions, and the
SPA now prompts the user to reload when a new deploy is detected.

## 2026.5.15

Bumps the bundled Social Home server from `2026.5.14` to `2026.5.15`;
HA integration stays at `2026.5.11.4`. DM chats gain media attachments
and hold-to-record voice notes with auto-transcripts, lazy-loaded
history with a jump-to-bottom anchor, and day separators.

## 2026.5.14

Bumps the bundled Social Home server from `2026.5.13.3` to `2026.5.14`;
HA integration stays at `2026.5.11.4`. Calendar events are now anchored
to an IANA timezone so they stay correct across DST changes and travel.

## 2026.5.13.2

Bumps the bundled Social Home server from `2026.5.13.2` to `2026.5.13.3`;
HA integration stays at `2026.5.11.4`. DM chat gets a multi-line
composer, a pinned bottom layout, and optimistic message sends.

## 2026.5.13.1

Bumps the bundled Social Home server from `2026.5.13` to `2026.5.13.2`;
HA integration stays at `2026.5.11.4`. Fixes the DM inbox so the first
chat row no longer overlaps when only a single thread is present.

## 2026.5.13

Bumps the bundled Social Home server from `2026.5.12.4` to `2026.5.13`;
HA integration stays at `2026.5.11.4`. SPA pictures are now
click-to-zoom across gallery, moments, feed, and pages.

## 2026.5.11

Initial release.

- **Custom integration is baked in.** `build.yaml` pins
  `CUSTOM_COMPONENT_VERSION`; the Dockerfile fetches the matching
  `socialhome.zip` at image-build time and the `install-integration`
  s6 oneshot syncs `/homeassistant/custom_components/socialhome/`
  against it on every boot. HACS isn't required, and a freshly-imaged
  HAOS without internet still comes up clean.
- **Discovery push.** The add-on declares the `socialhome` discovery
  service in `config.yaml` and the Python core pushes a payload to
  the Supervisor on boot — HA Core dispatches it straight to the
  integration's `async_step_hassio`.
- **Backup hooks (hot).** Supervisor `backup_pre` / `backup_post`
  call the SH server's `/api/backup/{pre,post}_backup` so the
  snapshot runs `PRAGMA wal_checkpoint(TRUNCATE)` before HA reads
  `/data` — no add-on downtime.
- **Watchdog** against `/healthz` so a hung process restarts
  automatically.
- **Ingress with streamed bodies** (`ingress_stream: true`) — the
  Supervisor hands POSTs through as a stream instead of buffering
  the full body (up to 200 MiB on a media upload) into RAM.
- **Least-privilege Supervisor token.** No `hassio_role: admin` /
  `auth_api: true` — the bootstrap resolves the HA owner via HA
  Core's `config/auth/list` WS command (through the existing HA
  proxy) instead of the Supervisor's admin-scoped REST `/auth/list`.
