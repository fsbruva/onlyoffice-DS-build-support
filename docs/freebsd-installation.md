# ONLYOFFICE Docs – FreeBSD Installation and Configuration

This guide covers the installation and initial configuration of ONLYOFFICE Docs Community Edition on FreeBSD using the `www/onlyoffice-documentserver` port.

It includes service configuration, nginx integration, secure-link configuration, Nextcloud integration, JWT authentication, network configuration, and security recommendations.

This document assumes a default installation, with `PREFIX=/usr/local`. If using a custom `PREFIX`, adjust the paths in this guide accordingly.

## 1. Configuration files

The primary configuration file is:

```text
/usr/local/etc/onlyoffice/documentserver/local.json
```

The `local.json` file contains local configuration overrides. Default configuration values are supplied in `default.json`.

**Do not edit `default.json` directly.** It is managed by the package and may be replaced during an upgrade. Put local configuration changes in `local.json` instead.

The port also installs a `local.json.sample` file as a reference for the initial configuration. Its structure reflects the configuration sections and settings supplied by the port.

Other configuration files are installed under:

```text
/usr/local/etc/onlyoffice/documentserver/
```

These include nginx and supervisord configuration files, as well as other application-specific configuration.

### Protect local.json

The `local.json` file contains several application secrets, including JWT authentication credentials, encryption passwords, and the filesystem storage secure-link secret.

The port installs this file with the following ownership and permissions:

```text
-rw-r-----  onlyoffice  onlyoffice  local.json
```

These permissions allow the file owner and group to read the configuration while preventing access by other local users.

**Preserve the installed ownership and permissions when editing or restoring `local.json`.** Do not make the file world-readable (for example, with `chmod 644`).

If restoring the configuration from a backup or replacing the file manually, verify its ownership and permissions:

```sh
chown onlyoffice:onlyoffice /usr/local/etc/onlyoffice/documentserver/local.json
chmod 640 /usr/local/etc/onlyoffice/documentserver/local.json
```

Additional recommendations:

- Back up `local.json` before making configuration changes.
- Protect backups with appropriate filesystem permissions.
- Do not include `local.json` in publicly accessible backups or repositories.
- Remove or redact secrets before attaching configuration files to bug reports or support requests.
- Avoid sharing JWT, OpenPGP, AES, or secure-link secrets with other administrators unless necessary.

## 2. Enable and start services

Enable the required services in `/etc/rc.conf`:

```sh
nginx_enable="YES"
supervisord_enable="YES"
```

ONLYOFFICE Docs Community Edition 9.4.0 and later does not require an external PostgreSQL or MySQL database or RabbitMQ service.

### Configure supervisord

ONLYOFFICE uses supervisord to manage its background services.

Edit `/usr/local/etc/supervisord.conf` and add the following include directive:

```ini
[include]
files = /usr/local/etc/onlyoffice/documentserver/supervisor/*.conf
```

If an `[include]` section already exists, add the `files` directive to that section rather than creating a duplicate.

Start supervisord:

```sh
service supervisord start
```

## 3. Configure nginx

ONLYOFFICE supplies nginx configuration files for HTTP and HTTPS deployments.

Choose the configuration appropriate for your deployment. **Do not include both files indiscriminately.**

### HTTP deployment

Add the following to `/usr/local/etc/nginx/nginx.conf`:

```nginx
include /usr/local/etc/onlyoffice/documentserver/nginx/ds.conf;
```

### HTTPS deployment

For deployments where nginx terminates TLS, use:

```nginx
include /usr/local/etc/onlyoffice/documentserver/nginx/ds-ssl.conf;
```

Review and customize the selected configuration before starting nginx. In particular, check:

- The `listen` directives and port assignments.
- TLS certificate and private key paths for HTTPS.
- Server names and hostname configuration.
- Any site-specific reverse proxy settings.
- The upstream address and port used to reach the ONLYOFFICE docservice.

The supplied configuration files provide a starting point for a working deployment and may require adjustments to match your network and nginx configuration.

### Static gzip support

Starting with ONLYOFFICE Docs 10.0.0, static gzip compression is enabled by default in the generated nginx configuration.

The nginx installation must include the `ngx_http_gzip_static_module`. In the FreeBSD nginx port, this is provided by the `HTTP_GZIP_STATIC` option.

Check whether the module is available:

