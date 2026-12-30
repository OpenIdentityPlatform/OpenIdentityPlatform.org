---
layout: home
landing-title: "OpenIDM 7.1.2 Released"
landing-title2: "OpenIDM 7.1.2 Released"
description: OpenIDM 7.1.2 addresses five security vulnerabilities, updates OpenICF to 2.0.4 and adds RISC-V support to the Ubuntu and Alpine Docker images
keywords: 'OpenIDM, identity management, release, 7.1.2, security update, CVE-2026-62961, CVE-2026-62266, CVE-2026-83810, CVE-2026-55760, CVE-2026-54291, OpenICF 2.0.4, Docker, RISC-V'
imageurl: 'openidm-og.png'
share-buttons: true
---
# OpenIDM 7.1.2 Released
[Download](https://github.com/OpenIdentityPlatform/OpenIDM/releases/tag/7.1.2)

## What's new

### Security vulnerabilities
* [CVE-2026-62961](https://github.com/OpenIdentityPlatform/OpenIDM/security/advisories/GHSA-64q4-cp2r-m7rg) - The bundled authentication augmentation scripts now escape identifiers before inserting them into query filters. Update any local copies of the affected scripts
* [CVE-2026-62266](https://github.com/OpenIdentityPlatform/OpenIDM/security/advisories/GHSA-x833-9vx4-4mgq) - Fixed path traversal in the maintenance archive browser
* [CVE-2026-83810](https://github.com/OpenIdentityPlatform/OpenIDM/security/advisories/GHSA-xjw4-4w2v-rp6g) - OpenIDM now restricts which Java classes it can deserialize when reading scheduler state from the Quartz job store
* [CVE-2026-55760](https://github.com/advisories/GHSA-r4gv-qr8j-p3pg) - Updated Handlebars.java to 4.5.2 to fix path traversal in `FileTemplateLoader`
* [CVE-2026-54291](https://github.com/advisories/GHSA-j92g-9f8w-j867) - Updated the PostgreSQL JDBC driver to 42.7.12 to prevent a silent downgrade to authentication without channel binding when the certificate uses an unsupported signature algorithm

### Dependencies and Docker images
* Updated OpenICF to [2.0.4](/blog/2026-07-22-openicf-2-0-4-released)
* Moved the Ubuntu image from Ubuntu 22.04 to 24.04 and switched the Alpine image from JDK 17 to JRE 25. Both images now use Java 25 and support `linux/riscv64`

### Build and testing
* Added CodeQL security scanning, reduced the macOS and Windows build matrix and added concurrency controls to the build workflow
* Enabled all Javadoc checks except `missing`, fixed the reported issues and re-enabled three tests

Full changeset ([more details](https://github.com/OpenIdentityPlatform/OpenIDM/compare/7.1.0...7.1.2))

## Thanks for the contributions

<i id="vharseko">1. <a href="https://github.com/vharseko" target="_blank">Valery Kharseko</a></i>
<br/>
<i id="mountainousmolehill">2. <a href="https://github.com/mountainousmolehill" target="_blank">mountainousmolehill</a></i>
<br/>
<i id="tonghuaroot">3. <a href="https://github.com/tonghuaroot" target="_blank">tonghuaroot</a></i>
