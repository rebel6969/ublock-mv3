# uBlock MV3

A Manifest V3 content blocker for current Chrome, built on uBlock Origin's own
static filtering engine.

Chrome no longer runs Manifest V2 extensions, and MV2 uBlock Origin has been
unpublished from the Web Store. This project compiles uBO filter lists into
Chrome's `declarativeNetRequest` format and ships uBO's real cosmetic-filtering
and scriptlet implementations, so you keep as much of uBO's behaviour as MV3
permits.

Derived from [uBlock Origin](https://github.com/gorhill/uBlock) by Raymond Hill.
Scriptlets and redirect resources are pinned to uBlock Origin 1.78.0.
GPL-3.0-or-later.

---

## Install

**You do not need Node, and there is no build step.**

1. Download `ublock-mv3.zip` from [Releases](../../releases) and unzip it.
2. Open `chrome://extensions`.
3. Turn on **Developer mode** (top right).
4. Click **Load unpacked** and select the unzipped folder.

Requires Chrome 121 or newer.

**Optional:** to run scriptlet filters you write yourself (`##+js(...)` in
Dashboard → **My filters**), open the extension's **Details** on
`chrome://extensions` and turn on **Allow user scripts**. Chrome requires that
switch before an extension may run code that is not part of its package. Filter
lists do not need it, and My filters shows a notice while it is off.

### Updating the extension

Download the new zip from [Releases](../../releases) and load it again.
Chrome does not auto-update extensions installed this way; that needs the
Chrome Web Store or an enterprise policy deployment.

This matters less than it sounds: **filter lists update inside the extension**
(see [Updating](#updating)), so the zip itself only changes when the
extension's own code does.

### Bring your uBlock Origin settings across

Dashboard → **Backup** → **Import from file**, and pick a backup exported from
uBO (uBO Dashboard → Settings → *Back up to file*). Configuration is stored in
uBO's own format, so backups move in both directions.

---

## What it does

Counts below describe the 1.0.36 reference snapshot; refreshing lists or changing
the selection changes the totals. Version 1.0.38 follows uBO 1.78.0's compact
domain-based URLhaus list, which can refresh in full within Chrome's rule limit.

| | |
|---|---|
| Network blocking | ~124,000 declarativeNetRequest rules |
| Cosmetic filtering | 175,848 site-specific + 47,541 generic selectors |
| Scriptlets | uBO's own library, 99.99% of filters covered |
| Filter lists | Updated in the browser — no rebuild |
| Import / export | uBlock Origin backup format, both directions |

### Updating

Click **Update all lists**. Every list refreshes in the browser; nothing needs a
rebuild.

Lists update one of two ways, because Chrome caps how many rules an extension
may rewrite at runtime (30,000) far below the size of a full filter set:

- **full** — the list is refetched and recompiled outright, as uBO does.
- **patched** — the list ships as a fixed baseline Chrome will not let an
  extension rewrite, so only the *differences* are applied: new rules are added
  and rules dropped upstream are switched off via `updateStaticRules`. Regex
  rules are the exception, because Chrome ignores `updateStaticRules` for them:
  Chromium's `RulesetMatcher` passes disabled ids only to its URL-pattern
  matcher, never to the regex matcher. So a patched list's regex rules (602 on
  this build) are dynamic rules from the start, and each update replaces the
  list's set outright.

Chrome restores a release's own list of enabled static rulesets every time you
install one, so lists you switched off are switched off again afterwards.

Patching draws on a 6,000-rule reserve for new rules, and Chrome lets an
extension switch off at most 5,000 static rules in total (measured on Chrome
154). Each patched list is updated **whole or not at all**: its dropped rules are
switched off only when all of its new rules fit, and lists are admitted
smallest change first, so one list that changed a lot cannot crowd out the
rest. A list whose changes do not fit keeps its previous update, or its
baseline, and the dashboard names it; installing a newer release, which ships
fresh baselines, picks those changes up. (Before 1.0.12 a list that did not fit
still had its dropped rules switched off without its new ones, which weakened
blocking: in October 2026 one malware list grew by 13,831 rules and every list
after it, EasyList included, lost rules it still had.)

### Site compatibility

`filters/site-fixes.txt` supplies a small set of packaged scriptlet filters for
javgg's alternate-player cursor capture, F4s ad-block detection and popups, and
Filecrypt's background-click ad tab. Normal video fullscreen and Filecrypt's
download helpers remain available. These filters do not need **Allow user scripts**.
For MV2 uBlock Origin, import the same file into **My filters** and apply changes.

---

## What MV3 costs you

Honest accounting, as measured on that list snapshot.

**2,181 filters (1.9%) cannot be expressed in MV3:**

| Count | Reason |
|---|---|
| 581 | Rejected by uBO's DNR compiler: options with no DNR form, e.g. `$replace=` (rewriting response bodies) and `$urlskip=` |
| 568 | Otherwise incompatible with declarativeNetRequest |
| 413 | `domain=` entity wildcards (`example.*`) |
| 253 | `removeparam`/`csp`/`permissions` exceptions, regex `removeparam`, `strict1p`/`strict3p` |
| 150 | `ipaddress=`: DNR cannot match on IP addresses |
| 119 | Regex filters RE2 cannot compile |
| 74 | `header=` |
| 15 | Redirect filters naming a resource uBO 1.77.4 does not ship (e.g. `didomi-loader`), or `redirect=none` |
| 8 | Invalid filters |

Where a list ships its own MV3 rewrite of such a filter, that rewrite is used.
List maintainers put RE2-safe versions of lookaround regexes and similar in
`!#if ext_ubol` sections for uBO Lite. Lists are otherwise resolved as uBO MV2
resolves them, so this extension takes those sections for its network rules
(`src/lib/ubol-compat.js`), but only sections that purely block. A section
holding an exception, an in-page filter or a modifier is uBO Lite's stand-in
for something this extension already does the MV2 way, so it is skipped. On
this build that adds 54 filters. One of them is what blocks the pop-under
script on yts.vg, whose MV2 filter uses a `(?=` lookahead.

Popup filters (`$popup`, `$popunder` and the `no-popups` switch) work as in uBO.
DNR cannot express "a tab another page opened", so ubo-core's DNR compiler drops
them without an error. The service worker runs them instead, through uBO's own
engine and following uBO's tab.js (`src/lib/popup-filters.js`). It closes a
popup whose URL matches, and closes the opener when the opener turns out to be
the ad. It spares a tab opened for a link you clicked yourself, and pages on
whitelisted sites. That is 6,211 filters, which load in about 60 ms the first
time a page opens a tab. One difference from uBO: `$all` filters (malware and
phishing hosts) also apply to popups, but DNR already blocks those pages in any
tab. So such a popup shows Chrome's blocked page instead of being closed.

Redirect filters (`redirect=`, `redirect-rule=`) otherwise work, as in uBO Lite:
matching requests are answered with uBO's own stand-ins (`noop.js`,
`google-ima.js`, `1x1.gif`, ...), shipped in `web_accessible_resources/` with
`use_dynamic_url`, so pages cannot probe for the extension. A page whose own
request is redirected can still see the stand-in's `chrome-extension://` URL.

Also missing, and not fixable:

- **No request logger.** `onRuleMatchedDebug` only fires for unpacked extensions.
- **No dynamic filtering matrix.** It needs per-request rule evaluation, which
  MV3 removed.
- **`no-large-media`, `no-strict-blocking`, `no-scripting` switches** have no DNR
  equivalent. The dashboard marks each unsupported rather than ignoring it.

---

## Build it yourself

Only needed to customise the list selection or bake in your own configuration.

```bash
npm install
pip install google-re2      # validates regex against Chromium's 2KB budget
npm run vendor              # fetch uBO's scriptlet library
npm run build:all           # -> extension/
```

Then load `extension/` unpacked.

### Using your own uBlock Origin configuration

```bash
cp ~/Downloads/my-ublock-backup_2026-09-16.txt config/my-config.json
npm run build:all
```

> **Privacy.** A uBO backup lists every site you have disabled blocking on —
> effectively a slice of browsing history — plus any personal filters. It is
> baked into the built extension. `config/my-config.json` and
> `my-ublock-backup_*.txt` are git-ignored, the build prints a loud warning when
> it uses one, and CI refuses to publish such a build. **Do not share a build
> made from your own config.**

To cancel a list's cosmetic filter for yourself only, put the uBO exception in
`config/my-overrides.txt` (git-ignored), e.g. `www.youtube.com#@#.some-element`.
My filters cannot do this: their `#@#` lines are not applied at runtime, so the
exception has to be compiled in with the lists.

Without a personal config the build uses `config/default.json`, which mirrors
uBO's default list selection and contains no personal data.

`npm install` and `npm ci` apply parser compatibility patches through
`tools/patch-ubo-core.mjs`. The 1.76.4 selector guard rejects `[data-ad]div`
while keeping `[data-ad] div` valid. The 1.76.6 adaptation accepts hostname/path
targets for scriptlets, including exclusions. Packaged lists and My filters
match these targets against the hostname and pathname, with paths treated as
case-sensitive prefixes; regex targets can also include a path. Query strings
and fragments do not participate in path matching.

The published `@gorhill/ubo-core` 0.1.30 predates these changes. Each install
patch checks the exact source shape and accepts an already-patched copy;
`verify` checks selectors, path parsing, exclusions and both generated lookup
forms. Retire the patches when the published engine includes the changes.

### Useful commands

The extension version comes from `package.json` for local builds, CI artifacts
and releases. Rebuilding does not increment it. Advance it with
`npm version <next-version> --no-git-tag-version`, which also updates the lockfile,
then release the matching `v<version>` tag. A different `EXT_VERSION` or release
tag is rejected, so the installed folder and GitHub package stay in sync.

```bash
npm run verify              # structural and behavior checks on the built extension
npm run check:regex         # every regexFilter against real RE2
npm run check:regexmem      # against Chromium's 2KB compiled-memory budget
node tools/measure-split.mjs        # per-list rule cost
node tools/inspect-list.mjs KOR-1   # explain one list's compilation
```

---

## How it works

```
filter lists ──> @gorhill/ubo-core ──> declarativeNetRequest rules
                                   ├─> cosmetic filters ──> sharded by hostname
                                   └─> scriptlets ──> uBO's library, per world
```

**Network rules.** Compiled by uBO's own engine, not a homegrown converter.
Split between static rulesets (large lists, patched at runtime) and dynamic rules
(everything else, replaced outright). Static lists' regex rules are dynamic too,
because Chrome cannot switch off a static regex rule. Popup filters run in the
service worker on uBO's engine.

**Cosmetic filters.** Site-specific filters (~29 MB) are sharded by hostname
(FNV-1a, 64 shards) and served per page by the service worker; a page load
touches one shard. Generic filters work the way uBO does it: a small in-page
surveyor hashes the page's class and id names and injects only the selectors
keyed on names actually present, plus the few thousand "highly generic"
selectors that have no key. uBO's procedural engine is injected only into frames
that have procedural filters.

**Scriptlets.** Must run before the page's own scripts, which rules out a message
round-trip. They are registered once per world (MAIN and ISOLATED) for all pages,
and each page looks its own hostname up in a compact, hash-bucketed table (uBO
Lite's layout). An earlier design registered scripts scoped to each hostname —
130 registrations carrying 49,615 match patterns — and Chrome keeps every
registered pattern in every renderer process: measured on 8 real sites that cost
~150 MB, growing with each open tab. Now: 2 registrations, 4 patterns.

Some scriptlets act later than document_start: uBO's clipboard guard, on every
site, installs its traps on the first mouse move, after the page's scripts have
run. A page can redefine a global by then. Punjab National Bank's internet
banking declares its own `function Map()`, which made the guard throw instead of
installing. So the MAIN bundle captures `Map`, `WeakMap` and `Proxy` before any
page script, and the shared trap helper uses only those (`NATIVE_CTORS` in
`tools/emit-scriptlets.mjs`). The build tests it with a page-declared `Map`,
including a control without the fix that has to fail. The few other upstream
scriptlet defects patched the same way are listed in `SCRIPTLET_FIXES`.

**My filters.** Compiled in the browser with uBO's engine whenever you save:
network filters become dynamic rules, cosmetic filters join the per-page answer,
and scriptlet filters are registered through `chrome.userScripts`.

### Invariants the build enforces

Each of these fails silently if broken, so each is checked mechanically:

1. **Preprocessor env** (`tools/lib/env.mjs` → `src/lib/env-runtime.js`) — a
   missing token makes `!#if` blocks evaluate false and whole sections vanish
   with no error. This once cost list `KOR-1` all 3,987 of its filters.
2. **Hostname sharding** (`shardOf`) — build and runtime must agree or cosmetic
   lookups miss. Asserted across 20,000 hostnames.
3. **Regex validity** — one pattern RE2 cannot compile makes Chrome reject the
   entire ruleset and refuse to load the extension.
4. **Regex memory** — a pattern can be valid RE2 and still exceed Chromium's 2KB
   compiled budget, in which case Chrome silently skips the rule.
5. **Rule properties** — ubo-core attaches internal keys (`_warning`,
   `__modifier*`); `updateDynamicRules` rejects the entire batch on any unknown
   property.
6. **Match patterns** — one invalid pattern makes `registerContentScripts()`
   reject every script, disabling all scriptlets while the extension still looks
   healthy.
7. **Shipped contents** — build-only data (scriptlet shards) and retired files
   must not ship. Only the redirect stand-ins are web-accessible, behind
   `use_dynamic_url`, so pages cannot probe for the extension's files.
8. **`ext_ubol` selection** — the MV3 rewrites taken from lists must only add
   blocking. A fixture with known answers checks that sections holding an
   exception, a modifier, `badfilter`, an unparseable option or an in-page
   filter are skipped whole.
9. **No regex in static rulesets** — Chrome cannot switch one off, so a regex
   filter removed upstream would keep blocking until the next release.
10. **Popup engine** — it shares module state with the DNR compiler, so loading it
    must leave the compiler's output byte-identical. It is checked against known
    answers from the shipped data: a listed host as a popup is closed, the same
    URL as an ordinary request is not, and an unlisted host is not.
11. **Optimizely URL-change subscriptions** — resubscribing while another script
    wraps history must preserve that wrapper, call the native methods once and
    notify only active subscribers. The packaged stand-in is exercised in a VM.

---

## Chrome's declarativeNetRequest limits

Read from the live API on Chrome 152, and matching the values compiled into
`chrome.dll`:

```
GUARANTEED_MINIMUM_STATIC_RULES         30,000
MAX_NUMBER_OF_DYNAMIC_RULES             30,000
MAX_NUMBER_OF_UNSAFE_DYNAMIC_RULES       5,000
MAX_NUMBER_OF_SESSION_RULES              5,000
MAX_NUMBER_OF_REGEX_RULES                1,000
MAX_NUMBER_OF_STATIC_RULESETS              100
MAX_NUMBER_OF_ENABLED_STATIC_RULESETS       50
```

`MAX_NUMBER_OF_DYNAMIC_AND_SESSION_RULES` (5,000) is **deprecated** — the schema
states "There is no longer a combined limit". The widely-repeated 5,000 dynamic
limit is out of date.

---

## Credits

[uBlock Origin](https://github.com/gorhill/uBlock) by Raymond Hill and
contributors. The filtering engine (`@gorhill/ubo-core`), the scriptlet library
and the redirect resources are uBO's work, used under GPL-3.0.

Filter lists belong to their respective maintainers.
