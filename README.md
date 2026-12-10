QuantTasks
==========

QuantTasks is Quantrinity's Kanban project management app, served at
<https://tasks.quantrinity.in>. It is a fork of
[Kanboard](https://github.com/kanboard/kanboard) (MIT).

Status
------

- Branding: the default page title and header logo read "QuantTasks".
  Internal PHP classes, namespaces, plugin APIs and translation keys still use
  the Kanboard name, so upstream plugins and merges keep working.
- QuantID sign-in: **planned**. Single sign-on with QuantID
  (`https://id.quantmail.in/oidc`) will use the Kanboard OAuth2 plugin
  configured as an OIDC client. It is not installed or configured yet.
- QuantGit integration: **planned**. Linking tasks to repositories and commits
  on `https://git.quantrinity.in` is not implemented yet.

Running locally
---------------

QuantTasks has the same requirements and install steps as Kanboard 1.x
(PHP >= 8.1, SQLite, MySQL or PostgreSQL). See the upstream
[requirements](https://docs.kanboard.org/v1/admin/requirements/) and
[installation](https://docs.kanboard.org/v1/admin/installation/) docs.

The Quantrinity deployment serves the web UI on port `8090`
(see `REPO_MANIFEST.json`). Copy `.env.quantrinity.example` to `.env` and fill
in deployment-specific values. Never commit secrets.

CI
--

`.github/workflows/quant-ci.yml` checks that `REPO_MANIFEST.json` is valid
JSON, that `LICENSE` and `NOTICES.txt` exist, runs `php -l` over `app/`, and
runs `composer validate`. The upstream workflows remain in place.

License and credits
-------------------

- Kanboard is copyright (c) Frédéric Guillot and distributed under the
  [MIT License](LICENSE).
- Fork changes and attribution are listed in [NOTICES.txt](NOTICES.txt).
- QuantTasks is not affiliated with or endorsed by the Kanboard project.
