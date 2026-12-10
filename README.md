# ns8-calibre

Calibre App for Nethserver 8

## Install

Instantiate the module with:

    add-module ghcr.io/geniusdynamics/calibre-web:latest 1

The output of the command will return the instance name.
Output example:

    {"module_id": "calibre1", "image_name": "calibre", "image_url": "ghcr.io/geniusdynamics/calibre:latest"}

## Configure

Let's assume that the mattermost instance is named `calibre1`.

Launch `configure-module`, by setting the following parameters:
- `host`: a fully qualified domain name for the application
- `http2https`: enable or disable HTTP to HTTPS redirection (true/false)
- `lets_encrypt`: enable or disable Let's Encrypt certificate (true/false)


Example:

```
api-cli run configure-module --agent module/calibre1 --data - <<EOF
{
  "host": "calibre.domain.com",
  "http2https": true,
  "lets_encrypt": false
}
EOF
```

The above command will:
- start and configure the calibre instance
- configure a virtual host for trafik to access the instance

## Get the configuration
You can retrieve the configuration with

```
api-cli run get-configuration --agent module/calibre1
```

Default Admin Login:
Username: admin
Password: admin123


## Uninstall

To uninstall the instance:

    remove-module --no-preserve calibre1

## Smarthost setting discovery

Some configuration settings, like the smarthost setup, are not part of the
`configure-module` action input: they are discovered by looking at some
Redis keys.  To ensure the module is always up-to-date with the
centralized [smarthost
setup](https://nethserver.github.io/ns8-core/core/smarthost/) every time
calibre starts, the command `bin/discover-smarthost` runs and refreshes
the `state/smarthost.env` file with fresh values from Redis.

Furthermore if smarthost setup is changed when calibre is already
running, the event handler `events/smarthost-changed/10reload_services`
restarts the main module service.

See also the `systemd/user/calibre.service` file.

This setting discovery is just an example to understand how the module is
expected to work: it can be rewritten or discarded completely.

## Debug

some CLI are needed to debug

- The module runs under an agent that initiate a lot of environment variables (in /home/calibre1/.config/state), it could be nice to verify them
on the root terminal

    `runagent -m calibre1 env`

- you can become runagent for testing scripts and initiate all environment variables
  
    `runagent -m calibre1`

 the path become : 
```
    echo $PATH
    /home/calibre1/.config/bin:/usr/local/agent/pyenv/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/usr/
```

- if you want to debug a container or see environment inside
 `runagent -m calibre1`
 ```
podman ps
CONTAINER ID  IMAGE                                      COMMAND               CREATED        STATUS        PORTS                    NAMES
d292c6ff28e9  localhost/podman-pause:4.6.1-1702418000                          9 minutes ago  Up 9 minutes  127.0.0.1:20015->80/tcp  80b8de25945f-infra
d8df02bf6f4a  docker.io/library/mariadb:10.11.5          --character-set-s...  9 minutes ago  Up 9 minutes  127.0.0.1:20015->80/tcp  mariadb-app
9e58e5bd676f  docker.io/library/nginx:stable-alpine3.17  nginx -g daemon o...  9 minutes ago  Up 9 minutes  127.0.0.1:20015->80/tcp  calibre-app
```

you can see what environment variable is inside the container
```
podman exec  calibre-app env
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
TERM=xterm
PKG_RELEASE=1

container=podman

NJS_VERSION=0.7.12

HOME=/root
```

you can run a shell inside the container

```
podman exec -ti   calibre-app sh
/ # 
```
## Testing

Test the module using the `test-module.sh` script:


    ./test-module.sh <NODE_ADDR> ghcr.io/geniusdynamics/calibre:latest

The tests are made using [Robot Framework](https://robotframework.org/)

## UI translation

Translated with [Weblate](https://hosted.weblate.org/projects/ns8/).

To setup the translation process:

- add [GitHub Weblate app](https://docs.weblate.org/en/latest/admin/continuous.html#github-setup) to your repository
- add your repository to [hosted.weblate.org]((https://hosted.weblate.org) or ask a geniusdynamics developer to add it to ns8 Weblate project

## Metrics

`imageroot/bin/export-metrics` exports Prometheus metrics through the NS8 node
exporter (run every 5 minutes, no HTTP port is opened): `calibre_web_module_info`,
`calibre_web_module_configured`, `calibre_web_containers_running` and
`calibre_web_containers_total`.

Metrics are on by default. Disable them per instance with
`redis-exec HSET module/<module_id>/metrics enabled 0`, re-enable with
`enabled 1`; `METRICS_ENABLED=0` in the module environment also disables them.
