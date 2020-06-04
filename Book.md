### Klasa
Implementuje interfejs **Transactionable**.
Węzeł zawiera podstawowe informacje o książce.

***

### Atrybuty

**id**: numer id książki,

**title**: tytuł książki,

**price**: cena książki,

**type**: typ książki (podręcznik, zeszyt ćwiczeń, repetytorium, inne),

**publisher**: wydawca książki,

**semester**: semestr na jakim książka jest używana,

**author**: autor książki,

**isbn**: numer isbn książki,

**state**: stan książki (dostępna, zarezerwowana, zakupiona)

***

### Metody

**claimBook** 

Funkcja pozwala oznaczyć książkę jako sprzedaną.

**reserveBook** 

Funkcja pozwala oznaczyć książkę jako zarezerwowaną.

**disclaimBook** 

Funkcja pozwala oznaczyć książkę jako możliwa do sprzedaży (jeżeli osoba, która ją zarezerwowała, zdecydowała się jej nie kupować).
