# Polityka prywatności — Asystent IO

**Ostatnia aktualizacja:** styczeń 2026

---

## Twoja prywatność jest dla nas priorytetem

Asystent IO powstał z myślą o jednym: **pomagać Ci podejmować świadome decyzje żywieniowe**. Nie budujemy profili użytkowników, nie sprzedajemy danych, nie wyświetlamy reklam.

**Nie jesteś produktem. Jesteś użytkownikiem.**

---

## Czego NIE zbieramy

Zanim powiem co zbieramy, ważniejsze jest co **nie** zbieramy:

- **Brak konta** — nie wymagamy rejestracji, logowania ani podawania emaila
- **Brak danych osobowych** — nie znamy Twojego imienia, wieku, wagi ani wzrostu
- **Brak identyfikacji** — nie przypisujemy Ci żadnego stałego identyfikatora (userId, deviceId)
- **Brak zdjęć** — zdjęcia etykiet są przetwarzane w pamięci i natychmiast usuwane; nie zapisujemy ich ani nie wysyłamy na serwer
- **Brak śledzenia lokalizacji** — nie używamy GPS ani danych o położeniu
- **Brak reklam** — nie ma w aplikacji żadnych reklam ani trackerów reklamowych

---

## Dane przechowywane lokalnie na Twoim urządzeniu

Wszystkie Twoje dane pozostają **wyłącznie na Twoim telefonie**:

| Dane | Cel | Gdzie |
|------|-----|-------|
| Historia skanów | Żebyś mógł wrócić do wcześniejszych produktów | SQLite na urządzeniu |
| Ulubione produkty | Szybki dostęp do sprawdzonych produktów | SQLite na urządzeniu |
| Cache produktów | Szybsze działanie offline (7 dni) | SQLite na urządzeniu |

**Możesz usunąć wszystkie dane** odinstalowując aplikację lub czyszcząc dane aplikacji w ustawieniach systemu.

---

## Dane wysyłane przez sieć

Aplikacja komunikuje się z internetem w dwóch celach:

### 1. Pobieranie informacji o produktach

Gdy skanujesz kod kreskowy, aplikacja wysyła **tylko kod kreskowy** do publicznej bazy [OpenFoodFacts](https://openfoodfacts.org), żeby pobrać wartości odżywcze. OpenFoodFacts to otwarta, non-profit baza produktów spożywczych.

### 2. Anonimowa statystyka użytkowania

Zbieramy **zagregowane, anonimowe statystyki**, które pomagają nam ulepszać aplikację:

| Co wysyłamy | Czego NIE wysyłamy |
|-------------|---------------------|
| Tryb skanowania (kod/OCR) | Kod kreskowy produktu |
| Kategoria wyniku (OK/Neutral/Ryzyko) | Dokładny wynik liczbowy |
| Czy produkt miał składniki | Nazwa produktu |
| Klasa ładunku glikemicznego | Wartości odżywcze |
| Które pola OCR poprawiono | Tekst z OCR |

**Nie wysyłamy żadnych identyfikatorów** — ani userId, ani deviceId, ani sessionId. Każdy event jest izolowany i nie da się go powiązać z konkretnymi skanami ani z Tobą.

Statystyki są przetwarzane przez:
- **Firebase Analytics (Google)** — zgodnie z [polityką prywatności Google](https://policies.google.com/privacy)
- **Nasz serwer analityczny** — tylko zagregowane liczniki, bez danych osobowych

---

## Uprawnienia aplikacji

| Uprawnienie | Dlaczego |
|-------------|----------|
| Kamera | Skanowanie kodów kreskowych i etykiet (OCR) |
| Internet | Pobieranie danych produktów i wysyłanie anonimowych statystyk |

Aplikacja **nie prosi** o dostęp do: kontaktów, galerii, mikrofonu, lokalizacji, pamięci zewnętrznej ani żadnych innych wrażliwych danych.

---

## Bezpieczeństwo

- Wszystkie połączenia sieciowe używają szyfrowania HTTPS
- Dane lokalne są przechowywane w prywatnym katalogu aplikacji, niedostępnym dla innych aplikacji
- Nie przechowujemy żadnych danych na zewnętrznych serwerach, które można by powiązać z Tobą

---

## Twoje prawa

Ponieważ **nie zbieramy danych osobowych** i **nie tworzymy kont użytkowników**, nie istnieje „profil użytkownika" do usunięcia ani danych do eksportu.

Jeśli chcesz usunąć lokalne dane:
1. Przejdź do **Ustawienia > Aplikacje > Asystent IO**
2. Wybierz **Wyczyść dane** lub **Odinstaluj**

---

## Zmiany w polityce prywatności

Jeśli zmienimy sposób przetwarzania danych, zaktualizujemy tę stronę i datę na górze dokumentu. Przy istotnych zmianach poinformujemy w aplikacji.

---

## Kontakt

Masz pytania dotyczące prywatności?

**Email:** [asystent.io.app@gmail.com](mailto:asystent.io.app@gmail.com)

**Wydawca:** Asystent IO

---

*Asystent IO — bo Twoje zdrowie to Twoja sprawa, nie nasza.*
