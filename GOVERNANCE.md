# Dausos Project Governance

## 1. Ownership

The Dausos project, including its official repositories, specification,
releases, name and logo, is maintained by Netflow UAB ("the Company"), part of the
Surfshark group. The Dausos trademarks are owned by
Surfshark Holding B.V. All governance authority derives from the Company.

## 2. Roles

- Contributors: anyone may propose changes, report issues and discuss.
  Contributing does not grant any governance role.
- Maintainers: review and approve changes in their areas, open feature
  branches in the official repositories for work that spans several pull
  requests, and merge approved pull requests into those feature branches. Appointed by the
  Steering Committee at its discretion. Maintainers may be Company
  employees or, exceptionally, other individuals appointed for a specific
  area. Appointment may be revoked at any time without cause.
- Steering Committee: sets direction, merges to `main` and creates
  version tags in every official repository, approves specification
  versions and releases, appoints and removes Maintainers. Its members
  also contribute and review, with every right a Maintainer has, in
  every repository. Members are employees of the
  Surfshark group, appointed and removed by the Company.
- Project Lead: chairs the Steering Committee; decides where consensus
  cannot be reached.

## 3. Membership

Roles held by Surfshark group employees end automatically when their
employment ends. No role is elected or obtained automatically through
contributions.

## 4. Decision making

- Code changes: arrive as pull requests from forks or from feature
  branches in the official repository; approval by two reviewers,
  Maintainers or Steering Committee members, neither of them the
  author, in every repository and for every change;
  merged to `main` by the Steering Committee, and into a feature branch
  by a Maintainer. Nobody pushes to `main`.
- Version tags: created by the Steering Committee only, on `main`.
- Enforcement: a ruleset on `main` in every repository accepts pull
  requests only, requires two approvals and the status checks, and
  restricts merging and tag creation to the Steering Committee's GitHub
  team; a ruleset on `feature/*` requires the same approvals and lets
  anyone with write access merge, and write access is given to the
  repository's Maintainers only. CODEOWNERS names the Maintainers by
  handle and the Steering Committee by team, so reviews are requested
  from them automatically.
- The specification repository (dausos): every change, however
  small, is decided and merged by the Steering Committee. Maintainers
  review there; they do not merge, and there are no feature branches.
- Specification and protocol versions: Steering Committee.
- Releases: Steering Committee. Go binaries are built by CI from the tag
  with a build-provenance attestation; the Windows driver package is
  built, signed with the Company's code-signing key and uploaded by the
  Steering Committee offline.
- This document, licenses and trademark policy: the Company.

## 5. Proposals

Significant changes to the specification are first published for public
comment. The Steering Committee decides after considering the comments.
A pull request to the dausos repository is such a proposal; the Steering Committee
merges, amends or declines it.

## 6. Review

The Company reviews this governance model at least once a year.

## 7. Official versions and the Dausos name

Only releases and specifications published by the Company in the official
repositories are "Dausos". Forks are welcome under the license. They should
state that they are based on Dausos by Surfshark, and may not use the
Dausos name beyond that except as permitted in TRADEMARKS.md.

## 8. Changes

The Company may amend this document at any time. This document describes
how the project is run; it is not a contract and creates no obligations
towards any person.
