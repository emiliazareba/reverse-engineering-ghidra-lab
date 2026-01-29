# Reverse Engineering with Ghidra

Repozytorium zawiera dokumentację **inżynierii wstecznej plików wykonywalnych (PE)** przeprowadzonej z użyciem narzędzia **Ghidra**.

Projekt obejmuje:
- analizę własnego pliku `.exe`,
- przegląd struktury binarnej,
- dekompilację kodu,
- analizę grafów funkcji,
- rozwiązanie zestawu programów typu **crackme**.


## Cel projektu

Celem projektu było:
- zapoznanie się z narzędziem Ghidra,
- analiza struktury plików wykonywalnych Windows (PE),
- identyfikacja funkcji, stringów i punktów wejścia,
- zrozumienie logiki programów na poziomie asemblera i kodu C,
- praktyczne zastosowanie inżynierii wstecznej.


## Środowisko i narzędzia

- System operacyjny: Windows
- Narzędzie RE: **Ghidra 11.x**
- Java (OpenJDK)
- Analizowane pliki: `.exe` (PE, x86 / x64)
- Kompilator analizowanego kodu: MinGW / GCC


## Zakres prac

### Zadanie 1 – Analiza własnego programu
- instalacja i konfiguracja Ghidry,
- utworzenie projektu lokalnego (Non-Shared Project),
- import pliku `main.exe`,
- analiza sekcji PE (`.text`, `.data`, `.rdata`, `.bss`),
- analiza importów i eksportów,
- identyfikacja funkcji użytkownika (`main`, `bubbleSort`, `printArray`),
- analiza grafu funkcji (Function Graph),
- wyszukiwanie i interpretacja stringów.

### Zadanie 2 – Crackme (0x00–0x09)
- dekompilacja kodu,
- analiza warunków sprawdzania haseł,
- identyfikacja logiki matematycznej i warunkowej,
- analiza zmiennych środowiskowych,
- wyznaczenie poprawnych haseł dla każdego poziomu.


## Wnioski

- Ghidra skutecznie identyfikuje strukturę i funkcje plików PE.
- Dekompilator pozwala na szybkie zrozumienie logiki programu.
- Nawet proste mechanizmy ochrony (hasła, sumy, parzystość, zmienne środowiskowe)
  są łatwe do obejścia przy dostępie do kodu binarnego.
- Crackme pokazują, jak **nie należy** implementować zabezpieczeń w aplikacjach.


## Autorzy

- Emilia Zaręba  
- Katarzyna Zieleniewska


## Informacja

Projekt ma charakter **edukacyjny** i został wykonany wyłącznie na potrzeby nauki
inżynierii wstecznej. Analizowane pliki nie były wykorzystywane w środowisku produkcyjnym.
