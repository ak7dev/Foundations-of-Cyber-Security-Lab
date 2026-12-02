# Experiment 6

## Data transformation within the MD5 hashing algorithm

## Aim

To follow the MD5 transformation process in a virtual lab, examine padding and buffer operations, and generate the 128-bit digest of the supplied input message.

## Theory

MD5 maps an input message to a 128-bit digest, normally written as 32 hexadecimal characters. It is deterministic: identical input bytes produce the same digest. Capitalisation, spaces, encoding and a trailing newline can change those bytes. Hashing does not provide a decryption operation that recovers the message.

The message is extended with a `1` bit followed by zeros until its length is 448 modulo 512. A 64-bit representation of the original bit length is then appended in little-endian order, producing a whole number of 512-bit blocks. Padding is added even when the original length is already 448 modulo 512.

Each block contains sixteen 32-bit message words. Four 32-bit state words begin with the following hexadecimal values.

```text
A = 0x67452301
B = 0xEFCDAB89
C = 0x98BADCFE
D = 0x10325476
```

Each block undergoes 64 operations arranged in four rounds of 16. The rounds use the following bitwise functions, together with a selected message word, a fixed constant, addition modulo 2^32 and circular left rotation.

| Round | Function |
| --- | --- |
| 1 | `F(B,C,D) = (B AND C) OR ((NOT B) AND D)` |
| 2 | `G(B,C,D) = (B AND D) OR (C AND (NOT D))` |
| 3 | `H(B,C,D) = B XOR C XOR D` |
| 4 | `I(B,C,D) = C XOR (B OR (NOT D))` |

Circular rotation wraps displaced bits around instead of discarding them. The sine-derived constants are fixed algorithm parameters, not fresh random values or secret keys. After processing a block, the working values are added to the block's incoming state. The final A, B, C and D words are emitted in little-endian byte order to form the digest.

The simulation illustrates the operations, but MD5 is unsuitable where collision resistance is required, including digital signatures. Two distinct messages can be deliberately constructed with the same MD5 digest. See [RFC 6151](https://www.rfc-editor.org/rfc/rfc6151) for this security limitation.

## Requirements

A browser with JavaScript enabled and internet access to the [Virtual Labs MD5 simulation](https://ics-amrt.vlabs.ac.in/exp/md5-data-transformation/simulation.html). The supplied PDF records a browser exercise; it contains no shell commands or standalone program.

## Inputs and simulation stages extracted from the PDF

PDF page 1 uses this exact input, with uppercase `A` and `D`, no space and no trailing newline.

```text
AkhilDev
```

The screenshots show the following controls and stages in order. Page numbers refer to the three PDF pages, each containing four screenshots.

| Control or stage | Meaning in the demonstration | PDF page |
| --- | --- | --- |
| Padding / Generate | Accept the message and display its padded block | 1 |
| Initialization | Introduce state words A, B, C and D | 1 |
| Add Function | Apply the round function to B, C and D | 1 |
| Add Buffer A | Include A in the intermediate sum | 2 |
| Add Sub-Blocks | Include the selected 32-bit message word, labelled `M[i]` | 2 |
| Add Constants | Include the step constant, labelled `T[k]` | 2 |
| Circular Shift | Rotate the intermediate value | 2 |
| Buffer Update | Add B to the rotated value | 3 |
| Store in Buffer B | Show the newly calculated value in B | 3 |
| Buffer Shift | Rearrange the working state for the next operation | 3 |
| Show MD5 Hash Value | Display the final 32-character digest | 3 |

## Procedure

1. Open the simulation and select Padding.
2. Enter `AkhilDev` and select Generate. Preserve the exact case and spacing when reproducing the recorded result.
3. Inspect the message-padding display and record the character count, input-bit count and padding-bit count. Use the block display to distinguish padding from the appended length field.
4. Select Initialization and identify the four state words.
5. Advance through Add Function, Add Buffer A, Add Sub-Blocks, Add Constants and Circular Shift. Relate each diagram element to the operations described in the theory.
6. Continue through Buffer Update, Store in Buffer B and Buffer Shift. Distinguish the illustrated operation from the complete set of 64 operations required for each block.
7. Select Show MD5 Hash Value and record the complete digest.
8. As additional checks, repeat the same input and then change one character. Compare the digests and their lengths. These repeat runs are suggested checks, not additional results captured in the PDF.

## Observations and result

The padding screen on PDF page 1 records eight characters, 64 input bits and 384 padding bits. For this ASCII input, the calculation is:

| Component | Size |
| --- | --- |
| Original message: 8 bytes | 64 bits |
| Padding: one `1` bit followed by 383 zero bits | 384 bits |
| Appended original-length field | 64 bits |
| Total processed message | 512 bits, or one block |

Thus `64 + 384 = 448` before the length field is appended, and `64 + 384 + 64 = 512` afterwards. The sidebar wording about being 448 bits short of a block is inaccurate: this padding stage leaves 64 bits for the length field. Character count equals byte count for this ASCII example; it need not do so for general UTF-8 text.

The final screenshot on PDF page 3 displays:

```text
MD5("AkhilDev") = 7757a9972f5bbcd49d0456cc09b46a85
```

An independent calculation using the exact eight input bytes reproduces this value. Its 32 hexadecimal characters represent 128 bits. The screenshots document the illustrated transformation stages and final digest; they do not display numerical state values for every internal operation.

## Conclusion

The virtual lab connects message padding, block processing, bitwise functions, modular addition and buffer updates with the generation of an MD5 digest. The recorded input produces the verified 128-bit result shown above. This exercise explains hashing mechanics while also distinguishing a correct digest calculation from the security properties required of a modern cryptographic application.

## Sources

[Experiment6.pdf](Experiment6.pdf), PDF pages 1-3, provides the input, simulation sequence, padding counts and final digest. Page references use PDF positions rather than screenshot numbers.

[RFC 1321](https://www.rfc-editor.org/rfc/rfc1321) specifies MD5's padding, byte order and transformations. [RFC 6151](https://www.rfc-editor.org/rfc/rfc6151) updates its security considerations.
