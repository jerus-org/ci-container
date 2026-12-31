# Changelog

All notable changes to this project will be documented in this file.

## [1.5.8] - 2026-12-31

### Fixed

- deps: update docker.io/library/rust docker tag to v1.101.0(pr [#648])
- deps: update ci-cargo-ecosystem(pr [#645])
- deps: update ci-release-pipeline(pr [#646])
- deps: update dependency toolkit to v8.1.4(pr [#647])

## [1.5.7] - 2026-12-27

### Fixed

- deps: update dependency gen-changelog to v0.3.0(pr [#644])
- deps: update ci-cargo-ecosystem(pr [#642])
- deps: update dependency toolkit to v8.1.3(pr [#643])

## [1.5.6] - 2026-12-23

### Fixed

- deps: update dependency gen-changelog to v0.2.0(pr [#641])
- deps: update dependency cull-gmail to v0.1.13(pr [#638])
- deps: update dependency toolkit to v8.1.2(pr [#639])
- deps: update dependency wasmtime-cli to v52.0.1(pr [#640])

## [1.5.5] - 2026-12-21

### Changed

- docs-add CLAUDE.md with agent rules(pr [#619])
- ci-add commit signature verification(pr [#620])
- chore-add verify-signatures policy(pr [#621])
- chore-fail verify job on external contributors(pr [#626])
- ci-Replace deprecated pipeline value(pr #632)

### Fixed

- deps: update dependency toolkit to v8.1.1(pr [#617])
- deps: update dependency cargo-expand to v1.0.129(pr [#616])
- deps: update docker.io/library/rust docker tag to v1.100.1(pr [#618])
- deps: update dependency wasmtime-cli to v51.0.1(pr [#625])
- deps: update docker.io/library/rust:1.100.1 docker digest to df62ac7(pr [#622])
- deps: update ci-cargo-ecosystem(pr [#623])
- deps: update dependency cargo-deny to v0.22.3(pr [#624])
- deps: update dependency cargo-binstall to v1.30.0(pr [#631])
- deps: update docker.io/library/rust:1.100.1 docker digest to 197e079(pr [#627])
- deps: update ci-release-pipeline(pr [#628])
- deps: update ci-wasm-tools(pr [#629])
- deps: update dependency cargo-nextest to v0.9.154(pr [#630])
- deps: update dependency wasmtime-cli to v52(pr [#637])
- deps: update docker.io/library/rust:1.100.1 docker digest to d8efef4(pr [#633])
- deps: update dependency gen-changelog to v0.1.15(pr [#634])
- deps: update dependency cargo-binstall to v1.31.0(pr [#635])
- deps: update dependency sccache to v0.22.0(pr [#636])

## [1.5.4] - 2026-11-29

### Fixed

- deps: update dependency toolkit to v8.1.0(pr [#612])
- deps: update docker.io/library/rust:1.100.0 docker digest to e840680(pr [#610])
- deps: update dependency cargo-binstall to v1.29.0(pr [#611])
- deps: update ci-cargo-ecosystem(pr [#613])
- deps: update dependency cargo-deny to v0.22.2(pr [#614])
- deps: update dependency pcu to v0.7.0(pr [#615])

## [1.5.3] - 2026-11-22

### Fixed

- deps: update dependency cargo-nextest to v0.9.150 [security](pr [#590])
- deps: update dependency cull-gmail to v0.1.12(pr [#596])
- deps: update docker.io/library/rust docker tag to v1.99.1(pr [#598])
- deps: update dependency toolkit to v8.0.3(pr [#597])
- deps: update ci-cargo-ecosystem(pr [#592])
- deps: update ci-release-pipeline(pr [#593])
- deps: update ci-wasm-tools(pr [#594])
- deps: update dependency cargo-about to v0.9.3(pr [#595])
- deps: update dependency cargo-binstall to v1.26.2(pr [#599])
- deps: update dependency wasmtime-cli to v50(pr [#600])
- deps: update docker.io/library/rust:1.99.1 docker digest to 8a4e90c(pr [#601])
- deps: update ci-cargo-ecosystem(pr [#602])
- deps: update dependency pcu to v0.6.41(pr [#603])
- deps: update dependency wasmtime-cli to v50.0.3(pr [#604])
- deps: update ci-security-tools(pr [#605])
- deps: update docker.io/library/rust docker tag to v1.100.0(pr [#607])
- deps: update dependency cargo-binstall to v1.28.0(pr [#606])
- deps: update dependency wasmtime-cli to v51(pr [#608])
- deps: update dependency pcu to v0.6.42(pr [#609])

## [1.5.2] - 2026-10-03

### Fixed

- deps: update dependency cargo-binstall to v1.25.0(pr [#589])
- deps: update dependency toolkit to v8.0.2(pr [#586])
- deps: update dependency wasmtime-cli to v49.0.2(pr [#587])
- deps: update docker.io/library/rust docker tag to v1.99.0(pr [#588])

## [1.5.1] - 2026-10-01

### Fixed

- deps: update dependency toolkit to v8(pr [#584])
- deps: update docker.io/library/rust:1.98.1 docker digest to a8a5f0a(pr [#579])
- deps: update ci-cargo-ecosystem(pr [#580])
- deps: update ci-release-pipeline(pr [#581])
- deps: update dependency wasmtime-cli to v48.0.3(pr [#582])
- deps: update dependency cargo-binstall to v1.24.0(pr [#583])
- deps: update dependency wasmtime-cli to v49(pr [#585])

## [1.5.0] - 2026-09-18

### Added

- add sccache to build-cargo-ecosystem stage(pr [#575])

### Fixed

- deps: update dependency toolkit to v7.4.0(pr [#572])
- deps: update docker.io/library/rust:1.98.0 docker digest to 620dbcd(pr [#571])
- deps: update dependency cargo-binstall to v1.23.0(pr [#573])
- deps: update docker.io/library/rust docker tag to v1.98.1(pr [#578])
- deps: update ci-cargo-ecosystem(pr [#576])
- deps: update dependency wasmtime-cli to v48.0.2(pr [#577])

## [1.4.4] - 2026-08-29

### Fixed

- deps: update docker.io/library/rust:1.98.0 docker digest to 271849e(pr [#565])
- deps: update ci-release-pipeline(pr [#566])
- deps: update dependency cull-gmail to v0.1.11(pr [#567])
- deps: update dependency wasmtime-cli to v48.0.1(pr [#568])
- deps: update dependency cargo-binstall to v1.22.0(pr [#569])
- deps: update dependency toolkit to v7.3.0(pr [#570])

## [1.4.3] - 2026-08-22

### Changed

- refactor-drop unused gen-orb-mcp binary(pr [#564])

### Fixed

- deps: update dependency toolkit to v7.2.0(pr [#561])
- deps: update dependency cargo-about to v0.9.2(pr [#557])
- deps: update dependency cargo-expand to v1.0.126(pr [#558])
- deps: update dependency pcu to v0.6.33(pr [#559])
- deps: update dependency wasmtime-cli to v47.0.4(pr [#560])
- deps: update docker.io/library/rust docker tag to v1.98.0(pr [#562])
- deps: update dependency wasmtime-cli to v48(pr [#563])

## [1.4.2] - 2026-08-17

### Fixed

- deps: update dependency toolkit to v7.1.0(pr [#556])
- deps: update docker.io/library/rust:1.97.1 docker digest to b1b3c9c(pr [#553])
- deps: update ci-release-pipeline(pr [#554])
- deps: update ci-cargo-ecosystem(pr [#555])

## [1.4.1] - 2026-08-08

### Fixed

- deps: update dependency pcu to v0.6.30(pr [#548])
- deps: update dependency cargo-binstall to v1.21.1(pr [#546])
- deps: update dependency gen-orb-mcp to v0.2.2(pr [#547])
- deps: update dependency toolkit to v7(pr [#550])
- deps: update dependency wasmtime-cli to v47.0.3(pr [#549])
- deps: update docker.io/library/rust:1.97.1 docker digest to 3382bd2(pr [#551])
- deps: update ci-cargo-ecosystem(pr [#552])

## [1.4.0] - 2026-07-24

### Added

- add cargo-about for license notices(pr [#541])

### Changed

- docs-refresh update_prlog header comment(pr [#543])

### Fixed

- deps: update dependency toolkit to v6.6.2(pr [#535])
- deps: update dependency cargo-expand to v1.0.124(pr [#536])
- deps: update dependency gen-changelog to v0.1.11(pr [#537])
- deps: update docker.io/library/rust docker tag to v1.97.1(pr [#538])
- deps: update dependency gen-orb-mcp to v0.2.0(pr [#539])
- deps: update dependency wasmtime-cli to v47(pr [#540])
- deps: update dependency pcu to v0.6.29(pr [#542])
- deps: update ci-domain-tools(pr [#544])
- deps: update ci-release-pipeline(pr [#545])

## [1.3.1] - 2026-07-16

### Fixed

- deps: update dependency toolkit to v6.6.0(pr [#529])
- deps: update dependency cargo-binstall to v1.21.0(pr [#532])
- deps: update docker.io/library/rust docker tag to v1.97.0(pr [#534])
- deps: update dependency cargo-release to v1.1.3(pr [#530])
- deps: update dependency gen-orb-mcp to v0.1.51(pr [#531])
- deps: update dependency cargo-deny to v0.20.2(pr [#533])

## [1.3.0] - 2026-07-07

### Added

- add clang+cmake so the build env is robust on trixie (#526)(pr [#527])

### Fixed

- deps: update dependency toolkit to v6.5.0(pr [#525])
- deps: update docker.io/library/rust:1.96.0 docker digest to 58fe975(pr [#521])
- deps: update ci-domain-tools(pr [#522])
- deps: update ci-release-pipeline(pr [#523])
- deps: update docker.io/library/rust docker tag to v1.96.1(pr [#524])
- deps: update dependency cargo-nextest to v0.9.140(pr [#528])

## [1.2.0] - 2026-06-27

### Added

- add cargo-docs-rs and cargo-msrv(pr [#512])

### Fixed

- deps: update docker.io/library/rust:1.96.0 docker digest to 6df234c(pr [#513])
- deps: update dependency cargo-binstall to v1.20.1(pr [#515])
- deps: update dependency cargo-nextest to v0.9.138(pr [#516])
- deps: update dependency wasmtime-cli to v45.0.3(pr [#517])
- deps: update dependency toolkit to v6.4.2(pr [#518])
- deps: update dependency wasmtime-cli to v46(pr [#519])
- deps: update dependency gen-orb-mcp to v0.1.47(pr [#520])
- deps: update ci-release-pipeline(pr [#514])

## [1.1.8] - 2026-06-18

### Fixed

- deps: update ci-release-pipeline to v0.6.25(pr [#511])

## [1.1.7] - 2026-06-18

### Fixed

- deps: update ci-release-pipeline to v0.6.24(pr [#510])

## [1.1.6] - 2026-06-17

### Fixed

- deps: update ci-domain-tools to v0.1.34(pr [#498])
- add clippy/rustfmt to audit image(pr [#500])
- deps: update docker.io/library/rust:1.96.0 docker digest to 4fd8406(pr [#501])
- deps: update ci-cargo-ecosystem(pr [#502])
- deps: update ci-domain-tools to v0.1.46(pr [#503])
- deps: update ci-release-pipeline(pr [#504])
- deps: update dependency toolkit to v6.3.0(pr [#508])
- deps: update ci-security-tools(pr [#505])
- deps: update ci-wasm-tools to v45.0.2(pr [#506])
- deps: update dependency cargo-binstall to v1.20.0(pr [#507])
- deps: update ci-release-pipeline to v0.6.23(pr [#509])

## [1.1.5] - 2026-06-02

### Fixed

- deps: update dependency cargo-binstall to v1.19.0(pr [#489])
- deps: update docker.io/library/rust:1.95.0 docker digest to a9cfb75(pr [#485])
- deps: update dependency wasmtime-cli to v43.0.2(pr [#486])
- deps: update dependency toolkit to v6.2.0(pr [#487])
- deps: update dependency wasmtime-cli to v44(pr [#488])
- deps: update docker.io/library/rust docker tag to v1.96.0(pr [#491])
- deps: update ci-cargo-ecosystem(pr [#492])
- deps: update dependency cargo-binstall to v1.19.1(pr [#493])
- deps: update dependency cargo-deny to v0.19.8(pr [#494])
- deps: update dependency pcu to v0.6.21(pr [#495])
- deps: update ci-wasm-tools(pr [#496])
- deps: update dependency wasmtime-cli to v45(pr [#497])

## [1.1.4] - 2026-04-18

### Fixed

- deps: update dependency cargo-deny to v0.19.4(pr [#478])
- deps: update dependency toolkit to v6.1.4(pr [#480])
- deps: update dependency cargo-binstall to v1.18.1(pr [#482])

## [1.1.3] - 2026-04-09

### Fixed

- deps: update dependency pcu to v0.6.18(pr [#476])

## [1.1.2] - 2026-04-08

### Fixed

- deps: update docker.io/library/rust:1.94.1 docker digest to dbc91e2(pr [#472])
- deps: update dependency gen-orb-mcp to v0.1.10(pr [#473])
- deps: update dependency toolkit to v6.1.0(pr [#474])
- deps: update docker.io/library/rust:1.94.1 docker digest to e8e2bb5(pr [#475])

## [1.1.1] - 2026-04-07

### Changed

- chore-update circleci-toolkit to 6.0.0(pr [#465])
- 👷 ci(circleci)-remove unused label from update_prlog.yml(pr [#470])

### Fixed

- deps: update docker.io/library/rust docker tag to v1.94.1(pr [#469])
- deps: update ci-release-pipeline(pr [#466])
- deps: update dependency cargo-binstall to v1.17.9(pr [#467])
- deps: update dependency cull-gmail to v0.1.8(pr [#468])
- deps: update dependency pcu to v0.6.17(pr [#471])

## [1.1.0] - 2026-03-26

### Added

- add lightweight audit stage with cargo-audit and cargo-deny(pr [#462])

### Fixed

- deps: update dependency cargo-deny to v0.19.0(pr [#463])
- deps: update dependency gen-orb-mcp to v0.1.9(pr [#464])

## [1.0.3] - 2026-03-25

### Fixed

- deps: update dependency cargo-release to v1.1.2(pr [#459])
- deps: update dependency gen-orb-mcp to v0.1.7(pr [#460])

## [1.0.2] - 2026-03-24

### Fixed

- deps: update dependency gen-orb-mcp to v0.1.6(pr [#458])

## [1.0.1] - 2026-03-23

### Fixed

- deps: update docker.io/library/rust:1.94.0 docker digest to f17e723(pr [#456])
- deps: update dependency gen-orb-mcp to v0.1.5(pr [#457])

## [1.0.0] - 2026-03-22

### Changed

- refactor-independent builder stages(pr [#455])

## [0.1.99] - 2026-03-21

### Fixed

- deps: update dependency cargo-nextest to v0.9.132(pr [#452])
- deps: update dependency gen-orb-mcp to v0.1.4(pr [#454])
- deps: update dependency cargo-binstall to v1.17.8(pr [#453])

## [0.1.98] - 2026-03-20

### Fixed

- deps: update dependency cargo-llvm-cov to v0.8.5(pr [#449])
- deps: update dependency wasmtime-cli to v43(pr [#450])
- deps: update dependency gen-orb-mcp to v0.1.3(pr [#451])

## [0.1.97] - 2026-03-19

### Fixed

- deps: update docker.io/library/rust:1.94.0 docker digest to 72724f1(pr [#445])
- deps: update dependency cargo-nextest to v0.9.131(pr [#446])
- deps: update dependency gen-orb-mcp to v0.1.2(pr [#447])
- deps: update dependency pcu to v0.6.14(pr [#448])

## [0.1.96] - 2026-03-17

### Fixed

- pin cargo-binstall, enforce --locked, remove curl/jq from base(pr [#442])
- deps: update docker.io/library/rust:1.94.0 docker digest to c328b17(pr [#443])
- deps: update dependency cargo-expand to v1.0.121(pr [#444])

## [0.1.95] - 2026-03-16

### Changed

- chore-CI alignment and best practices(pr [#440])

## [0.1.94] - 2026-03-14

### Fixed

- deps: update dependency cull-gmail to v0.1.7(pr [#437])

## [0.1.93] - 2026-03-13

### Fixed

- deps: update docker.io/library/rust:1.94.0 docker digest to 7e322aa(pr [#434])
- deps: update dependency cull-gmail to v0.1.6(pr [#435])
- deps: update dependency gen-orb-mcp to v0.1.1(pr [#436])

## [0.1.92] - 2026-03-12

### Fixed

- deps: update dependency toolkit to v4.9.5(pr [#432])
- deps: update dependency pcu to v0.6.13(pr [#433])

## [0.1.91] - 2026-03-11

### Changed

- BREAKING: ci(circleci)-mondernise ci process and adopt rolling config(pr [#428])
- 👷 ci(circleci)-add crate parameter to calculate_versions job(pr [#430])
- 👷 ci(circleci)-add version calculation job to release workflow(pr [#431])

### Fixed

- deps: update dependency pcu to v0.6.12(pr [#429])

## [0.1.90] - 2026-03-10

### Changed

- 👷 ci(circleci)-update executor configurations(pr [#427])

### Fixed

- deps: update dependency pcu to v0.6.11(pr [#426])

## [0.1.89] - 2026-03-10

### Fixed

- deps: update jerusdp/ci-rust:base docker digest to 8826ac7(pr [#423])
- deps: update dependency pcu to v0.6.10(pr [#424])

## [0.1.88] - 2026-03-06

### Fixed

- deps: update jerusdp/ci-rust:base docker digest to ea6e355(pr [#418])
- deps: update docker.io/library/rust:1.93.1 docker digest to ecbe59a(pr [#417])
- deps: update dependency kdeets to v0.1.29(pr [#419])
- deps: update docker.io/library/rust docker tag to v1.94.0(pr [#420])
- deps: update dependency toolkit to v4.8.0(pr [#421])
- deps: update dependency pcu to v0.6.9(pr [#422])

## [0.1.87] - 2026-03-03

### Fixed

- deps: update dependency rsign2 to v0.6.6(pr [#415])
- deps: update jerusdp/ci-rust:base docker digest to 7035b34(pr [#411])
- deps: update dependency nextsv to v0.19.29(pr [#412])
- deps: update dependency pcu to v0.6.8(pr [#413])

## [0.1.86] - 2026-02-27

### Fixed

- deps: update jerusdp/ci-rust:base docker digest to 8bfb37f(pr [#409])
- deps: update dependency toolkit to v4.5.4(pr [#406])
- deps: update dependency wasmtime-cli to v42.0.1(pr [#407])
- deps: update dependency nextsv to v0.19.28(pr [#410])

## [0.1.85] - 2026-02-26

### Fixed

- deps: update docker.io/library/rust:1.93.1 docker digest to 51c04d7(pr [#403])
- deps: update dependency pcu to v0.6.6(pr [#408])
- deps: update jerusdp/ci-rust:base docker digest to 2d9d40c(pr [#404])
- deps: update dependency gen-changelog to v0.1.7(pr [#405])

## [0.1.84] - 2026-02-25

### Fixed

- deps: update docker.io/library/rust:1.93.1 docker digest to 29f15ed(pr [#399])
- deps: update jerusdp/ci-rust:base docker digest to 7ce09eb(pr [#400])
- deps: update dependency nextsv to v0.19.27(pr [#401])
- deps: update dependency toolkit to v4.5.1(pr [#402])

## [0.1.83] - 2026-02-25

### Fixed

- deps: update docker.io/library/rust:1.93.1 docker digest to 4e7968e(pr [#396])
- deps: update dependency cargo-release to v1.1.1(pr [#397])
- deps: update dependency wasmtime-cli to v42(pr [#398])

## [0.1.82] - 2026-02-24

### Fixed

- add kdeets to final image COPY stage(pr [#394])

## [0.1.81] - 2026-02-23

### Added

- add rsign2 and bump pcu to 0.6.5(pr [#393])

### Fixed

- deps: update jerusdp/ci-rust:base docker digest to a8cb682(pr [#390])
- deps: update dependency gen-changelog to v0.1.6(pr [#391])
- deps: update dependency toolkit to v4.4.3(pr [#392])

## [0.1.80] - 2026-02-15

### Changed

- ♻️ refactor(docker)-reorder environment variables(pr [#380])
- 📦 build(docker)-update Dockerfile dependencies(pr [#381])

### Fixed

- deps: update dependency cull-gmail to v0.1.4(pr [#387])
- deps: update docker.io/library/rust:1.93.0 docker digest to bbde3ca(pr [#382])
- deps: update dependency cargo-llvm-cov to v0.8.4(pr [#385])
- deps: update dependency cargo-audit to v0.22.1(pr [#384])
- deps: update docker.io/library/rust docker tag to v1.93.1(pr [#386])
- deps: update dependency toolkit to v4.4.2(pr [#388])
- deps: update dependency cargo-release to v1(pr [#389])

## [0.1.79] - 2026-02-09

### Added

- add gen-orb-mcp to CI images(pr [#379])

### Fixed

- deps: update jerusdp/ci-rust:base docker digest to 129d1a3(pr [#376])
- deps: update dependency toolkit to v4.3.0(pr [#377])
- deps: update dependency wasmtime-cli to v41.0.3(pr [#378])

## [0.1.78] - 2026-02-01

### Fixed

- deps: update dependency pcu to v0.6.4(pr [#375])

## [0.1.77] - 2026-01-31

### Fixed

- deps: update dependency nextsv to v0.19.26(pr [#374])

## [0.1.76] - 2026-01-30

### Changed

- 🔧 chore(ci)-update docker tag format in CircleCI config(pr [#373])

## [0.1.75] - 2026-01-30

### Changed

- 🔧 chore(ci)-refactor docker tag assignment in config(pr [#372])

## [0.1.74] - 2026-01-29

### Changed

- 👷 ci(circleci)-update docker tag format(pr [#371])

## [0.1.73] - 2026-01-29

### Changed

- 👷 ci(circleci)-update docker login command(pr [#370])

## [0.1.72] - 2026-01-29

### Changed

- 👷 ci(config)-update command naming convention and tagging strategy(pr [#369])

### Fixed

- deps: update dependency wasmtime-cli to v41(pr [#364])
- deps: update docker.io/library/rust docker tag to v1.93.0(pr [#365])
- deps: update dependency wasm-pack to v0.14.0(pr [#366])
- deps: update dependency cargo-llvm-cov to v0.8.2(pr [#367])
- deps: pin dependencies(pr [#368])

## [0.1.71] - 2026-01-12

### Changed

- 🔧 chore(docker)-update Docker image references(pr [#345])
- Add custom manager for updating Dockerfile versioning(pr [#352])
- Fix fileMatch to managerFilePattern in renovate.json(pr [#354])
- Fix syntax error in renovate.json(pr [#355])
- Remove customManagers for Dockerfile updates(pr [#356])

### Fixed

- deps: update docker.io/library/rust docker tag to v1.92.0(pr [#346])
- deps: update dependency toolkit to v4(pr [#350])
- deps: update dependency toolkit to v4.2.1(pr [#351])
- deps: update dependency wasmtime-cli to v40(pr [#357])
- deps: update dependency cargo-fuzz to v0.13.1(pr [#358])
- deps: update dependency pcu to v0.6.3(pr [#359])
- deps: update dependency nextsv to v0.19.25(pr [#360])
- deps: update dependency cargo-llvm-cov to v0.6.23(pr [#361])
- deps: update dependency cargo-release to v0.25.22(pr [#362])
- deps: update dependency cull-gmail to v0.0.16(pr [#363])

## [0.1.70] - 2025-12-31

### Added

- add rolling 6-month multi-version image support(pr [#344])

## [0.1.69] - 2025-12-29

### Fixed

- add rust-src component to nightly toolchain for miri support(pr [#342])

## [0.1.68] - 2025-12-26

### Added

- add miri and cargo-fuzz support(pr [#341])

## [0.1.67] - 2025-12-21

### Changed

- 🔧 chore(Dockerfile)-downgrade cargo-audit version(pr [#339])
- 📦 build(docker)-cargo-audit  CVSS v4.0 (v0.22.0)(pr [#340])

## [0.1.66] - 2025-12-20

### Changed

- 📦 build(Dockerfile)-update cargo-audit to version 0.22.0(pr [#338])

### Fixed

- deps: update dependency toolkit to v3(pr [#337])
- deps: update rust docker tag to v1.92.0(pr [#335])
- deps: update dependency sonarcloud to v4(pr [#336])

## [0.1.65] - 2025-12-07

### Fixed

- deps: update rust docker tag to v1.91.1(pr [#333])

## [0.1.64] - 2025-11-07

### Fixed

- deps: update dependency toolkit to v2.16.0(pr [#331])
- deps: update rust docker tag to v1.91.0(pr [#332])

## [0.1.63] - 2025-10-26

### Changed

- 📦 build(docker)-update cull-gmail version(pr [#330])

## [0.1.62] - 2025-10-26

### Changed

- 📦 build(docker)-add cull-gmail to docker image(pr [#329])

## [0.1.61] - 2025-10-24

### Changed

- 👷 ci(circleci)-add go version 1.89 to test matrix(pr [#328])

## [0.1.60] - 2025-10-07

### Fixed

- deps: update dependency toolkit to v2.13.4(pr [#326])

## [0.1.59] - 2025-09-28

### Changed

- 📦 build(Dockerfile)-update gen-changelog version to 0.1.3(pr [#325])

## [0.1.58] - 2025-09-27

### Changed

- 👷 ci(circleci)-update orb versions(pr [#321])
- 🔧 chore(Dockerfile)-update gen-changelog version(pr [#322])
- 👷 ci(circleci)-update configuration for workflow parameters(pr [#323])
- 📦 build(dockerfile)-update gen-changelog version(pr [#324])

## [0.1.57] - 2025-09-24

### Changed

- 👷 ci(config)-update rust versions in CI matrix(pr [#320])

## [0.1.56] - 2025-09-19

### Changed

- 👷 ci(circleci)-update crate installation command name(pr [#316])
- 📦 build(dockerfile)-update crate versions(pr [#317])
- 👷 ci(circleci)-add github release command(pr [#318])
- 👷 ci(circleci)-fix update_prlog flag in config(pr [#319])

## [0.1.55] - 2025-09-17

### Changed

- 🔧 chore(makefile)-enhance build scripts with logging(pr [#307])
- 📝 docs-rename CHANGELOG.md to PRLOG.md(pr [#308])
- 📦 build(dockerfile)-update and reorganize cargo dependencies(pr [#309])
- 👷 ci(circleci)-enhance CircleCI configuration with new jobs(pr [#310])
- 👷 ci(circleci)-fix parameter references in config(pr [#311])
- 👷 ci(circleci)-fix syntax error in config.yml(pr [#312])
- 👷 ci(circleci)-add when_update_pcu parameter to workflows(pr [#315])

### Fixed

- 🐛 ci: add missing semicolon in conditional statement(pr [#313])
- 🐛 ci: correct changelog generation command(pr [#314])

## [0.1.54] - 2025-08-03

### Changed

- 🔧 chore(renovate)-update configuration for semantic commits(pr [#304])
- 🔧 chore(config)-update renovate configuration(pr [#305])
- 👷 ci(circleci)-update Rust version matrix(pr [#306])

## [0.1.53] - 2025-07-10

### Changed

- 👷 ci(circleci)-remove unnecessary pcu update flag(pr [#300])
- 💄 style(Dockerfile)-remove redundant curl flag(pr [#301])
- 🔧 chore(config)-update source URL for CircleCI toolkit(pr [#303])

### Security

- Dependencies: update dependency pcu to v0.4.49(pr [#302])

## [0.1.52] - 2025-07-08

### Changed

- 👷 ci(circleci)-update toolkit version and streamline jobs(pr [#298])
- 🔧 chore(Dockerfile)-update pcu version to 0.4.48(pr [#299])

## [0.1.51] - 2025-07-08

### Changed

- 👷 ci(circleci)-update circleci-toolkit orb version(pr [#296])
- 🔧 chore(Dockerfile)-update PCU_VERSION to 0.4.47(pr [#297])

## [0.1.50] - 2025-07-07

### Security

- Dependencies: update dependency pcu to v0.4.45(pr [#291])
- Dependencies: update dependency wasmtime-cli to v33.0.1(pr [#292])
- Dependencies: update cimg/base docker tag to v2025.07(pr [#293])
- Dependencies: update rust docker tag to v1.88.0(pr [#294])
- Dependencies: update dependency wasmtime-cli to v34(pr [#295])

## [0.1.49] - 2025-06-07

### Security

- Dependencies: update dependency pcu to v0.4.44(pr [#287])
- Dependencies: update dependency nextsv to v0.19.22(pr [#286])
- Dependencies: update rust docker tag to v1.87.0(pr [#288])
- Dependencies: update dependency wasmtime-cli to v33(pr [#290])
- Dependencies: update dependency sonarcloud to v3(pr [#289])

## [0.1.48] - 2025-05-12

### Changed

- 🔧 chore(config)-update renovate schedule(pr [#282])
- 🔧 chore(config)-update renovate schedule(pr [#284])
- 👷 ci(circleci)-fix YAML formatting for matrix parameters(pr [#285])

### Security

- Dependencies: update dependency nextsv to v0.19.21(pr [#281])
- Dependencies: update dependency pcu to v0.4.43(pr [#283])

## [0.1.47] - 2025-05-02

### Changed

- 🔧 chore(Dockerfile)-update pcu version to 0.4.42(pr [#277])
- 🔧 chore(ci)-update CircleCI toolkit orb version(pr [#279])
- 👷 ci(circleci)-update toolkit orb version and add pcu update(pr [#280])

### Security

- Dependencies: update dependency toolkit to v2.10.5(pr [#274])
- Dependencies: update dependency toolkit to v2.10.7(pr [#275])
- Dependencies: update cimg/base docker tag to v2025.05(pr [#276])

## [0.1.46] - 2025-04-29

### Changed

- 👷 ci(circleci)-update toolkit orb and adjust workflow dependencies(pr [#272])
- 👷 ci(circleci)-update workflow configurations for release and deploy(pr [#273])

## [0.1.45] - 2025-04-29

### Changed

- 👷 ci(circleci)-update toolkit version and simplify workflows(pr [#271])

## [0.1.44] - 2025-04-27

### Changed

- 🔧 chore(config)-remove renovate schedule(pr [#266])

### Security

- Dependencies: update dependency nextsv to v0.19.20(pr [#267])
- Dependencies: update dependency pcu to v0.4.41(pr [#268])
- Dependencies: update dependency wasmtime-cli to v32(pr [#269])

## [0.1.43] - 2025-04-22

### Security

- Dependencies: update dependency toolkit to v2.9.1(pr [#265])

## [0.1.42] - 2025-04-15

### Security

- Dependencies: update dependency cargo-release to v0.25.18(pr [#262])
- Dependencies: update dependency nextsv to v0.19.18(pr [#263])
- Dependencies: update dependency pcu to v0.4.39(pr [#264])

## [0.1.41] - 2025-04-08

### Security

- Dependencies: update dependency nextsv to v0.19.17(pr [#258])
- Dependencies: update dependency pcu to v0.4.38(pr [#259])
- Dependencies: update cimg/base docker tag to v2025.04(pr [#260])
- Dependencies: update rust docker tag to v1.86.0(pr [#261])

## [0.1.40] - 2025-04-01

### Security

- Dependencies: update dependency nextsv to v0.19.16(pr [#256])
- Dependencies: update dependency pcu to v0.4.37(pr [#257])

## [0.1.39] - 2025-03-25

### Security

- Dependencies: update dependency toolkit to v2.5.1(pr [#254])
- Dependencies: update dependency nextsv to v0.19.15(pr [#251])
- Dependencies: update dependency pcu to v0.4.36(pr [#252])
- Dependencies: update rust docker tag to v1.85.1(pr [#253])
- Dependencies: update dependency wasmtime-cli to v31(pr [#255])

## [0.1.38] - 2025-03-18

### Security

- Dependencies: update dependency pcu to v0.4.35(pr [#250])
- Dependencies: update dependency nextsv to v0.19.14(pr [#249])

## [0.1.37] - 2025-03-11

### Security

- Dependencies: update dependency nextsv to v0.19.13(pr [#247])
- Dependencies: update dependency pcu to v0.4.34(pr [#248])

## [0.1.36] - 2025-03-07

### Changed

- 👷 ci(circleci)-update Rust version matrix(pr [#246])

### Security

- Dependencies: update dependency cargo-audit to v0.21.2(pr [#240])
- Dependencies: update dependency nextsv to v0.19.12(pr [#241])
- Dependencies: update dependency pcu to v0.4.33(pr [#242])
- Dependencies: update dependency wasmtime-cli to v30.0.2(pr [#243])
- Dependencies: update cimg/base docker tag to v2025.03(pr [#244])
- Dependencies: update dependency toolkit to v2.1.0(pr [#245])

## [0.1.35] - 2025-02-28

### Changed

- 🔧 chore(Dockerfile)-update nextsv version to 0.19.11(pr [#239])

## [0.1.34] - 2025-02-25

### Security

- Dependencies: update dependency toolkit to v2.0.8(pr [#237])
- Dependencies: update dependency pcu to v0.4.32(pr [#238])

## [0.1.33] - 2025-02-25

### Changed

- 🔧 chore(Dockerfile): correct package name for wasm-pack(pr [#232])

### Security

- Dependencies: update dependency pcu to v0.4.30(pr [#231])
- Dependencies: update dependency nextsv to v0.19.9(pr [#230])
- Dependencies: update dependency pcu to v0.4.31(pr [#233])
- Dependencies: update rust docker tag to v1.85.0(pr [#234])
- Dependencies: update dependency wasmtime-cli to v30(pr [#235])
- Dependencies: update dependency nextsv to v0.19.10(pr [#236])

## [0.1.32] - 2025-02-18

### Security

- Dependencies: update dependency cargo-release to v0.25.17(pr [#225])
- Dependencies: update dependency nextsv to v0.19.8(pr [#226])
- Dependencies: update dependency pcu to v0.4.29(pr [#227])
- Dependencies: update rust docker tag to v1.84.1(pr [#228])
- Dependencies: update cimg/base docker tag to v2025.02(pr [#229])

## [0.1.31] - 2025-01-28

### Changed

- chore(config)-migrate renovate config(pr [#220])

### Security

- Dependencies: update dependency nextsv to v0.19.4(pr [#221])
- Dependencies: update dependency pcu to v0.4.26(pr [#222])
- Dependencies: update dependency wasmtime-cli to v28.0.1(pr [#223])
- Dependencies: update dependency wasmtime-cli to v29(pr [#224])

## [0.1.30] - 2025-01-21

### Changed

- ci-update CircleCI config to include when_use_workspace parameter and remove pcu_verbosity(pr [#212])
- ci(circleci)-update toolkit version and improve pipeline workflow(pr [#217])
- ci(circleci)-add release-flag parameter for pipeline execution(pr [#218])
- ci(circleci)-refine check_rebase workflow conditions(pr [#219])

### Security

- Dependencies: update dependency nextsv to v0.19.3(pr [#208])
- Dependencies: update dependency pcu to v0.4.24(pr [#209])
- Dependencies: update rust docker tag to v1.84.0(pr [#210])
- Dependencies: update dependency toolkit to v2(pr [#211])
- Dependencies: update dependency cargo-audit to v0.21.1(pr [#213])
- Dependencies: update dependency cargo-llvm-cov to v0.6.16(pr [#214])
- Dependencies: update dependency pcu to v0.4.25(pr [#215])

## [0.1.29] - 2025-01-07

### Security

- Dependencies: update dependency cargo-release to v0.25.15(pr [#204])
- Dependencies: update dependency nextsv to v0.19.2(pr [#205])
- Dependencies: update dependency pcu to v0.4.23(pr [#206])
- Dependencies: update cimg/base docker tag to v2025(pr [#207])

## [0.1.28] - 2024-12-31

### Security

- Dependencies: update dependency nextsv to v0.19.1(pr [#200])
- Dependencies: update dependency pcu to v0.4.22(pr [#201])
- Dependencies: update dependency toolkit to v1.23.0(pr [#202])
- Dependencies: update dependency wasmtime-cli to v28(pr [#203])

## [0.1.27] - 2024-12-24

### Changed

- ci(circleci)-add job dependencies for make_release in workflows(pr [#190])

### Fixed

- circleci: rename cargo_release parameter to when_cargo_release in config file(pr [#199])

### Security

- Dependencies: update dependency cargo-release to v0.25.14(pr [#191])
- Dependencies: update dependency pcu to v0.4.20(pr [#192])
- Dependencies: update dependency nextsv to v0.18.0(pr [#193])
- Dependencies: update dependency toolkit to v1.20.2(pr [#194])
- Dependencies: update dependency cargo-llvm-cov to v0.6.15(pr [#195])
- Dependencies: update dependency pcu to v0.4.21(pr [#196])
- Dependencies: update dependency nextsv to v0.19.0(pr [#197])
- Dependencies: update dependency toolkit to v1.21.0(pr [#198])

## [0.1.26] - 2024-12-11

### Changed

- refactor(circleci)-rename cargo_release to when_cargo_release in config.yml(pr [#187])
- chore-update NEXTSV_VERSION to 0.17.0 in Dockerfile(pr [#188])
- chore-downgrade circleci-toolkit orb to version 1.19.0(pr [#189])

### Security

- Dependencies: update dependency pcu to v0.4.19(pr [#183])
- Dependencies: update dependency nextsv to v0.16.0(pr [#184])
- Dependencies: update dependency toolkit to v1.20.1(pr [#185])
- Dependencies: update rust docker tag to v1.83.0(pr [#186])

## [0.1.25] - 2024-12-06

### Added

- add wasm-pack installation and environment variable(pr [#182])

### Security

- Dependencies: update cimg/base docker tag to v2024.12(pr [#180])
- Dependencies: update dependency pcu to v0.4.18(pr [#179])
- Dependencies: update dependency nextsv to v0.15.0(pr [#181])

## [0.1.24] - 2024-12-03

### Changed

- chore(Dockerfile)-add new cargo tools for build process(pr [#178])

## [0.1.23] - 2024-11-26

### Security

- Dependencies: update dependency wasmtime-cli to v27(pr [#175])
- Dependencies: update dependency pcu to v0.4.17(pr [#176])
- Dependencies: update dependency nextsv to v0.14.0(pr [#177])

## [0.1.22] - 2024-11-19

### Security

- Dependencies: update dependency cargo-release to v0.25.13(pr [#171])
- Dependencies: update dependency pcu to v0.4.16(pr [#172])
- Dependencies: update dependency nextsv to v0.13.0(pr [#173])

## [0.1.21] - 2024-11-17

### Changed

- chore(Dockerfile)-set default user and work directory for circleci(pr [#174])

## [0.1.20] - 2024-11-17

### Changed

- ci(circleci)-add Rust version 1.81 to test matrix(pr [#170])

## [0.1.19] - 2024-11-10

### Security

- Dependencies: update dependency nextsv to v0.12.0(pr [#168])
- Dependencies: update dependency pcu to v0.4.15(pr [#169])

## [0.1.18] - 2024-11-08

### Added

- add llvm-tools component to rustup installation in Dockerfile(pr [#167])

### Security

- Dependencies: update dependency toolkit to v1.18.0(pr [#165])
- Dependencies: update dependency toolkit to v1.19.0(pr [#166])

## [0.1.17] - 2024-11-07

### Changed

- chore-update CircleCI toolkit orb to version 1.17.0 and remove Docker version specification(pr [#163])
- chore-add cargo-llvm-cov to Dockerfile build process(pr [#164])

## [0.1.16] - 2024-11-07

### Added

- add cargo-llvm-cov to installed tools(pr [#161])

### Security

- Dependencies: update dependency nextsv to v0.11.0(pr [#158])
- Dependencies: update dependency wasmtime-cli to v26.0.1(pr [#159])
- Dependencies: update dependency toolkit to v1.16.0(pr [#160])

## [0.1.15] - 2024-11-02

### Security

- Dependencies: update dependency toolkit to v1.14.0(pr [#149])
- Dependencies: update dependency nextsv to v0.9.1(pr [#150])
- Dependencies: update dependency cargo-audit to v0.21.0(pr [#151])
- Dependencies: update dependency nextsv to v0.9.2(pr [#152])
- Dependencies: update dependency toolkit to v1.15.0(pr [#154])
- Dependencies: update cimg/base docker tag to v2024.11(pr [#155])
- Dependencies: update dependency pcu to v0.4.14(pr [#156])
- Dependencies: update dependency nextsv to v0.10.0(pr [#157])

## [0.1.14] - 2024-10-26

### Security

- Dependencies: update dependency wasmtime-cli to v26(pr [#147])
- Dependencies: update dependency pcu to v0.4.13(pr [#148])

## [0.1.13] - 2024-10-19

### Security

- Dependencies: update rust docker tag to v1.82.0(pr [#144])
- Dependencies: update dependency pcu to v0.4.12(pr [#146])
- Dependencies: update dependency nextsv to v0.8.22(pr [#145])

## [0.1.12] - 2024-10-12

### Security

- Dependencies: update dependency nextsv to v0.8.20(pr [#138])
- Dependencies: update dependency pcu to v0.4.10(pr [#139])
- Dependencies: update dependency cargo-release to v0.25.12(pr [#140])
- Dependencies: update dependency wasmtime-cli to v25.0.2(pr [#141])
- Dependencies: update dependency nextsv to v0.8.21(pr [#142])
- Dependencies: update dependency pcu to v0.4.11(pr [#143])

## [0.1.11] - 2024-10-05

### Security

- Dependencies: update dependency nextsv to v0.8.19(pr [#135])
- Dependencies: update dependency pcu to v0.4.9(pr [#136])
- Dependencies: update cimg/base docker tag to v2024.10(pr [#137])

## [0.1.10] - 2024-09-25

### Added

- update renovate regex manager to handle additional Dockerfile and Containerfile patterns(pr [#125])
- update renovate.json to enable jerus-org/circleci-toolkit with source URL(pr [#134])

### Changed

- chore(Dockerfile)-update renovate configuration to include versioning for cargo dependencies(pr [#122])
- ci(circleci)-update toolkit orb version and add security context(pr [#124])
- chore-update VSCode settings and simplify renovate custom managers(pr [#127])
- chore-update versioning scheme for pcu package in Dockerfile(pr [#128])
- chore-update versioning strategy for dependencies in Dockerfile(pr [#130])

### Fixed

- correct regex pattern in renovate.json for matching version strings(pr [#123])

### Security

- Dependencies: update dependency pcu to v0.4.8(pr [#129])
- Dependencies: update dependency cargo-release to v0.25.11(pr [#131])
- Dependencies: update dependency nextsv to v0.8.18(pr [#132])
- Dependencies: update dependency wasmtime-cli to v25.0.1(pr [#133])

## [0.1.9] - 2024-09-22

### Changed

- chore(Dockerfile)-add unzip to base image and remove redundant packages from final stage(pr [#121])

## [0.1.8] - 2024-09-21

### Security

- Dependencies: update dependency wasmtime-cli to v25(pr [#120])

## [0.1.7] - 2024-09-13

### Added

- add support for publishing Rust WASI environment(pr [#116])
- add support for multiple Rust toolchains and WASI target(pr [#118])

### Changed

- ci-add label_option to CircleCI config and rangeStrategy to Renovate config(pr [#112])
- chore(circleci)-update Docker image to default in config(pr [#113])
- ci(circleci)-update toolkit orb to v1.6.0 and modify workflows(pr [#114])
- chore-update changelog for version 0.1.6(pr [#115])
- chore(ci)-remove unsupported Rust version from CircleCI config(pr [#119])

### Fixed

- Dockerfile: add wasm32-wasip1 target to rustup(pr [#117])

## [0.1.6] - 2024-09-07

### Added

- add environment variables for cargo tools versions and update renovate config(pr [#108])

### Changed

- chore(Dockerfile)-update renovate config to include depName for cargo dependencies(pr [#109])
- chore-update datasource from cargo to crate in Dockerfile(pr [#110])
- style-remove trailing spaces in Dockerfile(pr [#111])

### Security

- Dependencies: update cimg/base docker tag to v2024.09(pr [#106])
- Dependencies: update rust docker tag to v1.81.0(pr [#107])

## [0.1.5] - 2024-08-31

### Added

- add support for rustc version 1.79(pr [#104])

### Changed

- chore-update versions of cargo-audit, nextsv, and pcu in cargo binstall commands(pr [#102])
- ci-add version 1.78 to workflows(pr [#103])
- chore-update CircleCI toolkit orb and pcu version in Dockerfile(pr [#105])

## [0.1.4] - 2024-08-17

### Changed

- ci-upgrade toolkit version from 0.27.0 to 1.0.0(pr [#100])
- chore-update nextsv and pcu versions in cargo binstall command(pr [#101])

## [0.1.3] - 2024-08-10

### Security

- Dependencies: update cimg/base docker tag to v2024.08(pr [#98])
- Dependencies: update rust docker tag to v1.80.1(pr [#99])

## [0.1.2] - 2024-08-02

### Added

- add version 1.70 to workflows(pr [#90])

### Changed

- docs-update version from Unreleased to 0.1.1 and update release link(pr [#89])
- chore-update versions of cargo-release, nextsv, and pcu in Dockerfile(pr [#91])
- ci-remove make_release job and replace it with toolkit/make_release in workflows(pr [#93])
- ci-add cargo_release parameter with false value(pr [#94])
- ci-update to toolkit 0.25.0 and enable tag_log in release workflow(pr [#95])
- chore-add pcu_verbosity and pcu_update parameters to workflows(pr [#96])
- ci-update toolkit version from 0.25.0 to 0.27.0 and set pcu_update_changelog to true(pr [#97])

### Security

- Dependencies: update rust docker tag to v1.80.0(pr [#92])

## [0.1.1] - 2024-07-20

### Added

- make release to increment version number and update change log(pr [#78])

### Changed

- docs-update unreleased version to 0.10 with release date 2024-7-17(pr [#76])
- ci-add back in publish workflow(pr [#77])
- ci-add pcu_verbosity parameter and update pcu release command(pr [#84])
- ci-replace tree with ls(pr [#85])
- ci-add step to check GitHub CLI authentication status(pr [#86])
- ci-add commands to set git protocol and authenticate with GitHub token(pr [#87])
- chore-comment out GitHub token authentication lines(pr [#88])

### Fixed

- remove sudo from commands in .circleci/config.yml(pr [#79])
- remove sudo from wget command in CircleCI config(pr [#80])
- change changelog.md to uppercase CHANGELOG.md in gh release command(pr [#81])
- changelog to CHANGELOG and better debugging(pr [#82])
- correct pipeline to pipefail in set command(pr [#83])

## [0.1.0] - 2024-07-17

### Added

- ✨ Build docker container for my CI
- ✨ Build docker container
- Test script
- Test builds and testing
- Add test target that includes the test script
- add pcu tool to ci container(pr [#56](https://github.com/jerus-org/ci-container/pull/56))
- add curl package to the list of installed packages for final container(pr [#64](https://github.com/jerus-org/ci-container/pull/64))
- add jq package to the list of installed packages in the Dockerfile(pr [#65](https://github.com/jerus-org/ci-container/pull/65))
- add rust version 1.76(pr [#66](https://github.com/jerus-org/ci-container/pull/66))
- add new base stage with rust:1.79.0-slim(pr [#68](https://github.com/jerus-org/ci-container/pull/68))
- add cargo-audit to the build(pr [#74](https://github.com/jerus-org/ci-container/pull/74))

### Changed

- Update README to describe files and usage
- Add .gitignore
- Delete build.sh as adopting Makefile
- Add Makefile for building, publishing and debugging
- Add renovate.json
- Update cimg/rust docker tag to v1.63
- Default init for git cliff
- Initial change log
- Change MIN_RUST to MIN_RUST_VERSION
- fix(pr [#61](https://github.com/jerus-org/ci-container/pull/61))
- chore-Use un-published version of pcu(pr [#63](https://github.com/jerus-org/ci-container/pull/63))
- fix remove rust-min-version parameter and change docker build tag to base(pr [#69](https://github.com/jerus-org/ci-container/pull/69))
- ci-fix docker argument and docker push for missing TAG(pr [#70](https://github.com/jerus-org/ci-container/pull/70))
- style-break curl command into multiple lines for better readability(pr [#71](https://github.com/jerus-org/ci-container/pull/71))
- ci-add Rust version 1.67 to the testing matrix(pr [#72](https://github.com/jerus-org/ci-container/pull/72))
- ci-add Rust version 1.33 to the testing workflow(pr [#73](https://github.com/jerus-org/ci-container/pull/73))

### Fixed

- It is not required for test container run
- update pcu cargo package version to 0.1.5(pr [#59](https://github.com/jerus-org/ci-container/pull/59))

### Security

- Security: update pcu cargo package version to 0.1.6(pr [#60](https://github.com/jerus-org/ci-container/pull/60))
- Security: update pcu cargo package version to 0.1.8(pr [#62](https://github.com/jerus-org/ci-container/pull/62))
- Dependencies: update cimg/base docker tag to v2024.07(pr [#67](https://github.com/jerus-org/ci-container/pull/67))

[#76]: https://github.com/jerus-org/ci-container/pull/76
[#77]: https://github.com/jerus-org/ci-container/pull/77
[#78]: https://github.com/jerus-org/ci-container/pull/78
[#79]: https://github.com/jerus-org/ci-container/pull/79
[#80]: https://github.com/jerus-org/ci-container/pull/80
[#81]: https://github.com/jerus-org/ci-container/pull/81
[#82]: https://github.com/jerus-org/ci-container/pull/82
[#83]: https://github.com/jerus-org/ci-container/pull/83
[#84]: https://github.com/jerus-org/ci-container/pull/84
[#85]: https://github.com/jerus-org/ci-container/pull/85
[#86]: https://github.com/jerus-org/ci-container/pull/86
[#87]: https://github.com/jerus-org/ci-container/pull/87
[#88]: https://github.com/jerus-org/ci-container/pull/88
[#89]: https://github.com/jerus-org/ci-container/pull/89
[#90]: https://github.com/jerus-org/ci-container/pull/90
[#91]: https://github.com/jerus-org/ci-container/pull/91
[#92]: https://github.com/jerus-org/ci-container/pull/92
[#93]: https://github.com/jerus-org/ci-container/pull/93
[#94]: https://github.com/jerus-org/ci-container/pull/94
[#95]: https://github.com/jerus-org/ci-container/pull/95
[#96]: https://github.com/jerus-org/ci-container/pull/96
[#97]: https://github.com/jerus-org/ci-container/pull/97
[#98]: https://github.com/jerus-org/ci-container/pull/98
[#99]: https://github.com/jerus-org/ci-container/pull/99
[#100]: https://github.com/jerus-org/ci-container/pull/100
[#101]: https://github.com/jerus-org/ci-container/pull/101
[#102]: https://github.com/jerus-org/ci-container/pull/102
[#103]: https://github.com/jerus-org/ci-container/pull/103
[#104]: https://github.com/jerus-org/ci-container/pull/104
[#105]: https://github.com/jerus-org/ci-container/pull/105
[#106]: https://github.com/jerus-org/ci-container/pull/106
[#107]: https://github.com/jerus-org/ci-container/pull/107
[#108]: https://github.com/jerus-org/ci-container/pull/108
[#109]: https://github.com/jerus-org/ci-container/pull/109
[#110]: https://github.com/jerus-org/ci-container/pull/110
[#111]: https://github.com/jerus-org/ci-container/pull/111
[#112]: https://github.com/jerus-org/ci-container/pull/112
[#113]: https://github.com/jerus-org/ci-container/pull/113
[#114]: https://github.com/jerus-org/ci-container/pull/114
[#115]: https://github.com/jerus-org/ci-container/pull/115
[#116]: https://github.com/jerus-org/ci-container/pull/116
[#117]: https://github.com/jerus-org/ci-container/pull/117
[#118]: https://github.com/jerus-org/ci-container/pull/118
[#119]: https://github.com/jerus-org/ci-container/pull/119
[#120]: https://github.com/jerus-org/ci-container/pull/120
[#121]: https://github.com/jerus-org/ci-container/pull/121
[#122]: https://github.com/jerus-org/ci-container/pull/122
[#123]: https://github.com/jerus-org/ci-container/pull/123
[#124]: https://github.com/jerus-org/ci-container/pull/124
[#125]: https://github.com/jerus-org/ci-container/pull/125
[#127]: https://github.com/jerus-org/ci-container/pull/127
[#128]: https://github.com/jerus-org/ci-container/pull/128
[#130]: https://github.com/jerus-org/ci-container/pull/130
[#129]: https://github.com/jerus-org/ci-container/pull/129
[#131]: https://github.com/jerus-org/ci-container/pull/131
[#132]: https://github.com/jerus-org/ci-container/pull/132
[#133]: https://github.com/jerus-org/ci-container/pull/133
[#134]: https://github.com/jerus-org/ci-container/pull/134
[#135]: https://github.com/jerus-org/ci-container/pull/135
[#136]: https://github.com/jerus-org/ci-container/pull/136
[#137]: https://github.com/jerus-org/ci-container/pull/137
[#138]: https://github.com/jerus-org/ci-container/pull/138
[#139]: https://github.com/jerus-org/ci-container/pull/139
[#140]: https://github.com/jerus-org/ci-container/pull/140
[#141]: https://github.com/jerus-org/ci-container/pull/141
[#142]: https://github.com/jerus-org/ci-container/pull/142
[#143]: https://github.com/jerus-org/ci-container/pull/143
[#144]: https://github.com/jerus-org/ci-container/pull/144
[#146]: https://github.com/jerus-org/ci-container/pull/146
[#145]: https://github.com/jerus-org/ci-container/pull/145
[#147]: https://github.com/jerus-org/ci-container/pull/147
[#148]: https://github.com/jerus-org/ci-container/pull/148
[#149]: https://github.com/jerus-org/ci-container/pull/149
[#150]: https://github.com/jerus-org/ci-container/pull/150
[#151]: https://github.com/jerus-org/ci-container/pull/151
[#152]: https://github.com/jerus-org/ci-container/pull/152
[#154]: https://github.com/jerus-org/ci-container/pull/154
[#155]: https://github.com/jerus-org/ci-container/pull/155
[#156]: https://github.com/jerus-org/ci-container/pull/156
[#157]: https://github.com/jerus-org/ci-container/pull/157
[#158]: https://github.com/jerus-org/ci-container/pull/158
[#159]: https://github.com/jerus-org/ci-container/pull/159
[#161]: https://github.com/jerus-org/ci-container/pull/161
[#160]: https://github.com/jerus-org/ci-container/pull/160
[#163]: https://github.com/jerus-org/ci-container/pull/163
[#164]: https://github.com/jerus-org/ci-container/pull/164
[#165]: https://github.com/jerus-org/ci-container/pull/165
[#167]: https://github.com/jerus-org/ci-container/pull/167
[#166]: https://github.com/jerus-org/ci-container/pull/166
[#168]: https://github.com/jerus-org/ci-container/pull/168
[#169]: https://github.com/jerus-org/ci-container/pull/169
[#170]: https://github.com/jerus-org/ci-container/pull/170
[#174]: https://github.com/jerus-org/ci-container/pull/174
[#171]: https://github.com/jerus-org/ci-container/pull/171
[#172]: https://github.com/jerus-org/ci-container/pull/172
[#173]: https://github.com/jerus-org/ci-container/pull/173
[#175]: https://github.com/jerus-org/ci-container/pull/175
[#176]: https://github.com/jerus-org/ci-container/pull/176
[#177]: https://github.com/jerus-org/ci-container/pull/177
[#178]: https://github.com/jerus-org/ci-container/pull/178
[#180]: https://github.com/jerus-org/ci-container/pull/180
[#179]: https://github.com/jerus-org/ci-container/pull/179
[#181]: https://github.com/jerus-org/ci-container/pull/181
[#182]: https://github.com/jerus-org/ci-container/pull/182
[#183]: https://github.com/jerus-org/ci-container/pull/183
[#184]: https://github.com/jerus-org/ci-container/pull/184
[#185]: https://github.com/jerus-org/ci-container/pull/185
[#186]: https://github.com/jerus-org/ci-container/pull/186
[#187]: https://github.com/jerus-org/ci-container/pull/187
[#188]: https://github.com/jerus-org/ci-container/pull/188
[#189]: https://github.com/jerus-org/ci-container/pull/189
[#190]: https://github.com/jerus-org/ci-container/pull/190
[#191]: https://github.com/jerus-org/ci-container/pull/191
[#192]: https://github.com/jerus-org/ci-container/pull/192
[#193]: https://github.com/jerus-org/ci-container/pull/193
[#194]: https://github.com/jerus-org/ci-container/pull/194
[#195]: https://github.com/jerus-org/ci-container/pull/195
[#196]: https://github.com/jerus-org/ci-container/pull/196
[#197]: https://github.com/jerus-org/ci-container/pull/197
[#198]: https://github.com/jerus-org/ci-container/pull/198
[#199]: https://github.com/jerus-org/ci-container/pull/199
[#200]: https://github.com/jerus-org/ci-container/pull/200
[#201]: https://github.com/jerus-org/ci-container/pull/201
[#202]: https://github.com/jerus-org/ci-container/pull/202
[#203]: https://github.com/jerus-org/ci-container/pull/203
[#204]: https://github.com/jerus-org/ci-container/pull/204
[#205]: https://github.com/jerus-org/ci-container/pull/205
[#206]: https://github.com/jerus-org/ci-container/pull/206
[#207]: https://github.com/jerus-org/ci-container/pull/207
[#208]: https://github.com/jerus-org/ci-container/pull/208
[#209]: https://github.com/jerus-org/ci-container/pull/209
[#210]: https://github.com/jerus-org/ci-container/pull/210
[#211]: https://github.com/jerus-org/ci-container/pull/211
[#212]: https://github.com/jerus-org/ci-container/pull/212
[#213]: https://github.com/jerus-org/ci-container/pull/213
[#214]: https://github.com/jerus-org/ci-container/pull/214
[#215]: https://github.com/jerus-org/ci-container/pull/215
[#217]: https://github.com/jerus-org/ci-container/pull/217
[#218]: https://github.com/jerus-org/ci-container/pull/218
[#219]: https://github.com/jerus-org/ci-container/pull/219
[#220]: https://github.com/jerus-org/ci-container/pull/220
[#221]: https://github.com/jerus-org/ci-container/pull/221
[#222]: https://github.com/jerus-org/ci-container/pull/222
[#223]: https://github.com/jerus-org/ci-container/pull/223
[#224]: https://github.com/jerus-org/ci-container/pull/224
[#225]: https://github.com/jerus-org/ci-container/pull/225
[#226]: https://github.com/jerus-org/ci-container/pull/226
[#227]: https://github.com/jerus-org/ci-container/pull/227
[#228]: https://github.com/jerus-org/ci-container/pull/228
[#229]: https://github.com/jerus-org/ci-container/pull/229
[#231]: https://github.com/jerus-org/ci-container/pull/231
[#230]: https://github.com/jerus-org/ci-container/pull/230
[#232]: https://github.com/jerus-org/ci-container/pull/232
[#233]: https://github.com/jerus-org/ci-container/pull/233
[#234]: https://github.com/jerus-org/ci-container/pull/234
[#235]: https://github.com/jerus-org/ci-container/pull/235
[#236]: https://github.com/jerus-org/ci-container/pull/236
[#237]: https://github.com/jerus-org/ci-container/pull/237
[#238]: https://github.com/jerus-org/ci-container/pull/238
[#239]: https://github.com/jerus-org/ci-container/pull/239
[#240]: https://github.com/jerus-org/ci-container/pull/240
[#241]: https://github.com/jerus-org/ci-container/pull/241
[#242]: https://github.com/jerus-org/ci-container/pull/242
[#243]: https://github.com/jerus-org/ci-container/pull/243
[#244]: https://github.com/jerus-org/ci-container/pull/244
[#245]: https://github.com/jerus-org/ci-container/pull/245
[#246]: https://github.com/jerus-org/ci-container/pull/246
[#247]: https://github.com/jerus-org/ci-container/pull/247
[#248]: https://github.com/jerus-org/ci-container/pull/248
[#250]: https://github.com/jerus-org/ci-container/pull/250
[#249]: https://github.com/jerus-org/ci-container/pull/249
[#254]: https://github.com/jerus-org/ci-container/pull/254
[#251]: https://github.com/jerus-org/ci-container/pull/251
[#252]: https://github.com/jerus-org/ci-container/pull/252
[#253]: https://github.com/jerus-org/ci-container/pull/253
[#255]: https://github.com/jerus-org/ci-container/pull/255
[#256]: https://github.com/jerus-org/ci-container/pull/256
[#257]: https://github.com/jerus-org/ci-container/pull/257
[#258]: https://github.com/jerus-org/ci-container/pull/258
[#259]: https://github.com/jerus-org/ci-container/pull/259
[#260]: https://github.com/jerus-org/ci-container/pull/260
[#261]: https://github.com/jerus-org/ci-container/pull/261
[#262]: https://github.com/jerus-org/ci-container/pull/262
[#263]: https://github.com/jerus-org/ci-container/pull/263
[#264]: https://github.com/jerus-org/ci-container/pull/264
[#265]: https://github.com/jerus-org/ci-container/pull/265
[#266]: https://github.com/jerus-org/ci-container/pull/266
[#267]: https://github.com/jerus-org/ci-container/pull/267
[#268]: https://github.com/jerus-org/ci-container/pull/268
[#269]: https://github.com/jerus-org/ci-container/pull/269
[#271]: https://github.com/jerus-org/ci-container/pull/271
[#272]: https://github.com/jerus-org/ci-container/pull/272
[#273]: https://github.com/jerus-org/ci-container/pull/273
[#274]: https://github.com/jerus-org/ci-container/pull/274
[#275]: https://github.com/jerus-org/ci-container/pull/275
[#276]: https://github.com/jerus-org/ci-container/pull/276
[#277]: https://github.com/jerus-org/ci-container/pull/277
[#279]: https://github.com/jerus-org/ci-container/pull/279
[#280]: https://github.com/jerus-org/ci-container/pull/280
[#281]: https://github.com/jerus-org/ci-container/pull/281
[#282]: https://github.com/jerus-org/ci-container/pull/282
[#283]: https://github.com/jerus-org/ci-container/pull/283
[#284]: https://github.com/jerus-org/ci-container/pull/284
[#285]: https://github.com/jerus-org/ci-container/pull/285
[#287]: https://github.com/jerus-org/ci-container/pull/287
[#286]: https://github.com/jerus-org/ci-container/pull/286
[#288]: https://github.com/jerus-org/ci-container/pull/288
[#290]: https://github.com/jerus-org/ci-container/pull/290
[#289]: https://github.com/jerus-org/ci-container/pull/289
[#291]: https://github.com/jerus-org/ci-container/pull/291
[#292]: https://github.com/jerus-org/ci-container/pull/292
[#293]: https://github.com/jerus-org/ci-container/pull/293
[#294]: https://github.com/jerus-org/ci-container/pull/294
[#295]: https://github.com/jerus-org/ci-container/pull/295
[#296]: https://github.com/jerus-org/ci-container/pull/296
[#297]: https://github.com/jerus-org/ci-container/pull/297
[#298]: https://github.com/jerus-org/ci-container/pull/298
[#299]: https://github.com/jerus-org/ci-container/pull/299
[#300]: https://github.com/jerus-org/ci-container/pull/300
[#301]: https://github.com/jerus-org/ci-container/pull/301
[#303]: https://github.com/jerus-org/ci-container/pull/303
[#302]: https://github.com/jerus-org/ci-container/pull/302
[#304]: https://github.com/jerus-org/ci-container/pull/304
[#305]: https://github.com/jerus-org/ci-container/pull/305
[#306]: https://github.com/jerus-org/ci-container/pull/306
[#307]: https://github.com/jerus-org/ci-container/pull/307
[#308]: https://github.com/jerus-org/ci-container/pull/308
[#309]: https://github.com/jerus-org/ci-container/pull/309
[#310]: https://github.com/jerus-org/ci-container/pull/310
[#311]: https://github.com/jerus-org/ci-container/pull/311
[#312]: https://github.com/jerus-org/ci-container/pull/312
[#313]: https://github.com/jerus-org/ci-container/pull/313
[#314]: https://github.com/jerus-org/ci-container/pull/314
[#315]: https://github.com/jerus-org/ci-container/pull/315
[#316]: https://github.com/jerus-org/ci-container/pull/316
[#317]: https://github.com/jerus-org/ci-container/pull/317
[#318]: https://github.com/jerus-org/ci-container/pull/318
[#319]: https://github.com/jerus-org/ci-container/pull/319
[#320]: https://github.com/jerus-org/ci-container/pull/320
[#321]: https://github.com/jerus-org/ci-container/pull/321
[#322]: https://github.com/jerus-org/ci-container/pull/322
[#323]: https://github.com/jerus-org/ci-container/pull/323
[#324]: https://github.com/jerus-org/ci-container/pull/324
[#325]: https://github.com/jerus-org/ci-container/pull/325
[#326]: https://github.com/jerus-org/ci-container/pull/326
[#328]: https://github.com/jerus-org/ci-container/pull/328
[#329]: https://github.com/jerus-org/ci-container/pull/329
[#330]: https://github.com/jerus-org/ci-container/pull/330
[#331]: https://github.com/jerus-org/ci-container/pull/331
[#332]: https://github.com/jerus-org/ci-container/pull/332
[#333]: https://github.com/jerus-org/ci-container/pull/333
[#337]: https://github.com/jerus-org/ci-container/pull/337
[#335]: https://github.com/jerus-org/ci-container/pull/335
[#336]: https://github.com/jerus-org/ci-container/pull/336
[#338]: https://github.com/jerus-org/ci-container/pull/338
[#339]: https://github.com/jerus-org/ci-container/pull/339
[#340]: https://github.com/jerus-org/ci-container/pull/340
[#341]: https://github.com/jerus-org/ci-container/pull/341
[#342]: https://github.com/jerus-org/ci-container/pull/342
[#344]: https://github.com/jerus-org/ci-container/pull/344
[#345]: https://github.com/jerus-org/ci-container/pull/345
[#346]: https://github.com/jerus-org/ci-container/pull/346
[#350]: https://github.com/jerus-org/ci-container/pull/350
[#352]: https://github.com/jerus-org/ci-container/pull/352
[#354]: https://github.com/jerus-org/ci-container/pull/354
[#355]: https://github.com/jerus-org/ci-container/pull/355
[#356]: https://github.com/jerus-org/ci-container/pull/356
[#351]: https://github.com/jerus-org/ci-container/pull/351
[#357]: https://github.com/jerus-org/ci-container/pull/357
[#358]: https://github.com/jerus-org/ci-container/pull/358
[#359]: https://github.com/jerus-org/ci-container/pull/359
[#360]: https://github.com/jerus-org/ci-container/pull/360
[#361]: https://github.com/jerus-org/ci-container/pull/361
[#362]: https://github.com/jerus-org/ci-container/pull/362
[#363]: https://github.com/jerus-org/ci-container/pull/363
[#364]: https://github.com/jerus-org/ci-container/pull/364
[#365]: https://github.com/jerus-org/ci-container/pull/365
[#366]: https://github.com/jerus-org/ci-container/pull/366
[#367]: https://github.com/jerus-org/ci-container/pull/367
[#368]: https://github.com/jerus-org/ci-container/pull/368
[#369]: https://github.com/jerus-org/ci-container/pull/369
[#370]: https://github.com/jerus-org/ci-container/pull/370
[#371]: https://github.com/jerus-org/ci-container/pull/371
[#372]: https://github.com/jerus-org/ci-container/pull/372
[#373]: https://github.com/jerus-org/ci-container/pull/373
[#374]: https://github.com/jerus-org/ci-container/pull/374
[#375]: https://github.com/jerus-org/ci-container/pull/375
[#379]: https://github.com/jerus-org/ci-container/pull/379
[#376]: https://github.com/jerus-org/ci-container/pull/376
[#377]: https://github.com/jerus-org/ci-container/pull/377
[#378]: https://github.com/jerus-org/ci-container/pull/378
[#380]: https://github.com/jerus-org/ci-container/pull/380
[#381]: https://github.com/jerus-org/ci-container/pull/381
[#387]: https://github.com/jerus-org/ci-container/pull/387
[#382]: https://github.com/jerus-org/ci-container/pull/382
[#385]: https://github.com/jerus-org/ci-container/pull/385
[#384]: https://github.com/jerus-org/ci-container/pull/384
[#386]: https://github.com/jerus-org/ci-container/pull/386
[#388]: https://github.com/jerus-org/ci-container/pull/388
[#389]: https://github.com/jerus-org/ci-container/pull/389
[#390]: https://github.com/jerus-org/ci-container/pull/390
[#391]: https://github.com/jerus-org/ci-container/pull/391
[#392]: https://github.com/jerus-org/ci-container/pull/392
[#393]: https://github.com/jerus-org/ci-container/pull/393
[#394]: https://github.com/jerus-org/ci-container/pull/394
[#396]: https://github.com/jerus-org/ci-container/pull/396
[#397]: https://github.com/jerus-org/ci-container/pull/397
[#398]: https://github.com/jerus-org/ci-container/pull/398
[#399]: https://github.com/jerus-org/ci-container/pull/399
[#400]: https://github.com/jerus-org/ci-container/pull/400
[#401]: https://github.com/jerus-org/ci-container/pull/401
[#402]: https://github.com/jerus-org/ci-container/pull/402
[#403]: https://github.com/jerus-org/ci-container/pull/403
[#408]: https://github.com/jerus-org/ci-container/pull/408
[#404]: https://github.com/jerus-org/ci-container/pull/404
[#405]: https://github.com/jerus-org/ci-container/pull/405
[#409]: https://github.com/jerus-org/ci-container/pull/409
[#406]: https://github.com/jerus-org/ci-container/pull/406
[#407]: https://github.com/jerus-org/ci-container/pull/407
[#410]: https://github.com/jerus-org/ci-container/pull/410
[#415]: https://github.com/jerus-org/ci-container/pull/415
[#411]: https://github.com/jerus-org/ci-container/pull/411
[#412]: https://github.com/jerus-org/ci-container/pull/412
[#413]: https://github.com/jerus-org/ci-container/pull/413
[#418]: https://github.com/jerus-org/ci-container/pull/418
[#417]: https://github.com/jerus-org/ci-container/pull/417
[#419]: https://github.com/jerus-org/ci-container/pull/419
[#420]: https://github.com/jerus-org/ci-container/pull/420
[#421]: https://github.com/jerus-org/ci-container/pull/421
[#422]: https://github.com/jerus-org/ci-container/pull/422
[#423]: https://github.com/jerus-org/ci-container/pull/423
[#424]: https://github.com/jerus-org/ci-container/pull/424
[#427]: https://github.com/jerus-org/ci-container/pull/427
[#426]: https://github.com/jerus-org/ci-container/pull/426
[#428]: https://github.com/jerus-org/ci-container/pull/428
[#429]: https://github.com/jerus-org/ci-container/pull/429
[#430]: https://github.com/jerus-org/ci-container/pull/430
[#431]: https://github.com/jerus-org/ci-container/pull/431
[#432]: https://github.com/jerus-org/ci-container/pull/432
[#433]: https://github.com/jerus-org/ci-container/pull/433
[#434]: https://github.com/jerus-org/ci-container/pull/434
[#435]: https://github.com/jerus-org/ci-container/pull/435
[#436]: https://github.com/jerus-org/ci-container/pull/436
[#437]: https://github.com/jerus-org/ci-container/pull/437
[#440]: https://github.com/jerus-org/ci-container/pull/440
[#442]: https://github.com/jerus-org/ci-container/pull/442
[#443]: https://github.com/jerus-org/ci-container/pull/443
[#444]: https://github.com/jerus-org/ci-container/pull/444
[#445]: https://github.com/jerus-org/ci-container/pull/445
[#446]: https://github.com/jerus-org/ci-container/pull/446
[#447]: https://github.com/jerus-org/ci-container/pull/447
[#448]: https://github.com/jerus-org/ci-container/pull/448
[#449]: https://github.com/jerus-org/ci-container/pull/449
[#450]: https://github.com/jerus-org/ci-container/pull/450
[#451]: https://github.com/jerus-org/ci-container/pull/451
[#452]: https://github.com/jerus-org/ci-container/pull/452
[#454]: https://github.com/jerus-org/ci-container/pull/454
[#453]: https://github.com/jerus-org/ci-container/pull/453
[#455]: https://github.com/jerus-org/ci-container/pull/455
[#456]: https://github.com/jerus-org/ci-container/pull/456
[#457]: https://github.com/jerus-org/ci-container/pull/457
[#458]: https://github.com/jerus-org/ci-container/pull/458
[#459]: https://github.com/jerus-org/ci-container/pull/459
[#460]: https://github.com/jerus-org/ci-container/pull/460
[#462]: https://github.com/jerus-org/ci-container/pull/462
[#463]: https://github.com/jerus-org/ci-container/pull/463
[#464]: https://github.com/jerus-org/ci-container/pull/464
[#465]: https://github.com/jerus-org/ci-container/pull/465
[#469]: https://github.com/jerus-org/ci-container/pull/469
[#470]: https://github.com/jerus-org/ci-container/pull/470
[#466]: https://github.com/jerus-org/ci-container/pull/466
[#467]: https://github.com/jerus-org/ci-container/pull/467
[#468]: https://github.com/jerus-org/ci-container/pull/468
[#471]: https://github.com/jerus-org/ci-container/pull/471
[#472]: https://github.com/jerus-org/ci-container/pull/472
[#473]: https://github.com/jerus-org/ci-container/pull/473
[#474]: https://github.com/jerus-org/ci-container/pull/474
[#475]: https://github.com/jerus-org/ci-container/pull/475
[#476]: https://github.com/jerus-org/ci-container/pull/476
[#478]: https://github.com/jerus-org/ci-container/pull/478
[#480]: https://github.com/jerus-org/ci-container/pull/480
[#482]: https://github.com/jerus-org/ci-container/pull/482
[#489]: https://github.com/jerus-org/ci-container/pull/489
[#485]: https://github.com/jerus-org/ci-container/pull/485
[#486]: https://github.com/jerus-org/ci-container/pull/486
[#487]: https://github.com/jerus-org/ci-container/pull/487
[#488]: https://github.com/jerus-org/ci-container/pull/488
[#491]: https://github.com/jerus-org/ci-container/pull/491
[#492]: https://github.com/jerus-org/ci-container/pull/492
[#493]: https://github.com/jerus-org/ci-container/pull/493
[#494]: https://github.com/jerus-org/ci-container/pull/494
[#495]: https://github.com/jerus-org/ci-container/pull/495
[#496]: https://github.com/jerus-org/ci-container/pull/496
[#497]: https://github.com/jerus-org/ci-container/pull/497
[#498]: https://github.com/jerus-org/ci-container/pull/498
[#500]: https://github.com/jerus-org/ci-container/pull/500
[#501]: https://github.com/jerus-org/ci-container/pull/501
[#502]: https://github.com/jerus-org/ci-container/pull/502
[#503]: https://github.com/jerus-org/ci-container/pull/503
[#504]: https://github.com/jerus-org/ci-container/pull/504
[#508]: https://github.com/jerus-org/ci-container/pull/508
[#505]: https://github.com/jerus-org/ci-container/pull/505
[#506]: https://github.com/jerus-org/ci-container/pull/506
[#507]: https://github.com/jerus-org/ci-container/pull/507
[#509]: https://github.com/jerus-org/ci-container/pull/509
[#510]: https://github.com/jerus-org/ci-container/pull/510
[#511]: https://github.com/jerus-org/ci-container/pull/511
[#512]: https://github.com/jerus-org/ci-container/pull/512
[#513]: https://github.com/jerus-org/ci-container/pull/513
[#515]: https://github.com/jerus-org/ci-container/pull/515
[#516]: https://github.com/jerus-org/ci-container/pull/516
[#517]: https://github.com/jerus-org/ci-container/pull/517
[#518]: https://github.com/jerus-org/ci-container/pull/518
[#519]: https://github.com/jerus-org/ci-container/pull/519
[#520]: https://github.com/jerus-org/ci-container/pull/520
[#514]: https://github.com/jerus-org/ci-container/pull/514
[#525]: https://github.com/jerus-org/ci-container/pull/525
[#521]: https://github.com/jerus-org/ci-container/pull/521
[#522]: https://github.com/jerus-org/ci-container/pull/522
[#523]: https://github.com/jerus-org/ci-container/pull/523
[#524]: https://github.com/jerus-org/ci-container/pull/524
[#527]: https://github.com/jerus-org/ci-container/pull/527
[#528]: https://github.com/jerus-org/ci-container/pull/528
[#529]: https://github.com/jerus-org/ci-container/pull/529
[#532]: https://github.com/jerus-org/ci-container/pull/532
[#534]: https://github.com/jerus-org/ci-container/pull/534
[#530]: https://github.com/jerus-org/ci-container/pull/530
[#531]: https://github.com/jerus-org/ci-container/pull/531
[#533]: https://github.com/jerus-org/ci-container/pull/533
[#535]: https://github.com/jerus-org/ci-container/pull/535
[#536]: https://github.com/jerus-org/ci-container/pull/536
[#537]: https://github.com/jerus-org/ci-container/pull/537
[#538]: https://github.com/jerus-org/ci-container/pull/538
[#541]: https://github.com/jerus-org/ci-container/pull/541
[#539]: https://github.com/jerus-org/ci-container/pull/539
[#540]: https://github.com/jerus-org/ci-container/pull/540
[#542]: https://github.com/jerus-org/ci-container/pull/542
[#543]: https://github.com/jerus-org/ci-container/pull/543
[#544]: https://github.com/jerus-org/ci-container/pull/544
[#545]: https://github.com/jerus-org/ci-container/pull/545
[#548]: https://github.com/jerus-org/ci-container/pull/548
[#546]: https://github.com/jerus-org/ci-container/pull/546
[#547]: https://github.com/jerus-org/ci-container/pull/547
[#550]: https://github.com/jerus-org/ci-container/pull/550
[#549]: https://github.com/jerus-org/ci-container/pull/549
[#551]: https://github.com/jerus-org/ci-container/pull/551
[#552]: https://github.com/jerus-org/ci-container/pull/552
[#556]: https://github.com/jerus-org/ci-container/pull/556
[#553]: https://github.com/jerus-org/ci-container/pull/553
[#554]: https://github.com/jerus-org/ci-container/pull/554
[#555]: https://github.com/jerus-org/ci-container/pull/555
[#561]: https://github.com/jerus-org/ci-container/pull/561
[#557]: https://github.com/jerus-org/ci-container/pull/557
[#558]: https://github.com/jerus-org/ci-container/pull/558
[#559]: https://github.com/jerus-org/ci-container/pull/559
[#564]: https://github.com/jerus-org/ci-container/pull/564
[#560]: https://github.com/jerus-org/ci-container/pull/560
[#562]: https://github.com/jerus-org/ci-container/pull/562
[#563]: https://github.com/jerus-org/ci-container/pull/563
[#565]: https://github.com/jerus-org/ci-container/pull/565
[#566]: https://github.com/jerus-org/ci-container/pull/566
[#567]: https://github.com/jerus-org/ci-container/pull/567
[#568]: https://github.com/jerus-org/ci-container/pull/568
[#569]: https://github.com/jerus-org/ci-container/pull/569
[#570]: https://github.com/jerus-org/ci-container/pull/570
[#572]: https://github.com/jerus-org/ci-container/pull/572
[#571]: https://github.com/jerus-org/ci-container/pull/571
[#573]: https://github.com/jerus-org/ci-container/pull/573
[#575]: https://github.com/jerus-org/ci-container/pull/575
[#578]: https://github.com/jerus-org/ci-container/pull/578
[#576]: https://github.com/jerus-org/ci-container/pull/576
[#577]: https://github.com/jerus-org/ci-container/pull/577
[#584]: https://github.com/jerus-org/ci-container/pull/584
[#579]: https://github.com/jerus-org/ci-container/pull/579
[#580]: https://github.com/jerus-org/ci-container/pull/580
[#581]: https://github.com/jerus-org/ci-container/pull/581
[#582]: https://github.com/jerus-org/ci-container/pull/582
[#583]: https://github.com/jerus-org/ci-container/pull/583
[#585]: https://github.com/jerus-org/ci-container/pull/585
[#589]: https://github.com/jerus-org/ci-container/pull/589
[#586]: https://github.com/jerus-org/ci-container/pull/586
[#587]: https://github.com/jerus-org/ci-container/pull/587
[#588]: https://github.com/jerus-org/ci-container/pull/588
[#590]: https://github.com/jerus-org/ci-container/pull/590
[#596]: https://github.com/jerus-org/ci-container/pull/596
[#598]: https://github.com/jerus-org/ci-container/pull/598
[#597]: https://github.com/jerus-org/ci-container/pull/597
[#592]: https://github.com/jerus-org/ci-container/pull/592
[#593]: https://github.com/jerus-org/ci-container/pull/593
[#594]: https://github.com/jerus-org/ci-container/pull/594
[#595]: https://github.com/jerus-org/ci-container/pull/595
[#599]: https://github.com/jerus-org/ci-container/pull/599
[#600]: https://github.com/jerus-org/ci-container/pull/600
[#601]: https://github.com/jerus-org/ci-container/pull/601
[#602]: https://github.com/jerus-org/ci-container/pull/602
[#603]: https://github.com/jerus-org/ci-container/pull/603
[#604]: https://github.com/jerus-org/ci-container/pull/604
[#605]: https://github.com/jerus-org/ci-container/pull/605
[#607]: https://github.com/jerus-org/ci-container/pull/607
[#606]: https://github.com/jerus-org/ci-container/pull/606
[#608]: https://github.com/jerus-org/ci-container/pull/608
[#609]: https://github.com/jerus-org/ci-container/pull/609
[#612]: https://github.com/jerus-org/ci-container/pull/612
[#610]: https://github.com/jerus-org/ci-container/pull/610
[#611]: https://github.com/jerus-org/ci-container/pull/611
[#613]: https://github.com/jerus-org/ci-container/pull/613
[#614]: https://github.com/jerus-org/ci-container/pull/614
[#615]: https://github.com/jerus-org/ci-container/pull/615
[#617]: https://github.com/jerus-org/ci-container/pull/617
[#616]: https://github.com/jerus-org/ci-container/pull/616
[#618]: https://github.com/jerus-org/ci-container/pull/618
[#619]: https://github.com/jerus-org/ci-container/pull/619
[#620]: https://github.com/jerus-org/ci-container/pull/620
[#621]: https://github.com/jerus-org/ci-container/pull/621
[#625]: https://github.com/jerus-org/ci-container/pull/625
[#622]: https://github.com/jerus-org/ci-container/pull/622
[#623]: https://github.com/jerus-org/ci-container/pull/623
[#624]: https://github.com/jerus-org/ci-container/pull/624
[#626]: https://github.com/jerus-org/ci-container/pull/626
[#631]: https://github.com/jerus-org/ci-container/pull/631
[#627]: https://github.com/jerus-org/ci-container/pull/627
[#628]: https://github.com/jerus-org/ci-container/pull/628
[#629]: https://github.com/jerus-org/ci-container/pull/629
[#630]: https://github.com/jerus-org/ci-container/pull/630
[#637]: https://github.com/jerus-org/ci-container/pull/637
[#633]: https://github.com/jerus-org/ci-container/pull/633
[#634]: https://github.com/jerus-org/ci-container/pull/634
[#635]: https://github.com/jerus-org/ci-container/pull/635
[#636]: https://github.com/jerus-org/ci-container/pull/636
[#641]: https://github.com/jerus-org/ci-container/pull/641
[#638]: https://github.com/jerus-org/ci-container/pull/638
[#639]: https://github.com/jerus-org/ci-container/pull/639
[#640]: https://github.com/jerus-org/ci-container/pull/640
[#644]: https://github.com/jerus-org/ci-container/pull/644
[#642]: https://github.com/jerus-org/ci-container/pull/642
[#643]: https://github.com/jerus-org/ci-container/pull/643
[#648]: https://github.com/jerus-org/ci-container/pull/648
[#645]: https://github.com/jerus-org/ci-container/pull/645
[#646]: https://github.com/jerus-org/ci-container/pull/646
[#647]: https://github.com/jerus-org/ci-container/pull/647
[1.5.8]: https://github.com/jerus-org/ci-container/compare/v1.5.7...v1.5.8
[1.5.7]: https://github.com/jerus-org/ci-container/compare/v1.5.6...v1.5.7
[1.5.6]: https://github.com/jerus-org/ci-container/compare/v1.5.5...v1.5.6
[1.5.5]: https://github.com/jerus-org/ci-container/compare/v1.5.4...v1.5.5
[1.5.4]: https://github.com/jerus-org/ci-container/compare/v1.5.3...v1.5.4
[1.5.3]: https://github.com/jerus-org/ci-container/compare/v1.5.2...v1.5.3
[1.5.2]: https://github.com/jerus-org/ci-container/compare/v1.5.1...v1.5.2
[1.5.1]: https://github.com/jerus-org/ci-container/compare/v1.5.0...v1.5.1
[1.5.0]: https://github.com/jerus-org/ci-container/compare/v1.4.4...v1.5.0
[1.4.4]: https://github.com/jerus-org/ci-container/compare/v1.4.3...v1.4.4
[1.4.3]: https://github.com/jerus-org/ci-container/compare/v1.4.2...v1.4.3
[1.4.2]: https://github.com/jerus-org/ci-container/compare/v1.4.1...v1.4.2
[1.4.1]: https://github.com/jerus-org/ci-container/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/jerus-org/ci-container/compare/v1.3.1...v1.4.0
[1.3.1]: https://github.com/jerus-org/ci-container/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/jerus-org/ci-container/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/jerus-org/ci-container/compare/v1.1.8...v1.2.0
[1.1.8]: https://github.com/jerus-org/ci-container/compare/v1.1.7...v1.1.8
[1.1.7]: https://github.com/jerus-org/ci-container/compare/v1.1.6...v1.1.7
[1.1.6]: https://github.com/jerus-org/ci-container/compare/v1.1.5...v1.1.6
[1.1.5]: https://github.com/jerus-org/ci-container/compare/v1.1.4...v1.1.5
[1.1.4]: https://github.com/jerus-org/ci-container/compare/v1.1.3...v1.1.4
[1.1.3]: https://github.com/jerus-org/ci-container/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/jerus-org/ci-container/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/jerus-org/ci-container/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/jerus-org/ci-container/compare/v1.0.3...v1.1.0
[1.0.3]: https://github.com/jerus-org/ci-container/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/jerus-org/ci-container/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/jerus-org/ci-container/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/jerus-org/ci-container/compare/v0.1.99...v1.0.0
[0.1.99]: https://github.com/jerus-org/ci-container/compare/v0.1.98...v0.1.99
[0.1.98]: https://github.com/jerus-org/ci-container/compare/v0.1.97...v0.1.98
[0.1.97]: https://github.com/jerus-org/ci-container/compare/v0.1.96...v0.1.97
[0.1.96]: https://github.com/jerus-org/ci-container/compare/v0.1.95...v0.1.96
[0.1.95]: https://github.com/jerus-org/ci-container/compare/v0.1.94...v0.1.95
[0.1.94]: https://github.com/jerus-org/ci-container/compare/v0.1.93...v0.1.94
[0.1.93]: https://github.com/jerus-org/ci-container/compare/v0.1.92...v0.1.93
[0.1.92]: https://github.com/jerus-org/ci-container/compare/v0.1.91...v0.1.92
[0.1.91]: https://github.com/jerus-org/ci-container/compare/v0.1.90...v0.1.91
[0.1.90]: https://github.com/jerus-org/ci-container/compare/v0.1.89...v0.1.90
[0.1.89]: https://github.com/jerus-org/ci-container/compare/v0.1.88...v0.1.89
[0.1.88]: https://github.com/jerus-org/ci-container/compare/v0.1.87...v0.1.88
[0.1.87]: https://github.com/jerus-org/ci-container/compare/v0.1.86...v0.1.87
[0.1.86]: https://github.com/jerus-org/ci-container/compare/v0.1.85...v0.1.86
[0.1.85]: https://github.com/jerus-org/ci-container/compare/v0.1.84...v0.1.85
[0.1.84]: https://github.com/jerus-org/ci-container/compare/v0.1.83...v0.1.84
[0.1.83]: https://github.com/jerus-org/ci-container/compare/v0.1.82...v0.1.83
[0.1.82]: https://github.com/jerus-org/ci-container/compare/v0.1.81...v0.1.82
[0.1.81]: https://github.com/jerus-org/ci-container/compare/v0.1.80...v0.1.81
[0.1.80]: https://github.com/jerus-org/ci-container/compare/v0.1.79...v0.1.80
[0.1.79]: https://github.com/jerus-org/ci-container/compare/v0.1.78...v0.1.79
[0.1.78]: https://github.com/jerus-org/ci-container/compare/v0.1.77...v0.1.78
[0.1.77]: https://github.com/jerus-org/ci-container/compare/v0.1.76...v0.1.77
[0.1.76]: https://github.com/jerus-org/ci-container/compare/v0.1.75...v0.1.76
[0.1.75]: https://github.com/jerus-org/ci-container/compare/v0.1.74...v0.1.75
[0.1.74]: https://github.com/jerus-org/ci-container/compare/v0.1.73...v0.1.74
[0.1.73]: https://github.com/jerus-org/ci-container/compare/v0.1.72...v0.1.73
[0.1.72]: https://github.com/jerus-org/ci-container/compare/v0.1.71...v0.1.72
[0.1.71]: https://github.com/jerus-org/ci-container/compare/v0.1.70...v0.1.71
[0.1.70]: https://github.com/jerus-org/ci-container/compare/v0.1.69...v0.1.70
[0.1.69]: https://github.com/jerus-org/ci-container/compare/v0.1.68...v0.1.69
[0.1.68]: https://github.com/jerus-org/ci-container/compare/v0.1.67...v0.1.68
[0.1.67]: https://github.com/jerus-org/ci-container/compare/v0.1.66...v0.1.67
[0.1.66]: https://github.com/jerus-org/ci-container/compare/v0.1.65...v0.1.66
[0.1.65]: https://github.com/jerus-org/ci-container/compare/v0.1.64...v0.1.65
[0.1.64]: https://github.com/jerus-org/ci-container/compare/v0.1.63...v0.1.64
[0.1.63]: https://github.com/jerus-org/ci-container/compare/v0.1.62...v0.1.63
[0.1.62]: https://github.com/jerus-org/ci-container/compare/v0.1.61...v0.1.62
[0.1.61]: https://github.com/jerus-org/ci-container/compare/v0.1.60...v0.1.61
[0.1.60]: https://github.com/jerus-org/ci-container/compare/v0.1.59...v0.1.60
[0.1.59]: https://github.com/jerus-org/ci-container/compare/v0.1.58...v0.1.59
[0.1.58]: https://github.com/jerus-org/ci-container/compare/v0.1.57...v0.1.58
[0.1.57]: https://github.com/jerus-org/ci-container/compare/v0.1.56...v0.1.57
[0.1.56]: https://github.com/jerus-org/ci-container/compare/v0.1.55...v0.1.56
[0.1.55]: https://github.com/jerus-org/ci-container/compare/v0.1.54...v0.1.55
[0.1.54]: https://github.com/jerus-org/ci-container/compare/v0.1.53...v0.1.54
[0.1.53]: https://github.com/jerus-org/ci-container/compare/v0.1.52...v0.1.53
[0.1.52]: https://github.com/jerus-org/ci-container/compare/v0.1.51...v0.1.52
[0.1.51]: https://github.com/jerus-org/ci-container/compare/v0.1.50...v0.1.51
[0.1.50]: https://github.com/jerus-org/ci-container/compare/v0.1.49...v0.1.50
[0.1.49]: https://github.com/jerus-org/ci-container/compare/v0.1.48...v0.1.49
[0.1.48]: https://github.com/jerus-org/ci-container/compare/v0.1.47...v0.1.48
[0.1.47]: https://github.com/jerus-org/ci-container/compare/v0.1.46...v0.1.47
[0.1.46]: https://github.com/jerus-org/ci-container/compare/v0.1.45...v0.1.46
[0.1.45]: https://github.com/jerus-org/ci-container/compare/v0.1.44...v0.1.45
[0.1.44]: https://github.com/jerus-org/ci-container/compare/v0.1.43...v0.1.44
[0.1.43]: https://github.com/jerus-org/ci-container/compare/v0.1.42...v0.1.43
[0.1.42]: https://github.com/jerus-org/ci-container/compare/v0.1.41...v0.1.42
[0.1.41]: https://github.com/jerus-org/ci-container/compare/v0.1.40...v0.1.41
[0.1.40]: https://github.com/jerus-org/ci-container/compare/v0.1.39...v0.1.40
[0.1.39]: https://github.com/jerus-org/ci-container/compare/v0.1.38...v0.1.39
[0.1.38]: https://github.com/jerus-org/ci-container/compare/v0.1.37...v0.1.38
[0.1.37]: https://github.com/jerus-org/ci-container/compare/v0.1.36...v0.1.37
[0.1.36]: https://github.com/jerus-org/ci-container/compare/v0.1.35...v0.1.36
[0.1.35]: https://github.com/jerus-org/ci-container/compare/v0.1.34...v0.1.35
[0.1.34]: https://github.com/jerus-org/ci-container/compare/v0.1.33...v0.1.34
[0.1.33]: https://github.com/jerus-org/ci-container/compare/v0.1.32...v0.1.33
[0.1.32]: https://github.com/jerus-org/ci-container/compare/v0.1.31...v0.1.32
[0.1.31]: https://github.com/jerus-org/ci-container/compare/v0.1.30...v0.1.31
[0.1.30]: https://github.com/jerus-org/ci-container/compare/v0.1.29...v0.1.30
[0.1.29]: https://github.com/jerus-org/ci-container/compare/v0.1.28...v0.1.29
[0.1.28]: https://github.com/jerus-org/ci-container/compare/v0.1.27...v0.1.28
[0.1.27]: https://github.com/jerus-org/ci-container/compare/v0.1.26...v0.1.27
[0.1.26]: https://github.com/jerus-org/ci-container/compare/v0.1.25...v0.1.26
[0.1.25]: https://github.com/jerus-org/ci-container/compare/v0.1.24...v0.1.25
[0.1.24]: https://github.com/jerus-org/ci-container/compare/v0.1.23...v0.1.24
[0.1.23]: https://github.com/jerus-org/ci-container/compare/v0.1.22...v0.1.23
[0.1.22]: https://github.com/jerus-org/ci-container/compare/v0.1.21...v0.1.22
[0.1.21]: https://github.com/jerus-org/ci-container/compare/v0.1.20...v0.1.21
[0.1.20]: https://github.com/jerus-org/ci-container/compare/v0.1.19...v0.1.20
[0.1.19]: https://github.com/jerus-org/ci-container/compare/v0.1.18...v0.1.19
[0.1.18]: https://github.com/jerus-org/ci-container/compare/v0.1.17...v0.1.18
[0.1.17]: https://github.com/jerus-org/ci-container/compare/v0.1.16...v0.1.17
[0.1.16]: https://github.com/jerus-org/ci-container/compare/v0.1.15...v0.1.16
[0.1.15]: https://github.com/jerus-org/ci-container/compare/v0.1.14...v0.1.15
[0.1.14]: https://github.com/jerus-org/ci-container/compare/v0.1.13...v0.1.14
[0.1.13]: https://github.com/jerus-org/ci-container/compare/v0.1.12...v0.1.13
[0.1.12]: https://github.com/jerus-org/ci-container/compare/v0.1.11...v0.1.12
[0.1.11]: https://github.com/jerus-org/ci-container/compare/v0.1.10...v0.1.11
[0.1.10]: https://github.com/jerus-org/ci-container/compare/v0.1.9...v0.1.10
[0.1.9]: https://github.com/jerus-org/ci-container/compare/v0.1.8...v0.1.9
[0.1.8]: https://github.com/jerus-org/ci-container/compare/v0.1.7...v0.1.8
[0.1.7]: https://github.com/jerus-org/ci-container/compare/v0.1.6...v0.1.7
[0.1.6]: https://github.com/jerus-org/ci-container/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/jerus-org/ci-container/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/jerus-org/ci-container/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/jerus-org/ci-container/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/jerus-org/ci-container/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/jerus-org/ci-container/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/jerus-org/ci-container/releases/tag/v0.1.0
