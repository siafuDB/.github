# SiafuDB

A Bundu Foundation project researching distributed, brain-inspired computing for devices, edge systems, and the cloud.

We separate memory, adaptive signal transfer, and graph replication so that each can evolve and be tested independently. The aim is a coherent system with verifiable memory and portable, resilient replicas, where your data stays yours. The architecture draws inspiration from neural networks without claiming to reproduce a biological brain.

## Project repositories

| Repository                                                          | Responsibility                                                                                                                                                             |
| ------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [SiafuDB](https://github.com/siafuDB/siafudb)                       | Native Rust graph engine and persistent memory, with browser and native targets.                                                                                           |
| [OpenNTL / Neural Transfer Layer](https://github.com/siafuDB/ntl)   | Independent Rust signal transport, signed signals, adaptive routing, and pluggable node storage.                                                                           |
| [Graph Sync Protocol (GSP)](https://github.com/siafuDB/siafudb-gsp) | Independent graph replication protocol, convergence rules, wire format and relay.                                                                                          |
| [Cell](https://github.com/siafuDB/cell)                             | Experimental sealed, verifiable data and entity-associated memory model.                                                                                                   |
| [Documentation](https://github.com/siafuDB/docs)                    | Shared documentation and architecture guidance. The versioned NTL specification remains canonical in [its repository](https://github.com/siafuDB/ntl/tree/main/docs/spec). |
| [Kuzu reference](https://github.com/siafuDB/siafudb-kuzu)           | Reference-only capability comparison for the Rust engine; not a runtime dependency.                                                                                        |

## Distributed participation

Honeycomb is the research direction for voluntary participation in a distributed network. Personal memory remains under its owner’s control on the device; participating systems can relay and exchange permitted data without making the cloud the sole owner of memory. This is a target architecture, not a claim of production readiness.

## Research and evidence

The [Bundu Living Laboratory](https://lab.bundu.org) publishes reproducible experiments, including negative and inconclusive findings. [BL-010](https://github.com/bundu-labs/living-lab/issues/40) tracks an experimental integration of the graph engine, Cell, OpenNTL, GSP and [Mzizi](https://github.com/mzizi-dev/mzizi), the agent-oriented language lowering to Rust. Local proof results are not a claim of production readiness or cloud/device-wide convergence.

Project code and protocol development remain separate from held-out benchmark data. Public results should state exact source pins, methodology and limits.

## Documentation

- [SiafuDB](https://siafudb.org)
- [OpenNTL protocol](https://openntl.org/spec/overview)
- [Bundu Foundation](https://bundu.org)
