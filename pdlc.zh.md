---
layout: default
title: PDLC
permalink: /pdlc/
lang: zh
wide: true
release:
  repo: kanfu-panda/pdlc-skills
  version: 1.7.61
description: PDLC —— 让 AI 编程助手拿出证据的开源 Claude Code 插件：39 条命令覆盖 PRD → 设计 → TDD → 实现 → 评审 → 发布，每一步过没过看测试命令的退出码，不信 AI 说"做好了"。另有慢 SQL、EXPLAIN、死锁诊断与质量报告；Codex、Copilot、Cursor 等也能装。MIT 开源。
---

<div class="hero-section">
    <div class="hero-content">
        <h1>PDLC</h1>
        <p>给 <strong>Claude Code</strong> 加上"产品开发生命周期"工作流的开源插件。</p>
        <p>39 个标准化阶段，全部以斜杠命令暴露。每份产物落到磁盘、每个阶段更新状态机、实现前必须有失败的测试，测试过没过看退出码，不看 AI 的自述。让"软规范"变成"硬契约"。</p>
        <div class="hero-links">
            <a href="https://github.com/kanfu-panda/pdlc-skills" class="cta-button">在 GitHub 查看 →</a>
            <a href="#install" class="github-link">查看安装</a>
        </div>
    </div>
</div>

<div class="content-section" markdown="1">

<div class="about-section">
    <h2>✨ 为什么需要 PDLC</h2>
    <div class="about-grid">
        <div class="about-card">
            <h3>📝 产物落盘</h3>
            <p>每个阶段都产出磁盘上的真实文件到 <code>docs/</code>，杜绝"PRD 只活在对话里"。可以 <code>git diff</code> 看 AI 真的做了什么。</p>
        </div>
        <div class="about-card">
            <h3>📊 每个功能一份状态机</h3>
            <p><code>docs/.pdlc-state/&lt;feature-id&gt;.json</code> 记录每次阶段流转。<code>/pdlc-status</code> 永远知道每个功能进展到哪。</p>
        </div>
        <div class="about-card">
            <h3>🚦 先有测试，再写代码</h3>
            <p>真正的 TDD 红灯门禁。实现阶段被失败的测试挡住，不能跳。再没有"写完了顺手补几个测试"。</p>
        </div>
        <div class="about-card">
            <h3>🔍 阶段交接前必自检</h3>
            <p>每个阶段在交接前跑一次自检。偏差在边界拦截，不会拖到几周后的评审才被发现。</p>
        </div>
        <div class="about-card">
            <h3>🛠️ 自动修复仅一轮</h3>
            <p>自动修复循环至多跑一次。卡壳的失败会向上抛给人，杜绝"修复 → 检查 → 再修复"的死循环。</p>
        </div>
        <div class="about-card">
            <h3>🧭 每阶段显式 next_step</h3>
            <p>每个阶段都声明下一步是什么。多阶段串联由命令驱动，不靠脑子记，也不靠 AI 记。</p>
        </div>
        <div class="about-card">
            <h3>🔁 自主收敛（Loop 工程）</h3>
            <p><code>/pdlc-loop-run</code> 无人值守推进 <code>tdd → implement → review</code>，直到功能评审通过、等待发布——每轮读状态机决定下一跳，带硬护栏（上限停机 / fail-stop / stuck-stop）。多个功能一起推时，<code>bin/pdlc-loop.sh --parallel N</code> 给每个功能一个独立 git worktree，按依赖排序。发布永远是人工闸门。</p>
        </div>
        <div class="about-card">
            <h3>✅ 常设质量闸门</h3>
            <p><code>/pdlc-test-setup</code> 把每条测试命令<strong>真跑一遍</strong>再写进配置——跑不通的留空并说明怎么补，绝不写没验证过的命令（一条猜错的命令会污染下游每个阶段的判定）。<code>/pdlc-quality</code> 据此出质量报告，同时给一份零依赖、能双击打开、可打印签字的 HTML。</p>
        </div>
        <div class="about-card">
            <h3>🧾 过没过，退出码说了算</h3>
            <p>每个阶段收尾都由自带的推进脚本亲自跑测试、覆盖率、lint，按真实退出码写进状态机。检查没过就不推进；实现阶段改了 TDD 写好的测试，也不推进。测试没过时脚本会再跑最多两次，点名哪几条测试时好时坏，但重跑变绿也不放行。AI 说"全部通过"不算数。</p>
        </div>
        <div class="about-card">
            <h3>🎯 验收标准逐条对上测试</h3>
            <p>PRD 里每条验收标准都有编号，测试上方标明验的是哪一条，由脚本逐条核对：漏了的点名、不推进，跳过的测试不算数。确实没法自动测的标成人工验证，评审和发版时单独列出来给人确认。</p>
        </div>
        <div class="about-card">
            <h3>🐢 性能与数据库</h3>
            <p>TDD 为列表、批量接口写 SQL 条数断言，N+1 会让测试变红；应用自己的 SQL 日志（MyBatis、Hibernate、Django、GORM 等）也能拿来找 N+1；慢查询按总耗时排出 Top N，没有慢日志就用数据库自带的语句统计；EXPLAIN 点名全表扫描、关联列缺索引、扇出、列上套函数、深分页；死锁日志列出双方的语句与锁；重复、长期没用到的索引点名列出；迁移逐条对照安全清单。MySQL、MariaDB、PostgreSQL 通用，只读、不连库。</p>
        </div>
        <div class="about-card">
            <h3>🌐 不止 Claude Code 一个工具</h3>
            <p>Claude Code 上支持最完整（插件 + 状态栏 + Loop 引擎）。同一份单一源 SKILL 正文投影到 <strong>Codex</strong> 成原生 skill，也按 <strong>Agent Skills 开放标准</strong>投影一份，Copilot、Gemini CLI、OpenCode 等都读得到——每功能状态机可跨工具延续。</p>
        </div>
    </div>
