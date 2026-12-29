<p align="center">
  <a href="https://smisla.net/"><img src=".github/studio/banner.en.svg" width="100%" alt="Solo VPS Demo · From GitHub to Coolify"></a>
</p>

<p align="center">
  <a href="https://smisla.net/"><img src=".github/studio/smisla-mark.svg" width="22" height="22" align="top" alt="">&nbsp;<strong>smisla.net</strong></a><br>
  <a href="README.md">Русский</a> &nbsp;·&nbsp; <strong>English</strong> &nbsp;·&nbsp; <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="PROJECT-GUIDE.md">📖&nbsp;Guide</a> &nbsp;·&nbsp; <a href="LICENSE">⚖️&nbsp;License</a>
</p>

# Hello application

A small application for exercising GitHub Actions → GHCR → Coolify.

Run locally with `python app.py`; open `http://localhost:8080`.
Run tests with `python -m unittest discover -s . -p 'test_*.py'`.
Install `requirements-dev.txt` in a local virtual environment to run Ruff lint and format checks.

The first push to `main` runs tests, lint/format checks, builds an image, publishes it to GHCR and verifies its digest. Deployment remains disabled until the **repository variable** `SOLO_VPS_DEPLOY_ENABLED` is `true`.

Follow Solo VPS's **First application** guide for the initial image, registry access, Coolify Docker Image resource, domain/TLS and production environment settings. Once the first immutable image is healthy and credentials are configured, enable CD and push the next change.

Set the non-secret runtime variable `APP_MESSAGE` in Coolify and redeploy to see it at `/`. Change `APP_VERSION` in `app.py` to demonstrate a new release. `/healthz` is the health endpoint. This teaching app has no database; adapt tests, lint commands, health checks and the migration hook for your real application.

Never commit tokens, deployment keys or production `.env` files. Failed container releases can roll back the previous image; this does not undo database migrations or application data. A deployment with unknown status stops for inspection instead of starting an overlapping rollback.

## License

You may install, run and privately modify the author’s work for personal, noncommercial use. Keep the credits. Sharing copies, operating a service for others or using it for business requires separate written permission. See [LICENSE](LICENSE) for scope and exceptions. The personal deployment exercise in the Solo VPS tutorial is allowed.
Earlier Solo VPS material remains available under [Apache-2.0](LICENSES/Apache-2.0.txt).