```sh
nginx -V 2>&1 | grep -c http_gzip_static_module
```

A result of `1` indicates that the module is present.

Without this module, nginx will reject the configuration containing `gzip_static on;`.

Static gzip directives are re-enabled in `ds-docservice.conf` whenever `documentserver-static-gzip` or `documentserver-generate-allfonts` runs, including during package upgrades.

If you need to disable static gzip permanently, remove the `gzip_static` directives from `ds-docservice.conf`. Merely commenting them out or setting them to `off` is not sufficient because the utility scripts may restore them.

### Configure the secure-link secret

ONLYOFFICE uses a shared secure-link secret to validate secure links between its application services and nginx.

The filesystem storage secure-link secret is configured at:

```text
storage.fs.secretString
```

within the `storage` configuration section of `local.json`:

```json
"storage": {
  "name": "storage-fs",
  "fs": {
    "secretString": "verysecretstring"
  }
}
```

The corresponding nginx configurations use the `secure_link_secret` directive.

The port provides the following utility to generate and synchronize this secret:

```sh
documentserver-update-securelink
```

**Run this utility once during initial configuration.**

The utility is responsible for generating and updating the secure-link secret in the packaged nginx configuration files (`ds.conf` and `ds-ssl.conf`) and `local.json` in their default locations.

It does not configure JWT authentication or the separate OpenPGP and AES encryption secrets.

If you maintain custom copies of the nginx configuration files or use alternate configuration paths, the utility will not update those copies. Ensure that their `secure_link_secret` values are synchronized manually.

### Start nginx

After completing the configuration:

```sh
service nginx start
```

## 4. Install ONLYOFFICE plugins

Plugin installation requires internet access.

Install or update the default plugin collection using:

```sh
/usr/local/bin/documentserver-pluginsmanager \
    --update=/usr/local/www/onlyoffice/documentserver/sdkjs-plugins/plugin-list-default.json
```

The plugin manager can also be used later to manage installed plugins, as can the graphical plugin manager in ONLYOFFICE editors.

## 5. Nextcloud integration (optional)

ONLYOFFICE Docs can be integrated with Nextcloud using the ONLYOFFICE app from the Nextcloud store.

Official integration documentation:

https://api.onlyoffice.com/editors/nextcloud

### Configure JWT authentication

JWT authentication is required by the ONLYOFFICE Nextcloud integration.

The port installs a `local.json` configuration file with the JWT settings already defined. Administrators should modify the existing values rather than add another configuration block.

Edit:

```text
/usr/local/etc/onlyoffice/documentserver/local.json
```

The relevant configuration is under `services.CoAuthoring`.

#### Generate and configure the JWT secret

Generate a strong JWT secret:

```sh
openssl rand -base64 48
```

Base64 encoding avoids potential problems with JSON and PHP character escaping.

Locate the `services.CoAuthoring.secret` section in `local.json`:

```json
"services": {
  "CoAuthoring": {
    "server": {
      "host": ""
    },
    "secret": {
      "browser": {
        "string": "JWTsecretstring"
      },
      "inbox": {
        "string": "JWTsecretstring"
      },
      "outbox": {
        "string": "JWTsecretstring"
      },
      "session": {
        "string": "JWTsecretstring"
      }
    },
```

Replace **all four** occurrences of `JWTsecretstring` with the same generated secret.

The resulting configuration must use the identical secret for browser, inbox, outbox, and session authentication.

#### Enable JWT authentication

In the same `services.CoAuthoring` section, locate the `token.enable` settings:

```json
"token": {
  "enable": {
    "browser": false,
    "request": {
      "inbox": false,
      "outbox": false
    }
  },
  "inbox": {
    "header": "Authorization"
  },
  "outbox": {
    "header": "Authorization"
  }
}
```

Change all three `false` values to `true`:

```json
"token": {
  "enable": {
    "browser": true,
    "request": {
      "inbox": true,
      "outbox": true
    }
  },
  "inbox": {
    "header": "Authorization"
  },
  "outbox": {
    "header": "Authorization"
  }
}
```

Save `local.json` and restart ONLYOFFICE:

```sh
service supervisord restart
```

Finally, configure the same JWT secret in the administrative settings of the ONLYOFFICE app in Nextcloud.

The secret configured in Nextcloud must match the secret configured in ONLYOFFICE.

Do not expose this secret publicly or commit it to version control.

