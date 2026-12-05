<!-- header:start -->
<h1 align="center">OpenDesktop</h1>

<p align="center">
  <a href="https://redzikowski.com/portfolio/opendesktop"><img src="docs/readme/icon.png" alt="OpenDesktop" width="128" height="128"></a>
</p>

<p align="center">
  <strong>Ekran główny, który układa się tak, jak chcesz: siatka, 12 przejść, 11 motywów szuflady i kategorie z AI.</strong><br>
  <em>A home screen arranged your way: custom grid, 12 transitions, 11 drawer styles and AI categories.</em>
</p>

<p align="center">
  <a href="https://redzikowski.com/portfolio/opendesktop"><img alt="download" src="https://img.shields.io/github/v/release/BlackSingularities/OpenDesktop?label=download&color=fe7d37&filter=v*"></a>
  <a href="https://buycoffee.to/adamredzikowski"><img alt="support buycoffee.to" src="https://img.shields.io/badge/support-buycoffee.to-ff5f5f"></a>
  <a href="https://paypal.me/AdamRedzikowski"><img alt="support PayPal" src="https://img.shields.io/badge/support-PayPal-0070ba"></a>
  <img alt="Android 8+" src="https://img.shields.io/badge/Android-8%2B-34A853">
</p>

<p align="center">
  <img src="docs/readme/screenshot-1.webp" alt="Pulpit z zegarem, wyszukiwarką i dokiem" width="260">
  <img src="docs/readme/screenshot-2.webp" alt="Szuflada aplikacji z kategoriami" width="260">
  <img src="docs/readme/screenshot-3.webp" alt="OpenDesktop – Kategorie (Android)" width="260">
</p>
<!-- header:end -->

Otwarty, rozbudowany launcher (ekran główny) na Androida, napisany w Kotlinie i Jetpack Compose.

## Pulpit

