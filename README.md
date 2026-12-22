# DeepDetect Platform Docker

## Installation

```
# Setup platform project name, directory and architecture
export PROJECT_NAME=dd_platform
export DD_PLATFORM=$HOME/deepdetect
export ARCH=cpu # gpu also available

# Install platform repository
git clone https://github.com/jolibrain/dd_platform_docker.git \
    ${DD_PLATFORM}

# Go to directory
cd ${DD_PLATFORM}/code/${ARCH}/

# Start platform docker containers
CURRENT_UID=$(id -u):$(id -g) MUID=$(id -u) \
    docker-compose -p $PROJECT_NAME up -d

# Go to http://localhost:1912
```

## Connecting to an existing DeepDetect server

If you need to connect a new DeepDetect server to the platform,
you must modify the `nginx` configuration to access to this server,
and the `platform-ui` configuration to update the UI.

### config/nginx/nginx.conf

Set a new `upstream` in the `http` section:

```
upstream UPSTREAM_NAME {
	least_conn;
	server DD_HOST:DD_PORT max_fails=3 fail_timeout=30s;
}
```

Set a new `location` in the `server` section:

```
location ~ /api/SERVER_NAME/(?<url>.*) {
	proxy_pass http://UPSTREAM_NAME/$url$is_args$args;
	proxy_http_version 1.1;
	proxy_set_header Upgrade $http_upgrade;
	proxy_set_header Connection 'upgrade';
	proxy_set_header Host $host;
	proxy_cache_bypass $http_upgrade;
}
```

### config/platform_ui/config.json

In `deepdetect.servers` array, add the following item:

```
{
  "name": "SERVER_NAME",
  "settings": {
    "path": "/api/SERVER_NAME",
    "isWritable": true
  }
}
```

The flag `isWritable` will allow you to create and delete services on this server
from the `platform_ui` web interface.

## Monitoring another GPU host

The UI can display multiple collectors. Keep the existing local collector
and add one same-origin URL per remote machine. This does not add a
DeepDetect API server or change where workloads run.

### Remote host

Use a private network and Docker Compose v2 with the NVIDIA runtime.
Build the [metrics-capable collector](https://github.com/jolibrain/gpustat_server/pull/2)
from its reviewed checkout with `docker build -t gpustat-server:metrics .`.
For releases tag the image with the source commit and set `GPUSTAT_IMAGE`
to that tag. Older images without the two CLI flags are incompatible.

From `code/remote-gpu`, create a local `.env` using real private addresses
in place of these documentation addresses.

```dotenv
GPU_BIND_IP=192.0.2.9
GPU_PROXY_IP=192.0.2.1
GPU_PORT=12345
```

Run `docker compose config -q && docker compose up -d`. Bind only to
the VPN interface. Restrict network access to the platform host. The
collector also checks the direct peer IP, which must match the source
after Docker NAT. Do not expose this unauthenticated HTTP service publicly.
Metrics include device UUIDs and aggregate load, excluding process details.

### Platform host

Check `curl -fsS http://192.0.2.9:12345/` from the UI container. Expect
a JSON object with a nonempty `gpus` array. A 403 indicates a source IP
mismatch. Check the VPN route and collector logs.

In `config/nginx/nginx.conf` add this exact location inside the UI server.
The trailing slash maps the request to the collector root.

```nginx
location = /gpu/worker {
  proxy_pass http://192.0.2.9:12345/;
  proxy_pass_request_headers off;
  proxy_hide_header Access-Control-Allow-Origin;
  proxy_connect_timeout 1s;
  proxy_read_timeout 3s;
  add_header Cache-Control no-store;
}
```

On older UIs that retain stale readings, add `proxy_intercept_errors on;`
and `error_page 500 502 503 504 = @gpu_unavailable;` inside that location,
then define this fallback once in the same server.

```nginx
location @gpu_unavailable {
  default_type application/json;
  add_header Cache-Control no-store;
  return 200 '{"gpus":[]}';
}
```

Append this entry to `gpuInfo.servers` in `config/platform_ui/config.json`,
keeping the existing refresh rate (milliseconds).

```json
{"name": "Worker GPUs", "url": "/gpu/worker"}
```

Use a unique label and route for each host. Only add
`"aliases": ["server-name"]` when the corresponding DeepDetect server
runs on those GPUs. The UI also matches server names directly.

Back up both files and edit in place to preserve single-file bind mounts.
Run `nginx -t` then `nginx -s reload` inside the UI container. Verify
`/config.json` and `/gpu/worker` through the platform URL, refresh the
browser, and compare the rows with `nvidia-smi`. To roll back, restore
both files in place, test and reload Nginx, then run `docker compose down`
only in the remote collector directory.

## Configuration of docker image type and versions

Docker-compose uses the `latest` tag for all docker images that correspond to
the latest stable version.

You can select the wanted version with these following environment variables:

```
DD_SERVER_IMAGE=gpu_torch
DD_SERVER_TAG=v0.14.0
DD_PLATFORM_UI_TAG=latest
DD_JUPYTER_TAG=latest
DD_FILEBROWSER_TAG=latest
```

## Allow direct connection to deepdetect API

You can add to deepdetect container of `code/gpu/docker-compose.yml`:

```
    ports:
      - "127.0.0.0:12345:8080"
```
