# CortexDB.ai release archive

[CortexDB.ai](https://cortexdb.ai) is a long-term memory layer for AI agents.
This repository archives earlier public builds of the CortexDB server.

## Start with the current release

- **Try CortexDB Cloud.** Follow the [Cloud quickstart](https://cortexdb.ai/docs/cloud)
  to get an endpoint and store and recall your first memory.
- **Run CortexDB on your own infrastructure.** Request a
  [self-host license](https://cortexdb.ai/contact?topic=pilot). Current server
  releases are distributed through the [customer portal](https://customer.cortexdb.ai).
  The [self-hosting guide](https://cortexdb.ai/docs/self-hosting) explains how to
  install the server and choose model and storage providers.
- **Connect an existing agent.** Install [`cortexdbai`](https://pypi.org/project/cortexdbai/)
  for Python, [`cortexdbai`](https://www.npmjs.com/package/cortexdbai) for TypeScript,
  or [`cortexdb-mcp`](https://pypi.org/project/cortexdb-mcp/) for an MCP client.
  See the [coding-agent guide](https://cortexdb.ai/docs/coding-agents) for setup.

## Historical public builds

The latest artifact in this archive is [v0.8.21](https://github.com/cortexdbai/cortexdb-releases/releases/tag/v0.8.21),
with Linux binaries for x86-64 and ARM64. Use the docs bundled with the archive
for version-specific installation and API instructions. Each archive includes
the license that governs its version.

To verify an archived binary, download the matching archive and `.sha256` file
into the same directory, then check the checksum:

```bash
sha256sum -c cortexdb-0.8.21-linux-amd64.tar.gz.sha256
```

For ARM64, use the corresponding `linux-arm64` checksum file.

## Support

- [Current documentation](https://cortexdb.ai/docs)
- [Archive packaging issues](https://github.com/cortexdbai/cortexdb-releases/issues)
- [Cloud and enterprise support](https://cortexdb.ai/contact)
