=================
Release Procedure
=================

Requirement Mapping
-------------------

Fulfills ``[FUNC-008]``, ``[FUNC-009]`` defined in :doc:`../../functional/specs/core-requirements`.

Release Engineering Checklist
-----------------------------

#. Verify that all five upstream shards, specifically ``crystal-cbor-fido``, ``crystal-dbus-native``, ``crystal-ecc-constant``, ``crystal-pqc-constant``, and ``crystal-tpm2-tss``, are tagged with GPG-signed semantic version tags and pushed to both GitLab and GitHub.
#. Ensure ``shard.yml`` pins the exact target minor release series for all five shards, remove any local ``shard.override.yml``, and execute ``shards install`` to verify clean dependency resolution from upstream Git tags.
#. Execute the full verification gate:

   .. code-block:: bash

      make
      make lint
      make check
      make doc-check
      make docs
      make pages
      make containers-build

   * ``[TECH-009]`` **Documentation Portal Gate** fulfilling ``[FUNC-009]``: ``make pages`` must execute ``sphinx-build -W -b dirhtml`` and ``crystal docs`` with zero warnings, assembling Sphinx HTML into ``public/`` and Crystal API documentation into ``public/technical/api/`` with zero ``.rst`` or ``conf.py`` leakage under ``public/``.
   * ``[TECH-008]`` **Distroless Container Gate** fulfilling ``[FUNC-008]``: ``make containers-build`` must compile the stripped static Alpine ``1.22.3`` ``musl`` binary and build the ``quay.io/hummingbird/static:latest`` runtime image configured for non-root UID and GID ``65532``.

#. Update ``CHANGELOG.rst`` under the new version heading following `Keep a Changelog 1.1.0 <https://keepachangelog.com/en/1.1.0/>`__ and `Semantic Versioning 2.0.0 <https://semver.org/spec/v2.0.0.html>`__.
#. Commit the release metadata with ``Signed-off-by``, create a GPG-signed annotated tag ``git tag -s vX.Y.Z -m "Release vX.Y.Z"``, and push the branch and tag to both ``gitlab`` and ``origin``.
