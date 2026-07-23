# Git 常用命令速查

## 1. 状态与本地提交

- `git status`：查看当前分支以及工作区、暂存区状态。
- `git status --short`：用紧凑格式查看文件状态。
- `git diff`：查看工作区相对暂存区的未暂存变化。
- `git add <file>`：把指定文件的当前内容加入暂存区。
- `git diff --staged`：查看下一次提交将包含的变化。
- `git commit -m "说明"`：把暂存区内容创建为本地提交。

## 2. 历史查看

- `git log --oneline`：用单行形式查看提交历史。
- `git log --oneline --graph --decorate --all`：查看所有分支的提交图。
- `git show <commit>`：查看某次提交的说明与具体变化。

## 3. 分支

- `git switch -c <branch>`：创建并切换到新分支。
- `git switch <branch>`：切换到已有分支。
- `git merge <branch>`：把指定分支合入当前分支。
- `git branch -d <branch>`：在确认已合并后安全删除本地分支。

## 4. 远程协作

- `git remote -v`：查看远程仓库名称和地址。
- `git fetch origin`：获取远程更新，但不自动改当前分支。
- `git pull --ff-only origin main`：只允许快进地同步远程 main。
- `git push -u origin <branch>`：首次推送分支并建立跟踪关系。

## 5. 安全提醒

- 提交前同时检查 `git diff` 和 `git diff --staged`。
- push 被拒绝时先 `git fetch` 并查看分叉，不直接强制推送。
