# 本地与 Codex Cloud 协作

GitHub 的 `main` 是共享基线。未提交的文件、未推送的提交、聊天记录和本机安装的软件不会随分支同步。

## 开始任务

先用 `git status -sb` 检查工作区。保留尚未提交的修改，工作区干净后再更新基线并创建任务分支。

```sh
git switch main
git pull --ff-only origin main
git switch -c feature/recipe-editor
```

分支名按任务替换。云端任务选择同一个仓库和目标分支，避免两边同时编辑同一批文件。

## 发布修改

1. 逐个暂存要分享的文件，用 `git diff --cached` 检查内容，排除账号、密钥、数据库导出和个人资料。
2. 提交后用 `git push -u origin HEAD` 发布任务分支，向 `main` 发起 PR。云端创建的 PR 也要经过相同的检查。
3. 在本地检出待审分支，按改动范围验证。涉及界面的修改需要微信开发者工具验收。
4. 合并后切回 `main`，运行 `git pull --ff-only origin main`。若无法快进，先查明分叉原因，保留双方提交。

## 核对同步

在本地和云端分别运行 `git rev-parse HEAD` 与 `git ls-remote origin refs/heads/main`。当工作区应位于最新主分支时，两者的提交编号应一致。再通过 `git status -sb` 检查工作区是否另有改动。旧会话可能仍保留先前的工作副本。