</div>

<div class="recent-posts">
    <h2>🎯 它能帮你做什么</h2>
    <div class="post-grid">
        <div class="post-card">
            <div class="post-content">
                <h3>端到端做一个新功能</h3>
                <p class="post-excerpt"><code>/pdlc-feature 给用户登录加手机号验证</code> —— PDLC 串完 PRD → 设计 → TDD → 实现 → 评审，每个阶段都把产物落盘，做完提示你用 <code>/pdlc-ship</code> 发布。小功能加 <code>--lite</code>，跳过 PRD 评审和技术设计；需求太大时，先建议分几批做。</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>修 bug 留下完整审计</h3>
                <p class="post-excerpt"><code>/pdlc-fix 翻页在空列表上崩溃</code> —— 定位、复现、修、测、文档。<code>docs/04_testing/defects/</code> 下的缺陷记录比对话长存。也可以直接贴线上报错堆栈或给日志路径，它会找到根因异常，定位到项目里最先该看的那一行（Java / Kotlin、Python、Go、Rust、Node.js）。</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>一眼看每个功能在哪个阶段</h3>
                <p class="post-excerpt"><code>/pdlc-status</code> 读所有状态机文件，一屏告诉你：哪些功能在 PRD、哪些在 TDD 红灯、哪些可以发布。加 <code>--branches</code> 汇总同事在其它分支上的进度，同一功能被两头推进了会提前标出来。</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>需求做到一半改了</h3>
                <p class="post-excerpt"><code>/pdlc-prd &lt;功能ID&gt; --change "满减门槛改成 200"</code> —— 改好 PRD，列出受影响的验收标准、设计、测试和代码，由你确认从哪一步重做。直接手改了文档也不会漏：测试和代码没跟上，后面的阶段会拦下。</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>把任务分给几个人做</h3>
                <p class="post-excerpt"><code>/pdlc-task plan &lt;功能ID&gt;</code> —— 每个实现、测试任务写明改哪些文件、对应哪条验收标准、依赖谁；互不依赖的任务不改同一个文件，方便分头做。</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>把老项目接入 PDLC</h3>
                <p class="post-excerpt"><code>/pdlc-adopt scan</code> 先出一份健康检查报告（SQL 拼接、硬编码密码等，带文件和行号），<code>init</code> 再逆向生成基线文档、搭好 PDLC 目录 —— 不动你的代码。</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>带趋势的迭代复盘</h3>
                <p class="post-excerpt"><code>/pdlc-retro</code> 把本期与历史状态机里的数据对比 —— "评审通过率下降"、"这一期 TDD 红灯被跳过"等趋势直接浮现。干活的用时和阶段之间的等待分开算，最常时好时坏的测试也会列出来。</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>重构老代码不心虚</h3>
                <p class="post-excerpt"><code>/pdlc-refactor 拆分订单服务</code> —— 动手前先给测试和检查配置留底，收尾时重跑检查并比对；原有测试被改过就不推进，除非你同意。单测是红的要先修绿，没有测试要先补上。</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>测试全绿，也查得出隐患</h3>
                <p class="post-excerpt"><code>/pdlc-review</code> 拿改动的接口和线上版本逐项比，点名会弄坏旧调用方的变更；再查超时、重试、幂等、事务边界和拼接 SQL，涉及钱、库存、券的写入口没有幂等不放行。提交和上传还会多查几处：没等到答复就重试、提交中关掉弹窗、图片和压缩包解开后占多少内存。</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>Java 服务卡死、CPU 飙高、内存溢出</h3>
                <p class="post-excerpt"><code>/pdlc-fix 订单服务偶尔卡死</code> —— 先告诉你该导出哪些文件，再从线程快照、对象统计和内存溢出日志里找出死锁、借光的连接池、最耗 CPU 的代码行和一直在涨的对象，对到项目代码。支持 Java 8 起，只读、不连服务器；证据不够就说无法判定。</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>接口慢、SQL 慢</h3>
                <p class="post-excerpt"><code>/pdlc-perf 订单搜索 P95 降到 50ms</code> —— 先测基线，再逐项改、用同一条命令复测；EXPLAIN 的结论附 MySQL 和 PostgreSQL 各自的改法，报告写改前改后的实测数字。</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>偶发超时、日志里有死锁</h3>
                <p class="post-excerpt"><code>/pdlc-adopt scan --locks innodb-status.txt</code> —— 列出死锁双方的语句和锁、长事务、锁等待，看得出原因时给改法。</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>上线前把关，然后发版</h3>
                <p class="post-excerpt"><code>/pdlc-quality</code> 出覆盖率、核心流程 E2E、lint、性能预算的红绿表；<code>/pdlc-ship</code> 收齐评审通过的功能，写 CHANGELOG 和发布说明，打 tag 由人确认。用团队自己的流程发版的，<code>--record &lt;版本号&gt;</code> 只把功能登记成已发布。</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>不知道该用哪个命令</h3>
                <p class="post-excerpt"><code>/pdlc-help 接口偶发超时</code> —— 看过项目现状再推荐命令和先后顺序。<code>/pdlc-adopt note</code> 往 <code>CLAUDE.md</code> / <code>AGENTS.md</code> 写一段用法说明，换会话、换工具的 AI 也知道这个项目用 PDLC。</p>
            </div>
        </div>
    </div>
