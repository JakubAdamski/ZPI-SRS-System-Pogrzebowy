# 1. Wstęp

## 1.1 Cel dokumentu

Niniejszy dokument stanowi **Specyfikację Wymagań Oprogramowania (SRS)** dla produktu: **System rezerwacji usług pogrzebowych online** (wersja: **MVP 1.0**). Dokument opisuje wymagania funkcjonalne i niefunkcjonalne systemu oraz ograniczenia i założenia projektowe, stanowiąc podstawę do projektowania, implementacji i testów, a także „kontrakt" pomiędzy interesariuszami biznesowymi a zespołem wytwórczym.

**Adresaci dokumentu:**
- interesariusze biznesowi (właściciel zakładu pogrzebowego, partnerzy),
- analitycy i projektanci (UX/UI, architektura),
- zespół deweloperski,
- testerzy/QA,
- osoby akceptujące zakres MVP.

## 1.2 Wizja, zakres i cele produktu

### Wizja

Zapewnienie spokoju, godności i wsparcia w najtrudniejszych chwilach życia poprzez intuicyjne, cyfrowe narzędzie, które przejmuje ciężar formalności, pozwalając rodzinom skupić się na tym, co najważniejsze – godnym pożegnaniu bliskich.

### Zakres (co system będzie robił)

System wspiera cyfrową obsługę kluczowych elementów organizacji pogrzebu w trybie online, w szczególności:
- wybór terminu i rezerwację usług,
- konfigurację pakietu usług (np. trumna/kwiaty/oprawa/transport),
- automatyczne generowanie kosztorysu,
- komunikację poprzez automatyczne powiadomienia (potwierdzenia, przypomnienia, statusy).

### Cele biznesowe i KPIs

**Główny cel biznesowy (SMART):** w ciągu 6 miesięcy od uruchomienia MVP osiągnąć sytuację, w której **≥60% rezerwacji** usług pogrzebowych jest realizowanych przez platformę online oraz **skrócić średni czas obsługi klienta o 30%**.

**Kluczowe KPI:**
- **≥60%** rezerwacji dokonanych online w ciągu 6 miesięcy od uruchomienia MVP,
- skrócenie średniego czasu obsługi jednej rodziny (np. z 45 min do **≤30 min**),
- **≥80%** pozytywnych opinii dotyczących wygody procesu rezerwacji (ankieta po usłudze).

### Cele użytkowników

**Rodzina organizująca pogrzeb:** załatwić formalności szybciej, ograniczyć telefony i wizyty, uzyskać **przejrzysty kosztorys** przed potwierdzeniem.

**Pracownik zakładu:** zmniejszyć liczbę błędów w rezerwacjach i konfliktów terminów, ograniczyć ręczne przepisywanie danych.

### Poza zakresem (czego system nie będzie robił)

W ramach MVP system **nie obejmuje**:
- pełnego systemu back-office do laboratorium funeralnego (np. dokumentacja zabiegów/chemii) – to inny obszar produktowy,
- platformy opieki nad grobami i zleceń sprzątania (oddzielny przypadek użycia),
- zaawansowanego ERP zakładu (magazyn, kadry, księgowość jako główny moduł),
- integracji płatności jako funkcji obowiązkowej w MVP (możliwa w fazie rozwoju po MVP).

## 1.3. Definicje, akronimy i skróty

### Definicje (pojęcia domenowe):

- **System / Aplikacja** – platforma webowa umożliwiająca klientom rezerwację usług pogrzebowych online oraz pracownikom obsługę rezerwacji w panelu.
- **Klient** – osoba (rodzina/organizator), która konfiguruje usługę, otrzymuje kosztorys i tworzy rezerwację.
- **Pracownik** – użytkownik wewnętrzny obsługujący rezerwacje (podgląd, aktualizacja statusu).
- **Administrator** – użytkownik wewnętrzny zarządzający konfiguracją systemu (oferta, cennik, dostępność, konta/róle).
- **Termin / Slot** – jednostka dostępności w kalendarzu (data + godzina), możliwa do rezerwacji przez klienta.
- **Kalendarz dostępności** – zbiór slotów wraz z ich stanem (dostępny/zajęty/zablokowany).
- **Rezerwacja** – zapis w systemie powiązany z wybranym slotem oraz konfiguracją usług; posiada unikalny numer rezerwacji.
- **Konfiguracja usług** – wybór wariantu ceremonii, pakietu i dodatków dokonany przez klienta w procesie rezerwacji.
- **Pakiet usług** – predefiniowany zestaw usług o ustalonej cenie bazowej (np. Podstawowy/Standard/Premium).
- **Dodatki** – opcjonalne elementy usługi, które zwiększają koszt (np. transport, oprawa, kwiaty).
- **Kosztorys** – automatycznie wyliczone podsumowanie kosztów wynikające z konfiguracji (pakiet + dodatki) przedstawione przed finalizacją rezerwacji.
- **Status rezerwacji** – stan obsługi rezerwacji (np. Złożona, Potwierdzona, Anulowana, Zrealizowana).
- **Powiadomienie** – komunikat wysyłany automatycznie (minimum e-mail) po zdarzeniach w systemie (utworzenie rezerwacji, zmiana statusu, anulowanie).

### Akronimy i skróty:

- **SRS** (Software Requirements Specification) – specyfikacja wymagań oprogramowania.
- **MVP** (Minimum Viable Product) – minimalna wersja produktu zapewniająca działanie kluczowego procesu end-to-end.
- **KPI** (Key Performance Indicators) – mierniki sukcesu produktu.
- **WNF** – wymaganie niefunkcjonalne (atrybut jakościowy).
- **WF** – wymaganie funkcjonalne.
- **UX/UI** – doświadczenie użytkownika / interfejs użytkownika.
- **RBAC** (Role-Based Access Control) – kontrola dostępu oparta o role.
- **API** – interfejs programistyczny umożliwiający komunikację modułów/usług.
- **RODO/GDPR** – regulacje dotyczące ochrony danych osobowych.
- **WCAG** – standard dostępności treści cyfrowych (np. WCAG 2.1 AA).
- **TLS/HTTPS** – protokoły zabezpieczające transmisję danych w sieci.

## 1.4. Przegląd dokumentu

- **Rozdział 1 – Wstęp:** określa cel dokumentu, zakres systemu oraz przedstawia definicje i skróty, aby ujednolicić rozumienie terminologii.
- **Rozdział 2 – Opis ogólny:** opisuje główne moduły systemu, role użytkowników (wraz z personami), ograniczenia projektowe oraz założenia.
- **Rozdział 3 – Interfejsy zewnętrzne:** przedstawia interfejs użytkownika (UI) dla głównego procesu rezerwacji oraz opisuje planowane integracje i API.
- **Rozdział 4 – Wymagania funkcjonalne:** zawiera wymagania funkcjonalne opisane jako historyjki użytkownika oraz kryteria akceptacji (scenariusz główny, alternatywny i wyjątkowy), wraz z priorytetyzacją.
- **Rozdział 5 – Atrybuty jakościowe:** definiuje mierzalne wymagania niefunkcjonalne (wydajność, dostępność, bezpieczeństwo, skalowalność, modyfikowalność, przenośność, użyteczność i zgodność z RODO) oraz ich priorytety.
- **Rozdział 6 – Odkrywanie i analiza wymagań:** zawiera analizę porównawczą (konkurencja/wzorce), wnioski wpływające na wymagania oraz dodatki: modele analityczne, persony i listę kwestii otwartych.
