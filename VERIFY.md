# 手动验证 StoneFlow 安装包

桌面版可选择手动验签。单独安装 [StoneFlow CLI](#stoneflow-cli) 前请先在包外完成验签。安装包的 SHA-256 摘要可以帮助发现文件损坏。要核对发布者，还需要独立可信的公钥和指纹。手动验签不能替代系统防护。

## 准备文件

1. 从[下载区](README.md#下载)选择版本，打开该版本的更新说明。在同一条 GitHub Release 的 Assets 中下载相应文件和 `SHA256SUMS`。保留原文件名。
   - Mac 选 `.dmg` 和同名的 `.dmg.sig`，不要选应用内更新用的 `.app.tar.gz`。
   - Windows 选 `.exe` 和同名的 `.exe.sig`。
2. 通过**独立于本仓库、已确认维护者身份的渠道**取得对应平台和版本的 Tauri 公钥和指纹。Mac 与 Windows 分别使用独立公钥。把公钥原文存为纯文本 `stoneflow.pub.txt`。无法独立核对时，不能据此认定来源可信。
3. 把这四个文件放进一个新文件夹。准备好 [Minisign](https://jedisct1.github.io/minisign/)，在该文件夹打开终端。只执行下方对应系统的步骤，将引号内的「安装包文件名」换成完整文件名，包含扩展名。

**任何命令报错、结果不符、文件损坏或系统提示恶意软件时，都请停止安装。** 不要关闭系统防护。

## Mac

```sh
file='安装包文件名'
shasum -a 256 "$file"
base64 -D -i stoneflow.pub.txt -o stoneflow.pub
sed -n '2p' stoneflow.pub | base64 -D | tail -c 32 | shasum -a 256
```

将第一项摘要与 `SHA256SUMS` 中同名文件的值核对，第二项与独立取得的 Mac 公钥指纹核对。两项都一致后，在同一终端执行验签。

```sh
base64 -D -i "$file.sig" -o "$file.minisig"
minisign -Vm "$file" -p stoneflow.pub -x "$file.minisig"
```

## Windows

在 PowerShell 中运行。第一项是安装包的 [SHA-256 摘要](https://learn.microsoft.com/zh-cn/powershell/module/microsoft.powershell.utility/get-filehash)，第二项是公钥指纹。

```powershell
$file = '安装包文件名'
(Get-FileHash -LiteralPath $file -Algorithm SHA256).Hash
$pub = [Convert]::FromBase64String((Get-Content -Raw -LiteralPath 'stoneflow.pub.txt'))
[IO.File]::WriteAllBytes((Join-Path $PWD 'stoneflow.pub'), $pub)
$key = [Convert]::FromBase64String((Get-Content -LiteralPath 'stoneflow.pub')[1])
if ($key.Length -ne 42) { throw '公钥格式不符' }
$raw = [IO.MemoryStream]::new([byte[]]$key[10..41])
(Get-FileHash -InputStream $raw -Algorithm SHA256).Hash
$raw.Dispose()
```

将第一项与 `SHA256SUMS` 中同名文件的值核对，第二项与独立取得的 Windows 公钥指纹核对。十六进制字母不区分大小写。两项都一致后，在同一窗口执行验签。

```powershell
$sig = [Convert]::FromBase64String((Get-Content -Raw -LiteralPath "$file.sig"))
[IO.File]::WriteAllBytes((Join-Path $PWD "$file.minisig"), $sig)
minisign -Vm "$file" -p stoneflow.pub -x "$file.minisig"
```

## 核对签名结果

确认 Minisign 提示文件和注释都通过验签，再核对 `Trusted comment` 中的 `file` 与安装包完整文件名一致、`version` 与所选版本一致。两端的公钥指纹均为 Ed25519 公钥原始 32 字节的 SHA-256。

全部吻合后，返回[安装说明](README.md#系统要求与安装)。

## StoneFlow CLI

从同一条 `cli-v<版本>` 发行记录下载对应平台的 ZIP、同名 `.zip.sig` 和 `SHA256SUMS`。Mac 的文件名以 `_darwin-arm64.zip` 结尾，Windows 以 `_win32-x64.zip` 结尾。CLI 独立发版，使用本平台专属的 CLI 更新公钥。

1. 通过独立可信渠道取得维护者提供的 **CLI 平台公钥及指纹**，将公钥保存为 `stoneflow.pub.txt`。无法独立核实时请停止安装。
2. 将上方 [Mac](#mac) 或 [Windows](#windows) 步骤中的安装包文件名替换为完整 ZIP 文件名。在解压前核对原始 ZIP 的 SHA-256、公钥指纹、Minisign 签名及受信注释，文件名和完整版本必须一致。
3. 全部通过后，解压到新的空目录。保留原始 ZIP，在解压目录中运行下面的命令，将引号内的路径换成原始 ZIP 的绝对路径。安装助手会联网核对签名渠道和原包。Beta 版保留 `--channel beta`，正式版去掉这两个参数。

Mac

```sh
./stoneflow-manager install --archive "/原始包目录/完整文件名.zip" --channel beta
```

Windows PowerShell

```powershell
.\stoneflow-manager.exe install --archive "C:\原始包目录\完整文件名.zip" --channel beta
```

在包内 `THIRD-PARTY-NOTICES.md` 查阅 Node.js、Zod 和原生助手共用依赖的声明。CLI 与桌面应用分别更新。安装命令不会替你登录，也不会自动注册 Skill。
