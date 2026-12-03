# 知乎（zhihu）

实现：`multipub/platforms/zhihu.py`（适配器）、`zhihu_api.py`（Web 接口、图床上传、OSS 签名）、
`zhihu_html.py`（Markdown → 知乎 HTML）。

- **登录**：浏览器（patchright）打开登录页，人扫码或输手机号，拿到 `z_c0` cookie 后保存登录态。
- **发布**：**不开浏览器**，用登录文件里的 cookie 直接调知乎网页版自己用的接口（cookie + `x-xsrftoken`，
  不做 `x-zse-96` 签名）。接口和请求体参考了 zhihu_obsidian（0BSD）、KrisTHL181/zhihu-cli（MIT）、
  BAIGUANGMEI/zhihu-cli（Apache-2.0）的公开代码，multipub 里是独立实现。

> **以下全部未在真实账号上验证。** 第一次使用前请按文末「先用小号验证」清单走一遍。

## 支持的内容类型

| kind | 发成 | 说明 |
|---|---|---|
| `article` | 专栏文章 `https://zhuanlan.zhihu.com/p/<id>` | Markdown 正文、本地/远程图片、封面、话题、创作声明、专栏、目录；可只存草稿 |
| `note` | 想法 `https://www.zhihu.com/pin/<id>`（默认） | 纯文本 + 最多 9 张图 |
| `note` + `as: article` | 专栏文章 | 正文按 Markdown 渲染，`images` 依次放在文末 |
| `video` | ✘ | 自动跳过（v1 不支持，知乎视频没有可用的公开接口参考） |

## 清单字段

通用字段可写在顶层，也可在 `platforms.zhihu` 下覆盖：

| 字段 | 文章 | 想法 |
|---|---|---|
| `title` | 必填，≤100 字 | 可选（接口会带上，页面上不一定显示） |
| `body` / `body_file` | Markdown（规则见下文） | 纯文本，一行一段，空行去掉 |
| `images` | 正文里没引用到的图片依次追加在文末 | 最多 9 张 |
| `cover` | 文章题图 | 忽略（警告） |
| `tags` | 话题，尽力匹配前 3 个；匹配不到只警告。没有同名话题时只采用名字互相包含的联想结果（如「徒步」→「徒步旅行」，message 里会说明），不相干的不加 | 默认忽略；`tags_in_text: true` 时以 `#话题#` 文本附在正文末尾 |
| `ai_generated` | `true` 且没写 `statement` 时，创作声明为「包含 AI 辅助创作」 | 不生效（警告） |
| `schedule` | 定时发布，窗口为**未来 31 分钟 ～ 48 小时**（见「定时发布」）；不能和 `draft: true` 同时用 | 不支持（报错） |

平台私有参数（`platforms.zhihu` 下）：

| 参数 | 默认 | 适用 | 说明 |
|---|---|---|---|
| `as` | note → `pin`；article → `article` | note | `pin` 发想法；`article` 发文章。长文（kind: article）只能是 `article` |
| `draft` | `false` | 文章 | `true` 只存草稿、不发布，返回编辑页链接，由你手动点「发布」。想法没有草稿箱，设了会报错 |
| `statement` | 跟随 `ai_generated` | 文章 | 创作声明：`none` / `ai`（包含 AI 辅助创作）/ `spoiler`（包含剧透）/ `medical`（包含医疗建议）/ `fiction`（虚构创作）/ `finance`（包含理财内容） |
| `column` | 无 | 文章 | 发到自己的专栏：专栏 id（`c_1234567890`）或专栏链接 |
| `toc` | `false` | 文章 | 开启文章目录 |
| `tags_in_text` | `false` | 想法 | 把 `#话题#` 追加到正文末尾（是否会变成真正的话题未验证） |

```yaml
platforms:
  zhihu:
    draft: false
    statement: ai
    column: c_123456789
```

