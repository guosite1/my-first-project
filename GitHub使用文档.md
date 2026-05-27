# GitHub 使用文档

这份文档用于帮助 GitHub 新手快速完成：配置 Git、创建仓库、提交代码、上传到 GitHub，以及以后日常更新代码。

## 1. 已完成的准备工作

你已经完成了下面这些步骤：

```powershell
git --version
git config --global user.name "guosite1"
git config --global user.email "sirg21734@gmail.com"
```

说明：

- `git --version`：检查电脑是否安装 Git。
- `user.name`：设置提交代码时显示的用户名。
- `user.email`：设置提交代码时绑定的邮箱。

可以用下面命令检查配置是否成功：

```powershell
git config --global --list
```

如果看到类似内容，就说明配置成功：

```text
user.name=guosite1
user.email=sirg21734@gmail.com
```

## 2. Git 和 GitHub 是什么

简单理解：

- Git：你电脑上的代码版本管理工具。
- GitHub：网上保存代码仓库的网站。
- 仓库 Repository：一个项目的代码文件夹。
- 提交 Commit：保存一次代码版本记录。
- 推送 Push：把本地代码上传到 GitHub。
- 拉取 Pull：把 GitHub 上的最新代码下载到本地。

最常用的工作流程：

```text
修改代码 -> git add . -> git commit -m "说明" -> git push
```

## 3. 在 GitHub 创建一个新仓库

1. 打开 GitHub 首页。
2. 点击左侧或右上角的 `New` / `新的` 按钮。
3. 填写仓库名称，例如：

```text
my-first-project
```

4. 选择仓库可见性：

- `Public`：公开，别人可以看到。
- `Private`：私有，只有你和被邀请的人能看到。

5. 新手建议暂时不要勾选复杂选项，直接创建仓库。

创建完成后，GitHub 会给你一个仓库地址，格式类似：

```text
https://github.com/guosite1/my-first-project.git
```

后面上传代码时会用到这个地址。

## 4. 把本地项目上传到 GitHub

假设你的项目文件夹在：

```powershell
D:\share\5.14
```

先进入项目文件夹：

```powershell
cd D:\share\5.14
```

初始化 Git 仓库：

```powershell
git init
```

查看当前文件状态：

```powershell
git status
```

添加所有文件到待提交区：

```powershell
git add .
```

提交一次代码版本：

```powershell
git commit -m "first commit"
```

设置默认分支名为 `main`：

```powershell
git branch -M main
```

连接 GitHub 远程仓库：

```powershell
git remote add origin https://github.com/guosite1/my-first-project.git
```

你的当前仓库地址是：`https://github.com/guosite1/my-first-project.git`

第一次上传：

```powershell
git push -u origin main
```

上传成功后，刷新 GitHub 仓库页面，就可以看到你的代码。

## 5. 以后每次更新代码怎么提交

以后你修改完代码，只需要在项目目录里执行：

```powershell
git status
git add .
git commit -m "说明这次修改了什么"
git push
```

例子：

```powershell
git status
git add .
git commit -m "update camera detection code"
git push
```

中文提交说明也可以：

```powershell
git commit -m "更新摄像头检测代码"
```

## 6. 常用命令速查

```powershell
git --version
```

查看 Git 版本。

```powershell
git config --global --list
```

查看 Git 全局配置。

```powershell
git init
```

把当前文件夹变成 Git 仓库。

```powershell
git status
```

查看哪些文件被修改、添加或删除。

```powershell
git add .
```

添加当前目录下所有改动。

```powershell
git add 文件名
```

只添加某一个文件。

```powershell
git commit -m "提交说明"
```

保存一次代码版本。

```powershell
git push
```

把本地提交上传到 GitHub。

```powershell
git pull
```

从 GitHub 下载最新代码。

```powershell
git clone 仓库地址
```

把 GitHub 仓库下载到本地。

例子：

```powershell
git clone https://github.com/guosite1/my-first-project.git
```

```powershell
git log --oneline
```

查看提交历史。

```powershell
git remote -v
```

查看当前项目连接的是哪个 GitHub 仓库。

## 7. 下载自己的 GitHub 仓库到新电脑

如果以后换电脑，或者想重新下载项目：

```powershell
cd D:\share
git clone https://github.com/guosite1/my-first-project.git
cd my-first-project
```

然后就可以继续修改代码。

## 8. 常见问题

### 问题 1：提示 `fatal: not a git repository`

意思是：当前目录不是 Git 仓库。

解决：

```powershell
cd 你的项目目录
git init
```

或者进入已经存在 `.git` 的项目目录。

### 问题 2：提示 `remote origin already exists`

意思是：远程仓库地址已经添加过了。

查看当前远程地址：

```powershell
git remote -v
```

如果想修改远程仓库地址：

```powershell
git remote set-url origin https://github.com/guosite1/my-first-project.git
```

### 问题 3：`git push` 要求登录

第一次上传时，GitHub 可能会弹出浏览器或登录窗口。

按提示登录你的 GitHub 账号即可。

如果使用 HTTPS 地址，GitHub 现在通常会用浏览器授权或 Token 登录，而不是直接输入账号密码。

### 问题 4：提示没有东西可以提交

如果看到类似：

```text
nothing to commit, working tree clean
```

意思是当前代码没有新变化，不需要提交。

### 问题 5：不知道当前在哪个目录

PowerShell 查看当前目录：

```powershell
pwd
```

查看当前目录文件：

```powershell
ls
```

进入目录：

```powershell
cd 目录路径
```

返回上一级：

```powershell
cd ..
```

## 9. 新手推荐习惯

每次开始写代码前：

```powershell
git pull
```

每次写完一个小功能后：

```powershell
git status
git add .
git commit -m "清楚说明这次修改"
git push
```

提交说明尽量写清楚，例如：

```text
add login page
fix camera detection bug
update README
优化检测结果显示
修复图片路径错误
```

## 10. 最小记忆版

如果只记一套命令，就记下面这套：

```powershell
git status
git add .
git commit -m "这次修改的说明"
git push
```

第一次上传新项目时，多做这几步：

```powershell
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/guosite1/my-first-project.git
git push -u origin main
```

学 GitHub 不需要一次学完所有概念。你先熟练掌握 `add`、`commit`、`push`，就已经可以正常管理和上传自己的代码仓库了。
