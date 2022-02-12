# Palindromy
Palindrom wyraz czytany od przodu i od tylu jest taki sam, np. "ala", "kajak", "wódy żal dla żydów" ale również liczby mogą być palindromem, np. 2137312

```python
def czyPalindrom(x):
    x = x.lower().replace(" ", "")
    return x == x[::-1]
```