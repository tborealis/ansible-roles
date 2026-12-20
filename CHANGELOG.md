# Changelog

All notable changes to the `tborealis.roles` collection are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this collection adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Each entry is prefixed with the affected role, e.g. `**nginx:**`. Changes that affect
the whole repository (CI, docs, tooling) use the `**meta:**` scope. Breaking changes are
flagged with **BREAKING** and require a MAJOR version bump.

## [Unreleased]

## [11.1.0] - 2026-12-20

### Added

- **php:** PHP 8.6 support. New Relic has no 8.6 agent yet, and the only Xdebug
  release for 8.6 is 3.6.0 alpha.
- **php:** `php_fpm_max_memory_limit` (PHP 8.5+), a ceiling app code cannot raise
  `memory_limit` past with `ini_set`, unset by default; and `php_fpm_max_input_vars`
  (default 1000, PHP's own).

### Changed

- **php:** with `php_new_relic` on, the role stops before enabling the agent when it has
  no build for `php_version` (true of 8.6 today), instead of enabling a module PHP
  cannot load.
- **php:** listing `opcache` in `php_extensions` on PHP 8.5 or later now fails early,
  saying OPcache is built in. Before, the apt install failed: there is no
  `php8.5-opcache` or `php8.6-opcache` package.

### Security

- **php:** session upload progress is now off in the CLI drop-in as well as FPM, so it is
  off in both SAPIs on every supported version, whatever PHP's built-in default.

### Fixed

- **php:** a `php_version` bump on a host running the New Relic agent left the new
  version without the agent module, so PHP warned at every start that `newrelic.so`
  could not load and nothing reported. The role now installs the agent into the
  configured version.
- **base:** a user with `password: '*'` or `'!'` no longer masks every `*` in the rest
  of the run's output as `$REDACTED$` under ansible-core 2.22, which registers every
  `password` value as a secret (ansible/ansible#87893). The marker is no longer passed to
  the `user` module, so an existing account keeps its password, and a new one is created
  locked (`!`, not `*`). Key-only SSH logins work the same.
- **phpbu:** **dbcd:** the service users are created without the `'*'` password, for the
  same reason. New accounts are locked (`!`), and existing ones are unchanged.

## [11.0.1] - 2026-12-16

### Security

- **apt_keys:** replaced the compromised Redis APT signing key (`5F4349D6BF53AA0C`,
  revoked by Redis on 2026-12-16) with its replacement
  (`7D18B3118601AE8E7164060C1DAFBC586C45B649`). Since that date packages.redis.io is
  signed only with the new key, so `apt-get update` fails on hosts with the redis repo
  until the role is re-run. The upstream key URL is now `https://packages.redis.io/keys/deb`.

## [11.0.0] - 2026-12-16

### Security

- **gpg:** private keys and their passphrases no longer print on every run. The include
  loops over users and keys had no `loop_control.label`, so each `included:` line printed
  the whole entry; they now show the user or key id.
- **aws:** the credential key-pairing assert no longer prints each profile's access and
  secret keys; it loops over profile names. `loop_control.label` only shortens the
  `(item=…)` header, and the result still printed the whole item.
- **docker:** a Compose project that fails validation no longer prints its `env` and
  `secrets` (nor does any project at `-v`).
- **nginx:** `nginx_basic_auth` passwords no longer appear at `-v` or when the htpasswd
  task fails.
- **env_file:** env file values no longer appear at `-v` or when the task fails.
- **base:** user password hashes no longer appear at `-v` or when a user task fails.
- **ssl:** private keys no longer appear at `-v` or when the task fails.
- **mailpit:** install Mailpit 1.35.1 (was 1.34.0), which fixes GHSA-9m8h-fcwh-x67p
  (unbounded rewritten proxied stylesheets) and hardens SMTP, search and message
  parsing, e.g. at most 100 SMTP connections from one address.

### Changed

- **node:** **BREAKING** — install pnpm 12.29.0 (was 11.13.1). Projects that pnpm 12 runs
  (those not pinning an older pnpm through `packageManager`) see its new behaviour: git
  dependencies on GitHub, GitLab and Bitbucket resolve through canonical HTTPS URLs (reach
  private ones over SSH with git's `url.<base>.insteadOf`); an unknown
  `pnpm-workspace.yaml` setting fails a project that pins a matching pnpm;
  `--frozen-lockfile false` is gone (use `--no-frozen-lockfile`); `pnpm add -g yarn`
  installs current Yarn rather than Classic; and global commands under `sudo` are refused.
  Pin `node_pnpm_version: "11.29.1"` to stay on pnpm 11.
- **apache2:** the basic auth task shows each user name instead of
  `(item=(censored due to no_log))`; it loops over names instead of using `no_log`.
- **mysql:** the user task shows `name@host` instead of a censored item. It stays
  censored at `-vvv`, where `mysql_user` would print the password with its arguments.
- **pgsql:** the user task shows each user name instead of a censored item.
- **docker:** registry logins and Compose secrets show the registry and secret name
  instead of a censored item. Logins stay censored from `-v`, where the login result can
  hold an identity token, and Compose secrets stay out of `--diff`.
- **aws:** install AWS CLI 2.44.1 (was 2.35.22) and Session Manager plugin 1.2.896.0
  (was 1.2.835.0).
- **phpbu:** install phpbu 6.0.34 (was 6.0.33). Its SFTP sync can now check the server's
  host key, through the new opt-in `hostKeyFingerprint` option.
- **node:** install n 12.0.0 (was 10.2.0). n 11 and 12 change only the `latest` and
  `current` labels (alphas are now `latest-any`) and deprecate the support aliases; the
  role's explicit versions behave as before.
- **node:** install nvm 0.42.0 (was 0.40.5). nvm now refuses a download whose checksum
  it cannot verify.
- **meta:** lint and Molecule run on ansible-core 2.22.1 (was 2.21.5) and Molecule 26.12.0.
  Deploy with ansible-core 2.22 too.

### Fixed

- **node:** nvm is cloned in full instead of shallow. From ansible-core 2.21.6 and in
  2.22, the git module crashes re-running a shallow clone of a tag (`'NoneType' object has
  no attribute 'startswith'`), so every converge after the first failed. Existing shallow
  clones keep working without a re-clone. (#224 tracks going back to shallow.)

## [10.0.1] - 2026-12-02

### Changed

- **meta:** release tags drop the `v` prefix: this release and later ones are tagged
  `X.Y.Z`, so pin new versions as `ansible-roles.git,X.Y.Z`. The `vX.Y.Z` tags up to
  v10.0.0 stay, so existing pins keep working.

### Fixed

- **docker:** `docker-compose-deploy` carries on when its caller goes away, e.g. a CI job
  cancelled or timed out while it deploys over SSH. The closed output used to kill it with
  SIGPIPE on its next write, possibly between recording the digest and rolling back; its
  output now goes through a tee that ignores the closed stream.
- **chrome:** installs `fonts-liberation`, which the `google-chrome-stable` package
  brought in before the move to Chrome for Testing. Without it, Arial, Helvetica,
  Times New Roman and Courier New fell back to DejaVu, whose wider glyphs pushed text
  laid out for them past its box, e.g. in rendered PDFs.

## [10.0.0] - 2026-11-25

### Added

- **mysql:** `mysql_binlog_expire_logs_seconds` sets how long MySQL keeps binary logs,
  in `/etc/mysql/conf.d/tuning.cnf`. The default, 2592000 (30 days), is MySQL's own, so
  retention is unchanged. A change restarts MySQL, which purges logs past the new
  retention at startup. The first run on an existing server adds the line and so
  restarts MySQL once.
- **mysql:** `mysql_binlog_transaction_compression` (default `false`) compresses binary
  log transactions with zstd, in `tuning.cnf`.
- **docker:** a deployed project can set `deploy.stdin_login` to a registry host, so
  `docker-compose-deploy` reads a username and password for it from stdin and pulls with
  only that login, from a Docker config that lasts as long as the deploy. CI can send a
  short-lived token, e.g. a GitHub Actions job's `GITHUB_TOKEN`, instead of the host
  keeping one in `docker_registries`. Projects without it are unchanged.
- **base:** sshd counts an IPv6 client by its /64 for its per-source penalties
  (`base_ssh_per_source_net_block_size`, default `32:64`; sshd's default is per
  address), so a host cannot dodge a penalty by rotating addresses within its /64.
  `base_ssh_per_source_penalty_exempt_list` lists addresses sshd never penalises,
  e.g. an office or CI runner (OpenSSH 9.8+, so trixie).

### Changed

- **base:** the role deletes the `debian` user that cloud-init creates on Debian's
  cloud images (including DigitalOcean's droplets) with the droplet's SSH key and
  passwordless sudo, together with its home directory and its rule in
  `/etc/sudoers.d/90-cloud-init-users`. This happens once a managed user has an
  authorized key, and never to a managed user or the user Ansible connects as.
  `base_remove_users` lists the users to delete; set it to `[]` to keep them.
  **BREAKING** — inventories that connect as, or otherwise use, `debian` must move to a
  managed user (or add `debian` to `base_users`) before upgrading.
- **mailpit:** install Mailpit 1.34.0 (was 1.30.4), picking up upstream security fixes
  (GHSA-379p-g4f4-hq5h, GHSA-2vgv-6hcp-mf43). 1.34.0 removes flags and environment
  variables deprecated for over two years; the role sets none, but a host that adds its
  own (e.g. a relay config with `recipient-allowlist`) must move to the new names.
- **chrome:** after linking the target version, the role deletes every other version
  under `/opt/chrome` and `/opt/chromedriver`. Earlier releases kept each one, about
  400 MB per Chrome upgrade. Anything that runs a versioned path instead of
  `/usr/local/bin/google-chrome` or `/usr/local/bin/chromedriver` must switch to the
  links.

### Fixed

- **mailpit:** the installed-version check no longer asks GitHub for the latest
  release. When that lookup failed (no route to `api.github.com`, or rate limiting),
  `mailpit version` exited 1 and the role re-downloaded Mailpit on every run.
- **do_agent:** removing droplet-agent clears the failed state of its units, so an
  agent that was crash-looping when purged no longer lingers in `systemctl --failed`
  and leaves the system degraded.

## [9.0.1] - 2026-11-19

### Fixed

- **certbot:** the DNS modes no longer apply propagation seconds to a certificate
  whose renewal config uses another authenticator, e.g. one issued with
  `dns-digitalocean` after `certbot_mode` changed to `dns-cloudflare`. On trixie
  this ran `certbot reconfigure`, whose dry run used the old plugin and failed
  once that plugin's DNS zone was gone.

## [9.0.0] - 2026-11-18

### Added

- **docker:** new role installing Docker Engine and the Compose plugin from Docker's
  apt repository, for Debian 13 (trixie) only:
  - Engine, containerd and Compose are pinned to a major release (`docker_version:
    "29"`, `docker_containerd_version: "2"`, `docker_compose_version: "5"`) and
    pre-releases are pinned out; Docker's repository is added to unattended-upgrades
    (`docker_unattended_upgrades`), and an upgrade restarts every container.
  - `daemon.json` sets the `local` log driver, which rotates logs, and
    `no-new-privileges` on every container (`docker_no_new_privileges`). Published
    ports bind to 127.0.0.1 unless they name an address (`docker_default_bind_address`),
    with no userland proxy, and `icc` is off on the default bridge.
    `docker_daemon_config` adds further settings, which `dockerd --validate` checks
    before they are written.
  - Connections from the public interface reach only the published ports in
    `docker_firewall_allowed_ports`, through rules in Docker's `DOCKER-USER` chain
    (`docker_firewall`).
  - `apparmor` is installed so containers get the `docker-default` profile.
  - A weekly timer prunes images no container uses and old build cache
    (`docker_prune`).
  - `docker_registries` logs root in to private registries for `docker compose pull`;
    the collection now depends on `community.docker`.
  - `docker_compose_projects` runs Compose projects, from a template or definition,
    with an environment file and secret files, and waits for them to be healthy.
    Projects with `deploy` take image digests from CI through `docker-compose-deploy`,
    which pulls the image before touching the project and rolls back to the previous
    image when the new one doesn't start healthy. Each deploy, and each container the
    role creates, recreates, starts or removes, is recorded in the project's history,
    `/var/log/docker-compose/<project>.log`, and in the journal with searchable fields.
    A failed deploy logs its containers' last output before the rollback removes them.
- **apt_keys:** Docker's repository signing key, for the `docker` role.

### Changed

- **meta:** pull requests now wait for every Molecule job before they can merge. A
  `molecule` job sums up the per-role results and is a required check on `main`, so
  auto-merge no longer merges once only `lint` and `changelog` have passed. The
  workflow now runs on every PR, and skips the tests when no role is affected.

### Security

- **mysql:** **BREAKING** MySQL now accepts TCP connections on 127.0.0.1 only and
  turns off its X Protocol listener. Before, Oracle's packages listened on every
  interface on ports 3306 and 33060, so users with a `%` host could be reached from
  any network the host was on. Clients on other hosts need
  `mysql_bind_address: "*"` (or specific addresses); set `mysql_mysqlx: true` to
  turn the X Protocol listener back on.
- **aws:** the AWS CLI and Session Manager plugin are now downloaded, verified and
  installed from a private (`0700`) directory created for each install, instead of
  fixed paths in `/var/tmp`. Any local user could plant files there first, such as
  a keyring that makes the signature check accept their own archive, and have root
  run their installer.
- **chrome:** Chrome and ChromeDriver are now downloaded straight from Chrome for
  Testing instead of through `npx @puppeteer/browsers`, which ran the latest npm
  release of that package and its dependency tree as root on every install. The
  versions, `/opt` install paths and links are unchanged, and Node.js is no longer
  required.
- **git:** GitHub's RSA host key from before March 2023, replaced after its private
  key was exposed, is now marked `@revoked` in `/etc/ssh/ssh_known_hosts`, and
  system entries that trust it are removed. Role versions before August 2023 added
  it, so older hosts still accepted it for git-over-SSH, letting anyone holding the
  exposed key impersonate GitHub from a network position.
- **supervisor:** the crash and fatal mail listeners now run as `nobody` instead of
  root, and get the SMTP password from their environment through a small wrapper
  instead of on their command line, where any local user could read it with `ps`.
  superlance is pinned to 2.0.0.
- **mysql:** the "Create users" task now sets `no_log: true`. With `no_log: false`,
  a failing user, or any run with `-v`, printed every user's password and salt in
  the Ansible output.
- **apache2:** vhosts and `/etc/apache2/envvars` are now installed `0640 root:root`
  instead of `0644`, so other local users can no longer read secrets kept in them,
  such as an `OIDCClientSecret`. The **certbot** role's `apache` mode installs its
  SSL vhosts the same way.
- **apache2:** the "Create password" task now sets `no_log: true`. It printed each
  `apache2_basic_auth` password in the Ansible output on every run, and in full
  when an item failed.
- **apache2:** Apache no longer advertises its version. The `Server` header was
  `Apache/2.4.x (Debian)` and Apache's error pages carried the same footer, which
  is how scanners pick out hosts running a vulnerable release. Set
  `apache2_server_tokens` and `apache2_server_signature` to change this.
- **apache2:** **BREAKING** the role now sets TLS defaults for every vhost, from the
  tlsref intermediate profile: TLS 1.2 and 1.3 only, forward-secret AEAD ciphers
  only, and the X25519MLKEM768 hybrid post-quantum key exchange on trixie. Debian's
  defaults also accepted TLS 1.2 ciphers without forward secrecy, such as
  `AES256-SHA256`. Clients that support only those can no longer connect. Override
  `apache2_ssl_protocols`, `apache2_ssl_curves` and `apache2_ssl_ciphers`, or set
  them in a vhost. Playbooks that install their own server-wide TLS file can drop it.
- **apache2:** **BREAKING** the role now adds a first vhost on port 443 that answers
  hostnames no other vhost names, including requests by IP address or without SNI,
  with `403` and Debian's self-signed certificate (`ssl-cert` is installed for it).
  Before, Apache passed them to whichever vhost sorted first, so an application
  could be reached under any `Host` header. Health checks that request the bare IP
  over HTTPS now fail. Set `apache2_reject_unknown_hosts: false` to keep the old
  behaviour.
- **apache2:** a module or vhost removed from `apache2_modules` or `apache2_vhosts`
  is now disabled (and the vhost file deleted) on the next run. Before, it stayed
  enabled, so dropping `http2` from the list to turn off HTTP/2 left it running.
  The role tracks what it enabled in `/var/lib/apache2/ansible-managed.json`, so
  modules and vhosts enabled by Debian or by hand are left alone; the first run of
  this version only writes the record.

## [8.0.0] - 2026-11-11

### Security

- **base:** **BREAKING** sshd now sets `PermitRootLogin no`, overriding images that
  allow root login (DigitalOcean's ship `PermitRootLogin yes`). Root was previously
  kept out only by `AllowGroups`, so adding a group such as `root` to
  `base_ssh_extra_user_groups` re-enabled it. A first provision connected as root
  still completes (sshd reloads at the end of the play); set
  `base_ssh_permit_root_login` to choose another value.
- **base:** **BREAKING** once a managed user has an authorized key, the role deletes
  `/root/.ssh/authorized_keys`, removing the keys DigitalOcean injects at creation.
  It runs at the end of the play, so a first provision connected as root completes.
  It is on by default only while root login is `no`, and skipped when `root` is a
  managed user; set `base_ssh_clear_root_authorized_keys: false` to keep the keys.
- **base:** **BREAKING** the role restores Debian's stock `/etc/ssh/sshd_config`
  (discarding local edits, such as those in DigitalOcean's image), so openssh
  upgrades, including unattended security upgrades, replace it instead of keeping a
  modified copy. DigitalOcean's settings worth keeping move to the drop-in
  as `base_ssh_password_authentication` (default `false`) and
  `base_ssh_client_alive_interval` (default `120`). Password authentication is now
  disabled explicitly; it was previously left to the image.
- **base:** **BREAKING** sshd now sets `AllowStreamLocalForwarding no`, so Unix
  socket forwarding (e.g. `ssh -R /path.sock:...`) is refused alongside TCP
  forwarding. Agent forwarding is unaffected. Set
  `base_ssh_allow_stream_local_forwarding: true` to allow it.
- **base:** **BREAKING** the sshd drop-in moves from `99-custom.conf` to
  `00-base.conf`, so it sorts before other drop-ins and its settings take effect.
  sshd keeps the first value it reads, so an earlier-sorting drop-in silently
  overrode them, such as the `PasswordAuthentication yes` in the
  `50-cloud-init.conf` cloud-init writes on images that allow password logins.
  Drop-ins added by playbooks no longer override the role's settings; set the
  `base_ssh_*` variables instead.
- **do_agent:** **BREAKING** the role now purges DigitalOcean's `droplet-agent` and
  `droplet-agent-keyring` packages, plus the apt source and pin that DigitalOcean's
  install script adds. The agent powers the control panel's Droplet Console, which
  writes temporary keys into `authorized_keys` and so grants a shell without going
  through the managed keys. The Recovery Console is unaffected. Set
  `do_agent_remove_droplet_agent: false` to keep the agent.
- **php:** **BREAKING** PHP-FPM now sets `session.upload_progress.enabled = Off`, as
  PHP's advisories recommend for CVE-2026-115560 (unpatched as of 2026-11-10) and
  CVE-2026-109619. php-fpm restarts to apply it. Set
  `php_fpm_session_upload_progress_enabled: true` to turn session upload progress
  back on.
- **php:** **BREAKING** PHP-FPM now sets `session.cookie_secure = On` and
  `session.cookie_samesite = Lax`, so session cookies are never sent over plain HTTP
  or with cross-site subrequests. Sites served over plain HTTP lose their sessions
  unless `php_fpm_session_cookie_secure` is set to `false`; change the SameSite value
  with `php_fpm_session_cookie_samesite`.
- **php:** **BREAKING** the role installs `unattended-upgrades` and adds the Sury PHP
  repository to its allowed origins, so PHP updates, including security releases
  such as the coming fix for CVE-2026-115560, install unattended. Previously only
  Debian security updates were applied and PHP stayed at the installed version until
  upgraded by hand. Set `php_unattended_upgrades: false` to opt out.
- **nginx:** **BREAKING** the role pins nginx to a stable branch, `nginx_version`
  (default `1.30`), installs `unattended-upgrades` and adds the nginx.org repository
  to its allowed origins. The branch's patch releases, six of them security releases
  in 2026 so far, now install unattended, while a new branch, which changes
  behaviour, only arrives when `nginx_version` changes. Previously nginx stayed at
  the installed version until upgraded by hand. A host on another branch moves to
  `nginx_version` on the next run. Set `nginx_unattended_upgrades: false` to opt out.
- **nginx:** **BREAKING** `nginx.conf` now sets TLS defaults for every server,
  following tlsref's intermediate profile: TLS 1.2 and 1.3, forward-secret AEAD
  ciphers only (nginx's own default also allows CBC and non-forward-secret suites),
  X25519MLKEM768 hybrid post-quantum key exchange on trixie, and a shared session
  cache. Remove `ssl_protocols`, `ssl_ecdh_curve`, `ssl_ciphers`,
  `ssl_session_timeout` and `ssl_session_cache` from `http`-level config such as
  `conf.d` files, or nginx refuses the duplicates; set the new `nginx_ssl_*`
  variables to change the values.
- **nginx:** **BREAKING** `nginx.conf` now declares a `default_server` on 443 and
  `[::]:443` that rejects TLS handshakes for unknown or missing SNI and closes
  connections whose `Host` matches no `server_name`, so unknown hostnames no longer
  reach the first vhost (and its application) on 443. Vhosts that declare their own
  443 `default_server` now fail `nginx -t`, and clients connecting by IP address or
  without SNI are refused. Set `nginx_reject_unknown_hosts: false` to turn it off.

### Removed

- **php:** **BREAKING** PHP 8.1 is no longer accepted for `php_version`; it reached
  end of life on 31 December 2025 and gets no security fixes.

## [7.0.0] - 2026-11-04

### Added

- **base:** **BREAKING** the role now manages patching. It installs
  `unattended-upgrades`, which applies Debian security updates only (point releases are
  no longer applied automatically, unlike the stock image config) daily at
  `base_unattended_upgrades_time` (default `04:00` local; previously Debian's
  randomised 06:00–07:00). Hosts reboot straight after the run when a kernel update is
  pending; set `base_unattended_upgrades_reboot: false` to opt out. It also installs
  `needrestart`, configured to restart services running outdated libraries
  automatically, including after unattended upgrades.

### Fixed

- **redis:** package upgrades no longer prompt about a modified `/etc/redis/redis.conf`,
  and accepting the maintainer's version no longer drops the managed settings (leaving
  clients unable to connect). `redis-server` now starts from
  `/etc/redis/redis-ansible.conf` via a systemd drop-in; that file includes the
  untouched packaged config before the managed directives, and the role removes the
  `include` line it previously appended to `redis.conf`.
- **redis:** `redis_version` now pins the requested line. The apt preferences pattern
  (`*:X.Y.*`) never matched because apt ignores version globs with a leading `*`, so
  the latest version was always installed. The pin now uses `Pin-Priority: 999`, so
  hosts already running a newer line are not downgraded.
- **redis:** `redis_version` given as a bare YAML number no longer breaks the role: a
  major (`8`) is accepted, and an unquoted major.minor is rejected up front with a clear
  message, because YAML reads `8.10` as `8.1`.
- **chrome:** `chrome_version` / `chrome_chromedriver_version` set as a bare YAML int
  (e.g. `127`) no longer fail the install task under ansible-core 2.19+, where native
  type preservation made the target-version fact an int; the role now coerces the
  version to a string.
- **rabbitmq:** the upstream Erlang apt pin drops from `Pin-Priority: 1000` to `999`,
  so apt no longer downgrades a newer installed Erlang to match it; fresh installs
  still take the RabbitMQ Erlang packages over Debian's.

## [6.2.1] - 2026-09-08

### Fixed

- **certbot:** on trixie the DigitalOcean DNS plugin is now pip-pinned to the apt
  certbot version instead of installing the latest release; 5.8.0 requires
  `cryptography>=47`, which pip cannot install over Debian's packaged 43.0.0.
- **node:** the per-user nvm clone no longer initialises nvm's test-fixture
  submodule, which on older tags (<= 0.40.3) points at an SSH URL and failed the
  converge on hosts without an SSH agent or GitHub key.

## [6.2.0] - 2026-08-06

### Added

- **certbot:** per-plugin DNS propagation wait, passed as
  `--dns-<plugin>-propagation-seconds` on certificate creation:
  `certbot_digitalocean_dns_propagation_seconds` (default `10`, matching the
  upstream plugin default) and `certbot_cloudflare_dns_propagation_seconds`
  (default `30`, raised from the upstream 10s which is too short for
  Cloudflare). Existing certificates are updated too, so the value also
  applies to renewals of already-issued certificates — via `certbot
  reconfigure` on trixie, or by editing the renewal config directly on
  bookworm (whose certbot predates `reconfigure`).

## [6.1.0] - 2026-08-05

### Added

- **certbot:** new `dns-cloudflare` mode — DNS-01 validation via a Cloudflare
  API token (`certbot_cloudflare_dns_token`, scoped to Zone → DNS → Edit on
  the certificates' zones). Standalone like `dns-digitalocean`: it only issues
  certificates — order the role before the webserver role and use `deploy_hook`
  to reload the webserver on renewal.

## [6.0.0] - 2026-07-20

### Added

- **meta:** custom ansible-lint rule `loop-var-in-name`
  (`.config/ansible-lint-rules/`) failing the lint gate when a task's name
  references its own loop variable — names are templated before the loop, so
  such names always emit an "'item' is undefined" template warning at run
  time, which molecule never fails on.
- **node:** optional tj/n version manager (`node_version_manager: n`): extra
  Node versions cached machine-wide from official nodejs.org builds
  (`node_n_versions`, with per-version global packages and pruning of
  unlisted versions), used via `n --offline run`/`n --offline exec` while
  the system Node stays the default. n itself is a single script pinned by
  tag and sha256 — no hosted install scripts.
- **php:** new consolidated role replacing `php_repo_sury`, `php_cli`,
  `php_fpm`, `composer` and `new_relic`: one required `php_version` (8.1–8.5,
  validated), feature switches (`php_fpm`/`php_composer` default on,
  `php_new_relic` default off; CLI always installed) and extensions by name
  (`php_extensions: [curl]`) that follow version bumps automatically. Config
  is applied as `conf.d/99-ansible.ini` drop-ins over the untouched stock
  `php.ini`, so upstream config changes flow through package upgrades.
  Changing `php_version` stops, purges and de-configures superseded versions
  (`php_remove_other_versions`), and hosts converged by the old roles get the
  stock `php.ini` restored once; both paths are exercised by a dedicated
  molecule `upgrade` scenario. Also new: sessions moved off the `/tmp`
  fallback to `/var/lib/php/sessions` with strict-mode/httponly hardening and
  optional per-pool session directories, and opcache tuning that was
  previously unavailable (preloading, tracing JIT, interned strings buffer,
  secured file cache). Migration guide: `docs/migrating-v6.md`.
- **phpbu:** an uninstall entrypoint (`import_role: … tasks_from: remove`)
  removing the cron entry, phar, config, data/log directories and the `phpbu`
  user, with its own molecule scenario proving removal converges and is
  idempotent. (#127)
- **env_file:** new role replacing `dotenv` and `environment`: one
  `env_file_list` whose items render `NAME=value` files (mapping `vars`,
  names verbatim, values shell-quoted, `ansible_managed` header) with
  `group` defaulting to the owner and `mode` to `0644`; the file-level
  `export: true` flag renders `export NAME=value` profile scripts instead.
  See `docs/migrating-v6.md`. (#136)
- **aws:** new consolidated role replacing `aws_cli` and `aws_config`:
  `aws_cli_install` (default true) gates the CLI, Session Manager plugin and
  bash completion install, so config-only (instance-profile/SSO) hosts work
  with `aws_cli_install: false`. The Session Manager plugin now defaults to
  off (`aws_cli_ssm_install: false`). Per-user config uses `aws_config`'s
  multi-profile shape, generalised: every profile key besides the credential
  pair renders verbatim into `~/.aws/config` (`region`, `output`, `role_arn`,
  `source_profile`, `sso_*`, …) and credentials entries are emitted only for
  profiles carrying `access_key_id`, with the paired key asserted.
  Prerequisites are scoped to the paths that need them (unzip/gnupg to the
  CLI install, acl to the per-user config). Migration guide:
  `docs/migrating-v6.md`.

### Changed

- **certbot:** **BREAKING** — `apache2_ssl_vhosts` is renamed to
  `certbot_apache2_ssl_vhosts`, following the role-prefix naming convention,
  and now defaults to `apache2_vhosts` (falling back to `[]`), so apache mode
  reuses the apache2 role's vhost list unless overridden.
  See `docs/migrating-v6.md`.
- **chrome:** the internal chromedriver registers/facts gain the `chrome_`
  prefix (no user-facing variables changed).
- **stripe_cli:** the CLI is installed from Stripe's GPG-signed apt repository
  (`packages.stripe.dev`, key managed by `apt_keys`) instead of an unverified
  `.deb` downloaded from GitHub releases. Version pinning via
  `stripe_cli_version` is unchanged (the repository retains every release).
- **redis:** the `Restart Redis` handler is renamed `Restart redis`, matching
  the lowercase handler naming used by every other role.
- **meta:** ansible-lint moves from the `shared` profile to the strictest
  `production` profile, and `var-naming[no-role-prefix]` is no longer skipped,
  so role variables must carry the role-name prefix.
- **phpbu:** molecule prepare uses the new `php` role instead of
  `php_repo_sury` plus manual package installs.
- **phpbu:** fail fast with a clear error if PHP is not installed, and
  install the cron package for the crontab entry.
- **phpbu:** the README documents the role variables and the playbook-relative
  `templates/phpbu/phpbu.xml` contract, and points at GitHub for releases
  (phar.phpbu.de is dead). (#127, #137)
- **phpbu:** **BREAKING** — the phar is upgraded to 6.0.33 and its GPG
  signature is now verified against the signing key shipped with the role
  (`GOODSIG` required, so an expired or wrong key fails loudly — same
  mechanism as aws_cli); upstream recommends signature-verified installs and
  has disabled `--self-update`. The install is pinned by a single
  `phpbu_version` variable, replacing `phpbu_phar_url`,
  `phpbu_phar_checksum` and `phpbu_schema_url`. See `docs/migrating-v6.md`.
  (#127)
- **chrome:** fail fast with a clear error if Node.js (npx) is not installed.
- **symfony_params:** the README documents the role variables and the
  playbook-relative `templates/symfony-params/` contract. (#137)
- **meta:** `make test` and CI run every molecule scenario a role ships
  (`molecule test --all`); `make test` accepts `SCENARIO=<name>`.
- **meta:** all v6.0.0 breaking changes are collected in one migration guide,
  `docs/migrating-v6.md`, which absorbs `docs/migrating-php-roles.md`.
- **pgsql:** **BREAKING** — consolidated with `pgsql_client` behind a
  `pgsql_mode` switch (`server`, the default, or `client`), and all
  `postgres_*` variables renamed to `pgsql_*`. The colliding
  `postgres_default_packages` (server+client packages in `pgsql`, client
  packages in `pgsql_client`) is split into `pgsql_server_packages` and
  `pgsql_client_packages`; `pgsql_locale` is decoupled from base's
  `system_default_locale` (same `en_GB.UTF-8` effective default); the dead
  `Restart postgres` handler and the unreachable
  `remove-postgres.yml`/`remove-postgres-client.yml` task files are removed.
  See `docs/migrating-v6.md`. (#128)
- **pgsql:** **BREAKING** — server mode drops PostgreSQL 12/13 and supports
  15–18 (16 newly accepted); the per-version config templates — identical
  for 15/17/18 — are unified into one `postgresql.conf.j2`/`pg_hba.conf.j2`.
  New tunables: `pgsql_work_mem` (4MB), `pgsql_maintenance_work_mem` (256MB,
  sized for the new baseline), `pgsql_random_page_cost`,
  `pgsql_wal_compression`, `pgsql_timezone` (replaces the hardcoded
  Europe/London `timezone`/`log_timezone`, same default) and
  `pgsql_io_method` (rendered on 18+ only, stock `worker`). Changed
  defaults, deliberately fleet-tuned for SSD/NVMe hosts: the memory baseline
  moves from 2GB to 4GB RAM (`pgsql_shared_buffers` 512MB → 1GB,
  `pgsql_effective_cache_size` 1GB → 2GB), `pgsql_random_page_cost` is 1.1
  (stock 4.0 models spinning disks — query plans can shift, generally for
  the better), and `pgsql_wal_compression` is `lz4` (stock off; compresses
  WAL full-page images, safe on existing clusters as it only affects newly
  written WAL). The README gains a per-variable tuning guide. (#128)
- **base:** **BREAKING** — the remaining unprefixed variables are renamed
  with a `base_` prefix (`system_locales`, `system_default_locale`,
  `system_timezone`, `system_packages`, `dns_primary_nameserver`,
  `dns_secondary_nameserver`, `default_users`, `users`, `local_hostnames`,
  `known_hosts`, `ssh_extra_user_groups`, `ssh_allow_tcp_forwarding` →
  `base_<same>`). Rename table in `docs/migrating-v6.md`. (#139)
- **exim4:** **BREAKING** — `mailname` is renamed to `exim4_mailname`. See
  `docs/migrating-v6.md`. (#139)

### Removed

- **mysql:** **BREAKING** — the deprecated `mysql_innodb_log_file_size` and
  `mysql_innodb_log_files_in_group` variables are removed and now silently
  ignored; set `mysql_innodb_redo_log_capacity` (size × group) instead. See
  `docs/migrating-v6.md`.
- **rabbitmq:** the unused `Restart rabbitmq` handler — nothing in the role
  notifies it and no task writes config that would need a restart.
- **tasks:** **BREAKING** — the shared task-file pseudo-role (`roles/tasks/`)
  is removed. `add-key.yml` was superseded by the `apt_keys` role, and
  `secure-vars.yml` had been non-functional since the FQCN conversion (#87)
  dropped the `path` argument from its `stat` task. See `docs/migrating-v6.md`.
- **apt_keys:** **BREAKING** — the yarn keyring is removed from the manifest
  (the yarn apt repo is no longer used); the `node` role deletes
  `/etc/apt/keyrings/yarn-repo.gpg` from hosts on converge.
- **yarn:** **BREAKING** — the role is removed; the `node` role installs the
  pinned Yarn classic via npm (`node_yarn_enabled`) and removes the frozen
  dl.yarnpkg.com apt repo, its keyring and the apt package on converge. See
  `docs/migrating-v6.md`.
- **nvm:** **BREAKING** — the role is removed, absorbed by `node`
  (`node_version_manager: nvm`, `nvm_config` → `node_nvm_config`,
  `nvm_version` → `node_nvm_version`). nvm is no longer installed by piping
  the hosted install script to bash: each user's `~/.nvm` is a git clone at
  the pinned tag and the `.bashrc` init lines are a role-managed block. See
  `docs/migrating-v6.md`.
- **node:** **BREAKING** — corepack support (`node_corepack_enable`) is
  removed: the Node.js TSC voted to stop distributing corepack (gone from
  Node 25+) and it downloads package-manager binaries at run time. Package
  managers are now explicit pinned npm installs (`node_yarn_*`,
  `node_pnpm_*`, `node_npm_version`) and stale corepack shims are cleaned up
  on converge. Switching `node_version` now removes NodeSource repos for
  other majors. See `docs/migrating-v6.md`.
- **php_repo_sury, php_cli, php_fpm, composer, new_relic:** **BREAKING**
  removed, replaced by the consolidated `php` role. Variables are renamed or
  collapsed (`php_` prefix throughout, e.g. `newrelic_key` →
  `php_newrelic_key`, `composer_global_packages` →
  `php_composer_global_packages`, per-SAPI duplicates merged, `php_packages`
  → `php_extensions` without the `phpX.Y-` prefix), PHP 7.4/8.0 support is
  dropped, `php.ini`/`php-fpm.conf` are no longer templated, the New Relic
  agent is no longer installed unconditionally, and `php_repo_sury`'s
  `remove-php.yml` entrypoint is gone. See `docs/migrating-v6.md`.
- **mailhog:** **BREAKING** — the role is removed; use `mailpit` instead. Converging
  `mailpit` removes a legacy MailHog install (stock paths) before starting Mailpit,
  since both bind SMTP 1025 and HTTP 8025. See `docs/migrating-v6.md`. (#130)
- **apache2:** **BREAKING** — dead `apache2_load_modules` and `apache2_conf`
  variables removed; they were used by no task, so nothing configured through
  them ever took effect. See `docs/migrating-v6.md`. (#138)
- **base:** **BREAKING** — dead `ssh_extra_conf_files` variable removed (used
  by no task) along with the unreachable `fix-prompt.yml` task file. See
  `docs/migrating-v6.md`. (#138)
- **dotenv, environment:** **BREAKING** — both roles are removed, replaced by
  the new `env_file` role. See `docs/migrating-v6.md`. (#136)
- **pgsql_client:** **BREAKING** — the role is removed, merged into `pgsql`
  as `pgsql_mode: client`. See `docs/migrating-v6.md`. (#128)
- **aws_cli, aws_config:** **BREAKING** — both roles are removed, replaced by
  the consolidated `aws` role. The flat `aws_cli_config` shape is gone — use
  `aws_config`'s multi-profile shape (`default_region` → per-profile
  `region`); the `aws_cli_*` install variables keep their names. See
  `docs/migrating-v6.md`.
- **rrsync:** **BREAKING** — the role is removed. rsync ships
  `/usr/bin/rrsync` since bookworm, so the role was reduced to installing
  rsync plus a redundant `/usr/local/bin/rrsync` symlink; `dbcd` installs
  rsync itself and resolves `rrsync` via PATH. See `docs/migrating-v6.md`.
  (#135)

### Fixed

- **base:** the "Restart cron" handler (notified on timezone changes) now
  restarts cron only when it is installed, instead of failing on images that
  ship without cron (e.g. Debian 13 DigitalOcean droplets); base does not
  install cron itself.
- **node, php:** looped task names no longer reference the loop variable
  (node's n-version assert; php's remove-other-versions tasks), which emitted
  an "'item' is undefined" template-error warning on every run.
- **certbot, dbcd, gpg:** READMEs rewritten to the standard variables-table
  format. dbcd's fixes the wrong variable name it documented (`dbcd_mode` →
  `dbcd_modes`), documents `dbcd_server_user`/`dbcd_data_dir`, and corrects the
  consumer-mode requirements (`dbcd_consumer_user` + `dbcd_known_hosts`, not
  `dbcd_client_user`).
- **base, git, supervisor:** READMEs document the previously missing
  `base_use_backports`, `base_config_dhclient` and `git_use_backports`
  variables, and the `supervisor_crashmail_*` settings required when
  `supervisor_crashmail_enable` is on.
- **meta:** the README role table no longer lists the long-removed `ant` role,
  and AGENTS.md matches reality (READMEs use a `Variable` column, `meta/main.yml`
  added to the role-structure diagram).
- **phpbu:** `phpbu_cron_time` now defaults to daily at 02:30, so the role
  converges on stock defaults instead of erroring; the phar and XSD are no
  longer re-downloaded on every run (the install is skipped entirely while
  the pinned version is already in place). (#127)
- **cron:** install the cron package instead of assuming the host provides it.
- **sudo:** install the sudo package (which provides the visudo validator)
  instead of assuming the host provides it.
- **ssl:** install openssl and ssl-cert (provides the ssl-cert group) instead
  of assuming the host provides them.
- **pgsql:** install locales (for locale generation) and acl (for
  become_user postgres) instead of relying on the base role.
- **nvm:** install curl (fetches the installer) and acl (for unprivileged
  become) instead of relying on the base role.
- **aws_cli, aws_config:** install acl for the unprivileged per-user config
  tasks instead of relying on the base role (aws_config intentionally still
  does not install the AWS CLI).
- **php:** the composer tasks install curl instead of assuming the host
  provides it.
- **mailpit:** install tar and gzip for the release unarchive instead of
  assuming the image provides them.
- **dbcd:** server mode installs rsync (which ships rrsync since bookworm)
  and creates the ssh-users group instead of relying on the rrsync and base
  roles.
- **aws_cli:** **BREAKING** — replace the wrapped `ecgalaxy.aws_cli` role with a
  first-party install. The external role verified downloads against a GPG key that
  expired in 2023 (gpg still exits 0, so the check was theatre); the role now ships
  AWS's current signing key, requires `GOODSIG` (an expired key fails loudly), pins
  the CLI and Session Manager plugin versions with checksums, supports arm64, and
  installs its own `unzip`/`gnupg` prerequisites. The `ecgalaxy.aws_cli` entry is
  gone from `requirements.yml`, and the external `awscli_*` variables are replaced
  by `aws_cli_*` equivalents (see the role README and `docs/migrating-v6.md`). (#129)

## [5.2.0] - 2026-07-14

### Added

- **pgsql:** support PostgreSQL 17 and 18: config templates for both majors,
  accepted by the `postgres_version` validation and exercised by the molecule
  scenario (bookworm converges 15, trixie 18). The 15 template's hardcoded
  `cluster_name` and `lc_*` values are re-templated on `postgres_version` /
  `postgres_locale`, matching the 13 template (identical rendering on default
  locale). (#141)
- **mailpit:** new role installing [Mailpit](https://github.com/axllent/mailpit), the
  maintained MailHog successor (same default ports: SMTP 1025, web UI/API 8025), with
  a pinned version, per-architecture sha256 checksums (amd64/arm64), a correctly-moded
  systemd unit, and a daemon-reloading restart handler. Replaces the deprecated
  `mailhog` role. (#130)

### Fixed

- **nginx, apache2, supervisor, rabbitmq, exim4:** the roles now explicitly enable
  and start their services instead of relying on Debian's start-on-install policy
  and config-change handlers, so a re-run recovers a stopped or disabled unit. (#132)
- **chrome:** system dependencies now use the t64 package names on trixie instead of
  relying on virtual-package resolution, and the target version is resolved from the
  Chrome for Testing channel data before installing, so the browser is only downloaded
  when the installed version differs (previously `npx @puppeteer/browsers` ran on
  every play, and a stable promotion between runs broke idempotence).
  Same for chromedriver. (#133)
- **mysql:** removed the undefined `{{ item }}` reference from the looped
  root-user-removal task name, fixing the "'item' is undefined" template warning
  emitted on every run.
- **apt_keys:** same fix for two looped task names in the Molecule verify playbook.
- **certbot:** apache mode now works standalone: the role ships the `Restart apache2`
  handler it notifies, defaults `apache2_ssl_vhosts` to `[]`, and documents the
  variable and its playbook-relative `templates/apache2/vhosts/` contract. (#124)
- **exim4:** include the mailname in `dc_other_hostnames` so aliased local mail
  (e.g. postmaster→root, qualified with `/etc/mailname`) stays routeable when the
  mailname differs from the sender hostname. (#126)
- **pgsql:** `postgres_version` is now documented as required and validated
  against the majors the role ships config templates for (12, 13, 15), failing
  early with a clear message instead of a template-not-found error. The
  `postgres_version` requirement is also documented for `pgsql_client`. (#128)
- **nvm, node:** the corepack-enable and nvm global-package tasks reported changed on
  every run; they now probe the existing shims/packages first, so converges with those
  options enabled are idempotent. The nvm installer is bumped to v0.40.5 and the
  README no longer references a nonexistent archive checksum. (#131)

### Changed

- **do_agent:** the tasks file is renamed from `main.yaml` to `main.yml`, matching
  every other role. Internal only — Ansible loads either extension. (#139)
- **nginx, apache2, sudo:** document the playbook-relative template contract —
  the `src` entries of `nginx_conf`/`nginx_snippets`/`nginx_vhosts`,
  `apache2_vhosts`, and `sudo_additional_config` resolve to `templates/<role>/...`
  directories next to the consuming playbook. (#137)
- **yarn:** document that the `node` role must be ordered before `yarn`, because
  the Yarn deb's `nodejs` dependency is otherwise satisfied by Debian's distro
  Node.js rather than the NodeSource build. (#134)

### Deprecated

- **mailhog:** upstream is archived/unmaintained, the binary download is unverified
  and amd64-only. Use the new `mailpit` role instead; `mailhog` will be removed in the
  next major release. (#130)

## [5.1.0] - 2026-07-14

### Added

- **meta:** Molecule test infrastructure (systemd-enabled bookworm/trixie test images
  on GHCR, shared base config, changed-role CI detection with a weekly full matrix,
  `make test ROLE=<name>`) and pilot scenarios for the `mysql` and `git` roles. See
  `docs/testing.md`.
- **mysql:** optional `mysql_root_password_salt` and per-user `salt` (exactly 20
  characters). Without a salt the caching_sha2_password hash cannot be compared, so
  the root-password and user tasks reported changed on every run; providing one makes
  them idempotent.
- **meta:** Molecule scenarios for the web stack roles: `nginx`, `apache2`, `ssl`,
  `certbot`, and `php_repo_sury`.
- **meta:** Molecule scenarios for the PHP stack roles: `php_cli`, `php_fpm`,
  `composer`, `phpbu`, `new_relic`, and `symfony_params`.
- **meta:** Molecule scenarios for the data service roles: `pgsql`, `pgsql_client`,
  `redis`, `rabbitmq` (bookworm only), `supervisor`, and `mailhog`.
- **meta:** Molecule scenarios for the tooling roles: `node`, `nvm`, `yarn`, `chrome`,
  `stripe_cli`, and `gpg`.
- **meta:** Molecule scenarios for the system config roles: `cron`, `sudo`, `dotenv`,
  `environment`, `apt_keys`, `rrsync`, and `exim4`.
- **meta:** Molecule scenarios for the cloud and heavy roles: `base`, `aws_cli`,
  `aws_config`, `do_agent`, and `dbcd` — every role in the collection now has one.
- **base:** `base_hosts_unsafe_writes` (default `false`) writes `/etc/hosts` in place
  for containers, where the bind mount breaks the default atomic rename.

### Fixed

- **do_agent:** refresh the apt cache after adding the repository; the install task's
  `cache_valid_time` treated the pre-repo cache as fresh, so a first install failed
  with `No package matching 'do-agent'`. Same fix the other repo roles received in
  v4.0.2.
- **base:** the default locale is written through the `/etc/default/locale` symlink
  the locales package creates; without `follow` the template replaced the symlink on
  the run after a fresh install, so the role was never idempotent on first provision.
- **aws_cli:** the role now creates `/etc/bash_completion.d` instead of assuming
  another package has installed it.

- **nvm:** version installs and the default alias reported changed on every run; they
  now detect the existing state. The installer's `creates:` guard checked the wrong
  user's home directory (and would have blocked nvm upgrades); the version check
  alone now guards it.
- **stripe_cli:** the version check probed `/usr/local/bin/stripe`, but the package
  installs `/usr/bin/stripe`, so the deb was re-downloaded on every run.
- **chrome:** `unzip` joined `chrome_system_dependencies` — `@puppeteer/browsers`
  cannot extract the chrome archive without it.
- **rrsync:** the symlink now points at `/usr/bin/rrsync`; since bookworm, rsync ships
  the binary there and no longer includes the doc-scripts copy the role linked to, so
  the role failed on every supported release.

- **apache2:** the `apache2_env_vars` default was a list, which broke the role's own
  envvars template (it iterates `.items()`); the default is now `{}`.
- **composer:** `composer_global_packages` entries failed because the composer module
  rejects arguments embedded in the command string; the task now uses the `arguments`
  and `global_command` parameters.
- **phpbu:** the phar and schema are fetched from GitHub; `phar.phpbu.de` fails its
  TLS handshake and `schema.phpbu.de` no longer resolves, so the role could not
  converge. The pinned version and checksum are unchanged.

- **mysql:** probe the root auth plugin with a fixed dummy password (the 1524 plugin
  error precedes password verification) so Ansible's `no_log` censoring can never
  rewrite the error message. Previously, when the real root password value appeared in
  the message text, the plugin name was masked and detection never fired, failing the
  role on the very error it was meant to handle.

## [5.0.0] - 2026-07-13

### Added

- **mysql:** `mysql_login_unix_socket` variable (default `/var/run/mysqld/mysqld.sock`);
  all role logins now connect via the unix socket so they always run as
  `root@localhost`.

### Fixed

- **mysql:** temporarily enable `mysql_native_password` (drop-in config + restart) when
  root still authenticates with it after a 5.x upgrade, migrate managed accounts to
  `caching_sha2_password`, then remove the drop-in and restart. Previously the role
  failed outright on MySQL 8.4, where the plugin is disabled by default. Accounts not
  listed in `mysql_users` remain on the disabled plugin once the drop-in is removed.
- **mysql:** remove legacy `root@'127.0.0.1'` and `root@'::1'` rows left over from 5.x
  installs; their grants break after upgrades and the default TCP login could match one
  of them, failing the role with `SELECT command denied to user 'root'@'localhost'`.
  `root@localhost` is the canonical superuser.

### Changed

- **base:** **BREAKING** — user authorized keys are now exclusive: any key present on
  the server that is not listed in the user's `authorized_keys` is removed.
- **dbcd:** **BREAKING** — server authorized keys are now exclusive: any key on the
  `dbcd_server_user` account not in `dbcd_server_client_public_key` /
  `dbcd_server_consumer_public_keys` is removed.
- **mysql:** the tuning config now sets `innodb_redo_log_capacity` (new variable
  `mysql_innodb_redo_log_capacity`, default `256M` — the same effective capacity as the
  old defaults) instead of the InnoDB parameters deprecated since MySQL 8.0.30. Also
  drop the obsolete `ib_logfile` deletion on fresh installs.

### Deprecated

- **mysql:** `mysql_innodb_log_file_size` and `mysql_innodb_log_files_in_group` — still
  honoured if set (redo capacity is derived as `size × group`, overriding
  `mysql_innodb_redo_log_capacity`), but they will be removed in a future major
  release; switch to `mysql_innodb_redo_log_capacity`.

## [4.0.3] - 2026-07-03

### Fixed

- **pgsql, pgsql_client, nginx, mysql, rabbitmq, yarn, new_relic, php_repo_sury, base:**
  run the post-repo-add apt cache refresh *after* the legacy `.list` cleanup instead of
  before it. On hosts still carrying a stale legacy source, the v4.0.2 refresh ran
  `apt-get update` while the conflicting file was still present, crashing with
  `Conflicting values set for option Signed-By` before the cleanup could remove it.
- **aws_cli:** stop leaking per-user AWS credentials in playbook output. The
  `Per-user config` loop used `with_items`, so Ansible printed each item's full
  dict — including `access_key_id` and `secret_access_key` — in the `included:`
  task line. A `loop_control` label now shows only the user name.

## [4.0.2] - 2026-06-26

### Changed

- **meta:** bump `actions/setup-python` to v6.3.0 (was v6.2.0) and pin it with the full
  `#.#.#` version in the SHA comment for consistency with the other workflow actions.

### Fixed

- **pgsql, pgsql_client, nginx, mysql, redis, rabbitmq, node, yarn, new_relic,
  php_repo_sury, base:** refresh the apt cache immediately after adding a third-party
  repository so freshly added repos are visible to the install step. The
  `deb822_repository` module does not update the cache, and the following install task's
  `cache_valid_time` could treat the cache refreshed seconds earlier (before the repo
  existed) as fresh and skip the update, producing errors such as
  `No package matching 'postgresql-15' is available` on first provision. The new refresh
  runs only when the repository file changes.

## [4.0.1] - 2026-06-24

### Fixed

- **mysql, rabbitmq, node, new_relic, nginx, pgsql, pgsql_client, yarn, php_repo_sury,
  base:** legacy apt-source cleanup now removes stale `.list` files whose repository URL
  is not at the start of the line. The `find`/`contains` filter defaulted to anchored
  matching (`re.match`), so source files left by pre-key-centralization installs were
  never deleted, producing `Conflicting values set for option Signed-By` errors during
  `apt-get update`. Added `read_whole_file: true` to the legacy-source `find` tasks.

## [4.0.0] - 2026-06-15

### Fixed

- **node:** refresh the NodeSource repository signing key; the previous copy used a
  SHA1-bound signature rejected by Debian trixie's apt (disallowed since 2026-02-01). The
  current upstream key verifies on both bookworm and trixie
- **new_relic:** refresh the New Relic repository signing key to the current `2DAD550E`
  key; the previous `548C16BF` key used SHA1-bound signatures rejected by trixie and no
  longer matches the key signing the repository's `Release`

### Added

- **apt_keys:** new role that installs every collection-managed apt repository signing
  key from a single manifest (`apt_keys_keyrings`) to `/etc/apt/keyrings/`; declared as a
  meta dependency by `base` and every repo role so keys are refreshed before any
  `apt-get update` (including `base`'s initial cache update), removing the need for manual
  per-playbook key fixes when a key has changed
- **meta:** scheduled `key-check` workflow and `scripts/check_apt_keys.py` that warn 30
  days before a signing key expires, fail on revoked/expired keys, and verify each key
  still validates its repository on Debian bookworm and trixie (catching upstream
  revocation, rotation, and signature policy failures); alerts post to Slack via a
  `SLACK_WEBHOOK_URL` secret, and `make check-keys` runs the same checks locally

### Changed

- **apt_keys, nginx, mysql, redis, yarn, php_repo_sury, node, rabbitmq, new_relic,
  do_agent, pgsql, pgsql_client:** BREAKING repository signing keys now install to
  `/etc/apt/keyrings/` (was `/usr/share/keyrings/`) and are managed centrally by the new
  `apt_keys` role; each repo role now depends on `apt_keys`
- **rabbitmq:** BREAKING migrate from the retired `www.rabbitmq.com/debian` repository (no
  longer served) to RabbitMQ's official `deb1.rabbitmq.com` repositories (`rabbitmq-erlang`,
  with its Erlang packages pinned, and `rabbitmq-server`), both signed by the Team RabbitMQ
  key; the suite is now the distribution codename

### Removed

- **nginx, mysql, redis, yarn, php_repo_sury:** BREAKING remove the per-role `add-key.yml`
  task files and their `Manage repo key` / `Import key task` tasks; key installation now
  happens in the `apt_keys` dependency
- **nginx:** remove the unused `fix-key.yml` expired-key workaround

## [3.0.0] - 2026-06-12

### Added

- **redis:** add `redis_version` to optionally pin a major or major.minor line (e.g.
  `8` or `7.4`) via an apt preferences file; empty (the default) installs the latest
- **redis:** add `redis_bind`, `redis_maxmemory`, `redis_maxmemory_policy`, and
  `redis_password` variables, written to an Ansible-managed `/etc/redis/redis-ansible.conf`
  that is included from the packaged `redis.conf`; the service is now restarted when
  the configuration changes

### Changed

- **redis:** BREAKING install Redis from the official `packages.redis.io` APT repository
  via `deb822_repository` (with the signing key shipped in the role) instead of the
  distribution's own repository, and explicitly enable and start the service
- **redis:** BREAKING bind to localhost (`127.0.0.1 -::1`) by default

## [2.0.1] - 2026-06-12

### Fixed

- **pgsql:** use the canonical `login_db` parameter for `postgresql_user`,
  `postgresql_schema`, `postgresql_privs`, and `postgresql_ext` tasks, replacing the
  deprecated `db`/`database` aliases (slated for removal in `community.postgresql` 5.0.0)

## [2.0.0] - 2026-06-12

### Added

- **pgsql:** add `postgres_schemas` variable to create schemas, and
  `schema`/`target_roles` keys in `postgres_privs` for schema-scoped and
  default-privilege grants
- **pgsql:** add `postgres_become_user` variable (default `postgres`) to configure the
  system user that database operations run as

### Changed

- **yarn:** update the bundled Yarn APT repository signing key
- **base, do_agent, mysql, new_relic, nginx, node, pgsql, pgsql_client,
  php_repo_sury, yarn:** stop using the deprecated `ansible.builtin.apt_repository` module
  (slated for removal in ansible-core 2.25). Repositories are now configured with
  `deb822_repository`, and these roles install the `python3-debian` package the
  new module requires. Stale `.list` files left by the old module are removed on the next
  run so apt no longer warns about duplicate sources.
- **chrome:** drop the deprecated `ansible.builtin.apt_repository` task that removed the
  Google Chrome repository during system-chrome cleanup.
- **rabbitmq:** replace the deprecated `ansible.builtin.apt_key` and `apt_repository` with
  a `/usr/share/keyrings` key and a `signed-by` `deb822_repository`.
- **tasks:** replace the deprecated `ansible.builtin.apt_key` in the shared `add-key`
  helper with a copy into `/etc/apt/trusted.gpg.d` (the `key_path` interface is unchanged).
- **mysql:** **BREAKING** switch from the deprecated `community.mysql` collection to the
  renamed `ansible.mysql` collection. Consumers of `tborealis.roles` must now install the
  `ansible.mysql` collection.

### Fixed

- **php_cli, php_fpm:** accept an unquoted YAML version (e.g. `php_version: 8.1`
  parsed as a float) in the supported-version check by coercing to a string before
  comparison

## [1.0.0] - 2026-06-11

### Added

- Initial release of the `tborealis.roles` collection: roles for provisioning local and
  production Debian/Ubuntu environments.
- **meta:** SemVer release policy, `CHANGELOG.md`, tag-triggered GitHub Actions release
  workflow, and a per-PR changelog gate.
