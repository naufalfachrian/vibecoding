# Run vibecoding with rootless Podman

From the repository root, build the image and install the Quadlet and Supervisor configuration for your user.

If upgrading the running Quadlet, stop it with `systemctl --user stop vibecoding.service` and move any old `nginx.conf` out of `~/.container-prefix/vibecoding/etc/supervisor/conf.d`. Port any custom site settings to the Caddyfile after running the setup below.

```sh
podman build --target vibecoding \
    --build-arg DEV_UID="$(id -u)" --build-arg DEV_GID="$(id -g)" \
    -t localhost/vibecoding:latest .

prefix="$HOME/.container-prefix/vibecoding"
mkdir -p "$HOME/Developer" "$HOME/Build" "$HOME/.codex" "$HOME/.agents" \
    "$prefix/etc/caddy" "$prefix/etc/supervisor/conf.d" "$prefix/var/log/supervisor"
install -d -m 0700 "$HOME/.ssh"
if [ ! -e "$prefix/etc/caddy/Caddyfile" ]; then
    install -m 0644 examples/quadlet/Caddyfile "$prefix/etc/caddy/Caddyfile"
fi
for snippet in examples/supervisor/*.conf; do
    destination="$prefix/etc/supervisor/conf.d/${snippet##*/}"
    if [ ! -e "$destination" ]; then
        install -m 0644 "$snippet" "$destination"
    fi
done
install -D -m 0644 examples/quadlet/vibecoding.container "${XDG_CONFIG_HOME:-$HOME/.config}/containers/systemd/vibecoding.container"
systemctl --user daemon-reload
systemctl --user start vibecoding.service
```

Open a development shell with `podman exec -it --user dev --env HOME=/home/dev vibecoding bash -l`. Check the unit with `systemctl --user status vibecoding.service` and read process output, including Caddy access logs, with `podman logs -f vibecoding`. Supervisor also writes logs under `~/.container-prefix/vibecoding/var/log/supervisor`.

## Shared files

`Developer`, `Build`, `.codex`, and `.agents` are mounted read-write under `/home/dev`. The read-only `.ssh` mount shares your host SSH files. Update SSH config and `known_hosts` on the host.

Run `agy` as `dev` and sign in on first launch. Two named Podman volumes survive container replacement. `vibecoding-agy-config` holds `~/.gemini`, including CLI settings and shared Gemini configuration. `vibecoding-agy-history` holds saved conversations at `~/.gemini/antigravity-cli/conversations`.

Named Podman volumes also persist GitHub CLI and Tailscale credentials across container replacements. `vibecoding-gh-config` stores `~/.config/gh` for `gh auth login`, and `vibecoding-tailscale` stores `/var/lib/tailscale` for `tailscaled` node state.

Supervisor reads its snippets from `~/.container-prefix/vibecoding/etc/supervisor/conf.d`. Both this directory and the log directory are mounted read-write. If upgrading from `~/.prefix-vibecoding`, stop the old unit and copy any custom snippets and logs you want to keep into the corresponding new directories before running the setup above.

## Start and stop services

The Quadlet starts Supervisor. Start each service when you need it. Run these commands from the host shell.

```sh
svc() {
    podman exec --user 0 vibecoding /usr/bin/supervisorctl -c /etc/supervisor/supervisord.conf "$@"
}

svc status
svc start postgresql
svc start mariadb
svc start rabbitmq
svc start php-fpm && svc start caddy
svc status

svc stop caddy && svc stop php-fpm
svc stop rabbitmq
svc stop mariadb
svc stop postgresql
```

After editing a Supervisor snippet, run `svc reread` and `svc update` to apply it. Updating a running service’s configuration restarts that service. Use `svc restart rabbitmq` to restart the broker.

Caddy serves `/var/www/html` over HTTP and sends PHP requests to `/run/php/php8.4-fpm.sock`. To use a project’s public directory, edit `~/.container-prefix/vibecoding/etc/caddy/Caddyfile` and reload the running service with `podman exec --user 0 vibecoding caddy reload --config /etc/caddy/Caddyfile`.

This Quadlet publishes no host ports. From inside the container, Caddy is reachable at `http://127.0.0.1/` and RabbitMQ uses `amqp://guest:guest@127.0.0.1:5672/%2F`.

PostgreSQL and MariaDB use separate named volumes that survive container replacement. Use fresh volumes on first launch so Podman can seed them from the package-initialized image. If existing volumes were created under a different user namespace mapping, back up both databases before switching to `keep-id` and restore into fresh volumes if ownership is incompatible. Migrate or restore database data before switching to an incompatible database version. RabbitMQ state is tied to the container and resets when Quadlet replaces it. Start the services again after restarting the unit.
