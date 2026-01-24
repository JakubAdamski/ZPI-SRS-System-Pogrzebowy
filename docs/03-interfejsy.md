# 3. Wymagania dotyczące interfejsów zewnętrznych

## 3.1. Interfejsy użytkownika (UI)

### 3.1.1 Ogólny styl i zasady UI

System jest aplikacją webową (responsywną), zoptymalizowaną pod urządzenia mobilne (najczęstszy scenariusz klienta) oraz desktop (panel pracownika).

Zasady UI/UX (MVP):
- prosty, „spokojny” layout (mało bodźców, czytelna typografia),
- proces w formie kroków (wizard): Termin → Usługi → Kosztorys → Dane → Potwierdzenie,
- zawsze widoczne: aktualny krok, przycisk „Wstecz”, podsumowanie kosztów (od kroku kosztorysu),
- komunikaty błędów „po ludzku”, bez technicznych kodów,
- dostępność: kontrast, duże klikalne elementy, czytelne etykiety pól.

### 3.1.2 Makiety (główny przypadek użycia: rezerwacja)

| Ekran | Cel | Kluczowe elementy |
|---|---|---|
| Termin | wybór slotu | kalendarz, lista slotów, komunikat braku terminów |
| Usługi | konfiguracja | pakiety, dodatki, walidacje niedozwolonych opcji |
| Kosztorys | wycena | rozbicie kosztów, checkbox akceptacji |
| Dane | formularz | dane kontaktowe, zgody/RODO |
| Potwierdzenie | finalizacja | numer rezerwacji, e-mail potwierdzający |
| Panel pracownika | obsługa | lista rezerwacji, filtry, zmiana statusu |

#### Eksporty makiet (Figma)

![CL-01 Termin](assets/mockups/CL-01_Termin.png)
![CL-02 Usługi](assets/mockups/CL-02_Uslugi.png)
![CL-03 Kosztorys](assets/mockups/CL-03_Kosztorys.png)
![CL-04 Dane](assets/mockups/CL-04_Dane.png)
![CL-05 Potwierdzenie](assets/mockups/CL-05_Potwierdzenie.png)

![ST-01 Login](assets/mockups/ST-01_Login.png)
![ST-02 Lista rezerwacji](assets/mockups/ST-02_Lista.png)
![ST-03 Szczegóły rezerwacji](assets/mockups/ST-03_Szczegoly.png)

## 3.2. Interfejsy programowe (API)

W tej sekcji opisujemy punkty styku z innymi systemami (integracje).

### 3.2.1 Integracje zewnętrzne (MVP + opcjonalne)

**Usługa e-mail (MVP)**
- cel: wysyłka potwierdzeń i powiadomień,
- forma: SMTP lub zewnętrzny provider (SendGrid/Mailgun itp. – zależnie od wdrożenia).

**Integracja kalendarza zakładu (opcjonalnie / po MVP albo jeśli macie to w zakresie)**
- Google Calendar API lub Microsoft Graph (Outlook),
- cel: synchronizacja rezerwacji i dostępności terminów (uniknięcie konfliktów).

**Płatności online (opcjonalnie / poza MVP)**
- bramka płatnicza (np. Stripe/Przelewy24 – zależnie od decyzji),
- cel: opłata zaliczki lub pełnej kwoty.

### 3.2.2 Wewnętrzne API systemu (proponowany kontrakt)

Poniżej minimalny zestaw endpointów (REST/JSON), potrzebny do realizacji głównego flow:

**Dostępność i terminy**
- `GET /api/slots?date=YYYY-MM-DD` → lista dostępnych slotów
- `GET /api/slots/range?from=...&to=...` → dostępność w zakresie (pod kalendarz)

**Oferta / konfigurator**
- `GET /api/packages` → lista pakietów
- `GET /api/packages/{id}` → szczegóły pakietu i opcje

**Kosztorys**
- `POST /api/quotes` → wyliczenie kosztorysu na podstawie wyborów

**Rezerwacja**
- `POST /api/reservations` → utworzenie rezerwacji
- `GET /api/reservations/{id}` → podgląd rezerwacji (np. dla potwierdzenia)

**Panel pracownika**
- `GET /api/staff/reservations?status=...&date=...`
- `PATCH /api/staff/reservations/{id}/status` → zmiana statusu

**Autoryzacja**
- Klient (MVP): bez konta lub token „linkowy” (jeśli potrzebny dostęp do podglądu).
- Pracownik/Admin: logowanie + JWT/sesja + role (RBAC).
