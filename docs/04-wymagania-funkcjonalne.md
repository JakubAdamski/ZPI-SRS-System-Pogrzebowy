# 4. Wymagania funkcjonalne

Wymagania funkcjonalne opisano w układzie zorientowanym na funkcjonalność. Dla każdej głównej funkcji zdefiniowano: tytuł, opis, historyjki użytkownika, cel biznesowy, warunki wstępne i końcowe oraz kryteria akceptacji w scenariuszach: głównym, alternatywnym i wyjątkowym.

---

## 4.1 Rezerwacja terminu online
**ID:** WF-REZ  
**Priorytet:** MUST

## 4.2 Konfiguracja usług i pakietów
**ID:** WF-USL  
**Priorytet:** MUST

## 4.3 Generowanie kosztorysu
**ID:** WF-KOSZT  
**Priorytet:** MUST

## 4.4 Automatyczne powiadomienia
**ID:** WF-PWIAD  
**Priorytet:** MUST

## 4.5 Logowanie i kontrola dostępu
**ID:** WF-AUTH  
**Priorytet:** MUST

## 4.6 Panel pracownika
**ID:** WF-PRAC  
**Priorytet:** SHOULD

## 4.7 Panel administratora
**ID:** WF-ADMIN  
**Priorytet:** COULD

## 4.8 Anulowanie rezerwacji przez klienta
**ID:** WF-ANUL  
**Priorytet:** SHOULD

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
