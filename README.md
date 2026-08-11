# Project 20Y48: The Rhapsody Ingestion Barrier (BB3)

## Experimental 5,456-Bit Reversible Wide-State Post-Quantum Candidate

**Rhapsody of Absurdity** is Stage F3 of the experimental Project 20Y48
cryptographic research architecture.

Project 20Y48 investigates an unconventional family of wide-state
transformations built around three independently developed mathematical
systems:

```text
BB1 — MONOLYTH20Y48
        ↓
BB2 — BIREALITY
        ↓
BB3 — RHAPSODY OF ABSURDITY
```

The research explores the combination of:

- very wide native states,
- deterministic reversible transformations,
- multi-stage mathematical constructions,
- exact native-state conservation,
- independent forward and inverse execution,
- unusual geometric transformation structures,
- and high-throughput implementation on modern CPUs.

Rhapsody is currently considered an **experimental post-quantum candidate**.

Post-quantum security is a research objective and has **not** been formally
established.

This repository publishes observable properties, experimental records,
reproducibility results and performance measurements.

The internal mathematical construction of BB2 and BB3 is intentionally
not disclosed.

---

# 1. The Three-Box Architecture

The current Project 20Y48 architecture consists of three stages.

```text
┌─────────────────────────────────────────────┐
│                                             │
│              MONOLYTH20Y48                  │
│                    BB1                      │
│                                             │
│              1,984-bit state                │
│                                             │
└──────────────────────┬──────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────┐
│                                             │
│                 BIREALITY                   │
│                    BB2                      │
│                                             │
│              4,960-bit state                │
│                620 bytes                    │
│                                             │
└──────────────────────┬──────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────┐
│                                             │
│          RHAPSODY OF ABSURDITY              │
│                    BB3                      │
│                                             │
│              5,456-bit state                │
│                682 bytes                    │
│                                             │
└─────────────────────────────────────────────┘
```

Externally relevant native widths:

```text
BB1 = 1,984 bits

BB2 = 4,960 bits
    = 620 bytes

BB3 = 5,456 bits
    = 682 bytes
```

The final Rhapsody state contains:

```text
496 native cells

TOTAL WIDTH = 5,456 bits
SERIALIZED  = 682 bytes
```

The internal decomposition of those cells is deliberately outside the
public specification.

---

# 2. Rhapsody Is Not Published as a Hash Function

Rhapsody should not be interpreted as a conventional fixed-output hash.

The current research implementation is a **reversible wide-state
transformation**.

At the native-state boundary, the system has demonstrated:

```text
FORWARD
    +
INVERSE
    =
EXACT ORIGINAL STATE
```

The distinction is important.

A conventional cryptographic hash intentionally destroys information.

The Project 20Y48 research architecture investigates a different class of
construction in which a transformed native state can preserve a defined
mathematical road back to its original native state.

---

# 3. Complete Forward Cascade

The tested forward architecture is:

```text
ORIGINAL NATIVE STATE
       1,984 bits
           │
           ▼
     ┌───────────┐
     │    BB1    │
     │ MONOLYTH  │
     └─────┬─────┘
           │
           ▼
     BB1 NATIVE STATE
           │
           ▼
     ┌───────────┐
     │    BB2    │
     │ BIREALITY │
     └─────┬─────┘
           │
           ▼
     EXACT BB2 VESSEL
       4,960 bits
        620 bytes
           │
           ▼
     ┌───────────┐
     │    BB3    │
     │ RHAPSODY  │
     └─────┬─────┘
           │
           ▼
     EXACT BB3 VESSEL
       5,456 bits
        682 bytes
```

---

# 4. Complete Inverse Cascade

The inverse experiment does not simply recover a convenient internal
coordinate from BB3 and declare success.

The complete tested return path is:

```text
EXACT BB3 VESSEL
  5,456 bits / 682 bytes
           │
           ▼
        BB3⁻¹
           │
           ▼
EXACT BB2 VESSEL RECONSTRUCTED
  4,960 bits / 620 bytes
           │
           ▼
        BB2⁻¹
           │
           ▼
EXACT BB1 STATE RECONSTRUCTED
           │
           ▼
        BB1⁻¹
           │
           ▼
ORIGINAL NATIVE STATE
       1,984 bits
```

Therefore the experimentally tested complete loop is:

```text
X
│
▼
BB1
│
▼
BB2
│
▼
BB3
│
▼
BB3⁻¹
│
▼
BB2⁻¹
│
▼
BB1⁻¹
│
▼
X
```

