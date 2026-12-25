# custom 分支魔改与合并指南

> 合并 `upstream/main` 前先看这里。只记录本地相对上游的差异与保住它们的方法。

## 状态

- 分支：`custom`；上游：`upstream/main`
- 当前 HEAD：`8568902`（落盘目录加 `video_` 前缀、文件名日期段、留空分支补建目录）；上一提交 `8f44b44`（文档回填）；合并基线 `c52d47e`（Merge branch 'main' into custom），已合并上游 `main` 到 **v2.2.8**
- 本地差异：5 个代码文件（相对 `main`）；`custom` 领先 `main` 35 提交、`main` 独有 0。回灌改动已提交（`87bb3c0`），目录/日期段/建目录改动已提交（`8568902`），**均尚未推送远端**（相对 `origin/custom` ahead 3）。

## 差异文件与保留点

| 文件 | 必须保留 | 冲突处理 |
|---|---|---|
| `nodes/banzhang_video_tools.py` | ① 出片末帧截图：`🖼️ 同时保存末帧截图` 开关 + `_视频末帧数组` / `_保存末帧截图`；② 默认 `output/video_一采｜video_二采｜video_三采｜video_超分/` 阶段子目录（`_阶段子目录` / `_上游类型集合`）；③ `🏷️ 文件前缀` 默认跟随工程名（`_解析文件前缀`）；④ 文件名 `工程名_YYYY-MM-DD_4位编号`（日期为出片当天，阶段词只进目录、不进文件名）；⑤ 留空 → `output/<阶段子目录>`，手填必须是**完整绝对路径**，相对路径报中文错 | 接受上游对元数据/编码等非路径修复，再把本地路径语义套回去；阶段目录/前缀/末帧截图函数与控件要一起留；`🖼️ 同时保存末帧截图` 必须排在 `INPUT_TYPES` 最后，插到中间会让旧工作流控件值错位。本次**未**移植旧版「相对路径归一到 output 下、绝对路径报错」那套（`_整理相对保存路径` / `_保存子目录`），与 main 绝对路径口径保持一致，不要再加回 |
| `js/csglide_desk.js` | ① 预设全局同步：`readGlobalPresets` / `writeGlobalPresets`、`BZ_PRESET_KEY/EVENT/PAGE_ID`，`localStorage["bz_desk_presets_v1"]` + `bz:desk-presets-change` / `storage` 事件；② `presetNames` + ✎ 就地改名（`renamePreset`）；③ 4 处清场点与 hydrate 都保留 `presetNames`；`_emptyFallback` 时沿用当前个人预设 | 上游已用 `segEditVersion` / `edSegDirty` 替代 `deskHydrateUntil`，不要恢复旧变量；节点 `onRemoved` 里要摘除 `BZ_PRESET_EVENT` / `storage` 两个监听；不要让工程库里的旧 presets 回灌覆盖全局 |
| `js/bz_project_sync.js` | `applyProjectBundle()` 里从 `clips[].prompt_seg` 收集 `legacySegs` 兜底、`prompt_global` 兜 global、`presets` 补空数组，以及 `desk._emptyFallback` 标记 | 保留本地注释和下方 body；调用必须用上游新签名 `waitDesk(castNode, waitMs)`，写回 `waitDesk(waitMs)` 会让兜底失效 |
| `csglide_chain.py` | ① 插帧/超分高帧率片与累积片的帧倍率归一回时间轴判定；② 历史列表 SQLite 只读缓存（新 DB / 老 JSON 工程走同一公共加载函数） | 接受上游链路上的其它修复；倍率归一与历史缓存两段本地逻辑不要被整文件取 main 覆盖 |
| `js/csglide_cast_review.js` | 整片推送时 `🏷️ 文件前缀` 由本次提交显式补写（跟随工程名，尊重手填）；非「跟随工程名」的手填前缀原样保留 | 前缀补写挂在 `collect_stage_live` 取到结果之后；核对后端该接口存在，别留悬空调用 |

## 不要回退的上游改动

- `waitDesk(castNode, timeout)` / `deskNodeOf(castNode)`：按 `prompt_text` 接线定位文案台，未接线就不灌。
- `segEditVersion` / `edSegDirty` 替代 `deskHydrateUntil`；`_hydrateFromStore` 竞态闸门。
- 段词真值在 `segment_bindings.desk_text + desk_rev`，`desk.segs` 只是投影；`emitDeskChange` 只带身份不带正文。

## 合并步骤

```bash
cd "E:/ComfyUI/ComfyUI-Installs/ComfyUI/ComfyUI/custom_nodes/ComfyUI-Banzhang-All"
git fetch upstream
git checkout custom
git merge upstream/main

git status --short
git diff --cc js/bz_project_sync.js
git diff --cc js/csglide_desk.js
git diff --cc nodes/banzhang_video_tools.py
```

