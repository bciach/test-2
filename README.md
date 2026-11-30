# Test praktyczny #02 – Dogs App

**Czas na wykonanie zadania: 3 godziny lekcyjne (135 minut).**

Celem zadania jest samodzielne przygotowanie aplikacji umożliwiającej przeglądanie i wyszukiwanie ras psów z wykorzystaniem React i TypeScript.

Test został podzielony na zadanie podstawowe i rozszerzone. Nie musisz wykonać wszystkich funkcjonalności, aby otrzymać ocenę pozytywną. W pierwszej kolejności wykonaj zadanie podstawowe, a następnie realizuj kolejne elementy zadania rozszerzonego.

Poprawność, jakość i samodzielność wykonania kodu są ważniejsze niż liczba zaimplementowanych funkcjonalności. Nie poświęcaj nadmiernie dużo czasu na wygląd aplikacji.

---

## Zasady pracy i samodzielności

### Historia commitów

* Wykonuj commit po zakończeniu każdej logicznej części zadania, np. konfiguracji projektu, przygotowaniu danych, routingu, wyszukiwarce, sortowaniu czy filtrowaniu.

* Każdy commit powinien mieć czytelną nazwę, która odzwierciedla wprowadzone zmiany.

* Historia commitów powinna przedstawiać rzeczywisty, logiczny i stopniowy rozwój aplikacji. Nie twórz sztucznej historii commitów po zakończeniu całego zadania.

* **Oddanie całego rozwiązania w jednym commicie lub przedstawienie nielogicznej historii zmian, która nie odzwierciedla naturalnego procesu tworzenia aplikacji, będzie traktowane jako podejrzenie plagiatu (pracy niesamodzielnej) i będzie podstawą do weryfikacji samodzielności wykonania zadania.**

### Korzystanie z AI (LLM)

* Możesz wykorzystać AI do wygenerowania danych testowych oraz jako pomoc w nauce i zrozumieniu zagadnień.

* Nie kopiuj bez zrozumienia gotowego kodu wygenerowanego przez LLM (np. ChatGPT, Claude lub GitHub Copilot).

* Jeżeli korzystasz z funkcji, metod, hooków lub innych rozwiązań, których nie omawialiśmy na lekcjach, upewnij się, że rozumiesz, jak działają, dlaczego ich używasz i jaki problem rozwiązują.

* **Musisz być w stanie samodzielnie wyjaśnić działanie każdego fragmentu oddanego kodu, niezależnie od tego, skąd pochodziło rozwiązanie.**

* Nauczyciel może poprosić Cię o wyjaśnienie wybranego fragmentu kodu lub jego samodzielną modyfikację w celu zweryfikowania Twojej wiedzy i samodzielności.

* Oddanie skopiowanego rozwiązania jako własnej pracy będzie traktowane jako plagiat.

---

## Zadanie podstawowe

### 1. Przygotowanie projektu

* Utwórz publiczne repozytorium na GitHubie o nazwie `dogs-app`.
* Utwórz aplikację z wykorzystaniem Vite, React i TypeScript.
* Skonfiguruj ESLint i upewnij się, że jest poprawnie skonfigurowany dla projektu React + TypeScript.
* Upewnij się, że polecenia `npm run dev` oraz `npm run lint` działają poprawnie.
* Pracuj na osobnym branchu i wykonuj commit po zakończeniu każdej logicznej części zadania, zgodnie z zasadami opisanymi powyżej.

### 2. Przygotowanie danych

Przygotuj plik `dogs.json` zawierający listę 20 różnych ras psów. Możesz wykorzystać AI do wygenerowania danych.

Każda rasa powinna posiadać następujące informacje:

* Unikatowy identyfikator.
* Nazwę rasy (np. Labrador Retriever, Chihuahua, Owczarek niemiecki).
* Orientacyjną wagę dorosłego psa danej rasy (w kilogramach, jako jedną wartość liczbową).
* Orientacyjną cenę zakupu psa z hodowli (w PLN).
* Krótki opis rasy.

Zdefiniuj własny typ `Dog` w TypeScript, który będzie odzwierciedlał strukturę przygotowanych danych.

Waga i cena powinny być wartościami liczbowymi.

### 3. Routing i nawigacja

Zainstaluj i skonfiguruj React Router.

Aplikacja powinna posiadać dwie podstrony:

* `/` – strona główna zawierająca krótką informację o aplikacji.
* `/dogs` – strona zawierająca listę ras psów.

Przygotuj nawigację, która umożliwi przechodzenie pomiędzy podstronami bez przeładowywania całej aplikacji.

### 4. Wyświetlanie listy ras psów

Na podstronie `/dogs` wyświetl wszystkie rasy psów znajdujące się w pliku `dogs.json`.

Przygotuj osobny, wielokrotnego użytku komponent `DogCard`, który będzie odpowiedzialny za wyświetlanie informacji o pojedynczej rasie psa.

Każda karta powinna zawierać:

* Nazwę rasy.
* Wagę w kilogramach.
* Cenę w PLN.

Lista powinna być generowana dynamicznie na podstawie danych z pliku JSON, a nie wpisana ręcznie w JSX.

### 5. Wyszukiwarka

Na podstronie `/dogs` przygotuj wyszukiwarkę, która umożliwi wyszukiwanie psów na podstawie nazwy rasy.

* Wyniki powinny aktualizować się podczas wpisywania tekstu.
* Wyszukiwarka nie powinna rozróżniać wielkości liter.
* Wyczyszczenie pola wyszukiwania powinno przywrócić pełną listę ras psów (z uwzględnieniem ewentualnych aktywnych filtrów z zadania rozszerzonego).
* Jeżeli żadna rasa nie spełnia kryteriów wyszukiwania, wyświetl odpowiedni komunikat.

