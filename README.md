# 钟鑫之车

这是一个不依赖网络的 HTML5 Canvas 单机赛车游戏。安卓手机可以直接用浏览器打开 `index.html` 游玩；如果通过本地/局域网 HTTP 服务打开，浏览器还可以缓存为离线网页应用。

## 安卓手机运行

1. 把整个 `zhongxin-car` 文件夹复制到手机。
2. 用 Chrome、Edge、夸克等安卓浏览器打开 `index.html`。
3. 点击“开赛”，使用底部方向、刹车和加速按钮游玩。

## 文件

- `index.html`: 游戏本体。
- `manifest.webmanifest`: 安卓浏览器/PWA 清单。
- `service-worker.js`: HTTP/HTTPS 方式打开时的离线缓存。
- `icon.svg`: 桌面图标。
