# Silnia
Silnia z **n** to iloczyn liczb całkowitych dodatnich mniejszych bądź równych n. 
Wzór na silnię to 
>**(n-1)!\*n**
```python
def silnia(x):
    if x==0:
        return 1
    return silnia(x-1) * x
```