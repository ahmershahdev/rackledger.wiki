# Operations and security

Use HTTPS and persistent PostgreSQL for authenticated production workspaces.
Keep tokens and the signing key private. Back up the database and rotate
credentials when needed.

Verify event history with rackledger-manage verify. Use the archive command
to move completed chains into archival storage in bounded transactions. The
Ironic importer preserves source records, and webhook deliveries use signed
payloads and stable IDs.

Run tox to verify the Python suite, lint and documentation. The repository
contains PostgreSQL and Compose tests, an archived million-event benchmark
and the [security review](https://github.com/ahmershahdev/rackledger/blob/main/docs/security.md).

Report security concerns privately to support@ahmershah.dev.
