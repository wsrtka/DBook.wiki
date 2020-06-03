# DBook 

## Wstęp
W założeniu ma być systemem obsługi szkolnej giełdy podręczników zrealizowanym przy pomocy użyciu grafowej bazy danych. Użyliśmy do tego technologii Neo4j. Aplikacja napisana jest w języku Java, a zapytania wykonywanie są w języku Cypher.

## Funkcjonowanie giełdy

Giełda ma działać w sposób "turowy". Najpierw odbywa się rejestracja użytkowników. Następnie użytkownicy będący zainteresowani sprzedażą książek mają za zadanie zadeklarować w systemie jakie książki zamierzają przynieść. Po przyniesieniu pracownik ma odsiać faktycznie przyniesione książki od zadeklarowanych. Kończy się czas, kiedy można przynieść książki. Ludzie zainteresowani kupnem książki mogą dodawać do swoich wirtualnych koszyków książki. Są one wtedy rezerwowane. Następnie klienci przychodzą po książki i za nie płacą. Możliwe jest nieodebranie danej książki. Po okresie wydawania książek pierwotni właściciele mogą przyjść w celu odebrania swoich pieniędzy, lub niesprzedanych książek.
## Aktorzy i ich role 

### Aktorzy:

- Pracownik,
- Klient (pracownik też może być klientem)

### Funkcję użytkowników systemu:

