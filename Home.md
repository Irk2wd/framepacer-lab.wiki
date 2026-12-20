# FramePacer Lab 实验手册

## 我正在验收夜桥补丁 v2.4.1

我从 [开发交包记录 #6](https://github.com/Irk2wd/framepacer-lab/issues/6) 下载本次构建，按 [城市夜景 · 中画质复测手册](Night-Scene-Check) 核对第 12 秒的栏杆和模型耗时，再到 [验收任务 #7](https://github.com/Irk2wd/framepacer-lab/issues/7) 记录退回或通过。第一次扮演这两个岗位，可以从 [分角色实操](https://github.com/Irk2wd/framepacer-lab/blob/main/docs/night-bridge.md) 开始。

## 我正在使用帧时间分析器

从同一段镜头的两次采样开始，回答一个问题：平均帧率提高了，为什么画面仍会卡顿？

1. 打开 [在线分析器](https://irk2wd.github.io/framepacer-lab/)，加载内置模拟数据，先看平均 FPS，再看 P99 帧时间和超时帧。
2. 在 [指标与样本](https://github.com/Irk2wd/framepacer-lab/wiki/Metrics) 手算一次，验证图表的含义。
3. 在 [从提交到发布](https://github.com/Irk2wd/framepacer-lab/wiki/Pipeline) 追踪一次实际构建，分清测试报告、发布包和站点。
4. 在 [协作练习](https://github.com/Irk2wd/framepacer-lab/wiki/Workflow) 为一个边界条件设计测试，跟踪任务和 Agent 的改动。

所有演示曲线均为模拟数据。反馈问题时请只提交最小的虚构输入。

[返回仓库](https://github.com/Irk2wd/framepacer-lab) · [查看开发任务](https://github.com/Irk2wd/framepacer-lab/issues)