- **Siatka do ustawienia** — od 3 do 10 kolumn i od 3 do 12 wierszy; zmiana układu przenosi elementy, które się nie mieszczą, na kolejne ekrany.
- **Ikony, foldery i widżety** — przytrzymaj i przeciągnij; upuść aplikację na aplikację, a powstanie folder.
- **Plakietki powiadomień** — liczba oczekujących powiadomień w rogu ikony na pulpicie, w doku, w folderach i w szufladzie (wymaga dostępu do powiadomień; przełącznik w Ustawieniach → Wygląd → Ikony).
- **Nakładanie się** — elementy mogą na siebie zachodzić albo trzymać się wolnych komórek (przełącznik w ustawieniach).
- **Zmiana rozmiaru** — uchwyt w rogu zaznaczonego elementu w trybie edycji (dotyczy widżetów, folderów i ikon).
- **Wiele ekranów** — dodawanie, usuwanie, zmiana kolejności i wybór ekranu głównego. Przytrzymanie elementu przy krawędzi przenosi go na sąsiedni ekran albo tworzy nowy.
- **12 przejść między ekranami** — przesunięcie, sześcian, sześcian od środka, głębia, oddalenie, przenikanie, wachlarz, odwracana karta, stos kart, karuzela 3D, akordeon, fala.
- **Widżety systemowe i wbudowane** — zegar z datą i baterią, pasek wyszukiwania oraz ponad 30 własnych widżetów w grupach: zegary (też klapkowy i następny budzik), pogoda (wykres godzin do 7 dni i dni do 16, jakość powietrza i pyłki, opady co 15 minut, róża wiatrów), słońce i Księżyc, kalendarz i czas (tydzień, święta w Polsce z mostkami, wydarzenia z kalendarza), telefon (stan baterii, pamięci i RAM) oraz osobiste.
- **Pogoda** (Open-Meteo, bez klucza) — bieżąca, prognoza do 16 dni (kolumny, lista z paskami zakresu, wykres, kompakt), prognoza godzinowa do 48 h (wykres z opadami, kolumny, lista), pełny panel, kafelki szczegółów (wiatr z kierunkiem, wilgotność, ciśnienie, UV, opady, zachmurzenie, słońce) i łuk drogi słońca. Miasto albo współrzędne, jednostki °C/°F, km/h, m/s, mph, węzły, hPa/mmHg/inHg.
- **Dostosowanie widżetów** — stały podgląd i cztery karty: treść, wygląd (16 gotowych stylów, gradienty, obrys, cienie, kopiowanie wyglądu między widżetami), kolory (własny kolor HSV lub hex) i tekst (5 krojów, 6 grubości). Jednym przyciskiem „Zastosuj do wszystkich” wygląd trafia do wszystkich widżetów i nowych. Dla pogody: tło zależne od warunków, kolorowe temperatury, ikony akcent/kolorowe/emoji, wielkość ikon.
- **Dok** — od 3 do 7 miejsc; przeciąganie między dokiem a pulpitem. Dok trzyma się nad przyciskami nawigacji Androida, a przy nawigacji gestami schodzi nisko.
- **Skróty z innych aplikacji** — adres strony z Firefoksa albo Chrome („Dodaj do ekranu głównego”), rozmowa z komunikatora, ekran w aplikacji. Skrót ląduje na ekranie głównym z własną ikoną, można mu zmienić nazwę i przenieść go jak każdą ikonę.
- **Gesty** — przesunięcie w górę i w dół, podwójne dotknięcie, uszczypnięcie, rozsunięcie palców oraz dwa palce w górę i w dół. Do wyboru 14 akcji: szuflada, wyszukiwanie, powiadomienia, szybkie ustawienia, tryb edycji, ustawienia, ekran główny, następny i poprzedni ekran, latarka, aparat, asystent głosowy i zmiana tapety.
- **Strefy upuszczania** — usuń, informacje, odinstaluj.
- **Cofanie** — po usunięciu ikony, folderu, widżetu albo ekranu przez pięć sekund widać nad dokiem „Cofnij”; widżet wraca działający, bo z hosta znika dopiero po tym czasie.

## Szuflada aplikacji

11 motywów: siatka, lista, strony poziome, alfabet z szybkim przewijaniem, zakładki kategorii, kafelki, karuzela 3D, helisa 4D, kula 3D, koło do obsługi jedną ręką oraz bąbelki (plaster miodu z efektem soczewki).

- Sortowanie po nazwie, kategorii, częstości użycia lub dacie instalacji.
- Wyszukiwanie po nazwie, pakiecie i kategorii; Enter uruchamia pierwszy wynik; szukanie w sieci.
- Szybkie odpowiedzi nad wynikami: kalkulator („12*7+3”) i przeliczanie jednostek („10 km na mi”, „72 f to c”), kliknięcie kopiuje wynik do schowka.
- Kontakty z książki adresowej i ekrany ustawień systemowych pod wynikami aplikacji; kontakt otwiera wizytówkę, ustawienie – odpowiedni ekran Androida. O dostęp do kontaktów pytamy przy pierwszym wyszukiwaniu, a bez zgody sekcja jest po prostu pomijana.
- Oba źródła wyników można wyłączyć w Ustawieniach → Szuflada aplikacji („Szybkie odpowiedzi”, „Kontakty w wynikach”).
- Ukryte aplikacje odkrywa się odciskiem palca, twarzą albo blokadą ekranu; po wyjściu z launchera chowają się z powrotem (przełącznik „Ukryte za blokadą” w Ustawieniach → Szuflada aplikacji).
- Filtr kategorii, ukrywanie aplikacji, zmiana nazw, skróty aplikacji (gdy OpenDesktop jest domyślny).
- Kategorie: aplikacja może należeć do jednej albo wielu; tworzenie ręczne, automatyczne (bez AI) lub przez AI.

## AI (OpenRouter)

