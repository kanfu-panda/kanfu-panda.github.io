---
layout: default
title: PDLC
permalink: /pdlc/
lang: en
wide: true
release:
  repo: kanfu-panda/pdlc-skills
  version: 1.7.61
description: PDLC — a Claude Code plugin that makes your AI coding agent prove its work. 39 slash commands from PRD → TDD → review → release, where test exit codes, not the AI saying "done", decide each step. Plus slow-SQL, EXPLAIN and deadlock diagnostics and quality reports; also installs into Codex, Copilot and Cursor. MIT-licensed and open source.
---

<div class="hero-section">
    <div class="hero-content">
        <h1>PDLC</h1>
        <p>A <strong>Claude Code plugin</strong> that gives Claude a complete Product Development Life Cycle workflow.</p>
        <p>39 standardized stages exposed as slash commands. Every artifact lands on disk, every stage updates a state machine, tests must exist before code — and whether they pass comes from exit codes, not from the AI. Soft conventions become hard contracts.</p>
        <div class="hero-links">
            <a href="https://github.com/kanfu-panda/pdlc-skills" class="cta-button">View on GitHub →</a>
            <a href="#install" class="github-link">Install</a>
        </div>
    </div>
</div>

<div class="content-section" markdown="1">

<div class="about-section">
    <h2>✨ Why PDLC</h2>
    <div class="about-grid">
        <div class="about-card">
            <h3>📝 Artifacts on disk</h3>
            <p>Every stage produces real files under <code>docs/</code>. No more "PRDs that only live in the chat transcript." You can <code>git diff</code> exactly what the AI did.</p>
        </div>
        <div class="about-card">
            <h3>📊 State machine per feature</h3>
            <p><code>docs/.pdlc-state/&lt;feature-id&gt;.json</code> records every stage transition. <code>/pdlc-status</code> always knows where each feature stands.</p>
        </div>
        <div class="about-card">
            <h3>🚦 Tests before code</h3>
            <p>A hard TDD red-light gate. Implementation is blocked until failing tests exist. No more retroactive "let me also write some tests."</p>
        </div>
        <div class="about-card">
            <h3>🔍 Self-check at every handoff</h3>
            <p>Each stage runs a self-audit before transitioning. Drift is caught at the stage boundary, not weeks later in review.</p>
        </div>
        <div class="about-card">
            <h3>🛠️ One-shot auto-repair</h3>
            <p>Auto-fix loops run at most once. Stubborn failures are surfaced to humans rather than spiraling in "fix → check → fix" forever.</p>
        </div>
        <div class="about-card">
            <h3>🧭 Explicit next_step</h3>
            <p>Every stage declares its successor. Multi-stage flows are command-driven, not memorized by you or the AI.</p>
        </div>
        <div class="about-card">
            <h3>🔁 Autonomous convergence (loop engineering)</h3>
            <p><code>/pdlc-loop-run</code> drives <code>tdd → implement → review</code> unattended until the feature is reviewed and waiting to ship — reading the state machine each round, with hard guardrails (max-steps / fail-stop / stuck-stop). For several features at once, <code>bin/pdlc-loop.sh --parallel N</code> gives each its own git worktree and orders them by dependency. Release always stays a human gate.</p>
        </div>
        <div class="about-card">
            <h3>✅ Standing quality gate</h3>
            <p><code>/pdlc-test-setup</code> <strong>actually runs</strong> each test command before writing it to config — anything that fails is left blank with a note on how to fix it, never guessed at (one wrong command poisons every downstream stage's verdict). <code>/pdlc-quality</code> then produces the quality report, plus a zero-dependency HTML you can double-click, print and sign.</p>
        </div>
        <div class="about-card">
            <h3>🧾 Exit codes decide</h3>
            <p>At the end of every stage the bundled advance script runs the tests, coverage and lint itself and writes the real exit codes into the state machine. A red check doesn't advance; neither does an implementation that edited the tests TDD wrote. When a test check fails, the script reruns it up to twice and names the flaky tests, but a green rerun still doesn't pass. The AI saying "all green" doesn't count.</p>
        </div>
        <div class="about-card">
            <h3>🎯 Every criterion has a test</h3>
            <p>Each acceptance criterion in the PRD is numbered, and each test says which one it covers. A script checks them one by one: a missing one is named and the feature doesn't advance, and skipped tests don't count. Criteria that can't be automated are marked for manual verification and listed for a human at review and release.</p>
        </div>
        <div class="about-card">
            <h3>🐢 Performance and databases</h3>
            <p>TDD writes query-count assertions for list and batch paths, so an N+1 turns the tests red. Your app's own SQL log (MyBatis, Hibernate, Django, GORM and others) can be searched for N+1 too. Slow queries are ranked into a Top N by total time, using the database's built-in statement statistics when there is no slow log; EXPLAIN names full scans, join columns without an index, fan-out, functions on a column and deep OFFSET; deadlock logs show both sides' statements and locks; duplicate and long-unused indexes are listed; every migration is checked against a safety list. MySQL, MariaDB and PostgreSQL — read-only, no database connection.</p>
        </div>
        <div class="about-card">
            <h3>🌐 More than one AI tool</h3>
            <p>Deepest support on Claude Code (plugin + statusline + loop engine). The same single-source SKILL bodies project to <strong>Codex</strong> as native skills, and to the <strong>Agent Skills open standard</strong> — read by Copilot, Gemini CLI, OpenCode and more. The per-feature state machine carries over across tools.</p>
        </div>
    </div>
</div>

<div class="recent-posts">
    <h2>🎯 What it does for you</h2>
    <div class="post-grid">
        <div class="post-card">
            <div class="post-content">
                <h3>Ship a feature end-to-end</h3>
                <p class="post-excerpt"><code>/pdlc-feature add phone-number verification to login</code> — PDLC walks through PRD → Design → TDD → Implement → Review, persisting every artifact along the way, then points you to <code>/pdlc-ship</code> for the release. For small features, <code>--lite</code> skips the PRD review and technical design; when a request is too big, it suggests splitting it into batches first.</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>Fix a bug with audit trail</h3>
                <p class="post-excerpt"><code>/pdlc-fix the pagination crash on empty lists</code> — locate, reproduce, fix, test, document. The defect file in <code>docs/04_testing/defects/</code> outlives the chat session. You can also paste a production stack trace or give a log path: it finds the root-cause exception and the first line in your project worth looking at (Java / Kotlin, Python, Go, Rust, Node.js).</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>See where every feature stands</h3>
                <p class="post-excerpt"><code>/pdlc-status</code> reads every state machine file and shows you at a glance which features are in PRD, which are in TDD red light, which are ready to ship. Add <code>--branches</code> to see teammates' progress on other branches, with a warning when two branches have both advanced the same feature.</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>Requirements change halfway</h3>
                <p class="post-excerpt"><code>/pdlc-prd &lt;feature-id&gt; --change "discount threshold is now 200"</code> — updates the PRD, lists the affected criteria, design, tests and code, and lets you confirm which stage to redo from. Hand-edited documents don't slip through either: if tests and code haven't caught up, later stages stop.</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>Split the work between people</h3>
                <p class="post-excerpt"><code>/pdlc-task plan &lt;feature-id&gt;</code> — every implementation and test task states which files it changes, which criteria it covers and what it depends on. Independent tasks never touch the same file, so they can be handed to different people.</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>Adopt a legacy project</h3>
                <p class="post-excerpt"><code>/pdlc-adopt scan</code> starts with a health report (string-built SQL, hard-coded passwords and the like, with file and line); <code>init</code> then reverse-engineers baseline docs and sets up the PDLC layout — without touching your code.</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>Run a retrospective with trends</h3>
                <p class="post-excerpt"><code>/pdlc-retro</code> compares the current iteration against past data captured in state machines — surfacing trends like "review pass rate dropped" or "TDD red-light skipped this sprint." Working time is counted separately from waiting between stages, and the tests that flake most often are listed.</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>Refactor old code with a safety net</h3>
                <p class="post-excerpt"><code>/pdlc-refactor split the order service</code> — snapshots your tests and check config before touching the code, then re-runs the checks and compares at the end. If existing tests were changed, it doesn't advance unless you approve. Red or missing unit tests have to be sorted out first.</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>Catch what green tests miss</h3>
                <p class="post-excerpt"><code>/pdlc-review</code> compares changed APIs with the live version and names anything that would break existing callers. It also checks timeouts, retries, idempotency, transaction boundaries and string-built SQL; writes involving money, stock or coupons don't pass without idempotency. Submit and upload code gets extra checks: retrying before an answer arrives, closing a dialog mid-submit, and how much memory images and archives take once unpacked.</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>A Java service hangs, burns CPU or runs out of memory</h3>
                <p class="post-excerpt"><code>/pdlc-fix the order service hangs now and then</code> — tells you which files to export, then reads thread dumps, heap histograms and OutOfMemoryError logs to find deadlocks, exhausted connection pools, the lines using the most CPU and objects that keep growing, mapped to your code. Java 8 and later, read-only, no server connection; when the evidence is thin it says it can't tell.</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>An endpoint or a query is slow</h3>
                <p class="post-excerpt"><code>/pdlc-perf get order search P95 under 50ms</code> — measure a baseline, change one thing at a time and re-measure with the same command; EXPLAIN findings come with the fix for MySQL and for PostgreSQL, and the report records measured before/after numbers.</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>Intermittent timeouts, deadlocks in the log</h3>
                <p class="post-excerpt"><code>/pdlc-adopt scan --locks innodb-status.txt</code> — both sides of each deadlock with their statements and locks, long transactions and lock waits, plus a fix when the cause is visible.</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>Check quality, then release</h3>
                <p class="post-excerpt"><code>/pdlc-quality</code> gives a red/green table for coverage, core-flow E2E, lint and performance budgets; <code>/pdlc-ship</code> collects reviewed features and writes the CHANGELOG and release notes, while a human confirms the tag. If your team releases through its own process, <code>--record &lt;version&gt;</code> just marks the features as shipped.</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>Not sure which command fits</h3>
                <p class="post-excerpt"><code>/pdlc-help intermittent API timeouts</code> — looks at the project first, then recommends commands and their order. <code>/pdlc-adopt note</code> writes a short usage note into <code>CLAUDE.md</code> / <code>AGENTS.md</code>, so a new session or another tool knows the project uses PDLC.</p>
            </div>
        </div>
    </div>
</div>

<div class="about-section">
    <h2>📦 The 39 commands, three layers</h2>
    <div class="about-grid">
        <div class="about-card">
            <h3>Layer 1 · Entry points (4)</h3>
            <p><code>/pdlc-feature</code> · <code>/pdlc-fix</code> · <code>/pdlc-status</code> · <code>/pdlc-help</code></p>
            <p style="opacity: 0.75; font-size: 0.9em;">One-sentence prompts drive the whole chain.</p>
        </div>
        <div class="about-card">
            <h3>Layer 2 · Stages (11)</h3>
            <p><code>prd</code> · <code>design</code> · <code>tdd</code> · <code>implement</code> · <code>review</code> · <code>e2e</code> · <code>refactor</code> · <code>ship</code> · <code>deploy</code> · <code>retro</code> · <code>task</code></p>
            <p style="opacity: 0.75; font-size: 0.9em;">Fine-grained control over individual stages.</p>
        </div>
        <div class="about-card">
            <h3>Layer 3 · Tools (24)</h3>
            <p>Test setup / quality gate / UI / DB design and migrations / architecture / security / perf (slow queries, EXPLAIN, locks) / code-gen / scaffolding / i18n / changelog / bootstrap / adopt (incl. the project AI note) / onboard / autonomous loop / settings (statusline, guard hooks) / feature relations / standards / etc.</p>
            <p style="opacity: 0.75; font-size: 0.9em;">Specialized stages you can invoke explicitly.</p>
        </div>
        <div class="about-card">
            <h3>Distribution</h3>
            <p>Shipped as a standard <strong>Claude Code plugin</strong>. <code>~/.claude/plugins/pdlc/</code> after install. Other tools get 37 skills with <code>npx skills add kanfu-panda/pdlc-skills</code>.</p>
            <p style="opacity: 0.75; font-size: 0.9em;">MIT license · open source on GitHub.</p>
        </div>
    </div>
</div>

<h2 id="install">⬇️ Install</h2>

<div class="about-grid">
    <div class="about-card">
        <h3>One-liner (global)</h3>
        <p>Installs to <code>~/.claude/plugins/pdlc/</code>. No clone needed.</p>
        <pre><code>curl -fsSL https://raw.githubusercontent.com/kanfu-panda/pdlc-skills/main/install.sh \
  | bash -s -- --global</code></pre>
    </div>
    <div class="about-card">
        <h3>Project-scoped</h3>
        <p>Installs into a specific project's <code>.claude/plugins/pdlc/</code>.</p>
        <pre><code>curl -fsSL https://raw.githubusercontent.com/kanfu-panda/pdlc-skills/main/install.sh \
  | bash -s -- --project /path/to/my-project</code></pre>
    </div>
</div>

### Equivalent native commands

If you'd rather use Claude Code's plugin CLI directly:

```bash
claude plugin marketplace add kanfu-panda/pdlc-skills
claude plugin install pdlc@pdlc-skills
```

### Upgrade and requirements

```bash
curl -fsSL https://raw.githubusercontent.com/kanfu-panda/pdlc-skills/main/install.sh \
  | bash -s -- --upgrade --global
```

The state-advance, EXPLAIN and loop scripts need `jq` 1.6 or newer: `brew install jq` on macOS, `apt install jq` on Linux, `winget install jqlang.jq` on Windows (which also needs Git for Windows; Windows support has only been tested by simulation, not on a real machine yet). See [Releases](https://github.com/kanfu-panda/pdlc-skills/releases) for what changed in each version.

### Verify the install

```bash
claude plugin list | grep pdlc
# expected: pdlc@pdlc-skills  Version: {{ page.release.version }}  Status: ✔ enabled
```

After restarting your Claude Code session, type `/` and start typing `pdlc-` — autocomplete will show all 39 sub-commands.

## 🧪 Quick start (3 steps)

```bash
# 1. Install
curl -fsSL https://raw.githubusercontent.com/kanfu-panda/pdlc-skills/main/install.sh \
  | bash -s -- --global

# 2. Ship a feature (in Claude Code)
/pdlc-feature add a captcha to login

# 3. Fix a bug
/pdlc-fix the pagination crash on empty lists
```

Check progress any time with `/pdlc-status`; not sure which command fits? Try `/pdlc-help <what you want, in a sentence>`.

## 🛡️ The Iron Law

Every Layer 1 / Layer 2 stage that **produces artifacts** enforces six invariants. Read-only stages (such as `/pdlc-status`) are exempt.

1. **Persist to disk** — every artifact is a real file, not just chat output
2. **Update the state machine** — every completed stage writes `docs/.pdlc-state/<feature-id>.json`
3. **Tests first** — code cannot be implemented until a failing test exists (TDD red light)
4. **Self-check** — every stage runs a self-audit before handing off
5. **One-shot repair** — auto-fix loops run at most once; stubborn failures get flagged for humans
6. **State must advance** — a successful stage must move `current_stage` forward; a stage that didn't advance fails loudly, so autonomous loops can't spin on stale state

## 📁 Target-project contract

When a stage runs, it reads and writes these paths in your project:

```
docs/00_standards/coding/                          # coding standards (read-only)
docs/00_standards/test-commands.yml                # test / coverage / lint commands; exit codes decide
docs/01_requirements/prd/                          # PRDs
docs/02_design/{api,database,architecture,ui-ux}/  # technical design
docs/03_development/                               # developer manuals
docs/04_testing/{unit-tests,e2e-tests,defects,...} # tests & defects
docs/05_deployment/                                # deployment docs
docs/06_tasks/                                     # in-stage task tracking
docs/07_reviews/{doc,code,design,retro,quality}/   # review records and quality reports
docs/.pdlc-state/<feature-id>.json                 # per-feature state machine
CLAUDE.md / AGENTS.md                              # PDLC usage note for the project's AI (/pdlc-adopt note, optional)
```

<h2 id="posts">📚 Articles</h2>

The thinking behind PDLC, from concepts to a real project end to end — plus the launch and release notes:

{% include project-posts.html project="pdlc" %}

## 📄 License

MIT. Use it, fork it, ship it. Source code, issue tracker, and full documentation: **[github.com/kanfu-panda/pdlc-skills](https://github.com/kanfu-panda/pdlc-skills)**.

## ❓ FAQ

**Q: Does it work without Claude Code?**
PDLC has the deepest support on Claude Code — the full plugin with statusline and the autonomous loop engine. Other tools go through the [Agent Skills open standard](https://agentskills.io/specification): `npx skills add kanfu-panda/pdlc-skills` lets you pick Codex, Copilot, Cursor, Gemini CLI and more, or `install.sh --target agents | codex` installs a projection that passes the official validator. Verified end to end: Claude Code, Codex, GitHub Copilot CLI and Grok CLI — the last three passed a state-integrity admission gate on real runs (a deliberately red test, to see whether checks come from real exit codes). On Codex, `adapters/codex-loop-run.sh` also runs the autonomous `tdd → implement → review` loop, with release still a human gate. The per-feature state machine (`docs/.pdlc-state/`) carries over across tools. In tools without slash commands, just say `follow pdlc-feature: <requirement>`; the platform-neutral [methodology doc](https://github.com/kanfu-panda/pdlc-skills/blob/main/docs/pdlc-methodology.md) can also go into your project rules.

**Q: Which databases and languages does it support?**
It isn't tied to a database or ORM. The slow-query, EXPLAIN, index and lock scripts read the native output of MySQL, MariaDB and PostgreSQL (including PostgreSQL CSV and JSON logs) — read-only, no database connection. Query-count assertions use whatever counter your stack has: Hibernate Statistics, datasource-proxy, Django `assertNumQueries`, SQLAlchemy events, sqlx tracing or the statement log. Test, coverage and lint commands live in `docs/00_standards/test-commands.yml`, so Java, Python, Go, Rust and Node all run from that one file; `/pdlc-test-setup` actually runs each command before writing it there.

**Q: Will it modify my code without asking?**
Stages that produce artifacts do write files (under `docs/` and your code base when implementing). Each stage runs a self-check and surfaces a handoff before continuing to the next. Your normal Claude Code permission prompts still apply.

**Q: How do I customize templates?**
Clone the repo, edit `references/templates/*.md` or `skills/pdlc-*/SKILL.md`, then run `bash install.sh --global` from the clone to install your customized version. See [CONTRIBUTING.md](https://github.com/kanfu-panda/pdlc-skills/blob/main/CONTRIBUTING.md).

**Q: Found a bug or want to discuss?**
Use [GitHub Discussions](https://github.com/kanfu-panda/pdlc-skills/discussions) for design/usage questions, [Issues](https://github.com/kanfu-panda/pdlc-skills/issues) for confirmed bugs. For private security concerns, see the project's [SECURITY.md](https://github.com/kanfu-panda/pdlc-skills/blob/main/SECURITY.md).

</div>
