# Metody sortowania
#### 0. Podsumowanie
#### 1. Sortowanie bąbelkowe
#### 2. Sortowanie przez wybór
#### 3. Sortowanie przez wstawianie
#### 4. Sortowanie przez zliczanie
#### 5. Sortowanie pozycyjne
#### 6. Sortowanie przez scalanie
#### 7. Sortowanie szybkie

# 0. Podsumowanie
## Podsumowanie właściwości metod sortowania: 
**_Ta tabela jest źle zrobiona xd Jeśli ktoś ma dobrze zrobioną to niech ją edytuje_**
| Metoda           | Stabilność | Dodatkowa tablica | Insitu | Zależność od danych | Metoda porównania | Czas liniowy | Dzieli i zwyciężaj | Złożoność |
|------------------|------------|-------------------|--------|---------------------|-------------------|--------------|--------------------|-----------|
| Bąbelkowe        | TAK        | NIE               | TAK    | NIE                 | TAK               | NIE          | NIE                | O(n<sup>2</sup>)    |
| Przez wybór      | NIE        | NIE               | TAK    | TAK                 | TAK               | NIE          | NIE                | O(n<sup>2</sup>)    |
| Przez wstawianie | TAK        | NIE               | TAK    | TAK                 | TAK               | NIE          | NIE                | O(n<sup>2</sup>)    |
| Przez zliczanie  | TAK        | TAK               | TAK    | TAK                 | NIE               | TAK          | NIE                | O(m+n)    |
| Pozycyjne        | TAK        | NIE               | NIE    | ???                 | NIE               | TAK          | TAK                | O(n*logn) |
| Przez scalanie   | TAK        | TAK               | NIE    | TAK                 | TAK               | NIE          | TAK                | O(n*logn) |
| Szybkie          | NIE        | NIE               | TAK    | TAK                 | TAK               | NIE          | TAK                | O(n*logn) |


# 1. Sortowanie bąbelkowe [(źródło)](http://www.algorytm.edu.pl/algorytmy-maturalne/sortowanie-babelkowe.html)

| Stabilność | Dodatkowa tablica | Insitu | Zależność od danych | Metoda porównania | Czas liniowy | Dzieli i zwyciężaj | Złożoność |
|------------|-------------------|--------|---------------------|-------------------|--------------|--------------------|-----------|
| TAK        | NIE               | TAK    | NIE                 | TAK               | NIE          | NIE                | O(n<sup>2</sup>)    |

### Opis:

Metoda sortowania polegająca na porównaniu dwóch sąsiadujących ze sobą elementów, jeżeli pierwszy element jest większy od drugiego to są one zamieniane  miejscami. Kiedy pętla dojdzie do końca tablicy to operacja jest powtarzana znowu, tym razem do elementu o indexie o jeden mniejszym niż poprzedni. Pętla wykonuję się do momentu aż drugi iterator nie dojdzie do końca tablicy. 

### Kod:

Przykładowy kod sortujący tablicę metodą bąbelkową (Python):
```python
def bSort(tab):
    for i in range(0, len(tab)):
        for j in range(1, len(tab) - i):
            if tab[j - 1] > tab[j]:
                tab[j - 1], tab[j] = tab[j], tab[j - 1]
    return tab

```
# 2. Sortowanie przez wybór [(źródło)](http://www.algorytm.edu.pl/algorytmy-maturalne/sortowanie-przez-selekcje-wybieranie.html)

| Stabilność | Dodatkowa tablica | Insitu | Zależność od danych | Metoda porównania | Czas liniowy | Dzieli i zwyciężaj | Złożoność |
|------------|-------------------|--------|---------------------|-------------------|--------------|--------------------|-----------|
| NIE        | NIE               | TAK    | TAK                 | NIE               | NIE          | NIE                | O(n<sup>2</sup>)    |
### Opis: 

Metoda sortowania polegająca na znalezieniu najmniejszego elementu w zbiorze i podstawieniu go na pozycję pierwszą. Następnie znowu szukany jest najmniejszy element (z pominięciem wcześniej już znalezionych) i podstawiany jest na kolejną pozycję. Operacja jest powtarzana do przedostatniego elementu tablicy

### Kod: 

Przykładowy kod sortujący tablicę metodą przez wybór (Python):

```python

def wSort(tab):
    for i in range(0, len(tab) - 1):
        minIndex = i
        for j in range(i, len(tab)):
            if tab[j] < tab[minIndex]:
                minIndex = j
        tab[i], tab[minIndex] = tab[minIndex], tab[i]
    return tab

```