# Assignment 6 提交说明

正式截止日期：**2026 年 11 月 29 日 23:59（Pacific）**，以 [Ed 教师公告](https://edstem.org/us/courses/106077/discussion/8535869) 为准。

## 当前交付

- `run.sh`：通过课程 gateway 运行 Claude Code，先修复和生成报告，再继续同一会话做验收。
- `workflow.md`：通用事故排查流程；没有写死当前事故的答案。
- `writeup.md`：真实实验结果、失败分析、最终配置与尚未取得的正式评分状态。
- `evidence/`：计量日志、评分汇总及实验配置。
- `app/`、`incident/`、`task.md`、`tools/`：官方原始材料，未修改。

## 本地复现

安装并登录 Claude Code，准备 Node 24+、Python 3 和 Go。在本目录运行：

```sh
python3 tools/practice.py --keep
```

由 practice 启动 gateway，再调用 run.sh。不要直接在真实提交目录运行 run.sh，它会修改 app 内的运行时说明，且所有模型调用必须经过 gateway。

练习产生的修复和影响报告只保留在本地 `runs/` 临时实验记录中，不包含在提交包里。正式评分会换入新的事故和代码，由 agent 重新完成任务。

## Gradescope 当前状态与下一步

12 月 2 日已通过 GitHub 成功提交 Autograder，编号 [452844060](https://www.gradescope.com/courses/1396510/assignments/9065912/submissions/452844060)，已获得 **64.76/70**：正确性 29.76/35，成本 35/35；impact 1.00，事故场景 13/17、回归 51/51、兼容性 8/8，费用 $0.6667，运行 319.5 秒。仍有 4 个事故场景未通过，不能称为全部通过。

- 仓库：`xuanzhuoliu/cs146s-assignment`
- Autograder 分支：`codex/week6-autograder`
- Autograder commit：`0266046dea6e1d3c93e4d42d54123979c10b71e6`
- 该分支根目录直接包含 `run.sh` 和全部 Week 6 文件，内容来自原提交 `bd287f5153b4231c7a39f5088c87dd499d08888c`。
- 11 月 23、28、30 日的 ZIP 上传均被服务器拒绝，没有生成正式提交；这次是第一份成功创建的正式提交。
- Isaac 在 [私密 Ed 回复](https://edstem.org/us/courses/106077/discussion/8565065?answer=19854022) 中明确要求使用 GitHub 提交，并确认不会扣迟交分。
- 实际结果已写入 writeup 的 Part III；Writeup 应引用包含本次报告更新的 master commit。用于 Autograder 的分支保留原运行版本。
- 本次没有再次运行 Autograder；第 1 次提交保持生效，按课程三次限制还余两次机会。

## 你需要能解释的三个要点

- **权威来源**：task 和 contracts 定义目标；历史 README、agent 指令和旧测试可能过时。
- **完整修复**：新请求不再出错，并不代表已经排队的旧数据得到处理；升级和重启也要验证。
- **成本与验证**：便宜模型若超时或漏交报告仍然失败；一次通过也不足以判断配置稳定。
