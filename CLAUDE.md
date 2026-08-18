# 给 AI 助手的说明

## 仓库概况

- 个人学习资料仓库，远程地址：`https://github.com/Pxyfcywl/deep-learning-my-docs.git`
- git 仓库根目录：`E:\AICoding\14 - 个人学习`
- 分支：`main`，已设置上游跟踪，直接 `git push` 即可

## 「上传」约定

当用户在本文件夹说 **「上传」/「传上去」/「commit 一下」/「push」/「推到 github」** 等指令时，执行以下流程：

1. **先更新 README.md**：本次上传涉及新文件或重命名时，先同步 README 的目录树与学习进度表，再执行上传
2. `git add .` 暂存所有新文件/改动（含 README 更新）
3. 查看新增或改动的文件名，**用一句话概括内容**作为 commit message：
   - 新增章节/文件 → `新增<主题名>`，例如 `新增逻辑回归与softmax`
   - 修改已有文件 → `更新<主题名>`
4. `git push` 推送到 origin main
5. 向用户汇报上传了哪些文件

## 注意

- commit message 必须描述**上传了什么内容**，禁止 `update files`、`modify` 这类无信息量的写法
- 上传前如发现异常（空文件、乱码文件名、临时文件等），先向用户确认再提交
- PDF 命名规范：`N - 主题.pdf`，按学习顺序编号
