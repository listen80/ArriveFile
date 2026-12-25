# ArriveFile

Sublime Text 辅助插件：在编辑器里快速**跳转到引用的文件**、**复制当前文件名**、**打开文件所在文件夹**。纯 Python，无第三方依赖。

## 预览

<https://listen80.github.io/ArriveFile/>

## 功能

| 功能 | 触发方式 | 说明 |
| --- | --- | --- |
| 悬浮打开引用文件 | 鼠标悬浮在代码上 | 识别 `from '...'`、`require('...')`、`src="..."`、`href="..."` 中的路径，弹窗点击即跳转到对应文件（相对当前文件目录解析，自动补全扩展名） |
| 复制文件名 | 编辑器右键菜单 `Copy File Name` | 把当前文件的基名（不含目录）写入剪贴板 |
| 打开所在文件夹 | 侧栏右键 `Open Folder...` | 调起系统文件管理器打开当前文件所在目录 |

快捷键：`Alt + M`（Windows，另附 OSX / Linux 键位文件）。

## 目录结构

```
ArriveFile/
├── ArriveFile.py              # 悬浮监听：识别引用路径并弹窗跳转
├── copyFileName.py            # Copy File Name 命令：复制文件名到剪贴板
├── openFolder.py              # Open Folder 命令：打开所在文件夹
├── Context.sublime-menu       # 编辑器右键菜单
├── Side Bar.sublime-menu      # 侧栏右键菜单
├── Main.sublime-menu          # Preferences → Package Settings 入口
├── ArriveFile.sublime-settings
├── Default (Windows).sublime-keymap
├── Default (OSX).sublime-keymap
└── Default (Linux).sublime-keymap
```

## 安装

1. Sublime Text 菜单 `Preferences → Browse Packages...` 打开 Packages 目录；
2. 把本仓库文件放入 `Packages/ArriveFile/` 目录；
3. 重启 Sublime Text 生效。

## 环境

- Sublime Text 3 / 4，Python 插件 API。
