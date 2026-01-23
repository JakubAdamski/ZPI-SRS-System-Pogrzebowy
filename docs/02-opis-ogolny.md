# 2. Opis ogólny

## 2.1. Główne funkcje produktu

Poniżej ogólny zarys modułów systemu (szczegóły zostaną doprecyzowane w Rozdziale 4):

- **Moduł rezerwacji terminu (core)**
  - przegląd dostępnych terminów (slotów),
  - wybór terminu i utworzenie rezerwacji,
  - walidacja konfliktów (brak podwójnych rezerwacji tego samego terminu).

- **Moduł konfiguracji usług / pakietów (core)**
  - wybór rodzaju ceremonii i elementów usługi,
  - dobór opcji (np. transport, oprawa, dodatkowe usługi),
  - reguły biznesowe (np. opcje zależne od rodzaju ceremonii).

- **Moduł kosztorysu (core)**
  - automatyczne wyliczenie kosztów na podstawie wybranego pakietu/opcji,
  - prezentacja podsumowania i ceny przed potwierdzeniem rezerwacji,
  - możliwość zapisania/ponownego podglądu kosztorysu.

- **Moduł powiadomień (core)**
  - automatyczne potwierdzenia (np. po rezerwacji),
  - przypomnienia o terminie / zmianach statusu,
  - kanały: e-mail (MVP), opcjonalnie SMS/push w rozwoju.

- **Moduł panelu pracownika (operacyjny)**
  - lista zgłoszeń/rezerwacji,
  - podgląd szczegółów zlecenia,
  - zmiana statusu i podstawowa obsługa procesu.

- **Moduł administracyjny (konfiguracja)**
  - zarządzanie ofertą/pakietami i cennikiem,
  - zarządzanie dostępnością terminów (lub synchronizacja),
  - konta i role użytkowników (pracownicy/administratorzy).

- **Integracje (opcjonalne / faza po MVP)**
  - integracja kalendarza (Google/Outlook lub wewnętrzny grafik),
  - płatności online (jeśli wprowadzane, to jako rozszerzenie).

## 2.2. Klasy użytkowników

### Klasa 1: Klient (Rodzina organizująca pogrzeb) – rola kluczowa

- **Opis:** Osoba, która chce możliwie szybko i bez wielokrotnych telefonów zarezerwować termin i dobrać usługi, uzyskać kosztorys oraz potwierdzenia.
- **Uprawnienia (MVP):** Przegląd terminów, konfiguracja usług, uzyskanie kosztorysu, utworzenie rezerwacji, odbieranie powiadomień.

**Persona 1: Anna, 37 lat**
- **Kontekst:** Organizuje pogrzeb bliskiej osoby, działa pod presją czasu i emocji.
- **Cele:** Zarezerwować termin „od ręki”, zrozumieć koszty bez ukrytych opłat, ograniczyć formalności.
- **Bóle:** Niejasne ceny, trudność w dodzwonieniu się do zakładu.
- **Zachowania:** Korzysta głównie z telefonu, oczekuje prostoty.

**Persona 2: Piotr, 58 lat**
- **Kontekst:** Mniej techniczny, woli tradycyjne rozwiązania, ale docenia oszczędność czasu.
- **Cele:** Krok po kroku przejść przez proces bez poczucia „zagubienia”, możliwość łatwego powrotu do poprzedniego kroku.
- **Bóle:** Zbyt duża liczba opcji na jednym ekranie, trudne słownictwo branżowe.
- **Zachowania:** Korzysta z laptopa, uważnie czyta instrukcje i etykiety pól.

### Klasa 2: Pracownik zakładu / Konsultant – rola kluczowa

- **Opis:** Obsługuje zgłoszenia, weryfikuje dane, pilnuje terminów i realizacji.
- **Uprawnienia (MVP):** Podgląd rezerwacji i szczegółów, zmiana statusu, koordynacja notatek wewnętrznych.

**Persona 1: Marek, 42 lata**
- **Kontekst:** Prowadzi wiele spraw równolegle, koordynuje logistykę.
- **Cele:** Uniknąć konfliktów w kalendarzu, mieć komplet danych od klienta w jednym miejscu.
- **Bóle:** Ręczne przepisywanie danych z kartek do komputera, pomyłki w terminach.
- **Zachowania:** Ceni szybkie filtry na liście rezerwacji.

**Persona 2: Katarzyna, 29 lat**
- **Kontekst:** Koordynatorka logistyki (transport, zasoby, auta).
- **Cele:** Szybki wgląd w plan dnia („co i kiedy”), efektywne planowanie zasobów na podstawie statusów.
- **Bóle:** Zmiany „last-minute” bez automatycznych powiadomień.
- **Zachowania:** Pracuje dynamicznie, oczekuje czytelnych widoków kalendarza.

