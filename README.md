sa-cadvisor
===========

[![Build Status](https://github.com/softasap/sa-cadvisor/workflows/CI/badge.svg?event=push)](https://github.com/softasap/sa-cadvisor/actions?query=workflow%3ACI)

cAdvisor (Container Advisor) provides container users an understanding of the resource usage and performance characteristics of their running containers. 
It is a running daemon that collects, aggregates, processes, and exports information about running containers. 
Specifically, for each container it keeps resource isolation parameters, historical resource usage, histograms of complete historical resource usage and network statistics. 
This data is exported by container and machine-wide.

cAdvisor has native support for Docker containers and should support just about any other container type out of the box. 
Strives for support across the board so feel free to open an issue if that is not the case. 
cAdvisor's container abstraction is based on lmctfy's so containers are inherently nested hierarchically.

Example of usage (all parameters are optional)

Simple

```YAML
  roles:
    - {
        role: "sa-cadvisor",
        cadvisor_version: "0.62.0",
      }
```

Advanced:

```YAML
  roles:
    - {
        role: "sa-cadvisor",
        cadvisor_version: "0.62.0",
        cadvisor_port: 9280, # to expose WEBUI
        cadvisor_install_dir: "/opt/cadvisor"
      }
```

Once deployed, metrics are served in Prometheus format at
`http://<host>:<cadvisor_port>/metrics` (default port **9280** in this role's
defaults; cAdvisor's own upstream default is 8080). The `cadvisor_version_info`
gauge in the metrics output reports the running version.

Role parameters
---------------

| Parameter               | Default         | Notes                                            |
|-------------------------|-----------------|--------------------------------------------------|
| `cadvisor_version`      | `0.62.0`        | upstream release pin (see version policy below)  |
| `cadvisor_port`         | `9280`          | metrics / web UI port                            |
| `cadvisor_install_dir`  | `/opt/cadvisor` | install location (`cadvisor-<version>` + symlink)|

Version policy
--------------

The role downloads the upstream release binary
(`cadvisor-v<version>-linux-amd64`, statically linked) and pins it with a
version symlink. The pin tracks the upstream recommended release: bumped
**0.27.4 (legacy, 2018-era) → 0.62.0 (upstream latest, 2026-12-24)** during the
boilerplate migration.

Checksum note: cAdvisor releases publish **no checksum files** — the release
assets are the bare binaries only (no `sha256sums.txt`, no checksums in the
release notes) — so the download cannot be checksum-verified by the role. The
migration cross-checked the GitHub API asset digest against the downloaded
artifact (`sha256:3c955ab8eb96acd1bb047feaa1c59481e140c027520b718e2a7c9610e308263f`
for v0.62.0 linux-amd64), but no published sums file exists to wire in.

Supported platforms: Ubuntu (jammy/noble), Debian (bookworm/trixie),
EL 9, Alpine (openrc unit). cAdvisor runs as root (it reads the host cgroup
hierarchy and container runtime info).

Monitoring your docker host
---------------------------

cAdvisor reads container info from the local docker daemon. The bundled
`box-example/` provisions a docker host plus cAdvisor:

```bash
cd box-example
./init_galaxy.sh          # galaxy dependencies (sa-docker, sa-cadvisor)
./provision_box.sh        # env-driven: BOX_ADDRESS, BOX_USER overrides
```

Testing (molecule)
------------------

```bash
poetry install
make molecule-libvirt                  # full default scenario (4 platforms, KVM)
make molecule-libvirt-converge         # converge gate only
make molecule-docker                   # docker scenario (CI suite)
```

The default scenario covers rocky9, ubuntu2404, debian13 (systemd) and
alpine319 (openrc). Verify asserts the binary + version pin, service
running/enabled, listener on the configured port, and live metrics
(`GET /metrics` serving `container_` families and the `cadvisor_version_info`
gauge). The docker scenario runs the same asserts inside containers using the
safe cgroup-v2 recipe (private cgroupns — no host cgroup binds).

CI (GitHub Actions) runs yamllint + ansible-lint and the docker scenario on
every push to master/develop; releases import to Ansible Galaxy on tags.

Copyright and license
---------------------

Code is dual licensed under the [BSD 3 clause] (https://opensource.org/licenses/BSD-3-Clause) and the [MIT License] (http://opensource.org/licenses/MIT). Choose the one that suits you best.

Reach us:

Subscribe for roles updates at [FB] (https://www.facebook.com/SoftAsap/)

Join gitter discussion channel at [Gitter](https://gitter.im/softasap)

Discover other roles at  http://www.softasap.com/roles/registry_generated.html

visit our blog at http://www.softasap.com/blog/archive.html
