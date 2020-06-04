### Klasa
Implementuje interfejs **Transactionable**. Odwzoruje użytkownika (aktora) systemu. Dziedziczą po niej klasy **Employee** oraz **Customer**.
Zawiera podstawowe informacje o użytkowniku systemu (informacje wspólnie zarówno dla pracownika, jak i zwykłego klienta).

***

### Atrybuty

    **id**: numer id użytkownika,
    **name**: imię użytkownika,
    **surname**: nazwisko użytkownika,
    **email**: adres email użytkownika,


***

### Metody

**addOffer** 

Funkcja umożliwia dodanie oferty sprzedaży.

**addInvoice** 

Funkcja umożliwia złożenie zamówienia.

**listMyInvoices** 

Funkcja umożliwia wypisanie własnych zamówień.

**listMyOffers** 

Funkcja umożliwia wypisanie własne oferty sprzedaży.

**calculateInvoice** // funkcja umożliwia obliczenie ceny swojego zamówienia,
