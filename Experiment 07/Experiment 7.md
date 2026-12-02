# Experiment 7

## Cryptographic hash function properties

## Aim

To compare SHA-256 hashes in a virtual lab, distinguish preimage, second-preimage and collision resistance, and understand how hash comparisons support data-integrity checks.

## Theory

A hash function maps message bytes to a digest. SHA-256 produces 256 bits, represented by 64 hexadecimal characters, regardless of the input length. The same bytes and algorithm produce the same digest. Differences in case, spaces, encoding or line endings can produce different hashes.

A small input change can alter many output bits, illustrating the avalanche effect. This does not mean every output bit must change or that every pair of different inputs must have different hashes. Collisions exist because the set of possible messages is larger than the fixed output space.

The security properties describe three different search problems. Here, `H` is the hash function, `h` is a target digest, and `M`, `M1` and `M2` are messages.

| Property | Given information | Search that should be computationally infeasible |
| --- | --- | --- |
| Preimage resistance | A target digest `h` | Find any `M` such that `H(M) = h` |
| Second-preimage resistance | A specified message `M1` | Find a different `M2` with `H(M2) = H(M1)` |
| Collision resistance | Freedom to choose both messages | Find any distinct `M1` and `M2` with equal hashes |

Preimage search need not recover a uniquely identifiable original message. Guessing candidates from a small or predictable set can still succeed. A failed guess or a pair of unequal hashes illustrates a comparison; it does not prove that any of these search problems is computationally infeasible. The [NIST hash-functions overview](https://csrc.nist.gov/projects/hash-functions) defines these security properties.

A digest comparison can detect a change relative to a trusted reference. A plain hash neither encrypts the message nor authenticates its sender. If an attacker can replace both the message and its reference hash, an unauthenticated comparison alone cannot establish integrity. Authenticated mechanisms such as HMAC or digital signatures address this additional requirement.

## Requirements

A browser with JavaScript enabled and internet access to the [Virtual Labs hash-properties simulation](https://ics-amrt.vlabs.ac.in/exp/cryptographic-hash-properties/simulation.html). Select SHA-256 to reproduce the supplied screenshots. This is a browser exercise; the PDF contains no shell commands or standalone program.

## Inputs and results extracted from the PDF

### Hashing comparison - PDF page 1

The first screen supplies two messages that differ in the case of `A` and `D`. Both contain a single space between the names.

| Field | Recorded value |
| --- | --- |
| Enter Text | `Akhil Dev` |
| Compare Text | `akhil dev` |
| Hashing Algorithm | SHA-256 |
| Comparison result | Hashes differ |

The output column wraps the first digest into groups of four characters. Rejoined without line breaks, the recorded values are:

```text
SHA-256("Akhil Dev")
26c2601c3c24d56ecad84641f72911c5a05427a4a31f40791e4ebf886c84bfe5

SHA-256("akhil dev")
88dd5fa6436616c38bd17e0c1273ca6bebd3131370fe807627c945aa0237c0c9
```

### Preimage challenge - PDF pages 1-2

The hidden input is masked. The screenshot records the following target digest:

```text
86207786e0d362f2879beb362b6c5d82ef227588d7b434d50b3ab5ed4722ee2f
```

The attempt history contains one guess, `akhil dev`, with the same SHA-256 value listed above and a No Match result. The displayed hint says the hidden input has nine characters and starts with `c`. The PDF does not reveal the original input or show a successful match. The target and hint should be recorded afresh if the simulator generates a different challenge.

### Second-preimage challenge - PDF page 2

Here the original message is visible, unlike the preimage challenge.

```text
Original input: secure_message_123
SHA-256: 9e16b1bcd10dd9bb9ab4badd6898fd0fa589a028e7d8634dc83e6ee29c426828

Different input attempted: akhil dev
SHA-256: 88dd5fa6436616c38bd17e0c1273ca6bebd3131370fe807627c945aa0237c0c9
Result: No Match
```

The attempt table shows one trial. Re-entering the original message would reproduce its digest, but would not satisfy the requirement to find a different message.

### Collision-resistance section

The navigation button is visible, but neither PDF page contains a completed collision-comparison result. The final screenshot still shows the original-input panel from the second-preimage exercise. A collision test must therefore be recorded separately before reporting its outcome.

## Procedure

1. Open the simulation, select Hashing and choose SHA-256.
2. Enter `Akhil Dev` and use `akhil dev` as the comparison text. Record both complete digests and the comparison result.
3. Inspect the input-to-binary-to-hash display. Treat its line wrapping as presentation, not as additional characters in the input or digest.
4. Select Preimage, generate the hidden-input hash and record the target. Submit a sample guess and inspect the attempt history. If Get Hint is used, record the extra information supplied.
5. Select Second Preimage and record the displayed original message and hash. To reproduce the PDF, the original message is `secure_message_123`.
6. Enter a different message, such as the recorded `akhil dev`, and select Check Match. Record the candidate digest and result.
7. For the additional collision exercise described in the lab's online procedure, select Collision Resistance, choose SHA-256 and supply two distinct messages. Record both digests and whether they match. Keep this new result separate from the PDF's recorded observations.
8. As further checks, repeat an identical input to examine determinism and compare short and long inputs to examine fixed output length. For a controlled avalanche example, change just one character while keeping the algorithm and other bytes unchanged.

## Observations and result

| Recorded activity | Observation | What the evidence establishes |
| --- | --- | --- |
| Hashing `Akhil Dev` and `akhil dev` | Two different 64-character SHA-256 digests | The case changes affect the digest while its length remains fixed |
| Preimage trial with `akhil dev` | One unsuccessful guess | This candidate does not produce the displayed target hash |
| Second-preimage trial against `secure_message_123` | One unsuccessful candidate | The two recorded messages do not have equal hashes |
| Collision-resistance exercise | No completed result in the PDF | No collision-test outcome can be inferred from these screenshots |

Independent calculations reproduce the three digests whose plaintext inputs are visible: `Akhil Dev`, `akhil dev` and `secure_message_123`. The masked-input target is transcribed from the screenshot; its original input cannot be verified from the supplied evidence.

Both comparison names contain nine ASCII bytes, while `secure_message_123` contains eighteen. All three SHA-256 outputs contain 64 hexadecimal characters. The comparisons illustrate hashing behaviour and the distinct challenge conditions, but a few unsuccessful attempts do not establish a cryptographic security proof. Record actual outcomes when repeating or extending the experiment.

## Conclusion

The virtual lab demonstrates how exact input bytes determine a SHA-256 digest and how preimage and second-preimage challenges differ. Collision resistance concerns the search for any pair of distinct messages with equal hashes. Interpreting the recorded comparisons carefully connects hashing with integrity verification without treating limited examples as proof of security.

## Sources

[Experiment7.pdf](Experiment7.pdf), PDF pages 1-2, provides the input values, hash outputs, hints and attempt results. Each page contains three screenshots; page references use PDF positions.

The [Virtual Labs procedure](https://ics-amrt.vlabs.ac.in/exp/cryptographic-hash-properties/procedure.html) supplies the additional collision-tab workflow. The [NIST hash-functions overview](https://csrc.nist.gov/projects/hash-functions) supports the distinctions between preimage, second-preimage and collision resistance.
