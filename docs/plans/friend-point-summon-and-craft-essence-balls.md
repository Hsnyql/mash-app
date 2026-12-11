# 自动抽卡与搓丸子：实施方案

> 状态：草案，未开始实施。本文只做规划，不描述当前已有行为。
> 依据：GAK `script-fgo-118.acp` 的字节码分析（见 [GAK 流程对照](#gak-流程对照)），以及本仓库现有 runner / CV 配置。

## 目标

在友情点召唤流程上增加两项能力：

1. **指定友情池**：只在用户选定的卡池抽卡，不在其它卡池上点击“决定”。
2. **满仓自动处理**：抽到“仓库已满”后自动搓丸子，然后回到同一卡池继续抽，直到达到目标抽数。

非目标：自动卖从者 / 卖狗粮（见 [后续扩展](#后续扩展)）、日服。

## 现状

| 能力 | 现状 |
| --- | --- |
| 抽友情池 | 有，`friend_point_summon_runner.rs`，只能识别“召唤页面外壳 + 友情点文字”，不能区分卡池 |
| 搓丸子 | 有，`craft_essence_enhancement_runner/`，`qpEfficient` / `fast` 两种策略，必须从礼装强化主页面启动 |
| 抽卡 → 满仓 → 搓丸子 → 回抽 | 没有。满仓弹窗会被当作未知页面，直到识别超时后报错停止 |
| 回到卡池后校验卡池 | 没有 |

现有流程假设用户手动进入目标池，并用“启动时的主页截图”作为本轮的页面身份。它只在启动时采样一次，不能回答“现在显示的是不是用户要的池”。

## 需要先实机确认的事实

以下两项无法从制品分析得到，必须先在设备上采图确认。

| 编号 | 问题 | 影响 |
| --- | --- | --- |
| Q1 | 卡池之间用什么控件翻页（左右箭头、底部圆点还是横向滑动），控件位置或滑动的起止坐标；翻到头之后是停住还是循环 | 决定“找回目标池”怎么滑，以及最多滑几次 |
| Q2 | 满仓弹窗有几种形态（从者满 / 礼装满 / 两者），各自对应哪个按钮 | 决定弹窗探针数量与点击位置 |

卡池的数量与画面差异不需要预先确认：本方案不枚举卡池，由用户在运行时登记（见下一节）。

采图时请一并保存：至少两个不同卡池的完整画面各一张、满仓弹窗每种形态各一张，用于离线测试素材。

## 方案总览

```mermaid
stateDiagram-v2
    [*] --> VerifyStart
    VerifyStart --> VerifyPool: 召唤页外壳稳定
    VerifyPool --> AwaitInitialConfirmation: 目标池连续两帧命中
    VerifyPool --> LocatePool: 未命中且允许滑动
    LocatePool --> VerifyPool: 滑动一次
    LocatePool --> Error: 滑动次数用尽仍不命中
    AwaitInitialConfirmation --> AwaitResult: 点击决定
    AwaitResult --> AwaitResult: 动画中
    AwaitResult --> AwaitRepeatConfirmation: 结果页继续
    AwaitResult --> Finished: 达到目标抽数或无继续按钮
    AwaitResult --> HandleWarehouseFull: 满仓弹窗
    AwaitConfirmation --> HandleWarehouseFull: 确认前出现满仓提示
    HandleWarehouseFull --> ReturnToSummon: 搓丸子结束
    HandleWarehouseFull --> Error: 搓丸子失败或用户未启用
    ReturnToSummon --> VerifyPool: 回到召唤页外壳
    Finished --> [*]
    Error --> [*]
```

相对现状新增四个状态：`VerifyPool`、`LocatePool`、`HandleWarehouseFull`、`ReturnToSummon`。

## 一、指定友情池

### 设计原则：不枚举卡池，由用户登记

友情池的数量随活动变化（至少一个，活动期间会更多）。因此脚本不维护“有哪些池”的列表，也不随安装包发布卡池图片，而是让用户在游戏里指定：

1. 用户在游戏里手动切到想抽的池。
2. 在 mash 里点击“登记当前卡池”，并填写一个名字（例如“活动 A 友情池”）。
3. 后端确认当前是召唤页面，截取标题和中央卡池画面两块区域，保存为该池的参照。
4. 启动抽卡时选择一个已登记的池。流程在卡池画面上比对参照，连续两帧命中才点击召唤。

这是现有机制的延伸：现在启动时会临时记录一次主页画面，用来判断“页面有没有变”。区别是把这份记录持久化，并让它代表“用户要的那个池”。

### 参照的取图区域

沿用现有主页特征的两个区域（标题、中央卡池画面，阈值 `0.90`）。登记时需注意：

- **避开倒计时和日期**：限时池标题旁常有剩余天数，截进去会导致第二天就不匹配。
- **避开会动的部分**：中央画面如果是动画，比对会不稳。登记时连续采样几帧，只保留稳定的区域；无法得到稳定区域时拒绝登记并提示。
- **两块区域任一命中即算匹配**，比单块更耐变化。

具体区域是否需要调整，在实机采图后确定。

### 卡池数量变化时的行为

- **新增或下架卡池**：不影响已登记的池，流程只找参照，不关心一共有几个。
- **参照失效就停**：活动更新后标题或画面变了，比对不命中，流程报错停止并提示重新登记，不会抽错池。
- **多个池**：可以登记多个，启动时选一个。已下架池的登记可以由用户删除。

### 找回目标池

搓丸子结束或从结果页“返回”之后，游戏可能回到默认池而不是目标池。流程按下面的循环找回：

```text
最多滑动 N 次：
    参照命中 → 继续
    否则按 Q1 测得的方向滑动一次，再看
N 次后仍不命中 → 报错停止
```

这个循环不需要知道池的总数，四个还是一个都一样处理。滑动方向、起止坐标、次数上限都依赖 Q1 的实机结果；在 Q1 完成之前，这一步只做校验，不做滑动，未命中即停。

### 校验时机

以下每个入口都必须重新经过 `VerifyPool`，命中后才允许点击“召唤”或“决定”：

1. 启动时（`VerifyStart` 之后）
2. 从结果页点击“返回”回到卡池海报页之后
3. 处理完满仓、搓丸子结束、返回卡池之后

### 数据与配置

全部由后端持有，保存在 `app_data_dir()`：

| 文件 | 内容 |
| --- | --- |
| `friend_point_summon_pools.json` | 已登记的卡池：标识、名称、登记时间、两块参照图的相对区域与文件名 |
| `friend_point_summon_pool_refs/` | 各卡池的参照图 PNG |
| `friend_point_summon_settings.json` | 流程设置（见下表） |

流程设置：

```json
{
  "targetPoolId": "",
  "maxPoolSwipes": 0,
  "maxSummons": 0,
  "onWarehouseFull": "stop",
  "craftEssenceMode": "qpEfficient"
}
```

| 字段 | 含义 | 默认 |
| --- | --- | --- |
| `targetPoolId` | 选定的已登记卡池；空表示不区分卡池（现有行为） | 空 |
| `maxPoolSwipes` | 找回目标池时最多滑动次数，`0` 表示不滑动、未命中即停 | `0` |
| `maxSummons` | 目标抽数（单抽计 1，十连计 10，100 连计 100），`0` 表示不限 | `0` |
| `onWarehouseFull` | `stop`：报错停止；`makeBalls`：搓丸子后继续 | `stop` |
| `craftEssenceMode` | 搓丸子策略，沿用现有 `qpEfficient` / `fast` | `qpEfficient` |

默认值等于现有行为，升级后不改变老用户的流程。

## 二、满仓识别与处理

### 弹窗识别

在 `cv.json` 新增 `FriendPointSummon/variants/warehouseFull/elements`，使用弹窗按钮或提示文字作为模板探针（具体数量与区域待 Q2 确认）。探针在每次分类时都参与，优先级高于继续按钮、主页特征与页面外壳，避免弹窗背景被误判为主页。

### 处理流程

```text
识别到满仓弹窗
  → 读取 onWarehouseFull
      stop       → Error("仓库已满，请手动清理后继续")
      makeBalls  → 点击弹窗上的“强化”入口
  → 等待礼装强化主页面（icon_enhancement_result + element_enhancement_ce_stripe 双命中）
  → 调用搓丸子流程（复用 CraftEssenceEnhancementRunner）
  → 搓丸子结束（Finished）→ 返回召唤页
  → VerifyPool（必要时 LocatePool）重新校验 → 继续
```

搓丸子失败（`Error`）时整体流程进入 `Error`，不回到卡池继续抽，避免在仓库仍满的情况下循环。

### 搓丸子的接入方式

两个 runner 目前各自持有 sidecar、touch 与设备会话，并通过 `AutomationCoordinator` 互斥。串联时有三种做法：

| 做法 | 说明 | 取舍 |
| --- | --- | --- |
| A. 抽卡 runner 内部调用搓丸子的子流程 | 把 `CraftEssenceEnhancementRunner` 的循环改成可被外部驱动 | 改动最大 |
| B. 抽卡结束时停止，由编排层再启动搓丸子，搓完后重启抽卡 | 新增一个编排层，先后启动两个现有 runner | 改动最小，但两次启动之间要重建视频流 |
| C. 共享 `AutomationSession`，在同一 worker 内依次驱动两个 runner | 会话只建一次，搓丸子作为子状态运行 | 需要让搓丸子 runner 接受外部会话；改动中等，行为最连贯 |

**推荐 C**。理由：视频流只建一次，搓丸子结束后的画面还在手里，`VerifyPool` 可以立即执行；对用户来说是一个任务而不是两个。B 作为备选，若 C 的改动量超出预期再退回。

采用 C 时，搓丸子 runner 需要暴露一个“运行到终态为止”的入口，抽卡 runner 在 `HandleWarehouseFull` 中调用它，并根据返回的终态决定下一步。

### 搓丸子的策略

复用现有 `CraftEssenceEnhancementMode`，由用户在友情点页面选择，不新增策略。搓丸子只使用 1–2 星未强化礼装，与卡池无关。

## 三、抽数与计数

现状以“批”（每批 100 次）计数。新方案增加按抽数计：

- 每次点击“决定”前读取按钮文案或价格，换算本次抽数（1 / 10 / 100）；读不到时按 100 计并在日志中注明。
- 达到 `maxSummons` 后不再点击“召唤”，等待当前结果页结束后 `Finished`。
- 搓丸子期间不计数；满仓处理不改变已抽次数。

## 四、代码改动清单

| 层 | 文件 | 改动 |
| --- | --- | --- |
| Rust | `src-tauri/src/friend_point_summon_runner.rs` | 新增 `VerifyPool` / `LocatePool` / `HandleWarehouseFull` / `ReturnToSummon` 四个状态；按抽数结束 |
| Rust | `src-tauri/src/commands/automation/friend_point.rs` | 启动参数读取设置与选定卡池；新增命令：登记当前卡池、列出已登记卡池、删除登记、读取 / 保存设置 |
| Rust | 新增 `src-tauri/src/friend_point_pool_registry.rs` | 登记数据的读写、参照图的生成与校验 |
| Rust | `src-tauri/src/craft_essence_enhancement_runner.rs` | 暴露可被外部驱动、运行到终态的入口（方案 C） |
| Rust | `src-tauri/src/automation_coordinator.rs` | `FriendPointSummon` 租约覆盖整个串联流程，搓丸子作为子流程不再单独申请租约 |
| Rust | `src-tauri/src/lib.rs` | 注册新命令 |
| CV | `src-tauri/resources/servers/cn/cv.json` | 新增满仓弹窗 variant 与 element |
| CV | `src-tauri/resources/servers/cn/templates/summon_friends_point/` | 满仓弹窗模板 |
| 前端 | `src/features/friend-point-summon/FriendPointSummonPage.tsx` | 卡池登记与选择、目标抽数、满仓处理方式、搓丸子策略 |

## 五、测试

| 层 | 测试 | 覆盖 |
| --- | --- | --- |
| Python | `sidecar/cv-code/tests/test_friend_point_summon.py` 扩展 | 用一张画面登记的参照，在同一池的另一帧上命中，在其它池的画面上不命中；1920×1080 与 1280×720 缩放；满仓弹窗命中、被遮挡时不命中 |
| Rust | `friend_point_summon_runner` 单元测试 | 状态转换：`VerifyPool` 失败不点击；滑动找回成功与用尽；满仓 → 搓丸子 → 重校验；搓丸子失败进入 `Error`；`maxSummons` 边界 |
| Rust | 卡池登记 | 非召唤页面拒绝登记；参照图缺失或损坏时报错；删除登记同时清理文件 |
| Rust | `craft_essence_enhancement_runner/tests.rs` | 外部驱动入口在 `Finished` / `Error` / 取消三种情况下的返回 |
| Rust | 设置读写 | 默认值、非法枚举值拒绝、`targetPoolId` 不存在时的处理 |
| 前端 | `FriendPointSummonPage.test.tsx` | 登记与选择设置项的渲染与提交；事件新增字段 |

素材放 `sidecar/cv-code/tests/test_data/screenshots/friend_point_summon/`，沿用现有 README 的登记方式。

## 六、实施顺序

| 阶段 | 内容 | 产出 | 依赖 |
| --- | --- | --- | --- |
| 0 | 实机采图：Q1、Q2 | 翻页控件、满仓弹窗截图与测试素材 | 设备 |
| 1 | 卡池登记 + `VerifyPool` + 设置读写 + 页面选项 | 可指定卡池，默认行为不变 | 设备 |
| 2 | 满仓弹窗探针 + `onWarehouseFull: stop` | 满仓即停，不再等到识别超时 | 阶段 0 |
| 3 | 搓丸子接入（方案 C）+ `ReturnToSummon` 重校验 | 抽卡 → 搓丸子 → 回抽闭环 | 阶段 1、2 |
| 4 | `LocatePool` 滑动找回 | 回到默认池后自动找回目标池 | 阶段 0、3 |
| 5 | 按抽数结束 | 达到目标抽数自动结束 | 阶段 1 |

阶段 1、2 可以并行；阶段 5 独立，可按需提前。

## 风险与对策

| 风险 | 对策 |
| --- | --- |
| 卡池画面有动画或光照变化，比对不稳 | 登记时多帧采样，只保留稳定区域；标题与画面任一命中即匹配 |
| 期间限定池与常规池布局相同，仅标题不同 | 参照必须包含标题区域 |
| 参照里带了倒计时，次日失效 | 登记时避开倒计时区域；失效时报错停止并提示重新登记，不会误抽 |
| 滑动找回时滑过头或方向错误 | 次数上限；每次滑动后重新比对；Q1 完成前不启用滑动 |
| 满仓弹窗有多种形态 | 每种形态一个探针，未覆盖的形态按未知页面处理并停止 |
| 搓丸子耗时较长，期间视频流断开 | 搓丸子 runner 已有取消与失败处理；串联流程按其终态决定是否继续 |
| 用户在错误的画面登记 | 登记前确认处于召唤页面，否则拒绝 |

## 后续扩展

- 自动卖从者 / 卖狗粮：需要新的 runner 与筛选流程，范围明显大于搓丸子，不在本方案内。
- 日服：需要单独的探针与测试素材。

## GAK 流程对照

以下为 GAK 脚本版本 118 的实际行为，仅作为设计参考。该脚本在服务器端更新，行为可能随版本变化。

| 环节 | GAK 行为 | 本方案 |
| --- | --- | --- |
| 卡池选择 | 无。`POOLS = ["友情池"]`，仅以友情点页签是否亮起判断 | 用户登记卡池，按参照匹配 |
| 回到卡池后校验 | 无 | 每次回到卡池都重跑 `VerifyPool` |
| 满仓 | 识别弹窗后按配置依次执行卖从者 / 搓丸子 / 卖狗粮，再返回抽卡 | 只做搓丸子 |
| 自动变还 | 点击“自动变还设定”，在设置页勾选后确认 | 不做。满仓时停止或搓丸子 |
| 搓丸子 | 小丸子喂到 20 级以上，大丸子喂到 47 级以上 | 复用现有 `qpEfficient` / `fast` 策略 |
| 结束条件 | 已抽次数达到配置值 | `maxSummons`，默认不限 |
