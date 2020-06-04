### Klasa
Generuje niepowtarzalne ID dla każdego obiektu w bazie. Posiada dwa konstruktory. Pierwszy generuje id od 0, a drugi przyjmuje nazwę klasy oraz transakcję, za pomocą której wyszukuje najwyższy numer id w bazie dla danej klasy i generuje id od tego numeru. Każda klasa mająca odwzorowanie w bazie danych posiada jeden statyczny obiekt tego typu, ustawiany przez klasę **DBookApplication** przy uruchomieniu aplikacji.

***

**getNextID** 

funkcja zwraca następny wolny numer ID,
