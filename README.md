# CaesarCipher (Java)

A simple implementation of the classic Caesar shift cipher for encrypting and decrypting text by shifting letters by a fixed amount.

## How it works
- For each alphabetic character, shift by `k` (wrap A–Z and a–z)
- Non-letters can be preserved unchanged (if implemented)
- Decryption uses shift `-k`

## Build and Run (generic)
```bash
# Compile
javac -d bin $(find src -name "*.java")

# Run (replace Main with your actual main class name)
java -cp bin Main
```

## Example
Shift = 3
- HELLO → KHOOR
- khoor → hello (decrypt with -3)

## Ideas / Next steps
- Command-line arguments: `--mode encrypt|decrypt --shift 3 --text "HELLO"`
- Support reading from files/stdin
- Add unit tests
