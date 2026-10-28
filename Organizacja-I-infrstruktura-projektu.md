<p align="center"><strong>HUBA</strong> &middot; <em>FPGA-based probabilistic computer</em></p>

---

# Dokumentacja organizacyjna i projektowa

> Dokument opisujący główne założenia, skład zespołu, zasady komunikacji oraz wykorzystywane narzędzia w projekcie HUBA.

| Field  | Value       |
| ------ | ----------- |
| Status | Draft       |
| Date   | 2026-10-27  |
| Author | Zespół HUBA |

## Cel

Przedstawienie kompletnego przeglądu projektu probabilistycznego komputera hybrydowego, zdefiniowanie ról i umiejętności poszczególnych członków zespołu oraz standaryzacja procesów komunikacyjnych i narzędzi deweloperskich używanych podczas całego cyklu życia projektu.

## Szczegóły

### 1. Opis projektu i produktu

Projekt HUBA to hybrydowy komputer probabilistyczny. Wyzwaniem jest opracowanie rozwiązania umożliwiającego szybkie i energooszczędne rozwiązywanie złożonych problemów optymalizacyjnych klasy NP-trudnej, które są trudne do efektywnego przetwarzania przez komputery klasyczne, a ich rozwiązywanie z wykorzystaniem komputerów kwantowych wiąże się z koniecznością stosowania kosztownych systemów chłodzenia. Obszarem zastosowania produktu jest zaawansowana optymalizacja kombinatoryczna i obliczenia stochastyczne w temperaturze pokojowej. Rozwiązanie kierowane jest głównie na rynek logistyczny, finansów ilościowych oraz cyberbezpieczeństwa. Głównymi interesariuszami są promotor projektu inżynierskiego, wydział uczelni, a w perspektywie komercyjnej także inwestorzy technologiczni oraz firmy poszukujące tańszych alternatyw dla obliczeń kwantowych.

Docelowymi użytkownikami systemu są analitycy danych oraz inżynierowie algorytmiki. Ich główną potrzebą jest dostęp do wysokopoziomowego interfejsu, który pozwoli na definiowanie problemów biznesowych i wysyłanie ich do urządzenia bez znajomości niskopoziomowej architektury sprzętowej. Celem produktu jest zbudowanie od zera funkcjonującego prototypu, co obejmuje realizację czterech warstw: sprzętowej (zaprojektowanie PCB z fizycznym generatorem szumu), logiki programowalnej (implementacja matrycy p-bitów), systemowej (obsługa SoC ARM) oraz aplikacyjnej.

Głównymi ograniczeniami w projekcie są budżet, ograniczony czas realizacji, dostępne zasoby sprzętowe wybranego układu SoC FPGA oraz parametry fizyczne generowanego szumu. Wdrożony produkt będzie ściśle współpracował z systemami zewnętrznymi, w tym z komputerem użytkownika oraz ze środowiskami i bibliotekami zewnętrznymi. Przewidziany termin realizacji to 1 rok. Główne etapy projektu obejmują kolejno: projekt i produkcję analogowej płytki PCB, implementację i symulację matrycy w układzie FPGA, konfigurację systemu na rdzeniach ARM wraz ze sterownikami, opracowanie oprogramowania klienckiego, a na końcu walidację wyników, benchmarki i przygotowanie dokumentacji.

### 2. Interesariusze i użytkownicy 

