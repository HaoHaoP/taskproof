---
name: taskproof-dispatch
description: Use when a main agent dispatches coding cards to worker agents through taskproof and must follow the dispatch discipline — register projects and their lanes, write cards from the template, fire them in parallel by default, read status and logs, kill by PID, and review the machine's acceptance evidence instead of re-running it or trusting the worker.
---

# 用 taskproof 派活

`taskproof` 不决定*做什么*，只保证派出去的活被**独立验收**、**留痕**。
本 skill 是**主智能体**（派活的那一个）的操作手册：一次一张卡，卡里有根因、有验收，发车后按**证据**复核 —— 机器的验收结果 + 它看不见的那些维面 —— 不重做机器已经做过的事，也不认 worker 的自述。

命令一律是可直接复制的一整行。示例路径统一写 `/absolute/path/to/repo`。

## 0. 铁律

1. 一张卡只做一件事；卡正文必须指名**文件:行号**的根因，不写"你自己找找"。
2. 验收命令写进卡正文，并与注册表里的 `verify` 保持一致。
3. worker 只做实现，**不提交**；`git add` / commit / push 由主智能体做。
4. 同 group 的**道**串行、异 group 并行，判据见第 6 节；除此之外**默认并行**。
5. **按 PID 杀进程**，不要 `pkill -f`（见第 7 节）。
6. UI 验证只用 `/tmp` 下的一次性 profile + 一次性工作区，**绝不写真实注册表**（见第 8 节）。
7. worker 的自述仍不算结论 —— 但**机器的验收结果是**。taskproof 在 agent 退出后跑注册表里那条命令（第 ⑦ 步）并把结果落进账本，所以习惯性重跑一遍是重复劳动：只有第 9 节那三种例外才重跑。你自己要断言的是机器看不见的那些 —— 真实运行态、diff 的越界范围、删改类「该留的还在不在」；**但「真实运行态」有上限**：一条命令、一个数，探索式的先折进卡（[`references/token-discipline.zh-CN.md`](references/token-discipline.zh-CN.md) 第 1 节）。
8. **绝不把素材复述进卡里。** 原型、口径、设计稿一律给绝对路径 + 行号，附一句让 worker 自己读。复述操作者的素材既丢精度，又要付两次钱。
9. **闭环返工免费一次。** 验收红 → 找出根因 → 同根因再发一张。其余任何你顺手发现的事只记待办、不发卡；别的卡要操作者点头（见第 9 节）。
10. 带新行为或修 bug 的卡，验收命令里**按根因点名测试**，worker 的交付要贴出修之前那次失败输出（见第 9 节）。
11. **只在卡可枚举、机器可判时才降级模型**（`--reasoning none`、便宜模型）；用本地模型的卡还得独占一把 `group`。

铁律 7–11 是派活省钱纪律，它们背后的判据表在 [`references/token-discipline.zh-CN.md`](references/token-discipline.zh-CN.md)。

12. **结果要人用眼睛看的卡，带的是参照物，不是描述。** 它只声明**一个参照物头** —— `口径:`（参照物是会变、你欠它一次回写的 **store**）或 `参照物:`（不可变来源：原型 / 既有实现 / 圈过的截图）—— 发车前跑该种类适用的那几条检查。任一条不过就**不许发车**（见第 2.1 节）。
13. **store 是观感内容的唯一来源。** 卡里只有路径与行号；配色、尺寸、显隐规则、文案都住在 store 里。操作者改主意时先写 store —— 与 store 矛盾的卡就是缺陷卡。
14. **同一区域连续 3 张卡被判「退回上一版产出」→ 停止发车，先出对拍页**（见第 2.1 节）。

观感卡这三条（12–14）的细则在 [`references/visual-cards.zh-CN.md`](references/visual-cards.zh-CN.md) —— 四类参照物、状态真值表、红绿探针、对拍页与收敛预算。

## 0.1 这个仓是公开的

写进来的东西任何人都读得到，而且会一直读得到。三条：

