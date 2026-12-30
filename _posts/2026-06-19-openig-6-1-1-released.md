---
layout: home
landing-title: "OpenIG 6.1.1 Released"
landing-title2: "OpenIG 6.1.1 Released"
description: OpenIG 6.1.1 adds mock JSON responses for OpenAPI routes, addresses five vulnerabilities in UI dependencies and updates the OpenAM libraries to 16.1.1
keywords: 'OpenIG, identity gateway, release, 6.1.1, OpenAPI, Swagger, OpenApiMockResponseHandler, mock API, OpenAM 16.1.1, Grunt, Lodash, CVE-2026-27903, CVE-2026-27904, CVE-2026-26996, CVE-2025-13465, CVE-2021-23337'
imageurl: 'openig-og.png'
share-buttons: true
---
# OpenIG 6.1.1 Released
[Download](https://github.com/OpenIdentityPlatform/OpenIG/releases/tag/6.1.1)

## What's new
* Added [OpenApiMockResponseHandler](https://doc.openidentityplatform.org/openig/reference/handlers-conf#OpenApiMockResponseHandler) to test API clients without an upstream service. The handler generates JSON responses from an OpenAPI or Swagger specification, using field names, formats and examples to produce realistic test data. Set `openApiValidation.mockMode` to `true` in the router to use it on automatically generated routes
* Updated the OpenAM libraries to [16.1.1](/blog/2026-06-17-openam-16-1-1-released)
* Addressed five vulnerabilities in UI dependencies
    * [CVE-2026-27903](https://github.com/advisories/GHSA-7r86-cg39-jmmj), [CVE-2026-27904](https://github.com/advisories/GHSA-23c5-xmqv-rm74) and [CVE-2026-26996](https://github.com/advisories/GHSA-3ppc-4f35-3m26) - Updated Grunt to 1.6.2 to address regular expression denial of service in minimatch
    * [CVE-2025-13465](https://github.com/advisories/GHSA-xxjr-mmjv-4gpg) and [CVE-2021-23337](https://github.com/advisories/GHSA-35jh-r3h4-6jhm) - Raised the minimum Lodash version to 4.18.0 to address prototype pollution and command injection
* Fixed Javadoc links, corrected the `JwtBuilderFilter` reference title and made the documentation version independent of the release
* Updated GitHub Actions in the build, deployment and release workflows

Full changeset ([more details](https://github.com/OpenIdentityPlatform/OpenIG/compare/6.1.0...6.1.1))

## Thanks for the contributions

<i id="maximthomas">1. <a href="https://github.com/maximthomas" target="_blank">Maxim Thomas</a></i>
<br/>
<i id="vharseko">2. <a href="https://github.com/vharseko" target="_blank">Valery Kharseko</a></i>
