# DBook 

## Wstęp
W założeniu ma być systemem obsługi szkolnej giełdy podręczników zrealizowanym przy pomocy użyciu grafowej bazy danych. Użyliśmy do tego technologii Neo4j. Aplikacja napisana jest w języku Java, a zapytania wykonywanie są w języku Cypher.

## Funkcjonowanie giełdy

Giełda ma działać w sposób "turowy". Najpierw odbywa się rejestracja użytkowników. Następnie użytkownicy będący zainteresowani sprzedażą książek mają za zadanie zadeklarować w systemie jakie książki zamierzają przynieść. Po przyniesieniu pracownik ma odsiać faktycznie przyniesione książki od zadeklarowanych. Kończy się czas, kiedy można przynieść książki. Ludzie zainteresowani kupnem książki mogą dodawać do swoich wirtualnych koszyków książki. Są one wtedy rezerwowane. Następnie klienci przychodzą po książki i za nie płacą. Możliwe jest nieodebranie danej książki. Po okresie wydawania książek pierwotni właściciele mogą przyjść w celu odebrania swoich pieniędzy, lub niesprzedanych książek.

## Model graficzny giełdy

// tu wstawić model graficzny

## Technikalia

## Aktorzy i ich role 

### Aktorzy:

- Pracownik,
- Klient (pracownik też może być klientem)

## Funkcje używane przez klasy

