<p align="center">
  <a href="https://smisla.net/"><img src=".github/studio/banner.zh-CN.svg" width="100%" alt="Solo VPS Demo · 从 GitHub 部署到 Coolify"></a>
</p>

<p align="center">
  <a href="https://smisla.net/">smisla.net 工作室出品</a><br>
  <a href="README.md">Русский</a> &nbsp;·&nbsp; <a href="README.en.md">English</a> &nbsp;·&nbsp; <strong>简体中文</strong>
</p>

<p align="center">
  <a href="PROJECT-GUIDE.md">📖&nbsp;项目说明</a> &nbsp;·&nbsp; <a href="LICENSE">⚖️&nbsp;许可证</a>
</p>

# Solo VPS Demo

用一个小型应用验证从 GitHub Actions 经 GHCR 到 Coolify 的交付流程。

## 🧭 从这里开始

先在本地运行应用测试，再了解镜像如何进入仓库，以及 Coolify 如何拉取并部署它。

## 🗂️ 目录指南

- [`app.py`](app.py) · 应用
- [`test_app.py`](test_app.py) · 应用测试
- [`.github/workflows/app.yml`](.github/workflows/app.yml) · 构建与发布

## ✅ 本地检查

在已安装项目依赖的独立环境中，从仓库根目录运行。

~~~bash
python -m unittest discover -s . -p 'test_*.py'
~~~
