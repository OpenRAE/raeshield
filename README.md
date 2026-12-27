# RAEShield

RAEShield is an open-source project for security and assurance in digital
worlds, autonomous systems and other applications. It aims to protect the
controls that govern a run and help operators decide whether to trust its results.

**Design status.** This repository contains a product vision and proposed
requirements. It has no implementation yet. Linux is the first target.
Windows and macOS are also in scope.

## What needs protection

A researcher may want to let an AI agent change any record in a simulated bank.
The researcher still needs an independent record of what the agent did.
The runtime that hosts the bank could give an incomplete account.

RAEShield would protect the services that enforce rules, record events and
evaluate results. It would report which controls worked and where evidence
was missing. A reviewer could then decide whether to accept the result.

Application developers could use the same kernel-backed protection for a backup
service, a credential broker or an audit log. RAEShield would work without OpenRAE,
its scenario language or its runtime.

## Documentation

- [Product vision](docs/explanation/product-vision.md) explains what RAEShield would protect and why it must remain independent.
- [High-level requirements](docs/reference/requirements.md) describe the proposed guarantees, their limits and ways to check them.

## Project

- [Contribute](CONTRIBUTING.md)
- [Get support](SUPPORT.md)
- [Report a vulnerability](SECURITY.md)
- [MIT license](LICENSE)
