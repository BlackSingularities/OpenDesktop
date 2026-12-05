## 2.13.4

- Obok „Postaw kawę” jest teraz także link PayPal do wsparcia rozwoju.

## 2.13.3

- Widżety innych aplikacji (np. odtwarzacza OpenAMP) nie zamierają już po pewnym czasie: gdy system zerwie ich odświeżanie, pulpit sam je wznawia – zmiana utworu czy pauzy znów pojawia się na widżecie.

## 2.13.2

- Koniec czarnych teł pod ikonami: ikony z przezroczystym tłem (także ikona OpenDesktop) nie lądują już na czarnym kwadracie, również w kształcie systemowym.
- Tryb „Bez tła” zdejmuje też jednolite plansze wtopione w ikonę – w ikonach starego typu, ikonach z motywu producenta i bitmapach bez przezroczystości.
- Ikona OpenDesktop znów ma jasne tło, bo launchery systemowe rysują przezroczyste tło ikony adaptacyjnej jako czarne.

## 2.13.1

- Ikona aplikacji bez tła: na ekranie głównym widać sam kolorowy emblemat, spójnie z trybem „Bez tła” w OpenDesktop.

## 2.13.0

- Zgłaszanie błędów i sugestii: nowa pozycja „Zgłoś błąd lub sugestię” – opis trafia prosto do autora przez redzikowski.com, e-mail jest opcjonalny.
- Po nieoczekiwanym zamknięciu aplikacja przy następnym uruchomieniu proponuje wysłanie raportu o błędzie – tylko za zgodą użytkownika.

## 2.12.2

- Bez żadnych wzmianek o GitHubie w aplikacji: nowy adres serwera aktualizacji, komunikaty błędów bez nazw zewnętrznych serwerów.

## 2.12.1

- Komunikat o nowej wersji bez listy zmian, linków i informacji, skąd pobierana jest aktualizacja.

## 2.12.0 — Menu bez wchodzenia w edycję i porządki w bezpieczeństwie

