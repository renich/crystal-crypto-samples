=====================
Architecture Overview
=====================

Requirement Mapping
-------------------

Fulfills ``[FUNC-001]``, ``[FUNC-002]``, ``[FUNC-003]``, ``[FUNC-004]``, ``[FUNC-005]``, ``[FUNC-006]``, ``[FUNC-007]``, ``[FUNC-008]``, ``[FUNC-009]`` defined in :doc:`../../functional/specs/core-requirements`.

System Topology
---------------

``CrystalCryptoSamples`` orchestrates all five standalone shards in the EVALinux Crypto Suite through isolated, stream-injected demonstration routines.

.. image:: ../../diagrams/architecture.svg
   :alt: CrystalCryptoSamples Five-Shard Integration Architecture
   :align: center

Phase 1 Architecture for v0.3.0
-------------------------------

``[TECH-001]`` Wire Protocol Serialization and D-Bus Orchestration
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* **Fulfills**: ``[FUNC-001]``, ``[FUNC-004]``

``CrystalCryptoSamples.run_cbor_sample`` exercises ``Crystal::Cbor::Fido`` by constructing a ``Hash(Crystal::Cbor::Fido::Value, Crystal::Cbor::Fido::Value)`` containing heterogeneous CTAP2 types: UTF-8 strings, signed 64-bit integers, the maximum unsigned 64-bit integer ``18_446_744_073_709_551_615_u64``, and a floating-point value ``1.5_f64`` that narrows losslessly to IEEE 754 ``Float16`` bytes ``f93e00``.

``CrystalCryptoSamples.run_dbus_sample`` exercises ``Crystal::Dbus::Native`` across three layers:

#. Recursive type signature validation via ``SignatureValidator.validate("a{sv}")``.
#. General-purpose ``BodyCodec.encode`` and ``BodyCodec.decode`` roundtrip marshaling of an ``a{sv}`` dictionary containing a boxed ``Variant("u", 42_u32)``.
#. Full wire-level authentication and bus registration over an in-memory ``UNIXSocket.pair(Socket::Type::STREAM)`` where a background responder fiber services SASL ``EXTERNAL``, ``NEGOTIATE_UNIX_FD``, and ``org.freedesktop.DBus.Hello`` requests from ``DBusConnection#start``.

``[TECH-002]`` Classical and Post-Quantum Guarded Memory Orchestration
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* **Fulfills**: ``[FUNC-002]``, ``[FUNC-003]``

``CrystalCryptoSamples.run_ecc_sample`` and ``CrystalCryptoSamples.run_pqc_sample`` validate side-by-side linking of ``libsodium`` and OpenSSL 3.5+ ``libcrypto`` within the same process address space:

* **Classical ECC**: ``Ed25519KeyPair.generate`` signs and verifies an assertion payload in constant time. Two ``X25519KeyPair`` instances compute mutual Diffie-Hellman shared secrets and compare them inside nested ``SharedSecret#consume`` blocks via ``Crystal::Ecc::Constant::Sodium.constant_time_equal?``.
* **Post-Quantum Lattice Cryptography**: ``MLKEMKeyPair.generate`` executes NIST FIPS 203 ``ML-KEM-768`` key encapsulation and decapsulation, verifying equality of the 32-byte shared secrets inside nested ``SharedSecret#consume`` blocks via ``Crystal::Pqc::Constant::Sodium.constant_time_equal?``. ``MLDSAKeyPair.generate`` signs and verifies a 3,309-byte NIST FIPS 204 ``ML-DSA-65`` signature over a FIDO2 assertion message.

``[TECH-003]`` TPM 2.0 FIDO2 Credential Persistence and Stream Injection
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* **Fulfills**: ``[FUNC-005]``

``CrystalCryptoSamples.run_tpm2_sample`` instantiates ``Crystal::Tpm2::Tss::TPMDevice`` and ``FIDO2CredentialManager`` to provision a hardware-bound credential persisted in dynamic NV index handles starting at ``0x81010000``. It signs a 32-byte digest under ``SignatureRTracker`` nonce-reuse protection, extracts the real NIST P-256 public key coordinates via ``TPM2_ReadPublic``, and cryptographically verifies the ``(r, s)`` ECDSA signature via ``FIDO2Credential#verify``. It then executes KDFa ``XOR`` and ``AES-128-CFB`` parameter encryption roundtrips on the 32-byte auth value while redacting raw key bytes from the ``IO`` log stream.

