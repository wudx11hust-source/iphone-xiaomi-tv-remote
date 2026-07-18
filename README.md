# iphone-xiaomi-tv-remote
遥控器又双叒不见了！！😭 翻遍沙发缝、床底下、猫窝旁边…就是找不到！ 更崩溃的是——之前压根没用过米家App连电视，现在连临时救急都没门… 别慌！今天教你一个隐藏技巧，让iPhone直接变小米电视遥控器👇
📺 iPhone 小米电视遥控器

> 找不到小米电视遥控器？iPhone 秒变遥控，无需米家、无需红外、无需任何前期绑定！
---

## 🆘 适用场景

| 场景 | 解决方案 |
|------|---------|
| 遥控器丢了/坏了/被猫叼走了 🐱 | ✅ 用 iPhone 直接控制 |
| 从未用过米家 App | ✅ 无需绑定，即开即用 |
| 临时救急 | ✅ 3 秒启动，无需下载臃肿 App |
| 想体验极客感 | ✅ 局域网协议直接控制 |

---

// ============================================
// 小米电视遥控器 - Scriptable 原生 Request 版
// 彻底绕过 WebView CORS 限制，使用 Scriptable 原生网络请求
// ============================================

const TV_IP = "192.168.110.11"
const TV_PORT = "6095"
const BASE_URL = `http://${TV_IP}:${TV_PORT}`

// 全局状态
let isConnected = false
let deviceName = "小米电视"

// ========== 网络请求函数（Scriptable 原生，无 CORS 限制）==========
async function tvRequest(path) {
    let req = new Request(BASE_URL + path)
    req.timeoutInterval = 3
    req.method = "GET"
    req.headers = { "Accept": "application/json" }
    try {
        let resp = await req.loadJSON()
        return { ok: true, data: resp }
    } catch (e) {
        return { ok: false, error: e.message }
    }
}

async function testConnection() {
    let result = await tvRequest("/request?action=isalive")
    if (result.ok && result.data.status === 0) {
        isConnected = true
        deviceName = result.data.data?.devicename || "小米电视"
        return { success: true, name: deviceName }
    }
    isConnected = false
    return { success: false, error: result.error || "连接失败" }
}

async function sendKey(keycode) {
    let result = await tvRequest(`/controller?action=keyevent&keycode=${keycode}`)
    if (result.ok && result.data.status === 0) {
        return { success: true }
    }
    return { success: false, error: result.error || "发送失败" }
}