- **示例一律中性占位。** `header-buttons`、`prototype.html:1710-1735`、`release-1.2:src/views/index/params/index.vue:1-11`、`/absolute/path/…`。绝不出现真实项目名、仓库目录、分支、功能名、主机名、人名、家目录。
- **绝不把某份活复述进手册。** 在这里读着自然的例子，就是从哪里搬过来的例子。措辞与头的名字会跟着你手上的项目走，手册不许把它们带回来。
- **`tools/scan_assets.py` 只是兜底，不是证明。** 它的组织词活在仓**外**（`~/.taskproof/asset-patterns.txt`），报 clean 只说明**清单里那些**词没出现，不说明没泄露。你实际用到的词要随手补进清单，而且永远别拿一个绿色的检查代替规则本身。

这条对**提交信息**和**文件名**同样成立，不只对文件正文 —— 提交信息一推出去就是公开的，而且恰恰是推之前没人会重读的那部分。

## 1. 注册项目与它的任务组

```bash
taskproof init
taskproof register /absolute/path/to/repo                     # 自成一条道
taskproof register /absolute/path/to/repo --project my-repo   # 挂到已有项目下
taskproof register /absolute/path/to/repo --id my-lane --project my-repo
taskproof --json register /absolute/path/to/repo --dry-run
```

注册表是**两层**，`register` 写的是下面那层：

- **`[[project]]`** —— 一块*地方*：`id`、`path`（默认路径）、`aliases`。它是看板成行与筛选的单位。可以省略；一条道不写 `project` 时，自成一个同名项目。
- **`[[taskgroup]]`** —— 一条**道**：`id`、`project`、`path`、`aliases`、`verify`、`verify_kind`、`forbidden_paths`、`result_schema`。派活派进的就是它，它的 `group` 是并发锁。

`register` 追加一条 `[[taskgroup]]`（`--project` 把它挂到已声明的项目下；不带就自成一条道）。`--dry-run` 只探测、不落盘；`--json` 是根级开关，必须放在子命令**之前**。注册表默认在 `~/.taskproof/projects.toml`，也可用 `--workspace <dir>` 指向别处。

**旧写法一个字都不用改**：带任一 lane 字段（`verify` / `verify_kind` / `forbidden_paths` / `result_schema`）的 `[[project]]` 块，等价于"同名项目 + 同名一条道"，它原来的 `group` 原样作为锁保留。

字段以 `docs/REGISTRY.md` 为准；派活时真正相关的这些：

| 字段（写在道上） | 必填 | 默认 | 说明 |
|---|---|---|---|
| `id` | 是 | — | 道之间唯一；重复是硬错误 |
| `project` | 否 | 自己的 `id` | 必须指向已声明的项目，或干脆不写 |
| `path` | 否 | 项目的 `path` | 必须绝对路径 |
| `group` | 否 | 自己的 `id` | 并发锁，见第 6 节 |
| `aliases` | 否 | `[]` | 别名，凡接受 id 处都接受 |
| `verify` | 否 | — | 验收命令，agent 退出后由 taskproof 跑 |
| `verify_kind` | 否 | `"none"` | `check` / `build` / `none` |
| `forbidden_paths` | 否 | `[]` | 禁改路径前缀；末尾带 `/` 覆盖整棵目录 |
| `result_schema` | 否 | `"default"` | `default` / `none` / 绝对路径 JSON Schema |
| `workspace` | 否 | `"none"` | `none` / `worktree` —— 见下面「道可以有自己的检出」 |
| `link` | 否 | `[]` | 依赖路径（相对工作区），从主树软链进来 |
| `branch` | 否 | — | 这条道该在哪条分支上。**声明了它就是发车前闸门**：`workspace = "none"` 的道要求树真的检在那条分支上（分离头算 `HEAD`，一样拒），`worktree` 的道从该分支建检出；不符即退出 `78`、账本不留痕、不占并发槽。不声明就完全没有这道闸门 |
| `timeout` | 否 | `[defaults] timeout` | 一张卡的墙钟秒数；取值链 `--timeout` > 道 > `[defaults]` > 内置 1800 |
| `idle_timeout` | 否 | `0` | 无进展看门狗秒数，`0` = 关闭；日志字节数与工作树指纹**都**静默才算停摆 |

