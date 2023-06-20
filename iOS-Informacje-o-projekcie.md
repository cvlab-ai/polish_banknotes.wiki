<div align="center">
<h1>Dokumentacja Projektu grupowego<br><br>
<i>Informacje o projekcie</i><br><br>
Wydział Elektroniki, Telekomunikacji i Informatyki<br>
Politechnika Gdańska
</h1></div>

<table>
    <tr>
        <td><b>Nazwa i akronim projektu:</b> Aplikacja iOS wykorzystująca głębokie sieci neuronowe do rozpoznawania polskich banknotów dla osób niewidomych</td>
        <td colspan=2><b>Zleceniodawca:</b> mgr inż. Jan Cychnerski</td>
    </tr>
    <tr>
        <td><b>Numer zlecenia:</b> 27@KASK'2023</td>
        <td><b>Kierownik projektu:</b> Jakub Dajczak</td>
        <td><b>Opiekun projektu:</b> mgr inż. Jan Cychnerski</td>
    </tr>
</table>

<table>
    <tr>
        <td>Nazwa dokumentu/akronim: Informacje o projekcie – IoP</td>
        <td>Nr wersji: 1.01</td>
    </tr>
    <tr>
        <td rowspan=4>Odpowiedzialny za dokument: Mateusz Sowiński, Jakub Dajczak</td>
        <td>Data pierwszego sporządzenia:  30.01.2023</td>
    </tr>
    <tr>
        <td>Data ostatniej aktualizacji: 30.01.2023</td>
    </tr>
    <tr>
        <td>Studia I stopnia, inżynierskie</td>
    </tr>
    <tr>
        <td>Semestr realizacji Projektu grupowego: 1</td>
    </tr>
</table>

**Historia zmian**

<table>
    <tr>
        <td>Wersja</td>
        <td>Opis modyfikacji</td>
        <td>Rozdział / strona</td>
        <td>Autor modyfikacji</td>
        <td>Data</td>
    </tr>
    <tr>
        <td>1.00</td>
        <td>pierwsza wersja</td>
        <td>całość</td>
        <td>Mateusz Sowiński</td>
        <td>30.01.2023</td>
    </tr>
    <tr>
        <td>1.01</td>
        <td>Uzupełnienie informacji</td>
        <td>całość</td>
        <td>Jakub Dajczak</td>
        <td>30.01.2023</td>
    </tr>
</table>

***
<h2>Spis treści</h2>

