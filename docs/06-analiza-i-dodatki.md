# 6. Odkrywanie i analiza wymagań

## 6.1. Analiza porównawcza

Celem analizy porównawczej było zestawienie naszego rozwiązania z praktykami rynkowymi, aby wskazać mocne strony, luki oraz inspiracje do usprawnień SRS.

### Krok 1: Identyfikacja konkurencji i wzorców

**Konkurencja pośrednia / lokalne wzorce (PL):**
- Zakłady pogrzebowe oferujące obsługę zdalną/online (np. konsultacje, wycena online, przesyłanie dokumentów, informowanie o postępach)  
  https://zaklad-pogrzebowy.com.pl/obsluga-klienta-zdalnie/

**Wzorce funkcjonalne (global / narzędzia branżowe):**
- Marketplace porównujący ceny i oferty zakładów (transparentność cen, porównywanie usług w okolicy)  
  https://www.funeralocity.com/
- System kalendarza/rezerwacji wizyt dla branży cmentarnej/pogrzebowej (publiczne sloty, rezerwacja przez Internet)  
  https://pbsgeo.com/en/funeral-calendar-cemetery-management-software/
- Oprogramowanie operacyjne dla zakładów pogrzebowych (cenniki, automatyczne liczenie kosztów, powiadomienia, zadania)  
  https://tusoft.com.pl/oferta/28-obsluga_pogrzebu
- Kalkulatory/estymatory kosztów jako osobna funkcja na stronach firm (jasna estymacja kosztów jako element UX)  
  https://freemanbrothers.co.uk/advice-and-guidance/funeral-cost-estimation-tool/

### Krok 2: Kryteria oceny (tabela)

| Kryterium | Co sprawdzamy | Dlaczego ważne dla naszego SRS |
|---|---|---|
| Funkcjonalność core | rezerwacja terminu, konfigurator, kosztorys | musi domykać proces „end-to-end” |
| Transparentność cen | czy jest porównanie/wycena/estymator | zmniejsza liczbę telefonów i rezygnacji |
| UX procesu | czy jest „krok po kroku”, jasne komunikaty | użytkownicy w stresie potrzebują prostoty |
| Obsługa zdalna | dokumenty online, statusy, komunikacja | ogranicza wizyty i przyspiesza formalności |
| Powiadomienia | potwierdzenia, statusy, odporność na błędy | buduje zaufanie i odciąża pracowników |
| Operacje (back-office) | panel pracownika, zadania, kalendarz | kluczowe dla realizacji i redukcji pomyłek |
| Integracje | kalendarz / płatności / e-mail | ułatwiają wdrożenie i rozwój produktu |
| Bezpieczeństwo i prywatność | dane wrażliwe, logi, dostęp role | branża wysokiej wrażliwości danych |
| Model biznesowy | porównywarka vs narzędzie dla zakładu | wpływa na zakres funkcji i priorytety |

### Krok 3: Synteza wyników i wnioski do SRS

**Co rynek robi dobrze (warto zaadaptować):**
- Obsługa zdalna jako standard UX: część firm komunikuje „zorganizuj zdalnie”, oferując elementy typu przesyłanie dokumentów, katalog produktów i statusy postępu. Wpływa to na nasze rozszerzenia (COULD/SHOULD) związane z dokumentami i statusem.
- Transparentność cen / porównywanie kosztów: marketplace’y budują wartość na jawności cen i prostym porównaniu. U nas to uzasadnia silny nacisk na kosztorys i jego czytelne rozbicie.
- Kalendarz i rezerwacje jako „single source of truth”: narzędzia stricte kalendarzowe pokazują sens publikowania slotów i rezerwowania online. U nas to wzmacnia wymagania o konfliktach, blokadach i spójności dostępności.
- Automatyzacja operacji po stronie zakładu: systemy branżowe akcentują cenniki, automatyczne wyliczenia kosztów i powiadomienia dla pracowników. U nas to wspiera wymagania dot. panelu pracownika i modyfikowalności cennika oraz niezawodności powiadomień.

