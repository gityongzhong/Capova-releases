# Capova

> 本地优先的桌面曲谱工作台 —— 一份谱就是一个文件，拖进来就能看；转调、变调夹、和弦指法，一键就位。

不做曲谱门户，只管好自己的谱：排得好看、练琴顺手、演出看得清。**全离线运行**，谱面与导出图都在本机，不上传任何服务器。

![Capova 介绍](assets/intro.png)

## 下载

| 文件 | 说明 |
| --- | --- |
| [Capova-v0.1.0-portable.zip](Capova-v0.1.0-portable.zip) | 免安装便携版，解压即用 |
| [Releases](../../releases/latest) | 最新版与历史版本 |

> 本仓库只放便携版，源码在 [gityongzhong/Capova](https://github.com/gityongzhong/Capova)（MIT 开源）。

## 使用

1. 下载 `Capova-v0.1.0-portable.zip`，解压到固定目录（例如 `D:\Capova`）
2. 双击 `Capova.exe`
3. 曲谱库就是 exe 同目录下的 `曲谱/` 文件夹，把 `.chordpro` 文件拖进窗口即可导入

不写注册表、不装运行库，整个文件夹拷到 U 盘也能带走。**解压后的目录不能删、不能移动**——曲谱库与设置都存这里。

## 功能

| 功能 | 说明 |
| --- | --- |
| ChordPro 谱面 | 标准格式（`.chordpro` / `.pro` / `.cho` / `.txt`），和弦对在歌词正上方，扫一眼就知道这一句换什么和弦 |
| 一键转调 | 12 个调随便切，和弦指法图跟着自动重画，不用另抄一份 |
| 变调夹 | `{capo: N}` 或 `{变调夹: N品}`，夹几品标几品，整谱实时移调 |
| 和弦指法图 | 谱面自带手型图（xxo 写法，含横按），默认放在曲名下方，可开关 |
| 分段与节奏 | 主歌 / 副歌 / 间奏分块，节奏型（拍号、扫弦分解写法）一起带上 |
| 文件夹分类 | 按歌手建夹子，拖一下就归档，几百首也不乱 |
| 演出模式 | 纯黑大字单栏，台上看得清，一屏到底不打断 |
| 高清分享图 | 1× / 2× / 3× 三档导出，可选四周留边 + 卡片阴影，直接发朋友圈 |
| 就地编辑 | 谱面上点字改词、换和弦，所见即所得；编辑器带语法高亮与实时预览 |
| 本地优先 | 曲谱、设置、导出图全在本机；删除先进回收站，误删能捡回来 |

## 系统要求

- Windows 10 / 11（64 位）
- 需要系统自带的 WebView2 运行时（Win11 已内置；Win10 若缺失，装一次 [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) 即可）
- 免安装，无需额外运行库

## 许可

MIT © 2026 小洪師兄 Studio (YONGZHONG)。源码、修改、商用、再分发都不受限，详见 [LICENSE](LICENSE)。

## 反馈

问题与建议请提 [Issue](../../issues)，或访问 [hongshixiongstudio.cn](https://hongshixiongstudio.cn)。
