Register Component Layering Plan (Draft)
=======================================

:link_to_translation:`zh_CN:[中文]`

This document is a planning note rather than an implementation commitment. Its purpose is to define a component strategy, in addition to the existing ``soc`` / ``LL`` / ``HAL`` stack, that better serves direct register users, third-party platform integrators, and AI Agents.

Background
----------

ESP-IDF already provides the following layers:

- ``soc``: chip-specific register and capability descriptions such as ``*_reg.h``, ``*_struct.h``, and ``soc_caps.h``;
- ``LL``: short static inline functions that wrap register field access;
- ``HAL``: functions that abstract a sequence of hardware operations for higher-level drivers;
- ``driver``: application-facing drivers that may depend on OS primitives.

This architecture works well for driver implementation, but two gaps remain:

1. ``LL`` / ``HAL`` are explicitly treated as experimental, non-public APIs, so they are not suitable as long-term stable interfaces;
2. direct register users lack a public layer that is still low-level, but version-stable;
3. AI Agents can inspect raw register headers, but lack a stable semantic layer and machine-readable metadata.

Goals
-----

This plan needs to satisfy three user groups:

1. **Framework developers**

   - Need a pure register-facing layer for cross-chip hardware control;
   - Need a clean way for third-party platforms to strip ESP-IDF OS dependencies and replace the driver framework with their own;
   - Do not want to be tightly coupled to the ESP-IDF driver model.

2. **ESP-IDF users who directly operate registers**

   - Need a stable register interface across IDF version upgrades;
   - Expect register-operation bug fixes to arrive through normal IDF upgrades;
   - Prefer upstream fixes rather than local workarounds;
   - Typical examples include small LP-related libraries.

3. **AI Agents**

   - Need an effective way to directly use or reference register components in bare-metal contexts;
   - Need a clear distinction between stable interfaces and internal-only layers;
   - Need machine-readable register semantics and examples, not only scattered macros.

Non-goals
---------

This plan does **not** aim to:

- immediately turn all ``LL`` / ``HAL`` into stable public APIs;
- eliminate all chip-to-chip register differences;
- replace the driver layer with a register layer;
- encourage application-side workaround forks outside the stable register layer.

Design Principles
-----------------

1. **Separate raw register description from stable register APIs**

   Raw register definitions should continue to evolve quickly with new silicon. Stable APIs should expose only long-term semantic operations.

2. **Separate register semantics from platform integration**

   Direct register operation should not require FreeRTOS, the ESP-IDF driver model, or a specific lock implementation.

3. **Bug fixes must converge upstream**

   Problems in the stable register layer should be fixed once upstream so that applications benefit by upgrading IDF.

4. **AI consumability is a first-class goal**

   Human-readable headers are not enough. The design should also provide machine-readable descriptions of peripherals, fields, constraints, shared resources, and examples.

5. **Reuse the existing stack whenever possible**

   ``soc``, ``LL``, and ``HAL`` should remain in place. New components should plug into the current stack rather than replace it.

Recommended Solution: three new components plus one reused component
--------------------------------------------------------------------

The recommended combination is:

1. reuse the existing ``soc`` component as the **raw register description layer**;
2. add a new ``esp_reg`` component as the **stable register API layer**;
3. add a new ``esp_reg_port`` component as the **platform integration layer**;
4. add a new ``esp_reg_schema`` component as the **machine-readable metadata layer**.

In this model, ``LL`` / ``HAL`` keep their current role and continue to primarily serve ESP-IDF driver development and new-chip adaptation, rather than carry the burden of a stable public register API.

The suggested layering is:

.. code-block:: text

    driver / app / bare-metal library / AI-generated code
                        |
                    esp_reg
                        |
                 esp_reg_port
                        |
                 soc + silicon metadata
                        |
                    raw registers

    LL / HAL remain as internal implementation layers for IDF drivers

Component 1: ``soc`` (keep, but narrow the positioning)
-------------------------------------------------------

``soc`` should continue to be the source of raw chip register truth, with a clearer positioning:

- **Responsibilities**

  - Provide ``*_reg.h``, ``*_struct.h``, ``soc_caps.h``, and ``reg_base.h``;
  - Track the real hardware register implementation;
  - Serve as the factual source for generators, LL, the stable register layer, and schema generation.

- **Users**

  - New-chip adaptation work;
  - Code generators;
  - Implementers of ``LL``, ``esp_reg``, and ``esp_reg_schema``.

- **Stability**

  - No application-level stability promise;
  - File layout, field names, and macro organization may evolve with chip support;
  - Keep treating it as implementation detail, not as the long-term stable public interface.

Component 2: ``esp_reg`` (new stable register API layer)
--------------------------------------------------------

``esp_reg`` is the core of this plan. It targets users who want direct hardware control but do not want ``LL`` / ``HAL`` compatibility breakage.