### Other application secrets

The supplied `local.json` also contains secrets used by other ONLYOFFICE components. These are separate from JWT authentication and should not be changed as part of the Nextcloud JWT configuration.

#### OpenPGP password encryption

The following configuration sections contain passwords used by the OpenPGP-based password encryption and decryption mechanisms:

```json
"openpgpjs": {
  "_comment": "...#openpgp-protocol",
  "encrypt": {
    "passwords": ["PGPguardsecretstring"]
  },
  "decrypt": {
    "passwords": ["PGPguardsecretstring"]
  }
}
```

Keep the corresponding encryption and decryption values synchronized.

#### AES-256-GCM encryption

The following configuration contains the secret used by the AES-256-GCM encryption mechanism:

```json
"aesEncrypt": {
  "_comment": "...#aes-256-gcm-algorithm",
  "secret": "docpasswordsecretstring"
}
```

Preserve this secret when upgrading or restoring an existing installation.

Changing encryption secrets may affect the ability to decrypt previously encrypted data.

#### Filesystem storage secure-link secret

The filesystem storage configuration contains:

```json
"storage": {
  "name": "storage-fs",
  "fs": {
    "secretString": "verysecretstring"
  }
}
```

This secret is used for filesystem storage secure-link functionality and is managed by the `documentserver-update-securelink` utility described in Section 3.

Do not replace this value with the JWT secret.

### Allow connections to private network addresses

If Nextcloud and ONLYOFFICE are hosted on the same private network, Nextcloud may block connections to private IP addresses by default.

If necessary, allow these connections by adding the following entry to Nextcloud's `config/config.php`:

```php
'allow_local_remote_servers' => true,
```

### Configure internal and external hostname resolution

If Nextcloud and ONLYOFFICE use different internal and external addresses, or ONLYOFFICE is behind a reverse proxy, ensure that both servers resolve the ONLYOFFICE and Nextcloud hostnames to the appropriate addresses for their respective connections.

This may require entries in each server's `/etc/hosts` file or equivalent internal DNS records.

For example, consider a deployment with:

- ONLYOFFICE hosted on `x.x.x.A`.
- HTTPS terminating on the Nextcloud server at `x.x.x.B`.
- ONLYOFFICE serving HTTP on its backend address.
- The Nextcloud server proxying HTTPS requests to ONLYOFFICE.

On the ONLYOFFICE server:

```text
x.x.x.A   office       office.FQDN
x.x.x.B   nextcloud    nextcloud.FQDN
```

On the Nextcloud server:

```text
x.x.x.B   office       office.FQDN
x.x.x.B   nextcloud    nextcloud.FQDN
```

In this example, Nextcloud must resolve `office.FQDN` to the HTTPS endpoint at `x.x.x.B`, rather than directly to the ONLYOFFICE backend at `x.x.x.A`, which only serves HTTP.

Adjust the entries to match your network topology, reverse proxy configuration, and DNS setup. These are examples, not universal requirements.

## 6. Restrict service bind addresses (optional)

By default, ONLYOFFICE services may listen on wildcard addresses. Administrators who want to restrict access to specific network interfaces should review the following settings.

### Docservice

The docservice listens on port `8000` by default.

Its bind address is configured through `services.CoAuthoring.server.host` in `local.json`:

```json
"services": {
  "CoAuthoring": {
    "server": {
      "host": ""
    }
  }
}
```

Set the `host` value to an appropriate IPv4 or IPv6 address, for example:

```json
"server": {
  "host": "127.0.0.1"
}
```

Another example is IPv6 loopback:

```json
"server": {
  "host": "::1"
}
```

You can also specify a particular LAN address.

Leaving the value empty (`""`) retains the default wildcard/dual-stack binding behavior.

If docservice is restricted to a specific address, ensure that the nginx upstream proxy configuration (for example, `http-common.conf`) uses the matching address.

### Metrics service

The metrics service uses the following ports:

| Port | Protocol | Purpose |
|---|---|---|
| 8125 | UDP | Metrics |
| 8126 | TCP | Metrics |

**Neither endpoint provides authentication or TLS.** Keep these services bound to loopback or a trusted management interface unless remote access is explicitly required.

The metrics bind address can be controlled through the `DS_METRICS_HOST` environment variable passed to supervisord.

Add the following to `/etc/rc.conf`, selecting the appropriate address.

