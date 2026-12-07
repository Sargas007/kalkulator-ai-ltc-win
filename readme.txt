================================================================================
KALKULATOR AI LTC (WINDOWS) - WERSJA EKSPERYMENTALNA / EXPERIMENTAL BUILD
================================================================================

[PL] OPIS PROGRAMU I STATUS PROJEKTU
--------------------------------------------------------------------------------
Darmowa, skompilowana aplikacja dla systemu Windows (dystrybucja binarna bez
udostępniania kodu źródłowego), przeznaczona do testów obliczeniowych oraz
analizy złożonych wyrażeń matematycznych.

1. Wersja językowa:
   - Obecne wydanie: język POLSKI.
   - W przygotowaniu: pełna wersja DWUJĘZYCZNA (polski / angielski).

2. Charakter eksperymentalny (algorytmy AI):
   - Program wykorzystuje eksperymentalne algorytmy AI (m.in. predykcję tokenów
     oraz klasyfikację i wieloetapową weryfikację wyrażeń).
   - Aplikacja znajduje się w fazie rozwoju i poprawek — NIE GWARANTUJE
     w 100% prawidłowego wyniku dla każdego działania lub przypadku brzegowego.
   - Przed wykorzystaniem obliczeń w pracach naukowych, inżynierskich lub
     dydaktycznych wyniki należy niezależnie zweryfikować.

3. Uwagi techniczne i numeryczne (istotne dla matematyków i naukowców):
   - Obliczenia opierają się na arytmetyce zmiennoprzecinkowej (double) —
     przy bardzo dużych argumentach (np. w funkcjach trygonometrycznych typu
     cos(10^12)) lub ekstremalnych wykładnikach mogą występować standardowe
     ograniczenia precyzji i zaokrągleń IEEE 754.
   - Obsługiwana kolejność działań: nawiasy (), silnia !, potęgowanie ^
     (prawostronnie łączne), mnożenie i dzielenie */, dodawanie i odejmowanie +-,
     stałe matematyczne (pi, e) oraz podstawowe funkcje elementarne.

4. Uruchomienie w systemie Windows:
   - Ze względu na brak komercyjnego podpisu cyfrowego pliku .exe, filtr
     Windows SmartScreen lub oprogramowanie antywirusowe może wyświetlić
     ostrzeżenie przy pierwszym uruchomieniu.

--------------------------------------------------------------------------------

[EN] OVERVIEW & EXPERIMENTAL NOTICE (BILINGUAL VERSION IN PREPARATION)
--------------------------------------------------------------------------------
Free compiled experimental calculator for Windows (binary release only; source
code is not included), built for testing complex mathematical expressions.

1. Language:
   - Current release: POLISH.
   - Upcoming release: BILINGUAL (Polish / English).

2. Experimental AI Disclaimer:
   - This software uses experimental AI algorithms (token prediction,
     expression classification, and multi-pass verification).
   - It is under active development and DOES NOT GUARANTEE 100% accurate
     results across all expressions or edge cases. Always verify critical
     calculations independently.

3. Numerical & Technical Notes:
   - Standard floating-point precision (IEEE 754 double) applies; large
     arguments (e.g., trigonometric functions with huge exponents) are subject
     to standard floating-point range-reduction and rounding limits.
   - Precedence: () > ! > ^ (right-associative) > */ > +-

4. Windows Execution:
   - Because the binary is unsigned, Windows SmartScreen or antivirus tools
     may display a standard warning upon first launch.
================================================================================