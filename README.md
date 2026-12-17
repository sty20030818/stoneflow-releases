# StoneFlow 桌面版

这里提供 StoneFlow 桌面版的安装包、签名和[更新日志](https://github.com/sty20030818/stoneflow-releases/releases)。

## 下载

<!-- stoneflow:downloads:start -->

目前还没有公开的安装包。

<!-- stoneflow:downloads:end -->

请只选择上方列出的版本和平台。日常使用建议选正式版。Beta 供提前体验，可能不稳定。历史发行中仍可见的安装包可能已经停发。

## 安装前请确认

- **Mac** 面向搭载 Apple 芯片的 Mac，需 macOS 14 或更高版本。应用采用临时签名，未经 Apple 公证。[macOS 可能阻止打开](https://support.apple.com/zh-cn/102445)。
- **Windows** 目标为 Windows 11 x64，需 WebView2 运行时。安装程序没有 Authenticode 签名，系统可能提示发布者未知或阻止运行。

系统提醒与下方的文件验签相互独立。请保留系统防护。遇到恶意软件警告、来源不明或验证失败时，请停止安装。

## 验证安装包

下载同一版本的安装包、对应的 `.sig` 签名和 `SHA256SUMS`。同页的校验和只能核对文件是否一致。请通过**独立于本仓库、已确认维护者身份的渠道**取得对应平台的 Tauri 公钥和指纹。无法独立确认时，请暂缓安装。

以下以 macOS 终端和 [Minisign](https://jedisct1.github.io/minisign/) 为例。在一个空目录中放入上述三个文件，将公钥原文另存为 `stoneflow.pub.txt`。将第一行引号里的内容替换为下载时的完整文件名。

```sh
file='安装包文件名'
shasum -a 256 "$file"
base64 -D -i stoneflow.pub.txt -o stoneflow.pub
sed -n '2p' stoneflow.pub | base64 -D | tail -c 32 | shasum -a 256
```

第一项摘要应与 `SHA256SUMS` 中同名文件的值一致。第二项是 Ed25519 公钥原始 32 字节的 SHA-256 指纹。与独立取得的平台指纹逐字核对，两项都一致后再执行下列命令。

```sh
base64 -D -i "$file.sig" -o "$file.minisig"
minisign -Vm "$file" -p stoneflow.pub -x "$file.minisig"
```

确认文件和注释都通过验签，再核对 `Trusted comment` 中的 `file` 与完整文件名一致、`version` 与上方所选版本一致。任何一步报错或不符都请停止。

## 更新与修复

在「设置 → 关于与更新」检查更新。更新失败时，先重试。仍无法安装时，退出应用，重新下载并验证同平台的同版或更高推荐版本。Mac 打开 DMG，将 StoneFlow 拖入「应用程序」。Windows 运行安装程序。不要删除个人数据或改装旧版本。

如需帮助，请在 [Issues](https://github.com/sty20030818/stoneflow-releases/issues) 提供系统版本、应用版本和出错步骤。反馈内容公开可见，请勿附上账号、令牌、个人资料或完整日志。

[第三方声明](THIRD-PARTY-NOTICES.md)
