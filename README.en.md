<p align="center">
  <a href="https://smisla.net/"><img src=".github/studio/banner.en.svg" width="100%" alt="Solo VPS Demo · From GitHub to Coolify"></a>
</p>

<p align="center">
  <a href="https://smisla.net/">A project by smisla.net studio</a><br>
  <a href="README.md">Русский</a> &nbsp;·&nbsp; <strong>English</strong> &nbsp;·&nbsp; <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="PROJECT-GUIDE.md">📖&nbsp;Guide</a> &nbsp;·&nbsp; <a href="LICENSE">⚖️&nbsp;License</a>
</p>

# Solo VPS Demo

A sample application for testing delivery from GitHub Actions through GHCR to Coolify.

## 🧭 Where to start

Run the application tests locally. Then follow the tested image into the registry and see how Coolify picks it up for deployment.

## 🗂️ Repository map

- [`app.py`](app.py) · Application
- [`test_app.py`](test_app.py) · Application tests
- [`.github/workflows/app.yml`](.github/workflows/app.yml) · Build and release

## ✅ Local check

Run from the repository root in an isolated environment with the project dependencies.

~~~bash
python -m unittest discover -s . -p 'test_*.py'
~~~
