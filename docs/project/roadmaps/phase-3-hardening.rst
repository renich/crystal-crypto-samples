=====================================================
Phase 3: Distroless Hummingbird Runtime and CI Portal
=====================================================

- **Status**: Completed for ``v0.4.0``
- **Target Scope**: ``[FUNC-008]``, ``[FUNC-009]``, ``[TECH-005]``, ``[TECH-008]``, ``[TECH-009]``

Phase 3 Dependency Graph
------------------------

.. image:: ../../diagrams/roadmaps/phase-3-hardening.svg
   :alt: Phase 3 Distroless Hummingbird Runtime and CI Portal Dependency Graph
   :align: center

Milestone 3.1: Alpine 1.22.3 Musl Static Build and Distroless Hummingbird Runtime
---------------------------------------------------------------------------------

Replace dynamic Fedora container layers with a static ``musl`` Crystal ``1.22.3`` build stage, a distroless Project Hummingbird runtime image, and UID ``65532`` Quadlet and container Makefile user-namespace alignment.

``TASK-301`` Alpine 1.22.3 Static Musl Builder, Distroless Hummingbird Runtime, and Quadlet UID 65532 Alignment
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* **Status**: Completed ``[x]``
* **Fulfills**: ``[FUNC-008]``, ``[TECH-005]``, ``[TECH-008]``
* **Blocked By**: Phase 2 ``TASK-204``
* **Unblocks**: ``TASK-302``
* **Deliverable**: Rewrite ``containers/Containerfile`` Stage 1 onto ``docker.io/crystallang/crystal:1.22.3-alpine`` strictly on Alpine Linux with zero Debian or Ubuntu layers, installing ``git make musl-dev gc-dev libsodium-dev libsodium-static openssl-dev openssl-libs-static pcre2-dev pcre2-static libevent-static yaml-static zlib-static`` and compiling a stripped static binary via ``crystal build src/crystal_crypto_samples.cr -o bin/crystal-crypto-samples --static --release --no-debug && strip --strip-all bin/crystal-crypto-samples``. Layer Stage 2 onto ``quay.io/hummingbird/static:latest`` with ``WORKDIR /tmp``, ``COPY --from=builder --chown=65532:65532 /build/bin/crystal-crypto-samples /usr/local/bin/crystal-crypto-samples``, ``USER 65532:65532``, and ``ENTRYPOINT ["/usr/local/bin/crystal-crypto-samples"]``, update ``containers/crystal-crypto-samples.container`` to ``UserNS=keep-id:uid=65532,gid=65532`` alongside ``NoNewPrivileges=true``, ``ReadOnly=true``, ``DropCapability=ALL``, and ``Tmpfs=/tmp:rw,noexec,nosuid,nodev,size=64m``, and update the ``containers/GNUmakefile`` ``run`` target from ``--userns=keep-id:uid=10001,gid=10001`` to ``--userns=keep-id:uid=65532,gid=65532`` with ``--tmpfs=/tmp:rw,noexec,nosuid,nodev,size=64m``.

Milestone 3.2: Reproducible Alpine 1.22.3 CI and Strict Documentation Portal
----------------------------------------------------------------------------

Pin GitLab CI to Alpine Crystal ``1.22.3`` and assemble a warning-gated Sphinx and Crystal API documentation portal under ``public/``.

``TASK-302`` Reproducible Alpine 1.22.3 CI Pinning and Strict Pages Portal Target
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* **Status**: Completed ``[x]``
* **Fulfills**: ``[FUNC-009]``, ``[TECH-009]``
* **Blocked By**: ``TASK-301``
* **Unblocks**: Release ``v0.4.0``
* **Deliverable**: Pin ``.gitlab-ci.yml`` ``default: image:`` to ``crystallang/crystal:1.22.3-alpine`` strictly on Alpine Linux with zero Debian or Ubuntu images, enforce ``sphinx-build -W -b dirhtml`` in ``docs/GNUmakefile`` without silent skipping during ``make pages``, add the ``.PHONY`` ``pages`` target to ``GNUmakefile`` assembling Sphinx HTML into ``public/`` and Crystal API documentation into ``public/technical/api/`` while verifying ``public/index.html`` and ``public/technical/api/index.html`` exist with zero ``.rst`` or ``conf.py`` leakage under ``public/``, and update the ``.gitlab-ci.yml`` ``pages`` job to install ``make bash git libsodium-dev openssl-dev py3-sphinx py3-sphinx_rtd_theme`` and run ``make pages``.

Critical Path
-------------

``Phase 2 TASK-204 -> TASK-301 -> TASK-302 -> Release v0.4.0``
