# Rodzaje szyfrów
#### 1. Szyfr Cezara

# 1. Szyfr Cezara

***
Metoda kryptografii polegająca na przesunięciu liter alfabetu o klucz
> Użycie klucza **5** z litery **A** zrobi literę **F**, a z litery **Z** zrobi literę **E**

Przykładowy kod do szyfrowania (Python)

```python
def encrypt(text, key):
    enrypted = ""
    for char in text:
        enrypted += chr((ord(char)+key-65)%26+65)
    return enrypted
```
Jednakże _Szyfr Cezara_ jest bardzo łatwo złamać metodą _brute force_ poprzez sprawdzenie wszystkich możliwych kluczy których jest **26**

Przykładowy kod do deszyfrowania(Python)

```python
alphabet = string.ascii_uppercase


def decrypt(encrypted):
    encrypted = encrypted.upper()
    for k in range(1, 26):
        decrypted = ""
        for s in encrypted:
            if s in alphabet:
                n = alphabet.find(s)
                n = n - k
                if n < 0:
                    n = n + len(alphabet)
                decrypted = decrypted + alphabet[n]
            else:
                decrypted = decrypted + s
        print("Key #{0:<3} '{1}'".format(k, decrypted))


decrypt("fhcduqwrqnxuzd")

```
