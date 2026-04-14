# Build Channels

## Question

It looks like `latest/` and `stable/` correspond to the most recent latest and stable builds of this project, and `image-files/` contains the config files and run scripts.

## Answer

Yes, that reading is correct.

- `latest/` and `stable/` are channel-specific build contexts. The generated `Dockerfile` in each directory pins a different `IB_GATEWAY_CHANNEL` and `IB_GATEWAY_VERSION`, and the sample compose files build from one of those directories as the Docker build context.
- `image-files/` is the shared payload that gets copied into either channel directory. It contains the common scripts and config templates used by both channels.
- The repository’s `update.sh` script makes that relationship explicit: it copies everything from `image-files/` into the chosen channel directory, then renders channel-specific `Dockerfile` and `Dockerfile.tws` files from templates.

## Evidence

- `update.sh` copies `image-files/.` into the target channel directory and then renders `Dockerfile` and `Dockerfile.tws`: [update.sh](/Users/arthurvargas/dev/ib-gateway-docker/update.sh#L15), [update.sh](/Users/arthurvargas/dev/ib-gateway-docker/update.sh#L16), [update.sh](/Users/arthurvargas/dev/ib-gateway-docker/update.sh#L21), [update.sh](/Users/arthurvargas/dev/ib-gateway-docker/update.sh#L27)
- The templates are parameterized by `$CHANNEL` and `$VERSION`: [Dockerfile.template](/Users/arthurvargas/dev/ib-gateway-docker/Dockerfile.template#L11)
- `latest/Dockerfile` is pinned to `IB_GATEWAY_CHANNEL=latest` and version `10.45.1c`: [latest/Dockerfile](/Users/arthurvargas/dev/ib-gateway-docker/latest/Dockerfile#L11)
- `stable/Dockerfile` is pinned to `IB_GATEWAY_CHANNEL=stable` and version `10.37.1q`: [stable/Dockerfile](/Users/arthurvargas/dev/ib-gateway-docker/stable/Dockerfile#L11)
- The README’s supported-tags table maps the `latest` and `stable` channels to different image versions: [README.md](/Users/arthurvargas/dev/ib-gateway-docker/README.md#L40)
- The sample compose files build from `./latest` or `./stable`, which shows those directories are intended as self-contained build contexts: [docker-compose.yml](/Users/arthurvargas/dev/ib-gateway-docker/docker-compose.yml#L5), [README.md](/Users/arthurvargas/dev/ib-gateway-docker/README.md#L62)
