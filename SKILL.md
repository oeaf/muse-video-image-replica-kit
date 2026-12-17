---
name: muse-video-image-replica-kit
description: Muse Agent 图片/视频复刻专用套件安装器。Use when asked to 安装复刻套件、复刻链接里的图片或视频、video image replica kit。逐项安装下列 8 项并逐项冒烟验收，最后汇报每项装没装上；装好后按本文件流水线复刻用户给的链接。
---

# Muse 图片/视频复刻专用套件（安装器 + 流水线）

本套件只做一件事：用户给一个链接，把链接里的图片或视频抓下来、拆解、1:1 复刻、去元数据后交付。不含日报、通用网页抓取、GitHub 操作等无关技能；不绑定 Krea 等付费生成平台，生成优先走 Agent 原生生图/生视频模型。

安装规矩：

- 一项装完先冒烟验证再装下一项；装不上的如实报卡点，不要假装装好。
- 大文件下载把 TMPDIR 设到工作区（/tmp 可能只有 512MB）。
- 不碰用户已有部署与账号；需要登录/密钥的步骤停下来问用户。
- 全部装完后把「交付纪律」写进自己的长期记忆。

## 一、抓取层（拿到原图/原片）

### 1. muse-xkit（免登录搜/读 X）

- 地址：https://github.com/Jonnyhlkw/muse-xkit
- 装法：git clone 进 ~/workspace/custom-skills/local-muse-xkit
- 验收：`python3 scripts/xkit.py status` 出通道矩阵；`search` 一词出真实帖。
- 用途：按关键词找要复刻的 X 帖子、定位媒体链接（索引腿非实时）。

### 2. X 帖媒体抓取（FxTwitter 法，内置方法不用装）

- 方法：免登录请求 `https://api.fxtwitter.com/status/<帖ID>` 取 JSON，帖子全文、图片与视频直链都在返回里；长文 Article 在 article.content.blocks。
- 验收：任取一帖 ID 能取到全文和媒体直链。
- 用途：用户给 X 链接时，第一步先用它拿原图/原视频直链，再下载最高画质版本。

### 3. yt-dlp（通用视频链接下载原片）

- 地址：https://github.com/yt-dlp/yt-dlp
- 装法：pip install yt-dlp 或下官方二进制
- 验收：yt-dlp --version 正常。
- 用途：YouTube、B 站、X 等视频链接下原片作复刻参考素材，优先最高画质。

### 4. douyin-share-download（抖音无水印原片）

- 地址：https://github.com/oeaf/douyin-share-download
- 装法：clone 进 ~/workspace/custom-skills/local-douyin-share-download（依赖 curl_cffi，第 5 项）
- 要点：分享页 SSR + 匿名访客凭证 ttwid 两次请求取 play_addr，拼 play 直链；移动端 UA；直链有时效现取现下。
- 验收：`python3 ~/workspace/custom-skills/local-douyin-share-download/scripts/douyin_dl.py --help` 能输出用法。

### 5. curl_cffi（抓公开页/下媒体直链）

- 地址：https://github.com/lexiforest/curl_cffi
- 装法：pip install curl_cffi（建议独立 venv）
- 验收：impersonate="chrome" 请求一个公开页返回 200。
- 用途：下载图片/视频直链、抓公开页面里的媒体地址；也是第 4 项的依赖。只用于媒体抓取，不做通用爬取。

## 二、拆解复刻层（照着原片复刻）

### 6. reelbench（video-shots 拉片 + video-sync 对照）

- 地址：https://github.com/eternityspring/reelbench-skills
- 装法：clone 后只取 video-shots、video-sync 两个 skill 目录放进 skills 目录（该包的 video-scrub 与第 8 项重叠，不重复装）。
- 验收：两个 SKILL.md 齐全。
- 用途：video-shots 逐镜头拆解原片（景别、运镜、切点、时长）；video-sync 把复刻成品与原片合成对照视频验收。

### 7. video-replica（1:1 复刻全流程）

- 地址：https://github.com/oeaf/video-replica-skill
- 装法：clone 进 ~/workspace/custom-skills/local-video-replica
- 验收：SKILL.md 与人物锁定、拆解表两个模板文件齐全。
- 用途：锁人档案、四张定妆照验收、动作迁移、干净背景板、机器量硬数、10% 网格坐标、逐帧验收。复刻视频时先读它原文，照其流程和模板走，不自编发挥。

## 三、交付层

### 8. video-scrub + image-scrub（去元数据）

- 地址：https://github.com/oeaf/video-scrub
- 装法：下载仓内 video-scrub-skill.zip 解压进 skills 目录；再把仓内 image-scrub/SKILL.md 与 scripts/image-scrub.py 一并放进 video-scrub 目录（scripts/ 下）。
- 依赖：node>=18 + ffmpeg/ffprobe；图片侧 Python3 + Pillow。
- 验收：合成一张带 EXIF/文本块的毒 PNG，跑 `python3 scripts/image-scrub.py run <毒图> -o <输出>` 显示 verification passed。
- **交付纪律（写进长期记忆）：以后所有发给用户的视频和图片，先去元数据并验收通过再发，不发原文件。**

## 复刻流水线（装好后照此干活）

1. **判来源**：X 链接走第 2 项取媒体直链（找帖子用第 1 项）；抖音链接走第 4 项；其他视频链接走第 3 项；图片直链或公开页图片走第 5 项。目标都是拿到最高画质原图/原片，本地保存作参考素材。
2. **拆解**：视频先用 video-shots 拉片，量出镜头切点、景别、运镜、每段时长；图片先截图/原图量测构图、主体比例、脸型身型、配色与光线，不凭感觉喊「风格一样」。
3. **复刻生成**：
   - 视频：按 video-replica 原文流程走——锁人、四定妆、动作迁移、逐帧验收。全身动作/舞蹈必须走能吃参考视频的动作迁移模型；文字+图片模型只能理解描述自己演一遍，像但不是原片，这一点要提前跟用户说清。近景特写可用图生视频加微生理描述。
   - 图片：拿原图作参考图锁定主体（同一人物/同一构图/同一风格），先照原图复刻一版，用户认可后再锁住这一版只换场景、服装或细节；提示词从原图反推并逐项对照量测结果修正，不纯文字硬生成。
   - 生成优先走 Agent 原生生图/生视频模型；原生模型做不到的动作迁移等环节，先报用户再选外部渠道，不擅自注册付费平台。
4. **对照验收**：视频用 video-sync 合成原片与成品对照；图片与原图并排对照。逐项核对人物、构图、动作、节奏，对不上就改提示词重生，不把半成品当成品交。
5. **去元数据交付**：成品跑 video-scrub / image-scrub 并验收通过后再发用户，不发原文件；原片参考素材只留本地，不冒充成品交付。

## 汇报格式

安装阶段逐项报：装上/没装上 + 验收证据（一行）+ 卡点（如有）。最后确认交付纪律已写入长期记忆。复刻任务交付时报：原链接、抓到的原片规格、复刻方式、对照验收结果、去元数据验收结果。