本地图片的相对路径按 **`body_file` 所在目录** 解析，找不到再按 `post.yaml` 所在目录；支持中文、空格（Markdown 里写
`![](<我的 图.png>)`，直接写 `![](我的 图.png)` 也认）、`file:///` 和绝对路径。

**Obsidian 笔记**：`![[图.png]]`、`![[附件/图.png|300]]`（宽度忽略）这种嵌入写法也当图片上传。和 Obsidian 一样按库查找：
往上找到含 `.obsidian` 文件夹的库根目录，先按相对库根目录的路径找，再在整个库里按文件名找（广度优先、越浅越优先，
最多 6 层、3000 个目录，跳过隐藏目录）；认不出库根目录时只在 Markdown / `post.yaml` 所在目录和它们的上一层里找，
不会翻遍整个用户目录挑中同名的别的图。`![[某篇笔记]]` 这种嵌入笔记知乎没有对应写法，`validate` 会报错（否则会原样当
文字发出去）。

### config.toml 可调项（`[platforms.zhihu]`）

| 键 | 默认 | 含义 |
|---|---|---|
| `write_interval` | `2.0` | 两次写请求（建草稿、登记图片、发布……）之间至少间隔的秒数；知乎风控对频率敏感，不建议调小，**最低 1 秒**（配得更小也按 1 秒） |
| `image_timeout` | `90` | 每张图片等待知乎处理完成的最长秒数 |

## validate() 检查的限制

| 项 | 规则 | 级别 |
|---|---|---|
| kind | `video` 不支持 | error |
| `as` | 只能 `pin` / `article`；长文不能 `as: pin` | error |
| 定时（文章） | 早于现在 + 31 分钟、晚于现在 + 48 小时；和 `draft: true` 同时设置 | error |
| 定时（文章） | 早于现在 + 40 分钟（传图耗时后可能不够） | warning |
| 定时（想法） | 设置了 `schedule` | error |
| 文章标题 | 必填，≤100 字 | error |
| 文章正文里的本地图片 | 文件必须存在；不支持 `data:` 内嵌图 | error |
| 文章的 `images` | 文件必须存在（想法的图片由通用校验检查） | error |
| 正文里的原始 HTML `<img>` | 不会上传到知乎图床（`*.zhimg.com` 的除外），可能显示不出来，请改用 `![](路径)` | warning |
| 正文里认不出来的嵌入 | `![[某篇笔记]]`、`![说明](不是图片的东西)` 会原样当文字发出去 | error |
| 图片格式 | `.jpg .jpeg .png .gif .webp .bmp`；webp/bmp 自动转 JPEG | error |
| GIF | 动图只保留第一帧（转成 JPEG） | warning |
| 创作声明 | 只能是上表 6 个值；与 `ai_generated` 冲突时以 `statement` 为准 | error / warning |
| 专栏 | 写了 `column` 但为空 | error |
| 话题 | 超过 3 个只取前 3 个；文章没有话题 | warning |
| `draft` + 声明/专栏 | 只存草稿时声明和专栏不会生效 | warning |
| 想法图片 | ≤9 张 | error |
| 想法 `draft: true` | 想法没有草稿箱 | error |
| 想法正文 | 超过 1000 字（上限未知） | warning |
| 想法 cover / tags / ai_generated | 不生效 | warning |
| 布尔参数 | `draft` `toc` `tags_in_text` 必须是 true/false | error |
| 未知参数 | 拼写错误等 | warning |

## Markdown → 知乎 HTML

用 mistune 3 解析成语法树后自己渲染（`zhihu_html.render_article`）：

