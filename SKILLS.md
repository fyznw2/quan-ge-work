# 权哥技能清单（2026-12-23 更新）

> 用途：GitHub 仓库 `fyznw2/quan-ge-work` 的技能清单与安装状态。筛选贴合主线：抖音AI视频/短剧、自媒体、抖音小店、免费算力/节点、日常助理。
> 热度数字为2026-12-21~23公开榜单/仓库页读数，安装量是遥测计数、星数是关注度，都不等于质量。

## 安装状态（2026-12-23）

建议第1、2条已全部安装，定制技能总数由48增至**56个**，技能图鉴已同步。未运行任何上游 install.sh/脚本；太上老君为 CC BY-NC，只吸收方法自写，未复制原文。

**已装、直接可用（文本型 + 已实测工具）**
- `taishang-laojun` 太上老君抖音炼丹：拆爆款/选题/系列/口播稿/标题/合规/复盘
- `humanizer-zh` 中文去AI味：保留事实删套话
- `ad-creative` 带货广告创意：角度/钩子/疲劳判断
- `copywriting` 商品详情文案：详情页结构/卖点/FAQ
- `ffmpeg-skill` FFmpeg剪辑质检：已实测生成544×960、2.0秒、h264+aac样片并通过 ffprobe 核验

**已装规则、上游工具未运行（先用现有替代）**
- `hyperframes` 视频包装：上游CLI未装（脚本未审查不运行），替代为HTML设计+ffmpeg合成/内置生成
- `agent-browser` 浏览器自动化：CLI未装（需下载二进制+Chrome，未审查不运行），替代为内置浏览器任务/scrapling
- `wrangler-cloudflare` 部署管理：wrangler CLI未装，替代为已接通的Cloudflare连接器

**仍为候选、未安装**：remotion-best-practices、video-use、yyl封面/竞品拆解、article2media、social+content-strategy、chubbyskills、xlsx。详情见下方候选清单，安装前逐个审查、去风险后自写等效或适配版。

---

以下为2026-12-23原始候选清单（14个），保留作参考。

## 一、视频生产（最优先）

### 1. hyperframes（HeyGen官方）
- 用途：写HTML渲染MP4的开源视频引擎+技能包，字幕、转场、动效、逐帧可改；本地渲染无水印，适合抖音竖屏成片后期包装、信息卡、片头。
- 来源：https://github.com/heygen-com/hyperframes
- 热度：约112,117星；skills.sh多个子技能各约190万安装。
- 风险：含CLI与渲染脚本（Node22.19+、FFmpeg、无头Chrome），安装前审查；托管Studio是付费服务，只用本地开源部分。星数增长异常快已被第三方标记，热度打折看。

### 2. remotion-best-practices（Remotion官方）
- 用途：用React代码做视频的官方技能，字幕、渲染、动画规范齐全，适合批量模板化短视频（数据卡、榜单、解说）。
- 来源：https://github.com/remotion-dev/skills
- 热度：仓库约9,900星，该技能约114万安装。
- 风险：含6个脚本文件，需审查；Remotion是自有source-available许可证，商用条款需先核（与Apache的HyperFrames不同，二选一优先HyperFrames）。

### 3. ffmpeg-skill（kajisho5）
- 用途：41个本地FFmpeg工具：裁剪、拼接、竖屏重构图、字幕、响度、静音删除、平台导出规格检查，无云无API key。补现有concat-editor之外的底层剪辑与质检。
- 来源：https://github.com/kajisho5/ffmpeg-skill
- 热度：约18,507星，MIT。
- 风险：大量Python脚本+MCP server，必须逐个审查后再适配；只吸收方法也可。

### 4. video-use（browser-use团队）
- 用途：把原始素材转成逐字稿时间线来剪：去口头禅、调色、烧字幕、叠加动效，适合口播/实拍素材粗剪。
- 来源：https://github.com/browser-use/video-use
- 热度：约32,656星，MIT。
- 风险：含脚本；硬依赖付费ElevenLabs API转写（与权哥豆包语音优先冲突），需改成本地Whisper/豆包后再用；中文非拉丁字幕有已知问题报告。

### 5. yyl-video-thumbnail + yyl-benchmark-breakdown（鱼亦乐）
- 用途：高点击封面生成（B站/YouTube/抖音）+ 竞品内容拆解，中文创作者向。
- 来源：https://github.com/ttfake92-lab/skills
- 热度：仓库363星、50 forks（热度中等，靠内容贴合入选）。
- 风险：含脚本与工作区依赖，审查后再用；封面效果需实测。

## 二、自媒体内容

