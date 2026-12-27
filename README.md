# 88168/QX — Quantumult X 配置统一仓库

所有 QX 相关的规则、重写脚本、订阅、图标、配置模板统一放这里管理。

## 文件夹地图

| 文件夹 | 放什么 | 引用方式 |
|---|---|---|
| `gz/` | 分流规则（direct/proxy/reject 等 .list） | QX [filter_remote] 引用 raw 链接 |
| `js/` | 重写脚本（.js，英文文件名） | snippet 里 script-path 引用 raw 链接 |
| `snippet/` | 重写片段（.snippet） | QX [rewrite_remote] 引用 raw 链接 |
| `subscription/` | 节点订阅（.txt） | QX [server_remote] 引用 raw 链接 |
| `icon/` | 策略组图标（.png） | QX 策略组 img-url 引用 raw 链接 |
| `config/` | QX 配置模板（.conf） | 导入配置时引用 |

raw 链接格式：`https://raw.githubusercontent.com/88168/QX/main/<文件夹>/<文件名>`

## 现有文件清单（2026-12-27 盘点）

### gz/ 规则
- `direct.list` / `proxy.list` / `reject.list` — 三大分流规则（QX 正在引用，**不要改名/移动**）
- `chen168香色-QX规则-3源修复v3.list` — 香色三源修复规则（现行）
- `chen168香色-QX规则-8源升级版.list` — 旧版
- `huangdou-adblock.snippet` / `huangdou-reject.snippet` — 黄豆去广告（只在 snippet/，gz 重复副本已删）
- `icon/kugou.png` — 酷狗图标（图片二进制无法经连接器搬移，暂留此处；网页手动上传到根 icon/ 后再删）

### js/ 重写脚本（2026-12-27 已与 gz/js 合并，gz/js 重复副本已删，以根目录 js/ 为准）
52pojie.js（吾爱破解签到）、95598.js（国家电网）、Cloudflare.js / CloudflareIP.js 等优选IP系列、ampDache.js、caiyun.js（彩云天气）、chonglian.js / 网络切断重连.js、jrcx.js、kugou_cookie.js / kugou_vip.js（酷狗）、net-lsp-x.js、skip-ad.js（跳开屏广告）、streaming-ui-check.js、switchMode.js

### icon/ 图标
- `kugou.png` — 暂在 gz/icon/（见上），新图标直接放根 icon/

### subscription/ 订阅
暂空。节点订阅现由 daily-nodes 仓库自动生成（subscription-qx.txt），不在此手改；手动订阅以后放这里。

### config/ 配置
暂空。QX 配置模板以后放这里（不含节点口令的模板版）。

## 以后新增怎么放（命名约定）
- 新规则 → `gz/<名字>.list`
- 新重写脚本 → `js/<英文名>.js`（QX 不认中文文件名）+ `snippet/<英文名>.snippet`，snippet 里每处脚本名与 js 文件名对齐
- 新订阅 → `subscription/<名字>.txt`
- 新图标 → `icon/<名字>.png`
- 新配置 → `config/<名字>.conf`
- 加完在对应文件夹 README 里补一行说明；旧路径一旦被 QX 引用就不要删/改名，改新路径先复制、QX 改引用并验证后再清旧的。
