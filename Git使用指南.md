# Git + GitHub 简明使用指南

> 本机环境：Git 2.42.0 已安装，已绑定 GitHub 账号 **Jon-tao**，走 SSH 免密。

---

## 一、常用三连（日常改代码后保存，最重要）

```bash
git add .          # 1. 把所有改动加入暂存区
git commit -m "这次改了什么"   # 2. 提交到本地仓库
git push           # 3. 推送到 GitHub
```

就记这三个：**add → commit → push**。

---

## 二、克隆（下载）别人的仓库

```bash
git clone git@github.com:Jon-tao/仓库名.git
```

会在当前文件夹生成一个同名文件夹。

---

## 三、把新项目传上 GitHub（首次推送）

```bash
cd 项目文件夹
git init                              # 1. 初始化
git add .                             # 2. 暂存所有文件
git commit -m "first commit"          # 3. 本地提交
git branch -M main                    # 4. 主分支命名为 main
git remote add origin git@github.com:Jon-tao/项目名.git   # 5. 关联远程（仓库需先在网页建好）
git push -u origin main               # 6. 推送
```

---

## 四、其他常用命令

```bash
git status          # 查看当前改动状态（不知道干啥就先跑这个）
git pull            # 拉取远程最新代码
git log --oneline   # 查看提交历史（一行一条）
git branch          # 查看分支，当前分支前有 *
git remote -v       # 查看已关联的远程仓库地址
```

---

## 五、重要注意事项

1. **仓库地址用 SSH**（`git@github.com:...`）→ 免密。
   不要用 HTTPS（`https://github.com/...`）→ 要输用户名和密码/token。

2. **Push 之前先在网页上建好空仓库**，用新建时的 SSH 地址。新建时**不要勾选** README / .gitignore / license（保持全空），否则可能冲突。

3. **看到红色文字不一定是错误** —— PowerShell 把 git 的正常输出也标红。判断成功看是否出现：
   - 推送成功：`* [new branch] main -> main` 或 `main -> main`
   - 认证成功提示里出现 `Hi Jon-tao! You've successfully authenticated`

4. `.ssh 私钥权限` 若提示 `UNPROTECTED PRIVATE KEY FILE`，用管理员 PowerShell 执行：
   ```powershell
   icacls "$env:USERPROFILE\.ssh\id_rsa" /inheritance:r /grant:r "*S-1-5-21-3310805499-809131038-4262653544-1001:(R,W)"
   ```

---

## 六、验证绑定是否正常

```bash
ssh -T git@github.com
```

出现 `Hi Jon-tao! You've successfully authenticated` 就是正常。

---

*本指南由本机设置流程自动生成，最后更新时间：2026-08-18。*
