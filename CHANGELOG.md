# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres
to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.2.4] - 2026-12-30

### Changed

- Updated dependencies, among them `mermaid` from 12.4.1 to 13.0.0.

## [2.2.3] - 2026-12-22

### Changed

- Updated dependencies.

## [2.2.2] - 2026-12-01

### Changed

- Updated dependencies.

## [2.2.1] - 2026-11-30

### Changed

- Updated `mermaid` from 12.3.0 to 12.4.0.

## [2.2.0] - 2026-11-27

### Added

- Added `osiws` commands to submit OpenSearch index writer upsert and delete jobs from YAML and CSV input and to export
  their complete reports.

## [2.1.15] - 2026-11-25

### Changed

- Updated `dompurify` from 3.4.18 to 3.5.0.

## [2.1.14] - 2026-11-23

### Changed

- Updated `ch.admin.bit.jeap:jeap-internal-spring-boot-parent` from 11.16.0 to 11.17.0.
- Updated `org.commonmark:commonmark` from 0.32.0 to 0.33.0.
- Updated `org.commonmark:commonmark-ext-gfm-tables` from 0.32.0 to 0.33.0.
- Updated `org.commonmark:commonmark-ext-gfm-strikethrough` from 0.32.0 to 0.33.0.
- Updated `org.commonmark:commonmark-ext-autolink` from 0.32.0 to 0.33.0.
- Updated `org.commonmark:commonmark-ext-yaml-front-matter` from 0.32.0 to 0.33.0.
- Updated `org.commonmark:commonmark-ext-heading-anchor` from 0.32.0 to 0.33.0.
- Updated `com.microsoft.playwright:playwright` from 1.65.0 to 1.65.1.
- Updated `org.springframework.shell:spring-shell-dependencies` from 4.0.3 to 4.0.4.
- Updated `org.apache.maven:apache-maven` from 3.10.1 to 3.10.2.

## [2.1.13] - 2026-11-19

### Changed

- Updated dependencies.

## [2.1.12] - 2026-11-17

### Changed

- Updated `dompurify` from 3.4.17 to 3.4.18.

## [2.1.11] - 2026-11-16

### Changed

- Updated `@plantuml/core` from 1.2026.9 to 1.2026.10.

## [2.1.10] - 2026-11-10

### Changed

- Updated dependencies.

## [2.1.9] - 2026-11-09

### Changed

- Updated dependencies.

## [2.1.8] - 2026-11-06

### Changed

- Updated `mermaid` from 12.2.0 to 12.3.0.

## [2.1.7] - 2026-11-04

### Changed

- Updated `org.commonmark:commonmark` from 0.31.0 to 0.32.0.
- Updated `org.commonmark:commonmark-ext-gfm-tables` from 0.31.0 to 0.32.0.
- Updated `org.commonmark:commonmark-ext-gfm-strikethrough` from 0.31.0 to 0.32.0.
- Updated `org.commonmark:commonmark-ext-autolink` from 0.31.0 to 0.32.0.
- Updated `org.commonmark:commonmark-ext-yaml-front-matter` from 0.31.0 to 0.32.0.
- Updated `org.commonmark:commonmark-ext-heading-anchor` from 0.31.0 to 0.32.0.

## [2.1.6] - 2026-11-03

### Changed

- Updated dependencies.

## [2.1.5] - 2026-11-02

### Changed

- Updated dependencies.

## [2.1.4] - 2026-10-29

### Changed

- The build renders the docs preview diagrams in Chrome (`DocsPreviewBrowserTest`), so an update of mermaid,
  @plantuml/core or DOMPurify that breaks the preview fails the build instead of being merged and released. The build
  needs an installed Chrome.

## [2.1.3] - 2026-10-29

### Changed

