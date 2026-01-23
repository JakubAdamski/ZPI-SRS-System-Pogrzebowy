# 4. Wymagania funkcjonalne

Wymagania funkcjonalne opisano w układzie zorientowanym na funkcjonalność. Dla każdej głównej funkcji zdefiniowano: tytuł, opis, historyjki użytkownika, cel biznesowy, warunki wstępne i końcowe oraz kryteria akceptacji w scenariuszach: głównym, alternatywnym i wyjątkowym.

---

## 4.1 Rezerwacja terminu online

**ID:** WF-REZ  
**Priorytet:** MUST  
**Tytuł:** Rezerwacja terminu online  
**Opis:** Umożliwia klientowi wybór dostępnego terminu (slotu) i utworzenie rezerwacji usługi w systemie.

**Historyjki użytkownika:**
- Jako **klient**, chcę móc **wybrać dostępny termin ceremonii i zarezerwować go online**, abym **nie musiał dzwonić i mógł szybko zabezpieczyć termin**.
- Jako **pracownik zakładu**, chcę **widzieć nowe rezerwacje w panelu**, abym **mógł je potwierdzić i planować realizację**.

**Cel biznesowy:** Zmniejszenie liczby telefonów i ręcznych ustaleń terminów, ograniczenie konfliktów w grafiku oraz przyspieszenie obsługi rodziny.

**Warunki wstępne:**
- System posiada zdefiniowane sloty dostępności (kalendarz terminów).
- Klient ma dostęp do ekranu wyboru terminu (bez konta lub w trybie gościa).

**Warunki końcowe:**
- Rezerwacja zostaje zarejestrowana w systemie i otrzymuje unikalny numer.
- Wybrany slot staje się niedostępny dla innych użytkowników.

**Kryteria akceptacji:**
- **WF-REZ-01: Pomyślne utworzenie rezerwacji (Scenariusz Główny)**  
  - **Given:** Jestem klientem na ekranie wyboru terminu.  
  - **And:** System wyświetla listę dostępnych slotów dla wybranego dnia.  
  - **When:** Wybiorę slot i kliknę „Dalej”, a następnie zakończę proces i kliknę „Zarezerwuj termin”.  
  - **Then:** System utworzy rezerwację i pokaże numer rezerwacji.  
  - **And:** Slot zostanie oznaczony jako zajęty (niedostępny dla innych klientów).  
  - **And:** Rezerwacja będzie widoczna w panelu pracownika.

- **WF-REZ-02: Brak dostępnych slotów w wybranym dniu (Scenariusz Alternatywny)**  
  - **Given:** Jestem klientem na ekranie wyboru terminu.  
  - **And:** Dla wybranego dnia nie ma żadnych wolnych slotów.  
  - **When:** Wybiorę ten dzień w kalendarzu.  
  - **Then:** System wyświetli komunikat „Brak dostępnych terminów w tym dniu”.  
  - **And:** System umożliwi mi wybór innego dnia bez utraty postępu.

- **WF-REZ-03: Konflikt – slot zarezerwowany w międzyczasie (Scenariusz Wyjątkowy)**  
  - **Given:** Jestem klientem i wybrałem slot, który był dostępny w momencie wyświetlenia listy.  
  - **And:** Inny klient zarezerwował ten sam slot chwilę wcześniej.  
  - **When:** Kliknę „Zarezerwuj termin”.  
  - **Then:** System nie utworzy rezerwacji.  
  - **And:** System wyświetli komunikat „Wybrany termin jest już niedostępny”.  
  - **And:** System poprosi mnie o wybór innego slotu.

---

## 4.2 Konfiguracja usług i pakietów

**ID:** WF-USL  
**Priorytet:** MUST  
**Tytuł:** Konfiguracja usług i pakietów  
**Opis:** Umożliwia klientowi wybór wariantu ceremonii, pakietu oraz dodatków, które będą podstawą kosztorysu i rezerwacji.

**Historyjka użytkownika:**
- Jako **klient**, chcę móc **wybrać pakiet usług i dodatkowe opcje**, abym **dopasował usługę do potrzeb i budżetu**.

**Cel biznesowy:** Ustandaryzowanie zbierania informacji o usłudze, ograniczenie błędów i przyspieszenie przygotowania oferty/kosztorysu.

**Warunki wstępne:**
- Administrator zdefiniował pakiety, dodatki i reguły dostępności opcji.
- Klient przeszedł do kroku konfiguracji usług.

