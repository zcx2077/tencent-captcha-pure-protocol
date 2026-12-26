# 腾讯验证码纯协议与点选识别（图标点选 / 文字点选 / 六宫格 / 滑块）

> 腾讯验证码（TCaptcha / 腾讯云验证码）的纯 Python 协议还原与本地识别：不依赖浏览器，不依赖 Node / JS 引擎，不接第三方打码。重点覆盖 **图标点选、文字点选、六宫格语义点选**，同时包含老版 / 新版滑块的纯算与补环境路线。

**关键词 / Keywords**：`腾讯验证码` · `腾讯云验证码` · `TCaptcha` · `Tencent Captcha` · `图标点选` · `文字点选` · `六宫格` · `语义点选` · `icon click` · `word click` · `six-grid click` · `click captcha` · `PoW` · `TDC` · `纯算` · `补环境` · `pure Python` · `ONNX` · `Chinese-CLIP`

## 如果你正在遇到这些问题

- 腾讯图标点选：图例是彩色描边、有固定网格或随机位置，模板匹配总是对不上；淡色图标响应很弱
- 图标点选识别分不低，但整题排序错；诱饵图标把候选池挤满了
- 文字点选：提示字序和返回坐标对不上，或者点位偏几像素就失败
- 六宫格语义点选：六张图选一张，中文短语和画面语义对不上；用传统相似度完全不行
- 请求返回 `errorCode=12`：换了 UA、换了代理还是 12，不知道是 TLS / HTTP 指纹还是频率问题
- 答案明显是对的，却一直返回 `51` 或进第二轮就失败
- `206`、`50`、`9` 这些错误码分不清是 sess 复用、答案错还是风控
- 新版 turing 入口的 PoW、collect、eks、环境字段不知道哪些必须自洽

## 做了什么

### 1. 协议层：纯 Python 链路

- 还原腾讯验证码的 `prehandle → 取图 → PoW → 构造答案 / collect → verify → ticket` 全链路，纯 Python 发起，不跑浏览器。
- 处理新版 turing 与老版接口差异：参数结构、题型下发、PoW 格式、校验字段与返回码语义分开建模。
- PoW、一次性 sess、答案顺序、环境字段与请求头对齐；按错误码区分答案错误、会话复用、HTTP 指纹与信任分拒绝。
- 支持 `纯算` 与 `补环境` 两条路线做对照：同一套协议、不同的 collect / 环境来源，用于单变量定位瓶颈。

### 2. 腾讯图标点选

- 识别链路：提示图例解析 → 候选提取（固定网格 / 随机位置两套）→ 模板 Bank（多尺度、多角度、镜像、有符号局部对比 NCC、二值笔画 Chamfer 身份修正、HSV 饱和度双通道）→ top-k 全局指派。
- 针对腾讯图标特征做的三个关键修正：不使用过度内缩裁切、边缘格点边界复制、补充饱和度通道处理淡色图标。
- 兼容老端点「彩色描边 + 固定网格」与新端点「黑白线稿 + 随机位置」两种题面；候选提取独立切换，不混用。
- 纯 OpenCV + numpy + ONNX，无浏览器；单图 CPU 识别约数秒。

### 3. 腾讯文字点选

- 纯协议 + 本地文字识别；按提示字序输出坐标，支持提示字数变化与候选干扰。
- 对齐新端点题型下发与提交参数，某 turing 文字点选入口小样本实测 **2/2 首发 0 + ticket**（样本仍少，继续扩充）。

### 4. 六宫格语义点选

- 用中文图文匹配模型（Chinese-CLIP ONNX）对 6 个图块与中文短语做语义匹配，纯本地 ONNX 推理，无第三方打码。
- 手写分词与输入构造，6 选 1；8 轮人工真值 **18/18 top-1**，线上综合约 **90%**。

### 5. 滑块（老版 / 新版）

- 老版滑块：纯 Python 还原 TDC 风险控制脚本与上报字段，端到端 **5/5** 拿到 `ticket`。
- 新版 turing 滑块：纯 Python 实现 PoW、缺口定位、答案与校验，多个入口实测首发 `errorCode=0 + ticket`（5 次连测 4 次通过）。
- 定位并验证：`12` 的本质是 TLS / HTTP 客户端指纹不匹配或频率熔断；`51` 是会话 / 身份信任分的前置拒绝；`206` 是一次性 sess 复用。

## 实测结果

| 题型 | 结果 | 说明 |
|---|---|---|
| 图标点选识别 | 8 轮人工真值 **24/24 = 100%**；合成 90 点 **66/90 = 73.3%**（旧管线 58.9%） | 纯本地识别；单图 CPU 约数秒；权重在小样本上调过，换题型需重跑双轨验证 |
| 文字点选 | 某 turing 入口 **2/2 首发 0 + ticket** | 小样本验证链路，持续补样本 |
| 六宫格语义点选 | 人工真值 **18/18 top-1**；线上综合约 **90%** | Chinese-CLIP ONNX 本地推理 |
| 老版滑块 | 端到端 **5/5 通过** | 纯算，拿到 ticket |
| 新版 turing 滑块 | 多入口首发 `0 + ticket`；单入口 5 次连测 **4/5** | 纯算 + 环境字段对齐 |

