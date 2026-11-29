<h2 align="center">
  <img src="assets/readme/redya-skill-title.svg" alt="红鸦AI-skill" width="240" height="48"><br>
  输入主题、图文、文章或视频，生成小红书图文与 Live 实况图文
</h2>

输入主题，或粘贴图文、文章、视频链接，自动生成**发布标题、正文和整套图片**。

红鸦网页端提供 **普通图文、爆文复刻、商品图文、Live 实况图文** 四种创作方式，支持关联知识库和商品档案。[查看四种创作方式](#四种创作方式从输入到成品)

## 实况制作与敏感词检测

- **图片转 Live 实况**：单张或批量处理自己的图片，支持免费镜头动效、AI 自然动态和逐图自定义动作，提供 iPhone、Android、Mac、Windows 下载保存格式与教程。
- **敏感词检测**：检查标题、正文等文案中的风险表达，支持按确认范围替换、删除，以及维护自己的词库。
- **Agent 可直接调用**：Skill、MCP 和 OpenAPI 使用同一账号权限和当前报价。实况先查询能力与积分，再提交；网络重试恢复原任务。检测仅提供风险提示，不代表平台审核通过。

[查看实况与敏感词 API](docs/openapi-live-review.md) · [Skill 使用说明](skill/redya-xiaohongshu/SKILL.md) · [MCP 工具清单](mcp/README.md) · [实况保存教程](https://hy.ithinkai.cn/tools/live-photo/save)

## 生成步骤

1. **生成文案与大纲**：先生成标题、正文、大纲和每页配图大纲，内容可修改。
2. **批量生成图片**：根据确认后的大纲，批量生成整套图片。
3. **一键发布**：支持**小红书、抖音、公众号、知乎等多平台**。

通过发布插件，将文案和图片自动填入你浏览器里的平台发布页面。你可以预览、修改，最后亲自点击发布。

也支持在 **Codex、Claude Code、WorkBuddy** 等 AI Agent 中通过 Skill 调用。

<p align="center">
  <a href="#四种创作方式从输入到成品"><strong>查看案例</strong></a> ｜
  <a href="https://hy.ithinkai.cn"><strong>在线体验</strong></a> ｜
  <a href="#安装-skill"><strong>安装 Skill</strong></a>
</p>

[![红鸦主页：主题输入、链接解析、创作模式和精选案例](assets/readme/redya-home.png)](https://hy.ithinkai.cn)

## 四种创作方式，从输入到成品

| 普通图文 | 爆文复刻 | 商品图文 | Live 实况图文 |
| --- | --- | --- | --- |
| **输入主题 → 生成图文** | **输入链接 → 生成图文** | **输入主题 → 关联商品 → 生成带货图文** | **输入主题 → 选用原图或 AI 实拍图 → 转实况** |
| 攻略、知识分享、教程、内容推广 | 逐页参考热门笔记，按自己的要求重新创作 | 结合商品资料、卖点和真实素材做内容 | 生成标题和正文，按需给单张或多张配图制作实况 |
| [看普通图文案例 ↓](#case-normal) | [看爆文复刻案例 ↓](#case-clone) | [看商品图文案例 ↓](#case-product) | [看实况图文流程 ↓](#case-live) |

以下是红鸦网页端的创作案例和操作流程。Agent 的接入方式见 [Skill、MCP 与 OpenAPI](#在-agent-中使用红鸦)。

<br>

<a id="case-normal"></a>
<a id="案例一普通图文输入主题生成图文"></a>
<h3><img src="assets/readme/case-1-title.svg" alt="案例 1｜普通图文：输入主题 → 生成图文" width="960"></h3>

**① 输入主题**

普通图文可以从一个主题开始，例如：

> 生成广州2日游攻略，包含两日游玩路线、美食清单和实用建议。

下面是带参考链接的实际输入截图；图中选择的是「爆文复刻」，填写的要求为「参考原图风格，生成广州2日游攻略」。

![输入截图：解析参考链接并填写广州2日游主题](assets/readme/normal-reference-input.png)

<br>

**② 生成文案与图片**

下面用这篇广州攻略展示生成结果：发布标题、正文，以及封面、两日路线和美食介绍，共 6 张配图。

![广州2日游攻略的发布标题和完整正文](assets/readme/normal-copy.png)

![广州攻略的6张配图：封面、两日路线、早茶粤菜、西关小吃和宵夜](assets/readme/normal-results.png)

**[查看完整案例：输入、文案、6张图片与浏览器发布 →](docs/cases/normal.md)**

<br>

---

<a id="case-clone"></a>
<a id="案例二爆文复刻输入链接生成图文"></a>
<h3><img src="assets/readme/case-2-title.svg" alt="案例 2｜爆文复刻：输入链接 → 生成图文" width="960"></h3>

**① 解析链接，填写改写要求**

这个案例以「一周花茶不重样，养生秘籍大公开」为原文。粘贴链接并选择「爆文复刻」，解析后在「我的要求」里填写：

> 换成6张茉莉花茶搭配

![输入花茶笔记链接，解析原文并填写“换成6张茉莉花茶搭配”](assets/readme/clone-input.png)

<br>

**② 查看生成结果**

| 原文：一周花茶搭配 | 生成结果：茉莉花茶搭配 |
| --- | --- |
| ![原文的六格花茶封面，主体为玫瑰及其他搭配材料](assets/readme/clone-source-cover.png) | ![红鸦生成的茉莉花茶封面和内容页](assets/readme/clone-generated-pages.png) |

生成结果包含新的发布标题、正文和配图；可以继续修改文案、大纲及每页图片要求。

**[查看完整案例：原文 7 张图片、输入截图与生成结果 →](docs/cases/viral-clone.md)**

<br>

---

<a id="case-product"></a>
<a id="案例三商品图文输入主题关联商品生成带货图文"></a>
<h3><img src="assets/readme/case-3-title.svg" alt="案例 3｜商品图文：输入主题＋关联商品 → 生成带货图文" width="960"></h3>

**① 输入主题，关联商品**

选择「商品图文」，输入主题，例如：

> 写一篇果蔬脆片的种草图文，围绕办公室下午茶和追剧零食场景展开。

关联自己的果蔬脆片商品后，红鸦会结合商品资料、卖点和素材组织内容。

选择「商品图文」，点击「关联商品」：

![选择商品图文模式并点击关联商品入口](assets/readme/product-mode-entry.png)

<br>

在关联窗口中选择商品档案、素材图片和本篇使用的 Skill，再确认关联：

![关联商品窗口：选择商品档案、素材图片和创作Skill](assets/readme/product-association.png)

<br>

**② 生成商品带货图文**

先查看和修改文案、大纲，再批量生成每页配图。

![果蔬脆片商品图文：封面、包装、种类、细节和办公场景](assets/readme/product-result.png)

**[查看完整案例：输入主题、关联商品与生成结果 →](docs/cases/product.md)**

<br>

---

<a id="case-live"></a>
<a id="方式-4live-实况图文"></a>
<h3><img src="assets/readme/case-4-title.svg" alt="案例 4｜Live 实况图文，选图 → 转实况 → 下载保存" width="960"></h3>

**① 输入主题，选择图片来源**

在创作中心的输入框选择「实况图文」，输入主题，再到「创作设置」选择画面来源。

- **使用素材原图**。上传自己的照片，红鸦生成标题和正文，配图使用上传的原图。使用原图不消耗生图积分。
- **AI 生成实拍图**。上传产品图或选用产品图库素材，让 AI 生成实拍风格的配图，再用这些图片制作实况。

下图以宝宝针织帽为例，解析参考链接、上传黄色帽子的素材，再写明要替换的内容。

![在创作中心选择实况图文，解析参考链接、上传素材并填写改写要求](assets/readme/live/step-1-input.jpg)

生成后可在结果页检查标题、正文和配图。

![宝宝针织帽的创作结果，包含标题、正文与四张生成的配图](assets/readme/live/step-1-generated.jpg)

<br>

**② 选图制作实况**

图片准备好后，在结果页点击「转实况」，选择一张、几张或整篇制作。普通图文、商品图文和爆文复刻的成品也可以从结果页转实况。

![创作结果页右上角的转实况入口](assets/readme/live/step-2-entry.jpg)

制作时可以选免费镜头动效或 AI 转 Live。AI 的「自然微动」无需填写提示词。切到「自定义动作」后，可以为不同图片分别描述动作，留空的图片使用自然微动。

![实况预览中的选图、免费转 Live、AI 转 Live 和自定义动作设置](assets/readme/live/step-2-preview.jpg)

<br>

**③ 下载与保存**

制作完成后，在结果页右上角点击「下载」，打包保存原图和实况。下图是用 Mac 打开下载的实况 ZIP。

![在 Mac 上打开下载的 PVT 实况压缩包](assets/readme/live/step-3-unzip.jpg)

按设备教程将实况保存到 iPhone 后，在「照片」里看到「实况」标识，长按即可播放。

<img src="assets/readme/live/step-3-iphone.jpg" alt="iPhone 照片 App 中成功保存的实况图" width="300">

[Live 实况图文生成教程](https://mp.weixin.qq.com/s/F61afJBJkwgp1sP170vY3Q) · [实况图保存教程](https://hy.ithinkai.cn/tools/live-photo/save)

<br>

#### 成品效果

**扫地机器人 · 5 张**

![扫地机器人实况图文成品，包含客厅、宠物互动和回充底座](assets/readme/live/robot-vacuum.jpg)

**宝宝针织帽 · 4 张**

![宝宝针织帽实况图文成品，包含帽子细节和佩戴效果](assets/readme/live/baby-hat.jpg)

**球鞋穿搭 · 5 张**

![球鞋穿搭实况图文成品，包含坐姿、站姿和鞋面近景](assets/readme/live/sneakers.jpg)

#### Live 动态预览

![三个 Live 成品同屏播放，依次展示扫地机器人、宝宝针织帽和球鞋穿搭](assets/readme/live/live-results.gif)

[查看 Live 成品视频（MP4）](assets/readme/live/live-results.mp4) · [查看创作结果页录屏（MP4）](assets/readme/live/result-page-recordings.mp4)

---

## 用手机码发布或保存实况图

- **发布静态图文**。在已保存的作品结果页点「手机码」，生成发布码。新码扣 1 积分，有效 7 天，同篇有效期内复用。手机扫码后将标题、正文和图片带入小红书编辑页，由你确认发布。[静态图文扫码发布图解](https://hy.ithinkai.cn/guides/mobile-publish#steps)
- **保存实况图**。实况制作完成后，点「手机码」→「保存实况图」，免费生成保存码。用 iPhone 扫码下载实况图和复制文案，存到相册后在小红书选图发布。[实况图保存码图解](https://hy.ithinkai.cn/guides/mobile-publish#live-save)

## 从资料到整篇图文，接着完成发布

**主题 / 文章 / 视频 → 选择创作方式 → 关联资料与素材 → 标题、正文和大纲 → 修改并生成图片 → 下载或同步发布**

![红鸦创作输入说明：链接、主题、创作模式、知识库、素材和图片样式](assets/readme/creation-input.png)

| 你要做的事 | 红鸦提供的功能 |
| --- | --- |
| 把已有内容变成图文 | 解析小红书图文、公众号文章或视频链接，整理为创作资料 |
| 复用自己的业务资料 | 关联知识库，使用品牌、课程、业务介绍等长期资料 |
| 围绕真实商品创作 | 关联商品档案，复用商品信息、卖点与商品图片 |
| 指定图片内容与布局 | 按页选择画面素材和版式参考，写明保留、替换与修改要求 |
| 控制整篇内容 | 编辑发布标题、正文、每页文案与画面要求，再生成图片 |
| 调整某一页 | 放大检查图片，修改单页要求并重新生成 |
| 交付与发布 | 单张或整套下载，通过发布插件同步到平台发布页面 |

**画面素材决定画面里使用什么；版式参考帮助指定怎样组织布局和视觉样式。**

<details>
<summary><strong>展开查看完整操作示例：解析、商品关联、大纲、批量生成与 Agent 调用</strong></summary>

![红鸦从内容解析到图文生成的完整操作示例](assets/readme/workflow-overview.png)

</details>

### 一键同步多平台，预览后自己点击发布

生成图文后，可以通过发布插件将**标题、正文和图片**同步到小红书、抖音、公众号、知乎等平台的浏览器发布页面。

文案和图片自动填入后，你仍然可以检查、修改，最后亲自点击发布。具体支持的平台和操作步骤以插件当前版本为准。

下面是这篇广州攻略的发布入口与同步到小红书编辑页后的实际截图：

![红鸦生成完成后的发布菜单，可选择同步的平台](assets/readme/publish-platforms.png)

![标题、正文和6张图片已同步到小红书浏览器发布页面，等待用户检查和点击发布](assets/readme/publish-xiaohongshu.png)

**[前往红鸦，查看发布插件与使用教程 →](https://hy.ithinkai.cn)**

## 在 Agent 中使用红鸦

给 Codex、Claude Code、WorkBuddy 等 Agent 安装红鸦 Skill，就可以在对话中提出需求、查看大纲、修改文案和生成图片。

> 帮我做一篇广州2日游的小红书攻略。先给我标题、正文和每页大纲，我确认后再生成配图。

![真实操作示例：WorkBuddy 调用红鸦 Skill，生成商品图文](assets/readme/agent-result.png)

操作截图来自[红鸦完整工作流教程](https://mp.weixin.qq.com/s/7kIZOFyF13ySMdCJrLqsTQ)。

生成记录可以在同账号网页端「我的创作」中查看，继续预览、保存或下载。

<details>
<summary><strong>查看 Agent 与网页端「我的创作」的操作截图</strong></summary>

![Agent 调用后，在网页端查看同一账号的创作记录](assets/readme/agent-web-sync.png)

</details>

| 接入方式 | 用法 | 文档 |
| --- | --- | --- |
| **Skill** | 在 Agent 对话中生成大纲、修改内容、批量出图，创建或复用商品档案 | [Skill 说明](skill/redya-xiaohongshu/SKILL.md) |
| **MCP** | 通过支持 MCP 的客户端调用图文、实况、敏感词检测及个人词库工具 | [MCP 配置与工具清单](mcp/README.md) |
| **OpenAPI** | 把图文创作、实况制作及敏感词检测集成到自己的应用中 | [接口文档](docs/openapi-v1.md) |

在 Skill 对话里也可以询问手机发布码和实况保存码，按提示打开同账号的作品结果页生成。多平台电脑同步通过发布插件完成。

## 安装 Skill

### 1. 获取自己的 API Key

打开 **[红鸦 AI 领 Key 页面](https://hy.ithinkai.cn/developer?skill_channel=github)**，登录后进入「红鸦 Skills」，创建自己的 API Key。

### 2. 让 Agent 安装，或手动安装

可以把下面这段发给你的 Agent：

```text
请安装这个仓库里的 redya-xiaohongshu Skill：
https://github.com/rnthking/redya-skills

安装好后，帮我配置本地环境变量 REDYA_API_KEY 和 REDYA_BASE_URL。
REDYA_BASE_URL 使用 https://hy.ithinkai.cn。
```

<details>
<summary><strong>手动安装到 Codex</strong></summary>

```bash
mkdir -p ~/.codex/skills/redya-xiaohongshu
curl -fsSL https://raw.githubusercontent.com/rnthking/redya-skills/main/skill/redya-xiaohongshu/SKILL.md \
  -o ~/.codex/skills/redya-xiaohongshu/SKILL.md
export REDYA_API_KEY='rk-你的key'
export REDYA_BASE_URL='https://hy.ithinkai.cn'
```

</details>

<details>
<summary><strong>手动安装到 Claude Code</strong></summary>

```bash
mkdir -p ~/.claude/skills/redya-xiaohongshu
curl -fsSL https://raw.githubusercontent.com/rnthking/redya-skills/main/skill/redya-xiaohongshu/SKILL.md \
  -o ~/.claude/skills/redya-xiaohongshu/SKILL.md
export REDYA_API_KEY='rk-你的key'
export REDYA_BASE_URL='https://hy.ithinkai.cn'
```

</details>

其他 Agent 请将 [SKILL.md](skill/redya-xiaohongshu/SKILL.md) 放入其支持的技能目录。希望通过 MCP 接入的客户端可查看 [MCP 文档](mcp/README.md)。

### 3. 生成你的第一篇图文

安装后直接问「怎么用」，可以看到四种创作模式、敏感词检测和发布的九条示例，含两种手机码。查看帮助无需 API Key。

> 帮我写一篇「办公室绿植推荐」的小红书图文。先给我看标题、正文和每页大纲，确认后再生成图片。

商品图文也可以直接说：

> 用我已有的商品档案，做一篇办公室零食种草图文，先给我看大纲。

## 更多生成效果

![红鸦精选案例：花茶、旅行、探店、商品、知识与学习图文](assets/readme/showcase.png)

**[打开红鸦，查看精选案例 →](https://hy.ithinkai.cn)**

## 实操教程

- [从爆文链接解析、逐页复刻，到整套配图与发布](https://mp.weixin.qq.com/s/7kIZOFyF13ySMdCJrLqsTQ)
- [主题、文章与视频输入，知识库、商品档案和完整创作工作流](https://mp.weixin.qq.com/s/2W3WAa-2MaiD40cRTnUwDA)
- [普通图文、商品图文与 Agent 调用入门](https://mp.weixin.qq.com/s/yr8dFcwgrbf5a-z-g4Z35g)

## 常见问题

<details>
<summary><strong>会生成多少张图片？</strong></summary>

按具体创作要求和大纲确定，不固定为 9 张。可以在生成前说明页数，并修改每页内容。

</details>

<details>
<summary><strong>如何收费？</strong></summary>

调用使用绑定红鸦账号的积分。费用随创作内容、所选模型和操作变化，具体以当前网页说明及接口返回为准。

</details>

<details>
<summary><strong>图片需要保存到本地吗？</strong></summary>

生成完成后可单张或整套下载。线上保存期限以作品页面当前提示为准，建议及时下载留存。

</details>

<details>
<summary><strong>是不是生成后就直接发布了？</strong></summary>

生成完成后，通过发布插件同步到浏览器中的平台发布页面。用户可以预览、修改，最后自行点击发布。

</details>

---

<div align="center">

**红鸦 AI · 从内容创作，到多平台发布准备**

**[在线体验](https://hy.ithinkai.cn) ｜ [查看案例](#四种创作方式从输入到成品) ｜ [安装 Skill](#安装-skill)**

广州灵境之城科技有限公司

</div>
