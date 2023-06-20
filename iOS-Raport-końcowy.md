<div align="center">
<h1>Dokumentacja Projektu grupowego<br><br>
<i>Raport końcowy</i><br><br>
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
        <td>Nazwa / kod dokumentu: Raport końcowy – RK</td>
        <td>Nr wersji:  TODO</td>
    </tr>
    <tr>
        <td rowspan=3>Odpowiedzialny za dokument: Dajczak Jakub </td>
        <td>Data pierwszego sporządzenia: 04.06.2023 </td>
    </tr>
    <tr>
        <td>Data ostatniej aktualizacji: 20.06.2023 </td>
    </tr>
    <tr>
        <td>Semestr realizacji Projektu grupowego: 2</td>
    </tr>
</table>

**Historia dokumentu**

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
        <td>{opis np. wstępna wersja}</td>
        <td>{np. całość} </td>
        <td>{nazwisko, imię} </td>
        <td>{data zmiany} </td>
    </tr>
    <tr>
        <td>{wersja} </td>
        <td>{opis np. dodanie etapu C} </td>
        <td>{np. pkt 2, 2.3} </td>
        <td>{nazwisko, imię} </td>
        <td>{data zmiany}</td>
    </tr>
</table>

<h2>Spis treści</h2>

- [1. Wprowadzenie - o dokumencie](#1-wprowadzenie---o-dokumencie)
  - [1.1. Cel dokumentu](#11-cel-dokumentu)
  - [1.2. Zakres dokumentu](#12-zakres-dokumentu)
  - [1.3. Odbiorcy](#13-odbiorcy)
  - [1.4. Terminologia](#14-terminologia)
- [2. Rezultaty projektu](#2-rezultaty-projektu)
  - [2.1. Założenia początkowe](#21-założenia-początkowe)
  - [2.2. Zakres wykonanych prac i ich charakterystyka](#22-zakres-wykonanych-prac-i-ich-charakterystyka)
    - [2.2.1. Treningi sieci neuronowych](#221-treningi-sieci-neuronowych)
    - [2.2.2. Dopracowanie finalnej wersji aplikacji](#222-dopracowanie-finalnej-wersji-aplikacji)
    - [2.2.3. Publikacja zbioru danych, kodu oraz dokumentacji](#223-publikacja-zbioru-danych-kodu-oraz-dokumentacji)
  - [2.3. Charakterystyka pracy zespołowej](#23-charakterystyka-pracy-zespołowej)
  - [2.4. Osiągnięte wyniki](#24-osiągnięte-wyniki)
    - [2.4.1 Sieć neuronowa](#241-sieć-neuronowa)
    - [2.4.2 Aplikacja mobilna](#242-aplikacja-mobilna)
  - [2.5. Rozbieżności i zmiany w realizacji projektu](#25-rozbieżności-i-zmiany-w-realizacji-projektu)
- [3. Załączniki](#3-załączniki)


# 1. Wprowadzenie - o dokumencie

## 1.1. Cel dokumentu

Celem dokumentu jest końcowe wskazanie wykonanych prac z podaniem ich krótkiej charakterystyki (tylko w 2 semestrze), wskazanie rozbieżności wykonywanych prac w stosunku do planowanych, podsumowanie prac z wykazaniem pracy zespołowej oraz wyspecyfikowanie listy dokumentów wytworzonych w projekcie (wersji końcowych – lista obejmuje dokumenty z obu semestrów w wersjach ostatecznych), które zostały umieszczone i zatwierdzone przez opiekuna w serwisie SPG.

## 1.2. Zakres dokumentu

_{określenie, co wchodzi w zakres dokumentu, a co nie wchodzi, ew. wskazanie na dokumenty powiązane}_

Dokument opisuje cele, zadania oraz osiągnięcia i pozwala zobrazować jak przebiegała praca w tym semestrze. Na końcu dokumentu znajduje się tabela załączników, gdzie można zapoznać się z innymi aspektami naszej pracy.

## 1.3. Odbiorcy

Odbiorcami dokumentu są odpowiednio:
- Opiekun projektu: mgr inż. Jan Cychnerski
- Koordynator katedralny: dr inż. Jarosław Kuchta, prof. uczelni
- Członkowie zespołu projektowego:
    - Jakub Dajczak
    - Anton Delinac
    - Stanisław Smykowski
    - Mateusz Sowiński
    - Miłosz Chojnacki

## 1.4. Terminologia

iOS – system operacyjny Apple Inc. dla urządzeń mobilnych iPhone, iPod touch oraz iPad.

Android – system operacyjny z jądrem Linux dla urządzeń mobilnych takich jak telefony komórkowe, smartfony, tablety i netbooki.

sieć neuronowa - statystyczny model obliczeniowy stosowany w uczeniu maszynowym.

open-source - rodzaj oprogramowania komputerowego, w którym kod źródłowy jest wydawany na podstawie licencji, na mocy której właściciel praw autorskich przyznaje użytkownikom prawa do badania, zmiany i rozpowszechniania oprogramowania w ramach licencji wolnego oprogramowania.

GitHub - hostingowy serwis internetowy przeznaczony do projektów programistycznych wykorzystujących system kontroli wersji Git.

OneDrive - wirtualny dysk autorstwa Microsoft.

App Store – platforma dystrybucji cyfrowej z aplikacjami dla iPada, iPhone'a oraz iPoda touch, stworzona przez Apple Inc.

Tensorflow - biblioteka programistyczna napisana przez Google Brain Team. Wykorzystywana jest w uczeniu maszynowym i głębokich sieciach neuronowych.

# 2. Rezultaty projektu

## 2.1. Założenia początkowe

_{tu należy przypomnieć w telegraficznym skrócie założenia przyjęte na początku semestru II}_

- dalsze treningi i testy sieci neuronowych do detekcji i klasyfikacji obrazów banknotów
- dopracowanie finalnej wersji aplikacji mobilnej na system iOS przystosowanej do wykorzystania przez osoby niewidome oraz niedowidzące, umożliwiającej uruchomienie wytworzonych sieci neuronowych w czasie rzeczywistym
- publikacja zbioru danych, kodu jako projekt open-source oraz dokumentacji technicznej aplikacji

## 2.2. Zakres wykonanych prac i ich charakterystyka

_{tu należy rzeczowo opisać główne prace wykonane w II semestrze, z podaniem krótkiej ich charakterystyki; może być tabela}_

### 2.2.1. Treningi sieci neuronowych

Do treningu sieci korzystaliśmy z serwera DGX station udostępnionego nam przez Katedrę Inżynierii Biomedycznej. Do implementacji sieci neuronowej wykorzystano bibliotekę Tensorflow w wersji 2.4.1 opartą na języku Python 3.8.10. Komponenty fizyczne tj. model karty graficznej użytej do treningu modelu predykcyjnego to NVIDIA A40.

### 2.2.2. Dopracowanie finalnej wersji aplikacji

Udało się znacząco poprawić wydajność aplikacji oraz dodać automatycznie oświetlanie zbyt ciemnych klatek w stopniu zadowalającym. Nie udało się natomiast dodać menu i opublikować aplikacji na AppStore. Czas, który przypadł na stworzenie menu poświęcono na poprawienie wydajności, ponieważ problem ten okazał się bardziej złożony niż zakładano. Nie udało się opublikować aplikacji w AppStore ze względu na bardzo skomplikowany proces oraz potrzebny dość duży wkład finansowy.

### 2.2.3. Publikacja kodu jako projekt open-source oraz dokumentacji

Wraz z zespołem odpowiedzialnym za aplikację mobilną na system Android założyliśmy z pomocą opiekuna repozytorium GitHub oraz stworzyliśmy projekt, na którym tworzymy zadania i przypisujemy do odpowiednich osób. Kod aplikacji udostępniamy na licencji GPL-3.0 pod linkiem [https://github.com/cvlab-ai/polish_banknotes](https://github.com/cvlab-ai/polish_banknotes).

## 2.3. Charakterystyka pracy zespołowej

_ **{tu należy rzeczowo wskazać, kto co wykonywał, w jaki sposób kierowano projektem, jak przydzielano zadania, wskazać wkład poszczególnych osób w proces tworzenia produktu, dokumentowania, obsługi systemu SPG, współpracy z klientem, opiekunem itp.; należy wykazać jak realizowano pracę zespołową; może być tabela}** _

Każda osoba w naszym zespole miała swoją rolę oraz zadania, za które była odpowiedzialna.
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

Za treningi sieci odpowiedzialny był Anton Delinac, pliki z serwisu OneDrive przesłał na serwer Jakub Dajczak. Przygotowywaniem danych zajmowali się Stanisław Smykowski oraz Mateusz Sowiński, za aplikację mobilną odpowiedzialny był Miłosz Chojnacki.

Zadania przypisywaliśmy z wykorzystaniem systemu GitHub i wbudowanej w platformę funkcji projektu. Każdy z członków miał możliwość ich podglądu oraz edycji. Plan zadań ustalał kierownik z klientem/opiekunem projektu. Spotkania odbywały się co 2 tygodnie(kiedy była taka możliwość). Trwały w okolicach 40-60 min. Omawiany był na nich dotychczasowy progres, wykonane zadania i przyszłe cele. Kierownik przygotowywał podsumowanie dotyczące tego spotkania i udostępniał je na serwisie GitHub korzystając z funkcji dyskusji.

## 2.4. Osiągnięte wyniki

_{tu należy rzeczowo opisać finalny produkt pracy zespołu}_

### 2.4.1 Sieć neuronowa

Wyniki sieci nie robią wrażenia, jednak pozostaje cały semestr na szkolenie tej sieci.

### 2.4.2 Aplikacja mobilna

Aplikacja przechwytuje klatki z tylnej domyślnej kamery, które są następnie wyświetlane na ekranie urządzenia mobilnego. Dla każdej klatki przeprowadzana jest klasyfikacja, która aktualizuje widok aplikacji. Aplikacja wspiera VoiceOver, czyli czytnik ekranu od firmy Apple dostępny na każdym urządzeniu od firmy Apple. Dodatkowo, aplikacja automatycznie wykrywa, gdy kolejne klatki są zbyt słabo oświetlone (oświetlenie klatki mierzone jest w luksach), włącza automatycznie latarkę wbudowaną w telefon, na krótki okres czasu, powiadamiając jednocześnie o tym użytkownika komunikatem głosowym. Nasza aplikacja została przetestowana na urządzeniach nowszych jak i starszych, zależało nam, aby użytkownik mógł korzystać z wszystkich funkcjonalności aplikacji w sposób płynny i przyjazny bez potrzeby posiadania najnowaszego modelu teledfonu, dlatego klasyfikacja została ograniczona tylko do niektórych klatek przechwytywanych przez kamere telefonu.

## 2.5. Rozbieżności i zmiany w realizacji projektu

_{tu uczciwe przedstawienie rozbieżności w stosunku do pierwotnego planu, wraz z uzasadnieniem jak problemy zostały rozwiązane}_

No kurde masakra

# 3. Załączniki

_{pełna lista aktualnych-końcowych wersji dokumentów, wypracowanych w trakcie realizacji projektu przez 2 semestry, wraz z wyszczególnioną aktualną wersją raportu końcowego; w szczególności:_

_- umieszczamy tutaj listę dokumentów z 1 semestru (zgodną z treścią raportu semestralnego), ale w najnowszych wersjach (jeśli podlegały korekcie, rozszerzeniu itp. i oznaczono je nowymi numerami wersji)_

_- umieszczamy tutaj listę dokumentów z 2 semestru w najnowszych wersjach, w tym również wpisujemy raport końcowy}_

_Tabela. 3.1. Specyfikacja opracowanych dokumentów w 1 semestrze_

<table>
    <tr>
        <td>L.p.</td>
        <td>Nazwa dokumentu</td>
        <td>Nazwa pliku umieszczonego w SPG</td>
    </tr>
    <tr>
        <td>1</td>
        <td>Informacje o projekcie</td>
        <td>IoP.pdf</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Dokumentacja techniczna projektu</td>
        <td>DTP.pdf</td>
    </tr>
    <tr>
        <td>3</td>
        <td>Harmonogram szczegółowy i specyfikacja wymagań</td>
        <td>HSiSW.pdf</td>
    </tr>
    <tr>
        <td>4</td>
        <td>Plakat informacyjny projektu grupowego</td>
        <td>PG_WETI_Plakat.pdf</td>
    </tr>
    <tr>
        <td>5</td>
        <td>Raport semestralny</td>
        <td>RS.pdf</td>
    </tr>
</table>

_Tabela. 3.2. Specyfikacja opracowanych dokumentów w 2 semestrze_

<table>
    <tr>
        <td>L.p.</td>
        <td>Nazwa dokumentu</td>
        <td>Nazwa pliku umieszczonego w SPG</td>
    </tr>
    <tr>
        <td>1</td>
        <td>Dokumentacja techniczna projektu</td>
        <td>DTP2.pdf</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Harmonogram szczegółowy i specyfikacja wymagań</td>
        <td>HSiSW2.pdf</td>
    </tr>
    <tr>
        <td>3</td>
        <td>Plakat informacyjny projektu grupowego</td>
        <td>PG_WETI_Plakat2.pdf</td>
    </tr>
    <tr>
        <td>4</td>
        <td>Raport końcowy</td>
        <td>RS2.pdf</td>
    </tr>
</table>