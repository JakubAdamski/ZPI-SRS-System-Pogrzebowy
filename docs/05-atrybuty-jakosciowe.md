# 5. Atrybuty jakościowe

Atrybuty jakościowe opisują *jak* system ma działać. Każde wymaganie jest mierzalne i weryfikowalne (możliwe do sprawdzenia testami, monitoringiem lub audytem).

## 5.0 Jakość wykonania

### Wydajność (Performance)

- **WNF-WYD-01:** Czas odpowiedzi serwera dla zapytania o listę dostępnych terminów (slotów) nie może przekroczyć **1.5 s** przy **200 jednoczesnych użytkownikach (P95)**.
- **WNF-WYD-02:** Czas wygenerowania kosztorysu (wyliczenie + odpowiedź API) nie może przekroczyć **1.0 s** przy **200 jednoczesnych użytkownikach (P95)**.
- **WNF-WYD-03:** Czas wczytania widoku „Kalendarz terminów” po stronie klienta (bez danych z przeglądarki cache) nie może przekroczyć **3.0 s** dla łącza o przepustowości **10 Mbps (P95)**.

### Dostępność (Availability)

- **WNF-DOS-01:** Dostępność systemu musi wynosić **99.8%** w skali roku, z wyłączeniem planowanych okien serwisowych (**maks. 2 h/miesiąc**).
- **WNF-DOS-02:** W przypadku awarii wysyłki e-mail system nie może blokować utworzenia rezerwacji; rezerwacja musi zostać zapisana, a powiadomienie powinno zostać ponowione zgodnie z polityką retry.

### Bezpieczeństwo (Security)

- **WNF-BEZ-01:** Hasła pracowników i administratorów muszą być hashowane z użyciem **bcrypt** (lub **Argon2** – jeśli zostanie wybrany), z parametrami zapewniającymi koszt obliczeniowy zgodny z dobrymi praktykami.
- **WNF-BEZ-02:** Sesja użytkownika (pracownik/admin) musi wygasać automatycznie po **30 minutach** bezczynności.
- **WNF-BEZ-03:** Wszystkie połączenia do systemu muszą być realizowane przez **HTTPS (TLS 1.2+)**; ruch HTTP ma być przekierowany na HTTPS.
- **WNF-BEZ-04:** System musi posiadać kontrolę dostępu **RBAC**: użytkownik bez roli „Admin” nie ma dostępu do funkcji administracyjnych, a użytkownik niezalogowany nie ma dostępu do paneli wewnętrznych.
- **WNF-BEZ-05:** Logi aplikacyjne nie mogą zawierać danych wrażliwych (np. pełnych danych osobowych klienta) w postaci jawnej; do debugowania stosowane są identyfikatory (np. numer rezerwacji).

### Skalowalność (Scalability)

- **WNF-SKAL-01:** Architektura systemu musi umożliwiać horyzontalne skalowanie aplikacji (stateless backend) w celu obsłużenia **5000 jednoczesnych sesji**.
- **WNF-SKAL-02:** System musi umożliwiać separację komponentów (np. serwis powiadomień) tak, aby w przyszłości można było zwiększać zasoby dla wybranych modułów bez skalowania całości.

## 5.1 Jakość projektu

### Modyfikowalność (Modifiability)

- **WNF-MOD-01:** System musi umożliwiać dodanie nowego kanału powiadomień (np. SMS) poprzez dopisanie nowego modułu/adaptera bez modyfikacji logiki rezerwacji i kosztorysu (zasada „plug-in”).
- **WNF-MOD-02:** System musi umożliwiać dodanie nowej integracji kalendarza (np. Outlook obok Google) bez zmiany istniejącego interfejsu domenowego dostępności (wymagana warstwa abstrakcji/adapter).
- **WNF-MOD-03:** Zmiana cennika i oferty (pakiety/dodatki) nie może wymagać zmian w kodzie – konfiguracja odbywa się przez panel administratora lub dane konfiguracyjne.

### Przenośność (Portability)

- **WNF-PRZEN-01:** Aplikacja musi być w pełni uruchamialna lokalnie za pomocą jednego polecenia:
  - `docker-compose up`
  - obejmując co najmniej: backend, bazę danych oraz usługę pomocniczą (np. mailhog w dev).
- **WNF-PRZEN-02:** System musi działać poprawnie na środowisku **Linux (deploy)** oraz na systemach **Windows/macOS (dev)** przy wykorzystaniu Dockera.

### Użyteczność i dostępność (Usability & Accessibility)

- **WNF-UX-01:** Proces rezerwacji (termin → usługi → kosztorys → dane → potwierdzenie) musi być możliwy do ukończenia w maksymalnie **5 minut** przez użytkownika nietechnicznego w teście użyteczności (mediana z 5 osób).
- **WNF-UX-02:** Aplikacja klienta musi być responsywna i poprawnie działać na ekranach od **360 px** szerokości.
- **WNF-ACC-01:** Kontrast tekstu i elementów interaktywnych musi spełniać co najmniej **WCAG 2.1 AA** dla kluczowych ekranów procesu rezerwacji.

### Zgodność z prawem / prywatność (Compliance & Privacy)

- **WNF-RODO-01:** System musi przetwarzać wyłącznie dane niezbędne do realizacji rezerwacji (zasada minimalizacji danych) i posiadać informację o celu przetwarzania (polityka prywatności).
- **WNF-RODO-02:** Dane rezerwacji muszą posiadać politykę retencji: po upływie **X miesięcy** (ustalone w projekcie) dane są anonimizowane lub usuwane, o ile nie ma podstaw do dalszego przechowywania.

## 5.2 Priorytetyzacja wymagań jakościowych

Priorytety atrybutów jakościowych określono podejściem **MoSCoW**.

| Priorytet | Wymagania |
|---|---|
| MUST | WNF-BEZ-01, WNF-BEZ-02, WNF-BEZ-03, WNF-BEZ-04; WNF-DOS-02; WNF-WYD-01; WNF-PRZEN-01 |
| SHOULD | WNF-WYD-02, WNF-WYD-03; WNF-DOS-01; WNF-MOD-01, WNF-MOD-02, WNF-MOD-03; WNF-UX-01, WNF-UX-02 |
| COULD | WNF-SKAL-01, WNF-SKAL-02; WNF-ACC-01; WNF-RODO-02 |
