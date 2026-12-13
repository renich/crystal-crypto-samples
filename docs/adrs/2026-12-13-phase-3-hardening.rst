===========================================================================================================
ADR-003: Phase 3 Alpine Musl Static Builds, Distroless Hummingbird Runtime, and Strict Documentation Portal
===========================================================================================================

- **Status**: Accepted
- **Date**: 2026-12-13
- **Author**: Rénich Bon Ćirić
- **Traceability**: ``[FUNC-008]``, ``[FUNC-009]``, ``[TECH-005]``, ``[TECH-008]``, ``[TECH-009]``

Context
-------

Phase 2 ``v0.3.1`` delivered cross-shard hybrid classical and post-quantum cryptographic ceremonies, an end-to-end D-Bus CTAP2 authenticator service loop, and an initial Fedora-based rootless Podman container blueprint. Three operational and supply-chain gaps remained before ``v0.4.0`` production hardening:

#. **Dynamic Container Attack Surface and UID Drift**: ``containers/Containerfile`` compiled a dynamically linked glibc binary on ``registry.fedoraproject.org/fedora:latest`` and packaged it inside ``registry.fedoraproject.org/fedora-minimal:latest`` with ``microdnf``, a shell, shared C runtime packages, and custom UID ``10001``. Both ``containers/crystal-crypto-samples.container`` and the ``containers/GNUmakefile`` ``run`` target mapped ``uid=10001,gid=10001``, while ``containers/GNUmakefile`` omitted a bounded ``/tmp`` ``tmpfs`` mount under ``--read-only``. Project Hummingbird ``quay.io/hummingbird/static:latest`` provides a zero-shell, zero-package-manager distroless runtime standardized on non-root UID and GID ``65532`` for static binaries.
#. **Floating CI Compiler Tag**: ``.gitlab-ci.yml`` referenced ``crystallang/crystal:latest-alpine``, allowing unpinned compiler upgrades to alter CI behavior across runs without an explicit version bump.
#. **Conditional Sphinx Skipping in Pages Builds**: Root ``GNUmakefile`` guarded ``sphinx-build`` behind ``command -v sphinx-build`` and ``.gitlab-ci.yml`` ``pages`` omitted ``py3-sphinx``, ``py3-sphinx_rtd_theme``, ``libsodium-dev``, and ``openssl-dev``, permitting partial documentation artifacts or unverified ``public/`` trees.

Decision
--------

We will harden ``crystal-crypto-samples`` in Phase 3 ``v0.4.0`` across container builds, systemd Quadlet and Makefile container execution, GitLab CI, and documentation portal assembly:

#. Fulfill ``[FUNC-008]``, ``[TECH-005]``, and ``[TECH-008]`` across ``containers/Containerfile``, ``containers/crystal-crypto-samples.container``, and ``containers/GNUmakefile``:

   * Migrate Stage 1 to ``docker.io/crystallang/crystal:1.22.3-alpine`` strictly on Alpine Linux with zero Debian or Ubuntu images, install ``git make musl-dev gc-dev libsodium-dev libsodium-static openssl-dev openssl-libs-static pcre2-dev pcre2-static libevent-static yaml-static zlib-static``, and compile a stripped static ``musl`` binary via ``crystal build src/crystal_crypto_samples.cr -o bin/crystal-crypto-samples --static --release --no-debug && strip --strip-all bin/crystal-crypto-samples``.
   * Migrate Stage 2 to ``quay.io/hummingbird/static:latest`` with ``WORKDIR /tmp``, copy ``/build/bin/crystal-crypto-samples`` to ``/usr/local/bin/crystal-crypto-samples`` using ``--chown=65532:65532``, declare ``USER 65532:65532``, and set ``ENTRYPOINT ["/usr/local/bin/crystal-crypto-samples"]``.
   * Align ``containers/crystal-crypto-samples.container`` to ``UserNS=keep-id:uid=65532,gid=65532`` while retaining ``NoNewPrivileges=true``, ``ReadOnly=true``, ``DropCapability=ALL``, and ``Tmpfs=/tmp:rw,noexec,nosuid,nodev,size=64m``.
   * Update the ``containers/GNUmakefile`` ``run`` target from ``--userns=keep-id:uid=10001,gid=10001`` to ``--userns=keep-id:uid=65532,gid=65532`` with ``--tmpfs=/tmp:rw,noexec,nosuid,nodev,size=64m`` alongside ``--read-only``, ``--security-opt=no-new-privileges``, and ``--cap-drop=ALL``.

#. Fulfill ``[FUNC-009]`` and ``[TECH-009]`` across ``.gitlab-ci.yml``, ``GNUmakefile``, and ``docs/GNUmakefile``:

   * Pin ``.gitlab-ci.yml`` ``default: image:`` to ``crystallang/crystal:1.22.3-alpine`` strictly on Alpine Linux with zero Debian or Ubuntu images.
   * Enforce ``sphinx-build -W -b dirhtml`` in ``docs/GNUmakefile`` and add a ``.PHONY`` ``pages`` target to ``GNUmakefile`` that requires Sphinx compilation without silent skipping, assembles Sphinx HTML into ``public/`` and Crystal API documentation into ``public/technical/api/``, and verifies ``public/index.html`` and ``public/technical/api/index.html`` exist with zero ``.rst`` or ``conf.py`` leakage under ``public/``.
   * Configure the ``.gitlab-ci.yml`` ``pages`` job to install ``make bash git libsodium-dev openssl-dev py3-sphinx py3-sphinx_rtd_theme`` and execute ``make pages``.

Consequences
------------

* The runtime OCI image ships a single stripped static ``musl`` binary atop ``quay.io/hummingbird/static:latest`` running as UID ``65532`` with zero shell, zero package manager, and zero dynamic shared-library attack surface.
* Local rootless Podman Quadlet deployments and ``make containers-run`` executions match Project Hummingbird UID ``65532`` user-namespace mapping and bounded ``/tmp`` ``tmpfs`` isolation deterministically.
* GitLab CI builds execute reproducibly on ``crystallang/crystal:1.22.3-alpine`` and fail closed if Sphinx emits any warning or if either portal entrypoint is missing from ``public/``.
