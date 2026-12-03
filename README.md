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

## Jak pracować razem na GitHubie (`github.dev` — szybka instrukcja)

### 1. Otwieranie edytora w przeglądarce
Wejdź na stronę: **https://github.dev/ItAxolotl/technologia-vr** (albo na stronie repozytorium na GitHubie naciśnij kropkę `.` na klawiaturze).

### 2. Zanim zaczniesz pisać
Odśwież stronę lub kliknij ikonę **Source Control** po lewej (rozgałęzienie) → menu `...` → **Pull**, żeby pobrać najnowsze zmiany od reszty zespołu.

### 3. Zapisywanie i wysyłanie zmian (**Commit & Push**)
Po zakończeniu pracy **pamiętaj, żeby zapisać i wysłać zmiany na GitHuba**:
1. Kliknij ikonę **Source Control** po lewej stronie (ikona rozgałęzienia z liczbą zmian).
2. W polu wiadomości wpisz **pierwsze litery imienia i nazwiska oraz datę** (np. Jan Kowalski → `J.K. 3.12.2026`; możesz też dopisać krótko co zrobiłeś, np. `J.K. 3.12.2026 - podstrona gry`).
3. Kliknij **Commit & Push** (lub ikonę `✓`, a potem **Sync Changes / Push**).

> **Wskazówka:** Jeśli pracujesz lokalnie w terminalu (VS Code na komputerze), pamiętaj o `git pull` przed pracą oraz `git add .`, `git commit -m "J.K. 3.12.2026"` i `git push` po zakończeniu.
