# Przeglądarka grafik — GitHub Pages

Minimalistyczna przeglądarka grafik HTML pod GitHub Pages.

## Struktura repozytorium

Wariant najprostszy — wszystkie pliki w katalogu głównym repozytorium:

```text
index.html
lista.txt
.nojekyll
KKZ_Administrowanie sieci komputerowych i serwerów_set1_KWADRAT.png
KKZ_Administrowanie sieci komputerowych i serwerów_set1_POST.png
...
```

`index.html` automatycznie wczytuje `lista.txt` z tego samego folderu. Lista powinna zawierać nazwy plików PNG, po jednej nazwie w linii.

## GitHub Pages

W repozytorium wejdź w: Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main / root.

Po publikacji strona będzie dostępna pod adresem w stylu:

```text
https://NAZWA-UZYTKOWNIKA.github.io/NAZWA-REPOZYTORIUM/
```

## Aktualizacja grafik

1. Podmień/dodaj pliki PNG.
2. Zaktualizuj `lista.txt`.
3. Zrób commit/push.
4. GitHub Pages sam odświeży stronę po wdrożeniu.