Pracownik:
- wgląd w zamówienie/oferty wszystkich klientów,
- akceptowanie ofert i zamówień (połączone z akceptacją książek // po przyniesieniu, dezakceptacją zarezerwowanych książek, ale ostatecznie nie kupionych),
- wygenerowanie listy niesprzedanych książek każdego klienta oraz obliczenie należnych mu pieniędzy,
- wygenerowanie kwoty, którą klient musi zapłacić za zamówienie książki,
- posiadanie wszystkich funkcjonalności klienta,

Klient:
- możliwość składania zamówień i ofert,
- wgląd w dostępne książki (jeszcze nie zamówione),
- rejestracja w systemie
- może odebrać za opłatą zamówione książki/pieniądze ze sprzedanych książek/niesprzedane książki

## Model graficzny giełdy

### Graf przedstawiający bazę danych
![Beztytulu](https://user-images.githubusercontent.com/58508596/83630692-87cc0f00-a59c-11ea-8004-b6cbdfff96e9.png)

### Book:

Węzeł zawiera podstawowe informacje o książce.

Atrybuty
- id // numer id książki,
- title // tytuł książki,
- price // cena książki,
- type // typ książki (podręcznik, zeszyt ćwiczeń, repetytorium, inne),
- publisher // wydawca książki,
- semester // semestr na jakim książka jest używana,
- author // autor książki,
- isbn // numer isbn książki,
- state // stan książki (dostępna, zarezerwowana, zakupiona)

### Offer:

Węzeł zawiera podstawowe informacje o ofercie sprzedaży.

Atrybuty

- id // numer id oferty,
- accepted // informacja o tym, czy oferta została zaakceptowana (czy zostały przyniesione jakiekolwiek książki wcześniej zadeklarowane przez użytkownika)

### Invoice:

Węzeł zawiera podstawowe informacje o zakupie.

Atrybuty

- id // numer id zakupu,
- accepted // informacja o tym, czy zakup został zaakceptowany (czy zostały zakupione jakiekolwiek książki wcześniej zarezerwowane przez użytkownika)

### User:

Węzeł zawiera podstawowe informacje o użytkowniku systemu (informacje wspólnie zarówno dla pracownika, jak i zwykłego klienta).

Atrybuty:

- id // numer id użytkownika,
- name // imię użytkownika,
- surname // nazwisko użytkownika,
- email // adres email użytkownika,

Poniższe węzły pełnią funkcje pomocnicze w samym systemie:
- Employee
- Client

## Funkcje używane przez klasy

(!!! Każdy z węzłów jest reprezentowany przez oddzielną klasę aplikacji napisanej w Javie. Dlatego każdy węzeł ma odpowiednie funkcje odpowiedzialne za zapis, odczyt, usunięcie i zaktualizowanie bazy. Te funkcje nie będą tu opisywane !!!)


### Klasa Book

- claimBook // funkcja pozwala oznaczyć książkę jako sprzedaną,

- reserveBook // funkcja pozwala oznaczyć książkę jako zarezerwowaną,

- disclaimBook // funkcja pozwala oznaczyć książkę jako możliwa do sprzedaży (jeżeli osoba, która ją zarezerwowała, zdecydowała się jej nie kupować),

Enum BookState:

(określa stan książki: Dostępna, Zarezerwowana, Sprzedana)

Enum BookType:

(określa typ książki: Podręcznik, Zeszyt ćwiczeń, Repetytorium, Inny)

### Klasa Invoice

- calculateInvoice // funkcja liczy cenę zamówienia,

- addBook // funkcja dodaje książkę do zamówienia,

- acceptInvoice // funkcja umożliwia potwierdzenie płatności zamówienia,

### Klasa Money

(klasa umożliwia wygodne liczenie pieniędzy)

- add // funkcja umożliwia dodanie kolejnej wartości do całości,

### Klasa Offer

- addBook // funkcja umożliwia dodanie książki do oferty,

- getUnsoldBooks // funkcja zwraca listę niesprzedanych książek,

- calculateOfferRevenue // funkcja zwraca kwotę jaką trzeba zwrócić klientowi (liczone są tylko sprzedane książki),

- acceptOffer // funkcja pozwala oznaczyć ofertę jako zaakceptowaną (zostały przyniesione książki),

### Klasa User

- addOffer // funkcja umożliwia dodanie oferty sprzedaży,

- addInvoice // funkcja umożliwia złożenie zamówienia,

- listMyInvoices // funkcja umożliwia wypisanie własnych zamówień,

- listMyOffers // funkcja umożliwia wypisanie własne oferty sprzedaży,

- calculateInvoice // funkcja umożliwia obliczenie ceny swojego zamówienia,

### Klasa Employee

- listSomeoneInvoices // funkcja pozwala wypisać zamówienia klienta,

- listSomeoneOffers // funkcja pozwala wypisać oferty sprzedaży klienta,

- listAllUsers // funkcja pozwala wypisać wszystkich klientów,

- calculateInvoice // funkcja pozwala obliczyć cenę dowolnego zamówienia,

- calculateOffer // funkcja pozwala obliczyć ilość pieniędzy jaką należy zwrócić klientowi,

- listBookToReturn // funkcja pozwala wypisać listę książek z oferty, które się nie sprzedały (są do zwrotu),

- listInvoicesBook // funkcja pozwala wypisać listę książek, które należy przynieść do klienta (bo je zamówił),

- listOfferBooks // funkcja pozwala wypisać listę książek, które klient powinien przynieść,

- acceptInvoice // funkcja pozwala zaakceptować zamówienie (zostało opłacone), ponadto książki na które klient się nie zdecydował są usuwane z zamówienia i są z powrotem dostępne w sprzedaży,

- acceptOffer // funkcja pozwala zaakceptować ofertę (przyniesione zostały książki), ponadto książki które nie zostały przyniesione usuwane są z systemu,

- deleteUnacceptedOffers // funkcja pozwala usunąć niezaakceptowane oferty sprzedaży,

- deleteUnacceptedInvoices // funkcja pozwala usunąć niezaakceptowane zamówienia, z uwagi na turowość giełdy książki nie są dodawane do obrotu z powrotem, po prostu status książki nie zmienia się na "Zakupiona", więc osoba składające ofertę ma za zadanie książkę odebrać, 


### Klasa Client

(klasa nie posiada odrębnych funkcjonalności, ale zdecydowaliśmy się ja zachować, np. potencjalnie klient mógłby wystawiać opinie)

### Klasa IdGenerator

(celem klasy jest generowanie niepowtarzalnego ID dla każdego obiektu w bazie)

- getNextID // funkcja zwraca następny wolny numer ID,

### Interfejs Transactionable

(klasy wykorzystują te funkcje w celu operacji na bazie danych)

- addToBD // funkcja umożliwia dodanie obiektu do bazy,

- removeFromDB // funkcja umożliwia usuwanie obiektu z bazy,

- getFromDB // funkcja umożliwia zdobywanie obiektów z bazy danych,

- update // funkcja umożliwia aktualizacje węzłów,

## Testy

## Technikalia

Zdecydowaliśmy się postawić bazę danych w chmurze korzystając z usługi [Neo4j Sandbox](https://neo4j.com/sandbox/). Niestety usługa umożliwia utrzymanie bazy na okres maksymalnie 10 dni, co spowodowało, że musieliśmy co 10 dni stawiać nowe bazy. Przy tworzeniu aplikacji javowej skorzystaliśmy z aplikacji Intellij. W samej aplikacji łączymy się z bazą za pomocą drivera Neo4j stworzonego dla Javy.

