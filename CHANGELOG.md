# Changelog

## Unreleased

### Added

- `meta/argument_specs.yml` documents every role variable with types, choices and defaults, enabling `ansible-doc -r`.
- Broader preflight validation in `tasks/assert.yml`: vhost and alias names safe as file names, `auth_type` choices, cookie/secret lengths and upload sizes within PHP limits, so bad input fails before Apache config is written.

### Fixed

- The fapolicyd handlers no longer swallow failures with `failed_when: false`; they check the daemon is active and surface real `fapolicyd-cli --update` errors.
- `--check` reads the existing `.blowfish_secret` instead of skipping it, which previously made `config.inc.php` diff against an empty secret on every check run.
- Secret generation is atomic: a new `.blowfish_secret` is staged and moved into place with its final ownership and mode, so an interrupted run cannot leave a permanent 0-byte secret.
- An empty or `null` `socket` key no longer breaks the socket check, TCP transport SELinux detection, or `config.inc.php` generation.
- `phpmyadmin_extra_config` renders `null` as `null` and quotes or var-exports non-scalar values instead of emitting broken PHP for dicts and lists.
- The `Reload httpd for phpMyAdmin` handler validates with `httpd -t` first and starts `httpd` when it is stopped, instead of failing the reload.
- Oracle Linux enablement of the CRB/PowerTools repository works: the repository name mapping covers Oracle Linux instead of falling back to the RHEL name.
- Molecule bring-up: `prepare.yml` selects the DHCP DNS on the default route's subnet instead of pinning `/etc/resolv.conf` to the retired `.1` gateway; the contradictory EL8 testing instructions were removed.
- `tasks/repo.yml` parses `dnf repolist` robustly (no crash on empty lines) and the task tags in `tasks/main.yml` are consistent; the README tag list matches.
- The password argument in `tasks/login.yml` is masked (`no_log`), and `verify.yml` covers the gaps flagged in review (blowfish secret mode, config file modes, vhost behaviour).
- Molecule verify tolerates internal docroot directories the distro package no longer ships (a plain 404 where the directory is absent, 403 where it is refused) and reads the state directories' SELinux labels with `stat -c %C`, which works where `stat.selinux` is absent.