**Warunki końcowe:**
- Wybrane elementy pakietu i dodatków są zapisane w konfiguracji procesu i mogą zostać użyte do wyliczenia kosztorysu.

**Kryteria akceptacji:**
- **WF-USL-01: Pomyślna konfiguracja pakietu (Scenariusz Główny)**  
  - **Given:** Jestem klientem na ekranie konfiguracji usług.  
  - **And:** System wyświetla dostępne warianty ceremonii, pakiety i dodatki.  
  - **When:** Wybiorę wariant ceremonii, pakiet oraz (opcjonalnie) dodatki i kliknę „Dalej”.  
  - **Then:** System zapisze mój wybór.  
  - **And:** System umożliwi przejście do kroku kosztorysu.

- **WF-USL-02: Zmiana wyboru po powrocie (Scenariusz Alternatywny)**  
  - **Given:** Skonfigurowałem usługi i przeszedłem dalej (np. do kosztorysu).  
  - **When:** Kliknę „Wstecz” i zmienię pakiet lub dodatki.  
  - **Then:** System zapisze nowe wybory.  
  - **And:** Po przejściu dalej system użyje zaktualizowanej konfiguracji.

- **WF-USL-03: Niedozwolony dodatek dla wybranego wariantu (Scenariusz Wyjątkowy)**  
  - **Given:** Jestem klientem na ekranie konfiguracji usług.  
  - **And:** Dany dodatek jest niedostępny dla wybranego wariantu/pakietu.  
  - **When:** Spróbuję wybrać niedostępny dodatek.  
  - **Then:** System nie pozwoli go zaznaczyć.  
  - **And:** System pokaże krótką informację, dlaczego opcja jest niedostępna.

---

## 4.3 Generowanie kosztorysu

**ID:** WF-KOSZT  
**Priorytet:** MUST  
**Tytuł:** Automatyczne generowanie kosztorysu  
**Opis:** System oblicza koszt na podstawie konfiguracji usług i prezentuje podsumowanie do akceptacji przed finalizacją rezerwacji.

**Historyjka użytkownika:**
- Jako **klient**, chcę **zobaczyć kosztorys dla wybranych usług**, abym **znał przewidywaną cenę przed potwierdzeniem rezerwacji**.

**Cel biznesowy:** Zwiększenie transparentności ceny, ograniczenie rezygnacji na późnym etapie oraz zmniejszenie liczby pytań telefonicznych o wycenę.

**Warunki wstępne:**
- Klient skonfigurował pakiet/usługi (wariant, pakiet, dodatki).
- System posiada aktualny cennik.

**Warunki końcowe:**
- Kosztorys zostaje wyświetlony i powiązany z konfiguracją klienta.
- Klient może zaakceptować kosztorys jako warunek przejścia do finalizacji rezerwacji.

**Kryteria akceptacji:**
- **WF-KOSZT-01: Pomyślne wyliczenie i prezentacja kosztorysu (Scenariusz Główny)**  
  - **Given:** Jestem klientem po skonfigurowaniu usług.  
  - **When:** Przejdę do kroku „Kosztorys”.  
  - **Then:** System wyświetli łączny koszt.  
  - **And:** System pokaże rozbicie na elementy (pakiet + dodatki).

- **WF-KOSZT-02: Aktualizacja kosztorysu po zmianie konfiguracji (Scenariusz Alternatywny)**  
  - **Given:** Widzę kosztorys dla aktualnej konfiguracji.  
  - **When:** Wrócę do konfiguracji usług, zmienię pakiet/dodatki i przejdę z powrotem do kosztorysu.  
  - **Then:** System przeliczy kosztorys.  
  - **And:** System pokaże zaktualizowaną kwotę i rozbicie.

- **WF-KOSZT-03: Brak akceptacji kosztorysu blokuje finalizację (Scenariusz Wyjątkowy)**  
  - **Given:** System wyświetla kosztorys.  
  - **When:** Nie zaznaczę checkboxa „Akceptuję kosztorys” i spróbuję przejść dalej.  
  - **Then:** System zablokuje przejście do finalizacji.  
  - **And:** System wyświetli komunikat o konieczności akceptacji kosztorysu.

---

## 4.4 Automatyczne powiadomienia

**ID:** WF-PWIAD  
**Priorytet:** MUST  
**Tytuł:** Automatyczne powiadomienia o rezerwacji i zmianach statusu  
**Opis:** System wysyła powiadomienia (minimum e-mail) po utworzeniu rezerwacji oraz przy zmianie jej statusu.

