<div align="center">
<h1>Dokumentacja Projektu grupowego<br><br>
<i>Dokumentacja techniczna projektu</i><br><br>
Wydział Elektroniki, Telekomunikacji i Informatyki<br>
Politechnika Gdańska
</h1></div>

<table>
    <tr>
        <td><b>Nazwa i akronim projektu:</b> {nazwa projektu, np: System zabezpieczenia portu przed zagrożeniami terrorystycznymi - SZP}</td>
        <td colspan=2><b>Zleceniodawca:</b> {nazwa/nazwisko klienta}</td>
    </tr>
    <tr>
        <td><b>Numer zlecenia:</b> {numer zespołu projektowego w ramach Projektu grupowego wg systemu SPG, np. 13@KSSR'2022}</td>
        <td><b>Kierownik projektu:</b> {kierownik zespołu projektowego}</td>
        <td><b>Opiekun projektu:</b> {opiekun projektu }</td>
    </tr>
</table>

<table>
    <tr>
        <td>Nazwa / kod dokumentu: Dokumentacja techniczna produktu – DTP</td>
        <td>Nr wersji:  {wersja dokumentu np. 1.00} </td>
    </tr>
    <tr>
        <td rowspan=3>Odpowiedzialny za dokument: {nazwisko, imię} </td>
        <td>Data pierwszego sporządzenia:  {data wykonania pierwszej wersji dokumentu} </td>
    </tr>
    <tr>
        <td>Data ostatniej aktualizacji:  {data wykonania aktualnej wersji dokumentu} </td>
    </tr>
    <tr>
        <td>Semestr realizacji Projektu grupowego: {wpisać 1 lub 2}</td>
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

{UWAGA: w II semestrze dokumentacja może być rozszerzeniem dokumentacji z semestru I (nowa wersja dokumentu), może być też nowym plikiem}

# **Spis treści**
1. [Wprowadzenie - o dokumencie](#wprowadzenie---o-dokumencie)

    1. [Cel dokumentu](#cel-dokumentu)

    2. [Zakres dokumentu](#zakres-dokumentu)

    3. [Odbiorcy](#odbiorcy)

    4. [Terminologia](#terminologia)

2. [Dokumentacja techniczna projektu](#dokumentacja-techniczna-projektu)

3. [Załączniki](#załączniki)

# Wprowadzenie - o dokumencie

## Cel dokumentu

_{nie zmieniać}_

Celem dokumentu jest udokumentowanie informacji dotyczących produktu, jego cech funkcjonalnych, parametrów technicznych, schematów blokowych, oprogramowania, wyników działania, zdjęć produktu, pomiarów, testów oraz innych elementów wymaganych przez opiekuna i klienta.

## Zakres dokumentu

_{określenie, co wchodzi w zakres dokumentu, a co nie wchodzi, ew. wskazanie na dokumenty powiązane}_

## Odbiorcy

_{określenie adresatów dokumentu, może być to typ odbiorcy; tu: zleceniobiorca (Katedra), członkowie zespołu projektowego oraz wymienione z nazwiska osoby, do których dokument ma dotrzeć}_

## Terminologia

_{wyjaśnienie używanych w dokumencie pojęć i skrótów, oznaczenia używane wewnątrz dokumentu np. oznaczenia wymagań}_

<table>
    <tr>
        <td>ANN</td>
        <td>sztuczna sieć neuronowa (ang. artificial neural network)</td>
    </tr>
    <tr>
        <td>węzeł</td>
        <td>sztuczny neuron, wiele węzłów tworzy warstwę sieci</td>
    </tr>
    <tr>
        <td>wyjście</td>
        <td>wynik otrzymany na danym węźle po operacjach matematycznych</td>
    </tr>
    <tr>
        <td>Tensorflow</td>
        <td>biblioteka programistyczna napisana przez Google Brain Team. Wykorzystywana jest w uczeniu maszynowym i głębokich sieciach neuronowych.</td>
    </tr>
    <tr>
        <td>framework</td>
        <td>jest to szkielet do budowy aplikacji, który dostarcza niezbędne biblioteki i komponenty oraz definiuje strukturę i działanie danej aplikacji.</td>
    </tr>
</table>

# Dokumentacja techniczna projektu

_{o zakresie dokumentacji decyduje opiekun, tu należy zacząć opis rozwiązania technicznego wg zaleceń opiekuna, w układzie redakcyjnym najlepiej oddającym charakter projektu – kolejne rozdziały, podrozdziały, punkty}_

## 1. Sieć neuronowa

W celu rozpoznawania banknotów za pomocą kamery użyto model sieci neuronowej.

### 1.1 Głębokie uczenie

Głębokie uczenie to metody uczenia maszynowego zbudowane z wielu warstw realizujących nieliniowe transformacje, które składają się na model hierarchiczny. Warstwy tworzą kolejne poziomy abstrakcji, najniższe warstwy reprezentują najprostsze cechy danych wejściowych, wyższe warstwy generują bardziej ogólne koncepty bazując na relacjach z poprzednich warstw.

### 1.2 Sztuczne sieci neuronowe

Sztuczne sieci neuronowe, czyli ANN, złożone są z warstw węzłów, które obejmują warstwę wejściową, ukryte warstwy oraz warstwę wyjściową. Każdy ze sztucznych neuronów, czyli wspomnianych węzłów, łączy się z kolejnymi oraz ma przypisaną wartość i próg. W przypadku, kiedy wyjście dowolnego z nich przekracza odpowiednią wartość, jest on aktywowany podczas przesyłania danych do następnej warstwy sieci neuronowej. Jeżeli natomiast wyjście danego węzła nie przekracza przypisanych wartości, dane nie zmieniają miejsca pobytu i pozostają w danej warstwie sieci.

Przyjmuje się, że sztuczna sieć neuronowa składająca się z większej ilości niż trzy warstwy może zostać nazwana również algorytmem uczenia głębokiego.

### 1.3 Implementacja

Do implementacji opisanej wyżej sieci neuronowej wykorzystano bibliotekę TensorFlow w wersji 2.4.1 opartą na języku Python 3.8.10. Komponenty fizyczne tj. karty graficzne — użyte do treningu modelu predykcyjnego — udostępnione zostały przez Katedrę Architektury Systemów Komputerowych. Model użytej karty graficznej to NVIDIA A40.

## 2. Aplikacja mobilna

Aplikację mobilną na urządzenia z systemem iOS wytworzono w języku Swift, przy użyciu framework'a SwiftUI.

### 2.1 Architektura aplikacji

Jako architekturę aplikacji wybrano architekturę MV (Model-View). Wzorzec MV(Model-View) jest popularnym wzorcem projektowym w tworzeniu oprogramowania, który oddziela dane i stan aplikacji (Model) od jej prezentacji (Widok). Model przechowuje dane aplikacji, a Widok je wyświetla. Widok aktualizuje model, gdy pojawiają się interakcje użytkownika, a model aktualizuje widok, gdy zmieniają się dane. Takie rozdzielenie problemów poprawia czytelność kodu, łatwość utrzymania i testowania.

### 2.2 Podstawowe funkcjonalności aplikacji

Aplikacja przechwytuje klatki z tylnej domyślnej kamery, które są następnie wyświetlane na ekranie urządzenia mobilnego. Dla każdej klatki przeprowadzana jest klasyfikacja, która aktualizuje widok aplikacji. Aplikacja wspiera VoiceOver, czyli czytnik ekranu od firmy Apple dostępny na każdym urządzeniu od firmy Apple.

### 2.3 Deweloperskie funkcjonalności aplikacji

Dla łatwiejszego rozwijania i testowania aplikacji został zaimplementowany tryb deweloperski aplikacji. Tryb ten pozwala na dokładniejszą analizę działania modelu, pokazując trzy najbardziej prawdopodobne klasy wraz z procentem pewności. Dodatkowo możliwe jest podmienianie modelu w czasie działania aplikacji, dzięki czemu zmieniając model, nie trzeba budować aplikacji od nowa. 

# Załączniki

_{wszelkie dokumenty nie dające się wkomponować w prosty sposób w tekst, należy dołączyć w osobnych plikach, a ich spis przedstawić w formie tabeli, przykładowo:}_

Tabela 3.1. Lista załączników

<table>
    <tr>
        <td>L.p.</td>
        <td>Nazwa dokumentu</td>
        <td>Nazwa pliku</td>
    </tr>
    <tr>
        <td>1.</td>
        <td>Schemat funkcjonalny</td>
        <td></td>
    </tr>
    <tr>
        <td>2.</td>
        <td>Schemat blokowy</td>
        <td></td>
    </tr>
    <tr>
        <td>3.</td>
        <td>Schemat ideowy</td>
        <td></td>
    </tr>
    <tr>
        <td>4.</td>
        <td>Wykaz elementów</td>
        <td></td>
    </tr>
    <tr>
        <td>5.</td>
        <td>Karta katalogowa, itp.</td>
        <td></td>
    </tr>
</table>