---

## Zadanie rozszerzone

### 1. Sortowanie

Rozbuduj podstronę `/dogs` o możliwość sortowania listy ras psów.

Dostępne opcje sortowania:

* Domyślnie – kolejność z pliku JSON.
* Alfabetycznie według nazwy rasy (A-Z).
* Według ceny – od najniższej do najwyższej.
* Według ceny – od najwyższej do najniższej.

Zmiana sposobu sortowania powinna automatycznie aktualizować wyświetlaną listę.

### 2. Filtrowanie

Dodaj możliwość filtrowania psów na podstawie ich wielkości.

Na potrzeby zadania przyjmij następujący umowny podział wagowy:

| Wielkość psa | Waga |
| --- | --- |
| Mały | Do 5 kg włącznie |
| Średni | Powyżej 5 kg do 10 kg włącznie |
| Duży | Powyżej 10 kg |

Użytkownik powinien mieć możliwość wyświetlenia wszystkich ras psów lub wybrania jednej z trzech kategorii.

Przygotowane dane powinny zawierać rasy psów z każdej kategorii.

Wyszukiwanie, sortowanie oraz filtrowanie powinny działać jednocześnie, niezależnie od kolejności ich ustawiania.

### 3. Podstrona szczegółów rasy

Rozbuduj routing o dynamiczną podstronę `/dogs/:id`.

Kliknięcie w kartę rasy (lub dedykowany link na karcie) powinno przenosić użytkownika do podstrony zawierającej szczegółowe informacje o wybranej rasie.

Na podstronie powinny znaleźć się:

* Nazwa rasy.
* Waga psa.
* Cena psa.
* Opis rasy.
* Możliwość powrotu do listy ras psów.

Dane powinny być pobierane z przygotowanej listy na podstawie identyfikatora rasy znajdującego się w adresie URL.

Jeżeli rasa o podanym identyfikatorze nie istnieje, wyświetl odpowiedni komunikat.

### 4. Search Params (Query Parameters)

Wykorzystaj Search Params dostępne w React Router, aby przechowywać w adresie URL informacje o aktualnie wybranym sortowaniu oraz filtrowaniu.

Przykładowy adres URL:

`/dogs?sort=price-asc&size=small`

Powyższy adres powinien wyświetlić rasy małych psów posortowane od najniższej do najwyższej ceny (o ile użytkownik nie zawęził dodatkowo wyników wyszukiwarką).

* Zmiana sortowania powinna aktualizować odpowiedni parametr w URL.
* Zmiana filtra powinna aktualizować odpowiedni parametr w URL.
* Zmiana jednego parametru nie powinna usuwać drugiego.
* Po odświeżeniu strony lub otwarciu skopiowanego adresu URL ustawienia sortowania i filtrowania powinny zostać odtworzone, zarówno na liście, jak i w kontrolkach.

### 5. Dodawanie ras psów do ulubionych

Na podstronie szczegółów każdej rasy dodaj przycisk umożliwiający dodanie jej do ulubionych lub usunięcie jej z ulubionych.

* Lista ulubionych ras psów powinna być przechowywana w stanie komponentu rodzica odpowiedzialnego za listę ras psów, a nie w stanie pojedynczej karty lub podstrony szczegółów.

* Wykorzystaj komunikację pomiędzy komponentem rodzica a komponentami dzieci, przekazując odpowiednie dane i funkcje (callbacki).

* Ta sama rasa nie może zostać dodana do ulubionych więcej niż raz.

* Przycisk powinien odzwierciedlać aktualny stan, wyświetlając „Dodaj do ulubionych” lub „Usuń z ulubionych”.

* Na liście ras psów wyświetl informację o aktualnej liczbie ulubionych ras psów.

* Lista ulubionych powinna zachować swój stan podczas przechodzenia pomiędzy listą psów a podstronami szczegółów ras. Komponent przechowujący ten stan powinien pozostać zamontowany podczas tej nawigacji.

Nie jest wymagane zapisywanie ulubionych ras psów w `localStorage` ani przechowywanie ich po odświeżeniu aplikacji.

---

## Wymagania końcowe

* Kod powinien być czytelny i podzielony na odpowiednie komponenty.
* Wykorzystaj TypeScript i unikaj stosowania typu `any`.
* Oddziel logikę filtrowania, wyszukiwania i sortowania od JSX.
* Wystarczy podstawowa stylizacja CSS zapewniająca czytelność i użyteczność aplikacji. Zaawansowany design nie jest wymagany.
* Aplikacja powinna działać bez błędów w konsoli przeglądarki i przechodzić sprawdzanie przez ESLint (`npm run lint`).
* Po zakończeniu pracy utwórz Pull Request i wykonaj merge do głównego brancha (`main` lub `master`).

---

## Kryteria oceniania

| Ocena | Wymagania |
| --- | --- |
| 2 | Poprawna konfiguracja projektu, dane, typy TypeScript i dynamiczne wyświetlanie listy ras psów |
| 3 | Kompletne zadanie podstawowe |
| 4 | Zadanie podstawowe oraz sortowanie i filtrowanie |
| 5 | Dodatkowo dynamiczny routing i Search Params |
| 6 | Całość zadania, w tym obsługa ulubionych, komunikacja między komponentami i odpowiednia jakość kodu |

Na każdą ocenę obowiązują zasady samodzielności, regularnych commitów i oddania zadania.

---

## Oddanie zadania

Prześlij link do swojego publicznego repozytorium na GitHubie na adres `bartosz.ciach@technischools.com`.

Przed oddaniem zadania upewnij się, że wszystkie zmiany zostały wysłane do zdalnego repozytorium, a aplikacja działa poprawnie.

**Powodzenia!**
