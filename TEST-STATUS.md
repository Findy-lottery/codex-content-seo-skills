# 测试状态（2026-11-30）

选定回归集与网站抽样测试，不是全部上游测试，不保证所有扩展兼容。

| 套件 | 通过 | 跳过 |
|---|---:|---:|
| Blog | 37 | 4 |
| GEO | 17 | 0 |
| SEO | 191 | 2 |
| 合计 | 245 | 6 |

原始回归日志在 validation/。Blog 初次测试的 Windows 路径显示差异修复后已重跑；上表只统计最新结果。跳过不计通过。

## 实测能力与限制

| 能力 | 状态 |
|---|---|
| Blog 评分、hygiene | 已运行 |
| Blog HTML 与浏览器 PDF | 已生成文件 |
| Blog 发布前五道检查 | 已执行，测试稿被拦截，不代表可发布 |
| GEO 抓取、可引用性评分、llms.txt 验证与生成 | 已运行 |
| SEO HTML 解析、45 项页面检查、Schema 检查 | 已运行 |
| SEO managed runtime 与浏览器依赖 | 环境就绪，不等于联网渲染通过 |
| SEO 在线渲染、漂移基线 | 被原版代理安全检查阻止 |
| SEO sitemap discovery | 同一安全检查受阻；另行读取 XML 成功不能算此脚本通过 |
| TLS transport | 代理环境下跳过 |
| PageSpeed | 公共免密钥配额受限 |
| GEO PDF | 未验证 Pandoc/Chrome 平台路径 |
| Google/GSC/GA4、DataForSEO 等账号接口 | 未配置凭据，未端到端验证 |
| 高级模型、图片/音频与其他扩展 | 保留源码，未逐项端到端验证 |

## 网站抽样

对象 https://gtwireropes.com/ ：首页、文章、分类页、robots.txt、sitemap_index.xml、llms.txt 均返回 HTTP 200。首页 45 项检查发现 2 项问题：描述超过工具长度阈值、6 个泛化链接文本。llms.txt 有效，6 节、7 个链接；站点地图入口含 5 个子图，未全部抓取。

文章 /galvanized-vs-stainless-steel-wire-rope/ 的 15 个文本块可引用性平均分 34.9，仅为启发式指标，不代表实际 AI 曝光率。产品 /products/1x19-stainless-steel-wire-rope/ 仅检测到 BreadcrumbList，未检测到 Product；是否采用商家商品标记取决于业务需求。

未使用 Ubersuggest，未修改网站。测试稿、网站快照和本机环境不纳入发布包。
