# cursor-starter-kit

## 1. 项目简介
公开仓库，默认分支只有两个文件：`README.md` 和 `setup.sh`。README 列出 `templates/universal.rules`、`python-ai.rules`、`web-react.rules` 和 `.devcontainer`，这些路径不在文件树中。

## 2. 核心功能
实际只有 `setup.sh` 这一个脚本。它能做什么要以脚本内容为准。README 承诺的规则模板和开发容器没有提交。

## 3. 技术架构
- Shell 脚本
- 无应用框架、无依赖清单、无数据库

## 4. 项目目录结构
- `README.md`：说明，其中的模板路径缺失
- `setup.sh`：唯一的可执行文件

## 5. 核心业务流程
运行 `setup.sh`。没有后续的模板复制步骤可以确认，因为目标文件不在仓库里。

## 6. 部署说明
仓库没有应用需要部署。执行脚本前应先阅读 `setup.sh`。README 中的模板安装步骤目前无法完成。

## 7. 配置说明
没有 `.env`。不要根据 README 去创建它没有提供的密钥文件。

## 8. 当前项目状态
半成品。说明文件描述的套件还没有放进仓库。

## 9. 已知问题与注意事项
- README 与文件树不一致
- 按 README 查找规则文件会失败
- 只有默认分支的这两个文件被核对

## 10. 项目维护建议
要么把 README 点名的模板提交进来，要么改掉 README。在文件补齐之前，不要把这个仓库当成可用的 starter kit。

## 11. 文档核查信息
- GitHub 仓库：San-quan/cursor-starter-kit
- 核查分支：main
- 核查日期：2026-12-08
- 最新提交：d007e207900a22664ee0bb612b36150c70c1985e
- 依据：根目录仅有的两个文件
