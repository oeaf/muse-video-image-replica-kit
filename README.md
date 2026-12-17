# muse-video-image-replica-kit

Muse Agent 图片/视频复刻专用套件：给一个链接，抓取原图/原片、拆解分析、1:1 复刻生成、去元数据后交付。只含复刻流水线必需的 8 项技能，不含日报、通用抓取、GitHub 操作等无关内容，也不绑定 Krea 等付费生成平台，生成优先走 Agent 原生生图/生视频模型。

Video & image replication skill kit for Muse agents: fetch the original media from a link (X, Douyin, general video sites), break it down shot by shot, replicate it 1:1, scrub metadata, and deliver.

## 包含什么（8 项）

抓取层——拿到原图/原片：

1. **muse-xkit** — 免登录搜索/读取 X，找帖子和媒体链接
2. **X 帖媒体抓取（FxTwitter 法）** — 免登录取 X 帖全文与图片/视频直链，方法内置在本仓 SKILL.md
3. **yt-dlp** — 通用视频链接下载原片（YouTube、B 站、X 等）
4. **douyin-share-download** — 抖音分享链接下无水印原片
5. **curl_cffi** — TLS 指纹抓公开页、下载图片/视频直链（也是抖音下载的依赖）

拆解复刻层——照着原片复刻：

6. **reelbench（video-shots + video-sync）** — 拉片拆镜头、逐帧分析、成品与原片对照合成验收
7. **video-replica** — 1:1 复刻爆款视频全流程：锁人、四张定妆照、动作迁移、逐帧验收；图片复刻流程见本仓 SKILL.md

交付层：

8. **video-scrub + image-scrub** — 视频/图片交付前去元数据并字节级验收，不发原文件

## 给新 Muse 的用法

把下面这句发给新 Muse，它会按 SKILL.md 逐项安装并验收：

安装这个图片视频复刻套件并逐项验收汇报：https://github.com/oeaf/muse-video-image-replica-kit

直达下载 SKILL.md：https://raw.githubusercontent.com/oeaf/muse-video-image-replica-kit/main/SKILL.md

## 复刻流水线

链接进来 → 判断来源（X / 抖音 / 通用视频 / 图片直链）→ 抓最高画质原图/原片 → 拉片拆解或截图量测 → 按 video-replica 流程或图片复刻流程生成 → 与原片对照验收 → 去元数据 → 交付成品。
