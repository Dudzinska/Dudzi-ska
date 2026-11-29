# Spotkanie 4 – Diagram komponentów i diagramy sekwencji (FocusUnlock)

## 1. Wyodrębnienie komponentów systemu (Zadanie 4.1)

| Komponent | Typ | Odpowiedzialność | Interfejs dostarczany (Provided) | Interfejs wymagany (Required) | Uzasadnienie podziału |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Aplikacja mobilna FocusUnlock** | Wewnętrzny | Obsługa interfejsu użytkownika, ekran główny, ustawianie limitów, nakładanie blokady, aparat, wykresy tygodniowe. | – (interfejs graficzny dla użytkownika) | `REST API Weryfikacji`, `UsageStats & Overlay API` | Oddzielenie warstwy klienckiej działającej lokalnie na telefonie od logiki serwerowej i kluczy API AI. |
| **Panel webowy moderatora** | Wewnętrzny | Wyświetlanie kolejki niejednoznacznych zdjęć i umożliwienie moderatorowi akceptacji lub odrzucenia jednym kliknięciem. | – (interfejs WWW dla moderatora) | `API Panelu Moderacji` | Moderatorzy pracują z przeglądarek komputerowych; osobny komponent pozwala wdrażać panel niezależnie od aplikacji mobilnej. |
| **Serwis weryfikacji (Backend API)** | Wewnętrzny | Odbieranie zdjęć, komunikacja z AI, kolejkowanie zgłoszeń do moderacji, zapis wyników i automatyczne usuwanie zdjęć (RODO). | `REST API Weryfikacji`, `API Panelu Moderacji` | `Vision API`, połączenie z bazą danych | Centralizuje logikę weryfikacji i chroni klucze do zewnętrznego API AI oraz dane użytkowników przed dostępem z klienta. |
| **Baza danych** | Zewnętrzny / Składowanie | Trwałe przechowywanie bazy zadań, metadanych zgłoszeń oraz kont moderatorów. | Interfejs zapytań SQL | – | Standardowe wydzielenie warstwy persystencji w celu łatwego tworzenia kopii zapasowych i skalowania. |
| **Zewnętrzny system AI (Vision API)** | Zewnętrzny | Automatyczna analiza przesłanego zdjęcia pod kątem zgodności z wybranym zadaniem. | `Vision API` | – | Wymienialny dostawca usługi AI – ukrycie go za interfejsem pozwala zmienić model (np. OpenAI na Google Vision) bez zmian w aplikacji mobilnej. |
| **System operacyjny urządzenia (Android)** | Zewnętrzny | Udostępnianie statystyk użycia aplikacji, wyświetlanie nakładki blokującej i dostarczanie powiadomień. | `UsageStats & Overlay API` | – | System operacyjny jest jedynym źródłem danych o czasie aktywności innych aplikacji oraz mechanizmu blokady. |

---

## 2. Diagram komponentów (Zadanie 4.2)

Źródło: [diagram-komponentow.puml](diagram-komponentow.puml)

![Diagram komponentów FocusUnlock](diagram-komponentow.png)

---

## 3. Wybór scenariuszy do analizy (Zadanie 4.3)

Do szczegółowej analizy na diagramach sekwencji wybrano **2 kluczowe funkcjonalności**:

1. **Monitorowanie limitu czasu, powiadomienia ostrzegawcze i blokada aplikacji** (*UC-04, UC-05, UC-06*) – jest to podstawowy mechanizm działania aplikacji w tle, wymagający cyklicznej współpracy (`loop`) między aplikacją FocusUnlock a systemem operacyjnym Android oraz warunkowego (`opt`) wyzwalania powiadomień i blokady.
2. **Odblokowanie aplikacji poprzez wykonanie zadania i weryfikację zdjęcia (AI / Moderator)** (*UC-07, UC-08, UC-09, UC-10*) – jest to najbardziej złożony i ryzykowny proces w systemie, łączący wielu uczestników (Użytkownik, Backend, AI, Moderator) oraz wiele ścieżek alternatywnych (`alt`) zależnych od poziomu pewności AI.

---

## 4. Diagramy sekwencji (Zadanie 4.4)

### 4.1 Scenariusz 1: Monitorowanie limitu, ostrzeżenia i blokada
Źródło: [diagram-sekwencji-limity.puml](diagram-sekwencji-limity.puml)

![Diagram sekwencji – limity i blokada](diagram-sekwencji-limity.png)

### 4.2 Scenariusz 2: Odblokowanie aplikacji i weryfikacja zdjęcia (AI / Moderator)
Źródło: [diagram-sekwencji-odblokowanie.puml](diagram-sekwencji-odblokowanie.puml)

![Diagram sekwencji – odblokowanie aplikacji](diagram-sekwencji-odblokowanie.png)

---

## 5. Weryfikacja spójności (Zadanie 4.5)

Zestawienie potwierdza, że wszystkie kluczowe komunikaty z diagramów sekwencji mają swoje pokrycie w operacjach klas (Spotkanie 3) lub interfejsach komponentów (Spotkanie 4):

| Komunikat na diagramie sekwencji | Odpowiadająca operacja z diagramu klas (Lab 3) lub interfejs komponentu (Lab 4) | Status spójności |
| :--- | :--- | :---: |
| `ustawLimit(60)` | `AplikacjaMonitorowana.ustawLimit(limitMinut : int)` | Zgodny |
| `obliczCzasDzienny(dzisiaj)` | `SesjaUzycia.obliczCzasDzienny(data : Date)` | Zgodny |
| `sprawdzProgOstrzezenia(zuzytyCzas)` | `AplikacjaMonitorowana.sprawdzProgOstrzezenia(zuzytyCzas : int)` | Zgodny |
| `zablokuj()` | `AplikacjaMonitorowana.zablokuj()` | Zgodny |
| `odblokuj()` | `AplikacjaMonitorowana.odblokuj()` | Zgodny |
| `zweryfikuj(zgloszenie)` (AI) | `WeryfikatorAI.zweryfikuj(zgloszenie)` / interfejs `Vision API` | Zgodny |
| `zweryfikuj(zgloszenie)` (Moderator) | `WeryfikatorModeracyjny.zweryfikuj(zgloszenie)` / `API Panelu Moderacji` | Zgodny |
| `zapiszWynikWeryfikacji(...)` | `ZgloszenieOdblokowania.zapiszWynikWeryfikacji(zaakceptowano, pewnosc)` | Zgodny |
| `usunZdjecie()` | `ZgloszenieOdblokowania.usunZdjecie()` | Zgodny |
| `prześlij zgłoszenie (zadanieId, zdjęcie)` | Interfejs `REST API Weryfikacji` komponentu `Serwis weryfikacji` | Zgodny |
| `wyślij powiadomienie` / `nałóż ekran blokady` | Interfejs `UsageStats & Overlay API` komponentu `System operacyjny (Android)` | Zgodny |