| Markdown | 知乎 HTML |
|---|---|
| 开头的 YAML front matter（`---` … `---`） | 丢弃 |
| 开头唯一的 `# 一级标题`（或与 `title` 相同） | 丢弃（标题是单独字段） |
| 其余标题 | 正文里**最浅的一级** → `<h2>`，次一级 → `<h3>`，更深 → `<p><b>…</b></p>`（知乎只有两级标题） |
| 段落里的单个换行 | 拆成多个 `<p>`（知乎一行一段）；粗体 / 斜体 / 删除线 / 链接**里面**的换行写成 `<br/>`，不拆段（否则标签交错） |
| `**粗**` / `*斜*` / `~~删~~` / `` `代码` `` | `<b>` / `<i>` / `<del>` / `<code>` |
| 代码块 | `<pre lang="python">…</pre>` |
| 表格 | `<table data-draft-node="block" data-draft-type="table" data-size="normal" data-row-style="normal"><tbody>`，表头行放进 tbody（保留 `<th>`） |
| `$公式$` / `$$公式$$` | `<img eeimg="1|2" src="//www.zhihu.com/equation?tex=…">` |
| 脚注 `[^1]` | `<sup data-text data-url data-draft-type="reference" data-numero>`，脚注列表去掉（知乎自动生成「参考」） |
| 图片 | 先传到知乎图床，再写成带 `data-rawwidth / data-original-src / data-watermark-src …` 的 `<img>`；`![]()` 空地址丢掉 |
| Obsidian `![[图.png]]`、路径带空格的 `![说明](a b.png)` | 同上（CommonMark 不认它们，会被当成普通文字，这里单独识别；代码里的不算） |
| 链接 | `<a href>`（`javascript:` 等改成 `#`） |
| 原始 HTML | 原样保留，HTML 注释去掉 |

## 图片

1. 读本地文件，或**下载**正文里的远程图片（http/https，≤20MB，不带知乎 cookie）。已在 `*.zhimg.com` 的图片直接引用。
   远程图片没有用 `zhuanlan.zhihu.com/api/uploaded_images`（服务端抓取）接口，统一走下面的上传流程，少一个未验证接口。
2. JPEG / PNG 原样上传（手机的 Ultra HDR / 深度图照片 Pillow 识别为 MPO，也按 JPEG 原样上传）；WebP、BMP、GIF（第一帧）
   等先按 EXIF 方向把像素转正，再用 Pillow 转成 JPEG（转码不保留 EXIF）。`data-rawwidth / rawheight` 按显示方向记
   （EXIF 旋转 90° 的竖拍照片宽高互换）。超过约 1.8 亿像素的图片（Pillow 的解压炸弹保护）报 `validation`。
3. `POST https://api.zhihu.com/images {"image_hash": md5, "source": "article"|"pin"}`：
   `state=1` 知乎已有，跳过上传；`state=2` 用返回的临时凭证 `PUT https://zhihu-pics-upload.zhimg.com/<object_key>`，
   阿里云 OSS v1 签名（bucket 是 `zhihu-pics`），签名头包含 `x-oss-date`、`x-oss-security-token`、`x-oss-user-agent`。
4. 传完图床后 `PUT https://api.zhihu.com/images/<id>/uploading_status {"upload_result": "success"}` 通知知乎（网页编辑器也这样做）。
   不发这一步，图片会一直停在 `status=init`，直到超时。
5. 轮询 `GET https://api.zhihu.com/images/<id>` 直到 `status=success`（每 1.5 秒，最多 `image_timeout` 秒）。
   `state=1` 的图如果还是 `init`（以前传完没通知），补发一次第 4 步的通知。
6. 同一次任务里相同的图片只上传一次。

## 登录

```
mpub login zhihu --account main               # 默认弹出浏览器窗口：扫码或手机号登录
mpub login zhihu --account main --headless    # 无头：扫上报的二维码图片
mpub check zhihu --account main
```

1. 已有登录文件、`GET /api/v4/me` 正常、有 `_xsrf` cookie、且没有待完成的风控验证（见第 4 条）→ 直接返回「已登录」
   （要换号先删除登录文件）。登录有效但**缺 `_xsrf`**（手动放的只有 `z_c0` 的文件，或上次登录时首页没打开）：
   `/me` 照样正常、写接口却会被拒，所以这时带着现有登录态打开知乎首页补齐 cookie，**不用重新扫码**。
