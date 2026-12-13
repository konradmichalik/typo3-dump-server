# Configuration

The extension setting and the environment variables the dump server reads.

| Setting | Where | Default | Effect |
| --- | --- | --- | --- |
| [`suppressDump`](#suppressdump) | Extension configuration | off | Suppress frontend dump output while no server is running |
| [`TYPO3_DUMP_SERVER_HOST`](#typo3_dump_server_host) | Environment | `tcp://127.0.0.1:9912` | Address of the dump server |
| [`TYPO3_DUMP_SERVER_SINK`](#typo3_dump_server_sink) | Environment | unset | File that dumps are appended to while no server is running |
| [`TYPO3_DUMP_SERVER_IDE`](#typo3_dump_server_ide) | Environment | unset | IDE that source links in the dump output open |
| [`TYPO3_DUMP_SERVER_PATH_MAP`](#typo3_dump_server_path_map) | Environment | DDEV mapping, else unset | Rewrites container paths to host paths in IDE links |

`TYPO3_DUMP_SERVER_HOST` is read by the process that calls `dump()` and by `server:dump`, `TYPO3_DUMP_SERVER_SINK` by the process that calls `dump()`, and `TYPO3_DUMP_SERVER_IDE` and `TYPO3_DUMP_SERVER_PATH_MAP` by `server:dump`. In DDEV, set them under `web_environment` in `.ddev/config.local.yaml`.

## `suppressDump`

Suppresses the dump output that `dump()` adds to the frontend when the dump server is not running. The dump is then only sent to the dump server, once one runs.

![Dump output in frontend](images/output.jpg)

Set it in the TYPO3 backend under Admin Tools › Settings › Extension Configuration › `typo3_dump_server`, or in `config/system/additional.php`:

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
- The file is created with mode `0600`. Once it reaches 5 MiB, it is emptied before the next dump is written.
- A running dump server takes precedence: dumps then go to the server, not to the file.

> [!WARNING]
> Dumps often contain credentials, session data or personal data. Treat the sink file like any other debug output: keep it outside the webroot, add it to `.gitignore`, and never enable it in `Production`.

## `TYPO3_DUMP_SERVER_IDE`

The IDE that source file paths in the dump output open, a built-in name or a URL pattern with `%file%` and `%line%` placeholders.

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

Rewrites the path prefix in IDE links, as `<container path>=<host path>`, so a link built inside a container opens the file on the host.

```bash
export TYPO3_DUMP_SERVER_PATH_MAP=/var/www/html=/Users/anna/Sites/shop
```

Without it, DDEV is detected through `DDEV_APPROOT` and `/var/www/html` is mapped to the project directory on the host. A value without `=` or with an empty side is ignored, and then no mapping applies.