要记住的语义：

- `taskproof projects` 列项目与它名下的道；`taskproof taskgroups` 列道与它的归属。**项目 id 只在它名下只有一条道时**才解析得到那条道；多条道就报错让你指名（API 的 `?project=` 两种 id 都吃）。
- `group` 是**串行 key，不是标签**。同一把锁一次只跑一个；不同锁可并行到 `[defaults] concurrency`。它缺省等于道自己的 id，所以**两条道只有写了同一个值才互斥** —— Python 道与桌面道共用一棵工作树时就是靠这个互不相撞。
- 没有 `verify` 不是"通过"，是 **SKIPPED**。
- `forbidden_paths` 在跑完后检查，且不只靠 `git status`——`.git/` 与被 ignore 的构建产物也算，改了就判失败。
- 闸门忽略 Python 字节码（`__pycache__` 目录段、`.pyc` / `.pyo`），因为那是跑工具的副产品、不是人工改动——但这不是随便写文件的许可。**在道的 worktree 里跑 Python 时用 `python3 -B`（或 `export PYTHONDONTWRITEBYTECODE=1`）**，或者干脆用主树 / 已装的包建数据，别从 worktree 里 import。双保险，不是闸门的替代。
- 类型前缀不是例外：`presence:` 只为它自己那条规则加一路**更弱**的观察，绝不会取消另一条同样覆盖该路径的 `file` 或目录规则。特别地，`presence:t/__pycache__/` **不会**把字节码从 `t/` 规则里豁免出去。
- 一个仓库名下有多条道是常态（一条一个技术栈、或一条一个工作副本）—— 项目这一层就是为它准备的。
- **道可以有自己的检出。** `workspace = "worktree"` 让这条道在仓根旁边拥有一棵**长驻**的 git worktree（`<仓名>-ws-<道 id>`）：这条道**第一次真发车**时惰性创建，之后的每张卡**复用同一棵**；运行目录是道在这棵树里的对应位置（道指向子目录就跑在那个子目录里）。`link = ["web/node_modules", …]` 把依赖从主树软链进来（不写就按构建文件探测：`package.json` → `node_modules`、`Cargo.toml` → `target`；**Python 的 venv 刻意不探测** —— 它的配置与控制台脚本写死绝对路径）。默认是 `none`，理由很硬：含主树绝对路径的 verify 命令一旦跑进工作区，会静默地验收**主树**。`taskproof workspaces` 列这些工作区；`taskproof workspace-rm <道>` 先打印证据（未提交改动、未合并提交），脏则拒绝，`--force` 才删。`--worktree` 仍是一次性语义；道声明了工作区时以工作区为准。
- `.git` 规则读的 `refs/heads/*` 已减去「**别的工作树已检出的分支**」：兄弟检出里的提交不算这张卡头上；卡自己那棵树的 HEAD 与分支、新分支与新标签、`refs/remotes/*` 与 `stash` 照样抓。

## 2. 把卡写进文件

卡正文放在文件里，发车时用 `$(cat ...)` 传入——避免 shell 转义，也让卡可复用、可归档。

**一张卡该覆盖多大是量出来的问题，不是口味问题**：按互不依赖的验收面拆，不按文件数拆 —— 数字见 [`references/token-discipline.zh-CN.md`](references/token-discipline.zh-CN.md) 第 7 节。

### 2.1 结果要人用眼睛看的卡

**观感卡**（布局、配色、尺寸、位置、显隐、文案）比逻辑卡多带三样东西。理由很具体：普通验收命令看不见观感，它会高高兴兴地把十六张被退回的卡全盖章放行。

