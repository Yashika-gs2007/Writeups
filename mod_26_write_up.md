# Mod 26 (Cryptography, 10 pts) — picoCTF 2021

## Challenge Overview
The challenge asks us to decrypt a short ciphertext string encoded with **ROT13**—a simple Caesar shift cipher that rotates each letter in the English alphabet by 13 positions. The goal is to recover the original `picoCTF{...}` flag.

## evidence ,files or things given to you for the challenge
* **Target / URL / Host:** N/A (offline ciphertext challenge on picoGym)
* **Files provided:** None — ciphertext given directly in the prompt:
  `cvpbPGS{arkg_gvzr_V'yy_gel_2_ebhaqf_bs_ebg13_hyLicInt}`
* **Hints (if any):** *"This can be solved online if you don't want to do it by hand!"*

## Approach & Walkthrough
1. **Initial inspection:** Comparing the prefix `cvpbPGS{` to the known picoCTF flag format `picoCTF{` shows a constant shift of 13 letters across the alphabet (`c` → `p`, `v` → `i`, `p` → `c`, `b` → `o`). Digits, underscores, apostrophes, and curly braces remain unchanged.
2. **Observation / clue found:** Because the English alphabet has 26 letters, shifting by 13 is symmetric—applying ROT13 to ciphertext reverses the shift back to plaintext: $(x + 13 + 13) \bmod 26 \equiv x$.
3. **Testing / decoding:** Instead of relying on an online decoder, we can decode the string locally with Python's built-in `codecs` module or `tr` in the terminal.
   ```python
   import codecs

   ciphertext = "cvpbPGS{arkg_gvzr_V'yy_gel_2_ebhaqf_bs_ebg13_hyLicInt}"
   print(codecs.decode(ciphertext, "rot_13"))
   ```

## Solution
Running the Python one-liner above decodes every alphabetic character by shifting it 13 positions modulo 26 while preserving punctuation and digits:

```bash
python3 -c 'import codecs; print(codecs.decode("cvpbPGS{arkg_gvzr_V'\''yy_gel_2_ebhaqf_bs_ebg13_hyLicInt}", "rot_13"))'
```

Output:
```text
picoCTF{next_time_I'll_try_2_rounds_of_rot13_ulYvpVag}
```

## Flag
`picoCTF{next_time_I'll_try_2_rounds_of_rot13_ulYvpVag}`

## Key Takeaways
- **What worked / pattern spotted:** **ROT13 (Substitution / Caesar Shift Cipher)** — every letter shifts by a fixed offset of 13 modulo 26, making encryption and decryption the exact same operation. Known-plaintext prefixes like `picoCTF{` immediately expose simple shift ciphers.
- **Security lesson:** ROT13 is **obfuscation, not encryption**. There is no secret key, and applying it twice ("2 rounds of rot13") just returns the original plaintext.
- **Tool/command to remember:** `codecs.decode(text, "rot_13")` in Python or `tr 'A-Za-z' 'N-ZA-Mn-za-m'` in bash.