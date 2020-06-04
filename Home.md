# DBook 

## Wstęp
W założeniu ma być systemem obsługi szkolnej giełdy podręczników zrealizowanym przy pomocy użyciu grafowej bazy danych. Użyliśmy do tego technologii Neo4j. Aplikacja napisana jest w języku Java, a zapytania wykonywanie są w języku Cypher.

## Funkcjonowanie giełdy

Giełda ma działać w sposób "turowy". Najpierw odbywa się rejestracja użytkowników. Następnie użytkownicy będący zainteresowani sprzedażą książek mają za zadanie zadeklarować w systemie jakie książki zamierzają przynieść. Po przyniesieniu pracownik ma odsiać faktycznie przyniesione książki od zadeklarowanych. Kończy się czas, kiedy można przynieść książki. Ludzie zainteresowani kupnem książki mogą dodawać do swoich wirtualnych koszyków książki. Są one wtedy rezerwowane. Następnie klienci przychodzą po książki i za nie płacą. Możliwe jest nieodebranie danej książki. Po okresie wydawania książek pierwotni właściciele mogą przyjść w celu odebrania swoich pieniędzy, lub niesprzedanych książek. Użytkownicy mogą wybierać książki z ogólnej puli dostępnych książek.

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

Dokładny opis każdego z węzłów, które odwzorowywane są w postaci klas Javy, wraz z metodami, można znaleźć w odpowiedniej podstronie wiki po prawej stronie.

## Testy

### EmployeeTest.deleteUnacceptedOfferTest

**Sytuacja:**

Użytkownicy robią oferty sprzedaży, ale nie przynoszą książek (oferty nie są akceptowane). Pracownik decyduje się usunąć niezaakceptowane oferty z bazy/aplikacji.

**Sekcja given:**

Deklarujemy testowe dane: trzy książki, dwóch użytkowników i dwa zamówienia (jedna dla pierwszego użytkownika z dwoma książkami, drugie dla drugiego użytkownika z jedną książką).

**Sekcja when:**

Tworzymy dwie oferty w systemie (ale ich nie akceptujemy, wywołujemy funkcję użytkownika addOffer). Następnie pracownik wywołuje funkcje deleteUnacceptedOffers.

**Sekcja then**

Sprawdzamy, czy ilość ofert obydwóch użytkowników wynosi 0.

### EmployeeTest.acceptInvoiceTest

**Sytuacja:**

Celem tego testu jest sprawdzenie, czy aplikacja właściwie akceptuje zamówienie, tzn. czy książki po zapłaceniu mają stan "CLAIMED".

**Sekcja given:**

Deklarujemy testowe dane: dwóch użytkowników, jedna oferta sprzedaży z jedną książką.

**Sekcja when:**

Tworzymy ofertę sprzedaży. Tworzymy niezaakceptowane zamówienie.

**Sekcja then:**

Akceptujemy zamówienie. Sprawdzamy, czy stan książki jest "CLAIMED" oraz czy zamówienie zostało zaakceptowane.

### EmployeeTest.calculatingInvoiceTest

**Sytuacja:**

Aplikacja powinna właściwie liczyć kwotę jaką trzeba uiścić za zakup książek. Test ten sprawdza tą funkcjonalność. 

**Sekcja given:**

Dane testowe: Trzy książki, dwóch użytkowników, jedna oferta.

**Sekcja when:**

Jeden użytkownik tworzy ofertę sprzedaży z trzema książkami. Drugi użytkownik zamawia je wszystkie. Pracownik akceptuje jego zamówienie.

**Sekcja then:**

Sprawdzamy, czy aplikacja właściwie obliczyła należną kwotę.

### EmployeeTest.calculatingOfferAndListingBooksToReturnTest

**Sytuacja:**

Użytkownik, który wystawił ofertę sprzedaży w określonym czasie może pojawić się po odbiór pieniędzy i niesprzedanych książek. Test ten sprawdza, czy właściwie wyliczana jest kwota do zwrotu, jak i lista książek do oddania.

