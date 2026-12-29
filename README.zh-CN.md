<p align="center">
  <a href="https://smisla.net/"><img src=".github/studio/banner.zh-CN.svg" width="100%" alt="Solo VPS Demo · 从 GitHub 部署到 Coolify"></a>
</p>

<p align="center">
  <a href="https://smisla.net/"><img src=".github/studio/smisla-mark.svg" width="22" height="22" align="top" alt="">&nbsp;<strong>smisla.net</strong></a><br>
  <a href="README.md">Русский</a> &nbsp;·&nbsp; <a href="README.en.md">English</a> &nbsp;·&nbsp; <strong>简体中文</strong>
</p>

<p align="center">
  <a href="PROJECT-GUIDE.md">📖&nbsp;项目说明</a> &nbsp;·&nbsp; <a href="LICENSE">⚖️&nbsp;许可证</a>
</p>

# Solo VPS Demo

这个小型应用用于验证从 GitHub Actions 经 GHCR 到 Coolify 的发布流程。

## 🧪 本地运行与测试

运行 `python app.py`，打开 [localhost:8080](http://localhost:8080)。使用 `python -m unittest discover -s . -p 'test_*.py'` 运行测试。在本地虚拟环境中安装 `requirements-dev.txt` 中的依赖，以使用 Ruff 检查代码和格式。

## 🚀 首次发布

首次推送到 `main` 会触发测试、代码和格式检查、构建镜像、发布到 GHCR 以及摘要验证。仅当仓库变量 `SOLO_VPS_DEPLOY_ENABLED` 设为 `true` 时，才会启用部署。

按照 Solo VPS 的“首个应用”指南配置初始镜像、仓库访问、Coolify 的 Docker Image 资源、域名、TLS 和生产环境。确认首个固定摘要的镜像运行正常并配置好凭证后，再启用自动部署并推送下一次更改。

在 Coolify 中设置非敏感变量 `APP_MESSAGE` 并重新部署，即可在 `/` 查看消息。修改 `app.py` 中的 `APP_VERSION` 可演示新版本。健康检查端点为 `/healthz`。这个示例没有数据库，请根据实际应用调整测试、代码检查和迁移钩子。

不要提交令牌、部署密钥或生产环境的 `.env` 文件。发布失败时可回滚到上一个镜像，但数据库迁移和应用数据需单独恢复。若部署状态未知，请先检查，避免同时启动回滚。

## 许可证

允许为个人非商业用途安装、运行和私下修改作者的作品。请保留署名。分发副本、向他人提供服务或用于商业目的须另获书面许可。范围和例外见 [LICENSE](LICENSE)。允许按 Solo VPS 教程进行个人部署练习。

早期 Solo VPS 材料仍适用 [Apache-2.0](LICENSES/Apache-2.0.txt)。
