# PortableBrowser-update

便携浏览器（Windows）的更新清单仓库，只放 `update.json`。程序启动时静默检查（默认 3 天一次），也可从菜单 ☰ → 检查更新 手动检查。

## 清单字段

| 字段 | 说明 |
| --- | --- |
| `versionCode` | 整数版本号，唯一比较依据，发版必须 +1 |
| `versionName` | 显示用版本号，如 1.2.0 |
| `packageUrlDoubao` | 豆包 CDN 直链（优先使用） |
| `packageUrlGithub` | GitHub Release 资源直链，可为空 |
| `size` | 更新包字节数，下载后比对 |
| `sha256` | 更新包 SHA-256，下载后校验，不符则删除并报错 |
| `releaseDate` | ISO 时间，如 2026-12-10T04:46:27Z；版本号相同时取更晚的一份 |
| `notes` | 更新说明，在提示框里展示 |

## 客户端读取顺序

1. `api.github.com/repos/honkainexusanima/PortableBrowser-update/contents/update.json`（最实时）
2. `cdn.jsdelivr.net/gh/honkainexusanima/PortableBrowser-update@main/update.json`（国内快，可能有缓存）
3. `raw.githubusercontent.com/.../update.json?t=<时间戳>`（绕缓存）

三路取版本号最高的一份；版本号相同则取 `releaseDate` 更晚的一份。

## 发版流程

1. 改 `AppInfo.cs` 的 `VersionCode`(+1) 与 `VersionName`，同步 csproj 的 `<Version>`
2. `dotnet publish -c Release -r win-x64 --self-contained true -o dist`
3. 删除 dist 里的 `*.xml`、`Microsoft.Web.WebView2.Wpf.dll`、`createdump.exe`，压缩为套一层 `PortableBrowser` 目录的 zip
4. 上传 zip 拿直链，把 `size` 与 `sha256` 写进本仓库的 `update.json`
5. 客户端下载后校验大小与 SHA-256，通过则关闭主程序→ PowerShell 覆盖文件→ 自动重启，`UserData` 与 `config.json` 不动

程序内可在 `config.json` 里用 `UpdateUrl` 指向自建清单地址，覆盖默认三路源。
