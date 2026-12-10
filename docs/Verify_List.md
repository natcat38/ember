# Verify and Review list

Written 2026-10-02 during Build. Every known gap, deferred check and draft-copy decision from the Build PRs (#6–#26), in one place, so the Verify and Review stages start from a list, not from memory. Tick items off here, or move them to an issue.

## Needs Natalie

- [x] ~~Migration 0007 reaches production~~: the 2026-10-06 auto-deploy found no migrations left to apply. (Was: CI's deploy job applies pending migrations before each deploy, from #63; by hand: `npx wrangler d1 migrations apply DB --remote`. It adds the scheduler and button-lookup indexes from the improvement audit (#32, #33). A missing index only costs speed, but the daily read cap is the reason it exists.)
- [x] ~~Rate limiting on the free plan~~: the 2026-10-06 auto-deploy accepted the binding. Audit #34, built: `/api/*` allows 120 requests a minute per IP address through the Workers rate-limiting binding (`API_LIMIT` in `wrangler.jsonc`); the Telegram webhook is exempt. The code skips the limit when the binding is missing.
- [x] ~~Production Telegram bot~~: set up 2026-10-02 (#53), `@EmberNudgeBot`. To set it again (new token), run `powershell -ExecutionPolicy Bypass -File scripts\set-telegram.ps1` with the BotFather token on the clipboard: it sets `TG_BOT_USERNAME` (var in `wrangler.jsonc`) and the secrets `TG_BOT_TOKEN`, `TG_WEBHOOK_SECRET`, `TG_WEBHOOK_PATH` (see `.dev.vars.example`), and calls `setWebhook` with `secret_token` and `allowed_updates: ["message", "callback_query"]`.
- [x] ~~workers.dev subdomain~~: Natalie keeps `cron-telegram` (2026-10-02). (Was: rename `cron-telegram` before anyone installs the app (a rename breaks installed icons) and before the bot's link buttons go out (`APP_ORIGIN` in `wrangler.jsonc`).)
- [ ] **Slice 7 part 2: the 5-minute iPhone install test** (`Tech_Scope.md` §7), then the install nudge with the `#import=` handoff, or the agreed fallback.
- [ ] **Slice 14 device check**: phone and laptop show the same list after *Use Ember on another device* / *Sign in with a passkey*. Also look at Worker CPU time on a real sign-in (free plan: 10 ms).
- [x] ~~Onboarding~~: added as slice 16 and built (#29).
- [ ] **Onboarding calls to confirm** (#29): a second device needs a way past the first run, so step 1 has *"Already use Ember? Sign in"* (draft copy); the 2-minute starter ends with the usual *Take 5?* prompt; the reminder offer only has Telegram until web push (phase 3); the picked task shows in Today *and* in Inbox's *Needs sorting*, since it's still untriaged.
- [ ] **Draft copy to approve** (each is marked `ponytail:` or listed in its PR):
  - Save failure: *"This device isn't saving right now. Keep Ember open so nothing is lost."* (#7)
  - Reward: *Next step*, *Back to Today* (#12)
  - Hard-block form: *"Pick at least one day."*, *"End it after it starts."* (#14)
  - Lapse reset buttons *Reset them* / *Leave them*, and what "reset" means: the passed deadline is cleared (#13)
  - Telegram linking: *"Telegram isn't set up yet. Try again later."*, *"That didn't work. Try again in a moment."*, *"Linking Telegram needs a connection."*, *"Nudges go to Telegram."* (#20, #25)
  - Passkeys: *"Done. On your other device, open Ember, go to Settings, and choose Sign in with a passkey."* (#23)
  - Bot replies: expired link, bare `/start`, unlinked chat, over 500 characters, capture refused, other commands (#18)
  - Messages: morning with an empty Today, *"X and Y"* for two batched tasks (#16)
  - Telegram buttons: *"Moved to Fri 10 Oct."*, *"Okay, not today."*, *"Already removed."*, *"That's changed since. Open Ember to see where it stands."*, *"Snoozed until tomorrow, 08:00."* (#27). Also: should the overdue message keep its *Open today / Start a session* links beside *Reschedule / Done / Remove*?
  - Improvement audit fixes (#49, #54): overdue, *"Lab report was due yesterday and isn't marked done. Still relevant?"*, and for an older deadline *"Lab report was due Friday and isn't marked done. Still relevant?"* (2–6 days) and *"…was due 20 Sept…"* (a week or more); a batch of more than 3, *"A few deadlines are getting close: X, Y, Z, and 5 more. Want to start with X?"*, titles cut at 80 characters; the crash screen, *"Something went wrong"*, *"Your list is still on this device. Reload to carry on."*, *Reload*; the accessible name *"Reschedule <task title>"* on Shutdown's fallback date field (#52).
- [ ] **Product questions:**
  - Should a task complete by itself when its last step is ticked? (#12)
  - [x] ~~Overdue for yesterday's deadline~~: says *"was due yesterday"* (Natalie, 2026-10-02).
  - [x] ~~A journal line written before sign-in~~: kept. On joining a list with a different key, the browser re-seals its lines with the list's key; a day both have keeps both lines, the list's first (Natalie, 2026-10-02).
  - [x] ~~Status text twice~~: it isn't. The announcement copy is visually hidden (`.sr-only`); sighted users see the text once, screen readers hear it once. The "twice" was two copies in the DOM, which only the tests saw.
  - Should a Quick task rank without one triage tap? (#10)

- [x] ~~Web push keys~~: set 2026-10-02; the public key is committed and goes live with the next deploy. (Was: run `powershell -ExecutionPolicy Bypass -File scripts\set-vapid.ps1` once, commit the `VAPID_PUBLIC_KEY` line it writes into `wrangler.jsonc`, then deploy. Until then web push is offered as *"Web push isn't set up yet."*)
- [ ] **Phase 3 calls** (#37–#42):
  - The two new cat drawings, **asleep** and **by the door**, are draft art (`src/Cat.tsx`). The day's last step has no bigger moment yet.
  - Journal: there's no screen to read past entries (none is specified). Want one? A line still held for its first sync when Shutdown closes is lost.
  - Draft copy: the Flowtime switch labels and *Take a break*; *"That didn't load. Skip it this time."*; *"Web push isn't set up yet. Try again later."*; *"Your journal needs a connection the first time."*.
  - The first Reward shows the reminder offer and no unlock (onboarding stays as §7 says).
  - The Flowtime switch stays for the session's first minute; a Flowtime session counts as completed from 25 minutes.

- [ ] **Today step rows** (UI walk #10): a step row shows only the step, so an overdue *"Write the email"* doesn't say which task it's from. Show the task title as a dim second line? (Product call.)

## Verify (run the real thing)

- [x] ~~UI walk of every screen at 375 and 1440~~ (2026-10-02): 21 findings, 20 fixed (#56); #10 above is a product call.
- [ ] **iPhone, after the UI fixes (#56):** safe-area insets in the installed app (portrait and landscape notch); the status bar colour (`default` gives a light bar, not exactly oat); the capture sheet staying above the keyboard; the lost-tap fix on *Add a smaller step* with a finger; Focus on a short phone (iPhone SE, 667 px) still scrolls.
- [ ] **iPhone, new app icon** (#64): iOS keeps the icon from install time, so remove Ember from the Home Screen and add it again. First add a passkey (Settings, Data, *Use Ember on another device*) and sign in with it afterwards: the installed app has its own storage (ADR-0003), which removing it may delete.

- [ ] Touch drag-to-reorder on a real phone: now a grip handle with no hold (#71, after #69); Chromium e2e drives the touch path through DevTools, but iPhone Safari is still to feel. Mouse dragging in desktop Safari is unverified (Playwright's WebKit drops the row one place short). (#9)
- [ ] A screen-reader and keyboard pass over every screen. (Design_Direction §11)
- [ ] The Focus break's breathing circle moves for 5 minutes: check against WCAG 2.2.2, the same finding as A1. (#11)
- [ ] 320 / 375 / 414 / 768 px with no horizontal scroll on every screen.
- [ ] Desktop: Today and Focus side by side from 1180 px, built (#34). Use it on a real laptop: selection, Focus on the right, Inbox and Settings on the left.
- [x] **iPhone date pickers** (#60): Deadline and Pick a date open the native calendar from a tap. Natalie, 2026-10-07.
- [ ] **iPhone, fixes from the 2026-10-07 phone test (#66–#70):** Deadline while typing takes two taps, keyboard away then the calendar, with no jump; drag a step with a 250 ms hold; Settings shows Telegram as Linked soon after pressing Start in the bot; reopening after 30 minutes on a running session asks *Still on this step?*; the menu marks only the current page. Then Unlink (#72): Settings → Telegram → Unlink asks first and the row returns to *Not linked*; `/stop` in the bot says *Unlinked* and stops captures.
- [ ] **iPhone, touch and fit from the UX pass (2026-10-23, `ux-polish-2026-10-23/reports/ember.md`, batch 1).** Feel these on the phone, since emulation cannot: no grey flash on tap, and a colour change while a row, the *...* and play icons, a drawer item or the capture bar is pressed; no rubber-band bounce at the top or bottom of a page; a long press on a button selects nothing; a double tap on a control is two taps, not a zoom. In the Task view the step title is wider (about 222 px at 390) and the step's play button is gone below 480 px: *...* then *Start this step* starts it. The capture bar is 72 px tall: in Safari there is 12 px under the field, and in the installed app the home-bar inset takes its place, so check the field is not under the home bar. Empty Today shows the cat and one line, with *Sort a few from Inbox* only when Inbox holds something. In triage, *Not yet* and *Pick a date* are the same width.
- [ ] **iPhone, sticky header and Settings rows from the UX pass (2026-10-23, batch 2).** The header (menu, *Ember*, title) stays at the top while Inbox and Settings scroll, and nothing shows between it and the notch or Dynamic Island, in Safari and in the installed app. Tap a field near the top (Deadline, a step's rename) with the keyboard up: it does not land under the header. The *Offline* line sits under the header, not above it. Settings opens as short rows (*Quiet hours*, *Time zone*, *Hard blocks*, *Rewards*, *Data*) with a one-line summary; tapping one opens its controls. On a laptop at 1180 px or wider: *Today / Inbox / Settings* are tabs with no menu, *Wrap up the day* sits beside them, and beside Settings the right pane says *Pick a task to see it here.* instead of showing a task.
- [ ] **iPhone, a quieter Today and plainer words from the UX pass (2026-10-24, batch 3).** Today's rows are a checkbox and a title, with *...* the only other control; the menu offers *Start*, *Not today*, *Open task* and opens above the button near the bottom of the screen. The morning confirm is a thin strip (about 56 px at 390, 76 at 320), and the frog's *Start* is visible without scrolling. The frog's button says *Start*. First run: *Skip for now* (not *Close*), one button on the Today step, and the step prompt reads *What's the first small thing to do?* in the first run and in the Task view. First run now opens with the watching cat beside a visible *Welcome to Ember* (resolved 2026-11-09, ADR 0012): check on the iPhone that the cat looks unstretched.
- [ ] Phase 3 on the deployed app: the Lichess frame embeds on the real origin; a web push arrives on desktop Chrome and, after the install test, on iPhone; the tap opens the right screen with *Not now? Snooze*.
- [ ] **Web push CPU:** each push generates a P-256 key pair and runs ECDH (about 0.8 ms in Node). Check a real tick's CPU time against the free plan's 10 ms before more than a few users subscribe.
- [ ] **iPhone on iOS 16** (the newest an iPhone 8 or X gets): the row menu and the Task view menu open through the `data-open` fallback (`src/menu.ts`), rewards load, and an error shows the Reload screen. (#54)
- [ ] **Service worker** (#54): after one online visit, airplane mode and reopen shows the app; on a weak signal the cached shell appears within about 3 seconds.
- [ ] The phone back gesture: built (#33); check it on a real iPhone and Android. A reload opens on Today, so the first back press after a reload from a deeper screen may do nothing visible.

## Review (known code gaps)

- [x] ~~Silent foreign-id write~~: rejected as `foreign_id` (#31).
- [x] ~~Rules check-then-write window~~: closed with a rev guard row; the losing request gets a 503 and the client resends (#31).
- [x] ~~Re-parenting a step with smaller steps~~: refused as `bad_parent` server-side (#31).
- [x] ~~The scheduler had its own Telegram sender~~: folded into `telegram.ts` `botCall` (#27).
- [x] ~~The scheduler didn't pass `now`~~: it does on a day's first plan, so a user who links Telegram mid-day gets the day's messages at the next free slots (#28).
- [x] ~~The snooze slot math was copied into `worker/buttons.ts`~~: it now uses `core/messages.ts`'s exported slot helpers (#28).
- [x] ~~"Done today" reads `updated_at`~~: `done_at` (#32).
- [x] ~~Old hashed assets never evicted~~: each fresh page load drops the ones it no longer reaches (#33).
- [ ] **The pull has no paging**; fine for one person's list. (#15)
- [ ] **The ops ledger keeps rows 30 days** (retention prunes them); check that matches real retry behaviour. (#21)
- [ ] **`users.telegram_chat_id` scan**: the planning backlog drains 5 users a minute. (#24)
- [ ] `/code-review high --fix`, `/simplify`, `web-design-guidelines` (ROADMAP Review stage).
- [ ] **Snooze "tomorrow" is computed twice:** `src/push.ts` `tomorrowSlot` repeats `worker/buttons.ts` `snoozeTime("tomorrow")` (both on core slot helpers). Move `snoozeTime` into `core/messages.ts` and use it from both. (#42)
- [ ] **A push without a task** (morning, wrap-up, batches) shows no *Not now? Snooze* line. (#42)
- [ ] **Left open by the improvement-audit fixes** (#49–#54; `docs/Improvement_Audit.md`):
  - A device whose cookie was lost learns it on its next edit, not on an empty pull (the edit's reply carries `created: true` and the device re-uploads). (#51)
  - Two offline devices deferring different tasks the same day still resolve last-write-wins; the Telegram tap is atomic now. (#50)
  - A reload within 500 ms of typing in the capture field can drop the last characters. (#54)
  - A device with nothing local shows *Loading today.* for up to 2 s before first-run onboarding, because the session cookie is HttpOnly. (#54)
  - The iOS 16 menu fallback has no tap-outside-to-close. (#54)
  - `migrations/0001_init.sql` still says `days.deferred` holds chunk ids; task ids are stored too. An applied migration is never edited; Tech_Scope is correct. (#50)