- **Przytrzymanie ikony pokazuje samo menu.** Pulpit nie przechodzi już przy tym w tryb edycji (bez pomniejszania i siatki). Edycja włącza się dopiero, gdy palec przesunie ikonę albo z pozycji „Przenieś / zmień rozmiar”; przytrzymanie pustego miejsca nadal otwiera edycję. Dotyczy pulpitu i doku, a przy zablokowanym układzie kłódka pojawia się dopiero przy próbie przesunięcia.
- **Klucze API są zaszyfrowane** kluczem z Android Keystore (plik `secrets.bin`) zamiast leżeć jawnie w `config.json`. Klucze z poprzednich wersji przenoszą się same przy pierwszym uruchomieniu.
- **Kopia zapasowa Google i przenosiny na nowy telefon pomijają klucze API**; układ i ustawienia nadal się kopiują.
- **Aktualizacje są sprawdzane przed instalacją:** suma SHA-256 pobranego APK musi zgadzać się z opublikowaną przy wydaniu, a podpis – z podpisem zainstalowanej aplikacji. Obcy lub uszkodzony plik jest odrzucany od razu.
- **Połączenia bez szyfrowania (http://) tylko w sieci lokalnej.** Własny serwer AI w domu (Ollama, LM Studio pod adresem 192.168.x.x) wreszcie działa po http, a każdy adres http w internecie jest blokowany, zanim klucz wyjdzie z telefonu.
- **Ukryte aplikacje nie trafiają do dostawcy AI** przy kategoryzacji i wyszukiwaniu; w ustawieniach AI dopisana informacja, co jest wysyłane.
- Wydania w CI: bez sekretów podpisu build się przerywa (zamiast podpisać APK kluczem debug), akcje GitHuba przypięte do konkretnych commitów, a w opisie wydania publikowana jest suma SHA-256.

## 2.11.0 — Skróty z przeglądarki i dok nad przyciskami Androida

- **Skróty przypinane przez inne aplikacje** trafiają na pulpit: adres strony z Firefoksa czy Chrome („Dodaj do ekranu głównego”), rozmowa z komunikatora, ekran w aplikacji. Obsłużone obie drogi Androida — nowsze żądanie przypięcia i dawne rozgłoszenie `INSTALL_SHORTCUT` — więc przeglądarka w ogóle pokazuje teraz taką możliwość. Skrót dostaje swoją ikonę (bez przycinania maską kształtu ikon), nazwę można zmienić, a sam skrót przenieść, ułożyć w warstwach i usunąć jak każdą ikonę.
- **Przyciski nawigacji Androida nie zachodzą już na dok.** Przy trzech klawiszach dok zostaje nad całym ich paskiem; przy nawigacji gestami nadal schodzi nisko, bo kreska nie przeszkadza ikonom. Suwak „Położenie w pionie” działa jak dotąd, gdy ktoś chce dok celowo niżej.
- **Tapeta sięga pod pasek statusu i nawigacji** — system nie rysuje już nad przezroczystymi paskami własnego przyciemnienia, więc zamiast szarej listwy widać tapetę (o ile telefon ma tak ustawioną nawigację).

## 2.10.0 — Ukryte za blokadą, nowe gesty i szybsza pogoda

- Ukryte aplikacje w szufladzie odkrywa się odciskiem palca, twarzą albo blokadą ekranu. Po wyjściu z launchera znów są schowane. Można to wyłączyć w Ustawieniach → Szuflada aplikacji („Ukryte za blokadą”).
- 7 nowych akcji pod gesty: ekran główny, następny i poprzedni ekran, latarka, aparat, asystent głosowy i zmiana tapety.
- Widżety pogody korzystają ze wspólnej pamięci: kilka widżetów dla tego samego miejsca wysyła jedno zapytanie zamiast kilku, a seria stuknięć „Odśwież” nie zasypuje serwera (pamięć czyszczona najwyżej raz na 30 s).
- Szuflady 3D (karuzela, helisa, kula, koło, bąbelki) płynniej działają na słabszych telefonach: kształt ikony liczony jest raz, a nie dla każdej ikony w każdej klatce.
- Porządki w kodzie: duże pliki ekranu głównego, widżetów i okna „Dostosuj” podzielone na mniejsze; README z opisem struktury projektu.

## 2.9.0 — Widżety od nowa, ikony bez tła i powrót do ostatniego ekranu

- 10 nowych widżetów, a okno „Widżety” pogrupowane w kategorie (Zegary, Pogoda, Słońce i Księżyc, Kalendarz i czas, Telefon, Osobiste i zdrowie) z opisem każdego widżetu.
- „Wykres pogody”: godziny (do 7 dni) albo dni (do 16) na jednym wykresie – temperatura z odczuwalną albo minimum, słupki opadów (szansa lub suma mm), a pod spodem pasy z wiatrem, wilgotnością, zachmurzeniem, UV i ciśnieniem. Podpisy same się przerzedzają, najcieplej i najzimniej są podpisane zawsze, nowe doby oznaczone nazwą dnia.
- „Jakość powietrza”: europejski indeks (EAQI) jako wskaźnik, lista PM2.5, PM10, NO₂, O₃, SO₂, CO albo prognoza indeksu na 24 h; pyłki w sezonie.
- „Opady – najbliższe godziny”: co 15 minut na 6 godzin, z podsumowaniem „opady za 20 min” albo „przestanie ok. 14:30”.
- „Wiatr”: róża wiatrów ze strzałką, prędkością, porywami i opisem w skali Beauforta.
- „Zegar klapkowy”, „Następny budzik”, „Tydzień” (z numerem tygodnia i świętami), „Święta i dni wolne” (polskie święta liczone w telefonie, także ruchome, z mostkami i opcjonalnie zwyczajowymi), „Najbliższe wydarzenia” z kalendarza telefonu i „Stan telefonu” (bateria z temperaturą, pamięć, RAM, czas pracy).
- Prognoza godzinowa i pełny panel sięgają do 168 godzin (7 dni); nowe skróty zakresu i odstęp co 12 h.
- „Zastosuj do wszystkich” w karcie Styl: wygląd widżetu (kolory, tło, rogi, cienie, czcionka, ikony) trafia do wszystkich widżetów na każdym ekranie, a nowe widżety dostają go od razu; zmianę można cofnąć.
- Nowy kształt ikon „Bez tła”: na pulpicie, w doku i szufladzie sam symbol aplikacji na przezroczystym tle, bez maski i bez ucinania (Ustawienia → Ikony → Kształt ikon).
- „Po powrocie z aplikacji” zamiast przełącznika: Ekran główny, Ostatni ekran pulpitu albo Ostatnio widziany – wtedy wraca też otwarta szuflada albo folder, z którego uruchomiono aplikację. Działa po przycisku Home i po geście wstecz.
- Poprawione przywieszanie przy zmianie rozmiaru: druga i kolejne zmiany tego samego widżetu nie gubią już ramki, odrzucony rozmiar nie zostaje na ekranie, a widżet zmienia rozmiar na żywo w trakcie przeciągania uchwytu.
- Płynniejsze przeciąganie: pulpit nie przebudowuje wszystkich ekranów i widżetów przy każdym ruchu palca.

## 2.8.0 — Powrót na ostatni ekran

- Nowy przełącznik „Powrót na ostatni ekran” (Ustawienia → Pulpit → Ekrany): po wyjściu z aplikacji uruchomionej z bocznego ekranu launcher wraca na ten ekran, a nie na ekran główny. Ponowne wciśnięcie Home na widocznym pulpicie nadal przenosi na ekran główny.

## 2.7.0 — Odstęp pod godziną i kroki bez Health Connect

- Nowy suwak „Odstęp pod godziną” (−24…24 dp) w karcie Tekst: zmienia odległość między dużą godziną a datą, dniem tygodnia albo podpisem; działa w widżetach Zegar cyfrowy, Zegar z pogodą, Zegar ze słońcem i Księżycem, Odliczanie i Data.
- Widżet „Kroki i kalorie” ma wybór źródła: Automatycznie, Health Connect albo czujnik telefonu. Czujnik liczy kroki sam, bez Health Connect i bez aplikacji producenta — działa m.in. na telefonach Huawei, gdzie „Zdrowie Huawei” nie zapisuje kroków do Health Connect.
- Tryb automatyczny bierze dane z Health Connect, a gdy ich tam nie ma, przełącza się na czujnik telefonu. W trybie czujnika kalorie i dystans są szacowane z liczby kroków (oznaczone „≈”), a historia tygodnia zbiera się od dnia włączenia.

## 2.6.0 — Osobna wielkość godziny i Księżyc ze zdjęcia

- Nowy suwak „Wielkość godziny” w karcie Tekst: powiększa samą godzinę (a w odliczaniu, dacie i Księżycu – główną wartość), niezależnie od wielkości reszty tekstu; działa w widżetach Zegar cyfrowy, Zegar z pogodą, Zegar ze słońcem i Księżycem, Zegar światowy, Odliczanie, Data, Faza Księżyca i Księżyc.
- Nowy przełącznik „Księżyc ze zdjęcia” w widżetach Faza Księżyca, Księżyc i Zegar ze słońcem i Księżycem: zamiast rysowanej tarczy prawdziwe zdjęcie Księżyca z wyciętym tłem; część nieoświetlona przykryta ciemną zasłoną o kryciu 95%.

## 2.5.0 — Księżyc, zegar ze słońcem i Księżycem, kroki i kalorie

- Nowy okrągły widżet „Księżyc”: sama tarcza z dzisiejszą fazą, kolor naturalny, akcentowy albo tekstu, opcjonalnie procent oświetlenia.
- Nowy „Zegar ze słońcem i Księżycem”: godzina, dzień tygodnia i data; po lewej pogoda teraz, po prawej Księżyc; nad nimi godzina wschodu, pod nimi zachodu (słońce z prognozy, Księżyc liczony w telefonie dla miejsca pogody).
- Nowy widżet „Kroki i kalorie” z Health Connect (Google Fit, Samsung Health, opaski): kroki, kalorie aktywne, dystans i cel dzienny; układy pierścień, pasek i tydzień z wykresem; połączenie i uprawnienia jednym przyciskiem w widżecie.

## 2.4.1 — Aktualizacje tylko przez redzikowski.com

- Aplikacja sprawdza i pobiera aktualizacje wyłącznie przez redzikowski.com; usunięto wybór repozytorium i wszystkie odwołania do GitHuba.
- „Historia wydań” prowadzi do strony OpenDesktop na redzikowski.com.

## 2.4.0 — Cienie w widżetach

- Nowa sekcja „Cienie” w karcie Styl okna „Dostosuj”: cień pod kartą, cień całej treści (tekst, ikony, wykresy, wskazówki zegara) z regulacją siły, rozmycia i przesunięcia, wybór koloru cienia (także biała poświata) i gotowe zestawy: Brak, Delikatne, Miękkie, Wyraźne, Uniesione.
- Cień treści działa na Androidzie 12 i nowszym; na starszych zostaje klasyczny cień tekstu.

## 2.3.0 — Nowe okno „Dostosuj”, własna lokalizacja i bogatsza prognoza godzinowa

## 2.3.1

- Dopasowane kolorystycznie tła ikon aplikacji i spójne zasoby graficzne.
- Nowa ikona aplikacji, warianty systemowe i odświeżona grafika na stronie projektu.
- Znak OpenDesktop składa się z czterech kolorowych kafelków, bez ekranu i podstawki.

- Okno „Dostosuj” od nowa, na pełnym ekranie: pasek z zapisem i przywracaniem domyślnych, duży podgląd na jasnym, mieszanym lub ciemnym tle, karty z ikonami (Miejsce, Treść, Styl, Kolory, Tekst), ustawienia w sekcjach, przełączniki segmentowe zamiast przewijanych chipów, gotowe style jako miniatury, suwaki zmieniające podgląd na żywo.
- Pogoda dla bieżącego położenia telefonu („Moja lokalizacja”, zgrubna lokalizacja) albo wybranego miejsca z wyszukiwarki z podpowiedziami (zapisuje współrzędne).
- Mały przycisk odświeżania w rogu widżetów pogody (można ukryć) i „Odśwież teraz” w oknie.
- Prognoza godzinowa: odczuwalna, opady w mm, wiatr z kierunkiem i porywami, wilgotność, UV, zachmurzenie, ciśnienie; podsumowanie (kiedy zacznie/przestanie padać, najcieplej i najzimniej); nazwa dnia o północy.

## 2.2.0 — Rozbudowane widżety i pogoda wielodniowa

- Nowe widżety: prognoza godzinowa (wykres, kolumny, lista), pogoda – pełny panel, szczegóły pogody, słońce (łuk, wschód/zachód, długość dnia), faza Księżyca, rok w kropkach.
- Prognoza dzienna do 16 dni w czterech układach: kolumny, lista z paskami zakresu temperatur, wykres max/min, kompaktowy; nazwy dni, start od jutra, wyróżnienie dziś, opis warunków, opady, suma opadów, wiatr, UV.
- Pogoda teraz w trzech układach i z wybieranymi wartościami (odczuwalna, wiatr z kierunkiem, wilgotność, ciśnienie, UV, opady, zachmurzenie, słońce).
- Jednostki: °C/°F, km/h, m/s, mph, węzły, hPa/mmHg/inHg; miasto albo współrzędne, szybki wybór miast.
- Okno „Dostosuj” z kartami Treść / Wygląd / Kolory / Tekst i stałym podglądem: gradienty tła, grubość i kolor obrysu, 7 nowych gotowych stylów, kopiuj/wklej wygląd, własny kolor (HSV, hex), kroje pisma.
- Wygląd pogody: tło zależne od warunków i pory dnia, kolorowe temperatury, ikony kolorowe lub emoji, wielkość ikon, dziesiąte części stopnia, godzina aktualizacji, linie podziału.
- Jedno zapytanie do Open-Meteo na miasto (16 dni + 48 h), rozbiór poza wątkiem głównym; testy parsera, jednostek i fazy Księżyca.

## 2.1.1

- Nowa strona aplikacji z opisem funkcji.
- Jednolita informacja o autorze (Adam Rędzikowski · redzikowski.com) i przycisk „Postaw kawę”.
- Usunięte odnośniki do repozytorium z interfejsu.

## next CI release — Wyszukiwarka szuflady: kontakty, ustawienia i szybkie odpowiedzi

- Nad wynikami aplikacji kalkulator i przeliczanie jednostek (`QuickAnswers`); kliknięcie kopiuje wynik do schowka.
- Pod wynikami aplikacji kontakty z książki adresowej i ekrany ustawień systemowych (`UniversalSearch`), wyszukiwane poza wątkiem głównym.
- O `READ_CONTACTS` pytamy dopiero przy pierwszym wyszukiwaniu; bez zgody sekcja kontaktów jest pomijana, a wyszukiwanie aplikacji działa dalej.
- Nowe przełączniki w Ustawieniach → Szuflada aplikacji: „Kontakty w wynikach” i „Szybkie odpowiedzi” (domyślnie włączone).

## next CI release — Cofanie usunięcia

- Pigułka „Usunięto… · Cofnij” nad dokiem przez 5 sekund po usunięciu ikony, folderu, widżetu albo całego ekranu.
- Widżet systemowy znika z hosta dopiero po upływie tego czasu, więc cofnięcie przywraca go działającego, z tym samym identyfikatorem.
- Cofnięcie usunięcia ekranu przywraca też numer ekranu głównego.

## next CI release — Plakietki powiadomień

- Liczba oczekujących powiadomień w rogu ikony: pulpit, dok, foldery i wszystkie układy szuflady.
- Przełącznik „Plakietki powiadomień” w Ustawieniach → Wygląd → Ikony, z prośbą o systemowy dostęp do powiadomień.

## next CI release — Transparent application icon

- Use the transparent application mark in launcher, splash and existing branding surfaces.
- Preserve alpha in legacy and adaptive Android icons; refresh themed icon resources.

