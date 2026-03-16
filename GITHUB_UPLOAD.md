# GitHub 上传指南

## 准备工作

所有文件已经准备好在：`/Users/zhangxindan/Downloads/invoice-ledger-matcher-github/`

包含文件：
- ✅ invoice-ledger-matcher.skill (7.5KB) - 打包的 skill 文件
- ✅ README.md - 项目说明文档
- ✅ USAGE.md - 详细使用指南
- ✅ LICENSE - MIT 许可证
- ✅ requirements.txt - Python 依赖
- ✅ .gitignore - Git 忽略文件

## 上传到 GitHub

### 步骤 1：创建 GitHub 仓库

1. 访问 https://github.com/new
2. 填写仓库信息：
   - Repository name: `invoice-ledger-matcher`
   - Description: `自动匹配发票与房租台账的 Claude Code Skill`
   - 选择 Public（公开）或 Private（私有）
   - **不要**勾选 "Initialize this repository with a README"
3. 点击 "Create repository"

### 步骤 2：上传文件

在终端中运行以下命令：

```bash
# 进入项目目录
cd /Users/zhangxindan/Downloads/invoice-ledger-matcher-github

# 初始化 Git 仓库
git init

# 添加所有文件
git add .

# 创建第一次提交
git commit -m "Initial commit: Invoice Ledger Matcher skill"

# 添加远程仓库（替换 YOUR_USERNAME 为你的 GitHub 用户名）
git remote add origin https://github.com/YOUR_USERNAME/invoice-ledger-matcher.git

# 推送到 GitHub
git branch -M main
git push -u origin main
```

### 步骤 3：添加 Release（可选）

1. 在 GitHub 仓库页面，点击 "Releases"
2. 点击 "Create a new release"
3. 填写信息：
   - Tag version: `v1.0.0`
   - Release title: `v1.0.0 - Initial Release`
   - Description:
     ```
     ## 功能特点
     - 自动匹配发票与台账
     - 保留原始格式
     - 生成详细报告
     - 可视化标记

     ## 安装
     下载 invoice-ledger-matcher.skill 文件，然后运行：
     \`\`\`
     claude skill install invoice-ledger-matcher.skill
     \`\`\`
     ```
4. 上传 `invoice-ledger-matcher.skill` 文件作为附件
5. 点击 "Publish release"

## 在 Windows 上使用

### 方法 1：使用 .skill 文件（推荐）

1. 从 GitHub Release 下载 `invoice-ledger-matcher.skill`
2. 在 Windows 上安装 Claude Code
3. 打开 PowerShell 或 CMD，运行：
   ```
   claude skill install invoice-ledger-matcher.skill
   ```

### 方法 2：手动安装

1. 克隆仓库：
   ```powershell
   git clone https://github.com/YOUR_USERNAME/invoice-ledger-matcher.git
   ```

2. 复制到 Claude skills 目录：
   ```powershell
   # Windows 上的 Claude skills 目录通常在：
   # C:\Users\YOUR_USERNAME\.claude\skills\

   xcopy /E /I invoice-ledger-matcher "%USERPROFILE%\.claude\skills\invoice-ledger-matcher"
   ```

3. 安装 Python 依赖：
   ```powershell
   pip install pandas openpyxl
   ```

### 方法 3：直接使用 Python 脚本

1. 从 GitHub 下载仓库
2. 解压 .skill 文件（它实际上是一个 zip 文件）：
   ```powershell
   Rename-Item invoice-ledger-matcher.skill invoice-ledger-matcher.zip
   Expand-Archive invoice-ledger-matcher.zip -DestinationPath invoice-ledger-matcher
   ```

3. 运行脚本：
   ```powershell
   cd invoice-ledger-matcher\scripts
   python match_invoices.py "发票.xlsx" "台账.xlsx" "输出台账.xlsx" "差异报告.xlsx"
   ```

## 更新 README

记得在 README.md 中更新以下内容：
- 将 `YOUR_USERNAME` 替换为你的 GitHub 用户名
- 添加你的联系方式（如果需要）
- 添加实际的 GitHub Issues 链接

## 后续维护

### 更新 skill

当你修改了 skill 后：

```bash
cd /Users/zhangxindan/.claude/skills/invoice-ledger-matcher

# 重新打包
cd /Users/zhangxindan/.claude/skills/skill-creator
python -m scripts.package_skill /Users/zhangxindan/.claude/skills/invoice-ledger-matcher

# 复制到 GitHub 目录
cp invoice-ledger-matcher.skill /Users/zhangxindan/Downloads/invoice-ledger-matcher-github/

# 提交更新
cd /Users/zhangxindan/Downloads/invoice-ledger-matcher-github
git add invoice-ledger-matcher.skill
git commit -m "Update skill: [描述你的修改]"
git push
```

### 创建新版本

```bash
# 打标签
git tag -a v1.1.0 -m "Version 1.1.0: [更新说明]"
git push origin v1.1.0

# 然后在 GitHub 上创建新的 Release
```

## 完成！

现在你的 skill 已经准备好上传到 GitHub 了。

仓库地址将是：`https://github.com/YOUR_USERNAME/invoice-ledger-matcher`

其他人可以通过以下方式安装：
```bash
# 下载 .skill 文件
curl -L -O https://github.com/YOUR_USERNAME/invoice-ledger-matcher/releases/download/v1.0.0/invoice-ledger-matcher.skill

# 安装
claude skill install invoice-ledger-matcher.skill
```
