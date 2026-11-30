# Codex Content & SEO Skills

三个 Claude Code 开源项目的 Codex 适配包。包含三个技能入口、固定版本的上游源码与工作流、隔离 Python 运行器。当前为预发布版本：核心路径已抽测，不保证所有扩展可直接运行。

| Codex 技能 | 用途 | 上游 |
|---|---|---|
| blog-content | 博客研究、写作、评分、审核、HTML/PDF 输出 | [claude-blog](https://github.com/AgriciDaniel/claude-blog) |
| geo-seo | GEO 审计、抓取、可引用性分析、llms.txt | [geo-seo-claude](https://github.com/zubair-trabzada/geo-seo-claude) |
| seo-workflows | 技术 SEO、页面、Schema、内容与扩展工作流 | [claude-seo](https://github.com/AgriciDaniel/claude-seo) |

## 安装到项目

将本仓库 `.agents/skills/` 中的三个文件夹复制到目标项目的 `.agents/skills/`，然后在 Codex 打开该项目；必要时重新开始会话。也可以在本仓库内直接使用。不要执行上游 Claude 安装器；本包使用下述 Codex 运行器。

示例请求：

- 使用 $blog-content 为我的网站准备博客草稿，并运行质量检查。
- 使用 $geo-seo 审计指定网站，区分实际抓取证据与推断。
- 使用 $seo-workflows 检查页面与结构化数据。

## Python 环境

本次实测环境为 Windows、Python 3.13。其他系统及 Python 版本未完成实测。设置会下载依赖；可选 API 仍需单独配置。以下命令在仓库根目录执行，三个环境互相隔离：

```powershell
python .agents/skills/blog-content/scripts/codex_runtime.py --runtime-root .runtime setup
python .agents/skills/geo-seo/scripts/codex_runtime.py --runtime-root .runtime setup
python .agents/skills/seo-workflows/scripts/codex_runtime.py --runtime-root .runtime setup
```

将 `setup` 改为 `doctor` 可检查环境。博客 HTML/PDF 浏览器依赖使用 `setup --extra presentation`；安装浏览器可能需要较大下载量。SEO 安装默认包含浏览器，可用 `setup --skip-browser` 跳过。运行时始终使用同一个 `--runtime-root`。

```powershell
python .agents/skills/geo-seo/scripts/codex_runtime.py --runtime-root .runtime run scripts/fetch_page.py https://example.com/
python .agents/skills/blog-content/scripts/codex_runtime.py --runtime-root .runtime run scripts/analyze_blog.py --help
python .agents/skills/seo-workflows/scripts/codex_runtime.py --runtime-root .runtime run parse_html.py --help
```

脚本参数以各脚本 `--help` 为准。上游命令里的 Claude 工具名及斜杠命令只是流程参考，需由 Codex 使用实际可用工具执行。外部服务连接不会随源码安装自动获得。

## 验证范围

2026-11-30 选定回归测试：245 通过、6 跳过，不是完整功能覆盖率。目标网站只做抽样读取，没有修改或发布网站；未使用 Ubersuggest。见 [测试状态](TEST-STATUS.md)、[工作流清单](CAPABILITIES.md) 和 [移植说明](ADAPTATION.md)。

联网渲染、漂移监测受原版代理安全校验限制；PageSpeed 遇到公共额度限制。账号接口、高级模型与部分扩展尚未端到端验证。源码随包提供不等于功能全部通过。

## 上传 GitHub

建议仓库名 `codex-content-seo-skills`，公开。详见 [上传说明](UPLOAD.md)。上传完整目录内容，包括隐藏的 `.agents`；不要仅将 ZIP 作为仓库唯一文件。

## 来源与许可证

适配层采用 MIT；上游版权与许可证保留在各 `upstream/` 及 `licenses/` 中。第三方素材、数据或依赖仍按其原有许可使用。固定来源提交及补丁列表见 [upstream-lock.json](upstream-lock.json)。本项目不是上游官方发行，也不代表上游作者背书。
