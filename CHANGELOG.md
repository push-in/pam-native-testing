# Changelog

## 0.4.1 - 2026-12-02

- Documentation links point to https://pamphp.com. No code changes.

## 0.4.0 - 2026-12-02

- Require PAM Native `^1.0`. 0.3.x still declared `^0.8.0`, so Composer could
  not install it next to the current 1.x SDK and fell back to 0.2.1, which has
  no visual certification.
- Verified with no API changes against PAM Native 1.0.0 and 1.54.16.
- CI now tests both the lowest and the latest allowed PAM Native release.

## 0.3.1 - 2026-08-24

- Document the canonical Composer installation and removal workflow.

## 0.3.0 - 2026-08-24

- Add platform-neutral golden-image comparison with explicit error tolerances.
- Add startup screen health checks that reject black and transparent frames.
- Add PHPStan level 9 verification and strict PHP 8.5 dependency locking.

## 0.2.0 - 2026-08-23

- Require PHP 8.5 and PAM Native 0.8.
- Certify the testing transport against the current runtime protocol.

## 0.1.0 - 2026-08-01

- Initial public release of the documented PAM Native package contract.
- Add bounded input validation, sequential integer protocol enums, automated
  package tests, and PHP 8.4/8.5 continuous integration.