or:

```text
BB1 → BB2 → BB3 → BB3⁻¹ → BB2⁻¹ → BB1⁻¹
```

---

# 5. Ultimate Three-Box Return Experiment

The principal full-cascade experiment evaluated:

```text
TOTAL_CASCADE_CASES = 14,100
```

The population contained:

```text
4       structured anchor states

1,984   complete walking-one states

1,984   complete walking-zero states

128     additional deterministic structured states

10,000  deterministic random native states
```

Total:

```text
14,100 complete forward/inverse cascades
```

The result:

```text
EXACT_FINAL_RECOVERIES   = 14,100
FAILED_FINAL_RECOVERIES  = 0

FINAL_CELL_ERRORS        = 0
FINAL_BIT_ERRORS         = 0
```

Walking-bit populations:

```text
WALKING_1_EXACT = 1,984 / 1,984

WALKING_0_EXACT = 1,984 / 1,984
```

---

# 6. Intermediate Vessel Reconstruction

A critical requirement of the experiment was that BB3 could not bypass BB2
during inversion.

BB3 first had to reconstruct the **exact serialized BB2 object**.

Observed:

```text
BB3_682_VESSEL_SERIALIZATION_FAILURES = 0

BB3_TO_BB2_REBUILT_BYTE_ERRORS = 0
```

The reconstructed 620-byte BB2 vessel was therefore byte-identical to the
original BB2 vessel for the tested population.

Only after this reconstruction was BB2 inverse permitted to execute.

This gives the tested path:

```text
BB3 OBJECT
    │
    ▼
BB3⁻¹
    │
    ▼
EXACT BB2 OBJECT
    │
    ▼
BB2⁻¹
```

rather than a shortcut around the intermediate architecture.

---

# 7. Complete External-Control Population

Project 20Y48 uses an external four-decimal experimental control designated:

```text
SOURCE4
```

The complete domain is:

```text
0000 ... 9999
```

For one deterministic native-state witness, the full domain was tested
exhaustively.

Result:

```text
SOURCE4_EXHAUSTIVE_FINAL_FAILURES = 0 / 10,000

SOURCE4_BB2_REBUILD_BYTE_ERRORS   = 0

SOURCE4_SPHERE_RETURN_MISMATCHES  = 0
```

No hand-selected subset was used.

No random SOURCE4 sampling was used.

The complete decimal population was evaluated.

The internal role of SOURCE4 is outside the public specification.

---

# 8. Repetition Tribunal

A successful experiment was not considered sufficient by itself.

The entire ultimate cascade experiment was subsequently executed **five
additional times as fresh process executions**.

Every repetition again evaluated:

```text
14,100 complete cascades
```

Every repetition returned:

```text
EXACT_FINAL_RECOVERIES  = 14,100 / 14,100

FAILED_FINAL_RECOVERIES = 0

FINAL_CELL_ERRORS       = 0

FINAL_BIT_ERRORS        = 0
```

Every repetition also retained:

```text
BB3_682_VESSEL_SERIALIZATION_FAILURES = 0

BB3_TO_BB2_REBUILT_BYTE_ERRORS        = 0

SPHERE_T_RETURN_MISMATCHES             = 0

SOURCE4_EXHAUSTIVE_FINAL_FAILURES      = 0

SOURCE4_BB2_REBUILD_BYTE_ERRORS        = 0

SOURCE4_SPHERE_T_MISMATCHES            = 0
```

---

# 9. Combined Cascade Record

Including the original ultimate experiment and five complete confirmation
executions:

```text
COMPLETE CASCADE RECOVERIES TESTED = 84,600

EXACT FINAL RECOVERIES             = 84,600

FINAL RECOVERY FAILURES            = 0

FINAL BIT ERRORS                   = 0
```

The five confirmation executions produced identical experiment records.

The tested native-state return behavior is therefore reproducible in the
current frozen implementation.

---

# 10. Human-Readable Witness: "1572"

A simple human-readable input was used as an additional witness:

```text
1572
```

The literal bytes were first processed by the external Project 20Y48
absorber.

This produced the native 1,984-bit state entering BB1.

That native state then travelled through the complete architecture:

