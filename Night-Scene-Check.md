# 城市夜景 · 中画质复测手册

我的任务是判断收到的 Windows 候选包能否交付。**在同一次构建上同时核对耗时与画质**，才能避免拿第一包的成绩和第二包的画面拼出一个结论。

[岗位实操](https://github.com/Irk2wd/framepacer-lab/blob/main/docs/night-bridge.md) · [练习对照画面](https://irk2wd.github.io/framepacer-lab/night/) · [开发 #6](https://github.com/Irk2wd/framepacer-lab/issues/6) · [验收 #7](https://github.com/Irk2wd/framepacer-lab/issues/7) · [手册任务 #8](https://github.com/Irk2wd/framepacer-lab/issues/8)

## 我拿到了哪一包？

1. 打开 #6 最新的交包评论，点链接到 **Night Bridge CI**。核对分支 `lab/night-bridge`、运行 ID 和 commit。运行 ID 是链接 `/actions/runs/` 后的数字。
2. 在 Summary 底部点 **Artifacts → night-bridge-运行ID**。先解压外层文件。保留 `NightBridge-win64.zip` 和 `SHA256SUMS`，在它们所在的文件夹打开 PowerShell。
3. 执行 `Get-FileHash .\NightBridge-win64.zip -Algorithm SHA256`。与 `SHA256SUMS` 和 #6 交包记录比较，英文字母大小写无关。不同就停下来重新确认包。
4. 把内层 ZIP 解压到独立目录，打开 `index.html`。页脚显示的运行 ID 和提交号要与这次 CI 一致。可以直接看预先渲染好的帧，无需运行程序或安装工具。

## 我怎样判断结果？

| 我核对的内容 | 操作与原因 | 本次约定 |
| --- | --- | --- |
| 同一个镜头 | 选中画质，固定横移过桥片段。包内已经按提交的设置生成了回放。 | 480 × 270，11.00 到 12.95 秒，共 40 帧。每秒播放 20 帧方便观察。 |
| 预算 | 读页面的模型 P95，再看构建记录 `report.json`。40 个值按从小到大排，第 38 个就是本例的 P95。 | ≤ 16.7 ms。采样开销按教学公式计算，没有采集显卡时间。 |
| 画面 | 点「定位 12 秒」，盯住局部放大里的细竖线。连续按「下一帧」约 8 次，再循环播放。 | 允许边缘随移动逐渐变淡或变深。整根栏杆突然消失、重新出现，或大批跳黑时退回。 |

先用[三种采样对照](https://irk2wd.github.io/framepacer-lab/night/)练眼力。同一帧切换 Full、Point 和 Coverage。Full 供对照，模型 P95 为 20.8 ms。Point 为 14.1 ms，点采样容易漏掉细杆。Coverage 为 14.5 ms，按像素覆盖范围保留细线。**验收意见要来自下载的那一包**。真实项目还需在固定硬件上做 GPU 测量。

## 我在哪里签字？

- **退回**。在 #7 单独一行写 `REJECT 运行ID`，替换成真实数字。再补一行观察结果，例如「12.00 s 起，横移时细杆成排跳黑，预算通过，画面退回」。保持 #7 打开，重开 #6，把它移回 In Progress。
- **通过**。从目标 CI 的 Summary 直接复制 `ACCEPT` 开头的一整行，用仓库所有者账号单独贴在 #7 新评论里，不带反引号。再记录采样、模型 P95 和画质结论。按完成关闭 #7，把 CI 链接交给项目经理。
- **换包后重测**。同名文件、同一分支都不足以证明是同一包。运行 ID 或内层 ZIP 散列变化，我就重新检查。发布工作流只接受最新提交的 Coverage 包，并复核所有者在 #7 留下的对应签字。

## 我如何确认交付完成？

项目经理从 [Night Bridge Release](https://github.com/Irk2wd/framepacer-lab/actions/workflows/night-release.yml) 选 main，输入已验收的 **CI** 运行 ID。先 `check`，读 Summary 的 HOLD 或 READY。准备公开发布才点 `publish`。从 [Releases](https://github.com/Irk2wd/framepacer-lab/releases) 下载 Windows ZIP，与 #7 的散列再比一次。确认无误后关闭 v2.4.1 里程碑。