解冲突时只改冲突标记附近的行，不要用 `git checkout --ours/--theirs <file>` 覆盖整文件。删干净 `<<<<<<< / ======= / >>>>>>>` 后校验：

```bash
git diff --check
tmp=$(mktemp -d)
cp js/csglide_desk.js "$tmp/csglide_desk.mjs"
cp js/bz_project_sync.js "$tmp/bz_project_sync.mjs"
node --check "$tmp/csglide_desk.mjs"
node --check "$tmp/bz_project_sync.mjs"
python -m py_compile nodes/banzhang_video_tools.py
git add -A
git commit --no-edit
```

## 验收

- 切历史工程后文案台显示该工程的词，不是空白或上一部片子的词。
- 预设增/删/改名后，同图其它文案台和其它标签页立即同步；刷新后不被工程库旧预设盖回。
- 出片默认落 `output/video_一采｜video_二采｜video_三采｜video_超分/`，前缀跟随工程名；手填必须是完整绝对路径，填相对路径会报中文错。文件名 `工程名_YYYY-MM-DD_4位编号.mp4`。
- 出片后同主文件名末帧 PNG 出现在 `output/video_阶段/`，拖回画布能还原布局与提示词；截图失败只告警、视频照常。
- 拖入视频还原正常。

## 2026-12-01 出片末帧截图（原生，不再接截图节点）

**做到什么**：出片节点自己保存最后一帧 PNG，视频叫 `xxx_2026-12-25_0001.mp4`，截图就是同目录的 `xxx_2026-12-25_0001.png` —— 路径、前缀、阶段子目录、编号与视频逐字一致。一采/二采/修脸直接从图像张量取最后一张；三采/超分（采用成品视频）从刚落盘的成品只解最后一帧（PyAV seek 到尾部，失败退 ffmpeg `-sseof`，不会整段解码爆内存）。

**元数据**：PNG 里写 `prompt`（完整 API 工作流：模型 / 参数 / 提示词）与 `workflow`（完整 UI 工作流：节点坐标、分组、画布视角原样保留）。把截图拖回 ComfyUI 画布即可还原出片时的整份排版与参数。另附 `bz_shot_video` / `bz_shot_stage` 便于追溯。PNG 的 tEXt 是 latin-1，JSON 必须用默认 `ensure_ascii=True` 转义中文。

**工作流配套**：用户级 `user/default/workflows/MinimaxH3/minimax h3-三采.json` 的 467 / 468 / 558 / 701 / 807 五个出片节点把最后一位控件 `🖼️ 同时保存末帧截图` 置为 `true`；旧版 812–824 的 ImageFromBatch / VideoFrameSample / GetVideoComponents / SaveImage / Note 全部移除，导演台 `stage_flow.members` 与 `bzMuteOrig` 同步清理。改动前的备份：`minimax h3-三采.json.bak-before-native-shot-20261201`。**其它节点位置、分组框、连线一律没动。**

**冲突处理**：上游若也动过 `banzhang_video_tools.py`，保留上述新增函数/方法与控件；`🖼️ 同时保存末帧截图` 必须继续排在 `INPUT_TYPES` 最后，插到中间会让所有旧工作流的控件值错位。

**验收**：用 ComfyUI 自带 Python 跑 `python -m py_compile nodes/banzhang_video_tools.py`；工作流出片后检查 `output/video_阶段/` 下同主文件名 PNG 是否出现，拖回画布能否还原布局与提示词。截图失败只告警，视频照常出片。

## 2026-12-25 合并 main v2.2.8 与 5 项回灌

**背景**：把远端 `main`（v2.2.8）合并进 `custom`，合并提交 `c52d47e`。冲突集中在 `js/csglide_desk.js`、`js/bz_project_sync.js`、`nodes/banzhang_video_tools.py` 三处；解冲突时先整文件采用上游 main，再把下列 5 项 custom 独有功能按 main 的卡片式新结构（`bzdesk-body` / `d-asset-card` / `d-editor-card` / `d-rw-card`）重新挂回。上游已修复的功能不重复处理。

