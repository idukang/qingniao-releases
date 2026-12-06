# 青鸟 · 英语陪读 — 公开发行仓库

> **Qingniao · English Reading Companion**
> 全龄段、零广告、零埋点、断网可用的英语陪读 App（Android）

这个仓库只放**公开发行的东西**：

- 📦 每个版本的安装包 `EnglishReadingCompanion-v*.apk` 与校验文件 `SHA256SUMS.txt`（在 [Releases](../../releases) 里）
- 📚 在线书单 `library-packs.json`（App 里的「🌐 在线书单」从这里读取）
- 📄 这份说明

**这里没有源代码。** 源码在私有仓库，安装包是唯一的分发方式；App 内的自动更新也只查这个仓库的 Releases —— 所以下载、升级都不需要 GitHub 账号。

---

## 一、下载与安装

1. 打开 [Releases](../../releases)，下载最新的 `EnglishReadingCompanion-v2.0.0.apk`
2. 在手机上点开安装；系统提示「未知来源」时，允许浏览器或文件管理器安装应用
3. 首次使用跟读或语音回答时会申请**麦克风权限**，只用于录音与离线识别；拒绝也不影响阅读和查词
4. 装过一次之后就不用再来这里：App 会在设置页「关于与更新」里检查新版本，一键下载安装（核对 SHA-256、包名、版本号与签名）

**校验安装包**（可选，但推荐）：

```bash
sha256sum -c SHA256SUMS.txt
```

或者手动比对 Release 里的 `SHA256SUMS.txt`：每一版都用同一张 Release 证书签名，可以覆盖安装、学习记录不丢。

系统要求：Android 7.0（API 24）及以上；华为 / 荣耀 / 小米 / OPPO / vivo / 三星等没有 Google 服务的手机也能用。

---

## 二、这个 App 是什么

| | |
| --- | --- |
| 🔤 **零基础启蒙** | 48 个国际音标（口型要领 + 常见误区，0.7x 慢速）、24 张生存口语卡 |
| 📚 **分级书库** | 18 篇 Starter–C1 原创分级文章，CEFR 等级筛选，逐句中英对照与讲解 |
| 🔊 **点读与朗读** | 点句朗读、跟读录音对比、单句循环、六档语速、英美音；英文用打包在安装包里的离线神经音色 |
| 🗣️ **对话练习** | 9 个离线情景 + 三个动画陪练角色；离线语音识别、可随时打断；也支持自备 AI 接口 |
| 🧩 **句型闯关** | 6 关 60 句（Starter–C1），词块拼句、宽容听写、盲听、单句循环 |
| 🔎 **分步精读** | 一句话拆成成分块，逐词跟着语音点亮，点哪块读哪块 |
| 🎯 **每日目标** | 5 / 10 / 15 / 20 分钟可选，只算真的在学的时间，连续达标与成长计数 |
| 🌐 **在线书单** | 匿名只读下载精选文章包，下载后完全离线可读 |
| 💾 **备份恢复** | 导出 / 导入学习数据 JSON，导入前校验、可一键撤销 |
| 👑 **青鸟 Pro** | 可选的离线激活码会员：外教对话不限轮数、全部 6 关、导入文章不限、记忆本与备份 |

核心阅读（书库、点读、查词、生词本、读后问答）**永久免费**，没有广告，没有“不升级就锁死”。

---

## 三、隐私承诺

- **录音不上传**：语音识别与英文朗读都在手机本地完成（SenseVoiceSmall + Silero VAD / Supertonic 模型随包分发），音频不出手机。
- **没有广告、没有统计、没有埋点**，不读取通讯录、短信、相册、位置。
- **默认完全离线**：书库、词库、情景对话都打包在安装包里。
- **只有两类可选联网，都要你主动点**：
  1. 「🌐 在线书单」：一个匿名只读 HTTPS GET —— 不带 Cookie、不带 Referer、不加自定义请求头，URL 里没有账号、设备号、激活码或学习记录；
  2. 你自己配置的 AI 接口 / 联网查词（不填、不点就不会发出）。
