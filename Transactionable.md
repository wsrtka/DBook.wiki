### Interfejs
Określa metody, które muszą implementować klasy mające swoje odwzorowanie w bazie danych. 

***

**addToBD** 

Funkcja, dzięki której obiekt danej klasy w Javie dodaje siebie do bazy danych.

**removeFromDB**

Funkcja, która umożliwia obiektowi klasy usunięcie siebie z bazy danych.

**getFromDB**

Funkcja, która umożliwia znalezienie w bazie danych node'y odzwierciedlające obiekty danej klasy. Jako filtr używane są aktualne atrybuty obiektu tej klasy. Wynik często używany razem z metodą **mapResult**, którą również posiada większość klas implementujących ten interfejs.

**update** 

Funkcja umożliwiająca aktualizację odwzorowania obiektu danej klasy w bazie danych.


