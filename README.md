# PianpianUI

`PianpianUI` 是一个 DeepSeek Harness Web UI 插件，提供三张可随时切换的全屏背景，支持调节背景透明度和深度。

## 安装

以下两种安装方式任选一种。

### 下载后从本地安装

下载 [PianpianUI ZIP 压缩包](https://github.com/tdyangbo/PianpianUI/archive/refs/heads/main.zip)，解压后用实际目录的绝对路径安装。

```sh
dsh plugin --profile web add "file:E:\software\PianpianUI-main"
```

请将示例路径替换为实际解压路径。该目录中应当可以直接看到 `package.json`、`lib` 和 `assets`，不要使用下载目录或它的上一级目录。

### 从 GitHub 在线安装

```sh
dsh plugin --profile web add git+https://github.com/tdyangbo/PianpianUI.git
```

### 启动 DSH Web UI

```sh
dsh web
```

如果页面仍显示旧效果，请在浏览器中按 `Ctrl + F5` 强制刷新。

## 效果预览

![PianpianUI 背景预览 1](demo1.png)

![PianpianUI 背景预览 2](demo2.png)

![PianpianUI 背景预览 3](demo3.png)

## 安装后的效果

- 聊天主页面默认显示《哀鸿：城破十日记》中的林翩翩背景。
- 侧边栏、输入框、按钮和聊天内容仍保持清晰可读。
- 页面右下角会出现一个 `UI` 调节按钮。
- 打开设置弹窗等非聊天页面时，调节按钮会自动隐藏。

## 切换和调节背景

点击聊天页面右下角的 `UI`，在 `Background` 下选择 `Pianpian`、`Sulianyan` 或 `Pianhui`。背景立即切换，当前透明度和深度保持不变。

- `Opacity`：调节图片透明度。向右拖动，图片更明显；向左拖动，图片更淡。
- `Depth`：调节背景深度。向右拖动，背景更深、更有层次；向左拖动，界面更亮、更柔和。
- 点击 `Reset` 可恢复默认背景 `Pianpian`，并将 `Opacity` 和 `Depth` 分别重置为 48% 和 52%。

背景选择和滑块设置会自动保存在当前浏览器中，刷新页面后仍会保留。

## 更新插件

如果插件已有新版本，先移除旧版本，再重新安装：

```sh
dsh plugin --profile web remove dsh-pianpian-ui
dsh plugin --profile web add git+https://github.com/tdyangbo/PianpianUI.git
dsh web
```

然后在浏览器中按 `Ctrl + F5`。

## 停用插件

如果不想继续使用该 UI 插件，执行：

```sh
dsh plugin --profile web remove dsh-pianpian-ui
dsh web
```

如果页面仍有缓存效果，请按 `Ctrl + F5` 或重新打开浏览器页面。