</div>

<div class="about-section">
    <h2>📦 39 条命令，分三层</h2>
    <div class="about-grid">
        <div class="about-card">
            <h3>第一层 · 入口（4 条）</h3>
            <p><code>/pdlc-feature</code> · <code>/pdlc-fix</code> · <code>/pdlc-status</code> · <code>/pdlc-help</code></p>
            <p style="opacity: 0.75; font-size: 0.9em;">一句话 prompt 驱动整条链路。</p>
        </div>
        <div class="about-card">
            <h3>第二层 · 阶段（11 条）</h3>
            <p><code>prd</code> · <code>design</code> · <code>tdd</code> · <code>implement</code> · <code>review</code> · <code>e2e</code> · <code>refactor</code> · <code>ship</code> · <code>deploy</code> · <code>retro</code> · <code>task</code></p>
            <p style="opacity: 0.75; font-size: 0.9em;">精细控制单一阶段。</p>
        </div>
        <div class="about-card">
            <h3>第三层 · 工具（24 条）</h3>
            <p>测试地基 / 质量闸门 / UI 设计 / 数据库设计与迁移 / 架构 / 安全 / 性能（慢查询、EXPLAIN、锁诊断）/ 代码脚手架 / 添加服务 / 添加应用 / i18n / changelog / bootstrap / adopt（含项目 AI 说明）/ onboard / 自主收敛循环 / 设置（状态栏、护栏）/ 功能关系链 / 规范管理 / 等等</p>
            <p style="opacity: 0.75; font-size: 0.9em;">需要时显式调用的专项阶段。</p>
        </div>
        <div class="about-card">
            <h3>分发形式</h3>
            <p>作为标准的 <strong>Claude Code plugin</strong> 发布，安装后位于 <code>~/.claude/plugins/pdlc/</code>。其它工具用 <code>npx skills add kanfu-panda/pdlc-skills</code> 装上 37 个 skill。</p>
            <p style="opacity: 0.75; font-size: 0.9em;">MIT 开源，GitHub 仓库公开。</p>
        </div>
    </div>