Every public entrypoint in ``CrystalCryptoSamples`` accepts ``io : IO = STDOUT`` so that ``spec/crystal_crypto_samples_spec.cr`` injects ``IO::Memory`` to assert on exact output transcripts without writing to terminal ``STDOUT``.

Phase 2 Target Architecture for v0.3.1
--------------------------------------

``[TECH-006]`` Hybrid Classical-PQC Combiner and Canonical CBOR Transcript
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* **Fulfills**: ``[FUNC-006]``

Phase 2 introduces ``CrystalCryptoSamples.run_hybrid_pqc_sample(io : IO = STDOUT) : Nil`` to demonstrate a quantum-resistant hybrid cryptographic ceremony:

#. **Canonical CBOR Public-Key Transcript**: Ephemeral ``X25519KeyPair`` and ``MLKEMKeyPair`` instances execute parallel classical ECDH and post-quantum ``ML-KEM-768`` encapsulation. Both peers' 32-byte ``X25519`` public keys totaling 64 concatenated bytes, the ``ML-KEM-768`` public key, and the ciphertext are serialized into a canonical integer-keyed CBOR map via ``Crystal::Cbor::Fido.encode`` with the exact schema ``{1_i64 => "EVALINUX-HYBRID-V1", 2_i64 => x25519_pub, 3_i64 => mlkem768_pub, 4_i64 => mlkem768_ct}`` to produce ``transcript_cbor``.
#. **Hybrid Key Encapsulation Combiner**: Both 32-byte ``SharedSecret`` buffers are consumed inside nested ``#consume`` blocks and combined with ``transcript_cbor`` using the exact SHA-256 KDF input construction ``SHA256("EVALINUX-HYBRID-KEM-V1" || x25519_ss || mlkem768_ss || transcript_cbor)``, storing the derived 32-byte session key in a guarded ``Crystal::Ecc::Constant::SecureBuffer`` compared via ``with_bytes`` and ``Sodium.constant_time_equal?``.
#. **Composite Dual-Signature Assertion**: ``transcript_cbor`` is signed with both ``Ed25519KeyPair#sign`` and ``MLDSAKeyPair#sign``. Both signatures are serialized into the canonical integer-keyed CBOR assertion map ``{1_i64 => transcript_cbor, 2_i64 => ed25519_sig, 3_i64 => mldsa65_sig}`` and verified in sequence after decoding via ``Crystal::Cbor::Fido.decode``.

``[TECH-007]`` D-Bus CTAP2 Authenticator Service Loop and Rootless Podman Blueprint
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* **Fulfills**: ``[FUNC-007]``

Phase 2 introduces ``CrystalCryptoSamples.run_ctap2_dbus_sample(io : IO = STDOUT) : Nil`` and container packaging:

#. **D-Bus CTAP2 RPC Loop**: Over an authenticated ``UNIXSocket.pair`` ``DBusConnection``, a client fiber encodes a canonical CTAP2 CBOR command frame inside a D-Bus method call to object path ``/org/evalinux/Ctap2Authenticator1``, interface ``org.evalinux.Ctap2Authenticator1``, and method ``MakeCredential`` using the D-Bus signature ``ay`` -> ``ay`` via ``BodyCodec.encode("ay", ...)``. The responder fiber validates the D-Bus routing headers, decodes the ``ay`` byte array via ``Crystal::Cbor::Fido.decode``, signs ``SHA256(rp_id || challenge)`` using ``Crystal::Tpm2::Tss::FIDO2Credential`` and ``Crystal::Pqc::Constant::MLDSAKeyPair``, and returns the canonical CBOR response map ``{1_i64 => cred_id, 2_i64 => r, 3_i64 => s, 4_i64 => pqc_sig, 5_i64 => public_key_x, 6_i64 => public_key_y}`` as a D-Bus ``ay`` ``METHOD_RETURN`` message for self-contained client verification via ``P256Key.verify_public_key`` and ``MLDSAKeyPair#verify``.
#. **Rootless Podman and Systemd Quadlet**: The repository includes ``containers/Containerfile`` for multi-stage Fedora rootless builds and ``containers/crystal-crypto-samples.container`` systemd Quadlet configuration aligned with ``../init/app``.

