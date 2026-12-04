<!-- SPDX-License-Identifier: AGPL-3.0-or-later -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->
# Contributing to TYPO3 Contexts Geolocation Extension

Thank you for your interest in contributing to the TYPO3 Contexts Geolocation extension!

## Development Setup

1. Clone the repository
2. Install dependencies: `composer install`
3. Run tests: `composer ci:test:php:unit`

## Code Quality

Before submitting changes, ensure:

- **PHPStan passes**: `composer ci:test:php:phpstan`
- **Code style is correct**: `composer ci:test:php:cgl`
- **Tests pass**: `composer ci:test:php:unit`

To auto-fix code style issues: `composer ci:cgl`

## Testing

- **Unit tests**: `composer ci:test:php:unit`
- **Functional tests**: `composer ci:test:php:functional` (requires database)
- **Coverage report**: `composer test:coverage`
- **Mutation testing**: `composer test:mutation`

## Pull Request Process

1. Fork the repository
2. Create a feature branch (`feature/my-feature`)
3. Make your changes with tests
4. Ensure all quality checks pass
5. Submit a pull request

## Commit Messages

Use [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` new feature
- `fix:` bug fix
- `docs:` documentation only
- `chore:` maintenance tasks
- `refactor:` code refactoring
- `test:` adding tests

## Governance and policies

This extension follows the organisation-wide Lufox policies:

- [Governance](https://github.com/lufox-digital/.github/blob/main/GOVERNANCE.md):
  ownership, roles, how decisions are made and conflicts resolved.
- [Roadmap](https://github.com/lufox-digital/.github/blob/main/ROADMAP.md):
  planned and excluded work for the next twelve months.
- [Handling of dependency and code analysis findings](https://github.com/lufox-digital/.github/blob/main/SECURITY.md#handling-of-dependency-and-code-analysis-findings):
  which vulnerability, licence and static-analysis findings must be fixed,
  by when, and how exceptions are recorded.
- [Secret management](https://github.com/lufox-digital/.github/blob/main/SECURITY.md#secret-management):
  where project, CI and release credentials are stored, who may use them,
  and how they are rotated or revoked. The workflows of this repository use
  four secrets: `CODECOV_TOKEN` (coverage upload in `ci.yml`),
  `TYPO3_TER_ACCESS_TOKEN` (TER publishing in `release.yml` and
  `republish.yml`), and `PROJECT_APP_ID` and `PROJECT_APP_PRIVATE_KEY`
  (the merge app of `auto-merge-deps.yml`).
- [Access roster](https://github.com/lufox-digital/.github/blob/main/docs/access-roster.md):
  the people and teams with administrative or write access to this
  repository.

Checks that run on every pull request in this repository:

- `.github/workflows/checks.yml`: Composer Audit (fails on any advisory for
  an installed package that `composer.json` does not list under
  `config.audit.ignore`) and Opengrep SAST (fails on findings of severity
  WARNING or higher), both through `typo3-ci-workflows`' `security.yml`;
  Dependency Review (fails on newly added dependencies with a vulnerability
  of severity high or higher); PHP License Audit (`license-check.yml`, fails
  on an SSPL or BSL licensed Composer dependency); CodeQL; Betterleaks secret
  scanning; zizmor for the workflow files. The `fuzz` job skips, because the
  repository has no Fuzz test suite.
- `.github/workflows/ci.yml`: PHP lint, code style (PHP-CS-Fixer), PHPStan
  (`Build/phpstan.neon`), unit tests and functional tests (MySQL 8.4) for
  PHP 8.2 to 8.6 with TYPO3 12.4 and 13.4, and the documentation rendering.
  Its Rector job skips, because `composer.json` defines no
  `ci:test:php:rector` script.
- `.github/workflows/harness-verify.yml`: `Build/Scripts/verify-harness.sh`.

## Reporting Issues

Please use [GitHub Issues](https://github.com/lufox-digital/t3x-contexts_geolocation/issues) to report bugs or request features.

## License

By contributing, you agree that your contributions will be licensed under the AGPL-3.0-or-later license.

## Commit Signing

All commits must be cryptographically signed and carry a DCO sign-off: `git commit -S --signoff`. The `require-signed-commits` ruleset on the default branch enforces the signature (the "Verified" badge on GitHub); the DCO check enforces the `Signed-off-by` trailer — these are two different things and both are required. Quickest setup is SSH signing: register your SSH key as a *signing key* on your GitHub account, then `git config --global gpg.format ssh && git config --global user.signingkey ~/.ssh/<key>.pub`.