- Updated `org.apache.commons:commons-csv` from 1.10.0 to 1.14.1.
- Updated `org.commonmark:commonmark` from 0.28.0 to 0.31.0.
- Updated `org.commonmark:commonmark-ext-gfm-tables` from 0.28.0 to 0.31.0.
- Updated `org.commonmark:commonmark-ext-gfm-strikethrough` from 0.28.0 to 0.31.0.
- Updated `org.commonmark:commonmark-ext-autolink` from 0.28.0 to 0.31.0.
- Updated `org.commonmark:commonmark-ext-yaml-front-matter` from 0.28.0 to 0.31.0.
- Updated `org.commonmark:commonmark-ext-heading-anchor` from 0.28.0 to 0.31.0.
- Updated `org.apache.maven:apache-maven` from 3.9.16 to 3.10.0.
- Updated `actions/cache` from v4 and v5 to v6.
- Updated `actions/checkout` from v4 to v7.
- Updated `actions/upload-artifact` from v4 to v7.
- Updated `actions/download-artifact` from v4 to v8.
- Updated `softprops/action-gh-release` from v2 to v3.
- Updated `mermaid` from 11.17.2 to 12.2.0.

### Fixed

- The CHANGELOG entry of a Dependabot pull request also lists the npm and GitHub Actions updates.
- The open source compliance check no longer fails when `publiccode.yml` and `THIRD-PARTY-LICENSES.md` both change.

## [2.1.2] - 2026-10-29

### Changed

- Dependabot proposes all dependency updates (Maven, npm, GitHub Actions) daily in one pull request, with a 3-day
  cooldown for libraries outside `ch.admin`. A workflow adds the patch version bump and CHANGELOG entry, and the pull
  request is merged and released automatically once the build is green.

## [2.1.1] - 2026-10-29

### Security

- Updated `jeap-internal-spring-boot-parent` from 11.8.1 to 11.9.1 to fix a vulnerability in `tools.jackson.core:jackson-databind`
  (3.2.3 → 3.2.4): CVE-2026-110879, CVE-2026-54512 (SNYK-JAVA-TOOLSJACKSONCORE-21761838).

## [2.1.0] - 2026-10-27

### Added

- `jeap docs preview` shows the Markdown docs of a repository in the browser, with Mermaid, PlantUML and Graphviz
  diagrams, and reloads them when a file changes. See [Docs Preview](docs/docs-preview.md).
- `jeap docs build` writes the same pages as a static site, e.g. for pull request previews.

## [2.0.0] - 2026-10-27

### Changed

- The CLI runs as a native binary on the host (Linux x86_64, macOS arm64) instead of a Docker container. The
  launcher downloads and updates the binary and uses the system Java truststore. Re-run the installer to upgrade, see
  [Upgrade from jEAP CLI 1.x to 2.x](docs/upgrade-to-2.md).
- Migrations run the final `install` build themselves.
- Moved the installation, configuration and build documentation from the README to `docs/`.

### Removed

- Container image, `JEAP_CLI_IMAGE`, `JEAP_CLI_NO_HOST_CERTS` and the container mount variables.

### Security

- Updated the jEAP parent to 11.8.1 (Spring Boot 4.1.2, Jackson 3.2.3), which fixes CVE-2026-89407, CVE-2026-68497
  and CVE-2026-91776.

## [1.10.1] - 2026-08-31

### Fixed

- Corrected PCS maintenance report fixtures to match persisted initial task states.

## [1.10.0] - 2026-08-28

### Changed

- Updated the Spring Boot 4 migration targets to `jeap-spring-boot-parent` 40.5.0 and `jeap-internal-spring-boot-parent` 9.1.0.
- The migration now updates the jEAP parent to the latest stable release and keeps the pinned target if resolution fails.

## [1.9.0] - 2026-08-26

### Added

- Added PCS maintenance commands for relation reevaluation, process-data backfill, relation republication and reports.
- Added canonical YAML and RFC-compatible CSV input with deterministic normalization and local validation.

## [1.8.5] - 2026-08-17

### Fixed

- Insert project-level dependency management at the root POM level when plugin dependencies are present.
- Preserve an existing jEAP parent version when it is newer than the Spring Boot 4 migration target.

### Changed

- Updated the CLI parent and Spring Boot 4 migration targets to `jeap-spring-boot-parent` 39.0.1 and `jeap-internal-spring-boot-parent` 8.10.0.

## [1.8.4] - 2026-08-04

### Fixed

- Updated the Spring Boot 4 migration to handle wildcard Spring Retry and health imports.

