# 从一次 push 到可访问的网页

可同时打开 [工作流定义](https://github.com/Irk2wd/framepacer-lab/blob/main/.github/workflows/pipeline.yml) 和 [一次真实的成功运行](https://github.com/Irk2wd/framepacer-lab/actions/runs/50231169543)，按下面的顺序检查。

## 有哪几台机器，各自做了什么

1. `unit` 用矩阵展开为两台机器。在 Ubuntu + Node 22 和 Windows + Node 24 上各跑一遍 `npm test`。计算逻辑不需要第三方运行库，单元测试也不需要安装浏览器。
2. `verify` 用 `needs: unit` 等待两个环境都通过。它获得一台新的 Ubuntu 运行机，检出同一提交，用锁文件安装浏览器测试工具，构建站点，测试 Chrome 下的交互和五种宽度。
3. 将固定帧时间样本输入 CLI，输出 `report.json`，把摘要写入运行详情。如果 P99 增幅超过 10% 或平均 FPS 降幅超过 5%，命令返回 1。输入或参数错误时返回 2。
4. `evidence-提交哈希` 尽量保留本次可用的证据，包括报告、屏幕截图和版本号。保留期设为 14 天。即使上一步失败也会尝试保存。可登录 GitHub，在运行的 Summary → Artifacts 下载。若运行机提前终止，文件也可能没有生成。

CI 检查模拟数据的计算与判定逻辑。它不会在 GitHub 机器上运行真实游戏，也不能替代实际 GPU 性能测试。

## 什么事件会改变外部状态

| 触发事件 | 自动检查 | 发布行为 |
| --- | --- | --- |
| 面向 main 的代码变更检查 | 测试、浏览器、模拟数据检查 | 不发布 |
| 手动 Run workflow | 可选 tuned 或 spikes | 不发布 |
| 推送到 main | 默认使用 tuned | 成功后把本次构建部署到 Pages |
| 推送匹配 v* 的标签 | 检查通过并验证标签与 package.json 版本一致 | 上传压缩包、模拟报告和 SHA256SUMS 到 Release，Pages 保持原样 |

`needs` 只解决先后关系，不能把文件送到另一台机器。部署任务读取 `github-pages` 产物。发布任务下载 `release-files`，核对校验和后才创建版本。构建阶段只读仓库内容，部署阶段单独获得 Pages 和 OIDC 权限，版本任务单独获得写入 Release 的权限。

## 首版可以核对的三次运行

1. 看 [#5 的分支检查](https://github.com/Irk2wd/framepacer-lab/actions/runs/50231888648)。两台测试机和浏览器检查都通过，部署和发布均跳过。[主分支规则](https://github.com/Irk2wd/framepacer-lab/rules/29877117)还要求两项 CodeQL 扫描，管理员保留绕过权限。这次等五项检查都完成才合入。
2. 看[合入 main 后的运行](https://github.com/Irk2wd/framepacer-lab/actions/runs/50232108885)。打开 Deploy Pages，再点环境网址。到站点的 `revision.txt` 核对实际部署的提交。
3. 看[版本标签触发的运行](https://github.com/Irk2wd/framepacer-lab/actions/runs/50232140675)。`v1.0.0` 与上一步指向相同提交，但它会单独构建、执行检查并走发布任务。可在[版本页](https://github.com/Irk2wd/framepacer-lab/releases/tag/v1.0.0)取回 ZIP、JSON 和校验清单。

在 Windows 上把三个文件下载到同一目录，运行以下命令。前两项输出的摘要应与清单里对应文件的摘要相同。校验和用于核对内容一致性。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\framepacer-site.zip, .\report.json
Get-Content -LiteralPath .\SHA256SUMS
```

## 故意失败一次，应该看到什么

在 [Verify and deliver](https://github.com/Irk2wd/framepacer-lab/actions/workflows/pipeline.yml) 中选择 Run workflow → scene → spikes。这份样本的 P99 增幅约 70.3%，所以 **Check synthetic frame-time regression** 应该失败。可直接打开[保留的失败记录](https://github.com/Irk2wd/framepacer-lab/actions/runs/50231273126)。两项跨平台测试通过，报告阶段发现回退，两个发布任务均被跳过。历史运行的附件可能过期，步骤和摘要仍可辅助定位。

手动运行本身不满足发布条件。即便选的是 tuned 且全部通过，也不会更新网站。若部署后网站看起来没有变化，打开 [revision.txt](https://irk2wd.github.io/framepacer-lab/revision.txt) 对照目标提交，检查本次是提交到了 main 还是仅打了版本标签。

## 扫描成功为什么还会有告警

[CodeQL](https://github.com/Irk2wd/framepacer-lab/actions/workflows/security.yml) 独立检查 JavaScript 与 GitHub Actions。扫描任务成功说明完成了分析，是否存在问题应查看 [Security and quality](https://github.com/Irk2wd/framepacer-lab/security)。本项目第一次分析预览服务时，扫描发现请求路径参与了磁盘路径构造。修复后服务启动时只加载列明的文件，请求到来只查内存表。[查看修复](https://github.com/Irk2wd/framepacer-lab/commit/c561b18)

Dependabot 负责依赖风险提示和定期检查更新。凭据扫描与推送保护帮助降低密钥误入仓库的风险。确认告警时先核对触发提交和分析范围，避免把无告警理解为代码没有风险。

## Insights 和 Settings 分别解决什么问题

- [Pulse](https://github.com/Irk2wd/framepacer-lab/pulse) 可以回看最近关闭和新增的任务。[Traffic](https://github.com/Irk2wd/framepacer-lab/graphs/traffic) 需要相应权限，只统计仓库访问和完整克隆，不等于工具的使用人数。
- [Settings](https://github.com/Irk2wd/framepacer-lab/settings) 由管理员设置权限和规则。Actions 配置可用操作，Pages 选择 GitHub Actions 作为发布来源，Environments 管部署目标，Rules 管主分支限制。只读访问者可能不会看到这些页面。
- 若想修改工作流，先在分支上运行测试。更新发布规则前，先列出哪些事件、分支和任务真正需要写权限。

[协作练习](Workflow) · [返回手册](Home)
