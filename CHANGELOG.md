# Changelog

All notable changes to this project will be documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/2.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.19.19] - 2026-12-31

### Changed

- Includes upstream FrostPi 0.19.2 (5ffb3c2). The slash command menu groups commands by source; select a group to jump to its first command without leaving the editor. On Desktop, the top bar no longer shows New and Resume when the sidebar is hidden; both are in the Sessions header, under Projects.

## [0.19.18] - 2026-12-29

### Added

- From upstream FrostPi 0.19.0: **Session Context**, opened from the context indicator, shows the session's system prompt, tools and skills, also while Pi is replying.

### Changed

- Includes upstream FrostPi 0.19.1 (b3c3de6). The faster running turns, the restored session tabs and the `@` file list are now upstream's merged versions of pull requests #35, #37 and #21, which replace the fork's copies. A session tab restored after a restart no longer starts Pi when `frostpi.session.startOnOpen` is off, and `@` queries typed with Windows backslashes rank like those with slashes. On Desktop, Projects have a `+` button for a new session, session rows have Stop/Restart and Close, and New and Resume open a Project picker.
- Forking an idle session happens in that session's own Pi process again, as in upstream, so the original session is stopped afterwards and starts again when you use it. In return, a Pi extension that asks before a fork can be answered; since 0.17.11 its question was never shown and the fork could only be cancelled. Forking while a reply is running still leaves that reply alone, and forks still keep the model, the thinking level and the tab group. (upstream review of pull request #38)

### Fixed

