# Feature Specification: Terminal Mode

**Feature Branch**: `feat/terminal-portfolio-mode`

**Created**: 2026-08-25

**Status**: Draft

**Input**: User description: "Terminal Mode: an optional, opt-in terminal-style command-line entry point on the portfolio, live for all visitors, opened via a small icon button in the StoryProgressNav control row plus a `~` keyboard shortcut. It opens as a true modal overlay modelled on ProjectDetailModal, dynamically imported. Visitors type commands (help, about/bio, skills, projects, experience/history, contact/social, clear) instead of clicking nav, to explore the same content that already exists elsewhere on the site, sourced live through the existing content loader — never hardcoded or duplicated. Easter eggs: sudo rm -rf / (refused, plain string comparison, nothing executed), matrix (falling-character rain rendered as plain text, no canvas), theme (cycles classic green/amber/retro light, scoped to the terminal's own surface only), whoami, date. English-only for v1; command tokens stay locale-invariant for future i18n."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Explore the portfolio by typing commands (Priority: P1)

A visitor discovers the terminal entry point, opens it, and uses `help` to see what's available, then runs the core content commands to learn who I am, what I've built, and how to reach me — without ever leaving the terminal or falling back to normal nav.

**Why this priority**: This is the entire premise of the feature. Without a working `help` and the six core content commands, there is nothing to easter-egg around — this alone is a complete, shippable, demonstrable feature.

**Independent Test**: Open the terminal, run `help`, then run each of `about`, `skills`, `projects`, `experience`, `contact`, and `clear` in turn. Each returns real portfolio content matching what's shown elsewhere on the site, and `clear` empties the output.

**Acceptance Scenarios**:

1. **Given** a visitor opens the terminal for the first time, **When** they type `help`, **Then** they see every available command listed with a one-line description.
2. **Given** the terminal is open, **When** a visitor types `about` (or its alias `bio`), **Then** they see the current professional summary and roles.
3. **Given** the terminal is open, **When** a visitor types `skills`, **Then** they see the technical stack grouped by category, matching the site's existing tech-stack content.
4. **Given** the terminal is open, **When** a visitor types `projects`, **Then** they see the top projects with a short description, tags, and links, matching the site's existing project list.
5. **Given** the terminal is open, **When** a visitor types `experience` (or its alias `history`), **Then** they see work history in reverse-chronological order, with any ongoing role shown the same way the rest of the site describes it (not a raw placeholder).
6. **Given** the terminal is open, **When** a visitor types `contact` (or its alias `social`), **Then** they see an email address, GitHub link, and LinkedIn link.
7. **Given** prior command output is visible, **When** a visitor types `clear`, **Then** the output area becomes empty.
8. **Given** the terminal is open, **When** a visitor types a command that doesn't exist, **Then** they see a "command not found" message that points them back to `help`, regardless of the casing they typed.

---

### User Story 2 - Use the terminal without a mouse (Priority: P2)

A visitor who navigates by keyboard, uses a screen reader, or is on a touchscreen can open, operate, and close the terminal entirely without a pointing device, and gets output announced sensibly rather than not at all or all at once.

**Why this priority**: A command-line interface is inherently keyboard-first, but the feature only actually reaches that audience if focus management, live-region announcements, and touch input are correct. This is what makes User Story 1 usable by everyone, not just mouse users on desktop.