## 已知边界

- **图标点选端到端受入口信任分限制**：实测部分老入口即使使用官方 SDK 原样提交，也稳定返回 `51`（5/5），属于服务端前置拒绝，与识别、collect 内容、轨迹、环境字段无关；识别层与协议层可独立复用，换到能进判题的入口即可继续验证。
- 六宫格在新版 turing 入口同样受 `51` 信任分限制；部分新入口不下发六宫格题型。
- 图标点选识别权重在 8 轮小样本上调过，换题面 / 换图例风格需要重新跑合成 + 人工双轨验证，不能直接宣称跨题型 100%。
- 文字点选目前样本量小（2/2），不作为大规模通过率结论。
- `12` / `51` / `206` 的边界已用对照实验定位；`51` 不是换 collect、换答案或补 canvas / 字体能解决的，需要真实业务入口与身份 / 出口侧条件。
- 这里只记录思路、架构与指标，**不公开核心代码、密钥、入口 ID、接口参数、环境样本和可直接复用的成品**。

## 相关专题

- [Imperva reese84 纯算](https://github.com/zcx2077/reese84-pure-python)
- [Akamai Bot Manager 纯算](https://github.com/zcx2077/akamai-bot-manager-pure-python)
- [GeeTest 极验纯协议与识别](https://github.com/zcx2077/geetest-captcha-pure-protocol)
- [网易易盾验证码纯协议与识别](https://github.com/zcx2077/yidun-captcha-pure-protocol)
- [京东拼图滑块 PC / M 端](https://github.com/zcx2077/jd-slider-pc-mobile)
- [hCaptcha 协议还原与 hsw 补环境（Steam / Stripe）](https://github.com/zcx2077/hcaptcha-protocol)
- [抖音七神纯算](https://github.com/zcx2077/douyin-qishen-pure-python)
- [抖音滑块 App / Web](https://github.com/zcx2077/douyin-slider-app-web)
- [TikTok 滑块 App / Web](https://github.com/zcx2077/tiktok-slider-app-web)
- [航空航司爬虫](https://github.com/zcx2077/airline-flight-data-crawler)
- [回到主页](https://github.com/zcx2077/zcx2077)

## 技术交流

- QQ：**262076739**（备注 GitHub）
- Telegram：[bibilabu4399](https://t.me/bibilabu4399)
- 可以聊：腾讯点选识别、六宫格语义匹配、PoW / sess 机制、TDC 与环境字段、`12` / `51` / `206` 错误码定位
- 不公开：核心实现代码、密钥、入口 ID、接口参数、环境样本、可直接复用的成品

> 仅用于自有业务或获得授权的安全测试；不提供针对未授权目标的攻击工具。

---

## English

> Pure-Python protocol restoration and local recognition for Tencent CAPTCHA (TCaptcha / Tencent Cloud CAPTCHA) — no browser, no Node / JS engine, no third-party solving service. Focused on **icon click, word click, and six-grid semantic click**, plus pure-calculation and environment-patching routes for legacy / new sliders.

**Keywords**: `Tencent Captcha` · `TCaptcha` · `icon click` · `word click` · `six-grid click` · `semantic click` · `click captcha` · `PoW` · `TDC` · `pure Python` · `ONNX` · `Chinese-CLIP`

### Problems this work addresses

- Tencent icon click: legends are colored outlines on a fixed grid or at random positions, template matching keeps missing; pale icons respond weakly
- Icon-click scores look fine but the final ordering is wrong; decoy icons crowd out the candidate pool
- Word click: returned coordinates do not match the prompt order, or a few pixels off fails
- Six-grid semantic click: pick one of six images for a Chinese phrase; classic similarity metrics fail completely
- `errorCode=12`: still 12 after changing UA or proxy; unclear whether TLS / HTTP fingerprint or rate control
- The answer is clearly right, yet it keeps returning `51`, or fails on the second round
- `206`, `50`, `9` are hard to tell apart: session reuse, wrong answer, or risk control
- On the new turing endpoint, unclear which of PoW, collect, eks, and environment fields must be self-consistent

### What I did

#### 1. Protocol layer: pure Python

- Reconstructed the full `prehandle → fetch images → PoW → build answer / collect → verify → ticket` chain in pure Python, with no browser.
- Modeled new turing and legacy endpoint differences separately: parameter layout, challenge type dispatch, PoW format, verification fields, and return-code semantics.
- Aligned PoW, one-time sess, answer order, environment fields, and request headers; separated wrong answers, session reuse, HTTP fingerprint issues, and trust-score rejection by error code.
- Supported both **pure calculation** and **environment patching** for collect / environment sources, keeping the same protocol to isolate bottlenecks with single-variable comparisons.

#### 2. Tencent icon click

- Recognition: prompt legend parsing → candidate extraction (fixed grid / random positions) → template bank (multi-scale, multi-angle, mirrored, signed local contrast NCC, binary-stroke Chamfer identity correction, HSV saturation dual channel) → top-k global assignment.
- Three Tencent-specific fixes: avoid over-shrinking crops, replicate borders for edge cells, and add a saturation channel for pale icons.
- Handles both legacy "colored outline + fixed grid" and new "black-and-white line art + random positions" layouts with separate candidate extractors.
- Pure OpenCV + numpy + ONNX, no browser; CPU recognition takes a few seconds per image.

#### 3. Tencent word click

- Pure protocol + local text recognition; outputs points in prompt order, handling varying prompt lengths and distractor characters.
- Aligned new-endpoint type dispatch and submission parameters; a small sample on one turing word-click entry passed **2/2 with 0 + ticket on first attempt** (small sample, still expanding).

#### 4. Six-grid semantic click

- Chinese image-text matching model (Chinese-CLIP ONNX) matches six image tiles against a Chinese phrase, fully local ONNX inference with no third-party solving service.
- Hand-written tokenizer and input construction, 6-way classification; **18/18 top-1** on 8 rounds of human ground truth, about **90%** online overall.

#### 5. Sliders (legacy / new)

- Legacy slider: pure-Python reconstruction of TDC risk-control script and report fields; **5/5** end-to-end `ticket`.
- New turing slider: pure-Python PoW, gap localization, answer and verification; multiple entries achieved `errorCode=0 + ticket` on first attempt (4/5 in a 5-run sequence).
- Verified the semantics: `12` is TLS / HTTP client fingerprint mismatch or rate limiting; `51` is a session / identity trust-score pre-rejection; `206` is one-time sess reuse.

### Results

| Challenge type | Result | Notes |
|---|---|---|
| Icon-click recognition | 8 rounds human ground truth **24/24 = 100%**; synthetic 90 points **66/90 = 73.3%** (old pipeline 58.9%) | Pure local recognition; a few seconds per image on CPU; weights tuned on a small sample, re-run dual-track validation for new layouts |
| Word click | One turing entry **2/2 first-attempt 0 + ticket** | Small sample for chain validation; expanding |
| Six-grid semantic click | Human ground truth **18/18 top-1**; about **90%** online | Chinese-CLIP ONNX local inference |
| Legacy slider | **5/5** end-to-end | Pure calculation, ticket obtained |
| New turing slider | First-attempt `0 + ticket` on multiple entries; **4/5** in one 5-run sequence | Pure calculation + environment field alignment |

### Known limits

- **Icon-click end-to-end is limited by entry trust score**: on some tested legacy entries, even the official SDK submitted as-is consistently returns `51` (5/5) — a server-side pre-rejection unrelated to recognition, collect content, trajectory, or environment fields. The recognition and protocol layers can be reused independently on an entry that can enter judging.
- Six-grid is similarly limited by `51` trust score on new turing entries; some new entries do not issue six-grid challenges at all.
- Icon-click weights were tuned on 8 rounds of small-sample ground truth; new layouts / legend styles require re-running synthetic + human dual-track validation and cannot be claimed as cross-layout 100%.
- Word-click sample size is small (2/2), not a large-scale pass-rate claim.
- The boundaries of `12` / `51` / `206` were established by controlled experiments; `51` cannot be fixed by changing collect, answers, canvas, or fonts — it requires a real business entry and identity / egress conditions.
- Only approach, architecture, and metrics are documented here; **core code, keys, entry IDs, endpoint parameters, environment samples, and ready-to-use end products are not published**.

### Related topics

- [Imperva reese84 pure Python](https://github.com/zcx2077/reese84-pure-python)
- [Akamai Bot Manager pure Python](https://github.com/zcx2077/akamai-bot-manager-pure-python)
- [GeeTest pure protocol & recognition](https://github.com/zcx2077/geetest-captcha-pure-protocol)
- [NetEase Yidun CAPTCHA pure protocol & recognition](https://github.com/zcx2077/yidun-captcha-pure-protocol)
- [JD puzzle slider PC / M-site](https://github.com/zcx2077/jd-slider-pc-mobile)
- [hCaptcha protocol & hsw environment patching (Steam / Stripe)](https://github.com/zcx2077/hcaptcha-protocol)
- [Douyin Qishen pure Python](https://github.com/zcx2077/douyin-qishen-pure-python)
- [Douyin slider App / Web](https://github.com/zcx2077/douyin-slider-app-web)
- [TikTok slider App / Web](https://github.com/zcx2077/tiktok-slider-app-web)
- [Airline flight data crawler](https://github.com/zcx2077/airline-flight-data-crawler)
- [Back to profile](https://github.com/zcx2077/zcx2077)

### Technical exchange

- QQ: **262076739** (just mention GitHub)
- Telegram: [bibilabu4399](https://t.me/bibilabu4399)
- Happy to discuss: Tencent click recognition, six-grid semantic matching, PoW / sess mechanics, TDC and environment fields, `12` / `51` / `206` error-code diagnosis
- Not shared: core implementation code, keys, entry IDs, endpoint parameters, environment samples, or ready-to-use end products

> For own business or authorized security testing only; no attack tools for unauthorized targets.