2. 否则打开 `https://www.zhihu.com/signin`。登录页自己请求二维码接口（`/api/v3/account/api/login/qrcode`）时，
   拦截返回的 `link` 重新生成二维码 PNG（`<数据目录>/qrcode/zhihu-<账号>.png`）并上报 `qrcode` 事件；
   8 秒内没拦到就截取二维码区域（或整页）作为替代。二维码刷新会再次上报。
3. 等到 `z_c0` cookie 出现（扫完码马上关掉窗口也算：cookie 还在浏览器上下文里，会另开一个页面补齐首页 cookie；
   还没扫码就关掉窗口则立即报「浏览器窗口已关闭」）。最长等待 = 本次任务的总超时（`ctx.timeout`，即 `--timeout` 或 `timeouts.login` − 30）
   − 45 秒，从任务开始算（默认 300 → 270 → 225 秒），留出收尾时间，免得扫完码被 worker 的总超时打断。
   一拿到 `z_c0` 就先把 `storage_state` 存到 `<数据目录>/accounts/zhihu/<账号>.json`，再打开一次首页补齐
   `_xsrf` / `d_c0`（等 2 秒，没有 `_xsrf` 再最多等 5 秒）并覆盖保存，然后用接口校验一次；首页刷新慢或任务超时也不会
   白扫一次码。最后仍没有 `_xsrf` 时，结果里会提示再运行一次 `mpub login`（不用重新扫码）。
   登录浏览器的 User-Agent 记到 `accounts/zhihu/<账号>.ua.txt`（无头模式的 `HeadlessChrome` 改回 `Chrome`），
   之后发布请求沿用它，让登录和发布看起来是同一个浏览器；没有这个文件就用内置的 Windows Chrome UA。
4. **风控验证**：发布或检查时遇到 40352，验证页地址会记到 `accounts/zhihu/<账号>.verify.txt`；
   下次 `mpub login zhihu`（有头）会**带着现有登录态**打开验证页，你完成验证、页面离开验证页后自动保存。
   打开前仍先调一次 `/me`：登录已失效 → 改成正常扫码登录；`/me` 也被风控 → 用这次返回的新验证页地址
   （旧地址里的 `session` 可能已过期）；`/me` 正常也照样打开验证页（读接口正常不代表发布接口已放行，
   已放行的验证页会自动跳走，立即完成）。**无头模式**下验证页 20 秒内没自动放行就返回
   `needs_action` / `risk_control`（`url` 是验证页），提示去掉 `--headless` 重来，不会傻等到超时。
   之后任何一次发布成功（含只存草稿）都会删掉这个文件。

登录文件也可以手动放：`storage_state` 格式、浏览器插件导出的 cookie 列表，或 `{"z_c0": "...", "_xsrf": "..."}` 都能读
（UTF-8，可带 BOM）；需要开浏览器（过风控验证、补 `_xsrf`）时会先转换成浏览器能用的格式。

`mpub check` 调 `GET /api/v4/me?include=is_bind_phone`，返回用户名、是否绑定手机、`z_c0` 剩余天数；登录文件里没有
`_xsrf` 时在结果里提示运行 `mpub login` 补齐。

## 发布流程与返回

**文章**：`GET /me` → 上传正文图片、追加图片、封面 → `POST zhuanlan/api/articles/drafts` →
`PATCH zhuanlan/api/articles/<id>/draft`（标题、正文、目录）→ 封面另一次 PATCH（`titleImage`）→
话题（`GET zhuanlan/api/autocomplete/topics` + `POST zhuanlan/api/articles/<id>/topics`）→
`draft: true` 到此为止 → `submit_started` → `POST www/api/v4/content/publish`（`action: article`，
`pc_business_params` 是用 `json.dumps` 生成的 JSON **字符串**，`traceId` = `<毫秒>,<uuid4>`）→
`GET zhuanlan/api/articles/<id>` 确认（`state: published` 才算查到；草稿、等定时的文章返回 404）。
以前用的 `www/api/v4/articles/<id>` 现在要 `x-zse-96` 签名，已发布的文章也返回 403，2026-12-03 起不再用。