- **Responsibilities**

  - Provide public, stable, and as cross-chip as possible register-operation APIs;
  - Hide volatile field names, bit shifts, masks, revision differences, and shared-register details inside the implementation;
  - Expose semantic register actions rather than raw per-chip field naming.

- **Suggested API granularity**

  ``esp_reg`` should not simply duplicate ``LL`` with one function per field, otherwise it will still break frequently as hardware changes. Instead, its API should center around:

  - clock / reset / enable / disable operations;
  - FIFO access, status bits, interrupt pending / clear;
  - common LP peripheral start / stop / wake-up / retention configuration;
  - atomic actions that a real user actually needs to write;
  - capability queries that must remain public.

- **What it should avoid exposing**

  - Raw bit-field naming;
  - Temporary fields that only exist on a single chip revision;
  - Operations that require the caller to understand internal shared-register coupling.

- **Implementation strategy**

  - Depend internally on ``soc``;
  - Reuse existing ``LL`` where useful, but never re-export unstable ``LL`` APIs;
  - Centralize shared-register, clock-gating, and reset-chain handling in this layer.

- **Stability**

  - Public API following normal ESP-IDF compatibility rules;
  - Prefer additive expansion for new functionality;
  - Keep published semantics stable even while new chips are added;
  - Fix known register bugs in this layer first.

Component 3: ``esp_reg_port`` (new platform integration layer)
--------------------------------------------------------------

``esp_reg_port`` does not define *what* register actions mean. It defines *how* those actions safely connect to different platforms.

- **Responsibilities**

  - Define the thinnest possible platform dependency boundary;
  - Provide hooks for MMIO read/write, memory barriers, critical sections, and shared-register guards;
  - Allow third-party platforms to reuse ``esp_reg`` without pulling in ESP-IDF driver or OS concepts.

- **Why this should be separate**

  If ``esp_reg`` depends directly on FreeRTOS, ``esp_private/periph_ctrl.h``, or existing driver locks, the stable register API becomes tied back to ESP-IDF internals and stays hard to reuse elsewhere.

- **Suggested contents**

  - ``esp_reg_port_enter_critical()`` / ``esp_reg_port_exit_critical()``;
  - ``esp_reg_port_read32()`` / ``esp_reg_port_write32()``;
  - minimal atomic protection interfaces for shared clock/reset domains;
  - optional barrier, delay, and poll-timeout helpers.

- **Stability**

  - Meant for platform integrators, so it should change much less frequently than current ``HAL``;
  - Keep the abstraction thin instead of growing a new driver model.

Component 4: ``esp_reg_schema`` (new AI / tooling metadata layer)
-----------------------------------------------------------------

``esp_reg_schema`` is designed for AI Agents, code generators, static analysis tools, and developers who need register semantics quickly.

- **Responsibilities**

  - Output machine-readable register semantics in JSON, YAML, or another compact format;
  - Describe peripherals, instances, fields, capabilities, shared resources, and revision differences;
  - Map stable API names to raw field names;
  - Provide minimal examples and constraints that AI can consume directly.

- **Key content**

  - Which register operations should go through ``esp_reg``;
  - Which raw fields are internal-only implementation details;
  - Which shared registers require atomic protection;
  - Which features are gated by ``soc_caps`` or chip revision;
  - Which interfaces are safe for bare-metal use.

- **Why this should be separate**

  Humans can reconstruct semantics by reading ``*_reg.h``, ``*_struct.h``, and ``*_ll.h`` together. AI and generators need structured facts instead of inference from scattered headers.

Relationship with existing ``LL`` / ``HAL``
-------------------------------------------

This plan does not replace ``LL`` / ``HAL``. It clarifies responsibilities:

.. list-table:: Suggested responsibility boundaries
   :widths: 18 18 18 46
   :header-rows: 1

   * - Layer
     - Public
     - Stable
     - Primary purpose
   * - ``soc``
     - No
     - No
     - Raw register and chip capability description
   * - ``LL``
     - No
     - No
     - Translate field access into short functions for driver implementation
   * - ``HAL``
     - No
     - No / weak
     - Abstract hardware operation steps for drivers and porting
   * - ``esp_reg_port``
     - Yes
     - Yes
     - Provide the minimum platform dependency hooks
   * - ``esp_reg``
     - Yes
     - Yes
     - Provide stable register semantic APIs
   * - ``esp_reg_schema``
     - Yes
     - Yes
     - Provide AI/tool-consumable metadata

In practice:

- driver developers can keep using ``LL`` / ``HAL``;
- direct register users should prefer ``esp_reg``;
- AI Agents should prefer ``esp_reg_schema`` and ``esp_reg``, and only fall back to ``soc`` / ``LL`` when necessary.

How this serves the three user groups
-------------------------------------

