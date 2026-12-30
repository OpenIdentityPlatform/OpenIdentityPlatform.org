---
layout: home
landing-title: "OpenDJ 5.1.0 Released"
landing-title2: "OpenDJ 5.1.0 Released"
description: OpenDJ 5.1.0 adds a slim server ZIP and new status command options, fixes Windows service startup and shutdown, and corrects password validation and referential integrity checks
keywords: 'OpenDJ, LDAP, directory server, release 5.1.0, Windows service, password validation, referential integrity, status CLI, slim ZIP, Docker, JDK 26'
imageurl: 'opendj-og.png'
share-buttons: true
---
# OpenDJ 5.1.0 Released
[Download](https://github.com/OpenIdentityPlatform/OpenDJ/releases/tag/5.1.0)

## What's new

### Directory server fixes
* The Attribute Value Password Validator now checks whether a user attribute contains a substring of the proposed password. It also checks the reversed password when both substring and reverse checks are enabled
* The Referential Integrity plugin now applies `check-references` to values added or replaced in managed attributes during LDAP Modify operations, even when a deletion comes first
* Fixed a server crash when the File-Based Debug Logger was enabled
* The Windows service now retries the startup check while the server acquires its lock. Stopping the service no longer leaves it in an infinite loop

### Administration and packaging
* The `status` command now accepts `--hostname`, `--port` and `--trustAll` and respects the host and administration port supplied on the command line
* Added a server ZIP with the Maven classifier `slim`. Use the full ZIP if you need the bundled Cassandra driver or the Oracle, MySQL, SQL Server or PostgreSQL JDBC drivers
* The standard and Alpine Docker images no longer set `ROOT_PASSWORD` in the Dockerfile. Set it when starting the container. Initial setup and the health check use the same fallback when it is unset
* Updated `org.openidentityplatform.commons` to 3.1.0

### Documentation and CI
* Replaced hard-coded release numbers in the guides with version placeholders and corrected the snapshot version format
* Added JDK 26 to the build matrix. CI now builds and uploads the native Windows executables and tests starting and stopping the Windows service
* Stabilized the replication, changelog and lockdown mode tests and increased the replication connection timeout in the macOS integration test
* Updated GitHub Actions, limited push builds to selected branches and upgraded the local Docker registry used in CI to version 3

Full changeset ([more details](https://github.com/OpenIdentityPlatform/OpenDJ/compare/5.0.4...5.1.0))

## Thanks for the contributions

<i id="vharseko">1. <a href="https://github.com/vharseko" target="_blank">Valery Kharseko</a></i>
<br/>
<i id="maximthomas">2. <a href="https://github.com/maximthomas" target="_blank">Maxim Thomas</a></i>
<br/>
<i id="Copilot">3. <a href="https://github.com/apps/copilot-swe-agent" target="_blank">GitHub Copilot</a></i>
