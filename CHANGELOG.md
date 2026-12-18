# Changelog

All notable changes to this repository are recorded here, in the format of [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). The repository follows [Semantic Versioning](https://semver.org/).

Write entries in the Unreleased section below as work happens. `scripts/cut-release.py` turns that section into a dated version section when a release is cut.

## [Unreleased]

## [0.1.1] - 2026-12-18

### Changed

- Every robertdebock role pinned to its latest release: bootstrap 7.7.0, users 6.6.0, firewall 5.8.0, openssh 5.4.0.
- README: `new-node.yml` runs once per machine, and the checks after a run are made from uc-controller.

## [0.1.0] - 2026-12-18

Created working uc-node tested using incus including:

modified:   README.md
new file:   ansible.cfg
new file:   lang/en/docs/design/uc-controller-layout-draft-v0.1.1.md
new file:   lang/en/docs/design/uc-overview-v0.1.2.md
new file:   playbooks/new-node.yml
new file:   requirements.yml