- Formulas show radical signs (`\sqrt`), stretchy arrows such as `\xrightarrow` and `\overrightarrow`, braces, wide accents and cancel lines. Only their text was shown before.
- Opening a session above 8 MiB no longer reads more than its last 8 MiB when a single message, such as one with a large image, is bigger than that. The recent part after such a message can now be shown as well. (upstream review of pull request #23)

## [0.18.17] - 2026-12-19

### Changed

- Includes upstream FrostPi 0.18.1 (21f8fb1), merged in. New beyond 0.17.16: explicit file and selection references show as editable tags in the Composer and as clickable file links in sent messages; pending **Steer** and **Queue** messages dock in a compact, collapsible panel above the Composer instead of at the bottom of the transcript; long extension request titles keep a 3.5-line preview with an expand toggle; the start page groups **New session** with a temporary-session button and **Resume session** beside them; the metrics row above the Composer sits on one baseline and a ready Session's lamp is dimmer than a running one's; plain conversations no longer load KaTeX or extended code highlighting, so the first formula or extended-language code block may briefly show its source before it is formatted. Desktop ships only as the signed MSI, defaults to the GitHub theme, reports settled runs in system notifications again and restores the login PATH after an in-app update.
- The queue for prompts sent during `/compact` and the session list kept on the Extension Host's machine are now upstream's merged versions of pull requests #19 and #45, which replace the fork's copies. Upstream's queue adds fixes of its own: a prompt answered before Pi starts its turn, an abort that outlived one compaction, and extension commands that settle during compaction.
- `@` file mentions keep a list of the workspace's files only when you turn on the new `frostpi.composer.fileMentions.indexCache` setting; since 0.17.8 they always kept one. With the setting off, each `@` query runs `fd`, and runs it a second time for names that contain what you typed when the first run stops at its 500 results. In a large workspace that takes longer than the list does: 0.1 to 0.3 seconds a query against a few milliseconds, measured on folders of 26,000 and 69,000 paths. Turn the setting on if `@` feels slow. The upstream maintainer asked for this default. (upstream review of pull request #21)
- With the setting on, the file list works differently from before. The sidebar and all Session Tabs on one folder share one list instead of each making and holding their own. The list is refreshed once it is 60 seconds old instead of 20. A workspace of more than 100,000 paths, instead of a million, runs `fd` for each query. When the list has no match for what you typed, `fd` answers instead, so a file created since the last refresh is found. (upstream review of pull request #21)

### Fixed

- Making the file list no longer holds up the Extension Host when `fd` finishes. All paths were read in one step then, which the upstream maintainer measured at 60 to 85 ms for 27,000 paths; they are now read as `fd` prints them, and the longest pause measured was under 11 ms. (upstream review of pull request #21)
- With a `files.exclude` rule that has a `when` condition, `@` suggestions from the file list no longer come up short when many of the best matches are excluded. (upstream review of pull request #21)

## [0.17.16] - 2026-12-07

### Changed

- Includes upstream FrostPi 0.17.3 (67c4713), merged in. New beyond 0.17.15: Up and Down at the start of the Composer recall earlier prompts of the current conversation branch, and going past the newest one brings your draft back; images in tool results show under an **Images** tab in the tool card and load when viewed; a badge beside **Usage** shows the average output speed of the current or last model request; conversations in VS Code fill the width of the view instead of stopping at 960px, and the new `frostpi.conversation.maxWidth` setting (`100%` by default, for example `75%` or `960px`) caps it; model names use the free space in the Composer toolbar; and once **Usage** has been opened, the selected provider's usage refreshes five minutes after each query. Desktop also gets optional Windows notifications and sidebar session lamps that match the conversation header.

### Fixed

- Two computers on the same remote folder no longer make each other's session list save fail. Both wrote the same temporary file, and the save that came second failed with a file-not-found error. (upstream review of pull request #45)
- A session list that cannot be saved no longer stops a session from starting. With a full or read-only disk, a new session, a resumed one and switching to another session failed before Pi started. FrostPi now logs the error, warns once and carries on. (upstream review of pull request #45)
- Closing VS Code waits for session list saves that are still running, so the last change to the list is not lost. (upstream review of pull request #45)

## [0.17.15] - 2026-12-01

### Added

- From upstream `main` (b5b24e9, after 0.17.1), merged in: a new chat, saved or temporary, starts on the model of the session it was created from instead of Pi's default. **New** in the sidebar takes the selected session's model, and a new Session Tab takes its source tab's. This applies when the workspace has one folder; a multi-root workspace keeps Pi's default. Resumed chats, custom launches, and launches with `--model`, `--provider` or `--api-key` among the Pi arguments are unaffected. If Pi rejects the model, the chat starts on Pi's own choice. (upstream [#28](https://github.com/frostime/pi-vscode-ui/pull/28))

### Changed

- `frostpi.conversation.collapseRunningTurnTrace` (Focus View) now decides whether each run of consecutive tool calls and reasoning folds into one row everywhere: while a turn runs, after it ends, and inside an opened **Worked** summary. With it off, opening the summary shows every step directly instead of `N steps` rows. `frostpi.conversation.collapseTurnTrace` only decides whether a finished turn folds its work into that summary. Upstream merged this, with the fix below, as pull request #44.

### Fixed

- The steps after the last reply of a stopped turn no longer unfold when the turn ends. They sit below the turn's summary and were listed one by one, whatever the settings.
- Clicking a link to a file that is not at its path no longer lists the whole workspace. Since 0.17.8 each such click also started an `fd` run over every file, up to a minute long, whose result nothing read and which nothing stopped. The lookup now runs `fd` for that one file only. (upstream review of pull request #21)
- `@` suggestions no longer go empty for a query that names its folder in another case than the folder has on disk, such as `@SRC/co` for `src/`, once the workspace listing is ready. This affected file systems that ignore case: Windows and default macOS volumes. (upstream review of pull request #21)

## [0.17.14] - 2026-11-30

### Changed

- Includes upstream FrostPi 0.17.1 (1341fed), merged in. Upstream merged this fork's pull request #20 (link opening and copying) with the maintainer's changes, and its version replaces the fork's own. New beyond 0.17.13: `frostpi.composer.sendOnEnter` sends prompts with Enter (off by default); **FrostPi: Close Session** closes a session from the command palette, and closing one always asks with its name; restart commands say they restart Pi processes; tool interruptions show as stopped rather than failed; cache-miss notices follow Pi 1.6.1's renamed `notices.cacheMisses` setting.
- The readmes follow upstream's shorter reference, which no longer has the session tab and turn folding sections.
- Fork releases now come from the `release` branch, which upstream is merged into and which is never rebased. The fork's `main` only follows upstream `main`.

## [0.17.13] - 2026-11-27

### Fixed

- A message sent during `/compact` is no longer lost when an extension message, such as a background process notice, starts a turn before compaction ends. The waiting message showed as sent in that turn, though Pi never received it, and was not sent afterward. It now stays pending and joins that turn, or starts its own, when compaction ends.

## [0.17.12] - 2026-11-25

### Changed

- Rebased on upstream FrostPi 0.17.0 (6a88072), which merged this fork's pull requests #24 and #34, already in this fork. New beyond 0.17.11: a fork is provisional, like a new session, so it leaves the session list when FrostPi restarts unless you have sent a message in it or renamed it; and **Stop Pi process** warns that queued messages will be discarded.
- Tool calls that a provider ends with a normal stop reason stay in their reply's turn again: upstream merged that fix (#33), which 0.17.11 had left out.

## [0.17.11] - 2026-11-25

### Changed

- Fork no longer stops the session you fork from. When that session was idle, the fork took over its Pi process and left it stopped, to restart when next used. Every fork now runs in a Pi process of its own, as a fork during a reply already did, and the session you forked from stays running and usable while the fork starts. The fork joins the session list only once Pi has written its own file, so nothing can close or delete it while it starts; until then the message you forked from offers **Cancel Fork**. A question an extension asks about the fork has nowhere to appear meanwhile; cancel the fork to stop waiting.
- A fork keeps the model and thinking level of the session it came from. Pi started it on those saved at the message you forked from, or on its defaults.
- A fork made from a session tab opens in that tab's editor group, also if you moved to another group while it started.
- This fork is now rebased on upstream FrostPi `main` (d459535), which merged this fork's session pull request (#13) with the maintainer's changes. Beyond what the fork already had, that brings two fixes: names that Pi gives a session show as they change, and on startup a session still labelled **New session** takes the name Pi saved for it; and with `frostpi.session.closeWithEditorTab` on, closing a session tab with its × now closes the session too, where Pi used to keep running.
- Session tabs are told apart by numbered Webview types, as upstream now does. Up to 32 open session tabs come back after VS Code restarts; a 33rd tab and beyond do not.
- With `frostpi.conversation.collapseTurnTrace` off and Focus View on, a finished turn keeps its tool calls and reasoning folded per run instead of unfolding them all when it ends.

### Fixed

- The session list stays with Pi's session files on the remote machine over Remote SSH, WSL or a dev container. It was saved on the computer that opened the remote folder, so another computer showed a different list. The list kept in VS Code's workspace state is carried over on the first save.

### Removed

- The 0.17.9 fix that kept tool calls ending with a normal stop reason, as Gemini reports them behind an OpenAI-compatible endpoint, in one turn. It is no longer needed.

## [0.17.10] - 2026-11-19

### Changed

- `/clear` is now `/new`, the name Pi's own terminal uses for the same `new_session` request, as in the upstream pull request. `/clear` is no longer intercepted and reaches Pi as typed.
- A finished turn again folds its tools, reasoning and interim replies into one **Worked** summary above the final reply, with the **Reply** line that toggles it from the bottom. Inside an opened summary each run of steps stays folded. Per-run folding (Focus View) now applies to running turns only, under the renamed setting `frostpi.conversation.collapseRunningTurnTrace` and **FrostPi: Toggle Running-Turn Collapse (Focus View)**; `frostpi.conversation.focusView` is gone, so set the new key again if you had changed it.
- The session list's stop button is now one **Stop Pi process** / **Restart Pi process** button that switches in place. **Delete session** left the session-list rows and stays in the `…` menu. The `…` menu's process entries use the same names, and the command is **FrostPi: Stop Pi Process**. The Composer's stop button is labelled **Stop response**.
- A session file larger than 8 MiB opens on a recent preview of its current branch from the latest prompt on, instead of from the last compaction in file order. Branch here, Switch branch and Fork load the full history first. When no prompt of the current branch lies within the last 8 MiB, history waits for **Load full history** and the conversation says why, instead of loading in full on its own.

### Fixed

- A turn that Pi started right after the previous one settled, such as a queued follow-up, could show as finished while it was still running, and a Fork chosen then could end its reply. A state read before that turn started is no longer applied.

### Removed

- `/rewind`. Use **Branch here** on the prompt in the conversation, which does the same.

## [0.17.9] - 2026-11-19

### Changed

- An extension's message that arrives during a run of tool calls, such as a background process reporting that it finished, shows on its own again instead of folding into the step group, as before 0.17.6. That change was a guess at the split step groups below and did not fix them.
- `@` file mentions no longer follow symbolic links by default. A link to a large directory outside the workspace, or a link loop, could make the search slow or fill it with duplicates. Turn `frostpi.composer.fileMentions.followSymlinks` on to follow them again.

### Fixed

- A reply in which a model ran tool calls fell apart into many separate turns once Pi saved it: each turn held one or two steps, so the step groups looked split, or a lone step showed unfolded. It showed when a tab was reopened, or when you came back to a tab after the reply finished. It happened with models that report a normal stop together with their tool calls, as Gemini does behind an OpenAI-compatible endpoint. Pi runs those calls and continues, and FrostPi now keeps them in the same turn.

### Performance

- Long sessions keep VS Code responsive while Pi works. Each update of a running reply sent the whole turn to the session's view again, every step and its output included, and the view rendered every step again; in a turn of 150 steps that was about 400 KB some 40 times a second. Now only the steps that changed are sent and rendered, about 2 KB per update. Measured on a 150-step turn with steps unfolded, an update went from about 32 ms to 6 ms of the view's time.
- Switching to a session tab no longer rebuilds its whole conversation. A tab in the background is not updated while hidden, as before, and when you come back it receives only what changed meanwhile instead of the entire conversation. A session view whose session did not change no longer receives an update every time another session does.

## [0.17.8] - 2026-11-18

### Fixed

- `@` file mentions find files whose name contains what you type in very large workspaces too. FrostPi searched the workspace again with `fd` for every keystroke, and in a large tree that search could run out of time before reaching the file, or stop at its result cap. It now lists the workspace once and matches the list as you type; the list is refreshed in the background every 20 seconds while you use `@`. The first `@` in a session still searches the old way while the list is built.

## [0.17.7] - 2026-11-18

### Added

- Session editor tabs come back after VS Code restarts, in the tab groups and order they had. A tab's session starts when the tab is first shown. A temporary session's tab does not come back, since nothing of that session was saved.
- Fork the message you just sent while Pi is still replying to it. The fork keeps the conversation before that message and puts the message back in the new session's Composer, so the reply in progress is not part of it. Before, **Fork** appeared on that message only once the reply had finished.

### Changed

- Includes upstream FrostPi 0.16.7, listed under that version below. It adds terminal-style cards for PowerShell tool calls, AVIF and BMP images in the conversation, and fixes for copying selected text with `Ctrl+C` and for hidden action buttons that caught clicks. Its security fixes are this fork's own from 0.17.0.

## [0.17.6] - 2026-11-16

### Fixed

- A turn in which an extension posted messages while Pi worked, such as a background process reporting that it finished, folded into many small step groups, one between each pair of messages. Such a message now folds into the group it arrived in, and the group's summary names it. A message that arrives outside a group, or beside a single step, still shows on its own.

## [0.17.5] - 2026-11-15

### Added

- You can keep typing while Pi compacts the context. A prompt sent during compaction waits as a pending Steer or Queue message and goes to Pi when compaction ends, as in Pi's terminal. It used to be refused, and the Composer was disabled. **Restore all** takes messages waiting for a `/compact` back into the Composer, images included, while compaction still runs. During Pi's automatic compaction it stays unavailable, because Pi may already have picked up a queued message. Stopping the compaction drops waiting messages, as Stop does with a queue. FrostPi's own commands such as `/clear` still wait for compaction to finish.
- Stop a session without closing it: its Pi process ends and it stays in the list, ready to start again when you select it, send a prompt or choose **Start session**. Use the stop button on its row in the session list, **Stop session** in the `…` menu, or **FrostPi: Stop Session**, which is also in a session tab's title bar menu.
- Delete a session: **Delete session** stops it and removes its Pi session file, to the trash where possible, after confirmation. It is in the same places, with a trash icon in the session list, and as **FrostPi: Delete Session**. Forks of the session keep their own files.
- Right-click a link in a message to copy it: **Copy Link Address** for a web link, **Copy Path** for a file link, which copies the full path with its line. VS Code's own **Copy** only copies selected text, so it copied nothing from a link.
- The page shown when no session is open offers **Temporary session**, a conversation that is never saved, next to **New session** and **Resume session**.
- A temporary session can start directly in an editor tab: from the crossed-eye button beside **New session in editor tab** in the sidebar's `+` menu, from the new crossed-eye button in a session tab, by holding Alt while clicking the `+` in the editor title bar, from that title bar's `…` menu, or with **FrostPi: New Temporary Session in Editor Tab**. **FrostPi: New Temporary Session** starts one in the sidebar.

### Fixed

- Clicking a web link in a message opened it in the browser and then also showed VS Code's dialog asking whether to open, copy or cancel it. The link now just opens.
- A prompt sent to a session that had stopped or failed could be refused with "Wait for conversation history to finish loading" while FrostPi started it again. The prompt now waits for the history and is sent.

### Changed

- **FrostPi: Stop Active Session** is now called **FrostPi: Stop Response**. It stops the running reply, as before; **FrostPi: Stop Session** is the new command that ends the Pi process.
- The sidebar's `+` menu is one flat list: **New session**, **New session in editor tab**, **New session with arguments…** and **Resume session**. The two new-session entries each end in a crossed-eye button that starts the temporary variant. The arrow that expanded more ways to start is gone.
- The badge beside a temporary session's title reads **Temporary**. It was in Chinese (临时).
- Includes upstream FrostPi 0.16.6, listed under that version below. In VS Code that adds the link target preview and one **Reasoning** entry for adjacent thinking blocks.
- Blank reasoning blocks are now skipped by upstream's fix from 0.16.6, which replaces this fork's own from 0.17.2. One difference: reasoning a model keeps private no longer shows a **Thinking** row while the model reasons. The running turn's timer still shows that it is working.

## [0.17.4] - 2026-11-14

### Fixed

- `@` file mentions find files whose name contains what you type, also in large workspaces. The fuzzy search used to stop at its first 500 matches, which could all be unrelated paths, so typing part of a file's name could miss it.

## [0.17.2] - 2026-11-13

### Fixed

- Reasoning a model keeps private no longer leaves an empty **Reasoning** row. OpenAI models, for example, often reason without a summary. The row says **Thinking** while the model reasons and goes away once it moves on, as in Pi's terminal.

## [0.17.1] - 2026-11-13

### Added

- The sidebar's session has a rename button next to its title, and double-clicking the title renames it too.
- `/name <name>` and `/alias <name>` rename the session from the Composer, also while Pi is running a turn. Without a name they ask for one.
- `/reload` reloads Pi's extensions, skills, prompt templates, themes and context files in the running session, like `/reload` in Pi's terminal UI. In RPC mode Pi used to receive it as an ordinary prompt.
- New setting `frostpi.session.closeWithEditorTab`: closing a session's editor tab also closes the session. Off by default.

### Fixed

- Opening a session in an editor tab from the session list failed with "The Webview action does not target the Session displayed by this surface" until that session had been shown in the sidebar. A restored session opened this way now also starts and loads its history.
- A model set in `frostpi.pi.arguments` (`--model`, `--provider`, `--thinking`) applies to new conversations only. Pi used to apply it to every resumed session too, replacing the model that session was using.
- A reasoning row no longer looks empty after the model finishes thinking: it shows one line of its content beside its title, and an opened reasoning row stays open when the next step folds it into a group.

### Changed

- A finished turn no longer collapses into one **Worked** summary. Each run of tool calls and reasoning folds into its own row, and replies between runs stay visible. `frostpi.conversation.collapseTurnTrace` controls this for finished turns.
- A long session opens on its part since the last compaction, or on its recent prompts when it has none, with **Load full history** to see everything. Sessions larger than 8 MiB used to open with no history at all.
- Fork works while a reply is running. FrostPi forks in a separate Pi process, so the reply keeps going.

## [0.17.0] - 2026-11-12

### Added

- Start a session directly in an editor tab with **FrostPi: New Session in Editor Tab**, the sidebar's New session menu, or the `+` button of a session tab. From a session tab the new one opens in the same tab group and working directory. The sidebar keeps its own selection.
- Rename a session from its editor tab: click the title in the tab's new header, or run **FrostPi: Rename Session**. This also works while Pi is running a turn. Renaming used to be possible only from the sidebar.
- `/clear` starts a new conversation in the same session view and keeps the model, thinking level and Pi process. The earlier conversation stays in Pi's session history for **Resume session**.
- `/rewind` lists earlier prompts and returns the conversation to just before the one you pick, with that prompt back in the Composer. It uses Pi's session tree, so the path you left remains available; files on disk are not restored.
- `/btw <question>` asks a side question about the current conversation without adding it to the conversation, also while Pi is running a turn. The answer appears in a dismissible card and is never saved. It follows Pi's `images.blockImages` setting; other Pi extensions' request hooks do not run for it.
- Focus view, on by default: each run of tool calls and reasoning folds into one expandable row while a turn is running, and replies stay visible. Switch with **FrostPi: Toggle Focus View** or `frostpi.conversation.focusView`.

### Changed

- `frostpi.conversation.collapseTurnTrace` now applies as soon as it changes instead of at the next session start.

### Security

- Update the rendering libraries to releases that fix published advisories: Mermaid 11.16.1 (a crafted diagram could change shared JavaScript object defaults or hang rendering), markdown-it 14.3.3 (a malformed link reference could freeze the chat for seconds), DOMPurify 3.4.17 and KaTeX 0.18.2.
- Stop Mermaid diagrams from contacting remote servers. A diagram could previously load remote images or style-sheet resources while it rendered, without `Load image`, which let message content report to a server of its choice. The Webview no longer has permission to load anything remote; `Load image` now has the Extension Host fetch that one image, over HTTPS only, through the configured FrostPi proxy and within the attachment size limit.
- Keep `/editor` drafts private on shared machines: the temporary draft now lives in its own owner-only directory instead of a world-readable file in the system temporary directory, and is removed together with it.
- Leave Pi's stderr out of exported diagnostics. The export now states only how much was captured, since stderr can contain prompts or credentials in forms no redaction recognizes; the session's error display and the FrostPi output channel still show it. Redaction of the remaining text also covers JSON fields, headers, command-line flags, URL query secrets, private keys and common provider token formats.
- On Windows, refuse Markdown image paths that name a network share or device (`\\server\share`, `file://server/…`), which were opened automatically and could send the user's Windows credentials to a server chosen by message content.

## [0.16.7] - 2026-11-16

### Fixed

- Render PowerShell tool calls as shell commands: the collapsed card shows the terminal icon and the command itself instead of repeating the tool name.
- Preserve selected transcript text when copying with `Ctrl+C` or the native Copy menu in VS Code and VSCodium versions that restore input focus before copying.
- Prevent hidden code-block and message action buttons from intercepting clicks and text-selection drags.
- Display AVIF and BMP conversation images from local files, inline data, and explicit HTTPS loads, alongside PNG, JPEG, WebP, GIF, and SVG. Prompt-attachment formats are unchanged.

### Security

- Update Mermaid to 11.16.1, markdown-it to 14.3.3, DOMPurify to 3.4.17 and KaTeX to 0.18.2 for rendering security fixes.
- Block implicit remote image requests from rendered diagrams. Explicit `Load image` actions fetch HTTPS Markdown images through the Host and configured FrostPi proxy, with download time and size limits.
- Store `/editor` drafts in a private temporary directory and clean it up when the draft is closed or the extension shuts down.
- Omit Pi stderr content from FrostPi diagnostic exports and expand credential redaction in the remaining text. Session error displays remain available for local troubleshooting.
- Block automatic Markdown image reads from Windows network shares other than the Session's own share, and reject device-namespace paths.

## [0.16.6] - 2026-11-14

### Added

- Add a Desktop sidebar Sessions section across Projects, with waiting, failed, and running Sessions first. Sessions stay listed after a turn completes, and selecting one also selects its Project. Projects and Sessions fold independently, and their separator resizes the Sessions section.
- Preview Markdown link targets after a one-second hover or immediately on keyboard focus. File references show their path resolved against the Session directory and their line/column details; external links show the full URL.

### Fixed

- Show one Reasoning entry for adjacent thinking blocks in the same assistant reply instead of repeated rows. Skip blank thinking blocks and preserve the original Markdown whitespace.

## [0.16.5] - 2026-11-08

### Changed

- Configure Desktop Actions in one list instead of switching to a scope and choosing a Project first. The list groups Global commands, then each Project's, a row expands into its own editor, and Move up/Move down set the order they appear in the Project menu.
- Save an unfinished Action instead of blocking the whole settings change. An Action with no name appears as `Unnamed Action` and still runs; one with no command reports that when clicked.

## [0.16.4] - 2026-11-05

### Added

- Run custom global or Project-specific PowerShell commands from Desktop's Project menu. Configure them in Settings → Actions, use `{{cwd}}` for the Project directory, and open lazygit directly when installed. Actions prefer PowerShell 7 and reuse a dedicated Windows Terminal window when available.
- Open a Desktop file link that does not exist as given by searching the Session working directory once, matching how VS Code already resolves a moved or stale path. The whitelist still checks the file that was found.

### Changed

- Open linked HTML and SVG files in the program the system associates with them instead of a plain-text editor, matching how other documents and images already open.

## [0.16.3] - 2026-11-04

### Changed

- Widen the conversation column from 820px to 960px in Session Tabs, the sidebar and Desktop, so wide code blocks and tables need less horizontal scrolling. The Composer and the context row keep sharing the same center line.

### Fixed

- Stop Desktop Settings category names from wrapping onto a second line. The category column now sizes to its labels instead of a fixed 190px, which kept "Conversation & Pi" and "Network & files" on one line at larger interface text sizes.
- Let the Desktop theme toggle work before Desktop settings have been initialized. Switching the palette now writes `desktop.theme` and ends first-run setup instead of leaving the button disabled.

## [0.16.2] - 2026-11-03

### Added

- Install Desktop with a Windows MSI and manage updates in Settings → Updates. Check, download and install separately; downloading leaves sessions running, while installation requires all sessions to be closed and reopens Desktop after updating.
- Reorder Desktop Projects by dragging a row, and open a Project's folder, VS Code, Zed or Windows Terminal from its new action menu. Only installed programs appear in the menu, and the full Project path moved from the top bar into a hover tooltip.

### Changed

- Opening folders, files and links with the default program no longer starts a PowerShell process first, so these opens appear immediately; a replaced default file manager is still honoured.
- Limit Resume session discovery to the current workspace and its Git worktrees' effective Pi session directories instead of scanning all projects' default session storage. Sessions in previous configuration locations remain accessible through **Browse for a session file…**.

## [0.16.1] - 2026-11-02

### Added

- Restore all queued Steer and Queue messages into the Composer without stopping the running turn. (#10)

### Fixed

- Show provider usage in Session Tabs, not only the sidebar, and display the context percentage beside its ring again instead of only inside the popover. (#11)
- Allow one Desktop instance per data profile: a second launch brings the existing window forward instead of starting a competing backend and tray, while development and packaged builds keep separate profiles.

## [0.16.0] - 2026-10-28

### Added

- A Windows Desktop app for using FrostPi outside VS Code.

### Changed

- Share the chat interface and Pi integration between the VS Code extension and Desktop, while keeping platform-specific features separate.

## [0.15.5] - 2026-10-15

### Added

- View supported providers' quotas, balances, credits and available usage-reset counts in a compact Usage popover beside Context.

## [0.15.4] - 2026-10-13

### Added

- Read each tool call's own duration from Pi's recorded execution measurement (Pi 1.1.0 or later): `bash`, `powershell`, and `codemode` cards now keep the same duration across a Session reopen, and calls sharing one assistant response each report their own time instead of a span that includes the earlier calls. The measured figure excludes queuing and hooks, so it can settle slightly below the last tick. Sessions and runtimes that record no duration keep the previous estimate unchanged.

## [0.15.3] - 2026-10-10

### Fixed

- Normalize Windows working-directory casing before starting Pi so FrostPi-created sessions remain discoverable in Pi's resume picker. Keep FrostPi's session discovery and resume working through symbolic-link and junction paths while preserving workspace-scoped configuration.

## [0.15.2] - 2026-10-06

### Fixed

- Open linked images, PDFs, and other binary files through their default viewer instead of failing with "file seems to be binary"; only the existing text-only open error still applies to missing files, and line/column targeting is skipped for non-text content.

## [0.15.1] - 2026-10-06

### Added

- Support slash completion and submission for Oh My Pi's discovered Markdown commands and `/skill:<name>`, including Steer/Queue delivery. Skill invocations remain visible in live and restored conversations instead of expanded instructions. Unsupported runtime commands and skill submissions with images are rejected; separate `prompts/` templates remain unsupported.

### Fixed

- Show custom extension messages, including pi-mail, when Pi delivers them during a running turn instead of waiting for completion-time history refresh. Keep boundary-generated messages and ordinary deliveries distinct during history loading and reconciliation, preventing duplicates, disappearing live messages, and misplaced branch controls.
- Keep the first tool-assisted reply in its original user turn when startup history refresh finishes while the agent is still running.

## [0.15.0] - 2026-10-03

### Fixed

- Render Mermaid node and edge labels again: sanitization stripped every HTML label inside `foreignObject`, leaving diagrams as boxes and arrows without text; label subtrees are now sanitized separately and spliced back, keeping scripts and event handlers removed.

### Added

- Show how long a long-running tool call takes: cards for `bash`, `powershell`, and `codemode` replace the breathing status dot with a ticking elapsed readout while the call runs, and keep the final wall-clock duration beside the status icon or change size once it ends — including failed calls; interrupted calls without a final result show no duration, and tools outside that list keep their existing quiet presentation.
- Add a limited Oh My Pi compatibility profile through `frostpi.pi.runtimeCompatibility`. Selecting `oh-my-pi` uses the OMP executable and session-directory defaults for RPC conversations, model switching, and session discovery/resume; explicit executable, `--session-dir`, and `--models` overrides remain supported. The profile does not read Pi settings or map OMP configuration and runtime-specific features into FrostPi. Running sessions retain their launched compatibility profile for model projection until restart.

## [0.14.5] - 2026-09-28

### Added

- Toggle soft wrapping on a tool card's change preview via a Wrap button pinned to its top-right corner, matching the per-fence wrap control on Markdown code blocks.

### Changed

- Emphasize intra-line changes at word level inside `diff`/`patch` fenced blocks and tool-card change previews: a line with several separate edits now shows each changed word instead of one band spanning between them, unequal deletion/addition runs get precise emphasis too, CJK text is emphasized per character, and near-complete line rewrites fall back to calm whole-line highlighting.

## [0.14.4] - 2026-09-25

### Added

- Show the change size of file-mutating tool calls in the card header, taking the completion slot from the check icon: any tool whose result carries a diff reports `+N` / `−N` from it (a no-op change reads as `+0 −0`), and `write` calls report `+N` from the number of written lines; failed, cancelled, and running calls keep their existing status indicators.
## [0.14.3] - 2026-09-16

### Added

- Highlight `diff` and `patch` fenced Markdown code blocks with theme-aware full-line additions and removals, plus changed-substring emphasis for similar replacement lines; edit-tool change previews use the same presentation.
- Toggle soft wrapping independently on each fenced Markdown code block while preserving the default wrapped behavior for prose-like languages.

### Changed

- Present an expanded tool call as one section at a time — Changes, Input, or Output — behind a single-row switcher that also carries its file action, and open the card on the section that explains the outcome: the diff for a successful change, the written content for a successful `write` call, the result otherwise. The section is fixed when the card is first expanded, so a tool that streams in its diff or result cannot move the reader.
- Narrow the left inset reserved by reasoning and tool cards, and align an expanded body with the row's leading icon instead of its title text.

## [0.14.2] - 2026-09-11

### Added

- Show significant Pi prompt-cache misses as warning notices in live and restored conversations when Pi's `showCacheMissNotices` setting is enabled.

### Changed

- Honor Pi's global and project settings, project trust, and `PI_CODING_AGENT_DIR` when resolving model scope and discovering existing sessions.

## [0.14.1] - 2026-09-11

### Added

- Open file links whose path does not resolve — a bare filename or a stale path — by jumping to the best fd workspace match with the referenced line and column applied; the original error remains when nothing plausible matches.
- Show each Pi tool result's provided diff inside its expanded activity card, including restored history, with themed additions and removals that cover the full horizontally scrollable width.
- Support rendering Markdown images in conversations.

## [0.14.0] - 2026-09-05

### Added

- Show a compact timestamp in the hover action rows of user prompts and assistant responses: time only for today, a locale "yesterday" marker for the previous day, and the date (plus year) for older messages. Streaming responses and malformed timestamps render no label.
- Annotate finalized assistant responses in a temporary review workspace, collect source-linked notes, and insert the resulting annotation block before the existing Composer draft without sending it automatically.

### Fixed

- Render midnight on the running-turn timing bar as 00:xx instead of 24:xx in locales where the previous 24-hour formatting produced that.

## [0.13.2] - 2026-08-29
### Added

- Add a hover Copy button to fenced code blocks that copies the block's raw code to the clipboard.
- Add a "New session with arguments…" launcher variant that prompts for extra Pi CLI arguments and appends them to that launch as-is; they are not validated, logged, or persisted, survive session restarts, and are dropped after a window reload.

### Changed

- Wrap prose-like code fences (plain text, Markdown, TeX) by default so long lines stay readable; other code blocks keep horizontal scrolling.
- Rework the session launcher menu: "New session" now creates a session immediately, and an expandable variant section with "New temporary session" replaces the one-shot Temporary mode checkbox.
- Drop the standalone response streaming spinner; streaming progress is already conveyed by growing text, the thinking pulse, and the tool status dot.
- Always play UI animations on systems reporting reduced motion; the previous suppression only froze small fades and pulses into misleading static states.

### Fixed

- Fix the tool-call "in progress" indicator freezing after one turn on systems reporting reduced motion: the rotating arc is now a small breathing status dot.
- Stop tool calls from failed agent attempts from keeping an endless "in progress" indicator; they now show as cancelled while Pi retries.

## [0.13.1] - 2026-08-25

### Added

- Show the active Agent turn's start time and live elapsed duration while streaming; settled turns keep their total duration in the collapsed work trace.

### Fixed

- Keep Session Tab Webviews alive while hidden so returning to a conversation no longer briefly shows the workspace onboarding screen.

## [0.13.0] - 2026-08-24

### Added

- Support opening any Session in an editor tab and keeping several conversations visible side by side, with the sidebar remaining the single place to manage them.

### Changed

- Rework the single Webview bridge into per-presentation connections owned by a session coordinator, so each Session Tab projects its own conversation independently.

## [0.12.0] - 2026-08-23

### Changed

- Present the extension as **Pi VS Code UI — FrostPi**, migrate the canonical repository to `frostime/pi-vscode-ui`, and refresh the Marketplace and Activity Bar branding while preserving the `frostime.frostpi` extension identity and `frostpi.*` settings.

## [0.11.4] - 2026-08-20

### Fixed

- Keep the selected `@` workspace and `/` command completion visible when results refresh, and avoid restarting completion for equivalent session updates.
- Place the cursor after the closing backtick when accepting a directory completion.
- Keep the expanded Composer open across session-state updates and collapse it only when switching sessions or explicitly minimizing it.

## [0.11.3] - 2026-08-17

### Fixed

- Prevent stats and other session-state refreshes from being counted as new conversation updates.

## [0.11.2] - 2026-08-16

### Fixed

- Keep long Pi extension confirmation messages in a scrollable card while leaving the No and Yes actions visible and reachable.

## [0.11.1] - 2026-08-15

### Added

- Choose Steer or Queue for each prompt submitted while Pi is streaming, with per-session delivery memory, dedicated shortcuts, and visible pending states for both queues.

## [0.11.0] - 2026-08-10

### Added

- Support Pi 0.84 assistant streaming events, rendering text, thinking, and tool-call arguments as they arrive.
- Keep each streamed tool call as one activity while it moves from argument preparation to execution and persisted result.

### Fixed

- Reconcile live streamed assistant messages with final and persisted history without duplicating content or allowing late updates to overwrite the final response.

## [0.10.4] - 2026-08-08

### Added

- Mirror Pi's `--models`/`enabledModels` model scope in the picker with a read-only default `Scoped` view and an `All`-models toggle.

### Changed

- Improve model picker scope spacing and make the provider control default to collapsing expanded providers.

### Fixed

- Stop unresolved tool cards from remaining or returning to a running state after history restoration or session termination; preserve partial output and indicate that the final tool result was not recorded.
- Prevent invalid project `enabledModels` values from falling through to global scope, resolve relative `PI_CODING_AGENT_DIR` paths from the session directory, and keep picker scope labels synchronized when scoped models disappear.

## [0.10.3] - 2026-08-06

### Added

- Add a Temporary mode launcher switch that creates ephemeral Pi conversations started with `--no-session`: Pi writes no session file, FrostPi persists no record, and the conversation is gone when VS Code closes. Temporary sessions show a badge, cannot be restarted or forked, and closing one that contains a prompt asks for confirmation.
- Show the prompt-cache hit rate for the latest assistant response in the session usage panel.

### Fixed

- Show a warning, rather than a failed command, when a Pi extension command has not confirmed completion before FrostPi's prompt-response deadline; clarify that Pi may still be waiting for input or finish later.
- Clear the cache hit rate when the latest assistant response does not provide cache usage data instead of retaining an older value.

### Changed

- Expand slash-command completion to render up to 100 options and raise workspace `@` file candidates to 32, making larger skill and file lists easier to browse.
- Reorganize the context and session usage panel into compact, grouped sections with clearer hierarchy and more readable values.

## [0.10.2] - 2026-08-03

### Changed

- Optimize Resume discovery with ripgrep when available, recovering titles from `session_info` records anywhere in a Pi session file while retaining bounded metadata fallback.
- File path completion now inserts relative paths as Markdown code spans (`` `path` `` / `` `path:start-end` ``) instead of `@`-prefixed mentions; `@` remains only as the completion trigger. The built-in `Selection`/`CurrentFile` rows and the editor context commands use the same format. Paths with whitespace stay inside one code span.

### Fixed

- Keep a Pi request and its automatic retries in one conversation turn, preserve failed attempts in the expandable work trace, and prevent the final response from appearing twice during history reconciliation or reload.

## [0.10.1] - 2026-07-28

### Changed

- REFACTOR: Reorganize source ownership by feature without user-visible behavior changes. Session catalog data and picker UI split into separate modules; proxy and executable configuration move into their owning `network`/`configuration` modules; proxy types and defaults consolidate in one place. Commands, settings, session behavior, and the proxy workflow are unchanged. Documentation contracts move into `docs/architecture/overview.md` and the nearest module `*.SPEC.md` files.

## [0.10.0] - 2026-07-27

### Added

- Copy the active Pi session file's absolute path from Session actions for use with Pi's terminal `--session` option.
- Show a native Windows notification when an agent turn completes, a session fails, or FrostPi waits for user input while the VS Code window is unfocused or minimized. Disabled by default; enable with `frostpi.notifications.experimental.enabled`. FrostPi reuses the system-registered PowerShell AUMID by now, only windows is supported now.
- Render Pi branch summaries and every displayable custom message, including text and images, at their persisted positions on the selected session path.

### Changed

- REFACTOR: Rebuild conversation history from Pi's complete session-entry tree and active leaf instead of its compaction-aware model context. The Extension Host now supplies one authoritative order for turns, tool activity, branch controls, summaries, compaction boundaries, and custom messages.

### Fixed

- Keep pre-compaction history scrollable after resume or reload, and preserve live turn identity and order as optimistic and queued prompts reconcile with persisted entries without matching text or timestamps.

## [0.9.0] - 2026-07-25

### Added

- Add an optional FrostPi-bundled Pi `question` tool (off by default via `frostpi.questionTool.enabled`) that renders clarification prompts inside the Webview and returns structured answers through the standard Pi Extension UI response. The bundled extension is injected only into newly started or restarted Pi processes; project/global `question` registrations keep Pi's load-order priority. Document that third-party question extensions can inspect `PI_INSIDE_FROSTPI` to skip their own registration when users prefer FrostPi's bundled tool.
- Inject `PI_INSIDE_FROSTPI` and `PI_INSIDE_FROSTPI_VERSION` environment variables into every Pi child process so Pi extensions can detect they are running under FrostPi.

### Changed

- Extract shared content max-width and composer editor size constants into CSS variables.
- Densify the Question tool panel (header, tabs, options, review rows, and action bar) and limit its expanded height so more conversation remains visible while answering; custom-answer and overall-note textareas now start at a single line and can still be resized vertically.
- Collapse the work trace of settled turns that ended abnormally: aborted turns now use a "Stopped" header and error turns use a "Failed" header (previously stayed fully expanded). Also fold turns that were interrupted mid-tool or before the assistant produced a final response; in that case the last activity is treated as the visible outcome and the break label is "Last step". The running turn remains flat.

### Fixed

- Keep the composer width constrained when expanded so it grows upward instead of stretching to full viewport width.

## [0.8.0] - 2026-07-24

### Added

- Branch a conversation from any completed user message with **Branch here**, which edits and resubmits the prompt in the same Pi session and FrostPi session file.
- Switch existing branches through a grouped VS Code QuickPick that shows current/other paths, message count, last update, and a bounded ending preview.
- Represent branch points as centered timeline milestones in the conversation view.
- Show Pi session-tree adapter availability in the Session actions menu; activating it performs a fresh capability probe.
- Package the private session-tree Pi extension as `dist/pi-extensions/session-tree.js` and inject it per Runtime with an isolated token and temporary result directory.
- Constrain Markdown inline-code file links to known text extensions so unrelated code tokens are not treated as file references.

### Changed

- Keep **Fork** as a distinct workflow that creates an independent FrostPi/Pi session while reusing the same composer seed extraction.

### Fixed

- Refresh context and session stats during active turns instead of only when a turn settles.

## [0.7.2] - 2026-07-24

### Added

- Open Markdown file links and exact inline-code file references in VS Code, including line, column, and line-range navigation resolved from the active session working directory.

### Changed

- Keep plain-text filenames as text instead of automatically rendering them as links.

## [0.7.1] - 2026-07-23

### Added

- Follow VS Code Chat `fontFamily`, `fontSize`, `editor.fontFamily`, and `editor.fontSize` settings for conversation messages and the composer.

### Changed

- Make composer `Tab` and `Shift+Tab` indent and outdent by two spaces, and continue simple `-` and `*` Markdown lists when pressing `Enter`.

## [0.7.0] - 2026-07-22

### Added

- Run Pi sessions in existing same-repository Git worktrees from one VS Code window. New offers a worktree picker when more than one is available; Resume discovers sessions across those worktrees. FrostPi does not create, delete, or manage worktrees.

### Changed

- Mark sessions outside the open workspace folders with a compact directory capsule on the status line.
- In Resume, list linked-worktree groups before the current workspace, ordered by recent activity, and use a branch icon on worktree rows.

### Fixed

- Show Pi provider and authentication errors in live and restored conversations when the failed assistant message contains no response text.
- Keep user-message code blocks inside the Webview while preserving horizontal scrolling within the code block.

## [0.6.2] - 2026-07-21

### Added

- Complete workspace files and directories through `@` using bounded, query-driven `fd` searches; selecting a directory continues completion within it.

### Changed

- Replace the cached 50,000-path mention catalog with cancellable per-query searches that respect ignore files, VS Code excludes, and configurable symlink handling.

### Fixed

- Keep file completion available with fd versions older than 10 while disabling unsupported directory rows, warn once about upgrading, and stop searches that exceed seven seconds.

## [0.6.1] - 2026-07-21

### Changed

- Let `Tab` accept the highlighted `/` and `@` completion option in the composer.
- Move Extension UI dismiss from a bottom Cancel button to a top-right close control on `select`, `input`, and `editor` cards.

### Fixed

- Keep the open-session dropdown order stable while multiple sessions stream; stop re-sorting by high-frequency view updates, and pick the most recently opened remaining session when the active one closes.
- Keep turn traces visible while Pi continues through tool iterations; collapse them only after the agent run settles, with the full turn duration.
- Honor Pi extension `set_editor_text` by replacing the session composer draft instead of appending through the selection-insert path.
- Keep composer text filled by extension commands such as `/input-file` after submit: clear the draft on send, and do not clear it again when `promptResult` succeeds.

## [0.6.0] - 2026-07-20

### Added

- Add a local `/editor` command that opens the composer draft in a temporary markdown tab and writes the saved buffer back when the tab closes.
- Add a composer expand control that fills the FrostPi panel for long drafts; Escape or the same control restores the normal layout.
- Collapse completed-turn tool, reasoning, and interim replies into one "Worked" summary above the final reply, with a labeled Reply break (`frostpi.conversation.collapseTurnTrace`, default on).

### Changed

- Move single-owner Webview styles into component-scoped Svelte stylesheets, and split remaining global CSS into `tokens`, `sessions`, `composer`, and `pickers` sheets for clearer ownership.

## [0.5.0] - 2026-07-20

### Added

- Render KaTeX math (`$…$`, `$$…$$`, `\(…\)`, `\[…\]`) and complete Mermaid fences in conversation messages. Incomplete Mermaid fences stay as source text while streaming.
- Copy the original Markdown text from user messages and individual assistant responses.
- Fork a conversation from any completed user message using its exact Pi session entry. FrostPi keeps the original session and Composer draft, opens a temporary named fork, and restores the selected text and images for editing before submission.

### Fixed

- Keep ModelPicker and Thinking Level menus compact and anchored within narrow VS Code sidebars, and keep the current model visible when opening ModelPicker.
- Keep the composer within the available Webview width when multiple images are pasted; compact attachment cards now keep filenames, sizes, and remove actions visible.

## [0.4.2] - 2026-07-19

### Fixed

- Prevent the model picker from auto-scrolling back to the current model when expanding or collapsing other provider groups; the initial scroll now only happens on first open.

## [0.4.1] - 2026-07-18

### Changed

- Custom proxy now uses one endpoint in Settings and the guided wizard. `host:port` or `http(s)://…` covers both HTTP and HTTPS traffic; `socks5://…` sets the SOCKS proxy. Older split `http` / `https` / `all` values are still read when the new endpoint is empty.

### Fixed

- Extension slash commands with arguments (for example `/toggle-web-proxy status`) run instead of being sent to the model when the separator after the command is a special space such as a non-breaking space.
- Resume discovers sessions when Pi `sessionDir` is a workspace-relative path such as `.pi/sessions`.
- Early auto-generated session titles stay visible after long follow-up turns; later renames still win.
- The model picker opens on the current model and keeps that row in view when space allows.

## [0.4.0] - 2026-07-18

### Added

- Show an ephemeral "Compacting context" status while `/compact` runs.
- Show follow-up prompts accepted during an active run as temporary "Queued" bubbles, then promote them into the conversation when Pi accepts them. Clear the queue on abort, stop, or process failure.
- Add `@Selection` and `@CurrentFile` as top mention completion items that insert path/line references only.

### Changed

- Open FrostPi on the onboarding home when no session is selected instead of auto-creating a new session.
- Remove the composer Add Context (+) menu; use `@` mentions for editor path/line references.
- Insert editor selection as `@path:start-end` without embedding selected code.
- Tighten the context usage hover card layout and labels.
- Keep a single root `CHANGELOG.md`; packaging copies it into the extension VSIX.
- License the product as AGPL-3.0-only and mark the VS Code extension package as publishable.
- Simplify proxy setup: accept bare `host:port`, default local loopback in `NO_PROXY`, and apply a single HTTP proxy to HTTPS when HTTPS is unset.

### Fixed

- Extension slash commands with arguments complete cleanly without waiting for a model turn.
- Keep `/` and `@` completion selection in view by scrolling the option list.
- Accept bare `host:port` values in the guided proxy wizard, matching Settings.

## [0.3.0] - 2026-07-17

### Added

- Add a compact, hideable session bar with session switching, closing, background activity, and required-input indicators.
- Add explicit loading for large or previously failed conversation histories.
- Add Pi-compatible `/compact [instructions]` handling with expandable compaction records in the conversation timeline.

### Changed

- Keep running sessions active in the background when creating, resuming, or selecting another session.
- Serialize Pi process startup and conversation-history loading to limit Extension Host resource spikes, and defer automatic loading for histories larger than 8 MiB.
- Treat unused new sessions as temporary until they accept a prompt or are renamed.
- Consolidate session actions in the Webview instead of duplicating them in the VS Code View title menu.

### Fixed

- Preserve Pi events received while prior conversation history is being loaded and replaced.
- Preserve the selected Pi session file while a resumed session waits to start.
- Keep the composer anchored to the bottom when the session bar is hidden.
- Correct code-block horizontal banding by preventing double translucent background stacking in `pre > code`.
- Correct composer text flush against the edge by reclaiming padding control from the VS Code Webview default reset.
- Correct CI failure in the `Verify VSIX` job by adding the missing `pnpm build` step.

## [0.2.2] - 2026-07-17

### Changed

- Display Pi extension notifications as severity-aware, multiline notices in the owning session conversation instead of transient Webview toasts.
- Present tool input arguments as compact inline values or readable blocks, and increase composer spacing.

### Fixed

- Preserve the first-observed order of notices within active turns so retries and extension messages appear between the surrounding thinking, tool, and response activity.
- Restore the context-usage detail card on hover by preventing metrics-row clipping and removing conflicting click toggling.

## [0.2.1] - 2026-07-17

### Added

- Add turn-based streaming conversation projection, pause-aware output following, and compact reasoning, tool, and response activity views.
- Add a CodeMirror composer with slash-command highlighting, text-only `@file` completion, and workspace file indexing.
- Add compact model and thinking-level pickers, detailed context usage, and process-start proxy modes with guided configuration.

### Changed

- Use incremental Webview bridge updates with explicit compatibility validation.
- Remove hover-driven model-row reflow and normalize model, thinking-level, and command typography.

### Fixed

- Correct `@file` completion activation and expose no-result and search-error states.
- Add a Webview-safe ID fallback for environments without `crypto.randomUUID`.
- Correct CodeMirror height, scrolling, focus-border, and hidden live-region behavior.
- Correct provider collapse and expansion state, including global expand and collapse controls.

## [0.1.1] - 2026-07-16

### Added

- Add model-aware thinking-level options and a dedicated selector.
- Add existing-session discovery, resume selection, `/resume` completion, and direct JSONL browsing.

### Changed

- Rework the header, conversation, composer, menus, and popovers for narrow sidebars.
- Consolidate editor selection and current-file actions into the Add Context menu.

### Fixed

- Correct Codicon font asset resolution inside VS Code Webviews.
- Strip ANSI terminal escape sequences from extension status, widget, title, and notification text.
- Avoid using generated Pi session filenames as FrostPi titles unless Pi or the user supplies a name.

## [0.1.0] - 2026-07-16

### Added

- Add the Pi RPC subprocess client with strict JSONL framing and failure recovery.
- Add the multi-session VS Code interface with restoration, streaming conversation, tool activity, images, models, thinking levels, commands, and extension UI.
- Add editor context capture, file navigation, Git-base diffs, diagnostics export, CSP, and trusted-workspace constraints.
- Add production builds, tests, VSIX verification, release scripts, and maintenance documentation.

[Unreleased]: https://github.com/frostime/pi-vscode-ui/compare/v0.16.7...HEAD
[0.16.7]: https://github.com/frostime/pi-vscode-ui/compare/v0.16.6...v0.16.7
[0.16.6]: https://github.com/frostime/pi-vscode-ui/compare/v0.16.5...v0.16.6
[0.16.5]: https://github.com/frostime/pi-vscode-ui/compare/v0.16.4...v0.16.5
[0.16.4]: https://github.com/frostime/pi-vscode-ui/compare/v0.16.3...v0.16.4
[0.16.3]: https://github.com/frostime/pi-vscode-ui/compare/v0.16.2...v0.16.3
[0.16.2]: https://github.com/frostime/pi-vscode-ui/compare/v0.16.1...v0.16.2
[0.16.1]: https://github.com/frostime/pi-vscode-ui/compare/v0.16.0...v0.16.1
[0.16.0]: https://github.com/frostime/pi-vscode-ui/compare/v0.15.5...v0.16.0
[0.15.5]: https://github.com/frostime/pi-vscode-ui/compare/v0.15.4...v0.15.5
[0.15.4]: https://github.com/frostime/pi-vscode-ui/compare/v0.15.3...v0.15.4
[0.15.3]: https://github.com/frostime/pi-vscode-ui/compare/v0.15.2...v0.15.3
[0.15.2]: https://github.com/frostime/pi-vscode-ui/compare/v0.15.1...v0.15.2
[0.15.1]: https://github.com/frostime/pi-vscode-ui/compare/v0.15.0...v0.15.1
[0.15.0]: https://github.com/frostime/pi-vscode-ui/compare/v0.14.5...v0.15.0
[0.14.5]: https://github.com/frostime/pi-vscode-ui/compare/v0.14.4...v0.14.5
[0.14.4]: https://github.com/frostime/pi-vscode-ui/compare/v0.14.3...v0.14.4
[0.14.3]: https://github.com/frostime/pi-vscode-ui/compare/v0.14.2...v0.14.3
[0.14.2]: https://github.com/frostime/pi-vscode-ui/compare/v0.14.1...v0.14.2
[0.14.1]: https://github.com/frostime/pi-vscode-ui/compare/v0.14.0...v0.14.1
[0.13.2]: https://github.com/frostime/pi-vscode-ui/compare/v0.13.1...v0.13.2
[0.13.1]: https://github.com/frostime/pi-vscode-ui/compare/v0.13.0...v0.13.1
[0.13.0]: https://github.com/frostime/pi-vscode-ui/compare/v0.12.0...v0.13.0
[0.12.0]: https://github.com/frostime/pi-vscode-ui/compare/v0.11.4...v0.12.0
[0.11.4]: https://github.com/frostime/pi-vscode-ui/compare/v0.11.3...v0.11.4
[0.11.3]: https://github.com/frostime/pi-vscode-ui/compare/v0.11.2...v0.11.3
[0.11.2]: https://github.com/frostime/pi-vscode-ui/compare/v0.11.1...v0.11.2
[0.11.1]: https://github.com/frostime/pi-vscode-ui/compare/v0.11.0...v0.11.1
[0.11.0]: https://github.com/frostime/pi-vscode-ui/compare/v0.10.4...v0.11.0
[0.10.4]: https://github.com/frostime/pi-vscode-ui/compare/v0.10.3...v0.10.4
[0.10.3]: https://github.com/frostime/pi-vscode-ui/compare/v0.10.2...v0.10.3
[0.10.2]: https://github.com/frostime/pi-vscode-ui/compare/v0.10.1...v0.10.2
[0.10.1]: https://github.com/frostime/pi-vscode-ui/compare/v0.10.0...v0.10.1
[0.10.0]: https://github.com/frostime/pi-vscode-ui/compare/v0.9.0...v0.10.0
[0.7.2]: https://github.com/frostime/pi-vscode-ui/compare/v0.7.1...v0.7.2
[0.7.1]: https://github.com/frostime/pi-vscode-ui/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/frostime/pi-vscode-ui/compare/v0.6.2...v0.7.0
[0.6.2]: https://github.com/frostime/pi-vscode-ui/compare/v0.6.1...v0.6.2
[0.6.1]: https://github.com/frostime/pi-vscode-ui/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/frostime/pi-vscode-ui/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/frostime/pi-vscode-ui/compare/v0.4.2...v0.5.0
[0.4.2]: https://github.com/frostime/pi-vscode-ui/compare/v0.4.1...v0.4.2
[0.4.1]: https://github.com/frostime/pi-vscode-ui/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/frostime/pi-vscode-ui/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/frostime/pi-vscode-ui/compare/v0.2.2...v0.3.0
[0.2.2]: https://github.com/frostime/pi-vscode-ui/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/frostime/pi-vscode-ui/compare/v0.1.1...v0.2.1
[0.1.1]: https://github.com/frostime/pi-vscode-ui/compare/10ca43a728ae697fe5b6fbfbf1bb40b607e5edcb...v0.1.1
[0.1.0]: https://github.com/frostime/pi-vscode-ui/commit/10ca43a728ae697fe5b6fbfbf1bb40b607e5edcb

