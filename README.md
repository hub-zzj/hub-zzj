# hub-zzj

这是我的第一个 GitHub 仓库。

## 说明

- 初始化时间：2026-12-02
- 用途：学习 Git 与 GitHub 使用

## 以后怎么更新（完整流程）

### 第一次推送后，以后每次改完代码只需三步

```bash
cd /c/Users/Administrator/Desktop/git   # 进入项目目录
git add .                               # 1. 把所有改动加入暂存区
git commit -m "这次改了什么"             # 2. 提交（引号里写清楚改了什么）
git push                                # 3. 推送到 GitHub
```

### 常用命令速查

| 命令 | 作用 |
|------|------|
| `git status` | 查看当前有哪些改动 |
| `git add .` | 暂存所有改动 |
| `git commit -m "说明"` | 提交改动 |
| `git push` | 推送到 GitHub |
| `git pull` | 从 GitHub 拉取最新代码 |
| `git log --oneline` | 查看提交历史 |

### 注意事项

- 提交说明（`-m` 后面引号里的内容）要写清楚这次改了什么，方便以后回看。
- 如果推送到一半报错（比如网络/代理 502），重新执行 `git push` 重试即可。
- 这个项目用的是 SSH 方式连接 GitHub（已配置好密钥），推送时不需要输密码。