// ========== 创建 WebView 界面 ==========
const htmlContent = `
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<style>
  * { margin:0; padding:0; box-sizing:border-box; -webkit-tap-highlight-color:transparent; }
  body {
    background: #0f0f1a;
    font-family: -apple-system, BlinkMacSystemFont, sans-serif;
    display: flex; justify-content: center; align-items: flex-start;
    min-height: 100vh; padding: 16px;
  }
  .remote {
    width: 100%; max-width: 360px;
    background: #1a1a2e; border-radius: 24px;
    padding: 20px; box-shadow: 0 20px 60px rgba(0,0,0,0.5);
  }
  h2 { text-align:center; color:#ff6900; margin-bottom:14px; font-size:18px; }
  .status {
    text-align:center; font-size:13px; padding:10px;
    border-radius:10px; background:#16213e; margin-bottom:16px;
    min-height:20px; color:#888;
  }
  .status.ok { color:#4ade80; }
  .status.err { color:#f87171; }
  .status.warn { color:#fbbf24; }
  .row { display:flex; justify-content:center; gap:12px; margin-bottom:10px; }
  .btn {
    width:60px; height:60px; border:none; border-radius:50%;
    background:#0f3460; color:#fff; font-size:20px;
    display:flex; align-items:center; justify-content:center;
    cursor:pointer; transition:all 0.1s; -webkit-user-select:none;
    touch-action: manipulation;
  }
  .btn:active { transform:scale(0.9); background:#ff6900; }
  .btn.power { background:#c0392b; width:68px; height:68px; font-size:24px; }
  .btn.home { background:#2980b9; }
  .btn.back { background:#7f8c8d; }
  .btn.menu { background:#8e44ad; }
  .btn.ok { background:#ff6900; width:68px; height:68px; font-size:15px; font-weight:bold; }
  .btn.vol { background:#16a085; }
  .d-pad { position:relative; width:200px; height:200px; margin:0 auto 14px; }
  .d-pad .btn { position:absolute; width:56px; height:56px; }
  .d-pad .up { top:0; left:72px; }
  .d-pad .down { bottom:0; left:72px; }
  .d-pad .left { top:72px; left:0; }
  .d-pad .right { top:72px; right:0; }
  .d-pad .ok { top:62px; left:62px; }
  .d-pad::before {
    content:''; position:absolute; top:50%; left:50%;
    transform:translate(-50%,-50%); width:140px; height:140px;
    border:2px solid #0f3460; border-radius:50%; pointer-events:none;
  }
  .section-title {
    font-size:11px; color:#888; text-align:center;
    margin-bottom:8px; text-transform:uppercase; letter-spacing:1px;
  }
  .log {
    margin-top:14px; padding:10px; background:#0a0a0a;
    border-radius:8px; font-size:11px; color:#666;
    max-height:100px; overflow-y:auto; font-family:monospace;
  }
  .log div { margin-bottom:2px; }
  .log .ok { color:#4ade80; }
  .log .err { color:#f87171; }
  .log .info { color:#60a5fa; }
  .refresh-btn {
    text-align:center; margin-top:10px; padding:8px;
    background:#16213e; border-radius:10px; color:#ff6900;
    font-size:12px; cursor:pointer;
  }
  .refresh-btn:active { background:#0f3460; }
</style>
</head>
<body>
<div class="remote">
  <h2>🎬 小米电视遥控</h2>
  <div class="status" id="status">正在连接电视...</div>

  <div class="row">
    <button class="btn power" ontouchstart="bridgeSend('power')">⏻</button>
  </div>

  <div class="section-title">功能键</div>
  <div class="row">
    <button class="btn home" ontouchstart="bridgeSend('home')">🏠</button>
    <button class="btn back" ontouchstart="bridgeSend('back')">↩</button>
    <button class="btn menu" ontouchstart="bridgeSend('menu')">☰</button>
  </div>

  <div class="section-title">方向导航</div>
  <div class="d-pad">
    <button class="btn up" ontouchstart="bridgeSend('up')">▲</button>
    <button class="btn left" ontouchstart="bridgeSend('left')">◀</button>
    <button class="btn ok" ontouchstart="bridgeSend('enter')">OK</button>
    <button class="btn right" ontouchstart="bridgeSend('right')">▶</button>
    <button class="btn down" ontouchstart="bridgeSend('down')">▼</button>
  </div>

  <div class="section-title">音量控制</div>
  <div class="row">
    <button class="btn vol" ontouchstart="bridgeSend('volumedown')">🔉-</button>
    <button class="btn vol" ontouchstart="bridgeSend('volumeup')">🔊+</button>
  </div>

  <div class="log" id="log"><div class="info">等待连接...</div></div>

  <div class="refresh-btn" ontouchstart="bridgeTest()">🔄 刷新连接状态</div>
</div>

<script>
const statusEl = document.getElementById('status');
const logEl = document.getElementById('log');

function log(msg, type='info') {
  const d = document.createElement('div');
  d.className = type;
  d.textContent = '[' + new Date().toLocaleTimeString() + '] ' + msg;
  logEl.appendChild(d);
  logEl.scrollTop = logEl.scrollHeight;
  while (logEl.children.length > 30) logEl.removeChild(logEl.firstChild);
}

function setStatus(msg, cls) {
  statusEl.textContent = msg;
  statusEl.className = 'status ' + (cls || '');
}

// 通过 Scriptable 桥接发送按键
function bridgeSend(key) {
  window.location.href = 'scriptable:///run?key=' + key;
}

function bridgeTest() {
  window.location.href = 'scriptable:///run?test=1';
}

// 初始化
setStatus('等待 Scriptable 连接...', 'warn');
log('界面已加载，等待连接', 'info');
</script>
</body>
</html>
`

// ========== 主程序 ==========
async function main() {
    // 先测试连接
    let conn = await testConnection()

    // 创建 WebView
    let wv = new WebView()
    wv.loadHTML(htmlContent)

    // 处理 WebView 内的 URL 跳转（桥接通信）
    wv.shouldAllowRequest = (request) => {
        let url = request.url

        // 处理按键发送
        if (url.includes("key=")) {
            let key = url.split("key=")[1].split("&")[0]
            sendKey(key).then(result => {
                if (result.success) {
                    wv.evaluateJavaScript(`log('✓ ${key} 成功', 'ok')`, false)
                } else {
                    wv.evaluateJavaScript(`log('✗ ${key} 失败: ${result.error}', 'err')`, false)
                }
            })
            return false  // 阻止实际跳转
        }

        // 处理连接测试
        if (url.includes("test=1")) {
            testConnection().then(result => {
                if (result.success) {
                    wv.evaluateJavaScript(`setStatus('✅ 已连接: ${result.name}', 'ok'); log('连接成功: ${result.name}', 'ok')`, false)
                } else {
                    wv.evaluateJavaScript(`setStatus('❌ 连接失败', 'err'); log('连接失败', 'err')`, false)
                }
            })
            return false
        }

        return true
    }

    // 页面加载完成后更新状态
    wv.evaluateJavaScript(`
        setStatus('${isConnected ? "✅ 已连接: " + deviceName : "❌ 未连接"}', '${isConnected ? "ok" : "err"}');
        log('${isConnected ? "连接成功" : "连接失败，请检查网络"}', '${isConnected ? "ok" : "err"}');
    `, false)

    await wv.present()
    Script.complete()
}

main()
