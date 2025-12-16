### Renovate

This repository contains a reusable component that uses [renovate](https://github.com/renovatebot/renovate) to automate dependency updates.

It also enables validation of renovate repository configuration files.

### Usage

``` yaml
include:
  - component: $CI_SERVER_FQDN/components/renovate/validate@<VERSION>
```
where <VERSION> is the latest released tag or `main`.

### Inputs and Configuration
| Input                                  | Default                               | Type            | Description                                             |
|----------------------------------------|---------------------------------------|-----------------|---------------------------------------------------------|
| `stage`                                | test                                  | Component input | Stage to run component in                               |
| `RENOVATE_IMAGE`                       | `ghcr.io/renovatebot/renovate:latest` | Component input | renovate image                                          |
| `RENOVATE_CONFIG_VALIDATOR_EXTRA_ARGS` | ` `                                   | Component input | Additional flags to pass to `renovate-config-validator` |
|                                        |                                       |                 |                                                         |
