# Gemini Cat · Google Antigravity 动态主题

原作致谢 [@eliza_huang](https://x.com/eliza_huang) · 非官方粉丝复刻

深色星空和浅色雪境两套配色。哈基米会在输入框上方跑跳、停留和打字，彩虹星星跟随移动。支持系统减少动态效果设置。

## v1.2.3 更新

深浅主题的首页和聊天页会根据窗口宽度淡化两侧松枝与灯光，修复窄窗口下的垂直切边。哈基米保留原来的位置和动作。向上滚动长消息时，部分文字仍可能与哈基米重叠。

## 安装 v1.2.3

1. 下载 [主题安装包](./gemini-cat-theme-plugin.zip)，将其中的整个 `gemini-cat` 文件夹解压到 `~/.gemini/config/plugins/`。
2. Windows 下确认文件位于 `%USERPROFILE%\.gemini\config\plugins\gemini-cat\plugin.json`。
3. 在 Antigravity 的 Customizations → Plugins → Gemini Cat 中选择 Apply。可在 Settings → Appearance → Preset 切换主题。

## 开发

下载并解压 [完整源码](./Gemini-Cat-source.zip)，进入 `gemini-cat-project` 目录。使用 Python 3 标准库，在仓库根目录运行以下命令。

- `python dev/build_theme.py` 检查配色对比度、XML 和文件大小，生成插件目录及 ZIP。
- `python dev/build_theme.py --install` 同时更新当前用户的全局插件目录。
- `python dev/preview_server.py` 启动本地预览，访问 [深色](http://127.0.0.1:18765/dark-chat-full) 或 [浅色](http://127.0.0.1:18765/light-chat-full) 对话页。按 Ctrl+C 关闭。

分层素材和动画数据位于 `dev/layers/`。详见 [英文说明](README.en.md)。

