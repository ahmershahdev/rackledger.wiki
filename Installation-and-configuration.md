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

## Published container

```sh
docker run --rm -p 127.0.0.1:8000:8000 ghcr.io/ahmershahdev/rackledger:v1.0.2
```

This starts the sample dashboard with temporary SQLite storage. Use Docker Compose and PostgreSQL for persistent deployment data. The checksummed offline image is available from the [latest GitHub release](https://github.com/ahmershahdev/rackledger/releases/latest).

The image repository includes Artifact Hub metadata at `oci://ghcr.io/ahmershahdev/rackledger`. Release images are signed with Sigstore. See the [container package guide](https://github.com/ahmershahdev/rackledger/blob/main/docs/artifacthub/README.md) for verification commands, screenshots and release history.
