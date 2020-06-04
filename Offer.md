### Klasa
Implementuje interfejs **Transactionable**.
Węzeł zawiera podstawowe informacje o ofercie sprzedaży.

***

### Atrybuty

**id**: numer id oferty,

**accepted**: informacja o tym, czy oferta została zaakceptowana (czy zostały przyniesione jakiekolwiek książki wcześniej zadeklarowane przez użytkownika)

***

### Metody

**addBook** 

Funkcja umożliwia dodanie książki do oferty.

**getUnsoldBooks** 

Funkcja zwraca listę niesprzedanych książek.

**calculateOfferRevenue** 

Funkcja zwraca kwotę jaką trzeba zwrócić klientowi (liczone są tylko sprzedane książki).

**acceptOffer** 

Funkcja pozwala oznaczyć ofertę jako zaakceptowaną (zostały przyniesione książki).