**想法**：`GET /me` → 上传图片（`source: pin`）→ `POST www/api/v4/content/drafts {"action":"pin"}` →
`submit_started` → `POST www/api/v4/content/publish`（`action: pin`，`hybrid.html` + `media.medias`）→
`GET www/api/v4/pins/<id>` 确认（这个接口现在要不要签名没核对过；被拒时只记一条警告，以发布接口的结果为准）。

所有写请求带 `x-xsrftoken`（`_xsrf` cookie）、`x-requested-with: fetch`、对应的 `Origin` / `Referer`，
彼此至少间隔 `write_interval` 秒。图片上传失败不会留下草稿（先传图再建草稿）。

| 结果 | status | url | 说明 |
|---|---|---|---|
| 文章发布成功且能查到 | `published` | `https://zhuanlan.zhihu.com/p/<id>` | 话题/封面没加上会在 message 里提示 |
| 文章发布成功但暂时查不到 | `submitted` | 同上 | 可能在审核中 |
| 只存草稿 | `draft` | `https://zhuanlan.zhihu.com/p/<id>/edit` | 声明 / 专栏需在编辑页发布时自己选 |
| 文章定时发布被接受（`code=0`） | `scheduled` | `https://zhuanlan.zhihu.com/p/<id>`（到点后才能打开） | 查草稿核对定时时间；message 里有定时时间和编辑页链接 |
| 定时发布被接受，但草稿上没有这个定时 | `failed` / `unknown_outcome` | 编辑页链接 | 不重发，先去编辑页确认 |
| 知乎拒绝定时发布（`code≠0`） | `failed` / `platform_error` | 编辑页链接 | 内容在草稿箱 |
| 点发布前发现离定时已不足 31 分钟（传图太久） | `failed` / `validation` | 编辑页链接 | 没调发布接口，内容在草稿箱；调整 `schedule` 后可安全重发 |
| 知乎明确拒绝发布文章（`code≠0`，或 HTTP 4xx 且不是登录失效 / 风控） | `failed` / `platform_error` | 编辑页链接 | 内容已在草稿箱，可修改后手动发布 |
| 文章发布接口返回 200 但没有 `code` | 响应里带文章 id 且能查到 → `published`；否则 `failed` / `unknown_outcome` | 编辑页链接 | 不会拿草稿 id 去查（草稿和文章同一个 id，查到草稿不代表已发布） |
| 想法发布成功 | `published` / `submitted` | `https://www.zhihu.com/pin/<id>` | 没拿到 id 时 `submitted` 且无链接 |
| 想法被拒绝 | `failed` / `platform_error` | — | |

### 定时发布（文章）

清单里写 `schedule: "2026-12-04 20:00"`（本地时间）。规则来自 2026-12 对网页编辑器的抓包和前端代码：

- **窗口**：不早于「当前分钟 + 31 分钟」，不晚于现在 + 48 小时（编辑器提示文字是「未来 30 分钟 ～ 48 小时」，实际按 31 分钟判断）。`validate` 按这个窗口报错；早于现在 + 40 分钟给警告。传图、建草稿之后、点发布之前会再核一次，不够 31 分钟就停在草稿、不调发布接口。
- **请求**：还是 `POST www/api/v4/content/publish`，只多两处字段（都是 epoch 秒）：`data.schedule = {"publishAt": <秒>}`，以及 `pc_business_params` 里的 `publish_at`。
- **核对**：到点之前文章还是草稿，查文章接口 404，所以改查草稿 `GET zhuanlan/api/articles/<id>/draft`（不要求 `x-zse-96` 签名）：`state: draft` 且 `schedule.publish_at` 等于定时时间才报「已核实」。（定时列表 `zhuanlan/api/articles/my_drafts?include=$.data[*].schedule` 要签名，用不了。）
- **结果**：`code=0` 且核实 → `scheduled`；草稿接口查不了（如风控）→ 仍报 `scheduled`，message 提示去创作中心确认；草稿上没有这个定时 → `unknown_outcome`（不重发）；草稿已是发布状态 → `published`。没有 `code` 的响应按 `unknown_outcome` 处理。
- 网页编辑器里开了定时后「投稿至问题」不可用；想法的定时只在 App 上有，multipub 不支持。
- **真实账号验证（2026-12-03）**：16:05 用 multipub 发出、定时 16:42 的测试文章，返回 `scheduled`（草稿上的定时核对一致），16:42:13 按时发布（`zhuanlan/api/articles/<id>` 的 `state` 变成 `published`）。