### Klasa 3: Administrator systemu – rola kluczowa

- **Opis:** Osoba odpowiedzialna za konfigurację oferty, cennika, dostępności oraz zarządzanie kontami pracowników.
- **Uprawnienia:** Zarządzanie pakietami i cenami, konfiguracja slotów, zarządzanie rolami (RBAC), wgląd w statystyki.

**Persona 1: Janusz, 55 lat (Właściciel)**
- **Kontekst:** Zarządza firmą, dba o rentowność i wizerunek.
- **Cele:** Pełna kontrola nad „źródłem prawdy” (ceny), monitorowanie liczby rezerwacji online.
- **Bóle:** Obawa przed skomplikowanym zarządzaniem technologią.
- **Zachowania:** Sprawdza statystyki raz dziennie, rzadko zmienia konfigurację, ale wymaga, by była ona bezbłędna.

**Persona 2: Monika, 30 lat (Manager biura)**
- **Kontekst:** Odpowiedzialna za bieżącą konfigurację systemu i wsparcie pracowników.
- **Cele:** Sprawne dodawanie nowych slotów dostępności, szybkie szkolenie nowych pracowników w obsłudze panelu.
- **Bóle:** Trudne do odkręcenia błędy w cenniku.
- **Zachowania:** Zaawansowany użytkownik, oczekuje masowych akcji (np. „zablokuj cały tydzień”).

### Klasa 4: Gość (niezalogowany klient) – opcjonalnie

- **Opis:** Osoba, która chce najpierw sprawdzić orientacyjne ceny i ofertę przed podaniem danych.
- **Uprawnienia:** Przegląd oferty i dostępności w ograniczonym zakresie.

## 2.3. Ograniczenia projektowe i implementacyjne

### 2.3.1 Technologiczne

- System ma być dostępny jako aplikacja webowa (responsywna, działająca na urządzeniach mobilnych i desktop).
- Wymóg zapewnienia bezpiecznego logowania dla pracowników/administratorów oraz kontroli ról (RBAC).
- Dane wrażliwe muszą być chronione: szyfrowanie transmisji (HTTPS/TLS) oraz bezpieczne przechowywanie haseł (hashowanie).
- Architektura powinna umożliwiać rozbudowę o integracje (np. kalendarz, płatności) bez przebudowy całego systemu.
- Ograniczenie infrastrukturalne: rozwiązanie możliwe do wdrożenia na typowym hostingu/VM (brak zależności od specjalistycznego sprzętu).

### 2.3.2 Organizacyjne

- Projekt realizowany w ramach zajęć – obowiązuje termin oddania zgodny z harmonogramem kursu oraz forma zgodna z wymaganiami zadania (SRS + późniejsze artefakty).
- Ograniczona dostępność zespołu (praca w niepełnym wymiarze, równoległe obowiązki) → preferowane proste i sprawdzone rozwiązania.
- Zakres MVP musi być możliwy do dowiezienia w czasie – priorytet funkcji „end-to-end”: termin → konfiguracja → kosztorys → rezerwacja → powiadomienie.

### 2.3.3 Prawne i środowiskowe

- Zgodność z RODO/GDPR: minimalizacja danych, określenie celu przetwarzania, prawa użytkownika, retencja danych.
- Logi systemowe nie mogą zawierać danych wrażliwych w postaci jawnej.
- Wymóg przejrzystej informacji o przetwarzaniu danych (polityka prywatności, zgody – jeśli wymagane).

## 2.4. Założenia projektowe

- Użytkownik (klient) posiada aktywny e-mail i/lub numer telefonu, aby otrzymywać powiadomienia.
- Cennik i oferta są utrzymywane przez administratora jako źródło prawdy dla kosztorysu (system nie „zgaduje” cen).
- Terminy są zarządzane w systemie albo pochodzą z kalendarza zakładu – w obu wariantach system ma jedno źródło dostępności, aby unikać konfliktów.
- W MVP płatność online może być pominięta (rezerwacja nie wymaga transakcji), a ewentualne płatności to etap rozwoju.
- Klient akceptuje, że część formalności może zostać domknięta w kontakcie z konsultantem (telefonicznie lub na miejscu), natomiast system ma maksymalnie ograniczać liczbę kroków wymagających kontaktu.
- Dostęp do panelu pracownika/administratora jest ograniczony do uprawnionych osób (role), a każdy zapis istotnej zmiany statusu powinien być rejestrowany (audit trail) w minimalnym zakresie.
