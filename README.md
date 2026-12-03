# Technologia VR — Zespół II

Projekt zespołowy (HTML i CSS) w ramach zadania **„Uczymy innych – edukacyjne witryny WWW”**.

- **Numer zespołu:** II
- **Temat witryny:** Technologia VR
- **Cel edukacyjny:** Zapoznanie użytkownika z technologią VR

---

## Skład zespołu i podział ról

| Członek zespołu | Rola | Przydzielone zagadnienie |
| --- | --- | --- |
| **Jakub Szypulski** | Lider | Zadbanie o detale i poprawność treści zapisanych na stronie |
| **Filip Pieczyński** | Projektant | Szkielet strony |
| **Jan Kujawa** | Tester | Wyszukanie informacji |
| **Jan Wabich** | Do ustalenia | Do ustalenia |

---

## Planowana struktura witryny

| Podstrona | Planowany plik | Zakres zawartości | Osoba odpowiedzialna |
| --- | --- | --- | --- |
| Strona główna | `index.html` | Wprowadzenie w technologię VR (jak działa itp.) | Wszyscy |
| Gry / Rozrywka | `pages/gry-rozrywka.html` | Jak są tworzone oraz na jakich podstawach działają | Jan Kujawa |
| Praca | `pages/praca.html` | Jak wykorzystać tę technologię do produktywnej pracy | Jakub Szypulski |
| Nauka | `pages/nauka.html` | Jak można wykorzystać technologię VR w nauce | Filip Pieczyński |

---

## Struktura katalogów

```text
technologia-vr/
├── index.html          # Strona główna (do utworzenia)
├── css/                # Wspólne arkusze stylów CSS (np. style.css)
├── pages/              # Podstrony tematyczne (gry-rozrywka.html, praca.html, nauka.html)
├── img/                # Grafiki i obrazy używane na stronie
└── README.md           # Dokumentacja projektu
```

---

## Jak pracować razem na GitHubie (szybka instrukcja)

### 1. Jednorazowe pobranie projektu na swój komputer
Każdy członek zespołu (po zaakceptowaniu zaproszenia do repozytorium) wpisuje w terminalu:

```bash
git clone https://github.com/ItAxolotl/technologia-vr.git
cd technologia-vr
```

### 2. Praca na własnej gałęzi (branch), żeby nie nadpisywać sobie nawzajem kodu
Zanim zaczniesz pisać kod, utwórz własną gałąź:

```bash
# Pobierz najnowsze zmiany z main
git checkout main
git pull

# Utwórz swoją gałąź (przykład):
git checkout -b jan/gry-rozrywka
# lub np. jakub/praca, filip/szkielet-i-nauka
```

### 3. Zapisywanie i wysyłanie zmian na GitHuba
Po wprowadzeniu zmian w swoich plikach:

```bash
git status
git add .
git commit -m "Krótki opis zmian, np. Dodanie podstrony Gry/Rozrywka"
git push -u origin nazwa-twojej-galezi
```

### 4. Łączenie zmian (Pull Request)
1. Wejdź na stronę repozytorium na GitHubie.
2. Kliknij **Compare & pull request** przy swojej gałęzi.
3. Utwórz **Pull Request** do gałęzi `main`.
4. Lider / zespół przegląda zmiany i klika **Merge pull request**, żeby połączyć je ze wspólną wersją.