**一个参照物头。** 参照物是 **store**（一份你欠它一次回写的文件）时写 `口径: <store 路径>#<锚点>`，此时 `region:` 也必填 —— 它是「一个文件 + 一个视觉区域」的收敛预算 slug。参照物是**不可变来源**（原型 / 既有实现 / 圈过的截图）时写 `参照物: <路径>:<行号>`。**store 不是准入条件** —— 没有 store 的项目照样拿原型行号发观感卡。

**适用的那几条检查，任一条不过就不发车。** 参照物是 store 时：文件存在、锚点解析出来的就是卡里说的那些、它在本区域上一张卡之后被写过、它所在目录在 git 里干净。参照物是不可变来源时只有前两条适用 —— 后两条报**「不适用」而不是「通过」**，因为原型不会变，也没人欠它回写。停更那条是重点：停更的 store 比没有 store 更坏，因为卡会不再引它，改回去描述现象。git 那条挡的是另一个写入方：同一功能一旦有第二个会话在干，store 就有不止一个写者，mtime 分不清「我忘了回写」与「别人刚写过」—— 只有已提交的状态分得清。

**一卡一参照物。** 只有四类算：原型行号范围、既有实现的行号范围、已圈定的对拍页、操作者圈过的截图 + 量出来的取值。操作者的原话不算。当一张卡想引多个互相打架的来源，**写卡之前**就对完、把结论写进 store，卡里只引一个。

再外加一张**状态真值表**（行 = 所有可能出现的状态，列 = 元素，格 = 有/无/位置 + 决定它的那处 `file:line`）与一条**红绿探针**（一条断言、真浏览器、修之前必须红）。确实搬不到机器那侧的，明写一行「人工目视」。

指不出参照物，或操作者答的是「参考 XX 那样」「说不太清」「你看着来」，或本区域已经有卡被退回 —— 下一个动作**不是发卡**：手做一份覆盖整个区域的对拍页，拿到圈定，放进 store。

细则全文：[`references/visual-cards.zh-CN.md`](references/visual-cards.zh-CN.md)。检查机制化跑：`python3 tools/check-card.py <卡号>.md` —— 退出 `0` 发车、`1` 不许发车、`2` 卡读不到。

````bash
mkdir -p /tmp/cards
cat > /tmp/cards/tp-card19.md <<'CARD'
# TP-card19 · 一句话说明这张卡做什么

## 根因
- `src/taskproof/cli.py:88` 在 X 情况下返回了错误的退出码。

## 要做的事
- 只改 `src/taskproof/cli.py`，修掉上面这一处。

## 验收
```bash
cd /absolute/path/to/repo && python -m pytest -q
```

## 硬约束
- 只改上面点名的文件；不 `git add` / commit / push。

## 交付
- 改动文件清单 + 验收命令的真实输出。
CARD
````

**用模板起步。** `templates/card.md`（英文）或 `templates/card.zh-CN.md`（本机实际用的那份）—— 复制过来逐节填满；空着一节是卡的缺陷，不是风格选择。

**素材给路径，不给复述。** 操作者给过原型、截图、设计稿或口径文档时，卡里写它的绝对路径加行号范围，再附一句*自己读，不要我复述* —— 写法的样子见 [`references/token-discipline.zh-CN.md`](references/token-discipline.zh-CN.md) 第 2 节。codex 适配器跑的是 `--sandbox workspace-write`，限的是**写**、不是读：你指得出的东西它都打得开。凭记忆把口径重写一遍，正是精度死掉的地方，而且两边都要付钱。

### 2.2 验收必须在 worker 的沙箱里跑得起来

`--sandbox workspace-write` 限的是**写范围**。下面三类别写进卡的验收 —— 它们不是「难」，是物理做不到：卡会带 blocker 收场，或者记成 `done` 却把活留给人。

