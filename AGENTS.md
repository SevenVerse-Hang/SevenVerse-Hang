# AGENTS.md — 项目开发与 Git 自动协作规范

## Git 自动提交与推送规范
- 每次在本项目中完成代码、配置或文档修改后，**必须**执行完整的 Git 提交流程：`git status` → `git add` → `git commit` → `git push`。
- **提交前安全校验**：严禁提交 `.env`、密钥（`*.pem`、`*.key`）、Cookie/Token、本地数据库（`*.db`、`*.sqlite*`）、依赖目录（`node_modules/`、`.venv/`）及大于 50MB 的二进制/构建产物；若存在未忽略的敏感或大文件，先补充到 `.gitignore`。
- **详细中文提交说明**：`git commit -m "..."` 必须使用详细的中文描述本次修改的原因、涉及的模块/文件以及具体改动内容，确保历史记录清晰可追溯。
- **及时同步远端**：提交完成后立即执行 `git push` 推送至 GitHub 远程仓库。
