# Docker Base Images

This repository builds & publishes my base Docker images that I use across all my other projects.

**I do not recommend that you use these images in your own projects as they are tailored towards my needs!**

## Distributions

These are the Linux distribution images I use the base for all my other images.

These images are built from root filesystem tarballs, and will always use the latest stable version for each major release. There are variants for 64-bit x86 & 64-bit ARM.

The following changes have been made within these images:
 * Switched to a package repository mirror in the United Kingdom.
 * Switched to British English locale & UTF-8 character set.
 * Switched to UTC time-zone.
 * Installed public CA certificates & my [personal root CA certificate](context/viral32111.crt).
 * Installed my [container health-check](https://github.com/viral32111/healthcheck) utility.
 * Created a standard, unprivileged user & group (UID & GID: `1000`).
 * Added local user binaries to the system path.
 * Disabled writing shell history to file.

| Title | Version | Image name & tag | Note |
| ----- | ------- | ---------------- | ---- |
| ~~[Ubuntu 18.04](https://www.releases.ubuntu.com/bionic/)~~ | ~~18.04.6~~ | ~~[`ghcr.io/viral32111/ubuntu:18.04`](https://github.com/viral32111/docker-base-images/pkgs/container/ubuntu)~~ | EOL. |
| ~~[Ubuntu 20.04](https://www.releases.ubuntu.com/focal/)~~ | ~~20.04.6~~ | ~~[`ghcr.io/viral32111/ubuntu:20.04`](https://github.com/viral32111/docker-base-images/pkgs/container/ubuntu)~~ | EOL. |
| [Ubuntu 22.04](https://www.releases.ubuntu.com/jammy/) | 22.04.5 | [`ghcr.io/viral32111/ubuntu:22.04`](https://github.com/viral32111/docker-base-images/pkgs/container/ubuntu) | LTS. |
| ~~[Ubuntu 22.10](https://www.releases.ubuntu.com/kinetic/)~~ | ~~22.10~~ | ~~[`ghcr.io/viral32111/ubuntu:22.10`](https://github.com/viral32111/docker-base-images/pkgs/container/ubuntu)~~ | EOL. |
| ~~[Ubuntu 23.04](https://www.releases.ubuntu.com/lunar/)~~ | ~~23.04~~ | ~~[`ghcr.io/viral32111/ubuntu:23.04`](https://github.com/viral32111/docker-base-images/pkgs/container/ubuntu)~~ | EOL. |
| ~~[Ubuntu 23.10](https://releases.ubuntu.com/mantic/)~~ | ~~23.10~~ | ~~[`ghcr.io/viral32111/ubuntu:23.10`](https://github.com/viral32111/docker-base-images/pkgs/container/ubuntu)~~ | EOL. |
| [Ubuntu 24.04](https://releases.ubuntu.com/noble/) | 24.04.5 | [`ghcr.io/viral32111/ubuntu:24.04`](https://github.com/viral32111/docker-base-images/pkgs/container/ubuntu) | LTS. |
| ~~[Ubuntu 24.10](https://releases.ubuntu.com/releases/24.10/)~~ | ~~24.10~~ | ~~[`ghcr.io/viral32111/ubuntu:24.10`](https://github.com/viral32111/docker-base-images/pkgs/container/ubuntu)~~ | EOL. |
| ~~[Ubuntu 25.04](https://releases.ubuntu.com/releases/25.04/)~~ | ~~25.04~~ | ~~[`ghcr.io/viral32111/ubuntu:25.04`](https://github.com/viral32111/docker-base-images/pkgs/container/ubuntu)~~ | EOL. |
| [Ubuntu 26.04](https://releases.ubuntu.com/releases/26.04/) | 26.04.1 | [`ghcr.io/viral32111/ubuntu:26.04`](https://github.com/viral32111/docker-base-images/pkgs/container/ubuntu) | LTS. |
| [Ubuntu 26.10](https://releases.ubuntu.com/releases/26.10/) | 26.10 | [`ghcr.io/viral32111/ubuntu:26.10`](https://github.com/viral32111/docker-base-images/pkgs/container/ubuntu) | |

| Title | Version | Image name & tag | Note |
| ----- | ------- | ---------------- | ---- |
| ~~[Alpine Linux 3.15](https://alpinelinux.org/)~~ | ~~3.15.6~~ | ~~[`ghcr.io/viral32111/alpine:3.15`](https://github.com/viral32111/docker-base-images/pkgs/container/alpine)~~ | EOL. |
| ~~[Alpine Linux 3.16](https://alpinelinux.org/)~~ | ~~3.16.9~~ | ~~[`ghcr.io/viral32111/alpine:3.16`](https://github.com/viral32111/docker-base-images/pkgs/container/alpine)~~ | EOL. |
| ~~[Alpine Linux 3.17](https://alpinelinux.org/)~~ | ~~3.17.10~~ | ~~[`ghcr.io/viral32111/alpine:3.17`](https://github.com/viral32111/docker-base-images/pkgs/container/alpine)~~ | EOL. |
| ~~[Alpine Linux 3.18](https://alpinelinux.org/)~~ | ~~3.18.12~~ | ~~[`ghcr.io/viral32111/alpine:3.18`](https://github.com/viral32111/docker-base-images/pkgs/container/alpine)~~ | EOL. |
| ~~[Alpine Linux 3.19](https://alpinelinux.org/)~~ | ~~3.19.9~~ | ~~[`ghcr.io/viral32111/alpine:3.19`](https://github.com/viral32111/docker-base-images/pkgs/container/alpine)~~ | EOL. |
| ~~[Alpine Linux 3.20](https://alpinelinux.org/)~~ | ~~3.20.10~~ | ~~[`ghcr.io/viral32111/alpine:3.20`](https://github.com/viral32111/docker-base-images/pkgs/container/alpine)~~ | EOL. |
| ~~[Alpine Linux 3.21](https://alpinelinux.org/)~~ | ~~3.21.10~~ | ~~[`ghcr.io/viral32111/alpine:3.21`](https://github.com/viral32111/docker-base-images/pkgs/container/alpine)~~ | EOL. |
| [Alpine Linux 3.22](https://alpinelinux.org/) | 3.22.8 | [`ghcr.io/viral32111/alpine:3.22`](https://github.com/viral32111/docker-base-images/pkgs/container/alpine) | |
| [Alpine Linux 3.23](https://alpinelinux.org/) | 3.23.8 | [`ghcr.io/viral32111/alpine:3.23`](https://github.com/viral32111/docker-base-images/pkgs/container/alpine) | |
| [Alpine Linux 3.24](https://alpinelinux.org/) | 3.24.4 | [`ghcr.io/viral32111/alpine:3.24`](https://github.com/viral32111/docker-base-images/pkgs/container/alpine) | |
| [Alpine Linux 3.25](https://alpinelinux.org/) | 3.25.1 | [`ghcr.io/viral32111/alpine:3.25`](https://github.com/viral32111/docker-base-images/pkgs/container/alpine) | |

## Java

These images use Java from [Adoptium Temurin](https://adoptium.net/temurin/releases/), and will always use the latest stable version for each major release.

These images are based on both Ubuntu 26.10 and Alpine Linux 3.25, for 64-bit x86.

| Title | Version | Image name & tag | Note |
| ----- | ------- | ---------------- | ---- |
| [Java 8](https://adoptium.net) | 8u514-b01 | [`ghcr.io/viral32111/java:8`](https://github.com/viral32111/docker-base-images/pkgs/container/java) | |
| [Java 11](https://adoptium.net) | 11.0.33.1+1 | [`ghcr.io/viral32111/java:11`](https://github.com/viral32111/docker-base-images/pkgs/container/java) | |
| ~~[Java 16](https://adoptium.net)~~ | ~~16.0.2+7~~ | ~~[`ghcr.io/viral32111/java:16`](https://github.com/viral32111/docker-base-images/pkgs/container/java)~~ | ~~EOL. Uses JDK instead of JRE.~~ |
| [Java 17](https://adoptium.net) | 17.0.21.1+2 | [`ghcr.io/viral32111/java:17`](https://github.com/viral32111/docker-base-images/pkgs/container/java) | LTS. |
| ~~[Java 18](https://adoptium.net)~~ | ~~18.0.2.1+1~~ | ~~[`ghcr.io/viral32111/java:18`](https://github.com/viral32111/docker-base-images/pkgs/container/java)~~ | EOL. |
| ~~[Java 19](https://adoptium.net)~~ | ~~19.0.2+7~~ | ~~[`ghcr.io/viral32111/java:19`](https://github.com/viral32111/docker-base-images/pkgs/container/java)~~ | EOL. |
| ~~[Java 20](https://adoptium.net)~~ | ~~20.0.2+9~~ | ~~[`ghcr.io/viral32111/java:20`](https://github.com/viral32111/docker-base-images/pkgs/container/java)~~ | EOL. |
| [Java 21](https://adoptium.net) | 21.0.13.1+2 | [`ghcr.io/viral32111/java:21`](https://github.com/viral32111/docker-base-images/pkgs/container/java) | LTS. |
| ~~[Java 22](https://adoptium.net)~~ | ~~22.0.2+9~~ | ~~[`ghcr.io/viral32111/java:22`](https://github.com/viral32111/docker-base-images/pkgs/container/java)~~ | EOL. |
| ~~[Java 23](https://adoptium.net)~~ | ~~23.0.2+7~~ | ~~[`ghcr.io/viral32111/java:23`](https://github.com/viral32111/docker-base-images/pkgs/container/java)~~ | EOL. |
| ~~[Java 24](https://adoptium.net)~~ | ~~24.0.2+12~~ | ~~[`ghcr.io/viral32111/java:24`](https://github.com/viral32111/docker-base-images/pkgs/container/java)~~ | EOL. |
| [Java 25](https://adoptium.net) | 25.0.5.1+2 | [`ghcr.io/viral32111/java:25`](https://github.com/viral32111/docker-base-images/pkgs/container/java) | |

## .NET

These images are based on both Ubuntu 26.10 and Alpine Linux 3.25, for 64-bit x86.

| Title | Version | Image name & tag | Note |
| ----- | ------- | ---------------- | ---- |
| ~~[.NET Runtime 8.0](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)~~ | ~~8.0.34~~ | ~~[`ghcr.io/viral32111/dotnet:8`](https://github.com/viral32111/docker-base-images/pkgs/container/dotnet)~~ | EOL. |
| ~~[.NET Runtime 9.0](https://dotnet.microsoft.com/en-us/download/dotnet/9.0)~~ | ~~9.0.23~~ | ~~[`ghcr.io/viral32111/dotnet:9`](https://github.com/viral32111/docker-base-images/pkgs/container/dotnet)~~ | EOL. |
| [.NET Runtime 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) | 10.0.16 | [`ghcr.io/viral32111/dotnet:10`](https://github.com/viral32111/docker-base-images/pkgs/container/dotnet) | LTS. |

| Title | Version | Image name & tag | Note |
| ----- | ------- | ---------------- | ---- |
| ~~[ASP.NET Core Runtime 8.0](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)~~ | ~~8.0.34~~ | ~~[`ghcr.io/viral32111/aspnetcore:8`](https://github.com/viral32111/docker-base-images/pkgs/container/aspnetcore)~~ | EOL. |
| ~~[ASP.NET Core Runtime 9.0](https://dotnet.microsoft.com/en-us/download/dotnet/9.0)~~ | ~~9.0.23~~ | ~~[`ghcr.io/viral32111/aspnetcore:9`](https://github.com/viral32111/docker-base-images/pkgs/container/aspnetcore)~~ | EOL. |
| [ASP.NET Core Runtime 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) | 10.0.16 | [`ghcr.io/viral32111/aspnetcore:10`](https://github.com/viral32111/docker-base-images/pkgs/container/aspnetcore) | LTS. |

## Node.js

These images are based on both Ubuntu 26.10 and Alpine Linux 3.25, for 64-bit x86.

| Title | Version | Image name & tag | Note |
| ----- | ------- | ---------------- | ---- |
| ~~[Node.js v18](https://nodejs.org)~~ | ~~18.20.8~~ | ~~[`ghcr.io/viral32111/nodejs:18`](https://github.com/viral32111/docker-base-images/pkgs/container/nodejs)~~ | EOL. |
| ~~[Node.js v19](https://nodejs.org)~~ | ~~19.9.0~~ | ~~[`ghcr.io/viral32111/nodejs:19`](https://github.com/viral32111/docker-base-images/pkgs/container/nodejs)~~ | EOL. |
| ~~[Node.js v20](https://nodejs.org)~~ | ~~20.20.2~~ | ~~[`ghcr.io/viral32111/nodejs:20`](https://github.com/viral32111/docker-base-images/pkgs/container/nodejs)~~ | EOL. |
| ~~[Node.js v21](https://nodejs.org)~~ | ~~21.7.3~~ | ~~[`ghcr.io/viral32111/nodejs:21`](https://github.com/viral32111/docker-base-images/pkgs/container/nodejs)~~ | EOL. |
| [Node.js v22](https://nodejs.org) | 22.24.0 | [`ghcr.io/viral32111/nodejs:22`](https://github.com/viral32111/docker-base-images/pkgs/container/nodejs) | LTS. |
| ~~[Node.js v23](https://nodejs.org)~~ | ~~23.11.1~~ | ~~[`ghcr.io/viral32111/nodejs:23`](https://github.com/viral32111/docker-base-images/pkgs/container/nodejs)~~ | EOL. |
| [Node.js v24](https://nodejs.org) | 24.24.0 | [`ghcr.io/viral32111/nodejs:24`](https://github.com/viral32111/docker-base-images/pkgs/container/nodejs) | LTS. |

## Python

These images are based on Ubuntu 26.10.

| Title | Version | Image name & tag | Note |
| ----- | ------- | ---------------- | ---- |
| [Python 3](https://python.org) | 3.15.3 | [`ghcr.io/viral32111/python:3`](https://github.com/viral32111/docker-base-images/pkgs/container/python) | |
