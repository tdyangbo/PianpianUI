# PianpianUI 上传与拉取指南

适用于 Windows 命令提示符（CMD）。本地项目已经关联 [GitHub 仓库](https://github.com/tdyangbo/PianpianUI)，无需重新初始化。逐步执行命令，遇到报错先停下。

## 第一步　确认项目目录

每次新开 CMD，先执行下面三行。

```bat
cd /d "E:\software2\codex_project\pianpian"
git status -sb
git remote -v
```

确认当前分支是 `main`，`origin` 的拉取和推送地址都是 `https://github.com/tdyangbo/PianpianUI.git`。如果只想下载最新改动，直接跳到「日后拉取更新」。

## 上传本次修改

### 1. 检查并暂存文件

这次要上传插件代码、README 和本指南。先检查改动，再把这三个文件加入待提交清单。

```bat
git diff --stat
git add -- lib/client.js README.md GITHUB_GUIDE.md
git diff --cached --stat
```

新文件在暂存前只会出现在 `git status` 的 `??` 行。确认最后一条命令列出的文件都要上传。以后更新时，按实际改动替换文件名。

### 2. 保存本地提交

```bat
git commit -m "修复插件重新启用问题，补充背景切换说明和 GitHub 操作指南"
git status -sb
```

到这里改动只保存在本机。以后提交时把引号内的说明换成本次修改内容。

### 3. 检查 GitHub 是否有新提交

```bat
git fetch origin
git status -sb
```

`fetch` 更新远程分支记录，工作目录里的代码保持原样。确认没有未提交文件后，根据第一行判断下一步。

| 状态 | 操作 |
| --- | --- |
| 只有 `ahead` | 直接执行第 4 步 |
| 同时有 `ahead` 和 `behind` | 执行 `git rebase origin/main`，成功后执行第 4 步 |
| 只有 `behind` | 执行 `git pull --ff-only origin main`，无需推送 |
| 两者都没有 | 已同步，无需推送 |

在 GitHub 网页编辑 README 或上传图片也会产生远程提交。`rebase` 会把本地尚未推送的提交重新应用到远程最新版本之上。

### 4. 推送并确认

```bat
git push origin main
git status -sb
git log -1 --oneline
```

推送成功后，打开 [main 分支提交记录](https://github.com/tdyangbo/PianpianUI/commits/main/)，核对最新提交和本地显示的短编号。

## 日后拉取更新

在原有项目目录中执行「第一步」。如果有本地改动，先提交要保留的修改。工作区干净后执行下面两行。

```bat
git pull --ff-only origin main
git status -sb
```

出现 `Already up to date.` 表示本地已包含远程最新提交。如果提示无法快进合并，回到上传流程第 3 步检查双方的提交。

在新电脑上首次下载时，先进入打算存放项目的父目录，再执行一次克隆。下面的命令会新建 `pianpian` 文件夹。

```bat
git clone https://github.com/tdyangbo/PianpianUI.git pianpian
```

拉取只更新本地源码。要更新 DSH 中已安装的插件，请按 [README 的更新说明](README.md#更新插件) 操作。

## 常见问题

- **推送被拒绝，提示 `fetch first`**。回到上传流程第 3 步，重新检查远程提交。避免强制推送。
- **出现 `CONFLICT`**。执行 `git status` 查看冲突文件。编辑文件，保留需要的内容并删除冲突标记。若只有 README 冲突，执行 `git add -- README.md`，再执行 `git rebase --continue`。如果不确定如何合并，可在变基期间执行 `git rebase --abort` 回到变基前。直接使用 `--skip` 会跳过当前整条提交。
- **连接超时或被重置**。检查网络和代理，恢复连接后重试失败的命令。已成功创建的本地提交会保留，无需重复提交。