IPv4 loopback:

```sh
supervisord_env='DS_METRICS_HOST="127.0.0.1"'
```

IPv6 loopback:

```sh
supervisord_env='DS_METRICS_HOST="::1"'
```

Specific LAN IPv4 address:

```sh
supervisord_env='DS_METRICS_HOST="x.x.x.A"'
```

Any address containing a colon selects IPv6 socket handling.

If `supervisord_env` is already configured, preserve the existing environment variables when adding `DS_METRICS_HOST`, using commas to separate each variable declaration.

After changing the bind addresses, restart the services:

```sh
service supervisord restart
service nginx restart
```

Verify the active sockets:

```sh
sockstat -46 -p 8000,8125,8126
```

Review the output to confirm that the services are listening only on the intended addresses.

## 7. Upgrading from older versions

### ONLYOFFICE Docs 9.4.0

Starting with version 9.4.0, the upstream Community Edition no longer supports external PostgreSQL, MySQL, or RabbitMQ services.

These capabilities remain available only in the Developer and Enterprise editions.

If upgrading from an earlier release, database and RabbitMQ packages that were installed solely for ONLYOFFICE may be removed after verifying that they are no longer needed.

Any database previously dedicated to ONLYOFFICE may be archived and deleted after verifying that no other applications depend on it.

### ONLYOFFICE Docs 10.0.0

Version 10.0.0 introduces several changes relevant to existing installations.

#### Command-line utility names

The `.sh` extension has been removed from all command-line administration and utility scripts installed in `/usr/local/bin`.

Update any custom scripts, cron jobs, monitoring checks, and automation workflows that invoke these commands.

Examples:

| Previous name | New name |
|---|---|
| `documentserver-update-securelink.sh` | `documentserver-update-securelink` |
| `documentserver-flush-cache.sh` | `documentserver-flush-cache` |
| `documentserver-generate-allfonts.sh` | `documentserver-generate-allfonts` |
| `documentserver-jwt-status.sh` | `documentserver-jwt-status` |
| `documentserver-pluginsmanager.sh` | `documentserver-pluginsmanager` |
| `documentserver-prepare4shutdown.sh` | `documentserver-prepare4shutdown` |
| `documentserver-static-gzip.sh` | `documentserver-static-gzip` |

#### Static gzip compression

Static gzip compression is enabled by default in the generated nginx configuration.

Ensure nginx is built with the `HTTP_GZIP_STATIC` option, as described in Section 3.

#### Converter process

The converter process has been integrated into docservice and is no longer built or run as a separate service.

Obsolete converter files may be removed:

```sh
rm -rf /var/log/onlyoffice/documentserver/converter
rm -f /usr/local/etc/onlyoffice/documentserver/supervisor/ds-converter.conf
```

Use the actual configured log directory if it differs from the example above.

## 8. Troubleshooting

### nginx fails to start

Check the nginx configuration:

```sh
nginx -t
```

Common causes include:

- Including both `ds.conf` and `ds-ssl.conf` when their listen directives conflict.
- Missing TLS certificate or private key files.
- Incorrect upstream addresses.
- Missing `HTTP_GZIP_STATIC` support when using the 10.0.0 or later configuration.

### ONLYOFFICE services are not running

Check supervisord:

```sh
service supervisord status
```

Confirm that the ONLYOFFICE configuration files are included from:

```text
/usr/local/etc/onlyoffice/documentserver/supervisor/
```

Review the service logs under the configured ONLYOFFICE log directory.

### Network connectivity problems

Verify that:

- nginx can reach docservice on its configured upstream address.
- Nextcloud can resolve and reach the externally configured ONLYOFFICE URL.
- ONLYOFFICE can resolve and reach the Nextcloud callback URL.
- Firewall rules permit the required connections.
- Reverse proxy and internal DNS configurations agree on the intended endpoints.

### JWT authentication failures

If Nextcloud reports JWT authentication errors, verify that:

- JWT is enabled for browser, inbox, and outbox requests.
- The browser, inbox, outbox, and session secrets in `local.json` are identical.
- The JWT secret configured in Nextcloud matches the secret in `local.json`.
- ONLYOFFICE was restarted after the configuration changes.

---

For additional information about the ONLYOFFICE Nextcloud integration, see:

https://api.onlyoffice.com/editors/nextcloud
