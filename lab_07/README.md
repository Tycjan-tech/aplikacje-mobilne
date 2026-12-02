# Lab 07 – Galeria i pogoda w Ionic / Capacitor

Aplikacja mobilna zbudowana w Ionic / Capacitor, pozwalająca robić zdjęcia, zapisywać je razem z aktualnymi współrzędnymi geograficznymi i temperaturą z API Open-Meteo oraz przeglądać w galerii.

## Uruchomienie aplikacji

1. Przejdź do folderu projektu:
   ```bash
   cd lab_07
2. Zainstaluj zależności:
   ```bash
   npm install
3. Uruchom serwer w przeglądarce:
   ```bash
   ionic serve
4. Zsynchronizuj i otwórz projekt na Androidzie:
   ```bash
   ionic cap sync
   ionic cap open android
5. Uwaga!! po utworzeniu katalogów androida należy przekleić plik AndroidManifest.XML znajdujący się w głównym folderze projektu, do folderu \lab_07\android\app\src\main. Do wrzucenia na GitHub musiałem wywalić cały folder android a w manifeście znajdowały się trzy przydatne zależności.

Zrzuty ekranu:
![Widok z przeglądarki](widokprzegladarka.png)
![Widok JSON odpowiedzi z zakładki Network](apimeteo.png)
![Widok z emulatora Android Studio](emulatorwidok.png)
