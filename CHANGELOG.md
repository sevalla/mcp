# Changelog

## [2.1.1](https://github.com/sevalla/mcp/compare/v2.1.0...v2.1.1) (2026-12-18)


### Bug Fixes

* rebuild on Node.js 26.15.1 (CVE-2026-143945) ([#55](https://github.com/sevalla/mcp/issues/55)) ([4e1ac3b](https://github.com/sevalla/mcp/commit/4e1ac3b5a6e3b426b5f1124ce1b3d049592aaa80))
* sync the v3 spec for load balancer failover, database TLS CA replacement and build metrics ([#53](https://github.com/sevalla/mcp/issues/53)) ([71445ce](https://github.com/sevalla/mcp/commit/71445cea13985975119c1a7d28b357f799dbc107))

## [2.1.0](https://github.com/sevalla/mcp/compare/v2.0.0...v2.1.0) (2026-11-27)


### Features

* add the usage and spending operations and make cost questions find them ([#51](https://github.com/sevalla/mcp/issues/51)) ([0d05afb](https://github.com/sevalla/mcp/commit/0d05afbc6ff6425efb2fb888f30688f72c39e91c))
* send MCP sign-ins straight to the Sevalla authorize page ([#48](https://github.com/sevalla/mcp/issues/48)) ([7b9628d](https://github.com/sevalla/mcp/commit/7b9628df0fdad58886e0daa895d0eef8b3fb0ad4))


### Bug Fixes

* accept only redirect URIs the sign-in page can hand back to ([#50](https://github.com/sevalla/mcp/issues/50)) ([c6562d7](https://github.com/sevalla/mcp/commit/c6562d76ffa52bf0399d2f640ccc93230f11562d))
* **security:** send the redirect host as a trusted value when creating a device code ([#46](https://github.com/sevalla/mcp/issues/46)) ([10d5cc6](https://github.com/sevalla/mcp/commit/10d5cc67c58360b3716335d038473cc6d10dadb7))
* sync the v3 spec for secret env vars and database TLS ([#44](https://github.com/sevalla/mcp/issues/44)) ([2378e93](https://github.com/sevalla/mcp/commit/2378e931bfa2d2df17b95b5f6afd89e01e8fac41))