### 错误映射

| 情况 | status / error_code |
|---|---|
| 没有登录文件、没有 `z_c0`、`z_c0` 过期、HTTP 401、`ERR_TICKET_NOT_EXIST`、被跳到登录页 | `needs_action` / `login_required` |
| 登录文件里没有 `_xsrf`，写接口返回 403 | `needs_action` / `login_required`（提示运行 `mpub login` 补齐，不用重新扫码） |
| HTTP 403 + `error.code=40352`（验证页地址写进 message）、`zh-zse-ck` 挑战、HTTP 429 | `needs_action` / `risk_control` |
| 发布前网络错误、5xx、图片处理超时 | `failed`（可重试） |
| 发布请求已发出后超时 / 断网 / 5xx / 返回无法识别 | `failed` / `unknown_outcome`（**先去知乎确认，不要直接重发**） |
| 建草稿之后出错 | 错误信息末尾带「草稿已保存：<编辑页链接>」（结果未知时是「文章编辑页：<链接>」），结果的 `url` 也是编辑页链接（风控时是验证页） |
| 话题搜索 / 添加被风控（40352、429）或接口报错 | 只在 message 里警告，**继续发布**（登录失效除外：直接中止） |
| 正文引用的图片找不到、远程图片下载失败（HTTP 非 200）或超过 20MB、文件不是图片、分辨率过大 | `failed` / `validation` |

发布接口只调用一次，绝不自动重试。发布结果不是干净的成功时（被拒、结果未知、没拿到 id），发布接口的原始响应会存成
`<数据目录>/runs/<本次运行>/zhihu/zhihu-publish-response.txt`，路径在结果的 `evidence` 里（响应里没有 cookie）。
发布全程不开浏览器，所以没有截图；登录失败/超时会截图。

## 模拟测试

`tests/sim/test_sim_zhihu.py` 用真实 CLI（`mpub publish / login / check`）跑本地仿真（`tests/sim/zhihu/`）：接口经
`httpx.MockTransport`（cookie / `x-xsrftoken` 校验、40352、401、草稿 / 话题 / 图片登记 / OSS 签名独立校验 / 轮询 / 发布
请求体校验、作者能查到自己的草稿），登录页经真 Chromium（页面自己请求二维码接口并轮询、扫码后 Set-Cookie `z_c0`、首页下发
`_xsrf`、验证页）。覆盖：文章（中文 / 空格路径、远程图、封面、话题、声明、目录、Obsidian 库）、想法 9 图、只存草稿、查重与
`--force`、登录过期（含中途过期）、平台拒绝、风控、502 / 读超时 / 无法识别的响应（结果未知且不拿草稿 id 去确认）、图片
处理超时、OSS 403、慢网络、扫码登录 / 二维码刷新 / 截图兜底 / 关窗口、风控验证（无头卡住时 20 秒内返回）、缺 `_xsrf`、
SIGTERM 中断（无孤儿进程、记录与查重正确）。仿真只能按开源实现推断的接口行为来搭，**不能代替真实账号验证**。

## 已知风险