### Changed

- Updated the Spring Boot 4 migration to use `jeap-rewrite-recipes` 1.5.6.
- Updated the Spring Boot 4 migration target to `jeap-spring-boot-parent` 38.0.1.

## [1.8.3] - 2026-07-27

### Fixed

- Updated the Spring Boot 4 migration to use `jeap-rewrite-recipes` 1.5.5, including Mockito `@Mock` and `@Captor` initialization.

## [1.8.2] - 2026-07-27

### Fixed

- Spring Boot 4 migration now handles wildcard-imported security matchers, remaining JUnit 4 assertions, and ambiguous Spring `MediaType` imports.
- Fail the OpenRewrite step when an `AntPathRequestMatcher` usage remains after migration.

### Changed

- Updated Spring Boot 4 migration targets to `jeap-spring-boot-parent` 37.6.0 and `jeap-internal-spring-boot-parent` 8.5.5.
- Updated the Spring Boot 4 migration to use the released `jeap-rewrite-recipes` 1.5.4.

## [1.8.1]

### Changed

- Spring Boot 4 Migration: Updated target version for jeap-spring-boot-parent to 36.1.1.

## [1.8.0]

### Changed

- Spring Boot 4 Migration: Updated target versions for jeap-spring-boot-parent and jeap-internal-spring-boot-parent to 35.11.1 and 8.3.3 respectively.

## [1.7.0]

### Added

- Added `--references-csv` support to `pas-backfill send` for loading archive data references from CSV files.

## [1.6.3]

### Added

- Added `pas-backfill send` and `pas-backfill report` commands for submitting PAS backfill YAML jobs and reading reports.
- Added `pas-backfill-db` starter library
- Added documentation for the PAS backfill job YAML structure.

### Changed

- Updated Readme and Docs

## [1.6.2] - 2026-06-17

### Changed

- Removed the "preliminary release" designation from the Spring Boot 4 migration command in the README, documentation, and changelog
- Minor formatting cleanup in the README and Spring Boot 4 migration documentation

## [1.6.1] - 2026-06-12

### Changed

- Updated jEAP Spring Boot 4 migration target parent versions to 35.6.0 (jeap-spring-boot-parent) and 8.2.0 (jeap-internal-spring-boot-parent)

## [1.6.0] - 2026-06-10

### Changed