- **「🔒 纯离线隐私模式」**：设置里一键打开，所有可选联网（在线书单、联网查词、更新检查、在线激活校验）全部拦下，本地功能全部照常。
- **Pro 激活码默认只在本机验签**（ECDSA P-256，公钥在 App 内）。若启用了可选的设备绑定校验，只发送激活码与本机随机 ID（不是 IMEI / Android ID / 手机号），结果缓存 7 天，断网照常可用。
- 权限只有：麦克风、网络、前台服务（耳机后台连麦）、通知、安装未知应用。

---

## 四、许可与致谢

App 代码与原创内容以 **MIT** 许可发布；第三方内容按其各自许可使用，在此致谢：

- **[wy51ai/edulab](https://github.com/wy51ai/edulab)** — **Apache-2.0**：分步精读的交互设计参考（进度点、上一步 / 下一步、字幕随音频高亮）。
- **[byoungd/up](https://github.com/byoungd/up)** — **CC BY-NC 4.0 / MIT**：撤梯子阅读、CEFR 定级、主动回忆、卡壳修复的方法论参考。
- **[pretzelai/openlingo](https://github.com/pretzelai/openlingo)** — **MIT**：CEFR 分级词库（A1–B2 的等级 / 词性 / 词频）与记忆本的产品灵感。
- **[Lucian UX/UI Prompt](https://github.com/Seokwoooo/lucian-uxui-prompt)** — **MIT**：语音光球、阅读聚焦、滑动胶囊等交互风格。
- **[Sherpa-ONNX](https://github.com/k2-fsa/sherpa-onnx)** — **Apache-2.0**，以及 **SenseVoiceSmall**、**Silero VAD**、**Supertonic** 模型：离线语音识别与英文神经音色（模型文件按各自上游许可随包分发）。
- **[AndroidX](https://developer.android.com/jetpack/androidx)** — **Apache-2.0**：仅使用 `androidx.core` 的 `FileProvider`，用于应用内更新。

本项目只借鉴上述项目的思路、方法与部分开放数据，界面、题库、文案与代码均为自行实现，没有引入其云端或埋点依赖。

---

## 五、在线书单格式

`library-packs.json` 由 App 的「🌐 在线书单」读取。结构如下（App 会按上限裁剪，坏数据直接丢掉）：

```json
{
  "version": 1,
  "updated": "2026-12-05",
  "packs": [
    {
      "id": "daily-a1-a2",
      "title": "Everyday English",
      "titleZh": "日常英语",
      "level": "A1",
      "emoji": "☕",
      "desc": "点单、问路、寒暄",
      "passages": [
        {
          "title": "At the Coffee Shop",
          "titleZh": "在咖啡店",
          "emoji": "☕",
          "minutes": 4,
          "cefr": "A1",
          "goal": "学会点单和结账的常用句",
          "sentences": ["Good morning! What can I get for you?", "..."],
          "zh": ["早上好！您想要点什么？", "..."],
          "notes": ["点单万能句", "..."],
          "qa": [
            {
              "q": "What does the customer order?",
              "qZh": "顾客点了什么？",
              "groups": [["A"], ["medium"], ["latte"]],
              "zhGroups": [["一杯"], ["中杯"], ["拿铁"]],
              "answer": "A medium latte.",
              "answerZh": "一杯中杯拿铁。"
            }
          ]
        }
      ]
    }
  ]
}
```

限制：最多 60 个书单、每包 40 篇、每篇 40 句、单句 600 字符；每篇至少 3 句才会被接受。

---

## 六、问题与反馈

- 安装、更新、激活码问题：在本仓库 [Issues](../../issues) 留言，附上 App「设置 → 运行诊断 → 复制脱敏诊断信息」的内容（只含版本、引擎状态与记录条数，不含生词、文章、密钥或激活码）。
- 在线书单内容有错 / 想投稿：同样在 Issues 里带 `library-packs.json` 的片段说明。
