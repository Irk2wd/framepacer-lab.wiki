# 一个真实的 Agent 审阅练习

## 两个都等于 2 的量，有什么不同

本仓库的 [frame-checker](https://github.com/Irk2wd/framepacer-lab/blob/main/.github/agents/frame-checker.md) 专门处理帧时间测试。它可以读、搜索、编辑文件并执行测试。使用时在仓库 [Agents](https://github.com/Irk2wd/framepacer-lab/agents) 里选择此 Agent 和目标分支。运行云端任务会消耗账号额度，阅读代码和本地练习无需启用它。

首轮云端任务只要求增加两个测试，检查 1% Low 在 100 和 101 帧附近如何取整。初稿里有两个低帧率断言正确，但检查数量时读取的是 `overCount`。默认 60 FPS 下，两组输入恰巧让它等于 `tailCount`。当时所有测试都通过了。

| 样本 | 目标 | 时间超过预算的帧数 overCount | 最慢 1% 的帧数 tailCount | 1% Low |
| --- | ---: | ---: | ---: | ---: |
| 99 × 10 ms + 40 ms | 60 FPS | 1 | 1 | 25 FPS |
| 同上 | 20 FPS | 0 | 1 | 25 FPS |
| 99 × 10 ms + 20 ms + 40 ms | 60 FPS | 2 | 2 | 33.33 FPS |
| 同上 | 30 FPS | 1 | 2 | 33.33 FPS |

改动帧预算就能把两个量分开。最后采用了第二、四行，分别断言两个字段，并核对低帧率结果。[查看复核后的提交](https://github.com/Irk2wd/framepacer-lab/commit/614b547)

```bash
node --test test/tail-boundary.test.js
```

## 下一次怎样交任务

先写下期望、允许修改的范围和可以独立验证的数字。下面这个题目可以独立练习。

> 只新增测试，验证延迟恰好等于预算时如何切分连续超时段。输入为 11、10、12 ms，目标 100 FPS。预期有两段，超时量分别为 1 和 2 ms，排名靠前的是第 3 帧。运行 npm test，并说明为什么只比较超时帧总数不足以证明区间切分正确。

打开差异查看实际修改。即使 Agent 报告成功，也需要检查它的测试是否能识别另一种看似合理的错误实现。

## 在 GitHub 追踪任务

- [Issues](https://github.com/Irk2wd/framepacer-lab/issues?q=is%3Aissue) 保留问题描述、验收条件和关闭记录。提交中的 `Closes #1` 可以在进入默认分支时关闭对应的问题。
- [Projects](https://github.com/Irk2wd/framepacer-lab/projects) 中的「FramePacer Lab · 开发与发布」看板按 Todo、In Progress、Done 分组。看板使用独立的访问权限。仓库的首版任务集中在[里程碑](https://github.com/Irk2wd/framepacer-lab/milestone/1)中。
- [下一步练习 #4](https://github.com/Irk2wd/framepacer-lab/issues/4) 给出了按相对时间比较两份采样的验收数据。可以先在自己的分支上做一个小改动，再观察检查结果。

[从提交到发布](Pipeline) · [返回手册](Home)
