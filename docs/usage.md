# Usage

Collect `dump()` output in one place instead of the frontend response, from PHP code and Fluid templates.

## Collect dumps in the terminal

1. Start the dump server:

    ```bash
    vendor/bin/typo3 server:dump
    ```

1. Call `dump()` anywhere in your TYPO3 code:

    ```php
    dump($variable);
    // or
    \Symfony\Component\VarDumper\VarDumper::dump($variable);
    ```

1. Load the page or run the command that reaches the call.

The dump appears in the terminal with its source file, line and the TYPO3 version and application context (e.g. `Development`, `Production`), not in the response. Example output and formats: [`server:dump`](reference.md#serverdump).

![Screencast](images/screencast.gif)

## Dump in a Fluid template

1. Import the namespace and wrap the value in the `symfony:dump` ViewHelper:

    ```html
    <html xmlns:symfony="http://typo3.org/ns/KonradMichalik/Typo3DumpServer/ViewHelpers">

    <symfony:dump>{variable}</symfony:dump>
    ```

1. Render the template while `server:dump` runs.

The value appears in the dump server like any other `dump()` call. Without a running server, it goes to the [file sink](#read-dumps-without-a-running-server) if one is configured in `Development`. Otherwise it renders inline, unless `suppressDump` is on.

## Save dumps as an HTML page

1. Start the server with the `html` format and redirect it to a file:

    ```bash
    vendor/bin/typo3 server:dump --format=html > dump.html
    ```

1. Trigger the dumps, then quit the server with `CONTROL-C`.
1. Open `dump.html` in a browser.

## Read dumps without a running server

An agent or script can trigger a request and read the dumps from a file afterwards, instead of managing a background server process.

1. Set [`TYPO3_DUMP_SERVER_SINK`](configuration.md#typo3_dump_server_sink) to a file path in an existing directory, in the `Development` context. In any other context the sink is a no-op. For web requests set it in the web server's environment (DDEV: `web_environment` in `.ddev/config.local.yaml`), for CLI commands `export` is enough:

    ```bash
    export TYPO3_DUMP_SERVER_SINK=/var/www/html/var/log/dumps.ndjson
    ```

1. Trigger the request or command that calls `dump()`.
1. Read the file. Each dump is one line in the [payload schema](reference.md#payload-schema), without `clientId`.

> [!WARNING]
> Dumps often contain credentials, session data or personal data: keep the file outside the webroot, add it to `.gitignore`, and never enable it in `Production`.

## Open the source in your IDE

1. Set [`TYPO3_DUMP_SERVER_IDE`](configuration.md#typo3_dump_server_ide) for `server:dump`:

    ```bash
    export TYPO3_DUMP_SERVER_IDE=phpstorm
    ```

1. Restart `server:dump`.

Source file paths in the dump output become links that open the file at the dumped line. When `server:dump` runs in a container such as DDEV, also set [`TYPO3_DUMP_SERVER_PATH_MAP`](configuration.md#typo3_dump_server_path_map) to map the container path to your host project path.

## Keep dumps out of the frontend

By default, a `dump()` call renders its output into the frontend when no dump server is running.

1. Enable [`suppressDump`](configuration.md#suppressdump) in Admin Tools › Settings › Extension Configuration › `typo3_dump_server`.

Dumps are then discarded while no server runs, and the page renders without them.
