# Security Policy

## Reporting a Vulnerability

Apache Directory follows the [ASF security process](https://www.apache.org/security/). Report privately to
`security@apache.org` (PMC: `private@directory.apache.org`); do not open public issues/PRs for security reports.

## Threat Model

`apache/directory-mavibot` is an MVCC B-tree storage engine within the Apache Directory project. Its security context is covered by the Apache
Directory umbrella threat model (Mavibot storage addendum (M)): https://github.com/apache/directory-server/blob/master/THREAT_MODEL.md
