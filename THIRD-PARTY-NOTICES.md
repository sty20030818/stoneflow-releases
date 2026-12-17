# StoneFlow 桌面版第三方声明

感谢以下项目的作者和贡献者。各组件的版权归各自的权利人所有，所列许可仅适用于相应组件，不授予 StoneFlow 产品源码的使用许可。

以下列出桌面版使用的主要组件，版本号指第三方组件。发布前将分别核对 Mac 和 Windows 实际分发的应用、安装器和更新包，补齐对应的版权声明、许可全文、NOTICE 和适用的第三方源码获取方式。

## 字体与图标

- [霞鹜文楷 GB 屏幕阅读版](https://github.com/lxgw/LxgwWenKai-Screen) · Copyright 2021–2024 LXGW，Copyright 2020 [The Klee Project Authors](https://github.com/fontworks-fonts/Klee)。采用 [SIL Open Font License 1.1](https://openfontlicense.org/open-font-license-official-text/)。
- [Maple Mono](https://github.com/subframe7536/maple-font) · Copyright 2022 The Maple Mono Project Authors。采用 [SIL Open Font License 1.1](https://openfontlicense.org/open-font-license-official-text/)。
- [MingCute](https://github.com/mingcute-design/mingcute-icons) · MingCute Design 的图标及 React 组件，版本 3.1.0，采用 [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)。
- 语言选择中的 [Flag Cn](https://www.svgrepo.com/svg/508474/flag-cn) 和 [Flag Us](https://www.svgrepo.com/svg/508668/flag-us) 由 Decathlon 设计，经 SVG Repo 提供。Copyright 2021 Decathlon，采用 [Apache License 2.0](https://github.com/Decathlon/vitamin-web/blob/main/LICENSE)。

## 界面与交互

| 组件 | 作者或项目 | 许可 |
| --- | --- | --- |
| React、React DOM 19.3.1 | Meta Platforms, Inc. and affiliates | MIT |
| StyleX 0.19.2 | Meta Platforms, Inc. and affiliates | [MIT](https://github.com/meta/stylex/blob/main/LICENSE) |
| Base UI 1.9.0、Floating UI | Material-UI SAS、Floating UI 贡献者 | MIT |
| TanStack React Query 5.108.7、TanStack React Router 1.171.0 | Tanner Linsley 及贡献者 | MIT |
| Framer Motion 15.0.2、Motion DOM 15.0.2、Motion Utils 15.0.0 | Framer B.V.、Motion B.V. | MIT |
| React DayPicker 10.0.3、date-fns 4.4.0 | Giampaolo Bellavite、Sasha Koss、Lesha Koss 及贡献者 | MIT |
| @internationalized/date 3.12.4 | Adobe | Apache-2.0 |
| uuid 14.0.3、Zod 4.6.7 | Robert Kieffer、Colin McDonnell 及贡献者 | MIT |

## 桌面运行与安装

| 组件 | 上游许可 |
| --- | --- |
| [Tauri](https://github.com/tauri-apps/tauri) 2.13.1、Tauri JavaScript API 2.13.0、更新插件 2.14.1、Wry 0.58.2、tray-icon 0.27.0、muda 0.22.2 | Apache-2.0 或 MIT |
| Tao 0.38.0 | Apache-2.0 |
| Tokio 1.54.2 | MIT |
| reqwest 0.13.5、Serde 1.0.230、serde_json 1.0.157、chrono 0.4.46、semver 1.0.28 | MIT 或 Apache-2.0 |
| base64 0.23.1、getrandom 0.4.4、sha2 0.11.3 | MIT 或 Apache-2.0 |
| Mac 的 libc 0.2.191 | MIT 或 Apache-2.0 |
| Mac 的 objc2 0.6.5、objc2-foundation 0.3.2 | MIT |
| Mac 的 objc2-app-kit、objc2-core-foundation、objc2-core-services、objc2-service-management 0.3.2 | Zlib、Apache-2.0 或 MIT |
| Windows 的 windows 0.62.2 | MIT 或 Apache-2.0 |
| Windows 的 webview2-com、webview2-com-sys 0.39.1 和 schannel 0.1.31 | MIT |

Mac 使用系统的 [WKWebView](https://developer.apple.com/documentation/webkit/wkwebview)。Windows 使用 [NSIS 安装程序](https://nsis.sourceforge.io/License) 和 [Microsoft Edge WebView2](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/distribution)。WebView2 的加载器和运行时适用 Microsoft 的相应条款。

## 其他许可与源码

上表中的 [MIT](https://opensource.org/license/mit)、[Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) 和 [Zlib](https://opensource.org/license/zlib) 均可查看许可原文。间接依赖还包括采用 [Unicode 许可](https://www.unicode.org/license.txt) 的 ICU4X 组件，以及采用 [BSD-3-Clause](https://opensource.org/license/bsd-3-clause) 和 MIT 的 Brotli 压缩组件。

以下链接提供采用 [Mozilla Public License 2.0](https://www.mozilla.org/en-US/MPL/2.0/) 的第三方组件源码，均为 crates.io 的上游原始压缩包。

- [cssparser 0.38.0](https://static.crates.io/crates/cssparser/cssparser-0.38.0.crate) 和 [cssparser-macros 0.7.1](https://static.crates.io/crates/cssparser-macros/cssparser-macros-0.7.1.crate)
- [selectors 0.41.0](https://static.crates.io/crates/selectors/selectors-0.41.0.crate)
- [dtoa-short 0.3.5](https://static.crates.io/crates/dtoa-short/dtoa-short-0.3.5.crate)
- [option-ext 0.2.0](https://static.crates.io/crates/option-ext/option-ext-0.2.0.crate)