| # | 回灌功能 | 归属文件 | 落点 |
|---|---|---|---|
| 1 | 预设跨节点 / 跨标签页全局同步 | `js/csglide_desk.js` | 全局常量与 `read/writeGlobalPresets`、`presetSource/pushGlobalPresets/applyGlobalPresets`、事件挂载与销毁摘除 |
| 2 | 预设 ✎ 就地改名 | `js/csglide_desk.js` | `renamePreset` + 胶囊 ✎/右键入口，`presetNames[raw]` 只改显示名；CSS `.edit` / `input.rn` |
| 3 | 出片末帧截图 | `nodes/banzhang_video_tools.py` | `_保存末帧截图`，成品直采与编码两条出片链路接入；优先图像张量末帧，否则 PyAV/ffmpeg 解码 |
| 4 | 阶段子目录 + 前缀跟随工程名 | `nodes/banzhang_video_tools.py` | `_阶段子目录` / `_上游类型集合` / `_解析文件前缀`，`stage_dir` / `prefix` 透传到保存链路；`_阶段子目录` 按 `bz_stage` s1/s2/s3 映射 `video_一采`/`video_二采`/`video_三采`，RelayVSR 已归 s3、排除出超分兜底 |
| 5 | 老工程文案兜底 | `js/bz_project_sync.js` | `legacySegs` / `prompt_global` / 空 `presets` 兜底 + `_emptyFallback` 标记 |

**校验**：全仓 293 个 `.py` AST 解析 0 错误；`csglide_desk.js`、`bz_project_sync.js` 通过 `node --check`；无残留冲突标记；移植符号定义与调用一致，未移植的 `_整理相对保存路径` / `_保存子目录` / `sameAsDefaultPresets` 零悬空引用。

**三采目录修复（2026-12-25，含在 `87bb3c0`）**：旧 `_阶段子目录` 只认已退役失效的 `bz_variant=="final"` 和 `bz_stage=="s2"`，漏判 `s3`，三采成品兜底落进「video_一采」。重写为按 `bz_stage` s1/s2/s3 显式映射；身份判不出时再用上游纯超分节点（RTX SuperResolution / FlashVSR）兜底落「video_超分」；RelayVSR 已归 s3，刻意排除出超分标记，避免三采被抢进超分目录。

**状态**：以上回灌 + 三采目录修复已提交（`87bb3c0`），**尚未推送远端**；`custom` 领先 `main` 23 提交、`main` 独有 0。

## 落盘目录与文件名调整（2026-12-25，已提交 `8568902`）

均在 `nodes/banzhang_video_tools.py`，只影响此后新出片，历史已落盘文件不回溯。

- **目录加 `video_` 前缀（单层）**：阶段子目录由 `一采/二采/三采/超分` 改为 `video_一采/video_二采/video_三采/video_超分`。`_阶段子目录` 四个返回值与 `输出子目录` 白名单元组同步；落盘目录、历史记录 `subfolder`、PNG 元数据 `bz_shot_stage` 全部跟随。收片/缩略图/最近列表均按记录或 `os.walk` 派生的 subfolder 定位，不按中文阶段名扫盘，改名不影响回读。音频节点独立落 `output/audio`，不在本次范围。
- **文件名日期段**：命名由 `{前缀}_N{节点ID}_{编号}.mp4` 改为 `{前缀}_{出片当天日期}_{编号}.mp4`，即 `工程名_2026-12-25_0001.mp4`；日期取 `date.today().isoformat()`（`YYYY-MM-DD`）。第一段前缀仍是工程名（`h3_data.chain.name` / 跟随工程名），阶段词只进目录、不进文件名；`.part` 半成品同样占号。末帧 PNG 与视频同主文件名。
- **留空分支补建目录**：合并 main 后新版 `_解析保存目录` 只在手填绝对路径分支保留 `os.makedirs`，留空自动阶段目录分支直接 return、不建目录；已在留空分支补回 `os.makedirs(base, exist_ok=True)`，目录缺失时 `copy2` / PIL `save` / ffmpeg 写盘不会失败，错误转中文 `RuntimeError`。

**校验**：全仓 293 个 `.py` AST 解析 0 错误；`banzhang_video_tools.py` `py_compile` 通过。改动已提交（`8568902`），尚未推送远端；重启 ComfyUI 后生效。

## 提交索引

`ef124d0` 配套工作流 · `ec8b50c`/`d70eebd` 出片路径与前缀 · `4442311` 预设 ✎ 改名 · `6c136bf` 历史工程词 · `70255c5` 合并上游 · `f0f1f48` 预设全局同步 · `3e7cca7` 出片末帧截图（2026-12-01） · `c52d47e` 合并 main v2.2.8（2026-12-25） · `87bb3c0` 5 项回灌 + 三采目录修复（2026-12-25） · `8f44b44` 文档回填（2026-12-25） · `8568902` 目录 `video_` 前缀 + 文件名日期段 + 留空分支建目录（2026-12-25，未推送）

2026-12-25 的 5 项回灌（末帧截图 / 阶段目录 / 前缀跟随 / 预设全局同步 / ✎ 改名 / 老工程兜底）与三采目录修复落在 `87bb3c0`；落盘目录 `video_` 前缀、文件名日期段、留空分支补建目录三项落在 `8568902`。均尚未推送远端。

局限：全局预设用 localStorage，仅同源浏览器共享；跨机器/跨浏览器尚未覆盖。