**Sekcja given:**

Dane testowe: Trzy książki, jedna oferta, dwóch użytkowników.

**Sekcja when:**

Pierwszy użytkownik tworzy ofertę z trzema książkami. Drugi zamawia dwie z nich. Ponadto sprawdzamy, czy aplikacja właściwie oblicza wartość zamówienia. Akceptujemy zamówienie.

**Sekcja then:**

Sprawdzamy, czy kwota należna pierwszemu użytkownikowi jest właściwa oraz sprawdzamy, czy aplikacja poprawnie generuje listę książek do zwrotu (w tym przypadku jedna książka - book3).

### EmployeeTest.listInvoiceBookTest

**Sytuacja:**

Gdy użytkownik składa zamówienie, to aplikacja powinna poprawnie wypisać książki, które należy mu dać (jak przyjdzie po odbiór).

**Sekcja given:**

Dane testowe: Dwie książki, dwóch użytkowników, jedna oferta.

**Sekcja when:**

Pierwszy użytkownik składa ofertę sprzedaży z dwoma książkami. Drugi je zamawia.

**Sekcja then:**

Sprawdzamy, czy zarówno jedna, jak i druga książka znajduje się w liście książek do wydania dla drugiego użytkownika.

### EmployeeTest.listOfferBookTest

**Sytuacja:**

Użytkownik składający ofertę sprzedaży powinien zadeklarowane książki przynieść. 

**Sekcja given:**

Dane testowe: jeden użytkownik, jedna oferta, trzy książki.

**Sekcja when:**

Użytkownik tworzy ofertę z trzema książkami.

**Sekcja then:**

Sprawdzamy, czy wygenerowana przez aplikację lista książek, które klient powinien przynieść, zawiera wszystkie uprzednio zadeklarowane książki.

### EmployeeTest.listSomeoneInvoicesTest

**Sytuacja:**

Użytkownik może składać wiele zamówień. Jak przychodzi po odbiór, to system liczy dla niego całościową kwotę.

**Sekcja given:**

Dane testowe: trzy książki, dwóch użytkowników, jedno zamówienie.

**Sekcja when:**

Pierwszy użytkownik tworzy ofertę złożoną z trzech książek. Drugi użytkownik tworzy dwa zamówienia (jedno na dwie książki, drugie na jedną).

**Sekcja then:**

Sprawdzamy ilość zamówień drugiego użytkownika, jak i ich wspólną wartość.

### EmployeeTest.deleteUnacceptedBooksTest

**Sytuacja:**

W trakcie przyjmowania książek od pierwotnego właściciela może się okazać, że dana książka nie została przyniesiona, albo jest niezdatna do użycia. W tym celu mechanizm akceptacji oferty uzbrojony jest w mechanizm usuwania niezaakceptowanych książek.

**Sekcja given:**

Dane testowe: trzy książki, dwie oferty, dwóch użytkowników.

**Sekcja when:**

Tworzymy dwie oferty i je akceptujemy, jednak w drugiej ofercie (która pierwotnie składała się z dwóch książek) akceptujemy tylko jedną książkę.

**Sekcja then:**

Sprawdzamy, czy lista książek drugiej oferty ogranicza się tylko do jednej (nieusuniętej) książki.

## Technikalia

Zdecydowaliśmy się postawić bazę danych w chmurze korzystając z usługi [Neo4j Sandbox](https://neo4j.com/sandbox/). Niestety usługa umożliwia utrzymanie bazy na okres maksymalnie 10 dni, co spowodowało, że musieliśmy co 10 dni stawiać nowe bazy. Przy tworzeniu aplikacji javowej skorzystaliśmy z aplikacji Intellij. W samej aplikacji łączymy się z bazą za pomocą drivera Neo4j stworzonego dla Javy.

