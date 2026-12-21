# GitHub 协作笔记

用一次界面文案修改，走完从提出问题到合并改动的流程。适合第一次和开发同事一起提 Pull Request（PR）的设计师。

## 从「确定」改到「发送邀请」

团队邀请弹窗里，用户填完邮箱后只看到「确定」。点下去会直接发邮件，还是进入下一步？把按钮改为「发送邀请」，让用户在点击前就知道结果。

| 阶段 | 具体怎么做 |
| --- | --- |
| 提出问题 | 在 Issues 里记录入口、现状和验收标准。约定只改按钮文案，保留原有发送逻辑。 |
| 单独修改 | 从最新默认分支新建 `copy/invite-button` 分支。找到邀请弹窗专用的文案，避免改动全局共用的「确定」。 |
| 发起 PR | 打开 Pull requests → New pull request，左侧选择目标分支，右侧选择刚才的分支。检查 Files changed，只保留本次修改。 |
| 说明改动 | 标题写「明确邀请弹窗的发送操作」。正文放前后截图、验证步骤和关联的 Issue。 |
| 检查并合并 | 请同事核对文案和交互。满足仓库的检查和评审要求后合并，再确认默认分支上的结果。 |

## 怎样写出可以验收的说明

> 打开「团队成员 → 邀请成员」，填写一个有效的测试邮箱。主按钮显示「发送邀请」。在 320 像素宽的视口下，文案没有换行或截断。点击一次后，测试邮箱只收到一封邀请。取消操作不会发送邮件。

如果这次修改能完整解决同仓库的第 12 号 Issue，可以在指向默认分支的 PR 正文里单独写一行 `Closes #12`。合并后 GitHub 会自动关闭该 Issue。若只完成一部分，写 `关联 #12` 即可。

## 延伸阅读

- [GitHub Flow](https://docs.github.com/zh/get-started/using-github/github-flow)
- [将 PR 关联到 Issue](https://docs.github.com/zh/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue)