### 6. 太上老君·AI炼丹炉 taishang-laojun
- 用途：抖音/小红书短视频全流程：找对标拆爆款、选题、系列策划、口播稿、标题、合规排雷、复盘、去AI味。最贴权哥抖音主线。
- 来源：https://github.com/liuhaisi2026212-maker/taishang-laojun
- 热度：约840星、114 forks，8个子技能，2026-12-21仍在更新。
- 风险：含install.sh，无许可证声明——只吸收方法自写，不直接复制分发。

### 7. article2media
- 用途：一篇文章/一条视频（抖音/B站/YouTube转逐字稿）一键做成小红书图文、长图、公众号排版、AI配音口播短视频，21套主题、自动验收、零npm依赖。
- 来源：https://github.com/threerocks/article2media
- 热度：712星、111 forks，MIT。
- 风险：含JS脚本，依赖Node22+Chrome，审查后适配；抓取功能只用于自己有权使用的内容。

### 8. Humanizer-zh（op7418）
- 用途：中文去AI味润色，31项检查，保留事实与作者声音。抖音文案、公众号、商品文案通用。
- 来源：https://github.com/op7418/Humanizer-zh
- 热度：约25,422星，MIT。
- 风险：纯编辑指导型SKILL.md，低风险；不保证过任何AI检测器，也不该这么宣传。

### 9. social + content-strategy（coreyhaines31/marketingskills）
- 用途：社媒内容日历、短视频脚本框架、选题策略。英文营销方法论，适配抖音时需本地化。
- 来源：https://github.com/coreyhaines31/marketingskills
- 热度：仓库约67,672星；social约12.9万安装、content-strategy约20.9万安装，MIT。
- 风险：以文本指导为主，低风险；部分技能引流付费数据服务（AISA），只取免费方法部分。

### 10. chubbyskills（中文内容采集入库）
- 用途：抖音/B站/小红书/公众号/X/播客内容采集进个人知识库，视频转文字稿、字幕优先免GPU、每日情报简报。适合对标素材库。
- 来源：https://github.com/chubbyguan/chubbyskills
- 热度：1,383星、160 forks。
- 风险：含采集脚本与知识库MCP server；涉及平台抓取与登录态cookie，只用于公开内容、遵守平台条款，审查后适配。

## 三、抖音小店/变现

### 11. ad-creative + copywriting（marketingskills）
- 用途：广告/带货创意角度、标题文案变体、创意疲劳判断；商品详情页文案。直接服务小店上架与投流素材。
- 来源：https://github.com/coreyhaines31/marketingskills
- 热度：ad-creative约17.5万安装、copywriting约29.7万安装。
- 风险：文本型，低风险；英文语境需改中文电商话术，功效宣称须过抖音合规。

### 12. xlsx（Anthropic官方）
- 用途：Excel公式、清洗、图表、重算校验。小店利润表、选品比价表、节点费用表。
- 来源：https://github.com/anthropics/skills
- 热度：仓库约210,658星；xlsx约22.2万安装。
- 风险：含Python脚本与LibreOffice重算，官方来源可信但仍审查；与内置documents能力有重叠，价值在公式规范与校验流程。

## 四、节点/网站/日常助理

### 13. agent-browser（Vercel Labs官方）
- 用途：命令行驱动真实Chrome：开页、填表、截图、抽数据、测网页。补现有scrapling（隐身档不可用）与内置浏览器的脚本化缺口。
- 来源：https://github.com/vercel-labs/agent-browser
- 热度：约56,672星，约219万安装，Apache-2.0。
- 风险：需装CLI二进制并下载Chrome；能操作已登录站点，权限大，审查后限定用途，登录类仍走现有安全流程。

### 14. wrangler / cloudflare（Cloudflare官方）
- 用途：Workers/Pages部署、预览、资源管理官方技能。权哥两个站都在Cloudflare Pages，部署排障直接用得上。
- 来源：https://github.com/cloudflare/skills
- 热度：仓库约3,747星；wrangler约18.5万安装，Apache-2.0。
- 风险：文本+参考资料为主，低风险；涉及账号操作时仍须权哥批准后执行。

## 建议顺序
1. 先吸收方法自写：太上老君（抖音全流程）、Humanizer-zh（去AI味）、ad-creative/copywriting（小店文案）——文本型、低风险、马上能用。
2. 再实测工具型：HyperFrames（本地渲染无水印）、ffmpeg-skill（剪辑质检）、agent-browser、wrangler——逐个审查脚本后适配。
3. 观望：Remotion（许可证）、video-use（付费依赖改造）、chubbyskills（抓取合规）。

## 已排除（与现有技能重复）
find-skills、frontend-design、web-design-guidelines、skill-creator、last30days、markitdown等现有已装或等效，不再列入。
