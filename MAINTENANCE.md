# 维护台账 — Angela Video Prompt（帝江，原别名镜语）

逐期追加，不改旧期。候选先入台账，收编须自有化落地并过自家基线复测（模板完整性、抽帧脚本可跑、技能取件实测）才算完成；没验过的只记候选，不合入。

## 2026-12-12（首期月度维护）

### 开场定向
- 已读 README.md、SKILL.md、CONSTITUTION.md、DEPLOYMENT.md：六段式模板 + POV/口播/多段长片三变体口径不变；作者个人默认项（台湾腔国语、输出目录）只在 DEPLOYMENT.md 示例节，未当默认套用（dialogue.md 亦明示）。
- 本台账此前不存在，本期新建。
- 别名核对：任务名仍写「镜语」，现行定版别名为「帝江」（2026-11-26 整套映射定案，远端 README 已同步）；本地 README 标题落后，本期已同步为「Angela Video Prompt（帝江）」。定时任务名称待主聊天顺手改名，本期未动调度。

### 巡查面 1：原上游 masonmosen/muse-video-prompt-skill
- 自有化（2026-11-25）后上游新提交 3 个，均在 2026-12-02，文件结构无变化（模板/案例库/脚本均未动）：
  - `98e45d28` README：内置视频区域封锁（403 `video_not_available`）状态更新为「2026-12-01 仍封锁」，去掉每日检查说法。
  - `0e62ce9c` README：新增 extract_frames.py 安全说明（只调本地 ffprobe/ffmpeg、不联网、不读凭据、可不用脚本）。
  - `e1845025` SKILL.md 验证步：同上安全注记一句话。
- 处置：安全说明属可核实的透明度长处，已自有化改写收编（见下）；封锁状态为上游说法、非自家复测，已带日期与出处记入 model-notes.md，不作自家结论。

### 巡查面 2：同类项目候选（只记候选，未合入）
| 候选 | 来源 | 证据 | 适配点 | 状态 |
|---|---|---|---|---|
| 实体版本 + 依赖失效标记（stale marking）+ 生成前双闸门 | OpenMontage Drama Studio，作者自述 https://dev.to/charlieww/changing-one-line-used-to-mean-re-rendering-the-whole-ai-drama-episode-stale-marking-on-a-opf | 作者一手记录：1–3 分钟竖屏剧、数十镜头；角色/场景/道具为版本化实体，镜头以 @名 引用，实体变更只标记引用它的镜头为 stale、人工点击才重渲染；付费生成前有参考图 QA 与规则化提示词两道闸门 | 本工作流多段长片可轻量借鉴：人物/场景描述变更时标记受影响分段待重抽，而非整片重跑；与「描述逐字复用」纪律互补 | 候选：需自家多段案例实测后才谈收编，本期不合入 |
| 角色参考表母锚 + 模型方言表 | AIMovieStorage（raonolje，MIT，Beta）二手介绍 https://www.jxxy.net/ai/articles/A-GH-20261211-94909-aimoviestorage-3d-shot-planner-keeps-ai-video-character-and-scene-consistent/ | 二手转述其 README：角色参考表为身份锚点、变体从母表分叉且母表不可移除；按模型维护台词/负面词写法规则表并在输出时改写。项目自标 Beta、部分路径未端到端跑通 | 「母锚不可移除」可对照本工作流参考图范围声明；模型方言表与本工作流环境中立定位有张力（方言属部署配置） | 候选：证据为二手且项目 Beta，未验，不合入 |
| 分镜宫格 + 角色三视图先行（图生视频链） | GPT Image 2 + Seedance 2.0 Workflow 案例集二手介绍 https://en.kocpc.com.tw/archives/3307 | 转述称收录 90+ 创作者案例与原提示词：先做 3×3/4×4 分镜宫格或角色三视图，再交 Seedance 生成 | 与本工作流「锁脸走第三方」升级路径同向，可作第三方通道的案例索引参考；不改变内置通道边界结论 | 候选：第三方模型专属、未自测，不合入 |

### 巡查面 3：本地技能取件对账
- `~/workspace/custom-skills/local-angela-video-prompt/SKILL.md` 指向本地副本 `~/workspace/angela-video-prompt/`，其引用的 SKILL.md、DEPLOYMENT.md、references/prompt-template.md、consistency.md、dialogue.md、stitch-workflow.md、model-notes.md、cases/INDEX.md、bin/extract_frames.py 逐一核实存在，取件路径对得上。

### 常规维护（本期小修，已落地）
1. 口径残留修复：`references/consistency.md` 第 5 条与案例索引旗袍麻将一行仍写「三段人物连贯」，与案例卡终验纠正结论（三段人物完全不同、snapshot ≠ 锁脸）相反，已按终验结论改写；全仓复扫该说法仅剩案例卡内「此前判断已纠正」的历史记录。
2. 案例库对账：案例文件共 11 张卡，索引此前只列 8 张，补入杭州国庆游 30 秒、锁脸四连测、Wes Anderson 旅行短片 3 行（含关键教训）。
3. 安全说明收编（源自上游 2026-12-02，自有化改写）：README 新增「安全说明」节，SKILL.md 验证步加一句话注记；内容已对照脚本源码核实属实（只调 ffprobe/ffmpeg、无联网、无凭据读取）。
4. model-notes.md 补区域封锁的带日期上游记录（2026-12-01 仍封锁，上游说法），并指向 DEPLOYMENT.md 的动手前实测要求。
5. README 标题别名同步为「帝江」。

### 基线复测
- 模板完整性：SKILL.md、CONSTITUTION.md、DEPLOYMENT.md、references 六件、cases/INDEX.md、bin/extract_frames.py、LICENSE 逐一存在；SKILL.md 仍在宪法 3000 字符精益线内。
- 抽帧脚本冒烟：本地 ffmpeg 生成 2 秒测试视频，`extract_frames.py test.mp4 3 frame` 成功抽出 3 帧 PNG；无参调用正确报 usage 并以非零退出。
- 技能取件实测：见巡查面 3，全部路径存在。

### 结论
- 本期无模板结构变化、无新案例沉淀（无自家新实验）；上游仅文档级更新，安全说明已收编；同类项目 3 项记候选待实测，未合入。
- 同步：本期变更（README.md、SKILL.md、references/consistency.md、references/cases/INDEX.md、references/model-notes.md、MAINTENANCE.md）推回自有仓库 dukangalex/angela-video-prompt。
