## Build

1、Build Environment

- Node.js [link](https://nodejs.org/en)

- pnpm ：`npm i -g pnpm`

- Go [link](https://go.dev/)

- Wails [link](https://wails.io/) ：`go install github.com/wailsapp/wails/v2/cmd/wails@latest`

2、Pull and Build

```bash
git clone https://github.com/assassin321/ClashGUI.git

cd ClashGUI/frontend

pnpm install --frozen-lockfile && pnpm build

cd ..

wails build
```

## 开源协议与项目支持

本项目遵循 **GPL-3.0** 开源许可协议发布。

ClashGUI 的稳定运行与高性能表现离不开以下卓越的开源项目支持，特此致谢：

* [GUI.for.Clash](https://github.com/GUI-for-Cores/GUI.for.Clash) - 基于 Wails 构建的Mihomo (Clash Meta) 桌面控制端
* [Mihomo (Clash Meta)](https://github.com/MetaCubeX/mihomo) - 核心网络处理引擎
* [Wails](https://wails.io/) - 跨平台原生框架体系
