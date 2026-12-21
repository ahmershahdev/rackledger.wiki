# API and CLI

Send X-Auth-Token with the original token. The OpenStack-API-Version header
supports rackledger 1.0 (default) and rackledger 1.1. All list routes accept a
bounded limit and next_marker pagination.

Register a server, create a queued deployment, emit a running state event,
record execution steps, and emit the terminal state event. Stable event IDs
allow safe retries.

```console
rackledger server list -f json
rackledger deployment list -f table
rackledger history list SERVER_ID
rackledger history show DEPLOYMENT_ID
rackledger history verify DEPLOYMENT_ID
```

The [API reference and examples](https://github.com/ahmershahdev/rackledger#api-and-cli)
describe the endpoints, roles and event schema.
