# Windows Git Ref Guard

用于解决 Windows 上 `git fetch` / SourceTree 拉取失败的问题：远端分支名包含 Windows 文件名不支持的字符，导致 Git for Windows 无法创建本地 remote-tracking ref。

## 问题原因

Git 分支名可以包含 `<`、`>` 等字符，但 Windows 文件名不能包含：

```text
< > : " \ | ? *
```

Git for Windows 拉取远端分支时，会在 `.git/refs/remotes/...` 下创建本地 ref 文件。如果远端分支名包含这些字符，就会报错：

```text
Unable to create '.git/refs/remotes/origin/feature/windows-invalid-ref-test-<div>.lock':
Invalid argument
```

## 工具做什么

本工具会扫描远端分支，把 Windows 不兼容的分支加入当前仓库本地 `.git/config` 的排除规则。

它只修改本地配置，不会：

- 删除远端分支
- 重命名远端分支
- 修改代码文件
- 修改 Git 历史

## 快速使用

从 [Releases](https://github.com/DanielDcool/windows-git-ref-guard/releases) 下载 `windows-git-ref-guard.exe`，然后在出问题的仓库根目录执行：

```bat
windows-git-ref-guard.exe --apply --fetch
```

如果从源码运行：

```bat
python -m pip install .
cd path\to\your\repo
windows-git-ref-guard --apply --fetch
```

## 预览模式

不加参数时只预览，不写入配置：

```bat
windows-git-ref-guard.exe
```

## SourceTree

在仓库目录执行一次：

```bat
windows-git-ref-guard.exe --apply --fetch
```

之后 SourceTree 会读取同一份 `.git/config`，普通拉取即可跳过坏分支。

也可以参考 [docs/sourcetree.md](docs/sourcetree.md) 配置 SourceTree Custom Action。

## 如果一开始就 clone 失败

如果目标仓库已经存在异常分支，普通 clone 可能直接失败。可以先下载 exe，然后手动初始化仓库：

```bat
mkdir affected-repo
cd affected-repo
git init
git remote add origin git@github.com:owner/affected-repo.git
windows-git-ref-guard.exe --apply --fetch
git checkout main
```

如果默认分支不是 `main`，请替换成实际默认分支。

## Demo 仓库

复现问题的仓库放在：

[DanielDcool/windows-git-ref-guard-test](https://github.com/DanielDcool/windows-git-ref-guard-test)

正式工具仓库不会包含异常分支，避免 Windows 用户连工具本身都无法 clone。
