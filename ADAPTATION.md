# 移植说明

- 三个 Codex SKILL.md 负责路由，完整上游工作流按需读取。
- 上游 SKILL.md 改名 WORKFLOW.md，相关 Markdown 与 Python 引用同步调整，避免被重复发现为 Codex 技能。
- 源码来自 upstream-lock.json 的固定提交；未打包上游 .github 与 .devcontainer 配置。
- scripts/codex_runtime.py 创建隔离环境，SEO 委托原版 managed runtime；不使用原版 Claude 安装器。
- 运行数据、浏览器、语料、审核状态与漂移数据通过环境变量放入专用运行目录。
- Blog 增加固定提交及 SHA-256 校验的 NLTK cmudict 下载器；没有关闭 NLTK 网络安全检查。
- Blog quality_gate.py 统一 Windows 输出路径格式；GEO CRM 和 SEO 漂移目录支持环境变量。具体修改文件见各技能 upstream-lock.json 的 localPatches。
- 保留原版 URL 安全检查。代理、安全校验、缺少凭据或配额导致的失败必须如实报告。
- 上游 Claude 角色和工具名称只作为流程指导；不宣称已安装 Claude 插件或已具备所有外部工具。
- 包中保留上游示例与文档，示例输出不是本次真实执行证据。
