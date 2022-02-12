Ciąg Fibbonacciego - Ciąg liczbowy będący sumą dwóch poprzednich wyrazów. Zakłada on że

![image](https://user-images.githubusercontent.com/44665713/153720016-bbce80cb-66e4-4467-b0f8-7657ef1b2669.png)
```python
def Fibonacci(n):
    if n < 0:
        print("Incorrect input")
    elif n == 0:
        return 0
    elif n == 1 or n == 2:
        return 1
    else:
        return Fibonacci(n-1) + Fibonacci(n-2)
```
