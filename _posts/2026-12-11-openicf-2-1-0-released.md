---
layout: home
landing-title: "OpenICF 2.1.0 Released"
landing-title2: "OpenICF 2.1.0 Released"
description: OpenICF 2.1.0 fixes four security vulnerabilities, adds SSH host key and TLS hostname verification, and improves CSV synchronization and XML search and update performance
keywords: 'OpenICF, Identity Connector Framework, 2.1.0, security update, SSH, Kerberos, known_hosts, Java Connector Server, TLS, WebSocket, CSV File connector, XML connector, Groovy, OpenDJ 5.2.1'
imageurl: 'openicf-og.png'
share-buttons: true
---
# OpenICF 2.1.0 Released
[Download](https://github.com/OpenIdentityPlatform/OpenICF/releases/tag/2.1.0)

## What's new

### Security vulnerabilities
* [GHSA-g3h9-49cj-pr2f](https://github.com/OpenIdentityPlatform/OpenICF/security/advisories/GHSA-g3h9-49cj-pr2f) - The SSH and Kerberos connectors now verify the SSH server's host key
* [GHSA-8q28-fvf5-q5fv](https://github.com/OpenIdentityPlatform/OpenICF/security/advisories/GHSA-8q28-fvf5-q5fv) - Fixed an authentication bypass in the CSV File connector
* [GHSA-qv5p-8xwx-8mj7](https://github.com/OpenIdentityPlatform/OpenICF/security/advisories/GHSA-qv5p-8xwx-8mj7) - Fixed command injection in the Kerberos connector and the SSH command builder
* [GHSA-pw5x-vvp3-m5r8](https://github.com/OpenIdentityPlatform/OpenICF/security/advisories/GHSA-pw5x-vvp3-m5r8) - Removed the Java Connector Server's default key, which could allow remote code execution

### Upgrade notes
* Before upgrading the SSH or Kerberos connector, verify the host keys for each configured SSH host and port through a trusted channel. Install them in an OpenSSH `known_hosts` file that the connector can read. The default path is `${user.home}/.ssh/known_hosts`. Set `knownHostsFile` to use a different path
* If an SSH server offers only RSA/SHA-1 host keys, configure it to offer Ed25519, ECDSA or RSA/SHA-2 before upgrading
* The Java Connector Server no longer ships with a default key. Set a unique, randomly generated key before the first start and configure the same key on the clients. Run `bin/ConnectorServer.sh /setKey` on Unix or `bin\ConnectorServer.bat /setKey` on Windows to enter the key at a prompt. For Docker, pass the key in `CONNECTORSERVER_KEY`
* Both the legacy SSL client and the secure WebSocket client now check the connector server's certificate against the configured host. Check that the certificate covers the hostname or IP address clients use

### CSV File connector
* Synchronization compares snapshots in linear time, skips rows without a UID and no longer reports unchanged rows
* Synchronization compares a stable copy of the CSV file with the previous snapshot. That copy becomes the next snapshot only if the handler accepts at least one change and never stops the sync early. A failed sync cleans up its temporary copies
* The connector now enforces `syncFileRetentionCount`, reuses snapshots with the same modification time and fails a sync if its token refers to a missing snapshot
* When a handler returns `false`, synchronization stops immediately. The next sync from the returned token offers all changes from the interrupted sync again, including those the handler already accepted
* Updates and deletes write a private copy alongside the original file to prevent a partial rewrite from replacing it. Both operations preserve the calling thread's interrupt flag

### XML connector
* The connector indexes entries by `__UID__` and `__NAME__`, avoids reloading unchanged files and saves the document in linear time. Each change is saved atomically before the operation returns
* Create and update validate attributes against the schema before changing an entry. They reject unknown and duplicate attributes and use the schema's spelling for attribute names
* Updates reject duplicate names and return the new UID. Authentication, lookup, update and delete now fall back to the entry's name when its own `__UID__` is empty
* Updates, deletes and authentication use only the entry's own elements. Binary and guarded attributes are written as one XML element per value
* Searches now handle negated, multi-valued and numeric filters correctly and match attribute names regardless of case. The result handler runs outside the file lock and can stop the search by returning `false`
* Updated the bundled Xerces library from 2.6.2 to 2.12.2

### Framework and connector fixes
* OpenICF protects secrets in memory with AES-GCM and a fresh initialization vector for each value. Archive extraction rejects entries outside the destination directory
* Remote requests can be cancelled before dispatch. Shutdown no longer causes a cancelled initial `CONNECTOR_INFO` request to be sent again
* The WebSocket server now returns the specific reason for rejecting an unauthorized connection
* `OrFilter.getRight()` preserves OR semantics for filters with three or more operands. Malformed numeric values now raise a domain-specific exception
* Active Directory account lockout and password expiration checks now read the computed account control flags
* CREST queries reuse connections, parse results on the calling thread and stop when the handler returns `false`. With HTTP Basic authentication, only the first request to a host incurs a 401 challenge
* The Groovy connector compiles each `runScriptOnConnector` script once per engine and allows evicted scripts to unload. REST, CREST and SQL clients close even if the release script fails
* JavaScript execution now uses the caller's class loader when supplied. Releasing a customizer unregisters its published class

### Dependencies and build
* Updated OpenDJ to [5.2.1](/blog/2026-12-10-opendj-5-2-1-released), which brings in support for nullable types in the OpenAPI transformer. The Groovy connector now builds against the managed `httpasyncclient` 4.1.4
* Docker builds apply Ubuntu security updates and scan images with Trivy
* Added Java 27 to the build workflow, aligned CodeQL with the release JDK, restricted workflow token permissions and pinned third-party actions
* Updated the Maven Central publishing plugin, removed the Maven 3.9 pin and fixed timing and cleanup issues in the batch, LDAP and Windows tests

Full changeset ([more details](https://github.com/OpenIdentityPlatform/OpenICF/compare/2.0.4...2.1.0))

## Thanks for the contributions

<i id="vharseko">1. <a href="https://github.com/vharseko" target="_blank">Valery Kharseko</a></i>
<br/>
<i id="maximthomas">2. <a href="https://github.com/maximthomas" target="_blank">Maxim Thomas</a></i>
<br/>
<i id="alex-sc">3. <a href="https://github.com/alex-sc" target="_blank">Alex P</a></i>
<br/>
<i id="EQSTLab">4. <a href="https://github.com/EQSTLab" target="_blank">EQSTLab</a></i>
<br/>
<i id="232-323">5. <a href="https://github.com/232-323" target="_blank">232-323</a></i>
