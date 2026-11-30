> 现象：`git status` 中文文件名变成 `\344\270\255` 这类八进制转义；`git log` 提交备注中文乱码、方框问号。Windows / Git Bash / PowerShell / VSCode 终端通用，一套配置搞定。

## 一、一键全局配置（优先执行）
打开终端，一次性复制下面4条执行，**全局生效，所有仓库共用**：
```bash
# 1. status 不转义中文路径，解决文件名八进制编码
git config --global core.quotepath false

# 2. 提交信息保存为 UTF-8，保证仓库、跨平台一致
git config --global i18n.commitencoding utf-8

# 3. log 输出使用 UTF-8，解决 git log 提交备注乱码
git config --global i18n.logoutputencoding utf-8

# 4. Git GUI 界面编码
git config --global gui.encoding utf-8
```
Mac 跨平台同步文件名，额外可选：
```bash
git config --global core.precomposeUnicode true
```

查看配置是否写入成功：
```bash
git config --global --list
```
也可以直接编辑 `~/.gitconfig` 文件：
```ini
[core]
    quotepath = false
    precomposeUnicode = true
[i18n]
    commitencoding = utf-8
    logoutputencoding = utf-8
[gui]
    encoding = utf-8
```

## 二、重点：git log 分页 less 乱码（高频坑）
`git log` 默认走 less 分页器，Git 配置好了，但 less 不认 UTF-8，依然乱码。
- Git Bash / Linux / Mac 终端，写入环境变量：
```bash
export LESSCHARSET=utf-8
```
想要永久生效，加到 `~/.bashrc` / `~/.zshrc`。

临时方案（不想改环境变量）：
```bash
# 跳过分页器直接输出，适合快速查看
git --no-pager log
```

Windows PowerShell 补充：
```powershell
$env:LESSCHARSET="utf-8"
```

## 三、终端本身编码设置（很多人漏掉这一步）
Git 配置只是让 Git 输出 UTF-8；**终端本身也要是 UTF-8，否则照样乱码**
1. Git Bash：右键窗口 → Options → Text → Locale `zh_CN`，字符集 `UTF-8`，保存重启
2. Windows 自带 CMD / PowerShell：设置控制台代码页
```cmd
chcp 65001
```
3. VSCode 内置终端：终端编码选择 UTF-8

> 顺序逻辑：Git 输出 UTF-8 → 终端支持 UTF-8 → less 分页器识别 UTF-8，三者缺一不可。

## 四、区分两种乱码，方便定位
1. ✅ `git status` 文件名转义 `\xxx`：核心是 `core.quotepath=false`
2. ✅ `git log` 提交备注乱码：`i18n` 编码 + `LESSCHARSET=utf-8`
3. ✅ 只在 VSCode 内置终端乱码：检查终端编码，不是 Git 的问题

## 五、单仓库局部配置（不想全局生效时）
去掉 `--global`，只对当前仓库生效：
```bash
git config core.quotepath false
git config i18n.commitencoding utf-8
git config i18n.logoutputencoding utf-8
```

## 六、补充说明
- 这套方案兼容 Linux、Mac、Windows，团队统一 UTF-8 是最佳实践，避免 GBK/GB2312 混合编码带来的历史遗留乱码；
- **已经提交进仓库的历史乱码 commit 无法通过上面配置修复**，只能新提交正常；历史日志乱码属于历史编码问题，一般不建议 rewrite 历史。
