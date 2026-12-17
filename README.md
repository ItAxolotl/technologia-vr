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

## Jak pracować razem na GitHubie (GitHub Codespaces — szybka instrukcja)

### 1. Otwieranie edytora (GitHub Codespaces)
1. Wejdź na stronę repozytorium: **https://github.com/ItAxolotl/technologia-vr**
2. Kliknij zielony przycisk **Code** → zakładka **Codespaces**.
3. Otwórz swój istniejący Codespace (jeśli już go masz) albo kliknij **Create codespace on main**.

### 2. Jednorazowa konfiguracja (zrób to raz w swoim Codespace)
Otwórz terminal (`Terminal → New Terminal`) i wpisz tę komendę, żeby Git automatycznie łączył zmiany bez błędów o rozjechanych gałęziach:

```bash
git config pull.rebase false
```

Jeśli wyskoczy błąd o rozjechanych gałęziach (*divergent branches*), od razu po powyższej komendzie wpisz:

```bash
git pull --no-edit origin main
git push origin main
```

*(Dodatkowo w ustawieniach `Ctrl + ,` warto ustawić `Git: Autofetch` na `true`).*

### 3. Zanim zaczniesz pisać
Pobierz najnowsze zmiany od reszty zespołu:
- W zakładce **Source Control** po lewej kliknij `...` → **Pull** (albo w terminalu wpisz `git pull`).

### 4. Podgląd strony na żywo
- Zainstaluj w Codespace rozszerzenie **Live Server** (*Ritwick Dey*) i kliknij **Go Live** w prawym dolnym rogu.
- W dolnym panelu wejdź w zakładkę **Ports**, najedź na aktywny port (np. `5500`) i kliknij ikonę globusa (**Open in Browser**).
- Jeśli w głównym folderze nie ma jeszcze `index.html`, dopisz w adresie przeglądarki ścieżkę do swojego pliku, np. `/pages/medycyna.html`.

### 5. Zapisywanie i wysyłanie zmian (**Commit & Push**)
Po zakończeniu pracy **pamiętaj, żeby zapisać i wysłać zmiany na GitHuba**:
1. Kliknij ikonę **Source Control** po lewej stronie (ikona rozgałęzienia z liczbą zmian).
2. W polu wiadomości wpisz **pierwsze litery imienia i nazwiska oraz datę** (np. Jan Kowalski → `J.K. 17.12.2026`; możesz też dopisać krótko co zrobiłeś, np. `J.K. 17.12.2026 - podstrona gry`).
3. Kliknij **Commit & Push** (lub ikonę `✓`, a potem **Sync Changes / Push**).
4. **Sprawdź na końcu**, czy na stronie **https://github.com/ItAxolotl/technologia-vr** widać Twoje nowe pliki/zmiany.

> **Wskazówka (terminal):** Zamiast klikać w Source Control, możesz też wpisać w terminalu (`Terminal → New Terminal`):
> `git add .` → `git commit -m "J.K. 17.12.2026"` → `git pull --rebase origin main` → `git push origin main`
