# TinyASR Studio · 离线语音识别工作台
<img width="1909" height="924" alt="image" src="https://github.com/user-attachments/assets/bd28f399-7f25-4050-801e-b864bf5453a3" />

> 纯浏览器本地 WebAssembly 语音识别工作台 —— 基于官方 **TinyASR (Zipformer INT4)** 引擎，无需任何后端推理服务，语音数据不出本机。

![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)
![Engine](https://img.shields.io/badge/TinyASR-WASM%20v10%20INT4-38bdf8)
![Offline](https://img.shields.io/badge/Offline-100%25%20Local-34d399)
![UI](https://img.shields.io/badge/Frontend-Single%20HTML-7c3aed)

TinyASR Studio 是一个单文件 HTML 的语音识别工作台界面。所有识别计算都通过 **TinyASR 官方 WebAssembly 模块**在浏览器 Worker 中执行，支持实时麦克风流式转写（含句末二遍精修）、本地音视频文件转写、`tinylid` 自动语种识别、`tinypar` 智能段落分行、真实词/字级时间戳与字幕导出。

- 底层引擎与模型：[github.com/dkaraush/tinyasr](https://github.com/dkaraush/tinyasr)
- 官方 Web Demo：[dkaraush.github.io/tinyasr/web/](https://dkaraush.github.io/tinyasr/web/)
- 模型 Hugging Face 镜像：[huggingface.co/TelegramMessenger/TinyASR](https://huggingface.co/TelegramMessenger/TinyASR)

> **注意**：本仓库的 HTML **不包含**模型权重和二进制 `.wasm` 文件（体积原因，遵守官方原始分发结构）。首次使用请按下方「快速开始」把官方构建产物和模型放到对应目录。

---

## ✨ 功能特性

- **100% 纯浏览器本地推理**：使用官方编译的 `tinyasr*.wasm`（C API + Worker 协议），不依赖浏览器自带 `SpeechRecognition`，也无需云端服务器。
- **实时麦克风流式识别**：AudioWorklet 在设备原生采样率下重采样至 **16 kHz 单声道**；内置 **Silero VAD** 与句末检测，实时显示流式草稿（`open` / `tail`）并在停顿或句末自动进行二遍精修。
- **音视频文件转写**：浏览器本地解码（支持 wav / mp3 / m4a / ogg / flac / mp4 等），`OfflineAudioContext` 重采样后用 `tinyasr_file` 滑窗全上下文解码，显示实时进度、耗时与 RTF，支持中途取消。
- **自动语种识别（tinylid）**：集成在同一 WASM 内的 4-bit 量化 `tinylid`，文件转写前自动判语种；麦克风识别过程中可按语音长度动态检测并自动切换模型（将历史音频重放给新语言模型重识别）。
- **37 个共享模型包 / 95 种语言与变体代码**：简繁中文共用 `zh.tzf`（`zh-Hans` / `zh-Hant`）、英语俄语乌克兰语共用 `en-ru-uk.tzf` 等，另支持粤语 `yue` 及多种方言、文字体系变体。
- **真实词级时间戳与智能分段**：字幕起止和每个词/字的时间都来自引擎真实输出（非按字数均摊）；悬停查看词时间、点击词或时间戳跳转播放、播放时实时高亮。可开启 `tinypar` 段落模型自动分行。
- **真实的模型缓存与卸载**：下载走真实 `fetch`（带 MB 进度条）并写入浏览器 **Cache Storage**；「清理」执行 `cache.delete` 并调用 `tinyasr_free` 从 WASM 内存卸载；也支持从磁盘直接导入 `.tzf` / `.tzf.gz`。
- **专业字幕编辑与导出**：分段卡片直接编辑、纯文本视图实时双向同步、关键词搜索高亮；一键复制、导出 **TXT / SRT / VTT / JSON**。
- **专业音频分析仪**：时域波形 / 频谱能量切换，始终按时域信号计算真实 dBFS 与 RMS，支持能量门控预过滤（低于阈值的 40ms 音频帧置零降噪，时间轴保持不变）；按需运行 `requestAnimationFrame`，空闲或切后台自动暂停绘制。
- **多种运行形态与双主题**：支持纯本地 WASM 模式与自定义本地 HTTP API 模式切换；内置暗黑实验室主题与浅色主题。

---

## 🚀 快速开始（本地运行）

由于 WebAssembly Worker、AudioWorklet 与 `fetch` 的限制，**不要直接双击 HTML 用 `file://` 协议打开**，请通过本地 HTTP 服务器访问（多线程加速还需要 COOP/COEP 响应头）。

### 1. 准备文件

下载官方仓库中的构建产物（推荐直接使用官方已编译好的版本，无需自己装 Rust 工具链）：

**方式 A：命令行一键下载（Linux / macOS，Windows Git Bash 同样适用）**

```bash
mkdir -p tinyasr-studio/models
cd tinyasr-studio

# 将本项目的 tinyasr_studio.html 和 serve.py 放入当前目录
# 1) 下载官方 WebAssembly 二进制
BASE="https://raw.githubusercontent.com/dkaraush/tinyasr/main"
for f in tinyasr.wasm tinyasr-relaxed.wasm tinyasr-mt.wasm tinyasr-mt-relaxed.wasm; do
  curl -L -o "$f" "$BASE/web/$f"
done

# 2) 下载必需与推荐的辅助模型（VAD 必需，tinylid 与 tinypar 推荐）
for m in silero_vad.onnx.gz tinylid.bin.gz tinypar.tpar.gz; do
  curl -L -o "models/$m" "$BASE/models/$m"
done

# 3) 下载中文共享模型（简繁中文 zh.tzf.gz，约 37 MB；也可换成其他语言包）
curl -L -o "models/zh.tzf.gz" "$BASE/models/zh.tzf.gz"
```

**方式 B：手动到 GitHub 网页下载**

- 打开 [官方仓库](https://github.com/dkaraush/tinyasr)，进入 `web/` 目录，下载 `tinyasr.wasm`、`tinyasr-relaxed.wasm`（可选 `tinyasr-mt.wasm`、`tinyasr-mt-relaxed.wasm`）。
- 进入 `models/` 目录，下载 `silero_vad.onnx.gz`、`tinylid.bin.gz`、`tinypar.tpar.gz` 以及需要的 `*.tzf.gz` 语言模型。
- 文件放在哪里？支持以下三种布局之一（页面会自动探测）：

```text
布局 A（平铺同级，最简单）              布局 B（推荐：模型放 models/）            布局 C（官方仓库原始布局）
tinyasr-studio/                         tinyasr-studio/                          tinyasr/
├── tinyasr_studio.html                 ├── tinyasr_studio.html                  ├── web/
├── tinyasr.wasm                        ├── tinyasr.wasm                        │   ├── index.html (可换成你的)
├── tinyasr-relaxed.wasm                ├── tinyasr-relaxed.wasm                 │   ├── tinyasr_studio.html
├── silero_vad.onnx.gz                 ├── models/                             │   └── tinyasr*.wasm
├── tinylid.bin.gz                     │   ├── silero_vad.onnx.gz               └── models/
├── tinypar.tpar.gz                    │   ├── tinylid.bin.gz                       ├── silero_vad.onnx.gz
└── zh.tzf.gz                          │   └── zh.tzf.gz                            └── *.tzf.gz
                                       └── serve.py
```

> **说明**：
> - `.gz` 压缩模型和解压后的 `.tzf` 都支持，页面会自动检测 gzip 魔数并用 `DecompressionStream('gzip')` 解压。
> - 不想放到服务器目录？点击模型卡片上的 **「导入」** 可以直接从电脑磁盘选择 `.tzf` / `.tzf.gz` 加载进浏览器缓存。
> - 只想先跑起来试试？点击页面上的 **「下载 / 缓存」** 会按当前语言配置去本地目录寻找模型，找不到时会给出明确的尝试路径。

### 2. 启动带 COOP/COEP 头的本地服务器

**一键运行本仓库的 `serve.py`**（零第三方依赖）：

```bash
python serve.py
# 默认自动打开浏览器访问 http://127.0.0.1:8080/tinyasr_studio.html
# 可选参数：--port 9000  --host 0.0.0.0  --dir /path/to/folder  --no-open
```

<details>
<summary>💡 如果你只复制了 HTML，还没下载 serve.py（点展开查看完整代码）</summary>

把下面代码保存为 `serve.py`（与本页面同目录或放在包含 `.wasm` 的目录），然后运行 `python serve.py`：

```python
#!/usr/bin/env python3
import argparse, http.server, os, socketserver, threading, webbrowser

MIME = {
    ".wasm": "application/wasm", ".tzf": "application/octet-stream", ".gz": "application/octet-stream",
    ".onnx": "application/octet-stream", ".bin": "application/octet-stream", ".tpar": "application/octet-stream",
    ".js": "text/javascript", ".mjs": "text/javascript", ".json": "application/json", ".html": "text/html; charset=utf-8",
}

class Handler(http.server.SimpleHTTPRequestHandler):
    def guess_type(self, path):
        ext = os.path.splitext(str(path))[1].lower()
        return MIME[ext] if ext in MIME else super().guess_type(path)
    def end_headers(self):
        self.send_header("Cross-Origin-Opener-Policy", "same-origin")
        self.send_header("Cross-Origin-Embedder-Policy", "require-corp")
        self.send_header("Cross-Origin-Resource-Policy", "cross-origin")
        super().end_headers()

class Server(socketserver.ThreadingMixIn, http.server.HTTPServer):
    daemon_threads = True
    allow_reuse_address = True

if __name__ == "__main__":
    ap = argparse.ArgumentParser()
    ap.add_argument("--host", default="127.0.0.1")
    ap.add_argument("--port", type=int, default=8080)
    ap.add_argument("--dir", default=os.path.dirname(os.path.abspath(__file__)))
    ap.add_argument("--no-open", action="store_true")
    a = ap.parse_args()
    os.chdir(os.path.abspath(a.dir))
    srv = Server((a.host, a.port), Handler)
    url = f"http://{a.host}:{a.port}/tinyasr_studio.html"
    print(f"Open: {url}  (COOP/COEP enabled, Ctrl+C to stop)")
    if not a.no_open:
        threading.Timer(0.8, lambda: webbrowser.open(url)).start()
    try:
        srv.serve_forever()
    except KeyboardInterrupt:
        pass
```

</details>

正常启动后，顶部状态胶囊应显示绿色的 **`本地 WASM · v10 · 4线程`**（没有跨源隔离头时显示 `单线程` 也可正常使用）。

---

## 🌐 部署到公网服务器（Nginx / 宝塔面板）

公网部署时，必须满足两个浏览器硬性条件才能开启多线程与麦克风权限：

1. **HTTPS 安全上下文**：`crossOriginIsolated`（SharedArrayBuffer）和麦克风 `getUserMedia` 都要求 `https://` 域名（或本机 `http://localhost`）。直接用 `http://公网IP` 访问会退回单线程且无法授权麦克风。
2. **COOP / COEP 响应头**：让服务器返回以下响应头，否则页面会自动回退单线程。

### 宝塔面板（Nginx）

1. 宝塔面板 → **网站** → 对应站点右侧 **「设置」** → **「配置文件」**。
2. 在 `server { ... }` 块中加入（若 `location` 块内已有其他 `add_header`，请同时放进 `location / { ... }` 块内，避免 Nginx 继承规则覆盖）：
   ```nginx
   add_header Cross-Origin-Opener-Policy "same-origin" always;
   add_header Cross-Origin-Embedder-Policy "require-corp" always;
   add_header Cross-Origin-Resource-Policy "cross-origin" always;
   ```
3. 保存后重载 Nginx（宝塔一般自动检测并重载，也可在 **软件商店 → Nginx → 重载配置** 手动操作）。
4. 在站点 **SSL → Let's Encrypt** 申请免费证书并开启 **强制 HTTPS**。
5. 浏览器 **`Ctrl + F5`** 强刷页面验证。

### 通用 Nginx 配置片段

```nginx
server {
    listen 443 ssl;
    server_name asr.example.com;
    # ssl_certificate ...; ssl_certificate_key ...;

    root /var/www/tinyasr-studio;
    index tinyasr_studio.html;

    add_header Cross-Origin-Opener-Policy "same-origin" always;
    add_header Cross-Origin-Embedder-Policy "require-corp" always;
    add_header Cross-Origin-Resource-Policy "cross-origin" always;

    location / {
        add_header Cross-Origin-Opener-Policy "same-origin" always;
        add_header Cross-Origin-Embedder-Policy "require-corp" always;
        add_header Cross-Origin-Resource-Policy "cross-origin" always;
        try_files $uri $uri/ =404;
    }

    location ~* \.wasm$ {
        default_type application/wasm;
        add_header Cross-Origin-Opener-Policy "same-origin" always;
        add_header Cross-Origin-Embedder-Policy "require-corp" always;
        add_header Cross-Origin-Resource-Policy "cross-origin" always;
    }
}
```

> 默认配置下 `.gz` 模型不要开启 `Content-Encoding: gzip` 强制响应头，让浏览器拿到原始压缩字节由页面内 `gunzip` 解压（进度条更准确）。即便服务器设置了 `Content-Encoding: gzip` 让浏览器自动解压，页面的魔数检测也兼容。

### GitHub Pages 部署说明

GitHub Pages 无法自定义响应头：页面在 GitHub Pages 上**可以直接以单线程模式运行**（WASM SIMD 加速仍然有效），多线程 `SharedArrayBuffer` 会自动降级。若需在 GitHub Pages 开启多线程，可参考官方仓库 [`web/sw.js`](https://github.com/dkaraush/tinyasr/blob/main/web/sw.js) 的 Service Worker 方式注入 COOP/COEP 头（首次访问会自动刷新一次页面）。

---

## 🎛️ 核心参数与工作原理说明

| 参数 | 真实行为说明 |
| --- | --- |
| **解码模式** | `流式 + 二遍精修`：会话 `beam=4, low_cpu=0`（流式草稿 + 停顿句末全上下文重解码）；`仅流式低延迟`：`beam=1`（greedy）+ `low_cpu=1`（降低 CPU 峰值）；`离线高精二遍`：文件走 `tinyasr_file` 全上下文解码，麦克风停止后还会额外对整段录音跑一次 `tinyasr_file` 精解。 |
| **静音门控预过滤** | 页面 dBFS 滑块是对送入引擎前的音频帧做**能量置零预门控**（低于阈值的 40ms 帧置零，保留原时间轴）。模型自带的 **Silero VAD 始终开启**（其神经阈值由模型文件内置 `vad_on`/`vad_off` 决定）。 |
| **标点与大小写** | TinyASR 模型二遍解码器内置输出标点和大小写，C API 无独立开关，因此界面上不提供假的“开关”，只保留真实控制 `tinypar` 段落分行模型的开关。 |
| **推理线程数** | 真实控制 `tinyasr-mt.wasm` 在 SharedArrayBuffer 上启动的辅助 Web Worker 数量（需跨源隔离与 HTTPS）。更改后自动重启引擎并从缓存重载已加载模型。 |
| **Relaxed SIMD** | 开启时优先加载 `tinyasr-relaxed.wasm`（relaxed-simd int8 dot），关闭时加载标准 SIMD128 `tinyasr.wasm`，浏览器不支持时自动回退。 |
| **RTF / TTFT / WASM 内存** | 全部为 Worker 内实测值：`RTF = 推理耗时 / 音频秒数`，`TTFT` 为首次送入音频到首次产出文本的耗时，内存为 `MEM.buffer.byteLength` 换算的 WASM 线性内存大小（未测量时显示 `--`）。 |
| **置信度显示** | TinyASR 词级 JSON 不含置信度字段，界面因此不展示伪造的百分比，只展示真实语言代码、词数/时长和「已手动编辑」标记。 |

## 🔌 自定义本地 HTTP API 模式（可选）

点击顶部状态胶囊可切换到 **「本地 HTTP API 模式」**（默认是 WASM 模式，完全不依赖网络服务）。在「设置」中填写接口地址：

- **请求方式**：`POST`（`multipart/form-data`）
  - `file`：16 kHz 单声道 16-bit WAV 音频文件
  - `language`：语言代码（如 `zh-Hans`、`en`）或 `auto`
- **响应格式**（JSON，支持三种之一）：
  - `{ "text": "整段文本\n第二行..." }`
  - `{ "words": [{ "text": "...", "start": 0.1, "end": 0.5, "join": false }, ...] }`
  - `{ "segments": [{ "start": 0.0, "end": 3.2, "text": "..." }, ...] }`
- 跨域调用请在你的 API 服务端开启 CORS（允许页面所在 Origin 访问）。

## ⌨️ 快捷键

| 快捷键 | 功能 |
| --- | --- |
| `Ctrl + Space` | 开始 / 停止麦克风实时录音 |
| `Space` | 播放 / 暂停已加载音频（焦点不在输入框时） |
| `Esc` | 关闭当前弹窗 |

## ❓ 常见问题（FAQ）

**1. 黄色横幅提示「未检测到跨源隔离（COOP/COEP 响应头）」？**
不是报错，引擎已在单线程下正常工作。公网服务器（宝塔 / Nginx）按上文加上响应头并配合 HTTPS 访问即可变成多线程；不需要多线程可直接忽略（页面上可点「知道了，保持单线程」）。

**2. 红色报错「无法获取 tinyasr.wasm」或「无法获取 silero_vad.onnx」？**
- 确认你不是双击 HTML 用 `file://` 打开的（`file://` 下浏览器禁止 `fetch`）。请用 `python serve.py` 通过 `http://` 打开。
- 确认报错信息中列出的 URL 对应的文件确实存在于服务器目录。部分受限静态服务器（例如某些在线 HTML 预览器）会拒绝 `.onnx` 或 `.gz` 后缀返回 403，这种情况下请换自己的静态服务器，或使用页面报错框里的 **「从磁盘选择引擎/模型文件导入」** 手动选中本地文件。

**3. 点击录音没反应或报权限错误？**
检查是否通过 `https://` 或 `http://localhost` 访问，并检查浏览器地址栏的麦克风权限开关。首次加载麦克风前会自动下载/加载对应语言的模型（约 30–38 MB），下载期间按钮会有进度提示，请稍候。

**4. 换了语言后为什么首次识别要等几秒？**
很多语言是共享一个模型的（例如简体和繁体中文都用 `zh.tzf`，英语和俄语都用 `en-ru-uk.tzf`），同一模型包切换语言代码无需重新下载模型；只有跨模型包（例如中文切到日语 `ja.tzf`）才会加载新模型包。首次加载后模型同时缓存在浏览器 Cache Storage 和 WASM 内存中，后续切换即时完成。

**5. 如何彻底清理离线缓存？**
点模型卡片上的「清理」会删除当前模型包的 Cache Storage 并卸载 WASM 内存中的模型实例。也可以在浏览器开发者工具 **Application → Cache Storage → tinyasr-studio-v1** 中清空全部缓存。

## 📄 许可与致谢

- 底层引擎、WASM 接口设计与 INT4 模型来自 **[dkaraush/tinyasr](https://github.com/dkaraush/tinyasr)**（Apache-2.0 License），模型由 Telegram Messenger 团队等开源（Hugging Face: `TelegramMessenger/TinyASR`），训练数据主要基于 YODAS v3。
- 语音活动检测使用 **[Silero VAD](https://github.com/snakers4/silero-vad)**（MIT License）。
- 本工作台界面与上层交互逻辑为独立开发（可随本仓库采用 Apache-2.0 License 开源）。如果重新发布包含官方模型或二进制文件的发行包，请保留相应许可证声明。
