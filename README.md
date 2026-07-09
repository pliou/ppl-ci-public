# ppl-ci-public — shared CI for our open-source packages

Reusable GitHub Actions workflows for our **public** packages. This repo is public so that public
package repos can call its reusable workflows (GitHub blocks public repos from calling *private*
reusable workflows). It contains only **generic QA commands** — no product catalogs, no private config.

## Reusable workflows

| Platform | Workflow | Status |
|---|---|---|
| TYPO3 CMS extensions | `.github/workflows/typo3-package-ci.yml` | ✅ live |
| WordPress plugins | `.github/workflows/wordpress-plugin-ci.yml` | ⏳ placeholder |

## TYPO3 extension CI — what it checks

`php -l` + **TYPO3 Coding Standards** (php-cs-fixer via `typo3/coding-standards`) + **PHPStan**
(`saschaegerer/phpstan-typo3`). TYPO3 core is public on Packagist, so no authentication is required.

## Wire up an extension

Copy [`templates/typo3-package-caller.yml`](templates/typo3-package-caller.yml) into the extension repo
as `.github/workflows/ci.yml` on **each active LTS branch** (12.4 / 13.4 / 14.3). Set `php-version` to the
line's PHP. The reusable workflow writes its php-cs-fixer + phpstan configs itself.
