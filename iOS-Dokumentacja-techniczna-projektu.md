<div align="center">
<h1>Dokumentacja Projektu grupowego<br><br>
<i>Dokumentacja techniczna projektu</i><br><br>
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
        <td>Nazwa / kod dokumentu: Dokumentacja techniczna produktu – DTP</td>
        <td>Nr wersji:  1.00 </td>
    </tr>
    <tr>
        <td rowspan=3>Odpowiedzialny za dokument: Delinac Anton, Chojnacki Miłosz</td>
        <td>Data pierwszego sporządzenia: 30.01.2023</td>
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
        <td>0.8</td>
        <td>Opis sieci</td>
        <td>Dokumentacja techniczna projektu</td>
        <td>Delinac Anton</td>
        <td>30.01.2023</td>
    </tr>
    <tr>
        <td>0.9</td>
        <td>Opis aplikacji</td>
        <td>Dokumentacja techniczna projektu</td>
        <td>Chojnacki Miłosz</td>
        <td>30.01.2023</td>
    </tr>
    <tr>
        <td>1.00</td>
        <td>Uzupełnienie informacji</td>
        <td>Całość</td>
        <td>Dajczak Jakub</td>
        <td>30.01.2023</td>
    </tr>
</table>

# **Spis treści**
1. [Wprowadzenie - o dokumencie](#wprowadzenie---o-dokumencie)

    1. [Cel dokumentu](#cel-dokumentu)

    2. [Zakres dokumentu](#zakres-dokumentu)

    3. [Odbiorcy](#odbiorcy)

    4. [Terminologia](#terminologia)

2. [Dokumentacja techniczna projektu](#dokumentacja-techniczna-projektu)

# Wprowadzenie - o dokumencie

## Cel dokumentu

Celem dokumentu jest udokumentowanie informacji dotyczących produktu, jego cech funkcjonalnych, parametrów technicznych, schematów blokowych, oprogramowania, wyników działania, zdjęć produktu, pomiarów, testów oraz innych elementów wymaganych przez opiekuna i klienta.

## Zakres dokumentu

_{określenie, co wchodzi w zakres dokumentu, a co nie wchodzi, ew. wskazanie na dokumenty powiązane}_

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
