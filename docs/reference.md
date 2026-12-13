# Reference

The console command, its output formats and the JSON payload schema.

## `server:dump`

Starts the dump server, which collects every `dump()` call and prints it in one place until you quit it with `CONTROL-C`.

```bash
vendor/bin/typo3 server:dump [--format=cli|html|json]
```

| Option | Default | Meaning |
| --- | --- | --- |
| `--format` | `cli` | Output format: `cli`, `html` or `json`. Anything else fails with `Unsupported format` |

The server listens on [`TYPO3_DUMP_SERVER_HOST`](configuration.md#typo3_dump_server_host), by default `tcp://127.0.0.1:9912`.

```bash
vendor/bin/typo3 server:dump
```

<details>
<summary>Example output of one dump in the cli format</summary>

```text
TYPO3 Var Dump Server
=====================

 [OK] Server listening on tcp://127.0.0.1:9912

 // Quit the server with CONTROL-C.


$ var/dump-demo.php
-------------------

 -------- -------------------------------------------
  date     Sun, 13 Dec 2026 13:34:58 +0100
  source   dump-demo.php on line 4
  file     /var/www/html/.Build/13/var/dump-demo.php
 -------- -------------------------------------------

array:3 [
  "uid" => 42
  "title" => "About us"
  "hidden" => false
]
```

</details>

> [!WARNING]
> The dump server protocol is unauthenticated and unencrypted, and dumps often contain sensitive data (credentials, session data, personal data). Keep the server bound to a loopback address (`127.0.0.1`), never `0.0.0.0` or a public interface.

## Output formats

| Format | Output | Typical use |
| --- | --- | --- |
| `cli` | Formatted tables in the terminal, as above. Each dump also shows the TYPO3 version and application context | Reading dumps while you work |
| `html` | A styled HTML page | `vendor/bin/typo3 server:dump --format=html > dump.html`, then open the file in a browser |
| `json` | One JSON object per line (NDJSON) in the [payload schema](#payload-schema) | `vendor/bin/typo3 server:dump --format=json > dump.ndjson`, read by scripts or AI coding agents |

The `json` format, together with the [file sink](usage.md#read-dumps-without-a-running-server), is what makes dumps consumable by AI coding agents instead of only by humans reading a terminal.

<details>
<summary>Example output of the same dump in the json format</summary>

```json
{"clientId":510,"timestamp":"2026-12-13T13:34:33+01:00","type":"array","value":{"uid":42,"title":"About us","hidden":false},"source":{"name":"dump-demo.php","file":"\/var\/www\/html\/.Build\/13\/var\/dump-demo.php","line":4,"file_excerpt":false},"request":null,"cli":{"command_line":"var\/dump-demo.php","identifier":"fa34146fdbb1ee63186c6954696a94bb"},"typo3":null}
```

This dump came from a plain PHP script, so `typo3` is `null`. Inside TYPO3 it carries the version and context.

</details>

## Payload schema

The `json` format and the file sink emit the same schema, one line per dump (pretty-printed here for readability):

```json
{
  "timestamp": "2026-09-18T10:12:33+02:00",
  "clientId": 1,
  "type": "array",
  "value": {
    "uid": 42,
    "title": "Foo"
  },
  "source": {
    "name": "MyController.php",
    "file": "/path/MyController.php",
    "line": 42
  },
  "request": null,
  "cli": null,
  "typo3": {
    "version": "13.4.2",
    "context": "Development"
  }
}
```

`value` is a JSON-encodable rendering of the dumped variable: object property keys are cleaned of internal visibility markers, strings and array sizes are capped, and structures deeper than the configured limit are replaced with a `*MAX_DEPTH:<type>*` marker instead of being cut off silently.
