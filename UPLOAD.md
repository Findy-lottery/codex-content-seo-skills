# 上传 GitHub

本包包含约 1700 个源文件。推荐使用 GitHub Desktop 提交整个文件夹，避免网页上传大量文件时遗漏隐藏目录。

1. 解压 ZIP，找到含 README.md 和 .agents 的 codex-content-seo-skills 文件夹。
2. 在 GitHub Desktop 新建本地仓库，选择该目录（或将目录内容复制到新仓库根目录）。
3. 检查变更中包含 .agents/skills 下三个技能和 upstream 源码。
4. 提交，例如 Prepare Codex content and SEO skills prerelease。
5. Publish repository，名称 codex-content-seo-skills，取消 Keep this code private，发布为公开仓库。
6. 检查 GitHub 仓库中 README.md、LICENSE、TEST-STATUS.md 和 .agents/skills 均可见。

如果用 Git 命令，在解压目录内执行：

```text
git init
git add .
git commit -m "Prepare Codex content and SEO skills prerelease"
git branch -M main
```

然后在 GitHub 创建同名空的公开仓库，按照该仓库页面提供的 remote add 和 push 命令上传。不要在 GitHub 创建时额外初始化 README，以避免首推冲突。

ZIP 可额外作为 Release 附件，但应先上传解压后的源码。整个包不包含本机虚拟环境、API 密钥或本次网站测试稿。
