# 上游关系与同步说明（nav-app）

本仓库是 `hello-nav` 基座的**派生项目**，不是 GitHub fork 网络。更新单向流动：基座 → 本项目；项目专属改动不回流。

```text
hello-nav（基座，main）
  ├── nav-app（本仓库，main，origin=nav-app，upstream=hello-nav）
  └── browser-app（兄弟项目，main）
```

## Remote 约定

| remote | 指向 | 允许操作 |
|---|---|---|
| `origin` | `git@github.com:wangguanl/nav-app.git` | `fetch` / `push`（只推本仓库 `main`） |
| `upstream` | `git@github.com:wangguanl/hello-nav.git` | **只 `fetch`**，推送地址已设为 `DISABLED` |

- 本仓库只保留一条分支 `main`，跟踪 `origin/main`。
- 基座的 `main` 只以远端跟踪引用 `upstream/main` 的形式存在，不复制成本地分支——复制会形成两份基座历史，容易分叉和误合并。
- 基座的维护在基座自己的克隆（`/Applications/My/Pro/hello-nav`）里进行；**不要**在本仓库执行 `git push upstream`。
- 源码仓库与静态部署仓库分离：构建产物推送到 `page__nav`（见 `deploy.sh`），源码不进部署仓库。

## 日常同步（基座 → 项目）

```bash
git fetch upstream
git switch main
git merge upstream/main
# 解冲突（见下）
git push origin main
```

- 默认用 **merge**，已推送的 `main` 不做 rebase。
- 合并方向永远是从基座到项目，不反向把 `main` 合回基座。
- 只有确认可复用的通用改进，才回到基座仓库提交。

## 冲突处理

| 类型 | 处理 |
|---|---|
| 锁文件 `pnpm-lock.yaml` | 不手改冲突标记；取任一侧后按合并后的 `package.json` 重新生成：`pnpm install --lockfile-only` |
| Vite `base` | 以项目值 `'/page__nav/'` 为准，基座的其它 `base` 不能覆盖 |
| `deploy.sh` | 以项目值 `page__nav.git` 为准 |
| 业务内容 / `src/` | 本仓库是唯一事实源；基座若出现同名内容，先确认归属再合并 |
| 包名 / `homepage` | 以项目值为准 |

解完冲突后 `git add`，再 `git commit` 或 `git merge --continue`。

## 同步后检查清单

```bash
git remote -v                                   # origin=nav-app，upstream=hello-nav（push 为 DISABLED）
git branch -vv                                  # main 跟踪 origin/main
git status -sb                                  # 工作区干净
git rev-list --left-right --count main...origin/main    # 0  0
git rev-list --left-right --count main...upstream/main  # 项目独有数  基座未并入数（后者应为 0）
```

- [ ] Vite `base`、部署目标、包名、CI、环境变量仍是项目值
- [ ] `pnpm-lock.yaml` 与合并后的 `package.json` 一致
- [ ] 本机路径、密钥、`RUN.md`、`start.ps1` 等个人文件没有推到基座

## 禁止

| 禁止 | 改做 |
|---|---|
| `git push upstream` | `upstream` 只 `fetch`；基座改动在基座克隆里提交 |
| 把项目专属改动合回基座 | 仅把确认可复用的通用改进回基座 |
| 用脏工作区初始化/同步 | 用远端已提交快照 |
| 对已推送的 `main` 强制推送 | 默认 `merge`；`rebase` 仅明确要求时用 `--force-with-lease` |
| 把源码推到 `page__nav` 部署仓库 | 部署仓库只接收 `dist/` 构建产物 |

## 变更记录

- 2026-12-06：项目主线由 `nav` 改名为 `main`（提交 `4d802cf` 不变），删除 `origin/nav`；`upstream` 推送地址设为 `DISABLED`。基座 `hello-nav` 的残留旧产品分支 `browser`、`nav` 已在基座克隆中清理（提交分别与 `browser-app`、`nav-app` 尖端一致，历史无丢失）。