Wklej klucz z [openrouter.ai/keys](https://openrouter.ai/keys) i wybierz model z pełnej listy pobranej z API (wyszukiwanie, filtr darmowych modeli, ceny, długość kontekstu). AI potrafi:

- zbudować spersonalizowane kategorie z listy aplikacji według Twoich wskazówek,
- znaleźć aplikację po opisie („czym zapłacę za parking?”),
- zaproponować nazwę folderu.

Klucz zostaje na urządzeniu i nie trafia do kopii zapasowej.

## Aktualizacje

Każdy wypchnięty tag `vX.Y.Z` buduje podpisane APK i publikuje wydanie. Aplikacja sama sprawdza najnowszą wersję przez redzikowski.com, pobiera APK i przekazuje je do instalatora systemowego.

## Budowanie

```bash
gradle :app:assembleRelease
```

Wymagane: JDK 17, Android SDK 35, Gradle 8.11. Podpis wydań pochodzi z sekretów repozytorium `SIGNING_*`; lokalnie bez nich APK jest podpisane kluczem debug, a w CI wydanie bez sekretów się przerywa.

## Struktura projektu

```
app/src/main/java/com/opendesktop/launcher/
├── data/         dane i usługi: aplikacje, ustawienia, pogoda (wspólna pamięć z TimedCache), AI, aktualizacje
├── domain/       czysta logika bez Androida: siatka, święta, Księżyc, kalkulator, kategorie
├── ui/
│   ├── LauncherScreen.kt   ekran główny, gesty, nakładki
│   ├── EditChrome.kt       pasek i narzędzia trybu edycji, strefy upuszczania
│   ├── desktop/            siatka pulpitu i widżety
│   │   ├── Gadgets.kt              wspólne malowanie i wybór widżetu
│   │   ├── ClockGadgets.kt / InfoGadgets.kt / MoonGadgets.kt / MoreGadgets.kt
│   │   ├── WeatherCommon.kt        ładowanie pogody i pomocnicze
│   │   ├── WeatherForecastViews.kt wykresy, dni, godziny
│   │   ├── WeatherWidgets.kt       widżety pogody
│   │   └── GadgetStyleDialog.kt + Gadget*Options.kt   okno „Dostosuj”
│   ├── drawer/       szuflada aplikacji i jej motywy (w tym 3D)
│   ├── settings/     ustawienia
│   └── components/   wspólne elementy: ikony, menu, gesty, biometria
└── widget/       host widżetów systemowych
app/src/test/     testy jednostkowe logiki
docs/             strona projektu
artwork/          ikona i paleta
```

## Zasoby graficzne

Zdjęcie Księżyca (`app/src/main/res/drawable-nodpi/moon_photo.webp`) powstało z kadru
[FullMoon2010.jpg](https://commons.wikimedia.org/wiki/File:FullMoon2010.jpg) autorstwa Gregory’ego H. Revery,
na licencji [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/); tło zostało wycięte, a obraz przeskalowany.

---

**Projekt i wykonanie: [redzikowski.com](https://redzikowski.com)**

<a href="https://buycoffee.to/adamredzikowski" target="_blank"><img src="https://buycoffee.to/static/img/share/share-button-dark--pl.png" style="width: 351px; height: 92px" width="351" height="92" alt="Postaw kawę dla adamredzikowski na buycoffee.to"></a>
<a href="https://paypal.me/AdamRedzikowski" target="_blank"><img src="https://img.shields.io/badge/PayPal-Wesprzyj%20przez%20PayPal-0070ba?style=for-the-badge&logo=paypal&logoColor=white" height="46" alt="Wesprzyj przez PayPal"></a>

## Plakaty

<!-- posters:start -->
<p align="center">
  <img src="docs/posters/android.png" alt="OpenDesktop – Android" width="460">
</p>

<p align="center"><a href="https://redzikowski.com/portfolio/opendesktop">redzikowski.com/portfolio/opendesktop</a></p>
<!-- posters:end -->
