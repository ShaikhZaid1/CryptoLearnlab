# CryptoLearn Lab

An interactive cryptography learning platform built for Computer Engineering students studying Cryptography and System Security (Mumbai University, Semester 6).

---

## What is this?

CryptoLearn Lab is a single HTML file that runs entirely in your browser — no installation, no internet required, no frameworks. It lets you experiment with 14 cryptography algorithms by entering your own values and watching the math happen step by step.

Instead of reading a textbook definition of RSA, you pick two primes, watch the keys get generated, encrypt a number, and decrypt it back. Instead of memorizing the Vigenère formula, you type a message and a key and see every character transformation laid out visually.

---

## How to Run

**Option 1 — Simplest (works for everything except SHA-256)**

Double-click `CryptoLearnLab_v3.html` in your file manager. It opens directly in your browser.

**Option 2 — Full features including SHA-256 (recommended)**

SHA-256 uses the browser's built-in Web Crypto API, which requires either `localhost` or HTTPS. To enable it:

```bash
# If you have Python 3 (most computers do)
python3 -m http.server 8080

# Then open your browser and go to:
http://localhost:8080/CryptoLearnLab_v3.html
```

```bash
# If you have Python 2
python -m SimpleHTTPServer 8080
```

```bash
# If you have Node.js
npx serve .
```

That's it. No `npm install`. No build step. No dependencies.

---

## Algorithms Covered

### Key Exchange
| Algorithm | What you can simulate |
|---|---|
| Diffie-Hellman | Enter prime p, generator g, and two private keys. Watch the shared secret emerge across 5 steps with Alice and Bob visualized. |

### Asymmetric Cryptography
| Algorithm | What you can simulate |
|---|---|
| RSA | Choose two primes. The platform generates public/private keys, encrypts your message, and decrypts it back — with every formula shown. |

### Number Theory (Mathematical Foundations)
| Algorithm | What you can simulate |
|---|---|
| Euclidean Algorithm | Enter any two integers. See the full division table showing how GCD is computed step by step. |
| Extended Euclidean | Find Bézout coefficients (x and y) such that ax + by = gcd(a,b). Computes modular inverse automatically. |
| Fermat's Little Theorem | Verify a^(p-1) ≡ 1 (mod p) for any base and prime. See every power in a table. |
| Euler's Theorem | Compute φ(n), list all coprime integers, verify a^φ(n) ≡ 1 (mod n). |
| Modular Arithmetic | Calculator for addition, subtraction, multiplication, exponentiation, and modular inverse — with a clock visualization. |

### Classical Ciphers
| Algorithm | What you can simulate |
|---|---|
| Caesar Cipher | Enter any text and shift value. See every character transformation with the formula shown per character. Encrypt or decrypt. |
| Playfair Cipher | Enter text and a keyword. The 5×5 grid is built from your key. Click any bigram step to highlight the cells used. |
| Vigenère Cipher | Enter text and a repeating key. See the key cycling and every character shift laid out in a table. Encrypt or decrypt. |

### Symmetric Encryption
| Algorithm | What you can simulate |
|---|---|
| DES | Educational walkthrough of the Feistel structure — Initial Permutation, 16 rounds, the f function with S-boxes, Final Permutation. |
| AES | Visual walkthrough of each round operation — SubBytes (with the S-box transformation shown), ShiftRows, MixColumns, AddRoundKey — using a real 4×4 state matrix. |

### Hashing and Digital Signatures
| Algorithm | What you can simulate |
|---|---|
| SHA-256 | Type any text and compute the real SHA-256 hash using the browser's native Web Crypto API. Run the avalanche demo to see how one extra space changes ~50% of the output bits. |
| Digital Signatures | Enter two primes and a message. The platform generates RSA keys, signs the message with the private key, and verifies it with the public key — step by step. |

### Practice
- **12-question quiz** covering all topics. Select answers, submit, and see which ones you got wrong with the correct answers highlighted.

---

## Project Structure

```
CryptoLearnLab_v3.html    ← entire application, one file
README.md                 ← this file
```

Everything — HTML, CSS, and JavaScript — lives in a single file. There are no external dependencies, no CDN calls, no build tools.

---

## How the Code is Organized

The HTML file is divided into four sections:

**1. CSS** — All styles are in a `<style>` block at the top. Uses CSS variables for the color theme so the dark palette is easy to change.

**2. Sidebar HTML** — Static navigation links. Each link calls `show('page-id')` which swaps the content area.

**3. Math Utilities** — Pure functions at the top of the `<script>` block with no side effects:
- `modpow(base, exp, mod)` — modular exponentiation using JavaScript BigInt to avoid integer overflow
- `gcd_steps(a, b)` — Euclidean algorithm returning every division step
- `ext_gcd(a, b)` — Extended Euclidean returning Bézout coefficients row by row
- `modinv(a, m)` — modular inverse via extended Euclidean
- `isprime(n)` — trial division primality test
- `phi(n)` — Euler's totient with prime factorization
- `caesar(text, shift, decrypt)` — returns result and per-character steps
- `vigenere(text, key, decrypt)` — returns result and per-character steps with key cycling shown
- `pf_grid(key)` — builds Playfair 5×5 matrix from keyword
- `pf_enc(text, key)` — encrypts bigrams and returns which grid rule applied to each pair
- `sha256(text)` — async function using `crypto.subtle.digest`

