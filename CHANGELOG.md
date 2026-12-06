# Changelog

What changed, newest first. The pack tracks `NousResearch/hermes-agent@main`; every release names the
revision its figures were measured against. Coverage is `matched / reference` per surface — a text pack
cannot carry array- or object-valued entries, so the Desktop ceiling is 5,517 of 5,521 keys.

## 1.2.17 — 2026-12-06

- **Resync against `main` @ `a58c96e7`**: upstream (2026-12-05→06) redesigned the Connections Messaging tab with two-column cards and 640px platform sheets (set-up sections, filter, clear/unlink confirmations, waiting chips), let Settings create, edit and delete custom personalities — refusing where the backend is older or a package manager owns the config —, added a floating agent-identity chip to Portal chats (HADESK-397), rebuilt the shell gateway menu with per-device actions, agent grouping and ordering, paged sidebar project chats 25 at a time (HADESK-355), seeded the durable composer status stack (background task, subagent and session-branch rows), and gated backend updates on active work with a pre-flight check, a waiting window, cancel/force controls and update-when-idle (HADESK-425). 90 new text keys translated on desktop; 0 stale; 0 value-only rewrites.
- **Core (100.0% — 3,541/3,541)**: unchanged — no `locales/en.yaml` commits since `e3f17445` (verified by path).
- **TUI (100.0% — 1,451/1,451)**: unchanged — no `ui-tui/src/i18n` commits since `e3f17445` (verified by path; EN emit diff also shows zero value changes).
- **Desktop (99.9% — 6,014/6,021)**: 90 new text keys translated — the `chatAgentChip` pair (`hideAgentName`/`showAgentName`), `desktop.stopRetry`, the messaging-redesign block (`messaging.clearConfirmDesc`/`clearConfirmTitle`/`clearSearch`/`emptyBody`/`emptyQuery`/`emptyTitle`/`filter`/`filterShow`/`manage`/`noChanges`/`setUp`/`turnOn`/`waitingChip`, the relay-link confirmation pair `messaging.relayLink.unlinkConfirmDesc`/`unlinkConfirmTitle` and the section headers `messaging.sections.notSetUp`/`setUp`), the update-all gate (`settings.connections.updateAllConfirmDesc`/`updateAllConfirmTitle`/`updateSkippedTargetChanged`), the 24-key custom-personality CRUD family (`settings.personalities.*` incl. `errors.nameInvalid`/`nameRequired`/`nameTaken`/`promptRequired`), the nine new gateway-menu entries (`shell.gatewayMenu.address`/`collapseAgentsFor`/`deviceActions`/`expandAgentsFor`/`openInSettings`/`ordering`/`reconnectDevice`/`troubleshootConnection`/`viewActivity`), `sidebar.loadOlder`, the status-stack sextet (`statusStack.backgroundTask`/`subagent` and `statusStack.coding.branchInFolder`/`mainLane`/`sessionBranches`/`sessionBranchesTitle`) and the 27-key update-wait family (`updates.wait.*`); 0 stale keys dropped. The 7 remaining untranslated entries are the known array/object leaves (`composer.followUpPlaceholders`, `composer.newSessionPlaceholders`, `composer.portalPlaceholders`, `intro.custom`, `settings.backup.keeps`, `settings.backup.replaces`, `sidebar.projects.branchOff`) a text-only pack must not carry.
- Desktop placeholder reference regenerated at `a58c96e7` (853 keys with placeholders out of 6,014); `tools/verify_pack.py --ref main`: **PASS** — 0 errors, 0 unknown keys, 0 placeholder divergences; `hermes plugins validate`: **Validation passed**.

## 1.2.16 — 2026-12-05