- **写到工作区外**。沙箱一拒，worker 就停在 `writing outside of the project` / `Operation not permitted`。要落盘的自检脚本一律写进工作区或仓内路径（`/tmp` 可以，主树与兄弟仓不行）。一个 14 天窗口里，131 张可解析卡有 10 张栽在这条。
- **拿浏览器或渲染器做验收**。沙箱挡 Chrome 的 Mach Port，worker 拿到 `SIGABRT`，然后空转到超时或直接放弃（6/131）。真浏览器与 DOM 量测是主智能体的**批量复核步骤**（第 9 节），不进卡片验收。
- **验收只能靠越界才变绿**。「只写测试、不许改源码」是卡的缺陷不是严格：测试红了，worker 只能停工或违约（5/131）。要么同一张卡里连源码一起改，要么先发源码卡。

比失败更值得记的是后果：那批卡里**只有 3 张落 `failed`，31 张照样记 `done`**。`done` 不等于不用人看 —— 账本绿只保证那条命令绿。

这三条现在有机器判据：`python3 tools/check-card.py <卡>.md --lane <道 id>` —— 查5 写域（`--lane` 缺席时标 n/a，不判红）、查6 浏览器、查7 契约（命中只出 `[WARN]`，不改退出码：只写测试的卡本来就可能正当）。退出 `0` 发车、`1` 不许发车、`2` 卡读不到。

## 3. 发车前先看并发现状

```bash
taskproof tasks --all
taskproof --json tasks --all
```

`tasks --all` 忽略 cwd 作用域、列出所有道；`--json` 给机器读。发车前先看现在几个在跑，在并发上限内就把独立工作一起发出去。

`tasks` 表的列序是 `ID / STATUS / DISPO / ...`。**DISPO** 答的是要不要人看，`STATUS` 答的是跑到哪一步。取值为 `disputed`（卡边界有争议）、`awaiting_review`（待批）、`blocked`（受阻等人）、`failed`（需人看一眼）、`settled`（已了结）、`unknown`（未知）。用 `--dispo <值>` 过滤，英文值或中文标签都可以。老账不回填，缺失值显示为 `—`。

再花 30 秒挡掉三类白跑（一个 14 天窗口里 319 张卡有 14 张改动为零，另有一批得「v2 修卡」重来）：

- **目标文件在吗**：卡里点名的每个文件，在**道的工作区**里看一眼。工作区停在旧提交上时 worker 看不到它，要么从零重建、要么停工，两种都白跑。卡文里再明写一句「要改的文件不存在就停工报告」。
- **基线对齐吗**：`git -C <工作区> log -1 --format=%H` 与 `git -C <主树> rev-parse <分支>` 相等。不等就先按运维卡的举证流程 `workspace-rm --force` 重置（下一张卡会惰性重建到当前 HEAD），别在旧树上发。
- **上一张卡合并了吗**：合并是主智能体的活。漏一次，下一张卡的 `git diff` 会把上一张一起带上，`git apply` 时重复插入。

## 4. 发车

```bash
taskproof run my-lane --adapter codex --timeout 1800 "$(cat /tmp/cards/tp-card19.md)"
```

- `--adapter`：`codex` / `claude` / `gemini` / `opencode` / `custom:<cmd>`。
- `--timeout`：秒；取值链 `--timeout` > 道的 `timeout` > `[defaults] timeout` > 内置 1800。
- `--idle-timeout`：秒；无进展看门狗，日志字节数与工作树指纹**都**静默才算停摆，`0` = 关闭。抬墙钟时别忘了同时抬它，否则看门狗先动手。
- `--reasoning <none|low|high|max>`：worker 的思考强度（codex 适配器原样传给 `model_reasoning_effort`，不传 = harness 默认）；`--model <m>` 换模型。强度按卡的难度选：改动面小、机械可枚举的卡 `low`；常规卡默认（`high`）；跨模块排查、口径判断、多文件语义改动 `max`；`none` 只给可枚举、机器可判的卡（铁律 11，见第 9 节）。档位写在卡头的 `reasoning:` 行，发车方据此路由。
- `--cap N`：只为这一次发车抬高全局上限。
- `--worktree`：仓边上一棵一次性检出，有改动就保留。**一次性手段**：声明了 `workspace = "worktree"` 的道有长驻工作区，两者同时出现时以道的工作区为准。
- 卡放文件、`$(cat ...)` 传入：省去转义，也方便备份与重跑。