**4. Page Functions** — One function per algorithm, named `pg_dh`, `pg_rsa`, `pg_euclid`, etc. Each function writes HTML into the `#ct` div. Buttons inside that HTML call separate `run_*` functions that read the input values and update the output section.

**5. Stepper Engine** — A small global object (`STEP`) that holds the current steps array, current index, and the container element ID. `init_stepper(steps, containerId)` sets it up, `render_stepper()` draws it, `gostep(i)` navigates.

---

## Key Design Decisions

**Why a single HTML file?**
Students can download one file, put it anywhere, and open it. No `npm install`, no virtual environment, no path issues. It works on Windows, Mac, and Linux without any setup.

**Why no React or external libraries?**
Earlier versions used React and Babel loaded from CDN. This caused the app to show "Loading..." and freeze if the CDN was slow or blocked on the college network. Vanilla JS with direct DOM manipulation has zero failure points.

**Why BigInt for math?**
JavaScript's regular numbers are 64-bit floats. For RSA and Diffie-Hellman, numbers like `7^15 mod 187` need exact integer arithmetic. `Number.MAX_SAFE_INTEGER` is only 2^53 - 1, so large modular exponentiations overflow silently. Using `BigInt` makes the math exact.

**Why is SHA-256 a real computation?**
Rather than simulating the hash with fake output, the platform calls `crypto.subtle.digest('SHA-256', ...)` — the same function your browser uses for HTTPS. This means the output is always correct, and the avalanche demo shows real bit differences between two real hashes.

---

## Formulas Quick Reference

```
Diffie-Hellman:
  A = g^a mod p        (Alice's public key)
  B = g^b mod p        (Bob's public key)
  S = B^a mod p        (Alice computes shared secret)
  S = A^b mod p        (Bob computes shared secret — same result)

RSA Key Generation:
  n   = p × q
  φ(n) = (p-1)(q-1)
  e   = chosen such that gcd(e, φ(n)) = 1
  d   = e^(-1) mod φ(n)

RSA Encryption / Decryption:
  C = M^e mod n
  M = C^d mod n

Euclidean GCD:
  gcd(a, b) = gcd(b, a mod b)   until b = 0

Extended Euclidean:
  ax + by = gcd(a, b)

Fermat's Little Theorem:
  a^(p-1) ≡ 1 (mod p)          when p is prime, gcd(a,p) = 1
  a^(-1) mod p = a^(p-2) mod p

Euler's Theorem:
  a^φ(n) ≡ 1 (mod n)           when gcd(a, n) = 1

Caesar Cipher:
  Encrypt: C = (P + shift) mod 26
  Decrypt: P = (C - shift + 26) mod 26

Vigenère Cipher:
  Encrypt: C[i] = (P[i] + K[i]) mod 26
  Decrypt: P[i] = (C[i] - K[i] + 26) mod 26

Digital Signature (RSA-based):
  Sign:   S = M^d mod n         (private key d)
  Verify: M = S^e mod n         (public key e)
```

---

## Recommended Study Order

If you are preparing for the Mumbai University Cryptography and System Security exam, work through the topics in this order — each one builds on the previous:

1. **Modular Arithmetic** — every other algorithm uses this
2. **Euclidean GCD** — understand the repeated division
3. **Extended Euclidean** — learn how modular inverse is computed
4. **Fermat's Theorem** — see why a^(p-1) ≡ 1 (mod p)
5. **Euler's Theorem** — generalization of Fermat; explains RSA mathematically
6. **RSA** — now all the math pieces fit together
7. **Diffie-Hellman** — different security assumption (discrete log vs factoring)
8. **Caesar Cipher** — simplest cipher, good baseline
9. **Vigenère Cipher** — understand polyalphabetic substitution
10. **Playfair Cipher** — bigram encryption, 5×5 grid
11. **DES** — understand the Feistel structure
12. **AES** — understand the SP-network and four round operations
13. **SHA-256** — understand one-way functions and avalanche effect
14. **Digital Signatures** — combines hash functions with asymmetric crypto
15. **Quiz** — test yourself

---

## Suggestions for Future Improvement

**Short term**
- Add Elliptic Curve Cryptography (ECC) with a visual curve plot
- Add the Miller-Rabin primality test simulator
- Add a Kasiski test simulator to show how Vigenère is broken
- Add RSA with larger numbers using BigInt throughout

**Medium term**
- Add a "Practice Problems" mode where the platform generates a problem (e.g. "find GCD of 378 and 252") and checks your working
- Add ChaCha20 stream cipher
- Export step-by-step solutions as PDF for exam revision
- Save progress in localStorage so quiz scores persist

**Long term**
- Add HMAC and authenticated encryption (AES-GCM)
- Add a visual Public Key Infrastructure (PKI) chain of trust diagram
- Add side-channel attack demonstrations (timing attacks on RSA)
- Add a comparison mode to run two algorithms on the same input side by side

---

## References

1. Stinson, D. R. — *Cryptography: Theory and Practice*, CRC Press
2. Paar, C. and Pelzl, J. — *Understanding Cryptography*, Springer
3. NIST FIPS 197 — Advanced Encryption Standard (AES)
4. NIST FIPS 46-3 — Data Encryption Standard (DES)
5. RFC 8017 — PKCS #1: RSA Cryptography Specification
6. Diffie, W. and Hellman, M. — *New Directions in Cryptography*, IEEE 1976

---

*This project is built for learning. Do not use these implementations for real security applications — always use audited cryptographic libraries like OpenSSL, libsodium, or the Web Crypto API directly.*