```text
"1572"
   │
   ▼
EXTERNAL ABSORBER
   │
   ▼
NATIVE 1,984-BIT STATE
   │
   ▼
BB1
   │
   ▼
BB2
   │
   ▼
620-BYTE BB2 VESSEL
   │
   ▼
BB3
   │
   ▼
682-BYTE BB3 VESSEL
   │
   ▼
BB3⁻¹
   │
   ▼
EXACT BB2 VESSEL
   │
   ▼
BB2⁻¹
   │
   ▼
EXACT BB1 STATE
   │
   ▼
BB1⁻¹
   │
   ▼
ORIGINAL 1,984-BIT
ABSORBER-NATIVE STATE
```

Observed:

```text
TEXT_1572_BB2_REBUILD_BYTE_ERRORS = 0

TEXT_1572_SPHERE_T_MISMATCHES     = 0

TEXT_1572_FINAL_CELL_ERRORS       = 0

TEXT_1572_FINAL_BIT_ERRORS        = 0

TEXT_1572_NATIVE_STATE_RECOVERED  = TRUE
```

The witness was repeated successfully in the confirmation executions.

### Important boundary

This experiment demonstrates recovery of the exact **native 1,984-bit
absorber state** entering BB1.

It does not claim that the external absorber itself has been inverted.

Therefore:

```text
682-byte BB3 vessel
    ↓
native 1,984-bit state

VERIFIED FOR THE TESTED CASCADE
```

does **not** imply:

```text
682-byte BB3 vessel
    ↓
arbitrary original-length message

PROVEN
```

Those are different claims.

---

# 11. Deterministic Parallel Execution

Parallel corpus execution has also been checked against a frozen output
oracle.

Test payload:

```text
9,920,000 bytes
```

Frozen oracle:

```text
SHA-256

35c58b3555b308493061e82e8532ef6c81dbf1594d338ed1446fa0ac8b1eabf1
```

Two-worker execution:

```text
SHA-256 =
35c58b3555b308493061e82e8532ef6c81dbf1594d338ed1446fa0ac8b1eabf1

BYTE_IDENTICAL = TRUE
```

Four-worker execution:

```text
SHA-256 =
35c58b3555b308493061e82e8532ef6c81dbf1594d338ed1446fa0ac8b1eabf1

BYTE_IDENTICAL = TRUE
```

The tested parallel implementations therefore reproduced the frozen corpus
oracle exactly.

---

# 12. Performance

The Rhapsody implementation has undergone several optimization generations.

Controlled measurements on the current laboratory platform produced:

```text
Phase-8 controlled single-thread median

≈ 790.79 MB/s
```

Parallel corpus measurements:

```text
2-worker aggregate median

≈ 1,632.88 MB/s
```

and:

```text
4-worker aggregate median

≈ 3,174.54 MB/s
```

For the 682-byte BB3 native vessel, the four-worker result corresponds to
approximately:

```text
3,174.54 MB/s
       ↓
~4.65 million complete
682-byte BB3 native vessels / second
```

Performance measurements describe the tested implementation and hardware
environment.

They are not cryptographic-security metrics.

---

# 13. Development Philosophy

Project 20Y48 deliberately separates:

```text
MATHEMATICS
```

from:

```text
IMPLEMENTATION OPTIMIZATION
```

Once a mathematical stage is frozen, performance work is required to
preserve its output exactly.

Optimization is not permitted to silently change the mathematical
construction.

The development process therefore follows the general principle:

```text
discover
   ↓
challenge
   ↓
audit
   ↓
freeze mathematics
   ↓
optimize implementation
   ↓
verify equivalence
```

This distinction is central to the Project 20Y48 experimental methodology.

---

# 14. Post-Quantum Research Direction

Rhapsody of Absurdity is being investigated as an:

## Experimental Post-Quantum Candidate

The current research record includes:

```text
wide-state transformation

native-state reversibility

multi-stage reversible cascade

exact intermediate-state reconstruction

large deterministic challenge populations

pathological-state testing

reproducible forward/inverse execution

high-throughput implementation
```

These characteristics motivate investigation in a post-quantum context.

They do **not**, by themselves, establish post-quantum security.

In particular, the current experimental record should not be interpreted as
a formal proof of resistance to:

```text
Grover-style quantum search

quantum collision search

structural quantum cryptanalysis

specialized algebraic cryptanalysis

future quantum algorithms
```

No specific quantum-security exponent is claimed by this repository.

The post-quantum question remains an active research target.

---

# 15. Experimental Cryptography Status

Project 20Y48 is experimental cryptographic research.

The current measurements establish properties of the tested implementation.

They provide evidence for:

