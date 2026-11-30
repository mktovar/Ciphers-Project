# Ciphers: Caesar & Substitution Cipher Decryptor for C++

## My Objective
A C++ program that encrypts and decrypts text using Caesar and substitution ciphers. The main goal of this project was to crack a substitution cipher automatically, without knowing the key, by scoring how "English-like" the decrypted text is.

## How It Works
- **Caesar decrypt:** tries all 26 shifts and keeps any result where more than half the words appear in a dictionary file.
- **English-ness score:** breaks text into 4-letter parts and adds up how common each one is in english.
- **Substitution decrypt:** uses a technique of hill climbing. It starts with a random key then swaps two letters. It keeps the swap if the score improves. It stops after 1000 swaps in a row with no improvement, then repeats the whole process 25 times and keeps the best key.
- **File mode:** decrypts an entire text file and writes the result to a new file, keeping the original style.

**Tools:** C++, VS Code, Git, `fstream` / `sstream` / `vector`

<img width="543" height="418" alt="image" src="https://github.com/user-attachments/assets/466261d2-a4ec-424e-a0d7-6b8f778b9716" />
