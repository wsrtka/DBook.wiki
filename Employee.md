### Klasa
Dziedziczy po klasie **User**. Implementuje dodatkowe funkcje dostępne tylko dla pracowników zaangażowanych w giełdę.

***

**listSomeoneInvoices** 

Funkcja pozwala wypisać zamówienia klienta.

**listSomeoneOffers** 

Funkcja pozwala wypisać oferty sprzedaży klienta.

**listAllUsers** 

Funkcja pozwala wypisać wszystkich klientów.

**calculateInvoice** 

Funkcja pozwala obliczyć cenę dowolnego zamówienia.

**calculateOffer** 

Funkcja pozwala obliczyć ilość pieniędzy jaką należy zwrócić klientowi.

**listBookToReturn** 

Funkcja pozwala wypisać listę książek z oferty, które się nie sprzedały (są do zwrotu).

**listInvoicesBook** 

Funkcja pozwala wypisać listę książek, które należy przynieść do klienta (bo je zamówił).

**listOfferBooks** 

Funkcja pozwala wypisać listę książek, które klient powinien przynieść.

**acceptInvoice**

Funkcja pozwala zaakceptować zamówienie (zostało opłacone), ponadto książki na które klient się nie zdecydował są usuwane z zamówienia i są z powrotem dostępne w sprzedaży.

**acceptOffer** 

Funkcja pozwala zaakceptować ofertę (przyniesione zostały książki), ponadto książki które nie zostały przyniesione usuwane są z systemu.

**deleteUnacceptedOffers** 

Funkcja pozwala usunąć niezaakceptowane oferty sprzedaży. Dodane książki do niezaakceptowanej oferty są usuwane z systemu.

**deleteUnacceptedInvoices** 

Funkcja pozwala usunąć niezaakceptowane zamówienia, z uwagi na turowość giełdy książki nie są dodawane do obrotu z powrotem, po prostu status książki nie zmienia się na "Zakupiona", więc osoba składające ofertę ma za zadanie książkę odebrać.