- **接口随时可能改**：知乎若开始在写接口上强制 `x-zse-96` 签名，发布会失败（多半表现为 403 或 `code≠0`）。
  知乎对缺签名的典型回复是 `10003 请求参数异常，请升级客户端后重试`，multipub 会在错误信息里提示这一点。
  备选方案：移植 KrisTHL181/zhihu-cli（MIT）的 `zse.py` 签名，或改成打开编辑页点「发布」的浏览器兜底（尚未实现）。
- **风控**：知乎对请求频率、新设备、异地 IP 敏感。一个账号一天发几篇以内、不要多账号共用一个 IP；出现 40352 按提示过验证。
- **账号要求**：没绑定手机号的账号通常不能发布（`mpub check` 会提示）。
- **审核**：「发布成功」不代表已公开，可能在审核中（返回 `submitted`）。
- **AI 内容**：知乎创作声明有「包含 AI 辅助创作」；AI 生成的内容请设 `ai_generated: true` 或 `statement: ai`。
- **登录文件是明文 cookie**，等同账号密码，不要提交到仓库或发给别人。
- 发布时不会把服务器刷新的 cookie 写回登录文件；登录过期后重新 `mpub login` 即可。
- 同一条内容在两个终端（或技能重试）几乎同时 `mpub publish`：查重在拿账号锁之前，想法几秒就发完，第二个进程等到锁后
  会再发一次（核心问题，见 `tests/sim/test_sim_zhihu.py::test_concurrent_runs_publish_once`，未修复前请勿并发重复运行）。
- `draft: true` 或被拒绝后重跑会再建一篇新草稿，旧草稿留在草稿箱里，需要手动删除。

## 未在真实账号上验证

下表各项大多**没有在真实账号上逐一核对**，置信度沿用调研时的判断。

> **真实账号实测（2026-10-25）**：专栏文章发布在真实账号上走通过：登录检查、CSRF、创建草稿、写草稿正文、图片上传（传完图床要通知知乎，见上文「图片」）、话题（有同名话题时挂上，没有同名时换成最接近的，可能是书籍，如「量化投资」→「量化投资（书籍）」）、专栏收录（`GET /api/v4/columns/<id>/items` 核实）、发布。
> 发布后用 `www.zhihu.com/api/v4/articles/<id>` 核对会被要求请求签名（HTTP 403）；改用 `zhuanlan.zhihu.com/api/articles/<id>` 能读到正文（2026-12-03 起 multipub 发布后的核对也改用它）。表格单元格里的加粗发出后不保留。

置信度说明：高 = 多个 2026 年仍在维护的项目一致；
中 = 单一来源或各项目写法不一；低 = 来源自己也标注不稳定，或 multipub 推测。