**Independent Test**: Using only the keyboard, open the terminal (via the icon button's focus or the `~` shortcut), tab to the input, run a command, recall it with the Up arrow, and close the terminal with Escape — all without touching a mouse. Separately, confirm the output region is announced by a screen reader once per submitted command, not once per keystroke.

**Acceptance Scenarios**:

1. **Given** the terminal is closed, **When** a visitor presses the `~` key (outside of any text field), **Then** the terminal opens and keyboard focus moves into its input.
2. **Given** the terminal is open, **When** a visitor presses Escape, **Then** the terminal closes and keyboard focus returns to wherever it was before the terminal opened.
3. **Given** a visitor has run several commands, **When** they press the Up arrow in the input, **Then** the input fills with their previously run commands, most recent first, and Down arrow moves back toward the present.
4. **Given** a screen reader is active, **When** a command is submitted, **Then** its output is announced once; typing in the input does not trigger an announcement on every keystroke.
5. **Given** a visitor is on a touch device with no physical keyboard, **When** they tap the terminal's output area or a quick-command chip, **Then** the on-screen keyboard opens (for the input) or the command runs immediately (for a chip) — either way, no command requires a mouse-only interaction.

---

### User Story 3 - Discover the easter eggs (Priority: P3)

A visitor who explores past the obvious commands finds a handful of playful extras — a refused deletion attempt, a digital-rain effect, a switchable color scheme, and a couple of witty one-liners — that reward curiosity without being necessary to get value from the terminal.

**Why this priority**: These are delight, not core value — User Stories 1 and 2 stand on their own without them. They're still worth shipping because they're what makes a terminal easter egg feel like an easter egg rather than a bare command list.

**Independent Test**: With the terminal open, run `sudo rm -rf /`, `matrix`, `theme` (multiple times), `whoami`, and `date` in isolation from the rest of the suite, and confirm each behaves as described with nothing else in the terminal broken by having run them.

**Acceptance Scenarios**:

1. **Given** the terminal is open, **When** a visitor types `sudo rm -rf /`, **Then** nothing on the site is affected and an in-character refusal message is shown instead.
2. **Given** the terminal is open, **When** a visitor types `matrix`, **Then** a falling-character animation plays in the output area; if they have reduced-motion enabled at the OS level, a single static frame is shown instead with no animation.
3. **Given** the matrix animation is already playing, **When** a visitor types `matrix` again, **Then** the animation stops cleanly with no leftover flicker or duplicated effect.
4. **Given** the terminal is open, **When** a visitor types `theme` repeatedly, **Then** the color scheme advances through classic green, amber, and retro light in a fixed rotation, and the current choice is still in effect the next time a command runs (until the terminal is closed or the page is reloaded).
5. **Given** the terminal is open, **When** a visitor types `whoami` or `date`, **Then** they see a short, in-character response rather than a generic system value.

---

### Edge Cases

- What happens when a visitor presses Enter with an empty input? Nothing is added to the output — no blank line, no history entry.
- What happens when a visitor types a command in a different case, e.g. `HELP` or `Help`? It resolves the same as `help`.
- What happens if a visitor triggers `matrix` and then immediately backgrounds the browser tab? The animation stops consuming resources while hidden and resumes (or is cleanly restartable) when the tab is visible again.
- What happens on a very narrow screen (roughly a small phone in portrait, ~320–360px wide)? Long output lines wrap instead of forcing the page or the terminal to scroll sideways.
- What happens if a visitor pastes a very long string into the input? The terminal accepts and displays it without breaking the layout; it's still handled as a single (almost certainly unrecognized) command.
- What happens if the terminal's code fails to load (e.g. a network hiccup fetching its bundle)? The rest of the portfolio remains fully usable — the terminal is an additive entry point, not a dependency for reaching any existing content.
- What happens if a visitor types `sudo` followed by something other than `rm -rf /`? They get a shorter, still in-character refusal rather than the specific deletion-themed message, and still nothing is executed.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST provide a `help` command that lists every available command with a one-line description.
- **FR-002**: System MUST provide `about` (alias `bio`) returning the current professional summary and roles, sourced from the site's existing profile content.
- **FR-003**: System MUST provide `skills`, returning the technical stack grouped by category, sourced from the site's existing skills content.
- **FR-004**: System MUST provide `projects`, listing the site's top projects with a short description, tags, and links, sourced from the site's existing project content — summary only, no expanded case-study view inside the terminal.
- **FR-005**: System MUST provide `experience` (alias `history`), listing work history most-recent-first, sourced from the site's existing experience content, and MUST display an ongoing role the same way the rest of the site does rather than a raw internal placeholder.
- **FR-006**: System MUST provide `contact` (alias `social`), outputting an email address, GitHub link, and LinkedIn link, sourced from the site's existing contact content.
- **FR-007**: System MUST provide `clear`, which empties the terminal's visible output.
- **FR-008**: System MUST recognize `sudo rm -rf /` (and near variants beginning with `sudo`) as a fixed phrase and respond with a refusal message; the system MUST NOT execute, delete, or alter anything as a result of any terminal input.
- **FR-009**: System MUST provide `matrix`, a falling-character animation effect confined to the terminal's own output area; running it again while active MUST stop it cleanly with no duplicated or leaked effect.
- **FR-010**: System MUST substitute a single static, non-animated frame for `matrix` when the visitor has OS-level reduced-motion enabled, using the site's existing reduced-motion detection rather than a new one.
- **FR-011**: System MUST provide `theme`, cycling the terminal's own color scheme through classic green, amber, and retro light on a fixed rotation; this choice MUST be confined to the terminal's own surface and MUST NOT change the rest of the site's light/dark appearance.
- **FR-012**: The `theme` choice MUST persist for as long as the terminal session is open (including across close/reopen within the same page load); it MAY reset on a full page reload.
- **FR-013**: System MUST provide `whoami` and `date`, each returning a short, in-character response.
- **FR-014**: System MUST treat command names case-insensitively (`HELP`, `Help`, and `help` all resolve identically).
- **FR-015**: System MUST respond to any unrecognized input with a message that says the command was not found and points the visitor back to `help`.
- **FR-016**: System MUST ignore Enter presses on an empty input — no blank output line, no history entry.
- **FR-017**: System MUST let a visitor recall previously submitted commands via the Up and Down arrow keys, most recent first.
- **FR-018**: System MUST announce submitted command output to assistive technology once per submission, and MUST NOT announce anything on individual keystrokes.
- **FR-019**: The terminal MUST be fully operable using only a keyboard: opening it, focusing its input, submitting commands, recalling history, and closing it all have keyboard-only paths.
- **FR-020**: The terminal MUST be fully operable on touch devices, including a way to run commands that does not require a physical keyboard.
- **FR-021**: The terminal MUST open via a visible control in the site's existing navigation area, and MAY also open via a `~` keyboard shortcut when focus is not inside a text input, textarea, or other editable field.
- **FR-022**: Opening the terminal MUST NOT permanently alter or navigate away from the visitor's current scroll position on the underlying page; closing it MUST return the visitor to where they were.
- **FR-023**: The terminal's code MUST NOT be required for the rest of the portfolio to load or function — it is an additive entry point, not a navigation dependency.
- **FR-024**: All content returned by commands (about/skills/projects/experience/contact) MUST be read from the site's single existing source of that content at the time the command runs, never duplicated into a separate copy that could drift out of sync.

### Key Entities

- **Command**: A named terminal capability (e.g. `help`, `skills`). Has one canonical name, zero or more aliases, a one-line description (shown by `help`), and produces output when run.
- **Command History Entry**: One previously submitted input string, kept for the current terminal session only, recalled via Up/Down.
- **Terminal Theme**: One of exactly three named color schemes (classic green, amber, retro light) applied only to the terminal's own surface, independent of the site's own light/dark appearance.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A first-time visitor can see every available command's name and purpose by running a single command (`help`), without consulting any documentation outside the terminal.
- **SC-002**: Every command's output appears with no perceptible delay (data is already available on the page; no command waits on a new network request).
- **SC-003**: The `matrix` animation consumes no meaningful CPU while its browser tab is not in the foreground.
- **SC-004**: A visitor can complete the full sequence of opening the terminal, running a command, and closing it again using only a keyboard, with zero required mouse interactions.
- **SC-005**: A visitor with reduced-motion enabled sees no animated motion originating from the terminal at any point.
- **SC-006**: If the terminal fails to load for any reason, 100% of the portfolio's other content and navigation remains reachable and functional.

## Assumptions

- Terminal Mode ships visible to all visitors in v1 — it is not gated behind an experimental-features flag.
- English is the only shipped language for v1; command names and the terminal's own chrome text (help listing, error messages, easter-egg responses) are written so that translation later doesn't require renaming any command.
- `projects` stays summary-only in v1; a visitor who wants full case-study detail is expected to use the site's existing project detail view, not a terminal drill-down.
- Command history does not persist across a full page reload — it exists only for the current terminal session.
- The mobile quick-command chip row (referenced in User Story 2's touch requirement) ships as part of v1 rather than a later fast-follow, since touch operability is already a P2 requirement.
- "Reduced motion" and "screen reader" behavior are validated against the site's existing conventions and helpers rather than introduced fresh for this feature.
- No new backend, API, or data store is introduced; every command reads content the site already loads for its normal pages.