</div>

<h2 id="install">⬇️ 安装</h2>

<div class="about-grid">
    <div class="about-card">
        <h3>一行命令（全局）</h3>
        <p>装到 <code>~/.claude/plugins/pdlc/</code>，无需 clone。</p>
        <pre><code>curl -fsSL https://raw.githubusercontent.com/kanfu-panda/pdlc-skills/main/install.sh \
  | bash -s -- --global</code></pre>
    </div>
    <div class="about-card">
        <h3>仅作用于某个项目</h3>
        <p>装到指定项目的 <code>.claude/plugins/pdlc/</code>。</p>
        <pre><code>curl -fsSL https://raw.githubusercontent.com/kanfu-panda/pdlc-skills/main/install.sh \
  | bash -s -- --project /path/to/my-project</code></pre>
    </div>
</div>

### 等效原生命令

如果你更习惯直接用 Claude Code 自带的 plugin CLI：

```bash
claude plugin marketplace add kanfu-panda/pdlc-skills
claude plugin install pdlc@pdlc-skills
```

### 升级与依赖

```bash
curl -fsSL https://raw.githubusercontent.com/kanfu-panda/pdlc-skills/main/install.sh \
  | bash -s -- --upgrade --global
```

状态推进、EXPLAIN 检查、循环驱动这几个脚本需要 `jq` 1.6 及以上：macOS 用 `brew install jq`，Linux 用 `apt install jq`，Windows 用 `winget install jqlang.jq`（另需 Git for Windows；Windows 兼容目前只做过模拟验证，还没在真机上跑过）。各版本改了什么见 [Releases](https://github.com/kanfu-panda/pdlc-skills/releases)。

### 验证安装

```bash
claude plugin list | grep pdlc
# 预期：pdlc@pdlc-skills  Version: {{ page.release.version }}  Status: ✔ enabled
```

重启 Claude Code 会话后，在输入框敲 `/` 然后开始打 `pdlc-`，autocomplete 会列出全部 39 条子命令。

## 🧪 三步快速上手

```bash
# 1. 安装
curl -fsSL https://raw.githubusercontent.com/kanfu-panda/pdlc-skills/main/install.sh \
  | bash -s -- --global

# 2. 做一个功能（在 Claude Code 里）
/pdlc-feature 给登录加图形验证码

# 3. 修 bug
/pdlc-fix 翻页在空列表上崩溃
```

任何时候用 `/pdlc-status` 查进度；拿不准该用哪个命令，就用 `/pdlc-help <一句话说想做什么>`。

## 🛡️ Iron Law（铁律）

每一条**产出产物的**第一层 / 第二层阶段都必须满足六条不变量。只读阶段（如 `/pdlc-status`）豁免。

1. **产物落盘** —— 每份产物都是磁盘上的真实文件，而不仅是对话输出
2. **更新状态机** —— 每个完成的阶段都把 `docs/.pdlc-state/<feature-id>.json` 写一遍
3. **测试先行** —— 实现阶段被失败的测试挡住（TDD 红灯）
4. **自检** —— 每个阶段在交接前跑一次自检
5. **自动修复仅一轮** —— 自动修复至多跑一次，卡壳的失败提交给人处理
6. **状态必须推进** —— 阶段成功就必须推进 `current_stage`；没推进的阶段要明确报错，不能悄悄返回，免得自主循环在旧状态上空转

## 📁 目标项目契约

阶段运行时，会读写你项目里的这些路径：

```
docs/00_standards/coding/                          # 编码规范（只读）
docs/00_standards/test-commands.yml                # 测试 / 覆盖率 / lint 命令，过没过以退出码为准
docs/01_requirements/prd/                          # PRD
docs/02_design/{api,database,architecture,ui-ux}/  # 技术设计
docs/03_development/                               # 开发者手册
docs/04_testing/{unit-tests,e2e-tests,defects,...} # 测试 & 缺陷
docs/05_deployment/                                # 部署文档
docs/06_tasks/                                     # 阶段内任务跟踪
docs/07_reviews/{doc,code,design,retro,quality}/   # 评审记录与质量报告
docs/.pdlc-state/<feature-id>.json                 # 每功能一份状态机
CLAUDE.md / AGENTS.md                              # 本项目的 PDLC 用法说明段（/pdlc-adopt note 写入，可选）
```

<h2 id="posts">📚 相关文章</h2>

PDLC 背后的方法论，从概念一路讲到真实项目上的完整实践；另有发布与版本说明：

{% include project-posts.html project="pdlc" %}

## 📄 协议

MIT。用、改、发都行。源码、issue、完整文档：**[github.com/kanfu-panda/pdlc-skills](https://github.com/kanfu-panda/pdlc-skills)**。

## ❓ 常见问题

**Q：不用 Claude Code 能用吗？**
PDLC 在 Claude Code 上支持最完整 —— 完整插件，含状态栏与自主收敛循环。其它工具走 [Agent Skills 开放标准](https://agentskills.io/specification)：`npx skills add kanfu-panda/pdlc-skills` 交互选择装进 Codex、Copilot、Cursor、Gemini CLI 等，或用 `install.sh --target agents | codex` 装一份通过官方校验器的投影。端到端验证过的有 Claude Code、Codex、GitHub Copilot CLI 和 Grok CLI，后三个都在真机上通过了状态完整性准入闸（故意造一个红灯测试，看 checks 是否来自真实退出码）；Codex 上还能用 `adapters/codex-loop-run.sh` 跑自主的 `tdd → implement → review` 收敛循环，发布仍是人工闸门。每功能状态机（`docs/.pdlc-state/`）可跨工具延续。没有斜杠命令的工具里，用自然语言说 `按 pdlc-feature 做：<需求>` 即可；平台中立的[方法论文档](https://github.com/kanfu-panda/pdlc-skills/blob/main/docs/pdlc-methodology.md)也可以放进项目规则。

**Q：支持哪些数据库和语言？**
不绑定数据库或 ORM。慢查询、EXPLAIN、索引和锁诊断脚本读 MySQL、MariaDB、PostgreSQL 的原生输出（PostgreSQL 的 CSV、JSON 日志也认），只读、不连库；SQL 条数断言用项目自己的手段取数——Hibernate Statistics、datasource-proxy、Django `assertNumQueries`、SQLAlchemy 事件、sqlx tracing、语句日志都行。测试、覆盖率、lint 命令写在 `docs/00_standards/test-commands.yml` 里，Java、Python、Go、Rust、Node 都照这一份跑，`/pdlc-test-setup` 会先真跑一遍再写进去。

**Q：会不打招呼就改我代码吗？**
产出产物的阶段确实会写文件（到 `docs/` 和你的代码库）。每个阶段都会跑自检并在交接前显式提示。Claude Code 自带的权限确认提示也照常生效。

**Q：怎么定制模板？**
clone 仓库 → 改 `references/templates/*.md` 或 `skills/pdlc-*/SKILL.md` → 在 clone 目录跑 `bash install.sh --global` 装你定制后的版本。详见 [CONTRIBUTING.md](https://github.com/kanfu-panda/pdlc-skills/blob/main/CONTRIBUTING.md)。

**Q：发现 bug 或想讨论？**
用法 / 设计讨论走 [GitHub Discussions](https://github.com/kanfu-panda/pdlc-skills/discussions)；确认的 bug 走 [Issues](https://github.com/kanfu-panda/pdlc-skills/issues)。安全私信渠道见仓库内的 [SECURITY.md](https://github.com/kanfu-panda/pdlc-skills/blob/main/SECURITY.md)。

</div>
