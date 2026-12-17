<div align="center">

![Extension icon](Resources/Public/Icons/Extension.png)

# TYPO3 extension `typo3_dump_server`

[![Latest Stable Version](https://typo3-badges.dev/badge/typo3_dump_server/version/shields.svg)](https://extensions.typo3.org/extension/typo3_dump_server)
![TYPO3](https://img.shields.io/badge/TYPO3-11.5%20%7C%2012.4%20%7C%2013.4%20%7C%2014.3-orange.svg)
[![Coverage](https://coveralls.io/repos/github/konradmichalik/typo3-dump-server/badge.svg?branch=main)](https://coveralls.io/github/konradmichalik/typo3-dump-server)
[![CGL](https://img.shields.io/github/actions/workflow/status/konradmichalik/typo3-dump-server/cgl.yml?label=cgl&logo=github)](https://github.com/konradmichalik/typo3-dump-server/actions/workflows/cgl.yml)
[![Tests](https://img.shields.io/github/actions/workflow/status/konradmichalik/typo3-dump-server/tests.yml?label=tests&logo=github)](https://github.com/konradmichalik/typo3-dump-server/actions/workflows/tests.yml)
[![License](https://poser.pugx.org/konradmichalik/typo3-dump-server/license)](LICENSE.md)

</div>

This extension brings the [Symfony Var Dump Server](https://symfony.com/doc/current/components/var_dumper.html#the-dump-server) to TYPO3.

> [!NOTE]
> This package is an alternative approach to the default [TYPO3 debugging methods](https://docs.typo3.org/m/typo3/reference-coreapi/main/en-us/ApiOverview/Debugging/Index.html) or
> the universal use of [xdebug](https://xdebug.org/).

The dump server gathers all `dump` call outputs, e.g. for preventing interference with HTTP or API responses.

![Console Command](docs/images/screenshot.png)

## ✨ Features

- [Dump server](docs/usage.md#collect-dumps-in-the-terminal) collecting `dump()` output outside the HTTP/API response, also from [Fluid templates](docs/usage.md#dump-in-a-fluid-template)
- [IDE deep links](docs/usage.md#open-the-source-in-your-ide): click a source path to open it in your editor
- [Output formats](docs/reference.md#output-formats): `cli`, `html` and `json` (NDJSON), plus a [file sink](docs/usage.md#read-dumps-without-a-running-server) for AI agents
- [PSR-14 events](docs/extending.md): react to dumps programmatically
- [Extension configuration](docs/configuration.md#suppressdump): suppress frontend output when no server is running

## 🔥 Installation

### Requirements

- TYPO3 >= 11.5
- PHP 8.2+

### Composer

[![Packagist](https://img.shields.io/packagist/v/konradmichalik/typo3-dump-server?label=version&logo=packagist)](https://packagist.org/packages/konradmichalik/typo3-dump-server)
[![Packagist Downloads](https://img.shields.io/packagist/dt/konradmichalik/typo3-dump-server?color=brightgreen)](https://packagist.org/packages/konradmichalik/typo3-dump-server)

```bash
composer require --dev konradmichalik/typo3-dump-server
```

### TER

[![TER version](https://typo3-badges.dev/badge/typo3_dump_server/version/shields.svg)](https://extensions.typo3.org/extension/typo3_dump_server)
[![TER downloads](https://typo3-badges.dev/badge/typo3_dump_server/downloads/shields.svg)](https://extensions.typo3.org/extension/typo3_dump_server)

Download the zip file from [TYPO3 extension repository (TER)](https://extensions.typo3.org/extension/typo3_dump_server).

## 🚀 Quick start

Start the dump server, then call `dump()` anywhere in your TYPO3 code. Output appears in the terminal instead of the frontend response.

```bash
vendor/bin/typo3 server:dump
```

```php
dump($variable);
```

![Console Command](docs/images/screenshot-command.png)

> [!WARNING]
> The dump server protocol is unauthenticated and unencrypted, and dumps often contain sensitive data (credentials, session data, personal data). Keep the server bound to a loopback address (`127.0.0.1`), never expose it via `0.0.0.0` or a public interface. Install the extension as a dev dependency (`composer require --dev`), and make sure production deployments run `composer install --no-dev` (or an equivalent process that excludes dev dependencies) so it is not deployed to production systems.

## 📚 Documentation

| Chapter | What's inside |
| --- | --- |
| [Usage](docs/usage.md) | Collect dumps in the terminal, dump in Fluid, save as HTML, read dumps without a server, IDE links, keep dumps out of the frontend |
| [Configuration](docs/configuration.md) | `suppressDump` and the environment variables for host, file sink, IDE and path mapping |
| [Reference](docs/reference.md) | The `server:dump` command, its output formats and the JSON payload schema |
| [Extending](docs/extending.md) | React to every dump through the PSR-14 `DumpEvent` |

## 🧑‍💻 Contributing

Please have a look at [`CONTRIBUTING.md`](CONTRIBUTING.md).

## 💎 Credits

This project is highly inspired by the [laravel-dump-server](https://github.com/beyondcode/laravel-dump-server) & the symfony [var-dumper](https://github.com/symfony/var-dumper) component itself.

## ⭐ License

This project is licensed
under [GNU General Public License 2.0 (or later)](LICENSE.md).