**Historyjki użytkownika:**
- Jako **klient**, chcę **otrzymywać potwierdzenia i informacje o zmianach**, abym **miał pewność, że rezerwacja jest przyjęta i znam jej aktualny status**.
- Jako **pracownik**, chcę **otrzymać informację o nowej rezerwacji**, abym **mógł szybko ją podjąć do obsługi**.

**Cel biznesowy:** Zmniejszenie niepewności klienta i liczby kontaktów „czy na pewno zapisane?”, poprawa komunikacji i jakości obsługi.

**Warunki wstępne:**
- Klient podał e-mail (w MVP wymagany).
- System ma skonfigurowaną usługę wysyłki e-mail.

**Warunki końcowe:**
- Klient otrzymuje potwierdzenie rezerwacji.
- Klient otrzymuje informację o zmianach statusu (jeśli dotyczy).
- (Opcjonalnie) pracownik otrzymuje powiadomienie o nowej rezerwacji.

**Kryteria akceptacji:**
- **WF-PWIAD-01: Potwierdzenie rezerwacji e-mailem (Scenariusz Główny)**  
  - **Given:** Utworzyłem rezerwację i podałem poprawny adres e-mail.  
  - **When:** System zapisze rezerwację.  
  - **Then:** System wyśle e-mail potwierdzający.  
  - **And:** E-mail zawiera numer rezerwacji, termin oraz podsumowanie usługi.

- **WF-PWIAD-02: Powiadomienie o zmianie statusu (Scenariusz Alternatywny)**  
  - **Given:** Moja rezerwacja istnieje w systemie.  
  - **When:** Pracownik zmieni status rezerwacji (np. „Złożona” → „Potwierdzona”).  
  - **Then:** System wyśle do mnie e-mail z informacją o nowym statusie.

- **WF-PWIAD-03: Błąd wysyłki powiadomienia (Scenariusz Wyjątkowy)**  
  - **Given:** Rezerwacja została utworzona.  
  - **And:** Usługa e-mail jest chwilowo niedostępna.  
  - **When:** System spróbuje wysłać potwierdzenie.  
  - **Then:** System zapisze błąd w logach/zdarzeniach.  
  - **And:** System ponowi próbę wysyłki zgodnie z polityką retry.  
  - **And:** Rezerwacja pozostanie utworzona.

---

## 4.5 Logowanie i kontrola dostępu

**ID:** WF-AUTH  
**Priorytet:** MUST  
**Tytuł:** Logowanie pracownika/administratora i kontrola dostępu  
**Opis:** System umożliwia logowanie użytkowników wewnętrznych (pracownik, administrator) oraz ogranicza dostęp do funkcji na podstawie ról.

**Historyjki użytkownika:**
- Jako **pracownik**, chcę **zalogować się do panelu pracownika**, abym **mógł obsługiwać rezerwacje**.
- Jako **administrator**, chcę **mieć dostęp do panelu administracyjnego**, abym **zarządzać ofertą i dostępnością**.
- Jako **właściciel systemu**, chcę **ograniczać dostęp do funkcji według ról**, abym **chronił dane i zapobiegał nieautoryzowanym działaniom**.

**Cel biznesowy:** Zapewnienie bezpieczeństwa danych, rozdzielenie odpowiedzialności oraz ograniczenie ryzyka błędów i nadużyć.

**Warunki wstępne:**
- Istnieją konta pracowników/administratorów utworzone w systemie.
- System posiada mechanizm autentykacji (login+hasło) i autoryzacji (RBAC).

**Warunki końcowe:**
- Użytkownik wewnętrzny uzyskuje sesję dostępu po poprawnym logowaniu.
- Użytkownik bez odpowiedniej roli nie ma dostępu do paneli i operacji niezgodnych z rolą.

**Kryteria akceptacji:**
- **WF-AUTH-01: Poprawne logowanie (Scenariusz Główny)**  
  - **Given:** Posiadam aktywne konto pracownika lub administratora.  
  - **When:** Podam poprawny login i hasło oraz zatwierdzę logowanie.  
  - **Then:** System zaloguje mnie do aplikacji.  
  - **And:** System przekieruje mnie do panelu zgodnego z moją rolą.

- **WF-AUTH-02: Niepoprawne dane logowania (Scenariusz Alternatywny)**  
  - **Given:** Jestem na ekranie logowania.  
  - **When:** Podam niepoprawny login lub hasło.  
  - **Then:** System nie zaloguje mnie.  
  - **And:** System wyświetli komunikat o błędnych danych (bez ujawniania, czy login istnieje).