| 项 | 接口 / 选择器 | 置信度 |
|---|---|---|
| 登录检查 | `GET https://www.zhihu.com/api/v4/me`（`include=is_bind_phone` 字段） | 高（字段：中） |
| CSRF | 请求头 `x-xsrftoken` = cookie `_xsrf`；写接口不需要 `x-zse-96` | 高（两个独立客户端） |
| 创建文章草稿 | `POST https://zhuanlan.zhihu.com/api/articles/drafts` → `id` | 高 |
| 写草稿正文 | `PATCH https://zhuanlan.zhihu.com/api/articles/<id>/draft` | 高 |
| 封面 | 同一 PATCH，`titleImage` = 图片 `original_src`，`isTitleImageFullScreen: false` | 中 |
| 话题 | `GET zhuanlan/api/autocomplete/topics` + `POST zhuanlan/api/articles/<id>/topics`（zhihu_obsidian 自己标注「不可用」） | 低 |
| 图片方向 | 原样上传的 JPEG 带 EXIF 方向时，知乎图床 / 页面是否按 EXIF 转正（浏览器会；`data-rawwidth/height` 按显示方向写） | 低 |
| 段内换行 | 标签内部的换行写成 `<br/>` 后知乎是否保留（zhihu_obsidian 的做法） | 中 |
| 发布 | `POST https://www.zhihu.com/api/v4/content/publish`，`action: article / pin`，请求体字段合并自三个项目 | 中高 |
| `pc_business_params` 的具体键 | 含 `title` / `content`、`commercial_report_info` 等 | 中 |
| 专栏 | `data.column = {"column": ["c_…"]}`，并去掉 `pc_business_params.column` | 低 |
| 创作声明 | `creationStatement.disclaimer_type`；无声明时 `disclaimer_status` 用 `close`（另一项目写 `closed`） | 中 |
| 发布结果 | `data.result` 是 JSON 字符串，id 在 `publish.id` 或 `id` | 中高 |
| 发布后确认 | 文章 `GET zhuanlan/api/articles/<id>`（2026-12-03 实测：已发布的 200 + `state: published`，已删除的 404，不要签名）；想法 `GET www/api/v4/pins/<id>` | 文章高 / 想法中 |
| 想法草稿 | `POST https://www.zhihu.com/api/v4/content/drafts {"action":"pin"}` → `data.content_id` | 高 |
| 想法图片 | `media.medias[].image{url, originalUrl, watermark, watermarkUrl, width, height}` + `hybrid.html` 里的 `<img>` | 中高 |
| 想法上限 | 9 张图（来自 MultiPost 注释）、正文 1000 字（multipub 猜测，只警告） | 低 |
| `#话题#` 文本是否变成话题 | `tags_in_text` | 低 |
| 图片登记 / 上传 / 轮询 | `POST api.zhihu.com/images` → OSS `PUT zhihu-pics-upload.zhimg.com/<key>`（bucket `zhihu-pics`）→ `GET api.zhihu.com/images/<id>` | 高 |
| 文章里 `<img>` 地址 | 用 `original_src` + 扩展名（同 zhihu_obsidian）；想法里直接用 `src`（同 KrisTHL181） | 中 |
| GIF | 不走分片上传，转成静态 JPEG | —（有意简化） |
| 风控 | 403 + `error.code=40352` + `error.redirect` | 中高 |
| 登录页二维码 | 拦截 `/api/v3/account/api/login/qrcode` 返回的 `link`；截图兜底选择器 `.Qrcode-img`、`.Qrcode-content img`、`img[alt*='二维码']` | 中（接口）/ 低（选择器） |
| 登录完成判定 | 出现 `z_c0`；带旧登录态过验证时以离开 `/account/unhuman` 为准 | 高 / 低 |
| Markdown 方言 | 标题、表格、代码、公式、脚注的 HTML 写法（zhihu_obsidian、Linwei-Chen、Wechatsync 一致） | 中高 |
| 删除线 `<del>`、`<ol start>` | 知乎是否保留未知 | 低 |

## 先用小号验证

正式使用前，用一个不重要的、已绑定手机的账号按顺序确认：

1. `mpub login zhihu --account test`：二维码 PNG 是否能扫、登录后 `mpub check` 是否显示用户名和「绑定手机」状态。
2. 文章 `draft: true`：草稿能在编辑页打开，正文格式（标题层级、表格、代码、公式、脚注、图片）正常，封面和话题已加上。
3. 文章直接发布：`content/publish` 不带 `x-zse-96` 能否成功；返回的 id 与链接是否正确。若失败，用浏览器手动发布一次，
   抓包（HAR）对比 `pc_business_params` 的键与本仓库的差异。
4. 话题、专栏（`column`）是否真的挂上了。
5. 创作声明：`statement: ai` 后文章页是否显示「包含 AI 辅助创作」；无声明时 `close` 还是 `closed` 才对。
6. 想法：带 9 张图能否发布、第 10 张是否被拒；`tags_in_text: true` 的 `#话题#` 是否变成可点击的话题。
7. 服务端是否校验 `textLength`（把它改错一次看看）。
8. 连续发两篇看是否触发 40352，以及 `mpub login` 打开验证页、验证后能否继续发布。
9. （v2）视频：知乎视频的上传接口和「上传完成」信号需要抓包确认，v1 不支持。
