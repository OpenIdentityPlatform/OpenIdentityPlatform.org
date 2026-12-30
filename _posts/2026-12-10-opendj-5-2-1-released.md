---
layout: home
landing-title: "OpenDJ 5.2.1 Released"
landing-title2: "OpenDJ 5.2.1 Released"
description: OpenDJ 5.2.1 fixes ten security vulnerabilities in OpenDJ, improves replication recovery and failover, and adds support for loading the Docker administration certificate from a mounted Secret
keywords: 'OpenDJ, LDAP, directory server, release 5.2.1, security update, TLS, SASL DIGEST-MD5, REST, OAuth 2.0, Subtree Delete, replication, failover, Docker, CVE-2026-102554'
imageurl: 'opendj-og.png'
share-buttons: true
---
# OpenDJ 5.2.1 Released
[Download](https://github.com/OpenIdentityPlatform/OpenDJ/releases/tag/5.2.1)

## What's new

### Security vulnerabilities
* [GHSA-xc73-7mmw-9j73](https://github.com/OpenIdentityPlatform/OpenDJ/security/advisories/GHSA-xc73-7mmw-9j73) - Fixed a denial of service that allowed unauthenticated TLS clients to exhaust the server heap
* [GHSA-6245-2mhf-cf43](https://github.com/OpenIdentityPlatform/OpenDJ/security/advisories/GHSA-6245-2mhf-cf43) - Fixed a key exchange issue that could expose encryption and integrity keys before authentication
* [GHSA-qg48-jrwp-c9w6](https://github.com/OpenIdentityPlatform/OpenDJ/security/advisories/GHSA-qg48-jrwp-c9w6) - Fixed an LDAP authorization check that could expose restricted server configuration
* [GHSA-9f4w-hf9g-rq5j](https://github.com/OpenIdentityPlatform/OpenDJ/security/advisories/GHSA-9f4w-hf9g-rq5j) - Fixed an unauthenticated denial of service when processing LDAP distinguished names
* [GHSA-h65f-46c9-36wm](https://github.com/OpenIdentityPlatform/OpenDJ/security/advisories/GHSA-h65f-46c9-36wm) - Fixed an unauthenticated denial of service in LDAP response handling
* [GHSA-fv3c-vjpv-2mr8](https://github.com/OpenIdentityPlatform/OpenDJ/security/advisories/GHSA-fv3c-vjpv-2mr8) - Failed SASL DIGEST-MD5 authentication attempts now count towards account lockout
* [GHSA-mq79-2cfj-fm72](https://github.com/OpenIdentityPlatform/OpenDJ/security/advisories/GHSA-mq79-2cfj-fm72) - REST access with HTTP Basic authentication now enforces mandatory password changes
* [GHSA-7xqx-5jj2-jvj9](https://github.com/OpenIdentityPlatform/OpenDJ/security/advisories/GHSA-7xqx-5jj2-jvj9) - OAuth 2.0 authorization for REST requests now enforces account restrictions
* [GHSA-rc26-cr5f-2mf9](https://github.com/OpenIdentityPlatform/OpenDJ/security/advisories/GHSA-rc26-cr5f-2mf9) - Scheduling a replication task through delegation now requires the appropriate replication privileges
* [GHSA-vfxf-p2vg-vpvx](https://github.com/OpenIdentityPlatform/OpenDJ/security/advisories/GHSA-vfxf-p2vg-vpvx) - Subtree Delete now checks delete permissions for each entry
* [CVE-2026-102554](https://github.com/advisories/GHSA-xxph-c9ww-hj94) - Updated Guava to 33.7.2 to address excessive memory allocation during deserialization

### Upgrade notes
* On Unix, `upgrade` now looks for `java` on the caller's `PATH` before narrowing it to `/bin:/usr/bin`. This fixes upgrades on systems where Java is installed outside those directories
* `setup`, `upgrade` and other server scripts now check temporary directories correctly when `/bin/sh` is ksh93
* Standalone `dsreplication` now writes diagnostics to `stderr`. If you capture its output in a script, check where you redirect that stream

### Replication fixes
* Replicas preserve the order of changes during recovery, duplicate delivery and interruptions to the session publisher
* Replication servers recover dropped queue entries from the changelog and retain prefetched updates when switching to the live queue
* Crash recovery removes incomplete changelog records. Switching replication servers no longer replays changes that the replica has already confirmed
* Fixed duplicate changelog cursors during publication and closed cursors after read failures
* Limited the time spent discovering replication servers during failover. A slow handshake no longer blocks failover, and the directory server retries a responding peer before declaring itself isolated
* The directory server retries its preferred replication server after reconfiguration and waits for the previous session to close before reconnecting
* Joining a topology no longer interrupts an active replication session during a full update
* Peers now receive newly learned generation IDs. A peer without a generation ID no longer triggers a mismatch warning
* A replication server finishing a planned shutdown waits for changelog readers and completes the stop exchange with its peers
* Unexpected end of stream now counts as a bad disconnection. Local shutdown no longer produces spurious heartbeat, monitor or peer disconnection errors
* OpenDJ publishes missing instance certificates in `cn=admin data` after replication starts and retries when a session becomes available
* `dsreplication status` and the control panel now display the full 64-bit count of missing changes
* When saving a certificate, `dsreplication` suggests the writable truststore used for the connection and can read its password from the associated `.pin` file

### Directory server fixes
* Large TLS handshakes now complete even when the certificate chain exceeds the write buffer on LDAPS or the administration connector
* Concurrent updates no longer cause LDAP persistent searches to miss notifications
* LDAP Search responses stay in order when a client sends a Bind on the same connection
* OpenDJ closes LDAP listener channels that fail to bind and releases JMX RMI sockets on shutdown
* Fixed resource leaks when checking the OAuth 2.0 token directory and reading extension JARs and manifests

### Packaging and distribution
* The Docker image can load and refresh the administration keystore and PIN from a mounted Secret through `SECRET_VOLUME`. If validation fails, the installed certificate stays in use
* Docker bootstrap now waits for the installer JVM to exit before starting the temporary server. Health checks verify bootstrap progress and the LDAPS port before launching an LDAP client
* The Alpine image uses a headless JRE. The default image omits AWT dependencies including fontconfig, FreeType and Brotli
* Unix startup and shutdown scripts now wait in the shell and report early server exits. Windows launchers limit the heap of the `WaitForFileDelete` helper JVM to 16 MiB
* Updated `org.openidentityplatform.commons` to 3.2.3 and pinned the `bcutil-fips` version for consistent Maven builds

### Documentation and CI
* Added Getting Started, Release Notes with the GitHub release history, and How-To guides including phpLDAPadmin setup with Docker and delegated access
* Expanded the administration guide to cover Memory, LDIF and subordinate backends, proxy suffix limitations, LDAP alias dereferencing and RFC 5805 transactions
* Added LDAP SDK examples and automated checks for cross-references between guides
* Extended replication tests to cover crashes, restarts and changes in topology under load, with additional diagnostics for missing changes and stalled writes
* Added an administration connector check after Windows MSI upgrades and stabilized replication, LDAP and JMX tests
* Updated Testcontainers and GitHub Actions, aligned CodeQL analysis with the release JDK and removed the Maven 3.9 pin

Full changeset ([more details](https://github.com/OpenIdentityPlatform/OpenDJ/compare/5.2.0...5.2.1))

## Thanks for the contributions

<i id="vharseko">1. <a href="https://github.com/vharseko" target="_blank">Valery Kharseko</a></i>
<br/>
<i id="maximthomas">2. <a href="https://github.com/maximthomas" target="_blank">Maxim Thomas</a></i>
<br/>
<i id="prthakre">3. <a href="https://github.com/prthakre" target="_blank">Prashant</a></i>
<br/>
<i id="kwakczuszka">4. <a href="https://github.com/kwakczuszka" target="_blank">kwakczuszka</a></i>
<br/>
<i id="alex-sc">5. <a href="https://github.com/alex-sc" target="_blank">Alex P</a></i>
<br/>
<i id="vivek4270">6. <a href="https://github.com/vivek4270" target="_blank">vivek4270</a></i>
<br/>
<i id="rix4uni">7. <a href="https://github.com/rix4uni" target="_blank">rix4uni</a></i>
