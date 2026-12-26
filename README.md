<h1 align="center">
  <img src="./build/appicon.png" alt="Clash" width="128" />
</h1>

<h1 align="center">ClashGUI</h1>

<h3 align="center">Modern <a href="https://github.com/MetaCubeX/mihomo">Mihomo</a> GUI</h3>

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

## Acknowledgement

ClashGUI was based on or inspired by these projects and so on:

* [GUI.for.Clash](https://github.com/GUI-for-Cores/GUI.for.Clash) - 基于 Wails 构建的Mihomo (Clash Meta) 桌面控制端
* [Mihomo (Clash Meta)](https://github.com/MetaCubeX/mihomo) - 核心网络处理引擎
* [Wails](https://wails.io/) - 跨平台原生框架体系

## License

GPL-3.0 License. See [License here](./LICENSE) for details.
