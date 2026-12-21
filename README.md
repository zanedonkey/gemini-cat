# Gemini Cat · Google Antigravity 动态主题

原作致谢 [@eliza_huang](https://x.com/eliza_huang) · 非官方粉丝复刻 · [English](README.en.md)

[<img src="./download-zh.png" width="326" alt="下载 Gemini Cat v1.2.3 主题安装包">](https://github.com/zanedonkey/gemini-cat/releases/download/v1.2.3/gemini-cat-theme-plugin.zip)

[直接下载 ZIP](https://github.com/zanedonkey/gemini-cat/releases/download/v1.2.3/gemini-cat-theme-plugin.zip) · 一个安装包包含深色星空和浅色雪境两套主题。

![深色星空与浅色雪境聊天页效果预览](./gemini-cat-preview.jpg)

## 三步安装

1. 下载 [gemini-cat-theme-plugin.zip](https://github.com/zanedonkey/gemini-cat/releases/download/v1.2.3/gemini-cat-theme-plugin.zip)。在发布页下载时，选 **Assets** 下的这个文件即可。
2. 将压缩包里的整个 `gemini-cat` 文件夹解压到 `~/.gemini/config/plugins/`。Windows 用户可以把 `%USERPROFILE%\.gemini\config\plugins\` 粘贴到资源管理器地址栏。打开 `gemini-cat` 后应能直接看到 `plugin.json`。
3. 在 Antigravity 中打开 **Customizations → Plugins → Gemini Cat**，点击 **Apply**。之后可在 **Settings → Appearance → Preset** 切换主题。

哈基米会在输入框上方跑跳、停留和打字，彩虹星星跟随移动。支持系统减少动态效果设置。

## v1.2.3 更新

深浅主题的首页和聊天页会根据窗口宽度淡化两侧松枝与灯光，修复窄窗口下的垂直切边。哈基米保留原来的位置和动作。向上滚动长消息时，部分文字仍可能与哈基米重叠。

## 开发

下载并解压 [完整源码](./Gemini-Cat-source.zip)，进入 `gemini-cat-project` 目录。使用 Python 3 标准库，在仓库根目录运行以下命令。

- `python dev/build_theme.py` 检查配色对比度、XML 和文件大小，生成插件目录及 ZIP。
- `python dev/build_theme.py --install` 同时更新当前用户的全局插件目录。
- `python dev/preview_server.py` 启动本地预览，访问 [深色](http://127.0.0.1:18765/dark-chat-full) 或 [浅色](http://127.0.0.1:18765/light-chat-full) 对话页。按 Ctrl+C 关闭。

分层素材和动画数据位于 `dev/layers/`。详见 [英文说明](README.en.md)。

