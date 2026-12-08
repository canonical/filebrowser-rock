## Summary

This rockcraft.yaml implements an image for the [filebrowser tool](https://github.com/filebrowser/filebrowser).


## Developer notes

Upstream builds their image [here](https://github.com/filebrowser/filebrowser/blob/v2.32.0/.github/workflows/main.yaml#L69), where they:

* [build the frontend](https://github.com/filebrowser/filebrowser/blob/v2.32.0/.github/workflows/main.yaml#L92), really just doing [`cd frontend && pnpm install --frozen-lockfile && pnpm run build`](https://github.com/filebrowser/filebrowser/blob/v2.32.0/Makefile#L13)
* [build the filebrowser executable](https://github.com/filebrowser/filebrowser/blob/v2.32.0/.github/workflows/main.yaml#L99) (mentioned as the `backend`) using GoReleaser, which builds a [matrix of images](https://github.com/filebrowser/filebrowser/blob/v2.32.0/.goreleaser.yml) and publishes them based on [this dockerfile](https://github.com/filebrowser/filebrowser/blob/v2.32.0/Dockerfile) and other similar dockerfiles.  Because the frontend is built and present when building the executable backend, the frontend is embedded into the backend's executable.
* Add a `HEALTHCHECK` which executes `healthcheck.sh`, a script that probes the running filebrowser at /health to see if it is alive.  This we replicate by adding the healthcheck script and implementing the pebble `checks`
* define the filebrowser's default configuration by copying `docker_config.json` into the image as `/.filebrowser.json`, which filebrowser will look at by default
* provide an empty default /srv directory which will be the root of the filesystem shown to users, unless otherwise specified

To update this image, look at the changes to all these linked files and infer from those what we need to change for our rock.  
