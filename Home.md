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

### Klasa Invoice

### Klasa Offer

### Klasa User

### Klasa Employee

### Klasa Client

## Testy

## Technikalia

Zdecydowaliśmy się postawić bazę danych w chmurze korzystając z usługi [Neo4j Sandbox](https://neo4j.com/sandbox/). Niestety usługa umożliwia utrzymanie bazy na okres maksymalnie 10 dni, co spowodowało, że musieliśmy co 10 dni stawiać nowe bazy. Przy tworzeniu aplikacji javowej skorzystaliśmy z aplikacji Intellij. W samej aplikacji łączymy się z bazą za pomocą drivera Neo4j stworzonego dla Javy.