1. Framework developers
^^^^^^^^^^^^^^^^^^^^^^^

Recommended combination: ``soc`` + ``esp_reg_port`` + ``LL/HAL``.

- ``soc`` provides the silicon-facing truth source;
- ``esp_reg_port`` makes the low-level stack detachable from ESP-IDF OS assumptions;
- ``LL/HAL`` keep serving driver implementation and hardware-step abstraction;
- when a stable public register surface is needed, expose ``esp_reg`` on top.

2. Direct register users
^^^^^^^^^^^^^^^^^^^^^^^^

Recommended combination: ``esp_reg`` + ``esp_reg_port``.

- Users depend only on stable public headers;
- API semantics remain compatible across IDF minor updates;
- Fixes arrive by upgrading IDF, not by cloning local register workarounds;
- LP-oriented small libraries can sit directly on top of this layer.

3. AI Agents
^^^^^^^^^^^^

Recommended combination: ``esp_reg_schema`` + ``esp_reg``.

- AI reads the schema first to understand capability matrices, constraints, and recommended APIs;
- then it uses ``esp_reg`` examples to generate bare-metal code;
- it only drops to raw ``soc`` headers for deep bring-up cases not yet covered by the schema.

Stability and versioning strategy
---------------------------------

Each layer should follow a different compatibility policy:

.. list-table:: Suggested versioning strategy
   :widths: 20 20 60
   :header-rows: 1

   * - Component
     - Compatibility level
     - Suggested policy
   * - ``soc``
     - Internal
     - May evolve with chip adaptation; no public compatibility promise
   * - ``LL`` / ``HAL``
     - Internal / experimental
     - Keep not guaranteeing minor-version compatibility
   * - ``esp_reg_port``
     - Public
     - Expand only when necessary; avoid renames or semantic changes
   * - ``esp_reg``
     - Public
     - Keep minor-version compatibility; converge bug fixes upstream
   * - ``esp_reg_schema``
     - Public
     - Let schema versions evolve independently while preserving backward-readable formats

The most important point is:

**the stability promise should be built on ``esp_reg`` / ``esp_reg_port`` / ``esp_reg_schema``, not on ``LL`` / ``HAL``.**

Suggested directory layout
--------------------------

The component layout could look like:

.. code-block:: text

    components/
      soc/                     # existing, raw register source of truth
      esp_reg/                 # new stable register API
        include/esp_reg/
        src/
        port/
      esp_reg_port/            # new platform hook interface
        include/esp_reg_port/
      esp_reg_schema/          # new machine-readable metadata
        schema/
        tools/

Suggested first landing scope
-----------------------------

Do not try to cover every peripheral at once. Start with a small set that best demonstrates the value:

1. **LP-related peripherals first**

   These users have the strongest need for lightweight, stable, bare-metal-friendly interfaces and are the most exposed to ``HAL`` churn.

2. **Modules with obvious shared-register risks**

   Clock/reset/enable chains and similar modules are strong candidates because they benefit most from centralized fixes in ``esp_reg``.

3. **Common AI generation targets**

   GPIO, UART, timers, LP WDT, and LP Timer should get schema coverage and examples early.

Suggested phases:

- **Phase 1**: define the minimal ``esp_reg_port`` interface and choose 2-4 pilot peripherals;
- **Phase 2**: publish the first stable ``esp_reg`` APIs and document when it should replace direct ``LL/HAL`` use;
- **Phase 3**: generate ``esp_reg_schema`` for AI and tooling;
- **Phase 4**: decide whether more internal IDF mini-drivers should migrate onto ``esp_reg``.

Main risks and responses
------------------------

1. **The API becomes too thin and collapses into another unstable LL**

   - Response: define APIs around user-visible semantic actions instead of one function per field.

2. **The API becomes too thick and turns into another HAL**

   - Response: keep ``esp_reg`` at register semantics, not full driver lifecycle abstraction.

3. **Third-party platforms still feel too coupled to IDF**

   - Response: move MMIO, critical section, barrier, and related hooks fully into ``esp_reg_port``.

4. **AI still misuses shared registers**

   - Response: explicitly mark shared resources, unsafe paths, and required guards in ``esp_reg_schema``.

Conclusion
----------

To satisfy all three goals at once - efficient new-chip adaptation for driver developers, stable interfaces for direct register users, and reliable direct usage by AI - the right answer is not to keep expanding the role of ``HAL``. Instead, the stack should be clearly split into three asset groups:

- **``soc``**: the raw register truth layer;
- **``esp_reg`` + ``esp_reg_port``**: the public, stable, portable register capability layer;
- **``esp_reg_schema``**: the structured knowledge layer that AI and tools consume first.

This approach reuses the existing ``soc`` / ``LL`` / ``HAL`` investment while decoupling fast silicon adaptation from external stability promises.