**没有"入队"这个状态。** `run` 当场发车。上限满了就是退出 **75**、账本不留痕：等一会儿重发、给这次发车抬高上限（`--cap N`）、或改持久配置（`config --concurrency N`）。

同一张卡第二次无 `--force` 的 `run` 会以 **76** 退出，账本不新增任务。「同一张卡」判的是道 + 分支 + 卡文的指纹，不是文件名。要重派就加 `--force`：新行的 `dispatch_key` 记 `NULL`，`started` 事件记 `duplicate_of`。想按新的 mandate 和道的当前设置重跑一张已终态的卡，用 `rerun <id>`；账本用 `rerun_of` / `rerun_as` 双向链接原卡与新卡。

## 4.1 发车即冻结验收判据

`run` 会把道当时的验收命令、分支、适配器、禁改清单、超时与签发时间快照进 `tasks.mandate`（12 个键：`card_sha256`、`lane`、`branch`、`verify`、`verify_kind`、`forbidden_paths`、`adapter`、`model`、`reasoning`、`timeout`、`idle_timeout`、`issued_at`）。验收默认按这份快照执行。

发车之后再改道的 `verify`，**不会**移走已在跑的卡的终点线：它按发车那一刻的快照验收。注册表当前值与快照不一致时，taskproof 记一条 `mandate_drift` 事件，但仍按 mandate 执行。

想让老卡改用注册表**当前**的验收值，运行 `taskproof verify <id> --current`。

这条边界是刻意的：验收判据发车前可改，发车后不可改。否则同一张卡的两次运行可以按不同终点线判决，结果就不可比。

## 5. 查状态与读日志

```bash
taskproof tasks --all
taskproof tasks --all --lane my-lane      # 只看这条道，带验收结果
taskproof --json tasks --all
taskproof show <task-id>                  # 末尾就是 `changes:` 段
taskproof wait <task-id>                  # 阻塞到终态，然后打印判决
taskproof log <task-id>
taskproof log <task-id> --follow
taskproof verify <task-id>
taskproof workspaces
taskproof workspace-rm my-lane            # 先打印证据，不干净就拒绝
taskproof workspace-rm my-lane --force
```

`log` 打印该任务的完整事件流；`--follow` 会一直跟到终态。

`tasks --lane <id>` 只筛一条道，`--id <id,id>` 按 id 挑行，`--dispo <值>` 过滤要不要人看这一维。`DISPO` 紧跟 `STATUS`：后者是机器跑到哪一步，前者是还要不要人处理。表里也带着判决：`VERIFY` 列是 `exit=N`，没记到退出码是 `?`，**验收从没跑过是 `–`**（`SKIPPED` 绝不能看起来像通过）。`FILES` 是改动文件数。DISPO 出现之前的老账不回填，显示 `—`。

`wait <id>` 轮询账本直到终态，**它就是手写 `while …; do 读账本; sleep N; done` 的整段替代**：`done` 退 `0`、其它终态退 `1`、等待自己超时退 `124`（任务本身一个字节都不动）。`show <id>` 末尾的 `changes:` 段列出这次跑完留下的脏路径，其中**跑前就已经脏**的标 `[跑前已脏]` —— 那正是 `files_changed` 里不属于本卡的那部分。有了 `tasks` / `show` / `log` / `--json`，**没有哪件事需要直读 `sqlite3`**。

`verifying` 是**真会落库的状态**：验收命令在跑的那段时间，卡就记为 `verifying`，所以一次长编译或整套测试在板上看得见，而不是藏在 `running` 里。停在这个状态不是卡住了，是在验收。

`verify <id>` 会对一张已有任务**重跑**注册表里那条验收命令，并追加一条 `verify` 事件。这就是主智能体的复核动作（见第 9 节）：它把"我又跑了一遍"记成事实，而不是嘴上说。