```text
DETERMINISTIC EXECUTION

NATIVE-STATE REVERSIBILITY

COMPLETE THREE-BOX CASCADE RETURN

EXACT INTERMEDIATE VESSEL RECONSTRUCTION

REPRODUCIBILITY

HIGH IMPLEMENTATION THROUGHPUT
```

They do not constitute a universal proof of:

```text
CRYPTOGRAPHIC SECURITY

POST-QUANTUM SECURITY

COLLISION RESISTANCE

PREIMAGE RESISTANCE

SECOND-PREIMAGE RESISTANCE

AUTHENTICATION SECURITY

SIDE-CHANNEL RESISTANCE

SECURITY AGAINST ALL STRUCTURAL CHALLENGES
```

Independent analysis is therefore not merely accepted.

It is part of the purpose of publishing the experimental record.

---

# 16. Public Disclosure Boundary

This repository deliberately separates **evidence** from **construction
details**.

The following information may be published:

```text
native widths

serialized object sizes

benchmark results

test population sizes

reproducibility results

forward/inverse behavior

external black-box witnesses

experimental methodology

cryptanalytic challenge results selected for publication
```

The following information is not part of the public specification:

```text
BB2 internal mathematical construction

BB3 internal mathematical construction

internal cell decomposition

internal geometry equations

trajectory-generation laws

local transformation authorities

Meeting construction

private permutation tables

candidate-generation methodology

internal constants not explicitly released

optimization implementation

inverse implementation details

complete source code
```

The absence of these details is intentional.

No particular internal architecture should be inferred solely from:

```text
1,984 bits
4,960 bits
5,456 bits
620 bytes
682 bytes
496 cells
```

Those numbers describe observable boundaries.

They do not disclose the internal construction.

---

# 17. Black-Box Evaluation

External technical evaluation can be performed without disclosure of the
complete internal architecture.

Potential evaluation modes include:

```text
known-input / known-output verification

determinism testing

large corpus processing

forward transformation testing

inverse-return demonstrations

throughput benchmarking

cross-platform reproducibility

statistical analysis

structural challenge populations

independent black-box cryptanalysis
```

More extensive technical disclosure may be considered under an appropriate
confidentiality agreement.

---

# 18. Research and Commercial Evaluation

Project 20Y48 is open to serious discussion concerning:

```text
independent cryptographic research

academic evaluation

black-box cryptanalysis

high-throughput transformation research

experimental post-quantum research

hardware implementation studies

confidential technical evaluation

licensing

strategic partnership

technology acquisition
```

No production-security guarantee is implied by availability for evaluation.

Deployment decisions should depend on independent technical review.

---

# 19. Contact

For technical evaluation, research discussion, confidential review,
licensing or acquisition inquiries:

**gznymbrf1@gmail.com**

---

# 20. Current Public Record

```text
================================================================================
PROJECT 20Y48
================================================================================

BB1
MONOLYTH20Y48

NATIVE WIDTH
1,984 bits


BB2
BIREALITY

NATIVE WIDTH
4,960 bits

SERIALIZED WIDTH
620 bytes


BB3
RHAPSODY OF ABSURDITY

NATIVE WIDTH
5,456 bits

SERIALIZED WIDTH
682 bytes

NATIVE CELLS
496


================================================================================
ULTIMATE THREE-BOX RETURN
================================================================================

BB1
 ↓
BB2
 ↓
BB3
 ↓
BB3⁻¹
 ↓
BB2⁻¹
 ↓
BB1⁻¹

RESULT
EXACT ORIGINAL NATIVE STATE


COMPLETE CASCADE RECOVERIES TESTED
84,600

EXACT RECOVERIES
84,600

FINAL RECOVERY FAILURES
0

FINAL BIT ERRORS
0


================================================================================
PERFORMANCE RECORD
================================================================================

CONTROLLED SINGLE-THREAD
~790.79 MB/s

2-WORKER AGGREGATE
~1,632.88 MB/s

4-WORKER AGGREGATE
~3,174.54 MB/s


================================================================================
RESEARCH STATUS
================================================================================

EXPERIMENTAL CRYPTOGRAPHIC CONSTRUCTION

EXPERIMENTAL POST-QUANTUM CANDIDATE

POST-QUANTUM SECURITY
NOT YET FORMALLY ESTABLISHED

INTERNAL BB2 / BB3 MATHEMATICS
NOT PUBLICLY DISCLOSED

================================================================================
```

---

## Project 20Y48

**MONOLYTH20Y48 · BIREALITY · RHAPSODY OF ABSURDITY**

Experimental wide-state cryptographic research.
