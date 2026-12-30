---
layout: home
landing-title: "OpenIDM 7.2.0 Released"
landing-title2: "OpenIDM 7.2.0 Released"
description: OpenIDM 7.2.0 addresses nine OpenIDM security vulnerabilities, restores the identity provider catalogue, adds an option to require SMTP STARTTLS and updates OpenICF to 2.1.0
keywords: 'OpenIDM, identity management, release, 7.2.0, security update, self-service registration, OpenID Connect, synchronization, OrientDB, SMTP, STARTTLS, OpenICF 2.1.0, ActiveMQ, CVE-2026-50734, CVE-2026-53917'
imageurl: 'openidm-og.png'
share-buttons: true
---
# OpenIDM 7.2.0 Released
[Download](https://github.com/OpenIdentityPlatform/OpenIDM/releases/tag/7.2.0)

## What's new

### Security vulnerabilities
* [GHSA-68qr-m74g-8h7x](https://github.com/OpenIdentityPlatform/OpenIDM/security/advisories/GHSA-68qr-m74g-8h7x) - Fixed a privilege escalation flaw in self-service registration that affected unauthenticated requests
* [GHSA-2cvh-88pf-4pqx](https://github.com/OpenIdentityPlatform/OpenIDM/security/advisories/GHSA-2cvh-88pf-4pqx) - Registration now checks authorization for every changed account property and validates identity provider data to prevent unauthorized administrator access
* [GHSA-xcwj-cw6h-22cq](https://github.com/OpenIdentityPlatform/OpenIDM/security/advisories/GHSA-xcwj-cw6h-22cq) - OpenIDM includes the OpenID Connect audience validation fix from Commons 3.2.3 and again requires password reauthentication to change protected fields in linked social sessions
* [GHSA-fr2h-5f67-gf77](https://github.com/OpenIdentityPlatform/OpenIDM/security/advisories/GHSA-fr2h-5f67-gf77) - Fixed query filter injection that could cause synchronization to link or modify the wrong account
* [GHSA-f44v-5pj6-2r98](https://github.com/OpenIdentityPlatform/OpenIDM/security/advisories/GHSA-f44v-5pj6-2r98) - Password policy validation now uses a linear-time literal comparison to prevent regular expression denial of service
* [GHSA-8xc7-hvvv-vrj2](https://github.com/OpenIdentityPlatform/OpenIDM/security/advisories/GHSA-8xc7-hvvv-vrj2) - Fixed resource exhaustion in password validation and enforced the caller's permissions when the policy API reads stored profile data
* [GHSA-hvf6-f983-5qc7](https://github.com/OpenIdentityPlatform/OpenIDM/security/advisories/GHSA-hvf6-f983-5qc7) - Email validation now limits input length and checks addresses in linear time
* [GHSA-w427-2f8w-rgc3](https://github.com/OpenIdentityPlatform/OpenIDM/security/advisories/GHSA-w427-2f8w-rgc3) - End users can read authorized workflow definitions but can no longer delete deployments
* [GHSA-m4xh-8x28-fcr9](https://github.com/OpenIdentityPlatform/OpenIDM/security/advisories/GHSA-m4xh-8x28-fcr9) - OrientDB repository lookups now bind record identifiers as query parameters to prevent SQL injection
* [CVE-2026-50734](https://github.com/advisories/GHSA-7259-vf48-52q3) and [CVE-2026-53917](https://github.com/advisories/GHSA-f77w-px59-cqf5) - Updated the Apache ActiveMQ client from 5.19.4 to 5.19.8 to address memory exhaustion in OpenWire

### Upgrade notes
* Before upgrading, check stored user `mail` values. The new validator rejects addresses longer than 254 characters, whitespace, multiple `@` signs and empty domain labels. Invalid stored addresses can block full user updates and reconciliation writes
* Apply the email and password validation fixes to any project-local `script/policy.js`. Update deployed copies of sample scripts, mappings and workflows that build correlation filters from source values. Review custom workflow access rules
* Set a nonblank, registered `client_id` for each enabled OpenID Connect provider and explicit resolver, including configurations that use discovery. Tokens with additional audiences or a mismatched authorized party are rejected
* For manually configured social providers, check the managed `user` schema in `conf/managed.json`. Registration and account linking require each enabled provider's profile collection to appear in `schema.properties.idps.items.resourceCollection`
* Change any `secureHash` field configured for MD5 or SHA-1 to SHA-256 or stronger before writing new values. OpenIDM can still verify existing MD5 and SHA-1 hashes
* When SMTP uses STARTTLS, the server certificate must match the configured host and chain to a certificate in the JVM trust store by default. Check the certificate and trust store before upgrading
* If you also upgrade the Java Connector Server to [OpenICF 2.1.0](/blog/2026-12-11-openicf-2-1-0-released), configure a unique key on the server and its clients. The server no longer ships with a default key

### Administration and updates
* To require STARTTLS for outgoing mail, set `starttls.required` to `true` in `external.email` or select **Require STARTTLS** in the admin UI. This also enables STARTTLS. The default for `required` is `false`
* The update command now honors `--maxUpdateWaitTimeMs`. The default of `0` waits until the installation reaches a terminal state. On timeout, interruption or polling failure, the command detaches and leaves the server-side installation running. Follow the instructions in the log and check `maintenance/update/log/{id}` before resuming normal operation
* The update command checks running jobs again before reporting that `--maxJobsFinishWaitTimeMs` has expired
* The health service waits for the framework to start before reporting readiness. Creating the shared `HttpContext` on demand prevents a startup deadlock

### Identity providers, managed objects and UI
* Restored the identity provider catalogue and fixed how OpenIDM loads and refreshes provider configurations. For social registration and account linking, the profile lookup now checks the ID token nonce only for OpenID Connect providers
* OpenIDM rejects invalid time intervals on new role grants. Invalid intervals already in storage no longer prevent administrators from reading or correcting a user
* The admin UI, API descriptions and reverse relationship validation now recognize nullable relationship properties and collections
* OrientDB preserves application fields named `version` and `_openidm_id` when they do not represent record metadata
* UI filter editors now escape query filter values and prevent HTML injection. The UI resource servlet rejects paths outside its resource directory
* Script cache keys now use SHA-256

### Dependencies, documentation and builds
* Updated OpenICF to 2.1.0, Jetty to 12.0.40, Xerces to 2.12.2 and `lz4-java` to 1.11.4. Pinned `bcutil-fips` to 2.1.8
* Published the wiki How-To guides, refreshed the connector and configuration references and corrected bundled examples
* Docker builds apply Ubuntu security updates and scan images with Trivy
* Updated the build workflow to Java 27, aligned CodeQL with the release JDK and restricted GitHub Actions permissions
* Updated the Maven Central publishing plugin, removed the Maven 3.9 pin and fixed Windows startup checks and ZIP extraction in CI

Full changeset ([more details](https://github.com/OpenIdentityPlatform/OpenIDM/compare/7.1.2...7.2.0))

## Thanks for the contributions

<i id="vharseko">1. <a href="https://github.com/vharseko" target="_blank">Valery Kharseko</a></i>
<br/>
<i id="maximthomas">2. <a href="https://github.com/maximthomas" target="_blank">Maxim Thomas</a></i>
<br/>
<i id="Kr1shna4garwal">3. <a href="https://github.com/Kr1shna4garwal" target="_blank">Krishna Agarwal</a></i>
<br/>
<i id="CtrlcvsNya">4. <a href="https://github.com/CtrlcvsNya" target="_blank">CtrlcvsNya</a></i>
<br/>
<i id="alex-sc">5. <a href="https://github.com/alex-sc" target="_blank">Alex P</a></i>
<br/>
<i id="MitexiW">6. <a href="https://github.com/MitexiW" target="_blank">MitexiW</a></i>
