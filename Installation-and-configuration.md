# Installation and configuration

Install Python 3.12 or newer, clone the repository and start a local example.

```console
git clone https://github.com/ahmershahdev/rackledger.git
cd rackledger
python -m pip install -e ".[dev]"
rackledger-serve
```

Open http://localhost:8000. The sample workspace uses SQLite. Docker Compose
provides the app with PostgreSQL and runs migrations at startup. For
authenticated workspaces generate a token with rackledger-manage token,
configure its SHA-256 digest alongside a project, actor and role, and use a
persistent random secret with HTTPS.

See the [configuration table and Docker instructions](https://github.com/ahmershahdev/rackledger#configuration).
