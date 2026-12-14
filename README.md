# container-app

Minimal `scratch`-based multi-architecture (`linux/amd64`, `linux/arm64`) container images containing single application binaries, published to GitHub Container Registry (`ghcr.io/uniqrn/bin/<app>`) and Docker Hub (`docker.io/uniqrn/bin-<app>`).

## Images

| App | Image (GHCR) | Upstream |
| :--- | :--- | :--- |
| [docker-credential-gcr](./docker-credential-gcr/) | `ghcr.io/uniqrn/bin/docker-credential-gcr` | [GoogleCloudPlatform/docker-credential-gcr](https://github.com/GoogleCloudPlatform/docker-credential-gcr) |
| [dropbear](./dropbear/) | `ghcr.io/uniqrn/bin/dropbear` | [mkj/dropbear](https://github.com/mkj/dropbear) |
| [gcrane](./gcrane/) | `ghcr.io/uniqrn/bin/gcrane` | [google/go-containerregistry](https://github.com/google/go-containerregistry) |
| [grpcurl](./grpcurl/) | `ghcr.io/uniqrn/bin/grpcurl` | [fullstorydev/grpcurl](https://github.com/fullstorydev/grpcurl) |
| [hugo](./hugo/) | `ghcr.io/uniqrn/bin/hugo` | [gohugoio/hugo](https://github.com/gohugoio/hugo) |
| [kubectl](./kubectl/) | `ghcr.io/uniqrn/bin/kubectl` | [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) |
| [manifest-tool](./manifest-tool/) | `ghcr.io/uniqrn/bin/manifest-tool` | [estesp/manifest-tool](https://github.com/estesp/manifest-tool) |
| [rclone](./rclone/) | `ghcr.io/uniqrn/bin/rclone` | [rclone/rclone](https://github.com/rclone/rclone) |

## License

Copyright 2026 Unicorn Research Ltd.

The build definitions, Dockerfiles, scripts, and workflows in this repository are licensed under the [Apache License, Version 2.0](./LICENSE).

Each distributed binary remains subject to its respective upstream copyright and license. See each subdirectory's `README.md` for details.