`workspaces` 列出声明了工作区的道，及其路径与里面还剩什么。`workspace-rm` 先把证据打印出来（未提交改动、未合并提交、以及会解除 git worktree 注册），只删没有留下成果的工作区 —— `--force` 才覆盖，并在输出里说明。删道的工作区**永远不是**别的东西的副作用：`rm <id>` 删的是任务（以及那张任务自己留下的一次性检出），绝不碰道的工作区。

## 5.1 人工收尾：`accept`

`accept <id>` 是人收掉一张管线自己停下的卡的方式。它是**登记、不是判据**。

- 它绝不重跑验收，也绝不改写 `verify_*`：验收结果永远权威，人工登记只是与它并列。
- `blocked`（越界）：`accept <id>` 放行，note 可选——验收绿→`done`，验收红或被跳过→`failed`。
- `failed`（验收红，或适配器失败）：`accept <id> --note "…"` 收成 `done`，但 note **必填**——空或缺一律拒绝（CLI `rc != 0`、HTTP `400`）。note 记的是"这次为什么判为假红"，它不是运行自身 `verify_*` 的替代。
- `done` / `timeout` / `cancelled` 与所有非终态一律拒绝。

## 6. 并行调度：默认并行

**默认就该并行，不要习惯性串行。** 发车前：

1. 先看 `group`：**锁不同的道应当同时发**。给一个项目开多条道本来就是为了这件事——只要文件范围不重叠，同时派发安全，也是压缩整体时间的主要手段。
2. **全局上限**是工作区级的，永远连同**生效值与来源**一起显示——`auto`（机器自动探测）、`toml`（`[defaults] concurrency`）、或 `cli`（一次性 `run --cap N`）。用 `taskproof config --show`（或 `taskproof doctor`）问它，别自己假设数字：全新工作区不带这个键，会自动探测 `clamp(2, cores // 4, 6)`，内存 < 8 GB 时为 2。先 `taskproof tasks --all` 数一下在跑几个，在 cap 之内就把独立工作一起发，别盲目发到槽满。改持久值用 `taskproof config --concurrency N`（保注释、不追溯）；只想抬高一次发车用 `run --cap N`。
3. **当场发车，顺序由你定。** 没有任何东西会把卡"停"起来，也没有守护进程替你推进度 —— 卡与卡之间的次序是主智能体的决定，这也正是**逐卡提交边界**得以保住的原因。被拒的派发（exit 75，同一把锁占用或 cap 满）**在账本里不留痕**：等这条道排空再发。
4. 同一条道里要并行的唯一正路：再开一条**道**（自己的 `path`），给它**不同的 `group`**，并让它声明 `workspace = "worktree"` 拥有自己的检出（一次性场景仍可用 `--worktree`）；**只对文件范围零重叠的卡**这么做 —— 之后主智能体把两份 diff 一次性合回主树。
5. 因此**串行的判据只有一条：同一把锁且文件范围重叠**。其余情况都该并行。
6. 主智能体自己的节拍也要批量：复核与提交攒起来一起做，别让"等我提交"变成整条链的节拍器。

## 7. 杀进程：按 PID

```bash
taskproof --json tasks --all      # 找到任务的 pid
kill <pid>
```

**不要 `pkill -f`。** 卡正文是作为 argv 传给 `taskproof run` 的，卡里出现的任何字符串（比如 `--remote-debugging-port=9333`）都在发车进程自己的命令行里，`pkill -f` 会连发车一起杀掉——表现为 exit -15、不建任务、日志空。

## 8. UI 验证：一次性 profile + 一次性工作区

派出去的 UI 卡，验证时必须开一次性环境，把状态写到 `/tmp`，别落到真实注册表：

```bash
taskproof --workspace /tmp/tp-verify-$$ init
taskproof --workspace /tmp/tp-verify-$$ register /absolute/path/to/repo --id verify-repo --project verify-repo
```

