# AGENTS

## 2025-11-16 变更记录
- feat(core): 初始化 `obr_docs_to_md.py` 的抓取/转换逻辑，并同步 Python 相关配置文件（`pyproject.toml`、`uv.lock`、`.python-version`）以保障运行环境一致。
- docs: 上传 `docs/` 目录中由 obr2 抓取的英文文档，保留原始结构以便后续生成中文版或同步更新。

## 提交约定（持续遵循）
- 每次提交前确认 `AGENTS.md` 已记录新的改动/目的；保持说明条目按时间倒序。
- 提交信息优先采用 `feat|fix|docs|refactor|chore(...)` 等 Conventional Commit 格式，突出改动核心。
- 后续提交若涉及文档（`docs/` 目录）或逻辑更新，分别追加对应记录，方便版本追踪。