- **WF-AUTH-03: Próba dostępu bez uprawnień (Scenariusz Wyjątkowy)**  
  - **Given:** Jestem zalogowany jako pracownik (bez roli administratora).  
  - **When:** Spróbuję wejść do panelu administratora lub wykonać operację admina.  
  - **Then:** System odmówi dostępu („Brak uprawnień”).  
  - **And:** Operacja nie zostanie wykonana.

---

## 4.6 Panel pracownika

**ID:** WF-PRAC  
**Priorytet:** SHOULD  
**Tytuł:** Panel pracownika – lista rezerwacji i zmiana statusu  
**Opis:** Umożliwia pracownikowi przeglądanie i filtrowanie rezerwacji oraz aktualizację statusu.

**Historyjki użytkownika:**
- Jako **pracownik**, chcę **widzieć listę rezerwacji z podstawowymi informacjami**, abym **mógł szybko zorientować się w bieżących sprawach**.
- Jako **pracownik**, chcę **zmieniać status rezerwacji**, abym **odzwierciedlał postęp obsługi i informował klienta**.

**Cel biznesowy:** Usprawnienie pracy operacyjnej, ograniczenie błędów i zapewnienie spójnej informacji o stanie realizacji.

**Warunki wstępne:**
- Pracownik jest zalogowany i ma rolę „Pracownik”.
- W systemie istnieją rezerwacje.

**Warunki końcowe:**
- Pracownik widzi rezerwacje w panelu.
- Zmiany statusu są zapisane w systemie.

**Kryteria akceptacji:**
- **WF-PRAC-01: Wyświetlenie listy rezerwacji (Scenariusz Główny)**
  - **Given:** Jestem zalogowany jako pracownik.
  - **And:** W systemie istnieją rezerwacje.
  - **When:** Otworzę panel pracownika.
  - **Then:** System wyświetli listę rezerwacji zawierającą co najmniej: numer, termin, status, dane kontaktowe klienta.
  - **And:** Mogę przejść do szczegółów rezerwacji.

- **WF-PRAC-02: Filtrowanie rezerwacji (Scenariusz Alternatywny)**
  - **Given:** Widzę listę rezerwacji w panelu pracownika.
  - **When:** Ustawię filtr po dacie i/lub statusie.
  - **Then:** System pokaże tylko rezerwacje spełniające warunki filtra.
  - **And:** Mogę wyczyścić filtr i wrócić do pełnej listy.

- **WF-PRAC-03: Brak autoryzacji (Scenariusz Wyjątkowy)**
  - **Given:** Nie jestem zalogowany lub nie mam roli „Pracownik”.
  - **When:** Spróbuję wejść do panelu pracownika lub zmienić status.
  - **Then:** System odmówi dostępu.
  - **And:** Status rezerwacji nie zostanie zmieniony.

---

## 4.7 Panel administratora

**ID:** WF-ADMIN  
**Priorytet:** COULD  
**Tytuł:** Panel administratora – konfiguracja oferty i dostępności  
**Opis:** Umożliwia administratorowi zarządzanie pakietami, dodatkami, cenami oraz slotami dostępności.

**Historyjki użytkownika:**
- Jako **administrator**, chcę **zarządzać pakietami i dodatkami wraz z cenami**, abym **utrzymywał aktualną ofertę i poprawnie wyliczał kosztorysy**.
- Jako **administrator**, chcę **zarządzać dostępnością terminów**, abym **unikać konfliktów w grafiku**.

**Cel biznesowy:** Zapewnienie aktualnej oferty i cen, ograniczenie błędów w kosztorysach i szybka reakcja na zmiany dostępności.

**Warunki wstępne:**
- Administrator jest zalogowany i ma rolę „Administrator”.
- System przechowuje konfigurację oferty i slotów.

**Warunki końcowe:**
- Oferta/cennik/dostępność są zapisane i widoczne w procesie klienta.
- Zmiany są uwzględniane przy kosztorysie i rezerwacji.

**Kryteria akceptacji:**
- **WF-ADMIN-01: Dodanie/edycja pakietu i cennika (Scenariusz Główny)**
  - **Given:** Jestem zalogowany jako administrator.
  - **When:** Dodam/edytuję pakiet (nazwa, opis, cena, dodatki) i zapiszę.
  - **Then:** System zapisze konfigurację.
  - **And:** Pakiet będzie dostępny w konfiguratorze klienta i w kosztorysie.

