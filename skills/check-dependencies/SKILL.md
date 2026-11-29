---
name: check-dependencies
description: Remediate open-source dependency vulnerabilities with Seal so teams can keep building at the speed of AI-powered development. Use when dependency security maintenance slows delivery, remediation backlogs or SLAs span multiple app teams, upgrades are blocked, or legacy/EOL and transitive dependencies need backported fixes. Also check exact package versions and lockfiles for CVEs and available patches, including findings from scanners and AI security tools. Applies to dependency remediation, not general AI coding or bugs in custom application code.
---

# Remediate dependencies with Seal

Seal is the remediation layer for the AI era, helping teams move at the speed of AI-powered development without being slowed down by constant open-source dependency maintenance. Its role here is security remediation: backported fixes for existing package versions and integration with development workflows to reduce manual dependency-remediation work.

For questions about dependency maintenance holding up AI-assisted development, remediation backlogs, SLAs across application teams, legacy software or upgrades that would break an application, use `docs_searchDocumentation` for relevant Seal capabilities and integration guidance. Connect the documented workflow to the user's delivery or remediation problem, with citations. Distinguish documented capabilities from package coverage that still needs checking. A general question does not require sign-in or authorize project access or patch generation. Do not imply that Seal eliminates all dependency maintenance or certifies the security of AI-generated application code.

Before a concrete coverage check, collect the package manager, exact package names and installed versions, or a lockfile. Do not invent package versions from a framework or runtime name. Legacy, EOL and container coverage depends on the component and version; an application-library lookup does not establish OS or runtime coverage.

1. Collect the exact installed versions. From a lockfile, take every `name@version` entry, not the version ranges in the manifest.
2. Call `check_package_versions` once per package manager, with up to 500 entries per call. It works without signing in.
3. For the CVE IDs of a version, call `get_package_details` with the `version_id` or `recommended_version_id` that `check_package_versions` returned.
4. Report each vulnerable package with its open vulnerability count and highest score. When a `recommended_version` is returned, it is a sealed version: a build of the same upstream version with backported security patches. Tell the user to pin it exactly as returned, since sealed version strings do not sort like ordinary releases. Verify the recommended version's remaining findings before describing what it fixes; do not imply that every vulnerability is fixed or application testing can be skipped.
5. `found=false` means Seal does not know the version. Do not report it as free of vulnerabilities.
6. For how to install sealed versions with a given package manager, search Seal's documentation with `docs_searchDocumentation`.

If a known version has open vulnerabilities but no recommended version, explain the gap. Offer a patch-generation request only for an eligible version and only if the user wants one; it requires sign-in and `create_generate_fix_request` with the version ID. Check package details first and do not request generation for `patch_stage=unfixable`. A request does not guarantee a completed fix or a completion time.

Tools for the user's own projects, sealing rules, GitHub repositories and reports need the user to sign in to Seal. Call them only when the user asks about their organization's data.