**绝不写 `~/.taskproof/projects.toml`。** 真删/真改测试会毁掉用户的注册项——本次开发里就有一次 worker 在真注册表上做删除测试，删掉了用户的一个项目。（注册表是操作者自己的文件；当改它**就是**任务本身时，先备份、再把 diff 给人看。）

**本地 REST 只读，桌面控制台是看板。** `taskproof api` 只提供读接口 —— 没有 `--allow-write`、没有会话令牌、没有任何写端点（写形状的请求一律 404）。派活、停止、放行、删除都在 CLI 里，所以动控制台的卡靠**读它渲染出什么**来验收，而不是靠它去写。

## 9. 主智能体复核：核证据，不重做

worker 报 done 不算证据 —— 你自己再跑一遍机器已经跑过的命令也不算。把断言花在机器看不见的地方：

- [ ] **读验收结果与它的事件**：`taskproof show <id>` / `taskproof log <id>` —— 那条命令真跑了（记下来的 `verify_cmd` 不是 `SKIPPED`）、`verify_exit == 0`、`PASSED`，旁边有第 ⑦ 步的事件。
- [ ] **只在三种情况下重跑验收（`taskproof verify <id>`）**：它是 **SKIPPED**（道里没 `verify`，或发车带了 `--no-verify`）；命令**覆盖面小于**卡里的要求（你自己补那条断言，一条命令、一个数）；或者**绿得可疑**（结构上不可能红的检查，例如 `eslint` 打在 `.eslintignore` 覆盖的路径上、只匹配源码文本的测试、产物其实为空的 build）。
- [ ] **断言机器看不见的那些**：真窗口 → 读 DOM（开调试端口 + CDP 比截图可靠）；真文件 → `ls -l` 或逐字节/大小比对；删改类 → 该留的还在不在；真起的服务 → 那些字节确实来自这张卡改过的那棵树。
- [ ] **读 diff 看越界范围** —— 逐行看，而不是再跑一遍测试。
- [ ] 只 `git add` **本卡点名的文件**，不要把无关改动裹进来；确认 worker 没有提交（提交由主智能体做）。
- [ ] 复核与提交批量做，别做成每个任务的同步点。
- [ ] 如果这张卡改了**操作者每天要看的东西**（注册表布局、CLI 表面、这份 skill），提交前把那个面重新读一遍。

默认值得多看一眼的只有**红**：在同一棵树里连跑 2~3 次再定性（机器上并行跑着几条道时，带轮询/等待的测试会假红），然后再决定。

这份清单借重但不必重复的三条习惯 —— 闭环返工免费一次、别的都不免费；改行为的卡要点名测试；便宜模型只给可枚举的卡 —— 就是铁律 9–11。它们背后的判据表（假绿清单、待办格式、够格用便宜模型的卡型、文档同步并入功能卡）在 [`references/token-discipline.zh-CN.md`](references/token-discipline.zh-CN.md)，写卡前读一遍。

## 10. 参考

- 注册表字段与硬错误：[`docs/REGISTRY.md`](../../docs/REGISTRY.md)
- 设计决策：[`docs/DESIGN.md`](../../docs/DESIGN.md)
- 从零到一次派发的完整走查：[`docs/WALKTHROUGH.md`](../../docs/WALKTHROUGH.md)
- 派活的省钱纪律 —— 复核、素材、TDD、闭环/待办、模型降级、拆卡：[`references/token-discipline.zh-CN.md`](references/token-discipline.zh-CN.md)
- 观感卡的纪律 —— 参照物、状态真值表、红绿探针、对拍页、收敛预算：[`references/visual-cards.zh-CN.md`](references/visual-cards.zh-CN.md)
- 可直接复制的卡模板：[`templates/card.zh-CN.md`](templates/card.zh-CN.md)（简体中文）/ [`templates/card.md`](templates/card.md)（English）
- 退出码：0 成功 / 2 注册表问题 / 64 用法错误 / 70 适配器失败 / 71 验收失败 / 75 并发受限 / 76 重复卡