Phase 3 Target Architecture for v0.4.0
--------------------------------------

``[TECH-008]`` Alpine 1.22.3 Static Musl Builder, Distroless Hummingbird Runtime, and Quadlet UID 65532
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* **Fulfills**: ``[FUNC-008]``

Phase 3 ``v0.4.0`` eliminates dynamic glibc/Fedora container layers and aligns rootless deployment with Project Hummingbird distroless security invariants:

#. **Stage 1 Static Musl Compilation**: ``containers/Containerfile`` Stage 1 builds on ``docker.io/crystallang/crystal:1.22.3-alpine``, strictly using Alpine Linux with zero Debian or Ubuntu base images. It installs ``git make musl-dev gc-dev libsodium-dev libsodium-static openssl-dev openssl-libs-static pcre2-dev pcre2-static libevent-static yaml-static zlib-static`` via ``apk add --no-cache``, resolves shard dependencies, and compiles a self-contained static ELF binary via ``crystal build src/crystal_crypto_samples.cr -o bin/crystal-crypto-samples --static --release --no-debug && strip --strip-all bin/crystal-crypto-samples``.
#. **Stage 2 Project Hummingbird Distroless Runtime**: ``containers/Containerfile`` Stage 2 layers onto ``quay.io/hummingbird/static:latest``, which ships zero shell, zero package manager, ``WORKDIR /tmp``, and canonical non-root UID ``65532``. It copies ``/build/bin/crystal-crypto-samples`` to ``/usr/local/bin/crystal-crypto-samples`` with ``--chown=65532:65532``, sets ``USER 65532:65532``, and configures ``ENTRYPOINT ["/usr/local/bin/crystal-crypto-samples"]``.
#. **Systemd Quadlet UID 65532 Hardening**: ``containers/crystal-crypto-samples.container`` configures ``UserNS=keep-id:uid=65532,gid=65532`` aligned with ``quay.io/hummingbird/static:latest`` alongside ``NoNewPrivileges=true``, ``ReadOnly=true``, ``DropCapability=ALL``, and ``Tmpfs=/tmp:rw,noexec,nosuid,nodev,size=64m``.
#. **Container Makefile Run Target Hardening**: ``containers/GNUmakefile`` updates the ``run`` target from ``--userns=keep-id:uid=10001,gid=10001`` to ``--userns=keep-id:uid=65532,gid=65532`` and adds ``--tmpfs=/tmp:rw,noexec,nosuid,nodev,size=64m`` alongside ``--read-only``, ``--security-opt=no-new-privileges``, and ``--cap-drop=ALL`` so interactive ``make containers-run`` execution enforces the same user-namespace mapping and writable ``/tmp`` boundary as the systemd Quadlet unit.

``[TECH-009]`` Reproducible Alpine 1.22.3 CI and Rendered Documentation Portal
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* **Fulfills**: ``[FUNC-009]``

Phase 3 ``v0.4.0`` pins CI execution to Crystal ``1.22.3`` on Alpine Linux and enforces zero-warning documentation portal assembly:

#. **Deterministic Alpine 1.22.3 CI Baseline**: ``.gitlab-ci.yml`` pins ``default: image:`` to ``crystallang/crystal:1.22.3-alpine`` strictly on Alpine Linux with zero Debian or Ubuntu images, eliminating floating ``latest-alpine`` compiler drift across CI pipelines.
#. **Strict Sphinx and Crystal API Portal Assembly**: ``docs/GNUmakefile`` invokes ``$(SPHINXBUILD) -W -b dirhtml`` so any Sphinx warning fails the build immediately. Root ``GNUmakefile`` adds ``pages`` to ``.PHONY`` and executes ``crystal docs`` plus mandatory ``sphinx-build -W -b dirhtml`` without conditional skipping, assembling rendered Sphinx HTML into ``public/`` and Crystal API documentation into ``public/technical/api/``. The ``pages`` recipe deterministically verifies that ``public/index.html`` and ``public/technical/api/index.html`` exist and rejects any ``.rst`` or ``conf.py`` file leakage under ``public/``.
#. **GitLab Pages Job Alignment**: The ``.gitlab-ci.yml`` ``pages`` job installs ``make bash git libsodium-dev openssl-dev py3-sphinx py3-sphinx_rtd_theme`` and runs ``make pages`` to publish the unified ``public/`` artifact.
