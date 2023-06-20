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
        <td>Nr wersji:  2.00 </td>
    </tr>
    <tr>
        <td rowspan=3>Odpowiedzialny za dokument: Delinac Anton, Chojnacki Miłosz</td>
        <td>Data pierwszego sporządzenia: 30.01.2023</td>
    </tr>
    <tr>
        <td>Data ostatniej aktualizacji: 20.06.2023</td>
    </tr>
    <tr>
        <td>Semestr realizacji Projektu grupowego: 2</td>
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
    <tr>
        <td>2.00</td>
        <td>Uzupełnienie informacji po 2 semestrze</td>
        <td>Całość</td>
        <td>Dajczak Jakub</td>
        <td>20.06.2023</td>
    </tr>
</table>

<h2>Spis treści</h2>

- [1. Wprowadzenie - o dokumencie](#1-wprowadzenie---o-dokumencie)
  - [1.1. Cel dokumentu](#11-cel-dokumentu)
  - [1.2. Zakres dokumentu](#12-zakres-dokumentu)
  - [1.3. Odbiorcy](#13-odbiorcy)
  - [1.4. Terminologia](#14-terminologia)
- [2. Dokumentacja techniczna projektu](#2-dokumentacja-techniczna-projektu)
  - [2.1. Sieć neuronowa](#21-sieć-neuronowa)
    - [2.1.1. Głębokie uczenie](#211-głębokie-uczenie)
    - [2.1.2. Sztuczne sieci neuronowe](#212-sztuczne-sieci-neuronowe)
    - [2.1.3. Implementacja](#213-implementacja)
  - [2.2. Aplikacja mobilna](#22-aplikacja-mobilna)
    - [2.2.1. Architektura aplikacji](#221-architektura-aplikacji)
    - [2.2.2. Podstawowe funkcjonalności aplikacji](#222-podstawowe-funkcjonalności-aplikacji)
    - [2.2.3. Deweloperskie funkcjonalności aplikacji](#223-deweloperskie-funkcjonalności-aplikacji)

# 1. Wprowadzenie - o dokumencie

## 1.1. Cel dokumentu

Celem dokumentu jest udokumentowanie informacji dotyczących produktu, jego cech funkcjonalnych, parametrów technicznych, schematów blokowych, oprogramowania, wyników działania, zdjęć produktu, pomiarów, testów oraz innych elementów wymaganych przez opiekuna i klienta.

## 1.2. Zakres dokumentu

W zakres dokumentu wchodzi opis sieci neuronowej oraz aplikacji mobilnej wraz z wykorzystanymi technologiami.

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
    <tr>
        <td>Android</td>
        <td>system operacyjny dla urządzeń mobilnych, stworzony przez firmę Google.</td>
    </tr>
    <tr>
        <td>PyTorch</td>
        <td>framework do uczenia maszynowego i głębokich sieci neuronowych, stworzony przez Facebook AI Research.</td>
    </tr>
    <tr>
        <td>YOLO</td>
        <td>alogrytm do detekcji obiektów, wspirający również klasyfikację obiektów.</td>
    </tr>
</table>

# 2. Dokumentacja techniczna projektu

## 2.1. Sieć neuronowa

W celu rozpoznawania banknotów za pomocą kamery użyto model sieci neuronowej.

### 2.1.1. Głębokie uczenie

Głębokie uczenie to metody uczenia maszynowego zbudowane z wielu warstw realizujących nieliniowe transformacje, które składają się na model hierarchiczny. Warstwy tworzą kolejne poziomy abstrakcji, najniższe warstwy reprezentują najprostsze cechy danych wejściowych, wyższe warstwy generują bardziej ogólne koncepty bazując na relacjach z poprzednich warstw.

### 2.1.2. Sztuczne sieci neuronowe

Sztuczne sieci neuronowe, czyli ANN, złożone są z warstw węzłów, które obejmują warstwę wejściową, ukryte warstwy oraz warstwę wyjściową. Każdy ze sztucznych neuronów, czyli wspomnianych węzłów, łączy się z kolejnymi oraz ma przypisaną wartość i próg. W przypadku, kiedy wyjście dowolnego z nich przekracza odpowiednią wartość, jest on aktywowany podczas przesyłania danych do następnej warstwy sieci neuronowej. Jeżeli natomiast wyjście danego węzła nie przekracza przypisanych wartości, dane nie zmieniają miejsca pobytu i pozostają w danej warstwie sieci.

Przyjmuje się, że sztuczna sieć neuronowa składająca się z większej ilości niż trzy warstwy może zostać nazwana również algorytmem uczenia głębokiego.

### 2.1.3. Implementacja

Początkowo do implementacji opisanej wyżej sieci neuronowej wykorzystano bibliotekę TensorFlow w wersji 2.4.1 opartą na języku Python 3.8.10. Komponenty fizyczne tj. karty graficzne — użyte do treningu modelu predykcyjnego — udostępnione zostały przez Katedrę Architektury Systemów Komputerowych. Model użytej karty graficznej to NVIDIA A40.

Finalna wersja sieci neuronowych jest oparta na technologi PyTorch i algorytmie YOLO w wersji 5. Wytrenowany model został dostarczony przez zespoł zajmujący się tworzeniem takiej samej aplikacji na system Android. W celu dostosowania modelu do aplikacji na system iOS, został on przekonwertowany do formatu CoreML.

## 2.2. Aplikacja mobilna

Aplikację mobilną na urządzenia z systemem iOS wytworzono w języku Swift, przy użyciu framework'a SwiftUI, implementacji programowania reaktywnego od Apple - Combine oraz biblioteki odpowiedzialnej za integracje z modelami sztucznej inteligencji - CoreML.

### 2.2.1. Architektura aplikacji

Jako architekturę aplikacji wybrano architekturę MV (Model-View). Wzorzec MV(Model-View) jest popularnym wzorcem projektowym w tworzeniu oprogramowania, który oddziela dane i stan aplikacji (Model) od jej prezentacji (Widok). Model przechowuje dane aplikacji, a Widok je wyświetla. Widok aktualizuje model, gdy pojawiają się interakcje użytkownika, a model aktualizuje widok, gdy zmieniają się dane. Takie rozdzielenie problemów poprawia czytelność kodu, łatwość utrzymania i testowania.

### 2.2.2. Podstawowe funkcjonalności aplikacji

Aplikacja przechwytuje klatki z tylnej domyślnej kamery, które są następnie wyświetlane na ekranie urządzenia mobilnego. Dla każdej klatki przeprowadzana jest klasyfikacja, która aktualizuje widok aplikacji. Aplikacja wspiera VoiceOver, czyli czytnik ekranu od firmy Apple dostępny na każdym urządzeniu od firmy Apple. Dodatkowo, aplikacja automatycznie wykrywa, gdy kolejne klatki są zbyt słabo oświetlone (oświetlenie klatki mierzone jest w luksach), włącza automatycznie latarkę wbudowaną w telefon, na krótki okres czasu, powiadamiając jednocześnie o tym użytkownika komunikatem głosowym. Nasza aplikacja została przetestowana na urządzeniach nowszych jak i starszych, zależało nam, aby użytkownik mógł korzystać z wszystkich funkcjonalności aplikacji w sposób płynny i przyjazny bez potrzeby posiadania najnowaszego modelu teledfonu, dlatego klasyfikacja została ograniczona tylko do niektórych klatek przechwytywanych przez kamere telefonu.

### 2.2.3. Deweloperskie funkcjonalności aplikacji

Dla łatwiejszego rozwijania i testowania aplikacji został zaimplementowany tryb deweloperski aplikacji. Tryb ten pozwala na dokładniejszą analizę działania modelu, pokazując trzy najbardziej prawdopodobne klasy wraz z procentem pewności. Dodatkowo możliwe jest podmienianie modelu w czasie działania aplikacji, dzięki czemu zmieniając model, nie trzeba budować aplikacji od nowa.
