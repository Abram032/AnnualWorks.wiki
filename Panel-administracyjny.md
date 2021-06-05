# Zawartość

  - [Dodanie i usuwanie administratorów](#dodanie-i-usuwanie-administratorów)
  - [Dodawanie i usuwanie użytkowników niestandardowych](#dodawanie-i-usuwanie-użytkowników-niestandardowych)
  - [Wybór terminu końcowego](#wybór-terminu-końcowego)
  - [Zmiana kursu](#zmiana-kursu)
  - [Eksportowanie ocen](#eksportowanie-ocen)

# Funkcjonalności

## Dodanie i usuwanie administratorów

Sekcja `Administratorzy` umożliwia dodanie do systemu nowych administratorów lub usunięcie istniejących. Nie ma możliwości zmiany głównego administratora, ponieważ jest on ustawiany w pliku konfiguracyjnym aplikacji.

## Dodawanie i usuwanie użytkowników niestandardowych

Sekcja `Pracownicy` umożliwia dodanie nistandardowych użytkowników do systemu, którzy nie uczestniczą w kursie, ale będą miały również dostęp do aplikcaji np. w celu wystawienia recenzji. Zalecane jest, aby osoby na tej liście były pracownikami.

## Wybór terminu końcowego

Sekcja `Termin końcowy` pozwala na ustawienie osobnego terminu końcowego, do którego aplikacja będzie pozwalać na dodawanie i edycję prac oraz recenzji. Po upływie tego terminu nie ma możliwości modyfikacji czegokolwiek. Termin może zostać zmieniony przez administratora w dowolnym momencie. Okres jest również ograniczony do obecnego semestru.

## Zmiana kursu

W sekcji `Kurs` można zmodywikować kod kursu. Zmiana kodu może spowodować, że niektórzy użytkownicy utracą dostęp do systemu, jeżeli nie są użytkownikami niestandardowymi oraz nie prowadzą nowego kursu. Kod można znaleźć na stronie przedmiotu na platformie USOS, w informacjach ogólnych w polu `Kod przedmiotu`.

## Eksportowanie ocen

Sekcja `Eksport ocen` umożliwia eksportowanie wszystkich wystawionych ocen z systemu do pliku `.csv`. W przypadku gdy, będzie istniała praca, która nie została jeszcze oceniona, nie zostanie ona wyeksportowana do pliku. Kolumny mogą zostać odpowiednio zmapowane w systemie USOS podczas importu. Kolumna `os_id` powinna zostać zmapowana do `os_id` natomiast kolumna `grade` zależnie od wybranego terminu zaliczenia. Format pliku wygląda następująco:

```
os_id - systemowy identyfikator użytkownika w USOS
grade - ocena końcowa pobrana z pracy

> export.csv:

os_id;grade;
123456;4.5;
234567;3;
345678;5;
456789;3.5;
```