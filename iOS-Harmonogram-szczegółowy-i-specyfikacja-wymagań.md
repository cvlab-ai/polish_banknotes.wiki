<div align="center">
<h1>Dokumentacja Projektu grupowego<br><br>
<i>Harmonogram szczegółowy i specyfikacja wymagań</i><br><br>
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
        <td>Nazwa / kod dokumentu: Harmonogram szczegółowy i specyfikacja wymagań – HSiSW</td>
        <td>Nr wersji: 1.00</td>
    </tr>
    <tr>
        <td rowspan=3>Odpowiedzialny za dokument: Stanisław Smykowski </td>
        <td>Data pierwszego sporządzenia:  30.01.2023 </td>
    </tr>
    <tr>
        <td>Data ostatniej aktualizacji: 30.01.2023</td>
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
        <td>1.00 </td>
        <td>pierwsza wersja</td>
        <td>całość</td>
        <td>Stanisław Smykowski</td>
        <td>30.01.2023</td>
    </tr>
</table>

{UWAGA: w II semestrze dokumentacja może być rozszerzeniem dokumentacji z semestru I (nowa wersja dokumentu), może być też nowym plikiem}

# **Spis treści**
1. [Wprowadzenie - o dokumencie](#wprowadzenie---o-dokumencie)

    1. [Cel dokumentu](#cel-dokumentu)

    2. [Odbiorcy](#odbiorcy)

    3. [Terminologia](#terminologia)

2. [Szczegółowy harmonogram prac zespołu projektowego](#szczegółowy-harmonogram-prac-zespołu-projektowego)

    1. [Opis etapów wytwarzania (prowadzenia projektu)](#opis-etapów-wytwarzania-(prowadzenia-projektu))

        1. [Etap 1 (prototyp aplikacji)](#Etap-1-(prototyp-aplikacji))
        2. [Etap 2 (zbieranie danych)](#Etap-2-(zbieranie-danych))

        3. [Etap 3 (prototyp sieci)](#Etap-3-(prototyp-sieci))

3. [Planowany podział zadań i ról w projekcie w zespole projektowym](#planowany-podział-zadań-i-ról-w-projekcie-w-zespole-projektowym)

    1. [Opis zadań planowanych do realizacji ze wskazaniem osób odpowiedzialnych](#opis-zadań-planowanych-do-realizacji-ze-wskazaniem-osób-odpowiedzialnych)

        1. [implementacja aplikacji](#implementacja-aplikacji)

        2. [wstępne testowanie spełnienia wymagań interfaceu](#wstępne-testowanie-spełnienia-wymagań-interfaceu)
        3. [uporządkowanie starych danych](#uporządkowanie-starych-danych)
        4. [dodanie potrzebnych zdjęć](#dodanie-potrzebnych-zdjęć)
        5. [wykonanie treningów](#wykonanie-treningów)
        6. [Ocena jakości wytrenowanej sieci](#Ocena-jakości-wytrenowanej-sieci)


4. [Wymagania dla produktu i kryteria akceptacji](#wymagania-dla-produktu-i-kryteria-akceptacji)

    1. [Ogólny opis planowanego produktu](#ogólny-opis-planowanego-produktu)

    2. [Wymagania minimalne dla produktu](#wymagania-minimalne-dla-produktu)

    3. [Warunki odbioru](#warunki-odbioru)

# Wprowadzenie - o dokumencie

## Cel dokumentu
Celem dokumentu udokumentowanie zaplanowanego harmonogramu realizacji projektu w semestrze, planowanego podziału zadań w zespole projektowym, wskazanie i opisanie zadań oraz ról osób odpowiedzialnych, a także wyspecyfikowanie wymagań dla projektu wraz z kryteriami akceptacji, nałożonych przez opiekuna i klienta.

## Odbiorcy

Odbiorcami dokumentu są odpowiednio:
- Opiekun projektu: mgr inż. Jan Cychnerski
- Koordynator katedralny: dr inż. Jarosław Kuchta, prof. uczelni
- Członkowie zespołu projektowego:
    - Jakub Dajczak
    - Anton Delinac
    - Stanisław Smykowski
    - Mateusz Sowiński  
    - Miłosz Chojnacki


## Terminologia

iOS – system operacyjny Apple Inc. dla urządzeń mobilnych iPhone, iPod touch oraz iPad.

sieć neuronowa - statystyczny model obliczeniowy stosowany w uczeniu maszynowym.

open-source - rodzaj oprogramowania komputerowego, w którym kod źródłowy jest wydawany na podstawie licencji, na mocy której właściciel praw autorskich przyznaje użytkownikom prawa do badania, zmiany i rozpowszechniania oprogramowania w ramach licencji wolnego oprogramowania.

GitHub - hostingowy serwis internetowy przeznaczony do projektów programistycznych wykorzystujących system kontroli wersji Git.

OneDrive - wirtualny dysk autorstwa Microsoft.

Interface

# Szczegółowy harmonogram prac zespołu projektowego

<table>
    <tr>
        <td>numer</td>
        <td>nazwa</td>
        <td>wykonawcy</td>
        <td>początek</td>
        <td>koniec</td>
    </tr>
    <tr>
        <td>1</td>
        <td>prototyp aplikacji</td>
        <td>Miłosz Chojnacki</td>
        <td>1.10.2022</td>
        <td>22.01.2023</td>
    </tr>
    <tr>
        <td>2</td>
        <td>zbieranie danych</td>
        <td>Stanisław Smykowski, Matusz Sowiński, Anton Delinac, Jakub Dajczak</td>
        <td>1.10.2022</td>
        <td>29.01.2023</td>
    </tr>
    <tr>
        <td>3</td>
        <td>prototyp sieci</td>
        <td>Anton Delinac</td>
        <td>1.10.2022</td>
        <td>30.01.2023</td>
    </tr>
</table>

## Opis etapów wytwarzania (prowadzenia projektu)

### Etap 1 (prototyp aplikacji)
Celem tego etapu jest wykonanie aplikacji umożliwiającej rozpoznawanie elemenetów obrazu dostarczonego z kamery wbudowanej w urządzenie mobilne. Aplikacja ma działać na iOS. Ma ona spełniać wymagania interface-ów dla osób niewidomych i niedowidzących.

Produktem jest opisana wyżej aplikacja.

Kryteria akceptacji to niezauważalne opóźnienia w działaniu, spełnianie wymagań dotyczących interface-ów dla osób niewidomych i niedowidzących, korzystanie z natywnych technologi dla danego systemu operacyjnego.

Główne zadania: implementacja aplikacji oraz wstępne testowanie spełnienia wymagań interface-u

### Etap 2 (zbieranie danych)
Celem tego etapu jest uporządkowanie danych, które dostaliśmy od poprzednich edycji podobnego projektu oraz rozszerzenie tego zbioru. Należy połączyć dwa zbiory danych, wyeliminować powtarzające się zdjęcia, Dodatkowo należy zapisać utworzone zbiory danych w ustalony przez grupę sposób na dysku One Drive. Należy również oszacować ilość zdjęć w zbiorach danych, które posiadają dane cechy (np.: słabe oświetlenie, prawa/lewa ręka) i dodać do nich takie, których jest mało.

Produktem jest usystematyzowany i zbalansowany zbiór danych do trenowania sieci neueronowej.

Kryteria akceptacji to spełnienie wymagań co do struktury zbioru uczącego ustalonych przez grupę.

Główne zadania: uporządkowanie starych danych, dodanie potrzebnych zdjęć.

### Etap 3 (prototyp sieci)
Celem tego etapu jest wytworzenie protptypu sieci do rozpoznawania polskich banknotów. Dane potrzebne do treningów przygotowane zostały w poprzednim etapie. Należy wykonać treningi optymalizując hiper-parametry sieci w celu uzyskania jak największego procentu poprawnych predykcji.

Produktem jest prototyp sieci, który można wgrać do aplikacji mobilnej. Sieć może w przyszłości podlegać ulepszeniu wraz z poprawą zbioru danych.

Kryteria akceptacji to minimum 95% skuteczności predykcji dla danych testowych.

Główne zadania: wykonanie treningów na udostępnionych serwerach uczelnianych. Ocena jakości wytrenowanej sieci.

# Planowany podział zadań i ról w projekcie w zespole projektowym

## Opis zadań planowanych do realizacji ze wskazaniem osób odpowiedzialnych

### implementacja aplikacji
Osoba odpowiedzialna: Miłosz Chojnacki
Wykonawca: Miłosz Chojnacki
### wstępne testowanie spełnienia wymagań interfaceu
Osoba odpowiedzialna: Miłosz Chojnacki
Wykonawca: Miłosz Chojnacki, Anton Delinac
### uporządkowanie starych danych
Osoba odpowiedzialna: Jakub Dajczak
Wykonawca: Jakub Dajczak, Stanisław Smykowski, Anton Delinac, Mateusz Sowiński
### dodanie potrzebnych zdjęć
Osoba odpowiedzialna: Jakub Dajczak
Wykonawca: Jakub Dajczak, Stanisław Smykowski, Anton Delinac, Mateusz Sowiński
### wykonanie treningów
Osoba odpowiedzialna: Anton Delinac
Wykonawca: Jakub Dajczak, Anton Delinac
### Ocena jakości wytrenowanej sieci
Osoba odpowiedzialna: Anton Delinac
Wykonawca: Anton Delinac

# Wymagania dla produktu i kryteria akceptacji

## Ogólny opis planowanego produktu

_{sporządzić ogólną charakterystykę produktu, co to ma być, do czego służy, jakie główne funkcje ma realizować itp.; w semestrze 2 należy zaktualizować informacje, jeśli wystąpiły zmiany}_

## Wymagania minimalne dla produktu

_{opisać jakie są minimalne wymagania jakościowe dla produktu, spróbować określić metody zbadania wymagań minimalnych, podać metody weryfikacji; w semestrze II należy zweryfikować i zaktualizować informacje z semestru I, jeśli wystąpiły zmiany}_

## Warunki odbioru

_{z punktu widzenia umowy - kiedy uznamy, że projekt zakończył się sukcesem – testy kwalifikacyjne, spełnienie wymagań, (warunki techniczne, prawne, finansowe,... ; w semestrze II należy zweryfikować i zaktualizować informacje z semestru I, jeśli wystąpiły zmiany }_