**Słabe punkty / luki widoczne rynkowo (szansa na wyróżnik):**
- Często „online” oznacza tylko kontakt lub konsultację, a nie pełny proces z rezerwacją terminu + kosztorysem + potwierdzeniami. To uzasadnia nasze MVP „end-to-end” jako przewagę.
- Estymatory kosztów bywają oderwane od realnej konfiguracji usługi. W SRS doprecyzowujemy, że kosztorys wynika bezpośrednio z wybranych pakietów/dodatków i reguł.

**Wpływ analizy na treść SRS (konkretne decyzje):**
- Utrzymujemy kosztorys jako MUST i wymagamy rozbicia kosztów oraz aktualizacji po zmianach konfiguracji.
- Utrzymujemy silne wymagania o blokowaniu konfliktów terminów i spójności dostępności.
- Wprowadzamy jasne rozróżnienie: MVP = rezerwacja/wycena/powiadomienia, a funkcje „zdalnych formalności” (dokumenty, szersze statusy) jako rozszerzenie (COULD).
- Wymagania jakościowe dot. bezpieczeństwa i logów podnosimy do MUST, bo branża operuje wrażliwymi danymi.

# 7. Dodatek

## Dodatek A: Diagram przypadków użycia (Use Case Diagram)

> **Miejsce na diagram** – wrzuć plik np. do `docs/assets/diagrams/use-case-diagram.png`
> i podmień link poniżej.

![Diagram przypadków użycia](assets/diagrams/use-case-diagram.png)

## Dodatek B: Persony użytkowników

### Klient (Rodzina)

**Persona 1: Anna (37)**
- Kontekst: organizuje pogrzeb bliskiej osoby, działa w stresie, chce ograniczyć liczbę rozmów.
- Cele: szybko zarezerwować termin, dostać jasny kosztorys, mieć potwierdzenie na e-mail.
- Bóle: niejasne ceny, brak informacji o statusie, trudność dodzwonienia się.
- Urządzenie: głównie telefon.

**Persona 2: Piotr (58)**
- Kontekst: mniej techniczny, woli proste formularze i jasne instrukcje.
- Cele: krok po kroku przejść proces bez „zgubienia się”, móc wrócić do poprzedniego kroku.
- Bóle: zbyt dużo opcji naraz, trudne słownictwo branżowe.
- Urządzenie: laptop/desktop, czasem telefon.

### Pracownik zakładu

**Persona 1: Marek (42) – konsultant**
- Kontekst: obsługuje wiele spraw jednocześnie, kluczowe są terminy i komplet informacji.
- Cele: szybko zobaczyć nowe rezerwacje, zmienić status, uniknąć konfliktów.
- Bóle: ręczne przepisywanie danych, niespójne informacje od klientów.

**Persona 2: Katarzyna (29) – koordynatorka logistyki**
- Kontekst: pilnuje transportu i zasobów (auta, pracownicy, dostępność).
- Cele: mieć czytelny widok „co i kiedy”, filtrować po dacie/statusie.
- Bóle: zmiany last-minute bez powiadomień, brak jednego miejsca z aktualnym stanem.

## Dodatek C: Kwestie otwarte (pytania do doprecyzowania)

- **Dostosowanie do wyznań religijnych:** czy system powinien posiadać predefiniowane zestawy usług dla różnych wyznań (np. katolickie, prawosławne, świeckie), czy pozostawić to w formie ogólnej konfiguracji administratora?
- **Weryfikacja tożsamości przy anulowaniu:** jakie mechanizmy (poza numerem rezerwacji i e-mailem) powinny zostać wdrożone, aby zapobiec złośliwemu anulowaniu rezerwacji przez osoby trzecie?
- **Integracja z systemami państwowymi:** czy w przyszłości (po MVP) system powinien umożliwiać przesyłanie skanów aktów zgonu bezpośrednio do odpowiednich urzędów, czy pozostaje jedynie przy organizacji ceremonii?
- **Polityka zaliczek:** choć płatności są poza MVP, należy rozważyć, czy rezerwacja online powinna automatycznie blokować termin bez wpłaty, czy system powinien wymuszać kontakt telefoniczny w celu potwierdzenia „powagi” zgłoszenia w ciągu X godzin.
- **Obsługa usług niestandardowych:** jak system powinien reagować na prośby wykraczające poza standardowy konfigurator (np. specyficzny transport zwłok z zagranicy)? Czy powinien istnieć przycisk „Zapytanie niestandardowe”?