- **WF-ADMIN-02: Zmiana dostępności terminów (Scenariusz Alternatywny)**
  - **Given:** Jestem zalogowany jako administrator.
  - **When:** Zablokuję slot lub dodam nowe sloty i zapiszę.
  - **Then:** System zaktualizuje dostępność.
  - **And:** Klient nie zobaczy zablokowanych slotów jako dostępnych.

- **WF-ADMIN-03: Walidacja danych (Scenariusz Wyjątkowy)**
  - **Given:** Edytuję pakiet/cennik.
  - **When:** Spróbuję zapisać dane niepoprawne (np. brak nazwy, cena ≤ 0).
  - **Then:** System zablokuje zapis i pokaże komunikaty walidacyjne.
  - **And:** Poprzednia konfiguracja pozostanie bez zmian.

---

## 4.8 Anulowanie rezerwacji przez klienta

**ID:** WF-ANUL  
**Priorytet:** SHOULD  
**Tytuł:** Anulowanie rezerwacji przez klienta  
**Opis:** System umożliwia klientowi anulowanie rezerwacji zgodnie z zasadami (np. do określonego czasu przed terminem) oraz zwalnia termin w kalendarzu.

**Historyjki użytkownika:**
- Jako **klient**, chcę **móc anulować rezerwację**, abym **mógł zareagować na zmianę okoliczności**.
- Jako **pracownik**, chcę **wiedzieć, że rezerwacja została anulowana**, abym **nie planował zasobów na nieaktualne zlecenie**.

**Cel biznesowy:** Zmniejszenie kosztów operacyjnych (mniej telefonów/anulacji ręcznych) i lepsze zarządzanie dostępnością.

**Warunki wstępne:**
- Rezerwacja istnieje w systemie.
- Klient potrafi zidentyfikować rezerwację (np. numer + e-mail/telefon lub link z powiadomienia).
- Zasady anulowania są zdefiniowane.

**Warunki końcowe:**
- Status rezerwacji = „Anulowana”.
- Slot wraca do puli dostępnych (o ile nie jest zablokowany innym powodem).
- Klient otrzymuje powiadomienie o anulowaniu.

**Kryteria akceptacji:**
- **WF-ANUL-01: Pomyślne anulowanie w dozwolonym czasie (Scenariusz Główny)**
  - **Given:** Posiadam rezerwację ze statusem „Złożona” lub „Potwierdzona”.
  - **And:** Do terminu pozostało więcej niż dopuszczalne minimum.
  - **When:** Wybiorę „Anuluj rezerwację” i potwierdzę.
  - **Then:** System ustawi status na „Anulowana”.
  - **And:** System zwolni slot terminu.
  - **And:** Otrzymam powiadomienie o anulowaniu.

- **WF-ANUL-02: Próba anulowania po czasie (Scenariusz Alternatywny)**
  - **Given:** Do terminu pozostało mniej niż dopuszczalne minimum.
  - **When:** Spróbuję anulować rezerwację.
  - **Then:** System nie zmieni statusu.
  - **And:** Wyświetli komunikat „Anulowanie online niedostępne — skontaktuj się z zakładem”.

- **WF-ANUL-03: Nieprawidłowa identyfikacja rezerwacji (Scenariusz Wyjątkowy)**
  - **Given:** Podaję błędne dane identyfikujące rezerwację.
  - **When:** Spróbuję otworzyć szczegóły lub anulować rezerwację.
  - **Then:** System nie pokaże szczegółów i nie anuluje rezerwacji.
  - **And:** Wyświetli komunikat o braku możliwości odnalezienia rezerwacji lub braku uprawnień.

---

# 4.9 Priorytetyzacja wymagań

Priorytety określono zgodnie z podejściem **MoSCoW**.

## MUST (MVP – wymagania krytyczne)
- **WF-REZ** Rezerwacja terminu online  
- **WF-USL** Konfiguracja usług i pakietów  
- **WF-KOSZT** Generowanie kosztorysu  
- **WF-PWIAD** Automatyczne powiadomienia (minimum e-mail)  
- **WF-AUTH** Logowanie i kontrola dostępu (dla paneli wewnętrznych)

## SHOULD (ważne, ale możliwe MVP+)
- **WF-PRAC** Panel pracownika: przegląd rezerwacji i obsługa statusów  
- **WF-ANUL** Anulowanie rezerwacji przez klienta

## COULD (po MVP / rozwój)
- **WF-ADMIN** Panel administratora: zarządzanie ofertą, cennikiem i dostępnością  
- Integracja kalendarza (Google/Outlook)  
- Płatności online  
- Dodatkowe kanały powiadomień (SMS/push)