| Rola / Grupa | Opis |
|----------|----------|
| **Zespól deweloperski** (Interesariusze) | Projektanci i twórcy komputera. Ich celem jest poprawność i wydajność komputera, oraz pomyślne wdrożenie projektu. |
| **mgr inż. Michał Kościowski** (Interesariusze) | Nadzorca wykonania projektu. Jego celem jest poprawne wykonanie projektu zgodnie z zasadami zaliczenia przedmiotu "projekt grupowy". |
| **Zespół deweloperski** (Użytkownicy) | Pierwsi użytkownicy i testerzy. Oczekują zbudowania stabilnego, sprawnie działającego produktu. |
| **Matematycy obliczeniowi** (Użytkownicy) | Specjaliści rozwiązujący problemy NP-trudne. Używają komputera do ich rozwiązywania. |
| **Wykładowcy PG** (Użytkownicy) | Osoby uczące przedmiotów związanych z zaawansowaną sztuczną inteligencją. Komputer służy im jako tani i prosty przykład dydaktyczny. |
| **Badacze SI / Studenci PG** (Użytkownicy) | Inżynierowie implementujący algorytmy probabilistyczne. Oczekują szybkiego komputera z możliwością generowania liczb prawdziwie losowych. Studenci informatyki i kierunków pokrewnych oczekują prostej architektury i niskiego progu wejścia. |

### 3. Zespół

- **Umiejętności wspólne:** programowanie w C, znajomość algorytmów i struktur danych, podstaw uczenia maszynowego oraz architektury komputerów; kontrola wersji w Git i praca z dokumentacją techniczną.
- **Wiktor Ludwichowski (Kierownik):** C++, asembler x86; programowanie niskopoziomowe; rozwijanie infrastruktury kompilatorów LLVM; modyfikowanie parserów asemblera i obsługi błędów składniowych; znajomość adresowania pamięci w architekturze x86; przygotowywanie testów regresyjnych.
- **Paweł Leczkowski:** C#, .NET, ASP.NET, Python i JavaScript; tworzenie aplikacji webowych; praca z bazami danych Microsoft SQL Server; znajomość Windows API (WinAPI); konteneryzacja aplikacji w Dockerze i znajomość praktyk DevOps; podstawy elektryki i elektroniki. Linux/UNIX.
- **Emilia Łukasiuk:** Python, JavaScript, MASM; PyTorch, NumPy, Pandas i Matplotlib; implementacja sieci GRU i PINN; modelowanie matematyczne, przygotowywanie danych i wizualizacja wyników; tworzenie aplikacji webowych; Linux/UNIX i skrypty Bash.
- **Alicja Macutkiewicz:** Python, PHP, SQL; tworzenie skryptów do automatyzacji i przetwarzania danych; komunikacja szeregowa przez UART i bibliotekę pySerial; znajomość interfejsów SPI i I2C; podstawy komunikacji TCP/IP; konfiguracja środowiska Linux i diagnostyka transmisji danych.
- **Weronika Marszalik:** C, Python i asembler x86; modelowanie i symulacja trajektorii lotu rakiet; przetwarzanie danych telemetrycznych z czujników IMU i barometrów; implementacja sieci GRU w PyTorch; łączenie modeli neuronowych z modelami fizycznymi i metodą numeryczną RK4; analiza błędów predykcji i wizualizacja wyników; HTML i CSS.

