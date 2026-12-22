# Changelog

All notable changes to this project will be documented in this file.

This project adheres to [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)
and follows [Semantic Versioning](https://semver.org/).

## [0.1.0] - 2026-12-22

### Added ✨

- Port the KRR core, strategies and Prometheus client to Rust
- Complete the port with discovery, runner, CLI and docs
- Paginate job discovery, group jobs and document the port
- Sum the scan and build html with a template library

### Build system 🛠️

- Stop tracking the lockfile
- Update k8s-openapi with kube through the shared preset (#1)
- Raise the minor version for a breaking change before 1.0 (#7)
- Update pin-project-lite to 0.2.19 (#27)

### CI/CD ⚙️

- Check and test through the shared workflow
- Move shared workflows to v2.1 (#3)
- Release tagged versions with static linux binaries (#11)
- Move to the shared workflows v3.2 (#15)
- Build, tag and release through the shared workflows v4.1.0 (#28)

### Documentation 📚

- Record why the Prometheus client is not the prometheus-http-query crate
- Add the MIT license, keeping the upstream notice
- Make the license text detectable as MIT
- Record the upstream commit the port was last reviewed against
- Record the upstream review up to f63fbdf (#10)

### Fixed 🐛

- Keep the report on stdout clean and stop losing workloads
- Keep range queries inside the Prometheus point budget
- Update rust crate kube to v5
- Update dependencies, track the lockfile, replace serde_yaml_ng
- Verify the Prometheus certificate only with --prometheus-ssl-enabled
- Point the crate metadata and changelog links at this repository
- Update rust crate kube to 5.1.0 (#4)
- Update non-major (#5)
- Stamp dynamic report names with jiff instead of chrono (#9)
- Update non-major (#12)
- Update url to 2.5.9 (#14)
- Update rust crate anyhow to 1.0.105 (#13)
- Update non-major (#16)
- Update rust crate kube to 5.2.0 (#17)
- Update rust crate owo-colors to 4.4.2 (#18)
- Update non-major (#19)
- Update non-major (#20)
- Update rust crate kube to 5.3.0 (#21)
- Update rust crate jiff to 1.1.1 (#22)
- Update non-major (#23)
- Update rust crate maud to 0.28.0 (#24)
- Update rust crate serde to 1.0.230 (#25)
- Update rust crate tokio to 1.55.0 (#26)

### Miscellaneous 🧹

- Drop dead code, flush stdout on exit and describe the crate
- Drop the unused insta dev-dependency
- Let renovate update dependencies through the shared preset
- Update svaroglab/.github action to v2 (#2)
- Update svaroglab/.github action to v3 (#6)
- Bring the code style in line with current practice (#8)

### Performance 🚀

- Let Prometheus compute the percentiles of simple_limit