- Migrated jeap-cli to Spring Boot 4, adapting the commands to the Spring Shell 4 annotation API.
- The GraalVM native build requires Spring Shell 4.0.2 (annotation-based commands were not registered in native
  images before it, spring-projects/spring-shell#1229) and removal of the `native` profile's `--future-defaults=all`
  build argument (incompatible with Spring Boot 4's AOT reflection hints).
- Disabled Spring Shell's interactive mode so the CLI runs the given command and exits; Spring Shell 4 otherwise
  starts an interactive REPL and ignores the command-line arguments.

## [1.5.3] - 2026-06-10

### Changed

- Updated jeap spring boot parent version to 35.4.0 for the Spring Boot 4 migration

## [1.5.2] - 2026-06-02

### Changed
- Updated jeap spring boot parent version

### Fixed
- Fixed an issue with the jeap-cli script which was failing when codeartifact was not configured in .npmrc


## [1.5.1] - 2026-06-01

### Changed
- Updated jeap-recipes dependency to newest version 
- Refactored Spring Boot 4 Migration Steps
- Enhanced `ReplaceTextInSpringProperties` for idempotent execution and prevention of prefix duplication
- Modified related tests to align with the updated migration sequence and logic.

## [1.5.0] - 2026-05-06

### Added

Added new Spring Boot 4 preparation step (`PrepareForSpringBoot4ParentUpgrade`) executed before parent/dependency updates
- Set jEAP parent to `35.0.0` at the start of preparation so Spring Boot 4 managed dependencies can be resolved
- Added automatic project-level `dependencyManagement` entries for dependencies no longer managed by Spring Boot/jEAP parent
- Added optional resolution of latest stable dependency versions from Maven Central (with fallback to existing project versions)
- Added TODO comments to generated `dependencyManagement` entries to prompt manual verification of explicit management and selected version
- Added/updated unit tests for Spring Boot 4 preparation behavior
- Replaced `com.github.tomakehurst:wiremock-jre8-standalone` with `org.wiremock:wiremock-standalone` during Spring Boot 4 migration
- Renamed `spring-boot-starter-aop` to `spring-boot-starter-aspectj` during Spring Boot 4 migration
- Removed local `<version>` declarations for dependencies that are now managed at project level
- Removed: Spring Boot 4 auto-fix integration with GitHub Copilot CLI and all related flags and documentation. Migration now runs without Copilot CLI auto-fix support.

### Breaking
- The `--auto-fix-errors-via-copilot-cli` and `--auto-fix-max-retries` options have been removed. All Copilot CLI auto-fix logic and tests are deleted.

## [1.4.0] - 2026-04-23

### Changed

- Extended Spring Boot 4 migration command to replace the `aws-secretsmanager:` Spring config import location prefix
  with `jeap-aws-secretsmanager:` in all Spring property files (`application.yml`, `application.yaml`,
  `application.properties` and profile-specific variants), resolving a conflict between the jEAP AWS config starter
  and Spring Cloud AWS Secrets Manager

## [1.3.1] - 2026-03-31

### Changed

- Changed Spring Boot 4 migration command to use the jEAP Spring Boot 4 upgrade recipe

## [1.3.0] - 2026-03-27

### Added

- Add Spring Boot 4 migration command (`migrate spring-boot-4`) with jEAP parent update, jEAP dependency update, and
  OpenRewrite Spring Boot 4 recipe execution
- Add dedicated `UpdateJeapParent`, `UpdateJeapDependencies`, and `RunOpenRewriteRecipe` step classes for reusable Maven
  plugin invocations

## [1.2.1] - 2026-02-27

### Changed

- Install unzip in CLI image to fix maven wrapper migration step when running in the CLI container

## [1.2.0] - 2026-02-05

### Changed

- Maven wrapper migration step now also updates the distributionSha256Sum value in the .mvn/wrapper/maven-wrapper.properties file.

## [1.1.0] - 2026-01-30

### Added

- Automatically mount host CA certificates into the container to improve corporate proxy support
- New environment variable `JEAP_CLI_NO_HOST_CERTS=1` to disable automatic host certificate mounting
- Fix maven wrapper migration step to correctly update the .mvn/wrapper/maven-wrapper.properties file, keeping
  newlines as required by the mvnw script.

## [1.0.0] - 2026-01-29

### Changed

- Make maven wrapper download work behind proxies by providing curl/wget in the container image

## [0.3.1] - 2026-01-20

### Changed

- Update .sdkmanrc files in the Java 25 migration step

## [0.3.0] - 2025-12-30

### Changed

- Add new step UpdateMavenWrapper to Java 25 migration with the following actions:
    - update Maven Wrapper to latest version
    - add a jvm.config file with options to ignore warning messages

## [0.2.4] - 2025-12-23

### Fixed

- Migrate codebuild image in GH Actions workflow when additional parameters are defined between uses: and with:

## [0.2.3] - 2025-12-11

### Fixed

- Replace amazoncorretto:25-al2032-headless with amazoncorretto:25-al2023-headless

## [0.2.2] - 2025-11-26

### Fixed

- Align version numbers, display correct version when running the CLI

## [0.2.1] - 2025-11-26

### Changed

- Make installer and CLI launcher script compatible with OS X 

## [0.2.0] - 2025-11-21

### Added

- Java 25 migration command with the following migration steps:
    - Update jEAP parent version using Maven versions plugin
    - Set `java.version` and `maven.compiler.release` properties in pom.xml
    - Update build/runtime container images to Java 25 (eclipse-temurin and jeap-runtime-coretto)
    - Update JIB Maven plugin base images to Java 25
    - Update GitHub Actions workflow jeap-codebuild-java images to Java 25
- GitHub Actions workflow enhancements:
    - Trivy security scanning with git history support for secrets detection
    - Open source compliance action for third-party licenses and publiccode.yml validation

## [0.1.0] - 2027-11-12

### Added

- Initial revision
