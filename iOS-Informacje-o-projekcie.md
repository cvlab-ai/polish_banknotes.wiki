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
        <td>Nr wersji:  {wersja dokumentu np. 1.00} </td>
    </tr>
    <tr>
        <td rowspan=4>Odpowiedzialny za dokument: {nazwisko, imię} </td>
        <td>Data pierwszego sporządzenia:  {data wykonania pierwszej wersji dokumentu} </td>
    </tr>
    <tr>
        <td>Data ostatniej aktualizacji:  {data wykonania aktualnej wersji dokumentu} </td>
    </tr>
    <tr>
        <td>Studia I stopnia, inżynierskie</td>
    </tr>
    <tr>
        <td>Semestr realizacji Projektu grupowego: 1 {nie zmieniać}</td>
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
        <td>{opis np. wstępna wersja} </td>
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

***
# **Spis treści**

1. [Wprowadzenie - o dokumencie](#wprowadzenie---o-dokumencie)

    1. [Cel dokumentu](#cel-dokumentu)

    2. [Odbiorcy](#odbiorcy)

    3. [Terminologia](#terminologia)

2. [Cel i założenia projektu](#cel-i-założenia-projektu)

    1. [Cel projektu](#cel-projektu)

    2. [Założenia projektu](#założenia-projektu)

        1. [Tytuł podpunktu](#tytuł-podpunktu)

3. [Organizacja projektu](#organizacja-projektu)

    1. [Zespół projektowy](#zespół-projektowy)

    2. [Nadzór nad projektem](#nadzór-nad-projektem)

    3. [Infrastruktura komunikacyjna](#infrastruktura-komunikacyjna)

    4. [Zarządzanie jakością w projekcie](#zarządzanie-jakością-w-projekcie)

4. [Analiza ryzyka i zarządzanie ryzykiem w projekcie](#analiza-ryzyka-i-zarządzanie-ryzykiem-w-projekcie)

# Wprowadzenie - o dokumencie

## Cel dokumentu

{nie zmieniać }

Celem dokumentu jest uporządkowanie podstawowych informacji o projekcie, wykonawcach, temacie, zakresie projektu, wstępnie planowanym zakresie prac, zarządzaniu jakością i wykonanie uproszczonej analizy ryzyka.

 ## Odbiorcy

{określenie adresatów dokumentu, może być to typ odbiorcy; tu: zleceniobiorca (Katedra), członkowie zespołu projektowego oraz wymienione z nazwiska osoby, do których dokument ma dotrzeć}

 ## Terminologia

{wyjaśnienie używanych w dokumencie pojęć i skrótów, oznaczenia używane wewnątrz dokumentu np. oznaczenia wymagań}

 # Cel i założenia projektu

 ## Cel projektu

Celem projektu jest rozwój aplikacji mobilnej dla osób niewidomych, która umożliwi rozpoznawanie w czasie rzeczywistym polskich banknotów, na podstawie obrazu z kamery

 ## Założenia projektu

- Rozbudowa zbioru danych (filmów polskich banknotów)
- Budowa, trening i testy sieci neuronowych do detekcji i/lub klasyfikacji obrazów banknotów
- Implementacja aplikacji mobilnej na system IOS przystosowanej do wykorzystania przez osoby niewidome oraz niedowidzące, umożliwiającej uruchomienie wytworzonych sieci neuronowych w czasie rzeczywistym
- Publikacja zbioru danych oraz kodu jako projekt open-source
 ### Tytuł podpunktu

{wpisać właściwe dla projektu}

 # Organizacja projektu

 ## Zespół projektowy

{w tym punkcie należy wypełnić tabelkę określającą role poszczególnych osób w realizacji projektu oraz podać kontaktowy adres e-mailowy do każdej z osób}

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

 ## Nadzór nad projektem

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

 ## Infrastruktura komunikacyjna

{w tym punkcie należy zaplanować organizacyjne aspekty realizacji projektu; to znaczy, że zespół projektowy, w porozumieniu ze swoim opiekunem, powinien ustalić oraz spisać planowane formy i terminy konsultacji na trzech płaszczyznach:

1. spotkań studentów z opiekunem projektu – studenci z opiekunem powinni zaplanować oraz opisać metody i formy współpracy wraz ze wstępnym harmonogramem spotkań. W tym punkcie należy opisać również, w jaki sposób opiekun będzie otrzymywał informację o postępach w projekcie
2. współpracy zespołu z klientem - studenci powinni opisać, w jaki sposób planują współpracować z klientem (zwłaszcza, jeśli jest to klient zewnętrzny)
3. Kanały komunikacji:
    - Serwer Discord - chat, kanał głosowy
    - GitHub - repozytorium kodu, dokumentacja (wiki), zadania (issues)
    - Messanger - chat, kanał głosowy
4. Proces wytwarzania oprogramowania:
    - Stworzenie zadania (issue) na GitHub
    - Stworzenie odgałęzienia (branch) od głównej gałęzi (master branch)
    - Stworzenie kodu/dokumentacji/zbioru danych
    - Wystawienie prośby o przyłączenie zmian (pull request) do głównej gałęzi (master branch)
    - Weryfikacja poprawności wprowadzonych zmian przez Lidera projektu (Jakub Dajczak)
    - Ewentualne poprawki i ponowna weryfikacja poprawności
    - Przyłączenie zmian (merge) do głównej gałęzi (master branch)
5. Zadania Lidera projektu:
    - Kontakt z opiekunem projektu
    - Kontakt z klientem
    - Koordynacja przebiegu prac
    - Weryfikacja poprawności wprowadzonych zmian
    - Rozwiązywanie zaistniałych konfliktów
    - Wsparcie swoją wiedzą innych członków zespołu

 ## Zarządzanie jakością w projekcie

Zapewnienie jakości w projekcie odbywa się przez:
- Sprawdzenia poprawności/jakości kodu/dokumentacji/zbioru danych (pull request)
- Wewnętrzne testy manualne sprawdzające jakość wprowadzonych zmian
- Spotkania z opiekunem/klientem, gdzie ustalany jest zakres prac na najbliższy okres, oraz datę następnego spotkania

# Analiza ryzyka i zarządzanie ryzykiem w projekcie

{W tym punkcie należy opisać, w jaki sposób będzie się odbywać zarządzanie ryzykiem w projekcie. To znaczy należy zastanowić się i opisać, jakie są potencjalne ryzyka np. wyjazd członka zespołu projektowego na program Erasmus, pojawienie się konkurencyjnego rozwiązania na rynku, kłopoty z komunikacją z klientem, opóźnienia w zakupach itp. A następnie spróbować opisać, jak temu przeciwdziałać i jak sobie radzić w przypadku wystąpienia ryzyka. Można to zrobić w formie tabelki; w tabeli podano przykład.

Czynniki ryzyka identyfikuje się na podstawie kwestionariuszy lub list ryzyk. Zazwyczaj identyfikacja czynników ryzyka jest oparta na intuicji. Należy wskazać te czynniki ryzyka, które wydają się Państwu najistotniejsze. Opis ryzyka należy przedstawić za pomocą szablonu znajdującego się poniżej.

Dla zidentyfikowanych czynników należy przygotować strategię zarządzania ryzykiem. Możliwe sposoby zarządzania:

* unikanie – nie podejmujemy się wykonania projektu;

* minimalizowanie/zapobieganie - wpływanie na czynniki wywołujące ryzyko;

* minimalizacja skutków – wpływanie na zmniejszenie konsekwencji wystąpienia ryzyka;

* delegowanie ryzyka – np. ubezpieczenie, przerzucenie odpowiedzialności na klienta itp.;

* plany awaryjne – plany na wypadek zmaterializowania się ryzyka;

* śledzenie – można przyjąć, że któreś z ryzyk tylko śledzimy, jeżeli przygotowanie planów awaryjnych jest np. zbyt pracochłonne;

* ignorowanie – żeby przyjąć strategię ignorowania, musimy być prawie pewni, że dane zjawisko się nie zmaterializuje, bo prawdopodobieństwo jego wystąpienia jest bardzo małe.

Proszę pamiętać, że wybrana strategia zarządzania ryzykiem może być odmienna dla każdego z ryzyk. Jednak każda strategia powinna mieć swoje uzasadnienie.

Aby wykonać zadanie poprawnie, należy zastanowić się, jakie ryzyka są związane z wybranym tematem projektu grupowego}.

Tabela 4.1. Członkowie zespołu projektowego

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
        <td>Wyjazd członka zespołu</td>
        <td>50,00%</td>
        <td>Brak jednego ogniwa w projekcie. Brak dostępu do dokumentacji/ oprogramowania wytworzonej przez tą osobę.</td>
        <td>Należy przeorganizować pracę zespołu.  W związku z tym ryzykiem trzeba zadbać o odpowiednie archiwizowanie wykonanych części projektu w miejscu dostępnym dla wszystkich członków zespołu oraz przechowywanie wytworzonej dokumentacji projektu w formie edytowalnej w ustalonym miejscu.</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
</table>