**![przedstawienie zespolu na platrofrmie Discord](https://github.com/AlnandoFeronso/HUBA/blob/main/wiki/photos/discord_act.png)**
### 4. Komunikacja w zespole i z interesariuszami

Podstawowym narzędziem komunikacji w zespole będzie Discord, wykorzystywany do bieżącej wymiany informacji, zgłaszania problemów oraz prowadzenia rozmów głosowych. Dokumentacja i materiały projektowe będą przechowywane we wspólnym repozytorium dostępnym dla wszystkich członków zespołu. Do planowania, przydzielania i monitorowania zadań będzie wykorzystywany system Github Projects.

Spotkania całego zespołu będą odbywać się raz w tygodniu na Discordzie, w stałym terminie uzgodnionym przez wszystkich członków. Podczas spotkań omawiane będą prace wykonane w poprzednim tygodniu, napotkane trudności i postęp względem harmonogramu. Następnie zespół ustala zadania na kolejny tydzień, osoby odpowiedzialne za ich realizację oraz terminy wykonania. Zadania będą zapisywane w GitHub Projects, a ich status będzie aktualizowany na bieżąco przez osoby odpowiedzialne. Najważniejsze ustalenia będą również zapisywane na kanale projektowym. W razie potrzeby organizowane będą dodatkowe konsultacje w mniejszych grupach.

Prace wymagające dostępu do fizycznej płytki, takie jak montaż, uruchamianie układu, integracja modułów i pomiary, będą realizowane podczas spotkań stacjonarnych w ProtoLabie 1 na Politechnice Gdańskiej. Ich terminy będą ustalane zależnie od etapu projektu oraz dostępności członków zespołu.

Komunikacja z opiekunem projektu, mgr. inż. Michałem Kościowskim, będzie prowadzona za pośrednictwem poczty uczelnianej oraz podczas konsultacji stacjonarnych lub zdalnych w uzgodnionych terminach. Konsultacje będą służyć przedstawianiu postępów, omawianiu problemów i weryfikacji zgodności projektu z wymaganiami przedmiotu. Istotne przeszkody mogące wpłynąć na termin realizacji będą zgłaszane na bieżąco.

Kontakt z pozostałymi interesariuszami i potencjalnymi użytkownikami będzie odbywać się podczas ustalania wymagań oraz prezentacji działającego prototypu. Rozmowy i korespondencja elektroniczna posłużą do zebrania uwag dotyczących obsługi komputera, dokumentacji i jego przydatności w zastosowaniach dydaktycznych oraz badawczych. Uzyskane opinie zostaną omówione przez zespół i uwzględnione przy planowaniu dalszych prac.

### 5. Narzędzia

W projekcie zostaną wykorzystane narzędzia wspierające komunikację w zespole, zarządzanie zadaniami, przechowywanie kodu i dokumentacji, a także projektowanie, programowanie i testowanie systemu. Dobór narzędzi ma na celu usprawnienie współpracy między członkami zespołu, zapewnienie przejrzystego podziału obowiązków oraz ułatwienie kontroli postępów prac.

1. **Komunikacja i współpraca:** Będą realizowane za pomocą Discorda (rozmowy tekstowe i głosowe, spotkania zdalne). Do kontaktu z opiekunem wykorzystywana będzie poczta elektroniczna w domenie uczelni.
2. **Organizacja i zarządzanie:** Prowadzone z wykorzystaniem platformy GitHub Projects do bieżącego śledzenia postępów, porządkowania zadań, kontroli terminów oraz przydzielania zadań.
3. [**Repozytorium kodu:**](https://github.com/AlnandoFeronso/HUBA) Oparte na platformie GitHub oraz systemie Git. Umożliwi przechowywanie kodu źródłowego i konfiguracji, tworzenie gałęzi roboczych i bezpieczne łączenie kodu. Za konfiguracje i utrzymanie repozytorium odpowiada kierownik projektu.
4. **Dokumentacja:** Tworzona w ramach wspólnego repozytorium projektu na GitHub.
5. **Projektowanie i środowiska IDE:** 
   - Projekt realizowany w języku Verilog.
   - Edycja kodu: Visual Studio Code.
   - Kompilacja i symulacja: Icarus Verilog.
   - Synteza projektu: AMD Vivado lub Intel Quartus Prime (zależnie od zastosowanego sprzętu).
6. **Testowanie:** Wykorzystany zostanie testbench napisany w Verilogu do automatycznego sprawdzania wyników symulacji.
### 6. Zrzuty Ekranu:
![Osoby dodane do repozytorium](https://github.com/AlnandoFeronso/HUBA/blob/main/wiki/photos/github_collaborators.png)
![Repozytorioum na platfromie github](https://github.com/AlnandoFeronso/HUBA/blob/main/wiki/photos/github_main_page.png)
---

<p align="center"><sub><strong>HUBA</strong> &middot; Licensed under the Apache License 2.0 &middot; see the <code>LICENSE</code> file in the repository root</sub></p>
