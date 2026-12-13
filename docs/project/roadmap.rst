===============
Project Roadmap
===============

This roadmap tracks the phased delivery, dependency sequencing, and bidirectional requirement traceability for ``crystal-crypto-samples``.

Macro Execution Timeline
------------------------

.. image:: ../diagrams/roadmaps/roadmap.svg
   :alt: CrystalCryptoSamples Macro Execution Roadmap
   :align: center

Phase Summary
-------------

.. list-table::
   :widths: 22 18 32 28
   :header-rows: 1

   * - Phase
     - Status
     - Scope Summary
     - Traceability IDs
   * - :doc:`roadmaps/phase-1-mvp`
     - Completed ``v0.3.0``
     - Five-Shard Suite Orchestrator, guarded memory disposal, secret redaction, and ``IO::Memory`` spec harness
     - ``[FUNC-001]``..``[FUNC-005]``, ``[TECH-001]``..``[TECH-005]``
   * - :doc:`roadmaps/phase-2-enhancement`
     - Completed ``v0.3.1``
     - Hybrid ``X25519 + ML-KEM-768`` and ``Ed25519 + ML-DSA-65`` CBOR ceremony, D-Bus CTAP2 authenticator service, and rootless Podman Quadlet
     - ``[FUNC-006]``, ``[FUNC-007]``, ``[TECH-005]``, ``[TECH-006]``, ``[TECH-007]``
   * - :doc:`roadmaps/phase-3-hardening`
     - Completed ``v0.4.0``
     - Alpine ``1.22.3`` static ``musl`` builder, distroless Project Hummingbird runtime with Quadlet UID ``65532``, pinned Alpine CI, and strict ``make pages`` Sphinx and Crystal API portal
     - ``[FUNC-008]``, ``[FUNC-009]``, ``[TECH-005]``, ``[TECH-008]``, ``[TECH-009]``

.. toctree::
   :maxdepth: 2
   :caption: Execution Phases

   roadmaps/phase-1-mvp
   roadmaps/phase-2-enhancement
   roadmaps/phase-3-hardening
   audits/index
