# Overview

[MinIO](https://min.io/docs/minio/linux/index.html) is an object storage solution that provides an Amazon Web Services S3-compatible API and supports all core S3 features. MinIO is built to deploy anywhere - public or private cloud, baremetal infrastructure, orchestrated environments, and edge infrastructure.

This appliance deploys a Single-Node Single-Drive or a Single-Node Multi-Drive MinIO instance running on Ubuntu, using the latest stable MinIO DEB. For Multi-Node Multi-Drive deployments, refer to the [MinIO Multi-Node](https://github.com/OpenNebula/one-apps/wiki/minio_multinode) documentation.

## Download

The latest version of MinIO appliance can be downloaded from the OpenNebula public Marketplace:

* [Service MinIO](http://marketplace.opennebula.io/appliance/e2c4538a-1e7a-11ef-949c-97e1d7dcfb6f)

## Components

| Component                 | Version                      |
| ------------------------- | ---------------------------- |
| Ubuntu                    | 22.04 LTS                    |
| MinIO                     | [RELEASE.2024-10-02T17-50-41Z](https://github.com/minio/minio/releases/tag/RELEASE.2024-10-02T17-50-41Z) |
| Contextualization package | 6.10.0-2                       |

## Requirements

* OpenNebula version: >= 6.4
* [Recommended Memory](https://min.io/docs/minio/linux/operations/checklists/hardware.html#minio-hardware-checklist-memory): 32GB
* Minimum disks for Single-Node Multi-Drive: 4 disks, 8 disks recommended

Next: [MinIO Quick Start](minio_quick)

# Release Notes

Details for each release are available on the [release page](https://github.com/OpenNebula/one-apps/releases), providing comprehensive information about every version. The MinIO appliances is based on Ubuntu 22.04 (for x86-64).

| Component | Version                         |
| --------- | ------------------------------- |
| MinIO     | [RELEASE.2024-10-02T17-50-41Z](https://github.com/minio/minio/releases/tag/RELEASE.2024-10-02T17-50-41Z) |
