# Configuration

The extension setting and the environment variables the dump server reads.

| Setting | Where | Default | Effect |
| --- | --- | --- | --- |
| [`suppressDump`](#suppressdump) | Extension configuration | off | Suppress frontend dump output while no server is running |
| [`TYPO3_DUMP_SERVER_HOST`](#typo3_dump_server_host) | Environment | `tcp://127.0.0.1:9912` | Address of the dump server |
| [`TYPO3_DUMP_SERVER_SINK`](#typo3_dump_server_sink) | Environment | unset | File that dumps are appended to while no server is running |
| [`TYPO3_DUMP_SERVER_IDE`](#typo3_dump_server_ide) | Environment | unset | IDE that source links in the dump output open |
| [`TYPO3_DUMP_SERVER_PATH_MAP`](#typo3_dump_server_path_map) | Environment | `DDEV_APPROOT` mapping, else unset | Replaces container paths with host paths in IDE links |

`TYPO3_DUMP_SERVER_HOST` is read by the process that calls `dump()` and by `server:dump`, `TYPO3_DUMP_SERVER_SINK` by the process that calls `dump()`, and `TYPO3_DUMP_SERVER_IDE` and `TYPO3_DUMP_SERVER_PATH_MAP` by `server:dump`. In DDEV, set them under `web_environment` in `.ddev/config.local.yaml`.

## `suppressDump`

Suppresses the dump output that `dump()` adds to the frontend when the dump server is not running. The dump is then discarded; dumps reach the server only while one is running.

![Dump output in frontend](images/output.jpg)

Set it in the TYPO3 backend under Admin Tools › Settings › Extension Configuration › `typo3_dump_server`, or in `config/system/additional.php` (`typo3conf/AdditionalConfiguration.php` in TYPO3 11):

```php
$GLOBALS['TYPO3_CONF_VARS']['EXTENSIONS']['typo3_dump_server']['suppressDump'] = true;
```

A running server always takes precedence, and so does the [file sink](#typo3_dump_server_sink) in the `Development` context.

## `TYPO3_DUMP_SERVER_HOST`

Address the dump server listens on and `dump()` sends to.

```bash
export TYPO3_DUMP_SERVER_HOST=tcp://127.0.0.1:9913
```

> [!WARNING]
> The dump server protocol is unauthenticated and unencrypted, and dumps often contain sensitive data. Keep the server bound to a loopback address (`127.0.0.1`), never `0.0.0.0` or a public interface.

## `TYPO3_DUMP_SERVER_SINK`

Path of a file that dumps are appended to, one JSON line per dump, while no dump server is running. See [Read dumps without a running server](usage.md#read-dumps-without-a-running-server).

```bash
export TYPO3_DUMP_SERVER_SINK=/var/www/html/var/log/dumps.ndjson
```

- It only activates in the `Development` application context and is a no-op otherwise.
- The directory must exist; the file is created if missing and set to mode `0600` on every write. Once it reaches 5 MiB, it is emptied before the next dump is written.
- A web request only sees the variable when it is set in the web server's or PHP-FPM's environment (DDEV: `web_environment`), not through `export` in a shell.
- A running dump server takes precedence: dumps then go to the server, not to the file.

> [!WARNING]
> Dumps often contain credentials, session data or personal data. Treat the sink file like any other debug output: keep it outside the webroot, add it to `.gitignore`, and never enable it in `Production`.

## `TYPO3_DUMP_SERVER_IDE`

The IDE that source file paths in the dump output open, a built-in name or a URL pattern with a `%file%` placeholder and optionally `%line%`. Any other value is ignored and links stay off.

| Value | Link pattern |
| --- | --- |
| `phpstorm` | `phpstorm://open?file=%file%&line=%line%` |
| `vscode` | `vscode://file/%file%:%line%` |
| `sublime` | `subl://open?url=file://%file%&line=%line%` |
| `textmate` | `txmt://open?url=file://%file%&line=%line%` |
| `atom` | `atom://core/open/file?filename=%file%&line=%line%` |

```bash
export TYPO3_DUMP_SERVER_IDE=phpstorm
export TYPO3_DUMP_SERVER_IDE="myide://open?file=%file%&line=%line%"
```

## `TYPO3_DUMP_SERVER_PATH_MAP`

Replaces a container path with a host path in IDE links, as `<container path>=<host path>`, so a link built inside a container opens the file on the host. Every occurrence of the container path in the file path is replaced.

```bash
export TYPO3_DUMP_SERVER_PATH_MAP=/var/www/html=/Users/anna/Sites/shop
```

Without it, `/var/www/html` is mapped to `DDEV_APPROOT` when that variable is set. Inside the DDEV web container `DDEV_APPROOT` is `/var/www/html` itself, so in DDEV set `TYPO3_DUMP_SERVER_PATH_MAP=/var/www/html=<host project path>` under `web_environment`. A value without `=` or with an empty side is ignored, and then no mapping applies.