- **Resync against `main` @ `e3f17445`**: upstream (2026-12-04→05) rebuilt the Portal composer (single-row growth, one-click mic dictation, Talk strip, wake word, attachment tips), moved the Command Center into the Settings Usage and System pages, added settings search in the rail menu and on long Settings pages, marked MoA slots whose provider is not connected, surfaced how many tool calls a group-chat record left out and full-output preview/expand strings, told users when a real browser profile cannot be copied, flagged restart-required plugin installs, said which scheduled results the empty Inbox collects, paused transferred routines on the cloud agent, and described the redesigned pages with one-line `pageDescriptions` blurbs. 84 new text keys translated on desktop; 0 stale; 4 value-only rewrites.
- **Core (100.0% — 3,541/3,541)**: unchanged — no `locales/en.yaml` commits since `ff032cf9`.
- **TUI (100.0% — 1,451/1,451)**: unchanged — no `ui-tui/src/i18n` commits since `ff032cf9`.
- **Desktop (99.9% — 5,924/5,931)**: 84 new text keys translated — the whole dictation/Talk-strip block (`composer.dictate`/`cancelDictation`/`dictationStarted`/`dictationCanceled`/`dictationAdded`, `composer.announceListening`/`announceTalking`/`hermesListening`/`hermesTalking`/`hermesMuted`, `composer.wakeWordHint`/`wakeWordLabel`, `composer.voiceOptions`/`voiceSettings`/`voiceConversationEnded`/`stopAnnouncement`, `composer.talkToHermes`/`messageHermes`/`sessionControls`/`moreOptions`/`stopAndSend`/`queuedForRun`/`changeModel`, `composer.addFilesOrLinks`/`attachTipSimple`/`attachTipAdvanced`/`filesAndPhotos`/`link`/`fileAdded`/`hermesWorking`), the Command Center relocation labels (`commandCenter.activeChats`/`agentLabel`/`allAgents`/`logs`/`portalBilling`/`status`/`thisDevice`/`troubleshooting`/`versionLabel`), the eight `pageDescriptions.*` one-liners, the settings-search family (`settings.search.menuLabel`/`menuPlaceholder`/`appearancePlaceholder`/`advancedPlaceholder`/`agentPrefix`/`noResults`/`searchAll`) and `settings.nav.usage`/`nav.system`, the tool-call preview strings (`assistant.tool.loadFullOutputFailed`/`loadingFullOutput`/`notRecordedCalls`/`previewSummary`/`previewSummaryUnknown`/`retryLoadFullOutput`/`showAllOutput`) plus `assistant.thread.pinPrompts`/`unpinPrompts`, the MoA connectivity pair (`settings.model.moaNotConnected`/`moaOpenProviders`), the subagent-route context trio (`settings.model.subagents.routing.contextLabel`/`contextStandard`/`contextExtended`/`contextHint`), the browser-real-profile notices (`settings.toolsets.browserRealProfile.unavailable`/`unavailableNoProfile`), the transfer-pause notice (`settings.backup.routinesPaused`) and the remote-config refusal (`settings.backup.unavailableHere`), the plugin restart-required quartet (`skills.plugins.restartRequired`/`restartRequiredBanner`/`restartRequiredTip`/`restartRequiredToast`) with `settings.plugins.installModal.runInBackground`, the update-track pair (`updates.latestBodyBackendAhead`/`latestBodyBackendTrack`), `shell.modelOptions.extendedContext`, `desktop.steerAttachmentsIgnoredBody` and `notifications.errors.errorPage`; 0 stale keys dropped; 4 value-only rewrites — `commandCenter.sectionEntries.system.detail` ("restart/update" → "diagnostics"), `inbox.emptyDesc` (the Inbox now explains per-profile delivery: check the job's delivery settings and recent runs in Scheduled jobs), and `settings.billing.sections.usage` + `settings.billing.usage.title` ("Usage" → "Plan limits" → **Limites do plano**). The 7 remaining untranslated entries are array/object leaves a text-only pack must not carry (`composer.followUpPlaceholders`, `composer.newSessionPlaceholders`, the new `composer.portalPlaceholders`, `intro.custom`, `settings.backup.keeps`, `settings.backup.replaces`, `sidebar.projects.branchOff`).
- Desktop placeholder reference regenerated at `e3f17445` (836 keys with placeholders out of 5,924); `tools/verify_pack.py --ref main`: **PASS** — 0 errors, 0 unknown keys, 0 placeholder divergences; `hermes plugins validate`: **Validation passed**.

## 1.2.15 — 2026-12-04

- **Resync against `main` @ `ff032cf9`**: upstream (2026-12-03→04) removed the in-tree MCP catalog (REST/CLI stubs and the desktop/web consumers), warned that a self-hosted sign-in can admit more than one account (everyone acts as the owner), refused `/yolo` in every shared-session shape, fixed the long-transcript downward hard stop (localized "Show newer" button), renamed the System theme option to Auto, and rewrote a family of startup tips and debug notices around the new MCP commands and log locations. 5 new text keys translated across two surfaces; 13 stale keys dropped; 28 value-only rewrites — including 18 core rewrites the windowed audits had never caught.
- **Core (100.0% — 3,541/3,541)**: 2 new keys translated — `gateway.yolo.admin_only` and `gateway.yolo.shared_refused` (the shared-chat refusal, no placeholders); 18 value-only rewrites: `gateway.debug.full_logs_hint` (now `hermes debug share --nous`, private storage), `gateway.debug.local_refused` (now `/debug upload`), `slash.debug.description` (report carries versions/config keys/error counts, no log text; the privacy notice precedes `/debug upload`), `gateway.fast.status` (usage enum gained `auto|cold|ultrafast`), and 14 startup tips realigned to the commands they advertise — `t072` (`hermes mcp-serve`), `t098` (`browser.headed`), `t115` (`browser.user_data_dir`), `t116` (`browser.chromium_args`), `t181` (Camofox is a plugin now: `hermes plugins install camofox`), `t182` (`browser_exec`), `t183` (`browser.dialog_policy`), `t184`–`t186` (`hermes mcp add --url --auth oauth` / `hermes mcp configure` / `hermes mcp test`, retiring the removed catalog picker), `t244` (idle dirty worktrees archive first, restorable with `hermes worktree restore`), `t249` (interrupts land in `agent.log`, view with `hermes logs`; `HERMES_DEBUG_INTERRUPT=1` for the trace), `t262` (`browser.auto_local_for_private_urls`), `t275` (`hermes import-agent openclaw`, retiring `hermes claw migrate`). 0 stale.
- **TUI (100.0% — 1,451/1,451)**: no new or stale keys; 2 value-only rewrites — `chatBits.todo.incompleteOther` cites the literal `in_progress` status, and `slashCmd.ops.browser.usage` drops the retired `use` option from the enum.
- **Desktop (99.9% — 5,840/5,846)**: 3 new text keys translated — `assistant.thread.showNewer` (the transcript downward-paging button), `settings.gateway.webAccess.multiAccount` (the function leaf renders as `{0}`-interpolated warning text) and `settings.gateway.webAccess.multiAccountDocs` (the docs-link label); 13 stale keys dropped with the MCP catalog — the paired hosted/local connector-card family (`connectorsPage.card.alsoLocal`/`hostedTwin`/`kindCatalog`/`verb.install`, `connectorsPage.dialog.waysTitle`/`wayHosted`/`wayNotConnected`/`bothOn`/`turnOffLocal`, `connectorsPage.tools.notInstalledBody`) and `settings.mcp.catalogLoading`/`catalogInstallFailed`/`catalogEnvRequired`; 8 value-only rewrites — `composer.commandDescs./debug` and `composer.commandDescs./browser` (drops `use`), `settings.modeOptions.system.label` ("System" → "Auto" → **Automático**), `notifications.errors.elevenLabsNeedsKey`/`openaiTtsNeedsKey`/`gatewayAuthFailed` (the new copy points at Settings → Keys and re-sign-in instead of citing env-var names), `assistant.thread.errorCodes.upstream_blocked.body` (firewall refused the request before the model; switch provider or set a custom User-Agent), and `settings.appearance.installPlaceholder` (`publisher.extension` — an extension identifier is a literal, not translatable text). The 6 remaining untranslated entries remain the known array/object leaves (`composer.followUpPlaceholders`, `composer.newSessionPlaceholders`, `intro.custom`, `settings.backup.keeps`, `settings.backup.replaces`, `sidebar.projects.branchOff`) a text-only pack must not carry.
- **Value-only audit method**: this round replaced the windowed EN diff with a bidirectional marker audit over the full emitted English catalogs at `ff032cf9` — every key on all three surfaces compared on language-neutral tokens (slash commands, `hermes` subcommands, env vars, dotted settings, snake_case tool names, backticked snippets, URLs), plus pipe-separated enum lists and `hermes` bigrams. It surfaced the 18 core tip/notice rewrites above, whose English values had been rewritten upstream as early as 2026-11-23 and which no key-window diff had ever flagged (keys and placeholders stayed identical across the rewrites).
- Desktop placeholder reference regenerated at `ff032cf9` (817 keys with placeholders out of 5,840); `tools/verify_pack.py --ref main`: **PASS** — 0 errors, 0 unknown keys, 0 placeholder divergences; `hermes plugins validate`: **Validation passed**.

## 1.2.14 — 2026-12-03

- **Resync against `main` @ `403e2102`**: upstream (2026-12-02→03) shipped the Desktop free-plan limit recovery overlay (`freePlanLimit.*`, including the function leaves that now render as `{0}` text), the background pre-staging of packaged updates (`settings.about.prestage*`, `updates.restartToUpdate`/`updateStagedReady`/`updatePreparingBackground`), the redesigned Portal sidebar status/rollup/popover labels (`sidebar.row.status*`/`popover*`/`sr*`/`rollup*`/`taskStatus*`), and the per-profile no-provider error line in the core CLI (`shared.no_provider_for_profile`). 35 new text keys translated across two surfaces; 0 stale keys; 2 desktop value-only rewrites.
- **Core (100.0% — 3,539/3,539)**: 1 new key translated — `shared.no_provider_for_profile` (`{profile}`×2 and `{config_path}` preserved exactly, with the `hermes -p {profile} model` command intact).
- **TUI (100.0% — 1,451/1,451)**: unchanged — no `ui-tui/src/i18n/en` commits since the 1.2.13 sync.
- **Desktop (99.9% — 5,850/5,856)**: 34 new text keys translated — the whole `freePlanLimit` block (title, body, status, viewPlans, sendWhenResets, sendsAt, welcomeBack, sendPrompt; `{0}` preserved on the three time-rendered leaves), the pre-stage settings trio, the three update-flow CTAs, and the 20 sidebar row status/popover/screen-reader/rollup labels (`{0}` preserved on the 11 count-rendered leaves, as on the 3 time-rendered `freePlanLimit` leaves); `onboarding.copyAuthCode` and `onboarding.pasteAuthCode` retranslated to the new PKCE callback-URL wording (the browser may not return automatically; the full callback URL can be pasted too). The 6 remaining untranslated entries remain the known array leaves (`composer.followUpPlaceholders`, `composer.newSessionPlaceholders`, `intro.custom`, `settings.backup.keeps`, `settings.backup.replaces`, `sidebar.projects.branchOff`) a text-only pack must not carry.
- **Value-only audit since `d3fc37d0`**: the 2 rewrites above are the only English value changes to existing keys on any surface (read from the `en*.ts`/`en.yaml` deltas of `d3fc37d0..403e2102`).
- Desktop placeholder reference regenerated at `403e2102` (820 keys with placeholders out of 5,850); `tools/verify_pack.py --ref main`: **PASS** — 0 errors, 0 unknown keys, 0 placeholder divergences; `hermes plugins validate`: **Validation passed**.

## 1.2.13 — 2026-12-02

- **Resync against `main` @ `d3fc37d0`**: upstream (2026-12-01→02) shipped the redesigned Desktop "simplified agents" surface with its feedback flow, a first-run setup guide, the gateway shell menu, provider disconnect/sign-out flows and revocation-failure notices, plugin update checks in the skills panel, the new session-continuation viewer lines and the plan-usage multiplier-basis wording that retired the old "large model" notices. 106 new text keys translated across the three surfaces; 12 stale keys dropped; 3 value-only rewrites.
- **Core (100.0% — 3,538/3,538)**: 3 new keys translated — `cli.viewer_turn.continued_elsewhere`, `cli.viewer_turn.continued_on` (`{surface}` preserved) and `plan_usage.basis_line` (`{model}` preserved); 6 stale keys dropped (the retired `plan_usage.large_notice*` family and `plan_usage.level_top_tier`); `cli.secret.sudo_received` retranslated to the new sudo-privacy wording (kept in memory, passed to sudo, not to the model).
- **TUI (100.0% — 1,451/1,451)**: 2 new keys translated — `pickers.model.plan.basis` (`1× = preço do {0}`) and `pickers.model.plan.free`; 3 stale keys dropped (`plan.largeFootnote`, `plan.levels.free`, `plan.levels.top_tier` — replaced upstream by the multiplier-basis wording).
- **Desktop (99.9% — 5,816/5,822)**: 101 new text keys translated — boot webapp steps, session-owner conflict dialog, the full `firstRun.guide` block, inbox counters (`{0}` preserved), keybind actions, the `messaging.catalog` function leaves now that they render as text, model-picker usage tips, the Qwen OAuth discontinuation notice, session-title notices, the appearance-redesign toggles, provider disconnect/sign-out flows with remote-revocation failures, the gateway shell menu, the prompt-cache live title, the whole `simplifiedAgents` block, skills scope hints and plugin-update strings, and pane resizing; 3 stale keys dropped (`modelPicker.largeFootnote`, `usageLevels.free`, `usageLevels.top_tier`); `prompts.sudoDesc` and `settings.appearance.introSplashDesc` retranslated to the new English meanings. The 6 remaining untranslated entries are the known array leaves (`composer.followUpPlaceholders`, `composer.newSessionPlaceholders`, `intro.custom`, `settings.backup.keeps`, `settings.backup.replaces`, `sidebar.projects.branchOff`) a text-only pack must not carry.
- **Value-only audit since `e0316cae`**: the 3 rewrites above are the only English value changes on any surface — the earlier command renames (`/billing topup|upgrade`, `/backup …`, `/reload mcp`, `/platforms`, `/goal`, `/help`, `/verbose …`, `/statusbar …`, `/pet hatch`) landed in 1.2.10–1.2.12 and were re-verified as already present.
- Desktop placeholder reference regenerated at `d3fc37d0` (806 keys with placeholders out of 5,816); `tools/verify_pack.py --ref main`: **PASS** — 0 errors, 0 unknown keys, 0 placeholder divergences; `hermes plugins validate`: **Validation passed**.

## 1.2.12 — 2026-12-01

- **Resync against `main` @ `e0316cae`**: upstream commit `e0316cae` (2026-12-01, *warn home channels before a Nous Portal sign-in expires*) added one new core key. Additive only — no existing translation changed, 0 stale keys, no value-only edits (EN patch audited).
- **Core (100.0% — 3,541/3,541)**: 1 new key translated — `gateway.nous_grant.expiring`, the gateway notice that warns home channels before the Nous Portal OAuth grant expires, with the `{when}`/`{days}` placeholders and the `hermes auth add nous --type oauth` renewal command preserved exactly.
- **TUI (100.0% — 1,452/1,452)** and **Desktop (99.8% — 5,718/5,730)**: unchanged — no `ui-tui/src/i18n/en` or `apps/desktop/src/i18n` commits since the 1.2.11 sync. The 12 Desktop entries left untranslated remain the known non-text leaves (arrays/functions) a text-only pack must not carry.
- `tools/verify_pack.py --ref main`: **PASS** — 0 errors, 0 unknown keys, 0 placeholder divergences; `hermes plugins validate`: **Validation passed**.

## 1.2.11 — 2026-11-30

- **Resync against `main` @ `ebab838d`**: upstream commits `c86c9fa4` + `ebab838d` (2026-11-30, *an Inbox for scheduled-job results in Desktop and Web, continuable in place* / *answer the review*) added a new Desktop `inbox` page, its notification kind and its sidebar nav entry. Additive only — no existing translation changed, 0 stale keys.
- **Desktop (99.8% — 5,718/5,730)**: 15 new text keys translated — the `inbox` page copy (`title`, `loading`, `loadFailed`, `emptyTitle`, `emptyDesc`, `running`, `unread`, `noPreview`, `refresh`, `refreshing`, `markReadFailed`, `newResultsBody`), the notification kind `settings.notifications.kinds.inbox.label`/`.description`, and `sidebar.nav.inbox`. The 12 remaining untranslated entries are non-text leaves a text-only pack must not carry: the 10 known arrays/functions plus the 2 new function-valued Inbox leaves (`inbox.unreadCount` and `inbox.newResultsTitle`, both `(count) => …`).
- **Core (100.0% — 3,540/3,540)** and **TUI (100.0% — 1,452/1,452)**: unchanged — upstream added and dropped nothing on these surfaces (no `locales/en.yaml` or `ui-tui/src/i18n/en` commits since the 1.2.10 sync).
- New keys carry no placeholders; `tools/verify_pack.py --ref main`: **PASS** — 0 errors, 0 unknown keys, 0 placeholder divergences; `hermes plugins validate`: **Validation passed**.

## 1.2.10 — 2026-11-29

- **Resync against `main` @ `78813861`**: the upstream slash-command refactor (28–29/11) retired the folded and legacy command names, reworded the billing flows, surfaced the prompt-cache state in the status bars and `/usage`, retired `/heartbeat` into `/loop`, and moved DingTalk/Feishu/WeCom/Weixin out of core into plugins.
- **Core (100.0% — 3,540/3,540)**: 35 new keys translated (mute toggle, `/resume` listing footers, `/billing` usage and outage replies, prompt-cache labels, `/reload` and `/backup` usage, the retired-name notice, folded-command descriptions); 72 stale keys dropped (47 from the slash refactor and the platform-plugin extraction, 25 from `/heartbeat`); 55 existing values resynced to the new command names (`/billing topup|upgrade`, `/reload mcp|skills`, `/resume`, `/platforms`, `/goal`, `/help`, `/backup snapshot|export|import`, `/verbose focus`, `/statusbar battery|indicator`, `/pet hatch`), including the `nav_next`/`nav_prev` placeholder fix (`/{command} {page}`).
- **TUI (100.0% — 1,452/1,452)**: 7 new keys (retired notice, `/reload` usage, prompt-cache usage lines and status badges, `/billing` usage); 26 existing values resynced to the new command names. Key-based checks cannot see value-only changes on any surface — these were caught by auditing the upstream `en/` patches.
- **Desktop (99.8% — 5,703/5,713)**: 5 new text keys (prompt-cache status-bar labels, cold title and toggle; the `/backup` usage notice); 8 stale keys dropped (7 folded `commandDescs` + `/heartbeat`); the `usage_window` error body now names `/billing topup`. The 10 remaining untranslated entries are non-text leaves a text-only pack must not carry — the 9 known arrays/functions plus the new function-valued `shell.statusbar.promptCacheLiveTitle`.
- `tools/verify_pack.py --ref main`: **PASS** — 0 errors, 0 unknown keys, 0 placeholder divergences; `hermes plugins validate`: **Validation passed**.

## 1.2.9 — 2026-11-28

- **Semantic resync against `main` @ `09599f09`**: upstream commit `09599f09` (2026-11-27, *keep 5m chats warm between messages, compact them at the edge*) reworded the English value of `gateway.context.cache_tier_pending` — the tier rule is now "5m until the 5-minute cache first expires, then 1h", no longer "until the first pause over 5 minutes". The pt-BR value now reads *Nível: 5m até o cache de 5 minutos expirar pela primeira vez, depois 1h.*, mirroring the bundled `pt` locale.
- **Value-only change**: no key was added or dropped, so key-based drift/verify checks cannot flag it; caught by auditing the upstream `locales/en.yaml` patch. `gateway.context.cache_warming_off` was audited too and already matches the current English meaning (*missed twice*).
- **Core (100.0% — 3,577/3,577)**, **TUI (100.0% — 1,445/1,445)** and **Desktop (99.8% — 5,706/5,715)**: key counts unchanged; `tools/verify_pack.py --ref main` passes with 0 errors, 0 unknown keys and 0 placeholder divergences.

## 1.2.8 — 2026-11-27

- **Resync against `main` @ `5fed6742`**: upstream commits `1bcd1171` + `5fed6742` (2026-11-26, *list catalog platforms that are not installed and install them on pick* / *offer only official and verified catalog platforms*) added a new Desktop `messaging.catalog` block. Its 10 text keys are now translated. Additive only — no existing translation changed, 0 stale keys.
- **Desktop (99.8% — 5,706/5,715)**: added `messaging.catalog.sectionTitle` (*Disponíveis para instalar*), `badges.official` (*Oficial*), `badges.verified` (*Verificado*), `notInstalled` (*Não instalado*), `disclosure` (*Aviso:*), `install` (*Instalar*), `installing` (*Instalando…*), `installedDetail` (*Insira as credenciais para conectá-lo.*), `lazyOff` (*As instalações automáticas de plugins estão desativadas (security.allow_lazy_installs), portanto o Hermes não o instala por aqui.*) and `runCommand` (*Instale-o pelo terminal:*). The 9 remaining untranslated entries are non-text leaves a text-only pack must not carry: the 6 known ones (`composer.followUpPlaceholders`, `composer.newSessionPlaceholders`, `intro.custom`, `settings.backup.keeps`, `settings.backup.replaces`, `sidebar.projects.branchOff`) plus the 3 new function-valued `messaging.catalog` leaves (`intro`, `installed`, `installFailed`).
- **Core (100.0% — 3,577/3,577)** and **TUI (100.0% — 1,445/1,445)**: unchanged — upstream added and dropped nothing on these surfaces.
- New keys carry no placeholders; `tools/verify_pack.py --ref main` passes with 0 errors, 0 unknown keys and 0 placeholder divergences.

## 1.2.7 — 2026-11-26

- **Resync against `main` @ `ace0a8d3`**: upstream commit `aa7ee99c` (2026-11-25, *show per-profile approvals in group rooms*) added 2 new Desktop text keys; both are now translated. Additive only — no existing translation changed, 0 stale keys.
- **Desktop (99.9% — 5,696/5,702)**: added `shell.approvalMode.perProfile` (*Por perfil*) and `shell.approvalMode.perProfileDescription` (*Os modos de aprovação são definidos por perfil. Abra um bot ou perfil para alterar o modo dele.*). The 6 remaining untranslated entries are the known non-text leaves (arrays/functions) a text-only pack must not carry.
- **Core (100.0% — 3,577/3,577)** and **TUI (100.0% — 1,445/1,445)**: unchanged — upstream added and dropped nothing on these surfaces.
- New keys carry no placeholders; `tools/verify_pack.py --ref main` passes with 0 errors, 0 unknown keys and 0 placeholder divergences.

## 1.2.6 — 2026-11-24

- **Fix a string that shipped in 1.2.4**: `connectorsPage.accounts.removeTitle` now reads `Remover a conta {1} do {0}?`. The previous wording glued the two values together (`Remover a conta Telegram work?`), which read like a single name.
- **Why it is singular**: the dialog removes **one account at a time** — the component's own contract is *"a one-account remove keeps the dialog open on the other accounts"* — and there is no collective-removal string in the English catalog. The plural already lives where it belongs, in the body: *"Suas outras contas continuam conectadas."*
- **Context, not word order**: `removeTitle(target.card.name, accountName(scoped))` shows `{0}` is the connector and `{1}` the account label, so the preposition — not a token swap — is what makes the sentence read naturally.
- Placeholder set unchanged (`{0}`, `{1}`), so the catalog check stays green.

## 1.2.5 — 2026-11-24

- **Full resync across all three surfaces against `main` @ `352b249f`**: 158 new keys translated, 10 stale keys dropped, and 4 structured overrides removed. **Additive only** — no translation that shipped in 1.2.4 is modified.
- **Core (100.0% — 3,577/3,577)**: added 47 keys — `gateway.context` (13), `platform.shared` (10), `platform.telegram` (7), `gateway.exec_approval` (5), `cli.gateway_restart` (3), `gateway.debug` (3), `gateway.busy` (2), plus `gateway.moa`, `gateway.reset` and `gateway.shared`. Dropped 5 stale keys (`gateway.notify.turn_error_detailed`, `gateway.notify.turn_error_no_details`, `gateway.topic.system_topic_intro`, `gateway.topic.system_topic_name`, `platform.discord.limits.response_truncated`).
- **TUI (100.0% — 1,445/1,445)**: unchanged — upstream added and dropped nothing on this surface.
- **Desktop (99.9% — 5,694 keys)**: added 115 keys — `settings.backup` (52), `assistant.approval` (15), `notifications.native` (8), `settings.notifications` (7), `settings.gateway` (5), `webhooks.signatureOptions` (4) and others. Dropped 5 stale keys (`composer.wakingProfile`, `skills.hub.pickerBrowse`, `skills.hub.pickerHide`, `skills.hub.pickerHint`, `skills.hub.pickerTitle`).
- **Removed 4 entries a text-only pack must not carry** — upstream defines them as arrays or functions, and a scalar override makes the Desktop fail at runtime: `settings.backup.keeps` and `settings.backup.replaces` (arrays fed to `PlainList.items.map`), `intro.custom` (a function returning greeting bodies) and `sidebar.projects.branchOff` (a function returning `{ before, after }`).
- **Wording corrected on 31 keys** found in review: the text described the wrong flow — backup presented as a terminal command and as a manual CLI transfer (it is the automatic Hermes Cloud transfer), a permanent permission described as single-session, a signature-scheme selector described as a secret header, and the public-paste disclosure missing its contents and retention warning.
- **Desktop placeholder reference regenerated** against `main` @ `352b249f` (788 keys checked, 0 mismatches) — `tools/emit-en.mjs` + `tools/build-desktop-reference.py`.
- Closes #10 (i18n drift).

## 1.2.4 — 2026-11-07

- **Full resync across all three surfaces against `main` @ `a9ff9799`**: 150 new keys translated, 4 stale keys dropped.
- **Core (100.0% — 3,535/3,535)**: added 22 keys (`cli.backtrack.*` transcript rewind, `slash.rewind.*`, Feishu clarification, rollback undo notices). Dropped 2 stale Yuanbao keys.
- **TUI (100.0% — 1,445/1,445)**: added 55 keys (queue management `/queue`, rewind flow `/rewind`, plugin updates status, paste section chips).
- **Desktop (99.9% — 5,588/5,592)**: added 73 keys (Team Gateway relay links, credential vault filling, plugin auto-update & update-all, conversation compacting, Daybreak routing). Dropped 2 stale skills hub keys.
- **Desktop placeholder reference updated**: snapshot regenerated against `a9ff9799` (764 keys checked, 0 mismatches).
- Closes #6 (i18n drift).

## 1.2.3 — 2026-11-02

- **Desktop resynced to 100% of the translatable English catalog** at `main` @ `25b50015`: 398 keys
  translated (settings, catalog, billing, cron, terminal drops, plugin folder/script access, subagent
  routing), 53 keys upstream had retired dropped. 5,517/5,521 keys, 99.9%.
- **The generator fork is gone.** `tools/build-desktop-pack.mjs` and the
  `StudioCodeAI/hermes-agent@feature/i18n-pt-br` dependency are removed — that PR (#92590) was closed
  unmerged upstream, and the fork was 5,064 commits behind. `locales/pt-br.desktop.yaml` is now the
  source of truth.
- **The Desktop surface gained placeholder verification.** `tools/reference/en.desktop.placeholders.json`
  commits the placeholder shape of the 741 English keys that have one, and `tools/verify_pack.py`
  checks it — offline, with no fork and no build step. The first run surfaced **22 real divergences**
  in the Desktop catalog (provider/model placeholders dropped or invented), all fixed here.
- `tools/emit-en.mjs` moved into the repo, with repo-relative defaults.

## 1.2.2 — 2026-11-02

- **Core and TUI resynced to 100%** against `main` @ `25b50015`: 42 core keys (`cli.billing.keep_going_*`,
  `plan_usage.*`, `gateway.model.reset_*`, `platform.discord.approval.*`) and 40 TUI keys
  (`billing.keepGoing.*`, `libText.billingDialog.limit*`, `pickers.model.plan.*`, `userMessages.rpc.*`).
  Both were seeded from the upstream `pt` catalog — which carries all 3,515 core and 1,390 TUI keys — and
  passed through a pt-BR wording review.
- 20 keys upstream had retired were dropped (13 `cli.commands.browser.*`,
  `cli.model.normalized_copilot_model`, 5 `slashCmd.ops.browser.*`, `prompt.approval.moreLines`).
- README: coverage figures are now anchored to the revision they were measured against, and the desktop
  numerator counts matched keys.

## 1.2.1 — 2026-10-22

- Core resynced: the 8 `cli.queue.*` notices and the 2 new `gateway.errors.*` notices
  (`cron_session_read_only`, `workspace_unavailable`). 3,487/3,487 keys.

## 1.2.0 — 2026-10-19

- Core and TUI resynced with `main` (51 strings), the pt-PT → pt-BR wording pass merged (#3), and the
  catalogue entry moved to this version (`NousResearch/hermes-agent#141675`).
- Core 3,477/3,477 · TUI 1,356/1,356 · Desktop 5,172/5,176.

## Earlier

Versions before 1.2.0 predate this file; see [AUTHORS.md](AUTHORS.md) for the timeline and the commit
log for the detail.