- [1. Wprowadzenie - o dokumencie](#1-wprowadzenie---o-dokumencie)
  - [1.1. Cel dokumentu](#11-cel-dokumentu)
  - [1.2. Odbiorcy](#12-odbiorcy)
  - [1.3. Terminologia](#13-terminologia)
- [2. Cel i założenia projektu](#2-cel-i-założenia-projektu)
  - [2.1. Cel projektu](#21-cel-projektu)
  - [2.2. Założenia projektu](#22-założenia-projektu)
- [3. Organizacja projektu](#3-organizacja-projektu)
  - [3.1. Zespół projektowy](#31-zespół-projektowy)
  - [3.2. Nadzór nad projektem](#32-nadzór-nad-projektem)
  - [3.3. Infrastruktura komunikacyjna](#33-infrastruktura-komunikacyjna)
  - [3.4. Zarządzanie jakością w projekcie](#34-zarządzanie-jakością-w-projekcie)
- [4. Analiza ryzyka i zarządzanie ryzykiem w projekcie](#4-analiza-ryzyka-i-zarządzanie-ryzykiem-w-projekcie)

# 1. Wprowadzenie - o dokumencie

## 1.1. Cel dokumentu

Celem dokumentu jest uporządkowanie podstawowych informacji o projekcie, wykonawcach, temacie, zakresie projektu, wstępnie planowanym zakresie prac, zarządzaniu jakością i wykonanie uproszczonej analizy ryzyka.

## 1.2. Odbiorcy

Odbiorcami dokumentu są odpowiednio:

- Opiekun projektu: mgr inż. Jan Cychnerski
- Koordynator katedralny: dr inż. Jarosław Kuchta, prof. uczelni
- Członkowie zespołu projektowego:
    - Jakub Dajczak
    - Anton Delinac
    - Stanisław Smykowski
    - Mateusz Sowiński  
    - Miłosz Chojnacki

## 1.3. Terminologia

iOS – system operacyjny Apple Inc. dla urządzeń mobilnych iPhone, iPod touch oraz iPad.

sieć neuronowa - statystyczny model obliczeniowy stosowany w uczeniu maszynowym.

open-source - rodzaj oprogramowania komputerowego, w którym kod źródłowy jest wydawany na podstawie licencji, na mocy której właściciel praw autorskich przyznaje użytkownikom prawa do badania, zmiany i rozpowszechniania oprogramowania w ramach licencji wolnego oprogramowania.

GitHub - hostingowy serwis internetowy przeznaczony do projektów programistycznych wykorzystujących system kontroli wersji Git.

Discord – bezpłatna usługa internetowa oparta na chmurze, służąca do rozmów głosowych i komunikacji za pomocą wiadomości tekstowych z możliwością umieszczania zdjęć oraz filmów, zaprojektowana początkowo jako platforma skierowana dla graczy komputerowych.

Messenger (inaczej: Facebook Messenger) – komunikator internetowy stworzony przez Metę. Służy do wysyłania wiadomości, zdjęć, filmów, naklejek i innych plików, a także pozwala reagować na wiadomości znajomych i wchodzić w interakcje z botami.

# 2. Cel i założenia projektu

## 2.1. Cel projektu

Celem projektu jest rozwój aplikacji mobilnej dla osób niewidomych, która umożliwi rozpoznawanie w czasie rzeczywistym polskich banknotów, na podstawie obrazu z kamery

## 2.2. Założenia projektu

- Rozbudowa zbioru danych (filmów polskich banknotów)
- Budowa, trening i testy sieci neuronowych do detekcji i/lub klasyfikacji obrazów banknotów
- Implementacja aplikacji mobilnej na system IOS przystosowanej do wykorzystania przez osoby niewidome oraz niedowidzące, umożliwiającej uruchomienie wytworzonych sieci neuronowych w czasie rzeczywistym
- Publikacja zbioru danych oraz kodu jako projekt open-source

# 3. Organizacja projektu

## 3.1. Zespół projektowy

Tabela 3.1. Członkowie zespołu projektowego
<table>
    <tr>
        <td>Lp.</td>
        <td>Imię i nazwisko członka zespołu</td>
        <td>Rola w projekcie</td>
        <td>E-mail kontaktowy</td>
    </tr>
    <tr>
        <td>1.</td>
        <td>Jakub Dajczak</td>
        <td>Project leader</td>
        <td>s184347@student.pg.edu.pl</td>
    </tr>
    <tr>
        <td>2.</td>
        <td>Anton Delinac</td>
        <td>Machine Learning Developer</td>
        <td>s184673@student.pg.edu.pl</td>
    </tr>
    <tr>
        <td>3.</td>
        <td>Stanisław Smykowski</td>
        <td>Data Engineer</td>
        <td>s184787@student.pg.edu.pl</td>
    </tr>
    <tr>
        <td>4.</td>
        <td>Mateusz Sowiński</td>
        <td>Data Engineer</td>
        <td>s165434@student.pg.edu.pl</td>
    </tr>
    <tr>
        <td>5.</td>
        <td>Miłosz Chojnacki</td>
        <td>IOS Developer</td>
        <td>s184934@student.pg.edu.pl</td>
    </tr>
</table>

## 3.2. Nadzór nad projektem

Tabela 3.2. Osoby pełniące nadzór nad projektem

<table>
    <tr>
        <td>Nazwa katedry</td>
        <td colspan=2>Katedra Architektury Systemów Komputerowych</td>
    </tr>
    <tr>
        <td>Opiekun</td>
        <td>mgr inż. Jan Cychnerski</td>
        <td>e-mail: jan.cychnerski@pg.edu.pl</td>
    </tr>
    <tr>
        <td>Klient (osoba reprezentująca klienta)</td>
        <td>mgr inż. Jan Cychnerski</td>
        <td>e-mail: jan.cychnerski@pg.edu.pl</td>
    </tr>
    <tr>
        <td>Koordynator katedralny</td>
        <td>dr inż. Jarosław Kuchta</td>
        <td>e-mail: jarkucht@pg.edu.pl</td>
    </tr>
    <tr>
        <td>Koordynator wydziałowy</td>
        <td>dr inż. Sławomir Gajewski</td>
        <td>e-mail: slawomir.gajewski@eti.pg.edu.pl</td>
    </tr>
</table>

## 3.3. Infrastruktura komunikacyjna

1. Komunikacja z klientem/opiekunem projektu:
    * komunikacja odbywała się w sposób hybrydowy,
    * kierownik projektu spotykał się z opiekunem raz na dwa tygodnie w celu ustalenia dalszych zadań oraz podsumowania wykonanych zadań, następnie przekazywał informację otrzymane od opiekuna na serwisie GitHub w zakładce dyskusje.
    * opiekun był dostępny na własnym serwerze discord gdzie został założony kanał specialnie dla zespołu do komunikacji online.
2. Kanały komunikacji:
    - Serwer Discord - chat, kanał głosowy
    - GitHub - repozytorium kodu, dokumentacja (wiki), zadania (issues)
    - Messanger - chat, kanał głosowy
3. Proces wytwarzania oprogramowania:
    - Stworzenie zadania (issue) na GitHub
    - Stworzenie odgałęzienia (branch) od głównej gałęzi (master branch)
    - Stworzenie kodu/dokumentacji/zbioru danych
    - Wystawienie prośby o przyłączenie zmian (pull request) do głównej gałęzi (master branch)
    - Weryfikacja poprawności wprowadzonych zmian przez Lidera projektu (Jakub Dajczak)
    - Ewentualne poprawki i ponowna weryfikacja poprawności
    - Przyłączenie zmian (merge) do głównej gałęzi (master branch)
4. Zadania Lidera projektu:
    - Kontakt z opiekunem projektu
    - Kontakt z klientem
    - Koordynacja przebiegu prac
    - Weryfikacja poprawności wprowadzonych zmian
    - Rozwiązywanie zaistniałych konfliktów
    - Wsparcie swoją wiedzą innych członków zespołu

## 3.4. Zarządzanie jakością w projekcie

Zapewnienie jakości w projekcie odbywa się przez:

- Sprawdzenia poprawności/jakości kodu/dokumentacji/zbioru danych (pull request)
- Wewnętrzne testy manualne sprawdzające jakość wprowadzonych zmian
- Spotkania z opiekunem/klientem, gdzie ustalany jest zakres prac na najbliższy okres, oraz datę następnego spotkania

# 4. Analiza ryzyka i zarządzanie ryzykiem w projekcie

Tabela 4.1. Ryzyka w projekcie
<table>
    <tr>
        <td>Lp.</td>
        <td>Nazwa ryzyka</td>
        <td>Ocena prawdop. wystąpienia</td>
        <td>Opis potencjalnych skutków </td>
        <td>Sposoby rozwiązywania problemów </td>
    </tr>
    <tr>
        <td>1.</td>
        <td>Niedotrenowanie sieci neuronowej odpowiedzialnej za rozpoznawanie banknotów na zdjęciach</td>
        <td>10%</td>
        <td>Wysoki współczynnik niepewności przy rozpoznawaniu banknotu; Wysoki wskaźnik błędu w procesie rozpoznawania banknotów</td>
        <td>Ponowne uczenie sieci na nowy/zmodyfikowanym zbiorze danych. Jeśli pomimo zmian w zbiorze uczącym problem nadal występuje, należy zastanowić się nad sposobem gromadzenia danych uczących. Alternatywnie można zastanowić się nad zmianą parametrów wejściowych o które opieramy naszą sieć neuronową</td>
    </tr>
    <tr>
        <td>2.</td>
        <td>Przetrenowanie sieci neuronowej odpowiedzialnej za rozpoznawanie banknotów na zdjęciach</td>
        <td>10%</td>
        <td>Wysoki współczynnik poprawnego rozpoznania banknotu na zdjęciach z grupy uczącej oraz niski/średni współczynnik poprawnego rozpoznania banknotu na zdjęciach z innych źródeł</td>
        <td>Ponowne uczenie sieci na nowy/zmodyfikowanym zbiorze danych. Przygotowanie bardziej zróżnicowanego zbioru danych uczących. Alternatywnie można zastanowić się nad zmianą parametrów wejściowych o które opieramy naszą sieć neuronową
</td>
    </tr>
    <tr>
        <td>3.</td>
        <td>Niedotrzymanie terminu oddania etapu projektu</td>
        <td>20%</td>
        <td>Nakładanie się prac dwóch etapów projektu</td>
        <td>Ustalenie z opiekunem projektu nowych terminów oddania poszczególnych etapów</td>
    </tr>
    <tr>
        <td>4.</td>
        <td>Nieznany błąd krytyczny aplikacji</td>
        <td>5%</td>
        <td>Aplikacja nie działa poprawnie z   nieznanego nam powodu. Nie posiadamy wiedzy potrzebnej, aby ją naprawić</td>
        <td>Eskalacja problemu do opiekuna projektu; Konsultacje z doświadczonym deweloperem IOS</td>
    </tr>
    <tr>
        <td>5.</td>
        <td>Niska intuicyjność użytkowania aplikacji</td>
        <td>15%</td>
        <td>Użytkownicy nie znają funkcji dostępnych w aplikacji, mają problemy z użytkowaniem aplikacji</td>
        <td>Eskalacja problemu do opiekuna projektu; Konsultacje z doświadczonym Analitykiem Biznesowym lub Managerem Projektu w celu lepszego poznania potrzeb klienta. Alternatywnie: zebranie feedbacku od użytkowników aplikacji.
Na podstawie zebranej wiedzy należy dostosować funkcje w systemie do potrzeb klienta
</td>
    </tr>
    <tr>
        <td>6.</td>
        <td>Problemy w kontakcie z klientem</td>
        <td>20%</td>
        <td>Brak zaangażowania klienta w proces tworzenia aplikacji. Odpowiedzi klienta na zadane pytania pojawiają się z dużym opóźnieniem</td>
        <td>Eskalacja problemu do opiekuna projektu; Ustalenie wspólnego terminarza spotkań, w trakcie których będziemy mogli zadać klientowi pytania; Ustalenie kanałów komunikacji z klientem</td>
    </tr>
</table>