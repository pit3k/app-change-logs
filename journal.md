# Nowości w aplikacjach

Dziennik ostatnich trzech miesięcy. Najnowszy dzień jest na górze.
Poranna wiadomość ma tylko najważniejsze zmiany. Tutaj jest pełniejsza lista, ze źródłami i obrazkami.

Oznaczenia: potwierdzone (oficjalne notatki albo funkcja widoczna w aplikacji), zgłoszone (relacja z linkiem), z kodu (wniosek z porównania wersji).

## 2026-12-05

### OpenBot

OpenBot **0.84.0**, część: serwer i klient na komputer, w tym Windows. Changelog z 4.12.2026 podaje ten numer jako najnowszy. Następny numer na tej stronie to 0.83.0, więc między nimi nic nie doszło. Wydanie v0.84.0 na GitHubie jest z 4.12.2026, 18:09 czasu warszawskiego, i nie jest przedpremierowe. Strona pobierania w polu softwareVersion podaje 0.84.0. Instalator Windows 64-bit to OpenBot-0.84.0-x64.exe, 253 059 792 bajtów. Serwer podaje datę zmiany tego pliku 4.12.2026, 18:09 czasu warszawskiego. Instalatora nie pobierałem. Suma SHA-256 z pliku SHA256SUMS-windows.txt tego wydania to 1091865a36f7f938d1e2a48d55f36521fc77ce4f42682b979aaf4df05103fbb0. Sumy sam nie liczyłem. potwierdzone

Changelog telefonu, sprawdzony 5.12.2026, nadal kończy się na 1.4.16 z 3.12. Znacznik Androida ma stan review i dopisek „In review”. Skrypt strony pobierania podaje dla Androida numer 1.4.15, a dla iOS 1.4.16. Tagu android-v1.4.16 na GitHubie nie ma. Sklepu Google Play nie otwierałem. Nowego wpisu o 1.4.16 nie powtarzam. potwierdzone

Po tej aktualizacji każdy podłączony serwer trzeba podnieść do tej wersji, żeby działały na nim nowe ustawienia powiadomień. Starszy serwer zostawia ustawienia, które miał wcześniej. potwierdzone

Settings > Notifications ma nowy układ w aplikacji na komputerze i w kliencie web. Przełącznik na każdy rodzaj, czyli pytania, zatwierdzenia, prośby o logowanie, przekazanie przeglądarki, odpowiedzi zadań, niepowodzenia, wyniki rutyn, wiadomości kanałów i odpowiedzi w wątkach, ustawia, o czym słyszysz na wszystkich serwerach. W „Exceptions” serwer, agent albo kanał może mieć własne rodzaje, własne urządzenia (komputer, telefon) i wyciszenie na czas. Edit otwiera ustawienia wyjątku w panelu bocznym. Wyciszenie nie zatrzymuje pytań i zatwierdzeń. Wybory są te same na wszystkich urządzeniach. „Between devices” ustawia, jak długo komputer ma być bezczynny, zanim telefon dostanie powiadomienia, od 30 sekund do 10 minut. Da się to wyłączyć, i wtedy telefon dostaje powiadomienia także wtedy, gdy używasz komputera. Po zapisaniu tych ustawień odpowiedź w wątku bocznym pokazuje powiadomienie na komputerze, gdy włączone jest „Thread replies”. Wcześniej te odpowiedzi szły tylko na telefon. potwierdzone

W Settings > Updates da się włączyć Early access. OpenBot bierze wtedy każde wydanie w trakcie wdrażania, zanim dostanie je większość komputerów. Obok widać napis „May be unstable”. Wstrzymane wdrażanie i tak zatrzymuje pobieranie. Early access dla podłączonego serwera włącza się w Server Settings > Updates, na komputerze i w kliencie web. Serwer musi mieć tę wersję. potwierdzone

W polu wiadomości na komputerze i w webie Tab wcina punkt listy wypunktowanej albo numerowanej, a Shift+Tab wysuwa go z powrotem. Zaznaczenie kilku punktów przesuwa je razem. Na innych liniach Tab działa jak wcześniej. potwierdzone

W poczcie jest okno Rules. Otwiera się z Rules pod New email. Pokazuje wszystkie reguły, da się ich szukać, zmienić folder reguły albo ją usunąć. Reguła może przenieść całą pocztę z domeny, na przykład `@example.com`, do folderu. Reguła domeny obejmuje też poddomeny, a reguła dokładnego adresu wygrywa z regułą domeny. Na podłączonym serwerze serwer musi mieć tę wersję, żeby użyć reguł domeny. Podpis może być kartą. W oknie podpisu wybierasz „Card” i dokładasz logo, imię i nazwisko, stanowisko, linie szczegółów, na przykład numer telefonu, linki, na przykład „Schedule a meeting”, i kolor akcentu. List pokazuje kartę pod tekstem, a program pocztowy, który pokazuje tylko tekst, dostaje te same dane jako tekst. Na podłączonym serwerze serwer musi mieć tę wersję. Pole pisania pokazuje podgląd karty albo szablonu pod tekstem. „Hide preview” i „Show preview” w menu szablonu chowają albo pokazują podgląd. Awatar listu na liście pokazuje, ile wiadomości ma jego wątek. potwierdzone

Serwer wysyła aplikacji telefonu jedną listę tego, co na ciebie czeka, ze wszystkich agentów: pytania, zatwierdzenia, kroki przeglądarki, nieudane wątki i nowe odpowiedzi w wątkach. Aplikacja iPhone i Android może pokazać każdą pozycję ze skrótem i obrazkami. Lista obejmuje tylko agentów, których możesz otworzyć. Nowego numeru aplikacji Androida przy tym nie ma. To jest część serwera. potwierdzone

Na pasku stron jest strona Dashboard. Agenci kładą na niej wykresy, liczby i notatki, gdy o to poprosisz. Karty da się przesuwać i zmieniać rozmiar, także z menu karty, usuwać albo prosić agenta o aktualizację. Dashboard otwiera się też we własnym oknie. Strona jest na pasku, gdy ma kartę albo gdy ją przypniesz. Wcześniej jest w menu „More” paska. Na podłączonym serwerze serwer musi mieć tę wersję. Agent może sam utrzymywać kartę, na przykład zużycie procesora albo wartość z API. OpenBot powtarza polecenie agenta w odstępie, który agent ustawi, bez tury modelu i bez kosztu. Karta odświeżana sama ma znacznik, a znacznik się zmienia, gdy ostatnie odświeżenie się nie udało. Najechanie na wskaźnik pokazuje część, która zostaje. potwierdzone

Changelog ma 8 ulepszeń. Agenci rysują wykresy pewniej i krócej: blok wykresu zamiast rysunku z tekstu i bez powtarzania wartości w tabeli. Długi wątek otwiera się przy najnowszej wiadomości, a starsze zwijają się w linię „N earlier messages”. Gdy pole pisania poczty jest wąskie, najpierw zwijają się nazwy szablonu i podpisu, potem „Discard” staje się ikoną, więc przyciski zostają w jednej linii. Pole nie pokazuje już „Saving…” ani „Draft saved”. Nadal mówi, gdy szkicu nie da się zapisać. Licznik nieprzeczytanych agenta na pasku liczy też nowe odpowiedzi w jego wątkach. Wcześniej była kropka bez liczby. Serwer wysyła do aplikacji telefonu mały rozmyty podgląd, thumbhash, każdego obrazka JPEG i PNG razem z wiadomością. Telefon pokazuje go, gdy obrazek się pobiera. Serwer musi mieć tę wersję. Strona openbot.run ma stronę GitHub Copilot w Providers i poradnik rozmowy z agentami z WhatsApp. Poradnik „AI Agent Workflow: From Task to Finished Result” otwiera „AI Agent Workflows: 12 Repeatable Processes for Small Teams”. potwierdzone

Changelog ma 45 poprawek. Z tych, które widać: na Windowsie plik dołączony zaraz po pobraniu nie kończy się już raz czerwonym błędem. OpenBot czeka kilka sekund i dodaje plik. Wcześniej skan antywirusa mógł trzymać plik i trzeba było wybrać ponowienie. Czat z wieloma blokami kodu, tabelami albo wzorami otwiera się dużo szybciej. Wcześniej okno mogło stać od 20 do 50 sekund. Pole wiadomości trzyma kursor, gdy agent otwiera strony w przeglądarce. Wcześniej każda wczytana strona na chwilę zabierała fokus i litery nie wpadały do pola. Aplikacja nie zawiesza się przy wysłaniu wiadomości w długim czacie grupowym ani gdy agent tam zaczyna albo kończy pracę. Na Linuksie Dynamic Island nie zostaje czarną ramką po wybudzeniu komputera. Po starcie OpenBot nie staje już za oknem „A JavaScript error occurred in the main process”, na przykład gdy dysk jest pełny. Zapisuje błąd w dzienniku i pracuje dalej. Wcześniej telefon i inne urządzenia traciły komputer, dopóki ktoś nie kliknął OK. Control computer pokazuje ekran, gdy komputer jest w sieci, która blokuje UDP, na przykład w biurze, szkole albo hotelu. Obraz idzie przez przekaźnik po TCP albo TLS na porcie 443. Wcześniej telefon pokazywał ciemny ekran. Komputer albo podłączony serwer musi mieć tę wersję. Agent wypełnia zapisany kod uwierzytelniania z Vault na stronach, gdzie pole kodu nazywa się „twofa”, na przykład Redmine. Serwer musi mieć tę wersję. W ustawieniach Skills umiejętność z lokalnymi zmianami pokazuje, gdy jest nowsza wersja, i ma przycisk „Update”. Wcześniej aktualizacja była pod „Repair” w menu „⋯”. Pisanie w polu poczty znowu jest szybkie przy wielu folderach. Wcześniej każdy zapis szkicu zatrzymywał aplikację do 1,5 sekundy. Podgląd karty i szablonu odświeża się w trakcie pisania, bez opóźnienia. Wątek przeczytany na jednym urządzeniu jest przeczytany na pozostałych i w kliencie web. Agent może wysłać pliki osobie w wiadomości bezpośredniej na Slacku. Wcześniej dochodził tylko tekst, a gdy plik nie dojdzie, agent dostaje powód. Zużycie pokazuje koszt Claude Fable 5.2. Wcześniej było około 0 USD. Wcześniejsze zużycie Fable 5.2 też dostaje koszt. Wiadomość wysłana do Meta AI albo do innego czatu agenta AI w WhatsApp nie trafia już do twojego agenta jako „Message yourself” i agent na nią nie odpowiada. Komputer albo serwer, który prowadzi WhatsApp, musi mieć tę wersję. Rozszerzenie przeglądarki nie zmienia już pobrań innych rozszerzeń, poza 30 sekundami po użyciu strony przez agenta. Wykres bez linii nagłówka nie gubi już pierwszego wiersza na osi czasu, w kalendarzu, w przepływie, na świecach i na wykresie punktowym. Blok z nazwą typu wykresu, na przykład gauge, rysuje się. Wskaźnik pokazuje etykietę, na przykład „CPU”, a jednostka „percent” jest „%”. Legenda wykresu kołowego nie pokazuje już tego samego procentu dwa razy. Całe kwoty w walucie nie mają „.00”. Reszty poprawek nie przepisuję. potwierdzone

Źródła: [changelog OpenBot 0.84.0](https://openbot.run/changelog#v0-84-0),
[wydanie v0.84.0](https://github.com/nightly-labs/openbot/releases/tag/v0.84.0),
[instalator Windows](https://github.com/nightly-labs/openbot/releases/download/v0.84.0/OpenBot-0.84.0-x64.exe),
[suma pliku](https://github.com/nightly-labs/openbot/releases/download/v0.84.0/SHA256SUMS-windows.txt),
[pobieranie](https://openbot.run/download),
[changelog Androida](https://openbot.run/changelog?platform=mobile),
[pobieranie Androida](https://openbot.run/download/android)

### Grok Bot

Grok Bot **1.8.0**, część: klient Windows i macOS. Pliki leżą na serwerze pobierania, ale kanał stabilny dla Windows (x64) i dla Maca z Apple silicon nadal podaje **1.7.0**. To samo zwracają kanały latest, insider, beta, prerelease, nightly i preview. Pytanie z numeru 1.7.0 nie zwraca pliku 1.8.0. Pytanie z numeru 1.8.0 nie zwraca nowszego pliku. Oficjalny changelog, sprawdzony 5.12.2026, kończy się na 1.7.0 z 3.12.2026. ExeAtlas, odświeżony 5.12.2026, nadal podaje 1.7.0. OpenNavo, sprawdzone 5.12.2026, wymienia 1.7.0 z datą 3.12.2026. Formuła Homebrew też jest przy 1.7.0. potwierdzone

Instalator Windows 64-bit to Grok_Bot_1.8.0_Setup.exe, 129 735 112 bajtów. Serwer podaje datę zmiany 4.12.2026, 23:15 czasu warszawskiego. Suma SHA-256 policzona 5.12.2026 z tego pliku to 9b4bb4b5ea93816eab23c8b970ac2dafc43aca928c352feed7e781bc4870e994. W nagłówku pliku i w package.json w środku jest numer 1.8.0. ExeAtlas nie publikuje sumy 1.8.0. Paczka zip na Maca ma 146 876 624 bajtów, a obraz dmg 163 296 001 bajtów. Oba serwer datuje na 4.12.2026, 23:14 czasu warszawskiego. Obrazu dmg nie rozpakowywałem. Numer na laptopie nie był sprawdzany. potwierdzone

Porównanie instalatora Windows z 1.7.0. W rejestrze flag doszło 27, wszystkie domyślnie wyłączone, ubyło 28, a żadna wspólna nie zmieniła wartości domyślnej. Z nowych nazw tej aplikacji są `grok_bot_bot_owned_routines`, `grok_bot_desktop_plan_standing_notices`, `grok_bot_desktop_remove_offline_phones`, `grok_bot_library_orders_ui`, `grok_bot_library_personal_bot_files_kill_switch`, `grok_bot_mcp_desktop_stdio`, `grok_bot_routine_mentions`, `sand_desktop_spotlight_mount`, `sand_egress_tunnel_reconnect_replay`, `sand_message_more_copy_highlight_kill_switch`, `sand_mobile_android_messages`, `sand_roster_v2`, `sand_settings_v2`, `sand_tasks_page` i `sand_transcript_paint_repaint_kill_switch`. Spośród skreślonych nazw tej aplikacji zniknęły `grok_bot_link_items`, `grok_bot_mention_accessible_team_bots`, `grok_bot_untrusted_team_memory`, `sand_box_clear_antibot_cookies_on_exit_change` i `sand_desktop_mount`. Nowego pliku .cjs nie ma. Zniknął `preload-desktop-mount-capture-overlay.cjs` i strona nakładki przechwytywania pulpitu. z kodu

W angielskich napisach interfejsu jest jedna podmiana. Zdanie, że na rozmowie ze swojego numeru Bot tylko mówi i nie czyta wiadomości ani nie robi zadań, zastępuje zdanie, że gdy poprosisz o sprawdzenie czegoś albo o zadanie, Bot podaje krótki kod do odesłania w czacie, i że kod wysyłasz tylko wtedy, gdy to ty dzwonisz. z kodu

4.12, 23:46 czasu warszawskiego, blankspeaker pokazuje kartę 60 zmian z 1.7.0 na 1.8.0. Obrazki obejmują pierwsze 44. Pisze, że to analiza stron trzecich i że może nie być dostępne. Stopka karty ma datę 4.12. Znacznik „Not rolled out yet” mają: zapisane konta, zmiana zespołu i zdjęcie profilu, połączenie drugiego obszaru roboczego, reset i aktualizacje komputera w chmurze, filtry biblioteki dla rezerwacji, lotów i zamówień, motyw akcentu oraz powiadomienia o nieudanej płatności i końcu planu. Reszta pokazanych kart ma znacznik „New”. Zdanie o kodzie odblokowania rozmowy jest w angielskich napisach tego instalatora, jak wyżej. Tytułów pozostałych kart jako nowych napisów w katalogu angielskim nie znalazłem. Kanał aktualizacji nadal podaje 1.7.0. W tekście wpisu są też zmiany 45–60, bez obrazka: zgoda przed czynnością, widżet, zgoda na nieproszone spotkanie, prośba o inną opcję, czasy resetu zużycia i premii, notatki głosowe, zapis selfie, dopisanie do pamięci, personalizacja, ukryte czaty, import pamięci, informacja o blokadzie sieci, rozmowa w trakcie ponownego łączenia komputera zespołu, uruchomienie na tym komputerze, strefa czasowa i utworzenie bota zespołu. zgłoszone

![Karta Grok Bot 1.8.0, 1/4: konektory na tym komputerze albo w chmurze, Slack, Teams, Okta, zaufane urzędy certyfikacji i dostęp do nagrywania ekranu. Podpis @blankspeaker.](assets/grok-bot/35-2026-12-05-180-1.jpg)

![Karta Grok Bot 1.8.0, 2/4: publikowanie umiejętności i aplikacji, zawsze dozwolone aplikacje, opłaty rezerwacji i blokada karty. Podpis @blankspeaker.](assets/grok-bot/36-2026-12-05-180-2.jpg)

![Karta Grok Bot 1.8.0, 3/4: kategorie mapy, SMS z Androida, QuickBooks, udostępnienie bota zespołowi i link źródła. Podpis @blankspeaker.](assets/grok-bot/37-2026-12-05-180-3.jpg)

![Karta Grok Bot 1.8.0, 4/4: kod odblokowania rozmowy, kasa w czacie, Tailscale i reguły czynności automatycznych. Podpis @blankspeaker.](assets/grok-bot/38-2026-12-05-180-4.jpg)

Android **1.29.0**, część: telefon, pakiet `ai.x.grok.bot`. W Google Play, sprawdzonym 5.12.2026, numer w danych strony nadal jest 1.29.0. Data przy wpisie to 4.12.2026, 05:34 czasu warszawskiego. Wczorajszy wpis miał 1.12.2026, 01:40. „Co nowego” to nadal tylko poprawki. Lista APKMirror nadal zaczyna się od 1.29.0 wgranego 3.12.2026 o 19:51 czasu warszawskiego. Nowszego numeru na tej liście nie ma. APK nie rozbierałem. potwierdzone

Źródła: [changelog](https://grok.com/product/bot/changelog),
[instalator Windows 1.8.0](https://downloads.cursor.com/grokbot/stable/win32-x64/1.8.0/Grok_Bot_1.8.0_Setup.exe),
[kanał Windows](https://api2.cursor.sh/updates/api/update/win32-x64/sand/0.0.0/stable),
[zip macOS](https://downloads.cursor.com/grokbot/stable/darwin-arm64/1.8.0/Grok_Bot_1.8.0.zip),
[dmg macOS](https://downloads.cursor.com/sand/stable/darwin-arm64/1.8.0/Grok_Bot_1.8.0.dmg),
[kanał macOS](https://api2.cursor.sh/updates/api/update/darwin-arm64/sand/0.0.0/stable),
[ExeAtlas](https://exeatlas.com/en/download/grok-bot/),
[OpenNavo](https://opennavo.com/apps/grok-bot/versions),
[Homebrew](https://github.com/Homebrew/homebrew-cask/blob/master/Casks/g/grok-bot.rb),
[Google Play](https://play.google.com/store/apps/details?id=ai.x.grok.bot),
[APKMirror](https://www.apkmirror.com/apk/spacex-super-intelligence/grok-bot/),
[karta 1.8.0](https://x.com/blankspeaker/status/2128984190943433055)

### Tailscale

Tailscale **1.106.4**, część: klient Windows. To najnowsze stabilne wydanie. Changelog jest z 3.12.2026. Kanał stabilny podaje 1.106.4 jako najnowszy. Wydanie v1.106.4 na GitHubie jest z 4.12.2026, 05:58 UTC, czyli 4.12.2026, 06:58 czasu warszawskiego, i nie jest oznaczone jako przedpremierowe. Instalator Windowsa to tailscale-setup-1.106.4.exe, 1 106 336 bajtów. Serwer podaje datę zmiany 4.12.2026, 06:37 czasu warszawskiego. Suma SHA-256 z pliku .sha256 i policzona 5.12.2026 z tego pliku jest ta sama: 96358f3daccafe57f6277e2a1da49d27e2e3442a152a3ce283e35f3db692010a. Wersji na laptopie i Kanciapku nie czytano. potwierdzone

`tailscale status --verbose` pokazuje etykietę `hybrid-pq`, a `tailscale status --json` podaje `"Protocol": "wg-v1-ts-pqh-v1"`, gdy połączenie z innym węzłem używa ML-KEM-768 (Noise IKhfs). Dotyczy wszystkich platform. potwierdzone

W menu zasobnika na Windowsie pozycja About... pokazuje numer wersji Tailscale. potwierdzone

4.12.2026 operator Kubernetes i tsrecorder też są w 1.106.4. To nie klient Windows. Pody ProxyGroup biorą obraz proxy z prywatnego rejestru: operator dokłada `imagePullSecrets` z wykresu Helm do kont usług ProxyGroup, tak jak przy Service, Ingress, Connector i PeerRelay. Sekrety zdjęte później z wykresu zostają na tych kontach. Operator zostawia adnotacje i sekrety pobierania, które dopisują inne kontrolery. Na OpenShift 4.16 i nowszym, z wbudowanym rejestrem obrazów, to zatrzymuje pętlę aktualizacji, którą dawało zdejmowanie wszystkich adnotacji. potwierdzone

W nowych nagraniach tsrecorder pomija pola nagłówka cast o węźle docelowym, identyfikatorze nagrania i czasie, niezależnie od wielkości liter. Cel bierze z tożsamości Tailscale węzła, który wgrywa plik. Identyfikator i czas bierze z nazwy pliku albo klucza obiektu S3. Przy liście wprost z magazynu i przy dopisywaniu do indeksu poprawia też identyfikator i czas starszych nagrań. potwierdzone

Źródła: [changelog 1.106.4](https://tailscale.com/changelog/#2026-12-03-client),
[wydanie v1.106.4](https://github.com/tailscale/tailscale/releases/tag/v1.106.4),
[kanał stabilny](https://pkgs.tailscale.com/stable/),
[instalator Windows](https://pkgs.tailscale.com/stable/tailscale-setup-1.106.4.exe),
[suma pliku](https://pkgs.tailscale.com/stable/tailscale-setup-1.106.4.exe.sha256),
[tailscale status](https://tailscale.com/docs/reference/tailscale-cli#status),
[operator i tsrecorder 4.12](https://tailscale.com/changelog/#2026-12-04)

### Strata

Strata **0.2.27**, część: klient Windows. To najnowsze stabilne wydanie. GitHub opublikował je 4.12.2026 o 21:03 czasu warszawskiego. Notatki uzupełniono 5.12.2026 o 00:13 czasu warszawskiego. Nie jest przedpremierowe. Program i Terminal są w 0.2.27. W nocie z 4.12 Control jest 0.1.74.2. Dopisek z 5.12 podnosi Control do 0.1.74.4 na Windowsie i Linuksie. Na wydaniu leżą obie paczki. W nocie z 4.12 silniki są bez zmian: Qwen4 (`strata-q4-lite`) 0.1.74, Qwen, Inkling i Ling 0.1.73, Hy4 dla plików `.strata` 0.1.67. Dopisek z 5.12 dokłada paczki silnika AMD 0.1.74.1. Aktualizacja w programie proponuje 0.2.27. W Terminalu robi to `strata update`. Klon repozytorium na Windowsie aktualizuje `UPDATE.bat`, na Linuksie `./setup.sh --update`. Gdy aktualizacja w programie nie dochodzi do końca, notatki każą zamknąć Stratę i wgrać instalator na obecną instalację. Modele, czaty i ustawienia zostają. Poprawka tej aktualizacji ma być w 0.2.28. macOS dostaje te same poprawki Control w następnej aktualizacji programu. Instalator to Strata-0.2.27-windows-x64-setup.exe, 104 151 175 bajtów. Suma SHA-256 z pliku SHA256SUMS tego wydania i suma przy pliku w API GitHuba są te same: d6d4ebefdc056e1972728aba61ab4b9433a57cc7f44ab8a3d305fe121952d078. Instalatora nie pobierałem. Wersji na Kanciapku nie czytano: endpoint health jej nie podaje. potwierdzone

Na stronie modeli Qwen4 i Ling widać Conversation context, Drafting i Computer use. Wiersz Loop (2 steps) Qwen4 jest pod nimi, a przycisk informacji ma krótkie wyjaśnienie. W Terminalu przy Qwen4 i Ling nie ma już akapitów o planie pamięci, poziomie, dopasowaniu, platformie i Loop. Pliki własnej instalacji Qwen4 Terminal traktuje jak pliki pozostałych rodzin. Konfiguracje agenta nazywają Qwen4-35B-A3B i Ling-3.2-Air ich własnymi nazwami, a nie Qwen3.8-Flash-Next. Na Windowsie z kartą graficzną `strata-q4-lite` startuje z 1,5 GB wolnej pamięci karty. Instalacja Hy4 i Inklinga idzie dalej, gdy brakuje czytnika obrazków i nie da się go pobrać. potwierdzone

Dopisek z 5.12. Drafting i Loop (2 steps) da się znowu wyłączyć. Wyłączenie działa przy następnym wczytaniu. Wybranie Auto po wyłączeniu przywraca szkic. `strata launch --drafting off` działa dla Qwen4. Pliki UD GGUF Qwen4 wczytują się z zaznaczonym Read pictures. Czytanie obrazków tymi plikami w programie ma być w 0.2.28. Delete version usuwa dokładnie pliki tej wersji. Intel Arc dostaje pliki UD GGUF, najpierw UD-Q4_K_XL, i ten silnik je uruchamia. Windows na Intelu dostaje silnik Qwen4. Na wydaniu jest paczka `strata-q4-lite-0.1.74-windows-x86_64-sycl.tar.gz`, 49 155 529 bajtów. Na Linuksie paczki silnika 0.1.74.1 dla Radeona RX 6000, 7000 i 9000 naprawiają awarię w długich czatach. Instalacja nie wypisuje już akapitów o planie pamięci. potwierdzone

Znane ograniczenia z notatek 0.2.27. Na Intel Arc poziomy Compact, Balanced i Ultra mają dojść później. Pliki UD GGUF działają teraz. W programie Qwen4 nie czyta obrazków na NVIDIA i AMD, ani na poziomach Compact, Balanced i Ultra, ani na plikach UD GGUF. Wczytanie działa. Czytanie obrazków ma być w 0.2.28. potwierdzone

Tego samego dnia, wcześniej, doszło stabilne **0.2.26**. GitHub opublikował je 4.12.2026 o 16:58 czasu warszawskiego. Notatki uzupełniono 4.12.2026 o 20:47. Nie jest przedpremierowe. Program i Terminal są w 0.2.26. Control i nowy silnik Qwen4 (`strata-q4-lite`) są w 0.1.74. Dopisek podnosi Control do 0.1.74.1 na Windowsie i Linuksie i mówi, że silniki zostają. Silniki Qwen, Inkling i Ling zostają przy 0.1.73, Hy4 przy 0.1.67. Aktualizacja w programie proponuje 0.2.26. Instalator to Strata-0.2.26-windows-x64-setup.exe, 102 881 156 bajtów. Suma SHA-256 z pliku SHA256SUMS i suma przy pliku w API GitHuba są te same: 19c9a08eca463d54180ca51b20986f3de06a6fd220cb35c818865f43d79b78f3. Instalatora nie pobierałem. potwierdzone

Da się uruchomić Qwen4-35B-A3B. Ma własny silnik `strata-q4-lite`, obok dotychczasowego. Jedno pobranie ma dwa programy: `strata-q4-lite` dla poziomów `.strata` i `strata` zbudowane dla Qwen4 do plików Unsloth GGUF. W programie i w Terminalu da się wybrać poziomy `.strata` (Compact, Balanced, Ultra) oraz pliki Unsloth GGUF. Poziomy `.strata` biorą do 512K tokenów kontekstu, pliki Unsloth GGUF do 1M. Na NVIDIA jest CUDA 12.9, od Pascala, także seria RTX 50, oraz CUDA 13.0, na Windowsie, Linuksie i DGX Spark. Na AMD jest Windows dla RX 6000, 7000 i 9000 oraz Linux dla tych serii i Strix Halo. Intel Arc w tej nocie jest na Linuksie. Apple Silicon to macOS 15 albo nowszy, a poziomy `.strata` idą tam przez przekonwertowany plik GGUF. Dwa dodatki, w programie i w Terminalu: plik szkicu MTP, który przyspiesza odpowiedzi i zostawia je bez zmian, oraz dodatek Loop, który pozwala modelowi przejść rozumowanie drugi raz. Loop jest wolniejszy i domyślnie wyłączony. potwierdzone

Dopisek Control 0.1.74.1. Prośba o obrazki przy poziomie Qwen4 nie przerywa już pobierania. Warstwę szkicu MTP plików GGUF Qwen4 da się ustawić z programu. Pliki UD-IQ4_XS i UD-IQ3_XXS znowu się wczytują. W programie da się wybrać pamięć podręczną fp16, fp8 i k8v8. Własny folder modelu, z własnymi nazwami części albo bez pliku obrazka, da się zainstalować. Na Intel Arc na razie wybiera się plik UD GGUF, UD-Q4_K_XL, w menu Version. Te zdania o instalacji są też w nocie 0.2.27. potwierdzone

Notatki podają, gdzie sprawdziły jakość Qwen4, 36 promptów wobec oryginalnego modelu: NVIDIA RTX 3060, RTX 3090, RTX 4090, RTX 5070, RTX 5090, RTX A6000, RTX PRO 6000, Tesla P100 i DGX Spark. AMD, wszystko na Linuksie: Radeon AI PRO R9700 wszystkie 36, RX 7900 XT i RX 6700 XT 12 z 36. Apple: M5 Max. Bez uruchomienia na karcie, tylko sprawdzenie paczki: paczki AMD na Windowsie, wysłane paczki AMD i NVIDIA na Linuksie oraz paczki Intela. Paczki NVIDIA na Windowsie, DGX Spark i Mac były uruchomione. Kontekst 1M dla poziomów `.strata` ma być w następnym wydaniu. Oba limity sprawdzono testem ukrytego zdania, 3 z 3: `.strata` przy 512K na Compact i Ultra, UD-Q4_K_XL przy 1M na karcie 96 GB i na karcie 32 GB. Obrazki sprawdzono na Macu M5 Max, na trzech poziomach, do 32K tokenów. Na NVIDIA, AMD i Intelu w tym wydaniu ich nie sprawdzano. Na Macu pamięć czatu jest tylko int8. Test Qwen4 był na jednym Macu. Na karcie mniejszej niż poziom Strata zostawia na karcie to, co się mieści, a resztę czyta z pamięci RAM albo dysku. Odpowiedzi idą wolniej. potwierdzone

Notatki 0.2.26 nie piszą o warstwie szkicu MTP na Strix Halo ani o ponownym czytaniu czatu Linga z obrazkiem. Oba punkty notatka 0.2.25 zapowiadała na 0.2.26. potwierdzone

Źródła: [wydanie v0.2.27](https://github.com/Niko1221/Strata/releases/tag/v0.2.27),
[wydanie v0.2.26](https://github.com/Niko1221/Strata/releases/tag/v0.2.26),
[nazwy w konfiguracji agenta](https://github.com/Niko1221/Strata/issues/7877),
[wczytanie UD GGUF z Read pictures](https://github.com/Niko1221/Strata/issues/7905),
[awaria długich czatów na Radeonie](https://github.com/Niko1221/Strata/issues/7884),
[instalator Windows 0.2.27](https://github.com/Niko1221/Strata/releases/download/v0.2.27/Strata-0.2.27-windows-x64-setup.exe),
[suma pliku 0.2.27](https://github.com/Niko1221/Strata/releases/download/v0.2.27/SHA256SUMS.txt),
[instalator Windows 0.2.26](https://github.com/Niko1221/Strata/releases/download/v0.2.26/Strata-0.2.26-windows-x64-setup.exe),
[suma pliku 0.2.26](https://github.com/Niko1221/Strata/releases/download/v0.2.26/SHA256SUMS.txt)

### Ollama

Ollama **0.40.21**, część: klient Windows. To najnowsze stabilne wydanie. Na GitHubie nie jest przedpremierowe. Odczyt z 4.12.2026 miał je jeszcze jako przedpremierę. GitHub podaje datę publikacji 4.12.2026, 04:20 czasu warszawskiego, i datę ostatniej zmiany wydania 4.12.2026, 06:22 czasu warszawskiego. Link pełnego changelogu w notatce wskazuje porównanie v0.40.20…v0.40.21-rc0. Instalator Windowsa to OllamaSetup.exe, wgrany 4.12.2026 o 06:01 czasu warszawskiego. GitHub podaje rozmiar 2 027 628 024 bajtów. Plik sha256sum.txt podaje sumę SHA-256 613c3d713a2b2e40a24782a96a36748260e147c847d7be2d38a1666752db5cd2. Ta sama suma jest przy pliku na stronie wydania. Instalatora nie pobierałem. potwierdzone

Da się uruchomić Qwen4-35B-A3B, model Alibaby, poleceniem `ollama run qwen4`. Strona biblioteki mówi, że czyta tekst i obrazki, woła narzędzia i ma myślenie. Domyślny tag ma 36–37 GB i okno kontekstu 1 mln tokenów. Poziomy myślenia to xhigh, high (domyślny), low i off. Da się go podać do Claude Code, OpenCode, Hermes Agent i OpenClaw poleceniem `ollama launch` z `--model qwen4`. Licencja na stronie modelu to Apache 2.0. Notatka wydania nie podaje ograniczenia platformy. potwierdzone

![Qwen porównuje Qwen4-35B-A3B z Qwen3.8-Flash-Next, Qwen3.8-27B i Inkling2 Mini. Ten wykres jest w notatce wydania 0.40.21 i na stronie modelu.](assets/ollama/01-2026-12-05-qwen4-benchmarks.png)

Preset CUDA `llama_cuda_v13_windows_arm64` dostaje architekturę sm120. Opis zmiany mówi o karcie RTX Pro 6000 Blackwell i o lokalnym sprawdzeniu. Dotyczy budowania na Windows on ARM. potwierdzone

Silnik llama.cpp w tej wersji to b12973. W 0.40.20 był b12910. Opis tej zmiany to link do porównania tych numerów. Notatki nie opisują nowej czynności z tej zmiany silnika. potwierdzone

Opis API `/api/show` dopisuje tablicę `licenses` i oznacza pole `license` jako przestarzałe. Wypisywanie wielu licencji w `ollama show` było już w 0.40.20. potwierdzone

Źródła: [wydanie v0.40.21](https://github.com/ollama/ollama/releases/tag/v0.40.21),
[biblioteka Qwen4](https://ollama.com/library/qwen4),
[sm120 na Windows on ARM](https://github.com/ollama/ollama/pull/20138),
[llama.cpp b12973](https://github.com/ollama/ollama/pull/20145),
[pole licenses w API](https://github.com/ollama/ollama/pull/20125),
[instalator Windows](https://github.com/ollama/ollama/releases/download/v0.40.21/OllamaSetup.exe),
[suma pliku](https://github.com/ollama/ollama/releases/download/v0.40.21/sha256sum.txt)

### Telegram Desktop

Telegram Desktop **7.5.1**, część: klient Windows. To najnowsze wydanie. Changelog z 4.12.2026. Na GitHubie tag to v7.5.1, opublikowany 4.12.2026 o 15:58 czasu warszawskiego. Wydanie nie jest przedpremierowe. W menu dźwięku rozmowy da się ustawić głośność suwakiem. Poprawiono uruchamianie na Windowsie 7. Na macOS poprawiono ikony odpowiedzi i tematów forum w tytule okna. W wydaniu są też poprawki awarii i drobne poprawki. Instalator Windowsa 64-bit to td-setup-win-x64-7.5.1.exe. GitHub podaje rozmiar 70 245 888 bajtów i sumę SHA-256 11e4df4e5efbaa05808f755be15717d22c8c09551bb270ed31d8a87dd2982336. Instalatora nie pobierałem. potwierdzone

Źródła: [changelog](https://github.com/telegramdesktop/tdesktop/blob/dev/changelog.txt),
[wydanie v7.5.1](https://github.com/telegramdesktop/tdesktop/releases/tag/v7.5.1),
[instalator Windows](https://github.com/telegramdesktop/tdesktop/releases/download/v7.5.1/td-setup-win-x64-7.5.1.exe)

## 2026-12-04

### OpenBot

OpenBot **0.83.0**, część: serwer i klient na komputer, w tym Windows. Changelog z 3.12.2026 podaje ten numer jako najnowszy. Następny numer na tej stronie to 0.82.0, więc między nimi nic nie doszło. Wydanie v0.83.0 na GitHubie jest z 3.12.2026, 21:17 czasu warszawskiego, i nie jest przedpremierowe. Strona pobierania w polu softwareVersion podaje 0.83.0. Instalator Windows 64-bit to OpenBot-0.83.0-x64.exe, 246 568 328 bajtów. Serwer podaje datę zmiany tego pliku 3.12.2026, 21:17 czasu warszawskiego. Instalatora nie pobierałem i sumy nie liczyłem. potwierdzone

W poczcie widać obrazek nadawcy: awatar członka serwera, a gdy „Load remote content in chats” jest włączone, ikonę strony domeny firmy. Da się zwinąć foldery konta i tagi oraz ułożyć je w inną kolejność, przeciągnięciem albo Move up i Move down. Kolejność trzyma serwer. Wiersz wątku z gwiazdką pokazuje gwiazdkę. Szkice zapisują się w trakcie pisania, w folderze Drafts, i da się je otworzyć, zmienić albo wysłać. Niedokończona odpowiedź zostaje w polu, gdy otworzysz wątek ponownie. Na podłączonym serwerze serwer musi mieć tę wersję. Da się dopisać Cc i użyć „Reply all”. Otwarta wiadomość pokazuje linie To i Cc. Załącznik dodaje się spinaczem albo upuszczeniem, do 10 plików i 25 MB, i da się zapisać załączniki otrzymanej poczty. To działa też na podłączonym serwerze i w kliencie web. W menu skrzynki „Rename mailbox” ustawia nazwę, którą odbiorca widzi przy adresie. List HTML widać z układem, linki otwierają się w przeglądarce, link mailto otwiera nowy list, a obrazki z treści listu też się pokazują. Obrazki z zewnątrz nie ładują się, dopóki nie wybierzesz „Show pictures”, więc nadawca nie widzi, kiedy czytasz list. Linki w zwykłym tekście da się kliknąć. potwierdzone

W odpowiedzi przycisk różdżki pokazuje 3 propozycje z wątku. Najechanie wstawia treść w pole, kliknięcie ją zostawia. „Describe…” przyjmuje opis odpowiedzi, którą chcesz. Gdy w polu już jest tekst, różdżka go poprawia: Improve, Shorter, Friendlier, More formal albo zmiana, którą opiszesz. Undo wraca do tekstu sprzed poprawki. Model jest ten z menu zębatki. „Automatic” bierze lekki model, Claude Haiku 5.5 albo GPT-6 Luna. „Clean up dictation” jest wyłączone, dopóki go nie włączysz. Nowy list albo odpowiedź da się napisać z szablonu: projekt albo własny szablon z menu Template. OpenBot wysyła tekst w układzie HTML i pokazuje podgląd pod polem. Własny szablon zakładasz w „Manage templates…”: nazwa, projekt, kolor, logo, obrazek nagłówka, domyślny temat i domyślny tekst. „Customize” startuje od projektu. Menu „…” powiela albo kasuje szablon. Używają ich wszyscy członkowie serwera. Wyjście z niezapisanymi zmianami pyta, czy zapisać. Podpisy zakładasz w „Manage signatures…” i wybierasz w podmenu Signature. Każda skrzynka może mieć podpis domyślny. OpenBot dokłada go pod tekstem. Wysłany list z szablonu widać w wątku w tym układzie, a linki i adresy da się kliknąć. Na podłączonym serwerze serwer musi mieć tę wersję przy wysłanym szablonie. W aplikacji na komputer poczta ma „Open in new window” i da się ją też otworzyć z menu ikony na pasku stron. potwierdzone

Przy pierwszej synchronizacji nowej skrzynki widać postęp, a gdy dostawca ogranicza żądania, ostrzeżenie z czasem następnej próby. Konto, na które nie patrzysz, synchronizuje się co 5 minut jednym połączeniem. Pierwsza synchronizacja bierze najwyżej 20 folderów. Po restarcie OpenBot nie ściąga ponownie zapisanych wiadomości. Rozmowa otwarta wcześniej i 20 najnowszych z inboxu otwierają się od razu, także po restarcie. OpenBot trzyma ich zaszyfrowaną kopię. W To i Cc razem da się podać najwyżej 50 adresów. Przy większej liczbie pole mówi „Use 50 addresses or fewer in To and Cc.” i nie wysyła. potwierdzone

Agent może nadać nowemu agentowi, istniejącemu albo sobie foldery na komputerze, na przykład projekt albo notatki, gdy poprosisz w czacie. Foldery zatwierdzasz na jednej karcie. Z biblioteki da się skasować umiejętność, którą sam zrobiłeś. Na stronie lokalnej umiejętności jest „Delete from library”, a potwierdzenie pokazuje agentów, którzy ją stracą. Umiejętności, których nie ma żaden agent, są w grupie „Not on any agent” i da się je skasować razem. Na podłączonym serwerze robi to właściciel albo administrator, gdy serwer ma tę wersję. W pełnym widoku przeglądarki „Comment on elements” pozwala kliknąć element i dopisać notatkę. Z pola wiadomości wysyłasz notatki: agent dostaje element, stronę, selektor i krótki fragment HTML. Ma to aplikacja na komputer, podłączony serwer i klient web. potwierdzone

Rozszerzenie Chrome loguje się przez aplikację OpenBot. Wpisujesz e-mail w rozszerzeniu, a potem ten sam numer w aplikacji na komputerze, w webie albo w aplikacji telefonu. Da się odmówić albo uśpić nowe prośby na 1 godzinę, 8 godzin, 24 godziny albo do czasu włączenia ich z powrotem w Settings > Profile. Odpowiedź na jednym urządzeniu zamyka prośbę na pozostałych. Z Marketplace da się podłączyć BulkPublish logowaniem w przeglądarce. Agenci mogą wtedy wymienić kanały, przygotować, zaplanować i opublikować wpisy, czytać statystyki oraz odpowiadać na komentarze i wiadomości. potwierdzone

Każdy model zapasowy agenta ma własne reasoning effort. Wybór jest ten sam co przy modelu głównym. Model bez ustawionego effort bierze effort modelu głównego. Na podłączonym serwerze serwer musi mieć tę wersję. Każdy agent może mieć własny głos, kobiecy albo męski, do głosu na żywo i do czytanych odpowiedzi. Dopóki go nie wybierzesz, używa głosu aplikacji. W Server Settings > Agents jest lista głosów wszystkich agentów, z szukaniem. „Give each agent its own voice” rozdaje różne głosy jednym krokiem. Na podłączonym serwerze głos zmienisz z aplikacji na komputerze i z klienta web, gdy serwer ma tę wersję. Do dyktowania na komputerze dochodzą cztery modele: Parakeet Ultra, Qwen3-ASR, SenseVoice Small i Zipformer Thai, te same co w aplikacji telefonu. W Settings > Voice wybierasz preferowane języki. Każdy model ma ocenę od A do C dla tych języków, a te, które je znają, są na górze. Te cztery modele da się też wybrać dla serwera w Server Settings > Voice model. Serwer musi mieć tę wersję. Ustawienia głosu mają dwie karty na górze, model rozpoznawania i głos odpowiedzi, z oceną i szybkością. „Change” otwiera listę z szukaniem i filtrem. Szybkość odpowiedzi i pauza przed wysłaniem są przyciskami w jednym rzędzie. Przycisk „Start voice conversation” zostaje obok mikrofonu, także gdy pole ma tekst albo agent pracuje. potwierdzone

Przy każdym bloku kodu, obok Copy, jest „Wrap long lines”. Wyłączenie zawijania wraca do przewijania w bok. Agent może rysować w odpowiedzi wykres: liniowy, warstwowy, słupkowy, kołowy, radar, lejek, punktowy, mapa ciepła, Sankey, wskaźnik, świecowy i Gantta. Widać go na komputerze, na podłączonym serwerze i w kliencie web, z podpowiedzią, legendą i widokiem danych. Agent wysyła krótką tabelę wartości. Aplikacje iPhone i Android pokazują te wartości jako tabelę. potwierdzone

Wybór licencji, okno Buy license i Settings > License pokazują, ile kredytów licencja dokłada co miesiąc: 50 dla Starter oraz 100 dla Team i 50 za każdego kolejnego użytkownika. W historii kredytów miesięczne kredyty licencji są opisane „License credits”. Pula hostowanych serwerów sama kupuje i przygotowuje nowe serwery Contabo, więc nowy serwer Starter albo Pro częściej startuje od razu. Członek zespołu może poprosić agenta o utworzenie, zmianę, uruchomienie albo skasowanie workflow. Agent ma te same prawa, które ten członek ma na stronie Workflows. Serwer musi mieć tę wersję. W kanale notatka o wiadomości, która czeka, stoi pod tą wiadomością. Gdy agent jest zajęty, „Ask someone else” oddaje wiadomość innemu członkowi. potwierdzone

Changelog ma 18 ulepszeń i 237 poprawek. Z tych, które widać: na Windowsie i Linuksie F11 nie włącza już pełnego ekranu. Wcześniej jedno naciśnięcie wchodziło w pełny ekran bez znaku, a przycisk maksymalizacji, przeciąganie paska, przypinanie i Move and Size nic nie robiły, dopóki nie nacisnąłeś F11 drugi raz. Na Windowsie Dynamic Island na wbudowanym ekranie laptopa ma ten sam zwarty układ co na innych ekranach. Wcześniej brał układ wycięcia MacBooka. Ustawienia na Windowsie nie pokazują już podglądu wycięcia. Po restarcie albo wyłączeniu komputera, gdy OpenBot działał, okno otwiera się od razu. Wcześniej restart zostawiał bazę otwartą i następny start sprawdzał całą bazę. Na dużej bazie trwało to minuty. Po awarii albo utracie zasilania OpenBot nadal sprawdza bazę przed otwarciem. Aktualizacja na Windowsie zamyka ostatni proces przed podmianą plików. Gdy podmiana się nie uda, OpenBot otwiera się na poprzedniej wersji i pokazuje „Install failed” z Restart. Wcześniej się zamykał i nie wracał. Automatyczna aktualizacja nie próbuje drugi raz wersji, która się nie zainstalowała. Restart nadal ją próbuje, a nowsza wersja instaluje się sama. Automatyczna aktualizacja nie restartuje OpenBota, gdy czeka karta pytania agenta. Czeka na odpowiedź, najwyżej 24 godziny. Pobranie Gemini i innych aplikacji dostawców na Windowsie przechodzi, gdy w magazynie „Intermediate Certification Authorities” jest certyfikat bez korzenia. Wcześniej OpenBot ufał samemu temu certyfikatowi i pobranie kończyło się „unable to get issuer certificate”. Stop kończy turę, która wisi na „working”, gdy Claude, Gemini albo OpenCode już ją skończyły i nie powiedziały o tym OpenBotowi. Na podłączonym serwerze serwer musi mieć tę wersję. Po „Sign in on this computer” dla strony na podłączonym serwerze OpenBot nie mówi już „Signed in to the site”, gdy tylko wysłał dane z okna logowania. Strona taka jak Instagram trzyma dane przed logowaniem i wcześniej OpenBot mówił, że jest zalogowany, a przeglądarka serwera zostawała wylogowana. Teraz komunikat mówi, że logowanie zostało wysłane, a agent sprawdza stronę. Ciężkie prace, takie jak budowanie, serwer deweloperski i testy w przeglądarce, dostają mniejszy udział procesora, dysku i pamięci niż sam OpenBot. Serwer dalej odpowiada. Serwer musi mieć tę wersję. Workflow z szablonu z wyzwalaczem, na przykład „Morning brief”, startuje wstrzymany. Wznawiasz go, gdy jest gotowy. Wcześniej jedno kliknięcie w kartę szablonu od razu włączało harmonogram. Tekst skopiowany z Worda, Excela albo PowerPointa wkleja się do pola czatu jako tekst. Wcześniej szedł jako obrazek tekstu. Bloki kodu znowu zawijają długie linie, na komputerze i w kliencie web. Reszty poprawek nie przepisuję. potwierdzone

OpenBot Mobile **1.4.16**, część: klient Android. Changelog telefonu z 3.12.2026 podaje ten numer jako najnowszy. Następny numer na tej stronie to 1.4.15.1. Znacznik iOS ma stan available i nie ma dopisku. Znacznik Androida ma stan review i dopisek „In review”. Adres pobierania Androida nadal oddaje OpenBot-1.4.15.apk, 399 979 074 bajtów. Data zmiany tego pliku to 28.11.2026, 18:54 czasu warszawskiego. Tagów android-v1.4.16 i android-v1.4.15.1 na GitHubie nie ma. Sklepu Google Play nie otwierałem. Z 21 nowych pozycji pomijam te, które dotyczą tylko iPhone: kontynuację rozmowy głosowej po wyjściu z aplikacji, skrót Talk to Agent, przycisk fali przy List Agents i pamięć podglądu w rozszerzeniu powiadomień iOS. potwierdzone

Na tablecie i na otwartym składanym telefonie lista czatów stoi obok otwartego czatu, ze szyną awatarów i przesuwanym podziałem, w pionie i w poziomie. Telefon zostaje w pionie. Dochodzi aplikacja Wear OS. Pokazuje agentów i kanały. Da się zatwierdzić albo odrzucić prośbę, odpowiedzieć na pytanie, odpisać głosem albo klawiaturą i zatrzymać turę. Paruje się raz przez aplikację Androida i działa, gdy aplikacja telefonu jest zamknięta. Kafelek i komplikacje pokazują agenta, który czeka. Na kafelku da się zatwierdzić albo odrzucić krótką prośbę. Każda komplikacja może pokazywać jeden serwer. Świeży kafelek i komplikacja potrzebują też nowej wersji serwera. Aplikacja pokazuje pracę agenta, wiadomości, pytania, zatwierdzenia, kroki przeglądarki i nieudane zadania jako Live Update na pasku stanu i na ekranie blokady. Przyciski odpowiadają na zatwierdzenia i pytania oraz otwierają czaty. Gdy aplikacja jest zamknięta, serwer odświeża ten widok, jeśli ma nową wersję. Wyłącza się to w Settings > Notifications > Live updates. Rozmowa głosowa na Androidzie ma Live Update z agentem, czasem oraz przyciskami Mute i End. potwierdzone

Rozmowa głosowa trwa dalej, gdy otworzysz inny czat albo ekran. Mała zakładka na brzegu pokazuje agenta i poziom głosu. Stuknięcie albo przeciągnięcie otwiera wyciszenie, otwarcie i zakończenie. Przytrzymanie przenosi ją na lewą albo prawą krawędź, i aplikacja pamięta miejsce. W trakcie rozmowy agent, z którym rozmawiasz, nie wysyła na telefon powiadomień o swoich odpowiedziach. Pytania i zatwierdzenia nadal przychodzą. Serwer też musi mieć nową wersję. Da się przerwać agenta mową: mówisz, gdy odpowiada, i zaczyna słuchać. Krótki dźwięk odpowiedzi nie przerywa. Wyłącza się to w Settings > Voice > Interrupt by speaking. Potrzebna jest nowa wersja z App Store albo Google Play. Gdy agent słyszy, widać przycisk Send. Stuknięcie wysyła to, co powiedziałeś, od razu. Krótki dźwięk ksylofonu gra na początku i na końcu rozmowy. Wyłącza się w Settings > Voice > Start and end sounds. „Only my voice” w Settings > Voice: raz nagrywasz głos, i rozmowa słucha tylko ciebie. Model głosu ma 28 MB, profil zostaje na telefonie. To też potrzebuje nowej wersji ze sklepu. Dochodzi Whisper large-v3 turbo, około 100 języków, wolny, 1,3 GB. Potrzebuje telefonu z co najmniej 8 GB pamięci i nowej wersji ze sklepu. Dochodzą też Parakeet Ultra, Zipformer Thai, SenseVoice Small oraz Groq Whisper large-v3 turbo w chmurze, na własnym kluczu Groq. Te też potrzebują nowej wersji ze sklepu. potwierdzone

Da się przełączyć aplikację na tajski. Chiński tradycyjny jest nowym językiem. Przy „System default” telefon ustawiony na chiński z Tajwanu, Hongkongu albo Makau pokazuje chiński tradycyjny, a nie uproszczony. Wybrany wcześniej 简体中文 zostaje. Powiadomienia używają nowego języka, gdy serwer ma nową wersję. Limity planu znowu pokazują okno Gemini 5-godzinne i tygodniowe, gdy serwer ma nową wersję. To jest strona telefonu tego, co changelog komputera opisał w 0.82.0. W Settings > Credits > See credit packs paczki kredytów widać jako jasne karty, z ceną, zniżką i tym, co paczka daje, jak na komputerze. Plany serwera w chmurze pokazują cenę miesięczną i roczną, członków, magazyn, hostowane strony i szybkość. Aplikacja pokazuje te paczki i plany we wszystkich krajach, ale nie da się ich kupić w aplikacji. Nie ma przycisków zakupu. Wyprzedany plan ma napis „Sold out”. Settings > Billing pokazuje plan serwera w chmurze jako kartę z ceną, stanem, serwerem i datą odnowienia oraz linkiem do wszystkich planów. Plan zmieniasz albo kończysz w OpenBocie na komputerze. Settings > Credits pokazuje saldo i trzy wiersze: See credit packs, Move credits i Credits history. Przy kilku serwerach Move credits najpierw pyta, który serwer. potwierdzone

Changelog ma 14 ulepszeń i 15 poprawek. Z tych, które dotyczą Androida: na tablecie Schedule, Threads, Workflows, Marketplace, Usage, Library i Control computer otwierają się obok listy czatów, a lista zwija się do szyny awatarów. Przeglądarka agenta robi to samo. Wyciszony agent nie pokazuje liczby nieprzeczytanych na liście, przy przypiętych i w licznikach folderów i nie wchodzi do grupy Unread. W czacie odpowiedzi zostają nieprzeczytane, a pytanie albo zatwierdzenie nadal widać. W Europejskim Obszarze Gospodarczym, Wielkiej Brytanii i Szwajcarii „Link analytics to my account” startuje wyłączone na telefonie bez zapisanej decyzji. Gdzie indziej startuje włączone. Zapisany wybór i odpowiedź konta zostają. Ustawienia serwera nie proponują już puli kont Gemini. Na serwerze sprzed tej wersji włączona pula nadal widać, więc da się ją wyłączyć. Settings > Voice jest jedną stroną. Rozpoznawanie i głos odpowiedzi otwierają listę modeli z szukaniem i filtrem. Jest ustawienie Preferred languages. Rozmowa słucha głosu, a nie pokoju. Na Androidzie potrzebuje modelu innego niż rozpoznawanie samego telefonu. Dyktowanie modelem na telefonie, ElevenLabs albo serwerem głosu znowu startuje. Wcześniej aplikacja pokazywała „Dictation stopped” z kodem errno/ERR_UNEXPECTED i mikrofon się nie otwierał. Na składanym telefonie czat trzyma wiadomość na górze albo zostaje przy najnowszej, gdy złożysz albo otworzysz telefon. Nie staje na chwilę w wąskiej kolumnie przy składaniu i nie rozciąga się na cały ekran przed wejściem listy przy otwieraniu. Zanikanie u góry czatu dochodzi do prawej krawędzi po zmianie szerokości listy obok. Powiadomienie, którego telefon nie może otworzyć, mówi „You have a new notification. Open OpenBot to see it.” w języku aplikacji. Na Androidzie nowe takie powiadomienie zastępuje poprzednie. Formularz klucza aplikacji Composio mówi, że trzeba użyć klucza Connect, który zaczyna się od ck_. Klucz projektu na ak_ tam nie działa. Sesja zdalnego pulpitu nie zostaje zablokowana tekstem o czterech aktywnych sesjach, gdy aplikacja zamknęła się w trakcie sesji. Komputer kończy sesję minutę po wyjściu podglądu. Komputer albo serwer musi mieć nową wersję. To jest ta sama poprawka, którą changelog komputera opisał w 0.82.0. Reszty poprawek, w tym tych tylko na iPhonie, nie przepisuję. potwierdzone

Źródła: [changelog OpenBot 0.83.0](https://openbot.run/changelog#v0-83-0),
[wydanie v0.83.0](https://github.com/nightly-labs/openbot/releases/tag/v0.83.0),
[instalator Windows](https://github.com/nightly-labs/openbot/releases/download/v0.83.0/OpenBot-0.83.0-x64.exe),
[pobieranie](https://openbot.run/download),
[changelog Androida 1.4.16](https://openbot.run/changelog?platform=mobile#mobile-v1-4-16),
[pobieranie Androida](https://openbot.run/download/android)

### Grok Bot

Grok Bot **1.7.0**, część: klient Windows i macOS. Wczorajszy wpis mówił, że serwer aktualizacji podaje 1.6.0, a changelog nie ma sekcji 1.7.0. Dziś kanał stabilny dla Windows (x64) i dla Maca z Apple silicon podaje **1.7.0**. To samo zwracają kanały latest, insider, beta, prerelease, nightly i preview. Pytanie z numeru 1.7.0 nie zwraca nowszego pliku. Pytanie z 1.6.0 zwraca instalator 1.7.0. Oficjalny changelog ma sekcję 1.7.0 z 3.12.2026, pod tytułem o oknie rutyny, zapisanych logowaniach i łatwiejszych aktualizacjach. ExeAtlas, odświeżony 4.12.2026, podaje 1.7.0 i sumę SHA-256 731ccbc68698c620ac89db8513d7b1a385a8fe3521978b03092050241e79f314, taką samą jak wczoraj z pliku. OpenNavo wymienia 1.7.0 z datą 3.12.2026. Formuła Homebrew też jest przy 1.7.0. Sum z tej formuły nie liczyłem ponownie. Instalator Windows ma nadal 129 380 208 bajtów i datę zmiany 3.12.2026, 05:28 czasu warszawskiego. Zip i dmg Maca mają te same rozmiary i tę samą datę co wczoraj. Plików nie pobierałem ponownie i nie rozbierałem. Numer na laptopie nie był sprawdzany. potwierdzone

Rutyna otwiera się w oknie nazwanym jej nazwą. Pod tytułem widać, czy jest aktywna, czy wstrzymana. Na dole są Usuń, potem Wstrzymaj albo Wznów, potem Edytuj. Usuń oraz Wstrzymaj albo Wznów widać, gdy wolno ich użyć. Edytuj widać na osobistym Bocie, którego jesteś właścicielem. potwierdzone

Rutyna na własnym, nieudostępnionym Bocie może wypełniać zapisane logowania na stronach, dla których są zapisane, i nie zmienia tego, co jest zapisane. potwierdzone

Tam, gdzie analityka Bota zespołu pokazuje „Hours saved”, obok dochodzą karty unikalnych użytkowników i nowych użytkowników. Wczorajszy wpis miał tylko krótkie napisy o tych liczbach, z kodu instalatora, bez przypisanego ekranu. To jest opis z changelogu. potwierdzone

Wymagana aktualizacja nie zasłania już całego okna napisem „Update required”. Aplikacja zostaje używalna, a aktualizację widać na pasku bocznym i w Ustawieniach. potwierdzone

Na karcie zakupu rutyny przycisk, który zatwierdza zakup, czyta się „Buy then”. Zanim Bot wyśle kartę zamówienia, uzupełnia wymagane pola kasy i końcową sumę oraz bierze adres rozliczeniowy karty, którą płaci. Po naciśnięciu Pay Bot płaci kartą albo portfelem, które Pay nazywa. Gdy ta droga nie może zapłacić, wysyła nową kartę zamówienia. Gdy sprawdzenie banku się nie uda, Bot czeka, aż naciśniesz Pay na nowej karcie, zanim spróbuje płatności jeszcze raz. Odrzucony kod każe podać nowy. potwierdzone

Zanim Bot zapyta w czacie o imię, adres, telefon albo e-mail, których strona potrzebuje, wpisuje to, co Vault już ma, i pyta tylko o brak. potwierdzone

Z karty w odpowiedzi da się porównać do trzech hoteli albo aut na wynajem, z cenami. Karta hoteli najpierw wymienia te, które odpowiedź nazywa, a resztę w kolejności szukania. potwierdzone

W liście miejsc każdy wiersz jest jednym przyciskiem, który otwiera stronę miejsca, bez przycisków z ikonami. Na tej stronie adres otwiera miejsce na mapie w przeglądarce. potwierdzone

Sprzedawca z marketplace widać pod sklepem w „Where to buy” i w wierszu „Sold by”, gdy różni się od sklepu. potwierdzone

Karta w odpowiedzi, na przykład pogoda, lista linków albo karta weryfikacji, stoi we własnym wierszu czatu. Tekst wiadomości obok zachowuje własne czynności, na przykład dodanie reakcji. potwierdzone

Strony (Pages) idą za językiem aplikacji: słowa, liczby i daty, które strona rysuje sama, oraz komunikaty ładowania i błędu. Strona otwarta w przeglądarce rysuje ramkę w języku czytelnika. Strona podróży trzyma się prośby: pomija linię podsumowania, która mówi tylko, czego nie ustawiono, i dodaje wiersze pobytu albo jazdy tylko wtedy, gdy o nie poprosisz. potwierdzone

Karta Biblioteki otwiera się na polu szukania nad plikami, zamiast ikony szukania w nagłówku panelu. potwierdzone

Poproszony o połączenie Tailscale, Bot najpierw sprawdza połączenie, a potem daje kartę połączenia. Strona Tailscale najpierw wymienia konta i oznacza domyślny wiersz jako „Personal tailnet”. potwierdzone

Gdy SharePointa nie da się dodać, strona wtyczki mówi dlaczego: „Needs a team”, „Not set up for your team” albo „Team setup unfinished”. Wczorajszy wpis miał z kodu węższy napis o łączeniu przez administratora i o braku zespołu. To jest opis z changelogu. potwierdzone

Na Windowsie i Linuksie podpowiedzi skrótów i paleta poleceń pokazują Ctrl, Alt i Shift zamiast symboli Maca. W wąskim oknie arkusz skrótów klawiatury układa się w jedną kolumnę. potwierdzone

W ustawieniach Bota język siedzi w wyskakującym oknie głosu, a nie w osobnym wierszu. potwierdzone

We wspólnych konektorach wtyczka zespołu bez logo pokazuje kolorową literę. Obcięty tytuł widać w całości po najechaniu. potwierdzone

Okno Botów zespołu ma krótszy górny pasek, który pojawia się, gdy nagłówek zjedzie pod niego. „View all” zrównuje się z przyciskami w wierszach. potwierdzone

W rozmowie głosowej pauza do pięciu sekund trzyma to, co mówisz, w jednej bańce. potwierdzone

Na Windowsie czat nie zostaje pusty po zmaksymalizowaniu albo zmianie rozmiaru okna. W ciemnym motywie tekst, który był biały na białym, da się czytać, a przycisk logowania widać. potwierdzone

W oknie rutyny karta instrukcji mieści się w krótkim oknie, a długi tekst przewija się w niej. Wznowiona rutyna pokazuje następne uruchomienie, które jest jeszcze przed nami, a nie czas, który już minął. Rutyna poproszona o skasowanie siebie w trakcie własnego biegu może to zrobić. potwierdzone

Firmowe urządzenie Tailscale pokazuje „Connecting…” w trakcie logowania, „Joining”, gdy wchodzi do sieci, i „Couldn't connect” z „Retry”, gdy dołączanie stoi. Tailscale zostaje „Connected”, gdy urządzenie jest bezczynne. Wygasłe urządzenie firmowe mówi, że wygasło, a „Connect” loguje je ponownie bez nowej zgody. potwierdzone

Gdy strony nie da się wczytać, mówi „This page could not be loaded.” i daje „Try again”. Arkusz udostępniania strony nie skacze w bok przy szukaniu osób. potwierdzone

Na Macu plik zapisany z czatu pojawia się w Finderze, zamiast zostawać ukryty. Szerokość paska ustawiona przeciągnięciem zostaje przy następnym otwarciu. Przytrzymanie Escape zamyka jedną warstwę naraz: w oknach, w szukaniu „Connect apps” i w polu wiadomości. potwierdzone

Wzory w wiadomościach Bota zostawiają symbole, takie jak nabla i rho, zamiast łamać je na nowe linie. Wzmianka @ w pogrubieniu albo kursywie pokazuje się jako chip. Suwak szybkości głosu nie podskakuje przy przeciąganiu. potwierdzone

Gdy zalogujesz się na komputerze Bota i oddasz mu go, Bot wraca do karty, na której byłeś. Gdy ekran komputera nie może wystartować, Bot prosi o „Update Bot's computer” i mówi, że pliki i logowania zostają. Przy wolnym łączu większy plik kopiowany z komputera Bota na Twój dochodzi, zamiast padać po dwóch minutach. potwierdzone

Otwarcie i zamknięcie karty produktu nie miga już pustym zdjęciem ani szarą ramką. Każde pole ważności karty dopisuje ukośnik w trakcie pisania, więc 1227 staje się 12 / 27. potwierdzone

Lista albo cytat zaczęte zaraz po pigułce cytatu „Add to chat” zostawiają pigułkę i to, co wpisałeś. W zużyciu i rozliczeniach stały miesięczny limit na żądanie, którego nie da się zapisać, mówi dlaczego, na przykład kwota poniżej 1 USD albo przecinki w złym miejscu. potwierdzone

Karta aplikacji z konektora ładuje się, gdy adres konektora kończy się ukośnikiem, i nie zostawia już wysokiej pustej przerwy po przeniesieniu okna na inny ekran. Nazwa umiejętności ustawiona ręcznie zostaje, gdy Bot następnym razem tę umiejętność edytuje. potwierdzone

Na Linuksie instalacja w /opt, której nie ma w menedżerze pakietów, nie dostaje już propozycji aktualizacji pakietem, którego nie użyje. Ustawienia mówią „Updates aren't available on this platform”. Instalacja, którą apt albo dnf już podniosły do aktualnej, nie jest oznaczana „Update required” z powodu wieku. potwierdzone

Android **1.29.0** (kod 3473), część: telefon, pakiet `ai.x.grok.bot`. W Google Play, sprawdzonym 4.12.2026, numer w danych strony to 1.29.0. Data przy wpisie to 1.12.2026, 01:40 czasu warszawskiego. „Co nowego” to tylko poprawki. APKMirror wgrał tę wersję 3.12.2026 o 19:51 czasu warszawskiego. Paczka ma 112 305 961 bajtów. Suma SHA-256 tej paczki na APKMirror to b7f5c221e57b762e430f6ee91dc4ab61f8cef5995cbe306e07dd512fb447ed6d. „Co nowego” tam też jest tylko poprawki. APK nie rozbierałem. Nowszego numeru niż 1.29.0 na tej liście nie ma. potwierdzone

3.12, 21:22 czasu warszawskiego, blankspeaker pisze, że Grok Bot 1.7.0 jest wydany, i odsyła do karty z 3.12, 05:34, która jest już we wczorajszym wpisie. Changelog i kanał aktualizacji to potwierdzają. zgłoszone

Źródła: [changelog 1.7.0](https://grok.com/product/bot/changelog#v1.7.0),
[kanał Windows](https://api2.cursor.sh/updates/api/update/win32-x64/sand/0.0.0/stable),
[kanał macOS](https://api2.cursor.sh/updates/api/update/darwin-arm64/sand/0.0.0/stable),
[ExeAtlas](https://exeatlas.com/en/download/grok-bot/),
[OpenNavo](https://opennavo.com/apps/grok-bot/versions),
[Homebrew](https://github.com/Homebrew/homebrew-cask/blob/master/Casks/g/grok-bot.rb),
[Google Play](https://play.google.com/store/apps/details?id=ai.x.grok.bot),
[Android 1.29.0](https://www.apkmirror.com/apk/spacex-super-intelligence/grok-bot/grok-bot-1-29-0-release/grok-bot-1-29-0-android-apk-download/),
[wpis o wydaniu](https://x.com/blankspeaker/status/2128585576119206346)

### Logi Options+

Logi Options+, część: klient Windows. Notatki wydania nadal kończą się na parze **3.0.1033034 i 3.0.1033036** z 17.11.2026. Nowego numeru tam nie ma. potwierdzone

W tych notatkach jest też obsługa Adobe Photoshop i Premiere Pro z 2027 roku. Przy odczycie 1.12 tego zdania nie było. Notatka nie pisze, co da się dzięki temu zrobić w tych programach. potwierdzone

Przycisk pobierania dla Windows prowadzi do logioptionsplus_installer.exe. Ten plik zmienił się 3.12.2026 o 15:50 czasu warszawskiego. Ma 50 250 904 bajtów. Suma SHA-256 policzona 4.12.2026 z tego pliku to 76ceef2c2e1d6f5a7fac12f9b578065b59c766c12f6340acc32c1129f2685fc9. Poprzedni plik, z 30.09.2026, miał 49 944 728 bajtów i inną sumę. Osobnego pliku sum nie ma. potwierdzone

W polach wersji tego nowego pliku jest 3.0.1033036. Numeru 3.0.1033034 w nim nie ma. To napis w pliku, nie zdanie z notatek. z kodu

Instalator offline, logioptionsplus_installer_offline.exe, zmienił się 3.12.2026 o 15:51 czasu warszawskiego. Ma 807 597 720 bajtów. Poprzedni miał 775 159 448 bajtów i datę 10.11.2026. Tego pliku nie pobierałem, więc nie mam jego sumy ani numeru wersji. potwierdzone

Katalog WinGet dostał 3.12.2026 pozycję 3.0.1033034. Suma w tym wpisie to nadal ebdc8c4d9647a9d17652d2129563c4251d8c74adeee5d3dedca4551633437f7a, czyli plik z 30.09.2026. Data wydania w katalogu to 30.09.2026. Ten wpis nie opisuje pliku z 3.12. potwierdzone

Źródła: [notatki wydania](https://marketplace.logi.com/releasenotes/optionsplus/en),
[instalator Windows](https://download01.logi.com/web/ftp/pub/techsupport/optionsplus/logioptionsplus_installer.exe),
[instalator offline](https://download01.logi.com/web/ftp/pub/techsupport/optionsplus/logioptionsplus_installer_offline.exe),
[WinGet 3.0.1033034](https://github.com/microsoft/winget-pkgs/tree/master/manifests/l/Logitech/OptionsPlus/3.0.1033034)

### Strata

Strata **0.2.25**, część: klient Windows. To najnowsze stabilne wydanie, z 3.12.2026. GitHub opublikował je 3.12.2026 o 22:58 czasu warszawskiego. Nie jest przedpremierowe. Program i Terminal są w 0.2.25. Control oraz silniki Qwen, Inkling i nowy Ling, na każdym zapleczu, są w 0.1.73. Silnik Hy4 dla plików `.strata` zostaje przy 0.1.67, więc nic się dla niego nie ściąga. Aktualizacja w programie proponuje 0.2.25. W Terminalu robi to `strata update`. Klon repozytorium na Windowsie aktualizuje `UPDATE.bat`, na Linuksie `./setup.sh --update`. Instalator to Strata-0.2.25-windows-x64-setup.exe, 102 486 436 bajtów. Suma SHA-256 z pliku SHA256SUMS tego wydania i suma przy pliku w API GitHuba są te same: 736a4a1998e6e061bf4fba21f4786345ae1183764b6e6b93f532b0efbe52a0f8. Instalatora nie pobierałem. Wersji na Kanciapku nie czytano: endpoint health jej nie podaje. potwierdzone

Da się uruchomić Ling-3.2-Air (inclusionAI). Ma własny silnik `strata-ling32` na kartach NVIDIA z CUDA 12 i 13, na Windowsie, Linuksie i DGX Spark, na kartach AMD na Windowsie i Linuksie, na kartach Intel na Windowsie i Linuksie oraz na Apple Silicon. Czyta obrazki. Domyślny kontekst to 128K. Opcjonalna warstwa szkicu MTP włącza się tam, gdzie pomaga. W programie model ma własny panel na stronie modeli, z MTP ustawionym na Auto, włączone albo wyłączone. W terminalu startuje jak pozostałe modele. To jedno pobranie, 86,85 GB. Działa na kartach od 12 GB i na Macu. Komputer ze 128 GB pamięci RAM jest najszybszy. Przy 64 GB działa, wolniej. Notatki podają prędkość krótkich odpowiedzi na komputerach ze 128 GB RAM albo więcej: około 113 tok/s na RTX 5090, 95 na M5 Max, 58 na RTX 4090 albo 3090, 50 na RTX 5080 i 49 na RTX 5070 Ti. potwierdzone

Inkling 2 Mini startuje z kontekstem 128K na każdej karcie i schodzi niżej tylko wtedy, gdy model inaczej by się nie wczytał. Rozmowa, która nie mieści się w pamięci, zostaje na dysku, do 8 GB, jeden plik na czat. Na kartach NVIDIA jest to włączone domyślnie, więc następna tura nie czyta tej rozmowy od nowa. Elastyczna pamięć kluczy i wartości oraz strażnik pamięci karty działają teraz też przy jednym slocie żądania, na NVIDIA i na AMD. Na Radeonie AI PRO R9700 przy dokumencie 128K odpowiedzi idą z 15,3 do 29,4 tok/s. potwierdzone

Na Intel Arc i Arc Pro serii B silniki Qwen i Inkling dostają nowe jądra, sprawdzone na Arc Pro B70. Ling też działa na Intelu. Qwen w plikach IQ2_XS i IQ3_S startuje w trybie szybkim. Na Arc A750 8 GB pod Linuksem, plik Inkling SQ-10, odpowiedzi idą z 2,2 do 5,0 tok/s, a czytanie promptu z 59 do 111 tok/s wobec 0.2.24. potwierdzone

Tabela w notatkach porównuje dekodowanie, jedno żądanie, paczka 0.2.24 wobec 0.2.25, ta sama karta i sesja, domyślne ustawienia każdej paczki, warstwa szkicu wyłączona, mediana z trzech biegów. Dla plików Inklinga na RTX 5090, RTX 3090, RTX 3060, RTX 4060 Ti, RTX 3070 i Radeonie AI PRO R9700 różnica jest najwyżej 0,5 tok/s. Qwen IQ3_S na tym Radeonie idzie z 60,2 do 61,1 tok/s. Czytanie promptu Inklinga jest w granicach 1% wobec 0.2.24 na tych wierszach, poza Arc A750. Przy Qwen IQ3_S na R9700 czytanie promptu skacze od startu do startu między około 930 a 1 500 tok/s, w obu wersjach. Na RTX 3070 dwa z ośmiu startów 0.2.25 wybrały wolniejszy sposób czytania zimnych ekspertów, 14,3 tok/s. Notatki mówią, że 0.2.24 zrobił to samo przy jednym starcie przed testem. Przy ustawieniach domyślnych i greedy odpowiedzi są te same co w 0.2.24 na RTX 5090, RTX 3090 i RTX 3060 dla każdego pliku z tabeli oraz na R9700 dla SQ-10. Na kartach 8 GB oraz przy Qwen IQ3_S na R9700 tekst różni się między uruchomieniami w obu wersjach. Na Arc A750, jeden bieg na ramię, tekst jest ten sam przy włączonej warstwie szkicu i różni się przy wyłączonej. potwierdzone

Znane ograniczenia z notatek. Na Strix Halo i innych zintegrowanych układach AMD warstwa szkicu MTP zostaje domyślnie wyłączona, bo na części startów dawała złe odpowiedzi. Prędkość to około 28 tok/s zamiast 35 do 40. Notatki proszą, żeby nie włączać jej ręcznie, dopóki 0.2.26 nie usunie przyczyny. Wydania 0.2.26 jeszcze nie ma. W czacie Linga, w którym jest obrazek, każda nowa tura czyta całą rozmowę od nowa. Na RTX 5070 przy 7K tokenów odpowiedź startuje po około 56 s zamiast po 3 s. Inklinga i Qwena to nie dotyczy. Notatki mówią, że poprawka jest w 0.2.26. Qwen IQ2_XS i IQ3_S na Intel Arc i serii B w trybie szybkim, warstwa szkicu DFlash2, są około dwa razy szybsze, a brzmienie długich odpowiedzi może się różnić między uruchomieniami. Tryb dokładny zostaje po wyłączeniu szkicu. IQ3_S w trybie szybkim potrzebuje około 32 GB pamięci RAM. Instalacja ostrzega, gdy jest jej mniej. Na kartach 8 GB, które trzymają ekspertów Inklinga w pamięci RAM, start mierzy dwa sposoby czytania zimnych ekspertów. Gdy pomiar jest zaszumiony, wybiera wolniejszy na ten bieg, około 18% mniej dekodowania na RTX 3070, i tekst się wtedy różni. Notatki mówią, że to samo jest w 0.2.24. Restart mierzy ponownie. potwierdzone

Źródła: [wydanie v0.2.25](https://github.com/Niko1221/Strata/releases/tag/v0.2.25),
[instalator Windows](https://github.com/Niko1221/Strata/releases/download/v0.2.25/Strata-0.2.25-windows-x64-setup.exe),
[suma pliku](https://github.com/Niko1221/Strata/releases/download/v0.2.25/SHA256SUMS.txt)

### Ollama

Ollama **0.40.20**, część: klient Windows. To najnowsze stabilne wydanie. Na GitHubie nie jest przedpremierowe. GitHub podaje datę powstania wydania 3.12.2026, 21:59 czasu warszawskiego. Pole daty publikacji wskazuje 28.11.2026, 23:06 UTC, czyli 29.11, 00:06 czasu warszawskiego. Tag v0.40.20-rc1 nie ma już strony wydania. Instalator Windowsa to OllamaSetup.exe, wgrany 4.12.2026 o 02:10 czasu warszawskiego. GitHub podaje rozmiar 1 980 834 808 bajtów. Plik sha256sum.txt podaje sumę SHA-256 9bad5bb70e724b74c084e924fc4e89e99aafca0f90b6dee95c39b05dd58edd26. Ta sama suma jest przy pliku na stronie wydania. Instalatora nie pobierałem. potwierdzone

Da się uruchomić Medgemma 2, model medyczny Google do pracy klinicznej, poleceniem `ollama run medgemma2`. Notatka nie podaje ograniczenia platformy. potwierdzone

Da się uruchomić Molmo 3, model obrazów Ai2 w rozmiarach 4B i 8B, poleceniem `ollama run molmo3`. Notatka mówi o mocniejszym czytaniu wielu obrazów, przestrzeni i brył oraz o wskazywaniu i segmentacji. W tym wydaniu działa na Apple silicon. Obsługa pozostałych platform dopiero dojdzie. potwierdzone

Na Apple silicon runner MLX zostawia punkty przywracania rozmowy, dopóki nie brakuje pamięci. potwierdzone

Na Apple silicon sprawdzanie propozycji Inkling przy wielu żądaniach naraz jest szybsze. Tabela w opisie tej zmiany podaje 8 klientów, z 111,75 do 129,28 tokenów na sekundę, i 16 klientów, z 92,56 do 132,84. Nie podaje komputera. potwierdzone

W runnerze MLX Gemma 4 nie zmniejsza już małego obrazka poniżej rozdzielczości, do której dopasowano plik modelu, gdy ten plik deklaruje budżet obrazka większy niż domyślne 280 tokenów. Pliki z budżetem 280 zostają przy dotychczasowym doborze. potwierdzone

Gdy Gemma 4 wyśle wywołanie narzędzia bez zamykającego nawiasu obiektu wewnątrz tablicy, parser dopisuje ten nawias, o ile wynik jest poprawnym JSON. Gdy wywołania i tak nie da się odczytać, rozmowa dostaje błąd z nazwą narzędzia. Wcześniej parser pomijał takie wywołanie bez błędu. potwierdzone

Gdy serwer poda stały limit kontekstu lokalnego modelu, `ollama launch claude` przekazuje go do Claude Code, także poniżej 100 tysięcy tokenów. Ustawienia zagęszczania kontekstu zostają. potwierdzone

`ollama show` wypisuje każdą licencję osobno, gdy model niesie kilka warstw, na przykład model bazowy i szkic od innych wydawców. Stare pole jednej licencji zostaje dla starszych klientów. potwierdzone

Odpowiedzi punktów zgodnych z OpenAI dostają identyfikatory z puli większej niż 999 wartości. Gdy strumień `/v1/chat/completions` albo `/v1/completions` padnie po starcie, klient dostaje ramkę błędu, a potem `data: [DONE]`. potwierdzone

Silnik llama.cpp w tej wersji to b12910. W 0.40.19 był b12734. Notatki wymieniają po drodze b12816. MLX też jest podbity, bez numeru w opisie. Notatki nie opisują nowej czynności z tych podbić. potwierdzone

Źródła: [wydanie v0.40.20](https://github.com/ollama/ollama/releases/tag/v0.40.20),
[Medgemma 2 i Molmo 3](https://github.com/ollama/ollama/releases/tag/v0.40.20),
[punkty przywracania](https://github.com/ollama/ollama/pull/20012),
[Inkling](https://github.com/ollama/ollama/pull/20016),
[budżet obrazka Gemma 4](https://github.com/ollama/ollama/pull/20054),
[nawias w wywołaniu Gemma 4](https://github.com/ollama/ollama/pull/20049),
[błąd wywołania Gemma 4](https://github.com/ollama/ollama/pull/20046),
[limit kontekstu Claude](https://github.com/ollama/ollama/pull/17058),
[wiele licencji](https://github.com/ollama/ollama/pull/20106),
[identyfikatory OpenAI](https://github.com/ollama/ollama/pull/20077),
[błąd strumienia OpenAI](https://github.com/ollama/ollama/pull/20105),
[llama.cpp b12816](https://github.com/ollama/ollama/pull/19953),
[llama.cpp b12910](https://github.com/ollama/ollama/pull/20086),
[MLX](https://github.com/ollama/ollama/pull/20088),
[instalator Windows](https://github.com/ollama/ollama/releases/download/v0.40.20/OllamaSetup.exe),
[suma pliku](https://github.com/ollama/ollama/releases/download/v0.40.20/sha256sum.txt)

### Telegram Desktop

Telegram Desktop **7.5.0**, część: klient Windows. To najnowsze wydanie. Changelog nazywa je 7.5, z 3.12.2026. Na GitHubie tag to v7.5.0, opublikowany 3.12.2026 o 16:05 czasu warszawskiego. Wydanie nie jest przedpremierowe. W News da się czytać posty ze swoich kanałów i polecane posty. Dyktowanie zamienia mówioną wiadomość na tekst i wysyła ten tekst. W sekcji Money da się stakować Grams. Profil bota da się otworzyć jako stronę HTML. Przy udostępnianiu ekranu w rozmowie jeden na jeden da się też puścić dźwięk programu. W wydaniu są też poprawki awarii i drobne poprawki. Instalator Windowsa 64-bit to td-setup-win-x64-7.5.0.exe. GitHub podaje rozmiar 70 547 936 bajtów i sumę SHA-256 f088c678037458451f7f4a65b87685ea75d33f4212951777c1200b97b52b55a5. Instalatora nie pobierałem. potwierdzone

Źródła: [changelog](https://github.com/telegramdesktop/tdesktop/blob/dev/changelog.txt),
[wydanie v7.5.0](https://github.com/telegramdesktop/tdesktop/releases/tag/v7.5.0),
[instalator Windows](https://github.com/telegramdesktop/tdesktop/releases/download/v7.5.0/td-setup-win-x64-7.5.0.exe)

## 2026-12-03

### OpenBot

OpenBot **0.82.0**, część: serwer i klient na komputer, w tym Windows. Changelog z 2.12.2026 podaje ten numer jako najnowszy. Wydanie v0.82.0 na GitHubie jest z 2.12.2026, 16:33 czasu warszawskiego, i nie jest przedpremierowe. Strona pobierania też podaje 0.82.0. Instalator Windows 64-bit to OpenBot-0.82.0-x64.exe, 246 226 160 bajtów. Serwer podaje datę zmiany tego pliku 2.12.2026, 16:32 czasu warszawskiego. Instalatora nie pobierałem i sumy nie liczyłem. Changelog telefonu, sprawdzony tego samego ranka, nadal kończy się na 1.4.15.1 z 1.12. Adres pobierania Androida nadal oddaje OpenBot-1.4.15.apk z wydania android-v1.4.15. Nowszego tagu Androida na GitHubie nie ma. Sklepu Google Play nie otwierałem. W tym wydaniu są też zmiany iPhone Live Activity i aplikacji Apple Watch. Tych części nie przepisuję. potwierdzone

Po tej aktualizacji logowania stron we wbudowanej przeglądarce zostają po restarcie OpenBota i po instalacji aktualizacji, więc zaplanowane rutyny mogą ich używać. Logowanie zostaje 30 dni od ostatniego odnowienia przez stronę albo krócej, gdy strona je kończy. Prywatne karty zapominają logowanie przy zamknięciu. Changelog każe zalogować się raz jeszcze po tej aktualizacji. potwierdzone

W panelu bocznym lokalnego agenta da się dodać terminal. To pełny terminal w katalogu agenta. Powłoka działa dalej po zamknięciu panelu i kończy się, gdy skasujesz agenta albo zamkniesz OpenBota. Kartę panelu, na przykład Terminal, Pliki albo Wątki, da się przeciągnąć: zmienić kolejność, przenieść do innej grupy albo na górę lub dół grupy, żeby ją rozdzielić. Przerywana strefa pokazuje, gdzie karta trafi. Panel ma najwyżej 3 grupy. Karta jest szeroka jak jej nazwa, do 140 px. potwierdzone

Jest eksperymentalna strona poczty na pasku stron. Włącza ją właściciel albo administrator w Server Settings > Experimental > Email. Da się podłączyć zwykłą skrzynkę IMAP i SMTP, na przykład Private Email, Gmail albo iCloud z hasłem aplikacji, Yahoo, Fastmail albo firmowy serwer. OpenBot sam znajduje ustawienia serwera z adresu, a da się je też wpisać. Da się czytać wątki, odpowiadać, pisać, gwiazdkować, archiwizować, przenosić, zakładać foldery i kolorowe tagi oraz trzymać pocztę nadawcy w folderze regułą. Na serwerze jest jedna skrzynka. Na podłączonym serwerze skrzynkę dodaje właściciel albo administrator, a każdy członek czyta i wysyła pocztę jak ze wspólnej skrzynki zespołu. Serwer musi mieć tę wersję. Listy folderów są trzymane w tle, także po restarcie, więc foldery otwierają się od razu, a zmiana w innym programie pocztowym widać bez odświeżania. Własne zmiany, w tym liczniki nieprzeczytanych, widać od razu. Cofnięcie przeniesienia albo archiwizacji wraca od razu. Po wysłaniu przez 5 sekund widać „Sent” i Undo: cofnięcie wraca list do edytora i nic nie idzie. Odpowiedź albo nowy list da się podyktować. Opcja czyszczenia dyktowania usuwa wypełniacze i poprawia interpunkcję. Wysyłka jest Enterem albo ⌘/Ctrl+Enter, jak w ustawieniach. Da się wysyłać z aliasu, a przy skrzynce catch-all z dowolnego adresu w domenie. potwierdzone

W kliencie web pole wiadomości ma mikrofon dyktowania. Tekst pisze model rozpoznawania mowy serwera. Domyślny model sam poznaje język, także rosyjski. Wcześniej w webie był tylko głos na żywo GPT, który czasem zapisywał mowę po angielsku. Serwer musi mieć 0.78.0 albo nowszy. Gdy rozpoznawania nie ustawiono, komunikat mówi, gdzie właściciel albo administrator wybiera model. Interfejs da się przełączyć na tajski, a strona openbot.run ma strony po tajsku. Chiński tradycyjny jest nowym językiem na komputerze i w webie. Przy języku „System default” komputer albo przeglądarka ustawione na chiński z Tajwanu, Hongkongu albo Makau pokazują chiński tradycyjny, a nie uproszczony. Wybrany wcześniej 简体中文 zostaje. Powiadomienia push używają nowego języka, gdy serwer ma tę wersję. potwierdzone

Właściciel i administrator ustawiają, ilu agentów może mieć serwer, od 1 do 500, w Server Settings › Agent defaults › Agents on this server. Domyślnie zostaje 100. Serwer musi mieć tę wersję. Powyżej 100 agentów starsza aplikacja nie połączy się, dopóki jej nie zaktualizujesz. To jest strona serwera ustawienia, o którym changelog telefonu 1.4.15.1 pisał 1.12. potwierdzone

Zużycie znowu pokazuje limity planu Gemini: okno 5-godzinne i tygodniowe modeli Gemini oraz modeli Claude i GPT na tym planie. OpenBot czyta je poleceniem `/usage` własnego CLI Antigravity, na co warunki Google teraz pozwalają. Na podłączonym serwerze serwer musi mieć tę wersję. Pula kont nie przerzuca już agentów między kontami Gemini, bo Google może zawiesić konta, które narzędzie przełącza samo. Każdy agent Gemini zostaje na koncie, które mu wskażesz. Włączona wcześniej pula Gemini nic już nie robi. potwierdzone

„Load remote content in chats” jest znowu włączone domyślnie. Strony agentów odpalają się od razu, a obrazki, ikony stron i diagramy w czatach ładują się bez klikania, jak przed 0.81.0. Jeśli to ustawienie było wyłączone, zostaje wyłączone. Właściciel i administrator wyłączają je w Server Settings > General > Privacy. Na podłączonym serwerze serwer musi mieć tę wersję. Wyciszony agent nie pokazuje liczby nieprzeczytanych. Jego odpowiedzi nie wchodzą do liczników folderów, karty Unread, filtra ani doku i nie zajmują miejsca w doku. W czacie zostają nieprzeczytane, a pytanie albo zatwierdzenie nadal widać. To samo jest w webie i na podłączonym serwerze. potwierdzone

W Marketplace jest aplikacja OpenPanel. Agenci mogą pytać o zdarzenia, sesje, profile, lejki, retencję i pulpity. Łączy się tokenem MCP klienta API OpenPanel. Właściciel i administratorzy podłączonego serwera ustawiają portfel krypto NEAR w Server settings › Vault › Crypto, na komputerze i w webie. Podpis kluczem dostępu otwiera się w przeglądarce ich komputera. Karty płatności w czacie tego serwera też działają. Serwer musi mieć tę wersję. W rozliczeniach, w menu każdego hostowanego serwera, jest „Change plan”. Większy plan zaczyna się od razu i płacisz tylko za dni, które zostały w okresie. Mniejszy plan zaczyna się przy odnowieniu, a dotychczasowy da się zatrzymać do tego czasu. Po zmianie na większy plan serwer przechodzi na maszynę tego planu, gdy nikt go nie używa. W tym czasie aplikacja pokazuje przenoszenie, z bieżącym krokiem i czasem. Czaty, agenci i pliki idą z serwerem. Da się przenieść od razu: „Move now” w oknie planu albo „Move to the bigger machine now” w menu serwera w rozliczeniach. potwierdzone

Serwer w tej wersji wysyła stan agentów do aktualizacji na żywo aplikacji Androida, gdy aplikacja jest w tle albo zamknięta, przez Firebase Cloud Messaging. Wysyła też aktualizacje zegarka Wear OS, żeby kafelek i komplikacja pokazały agentów, którzy czekają, wkrótce po tym, jak zaczną czekać. W trakcie rozmowy głosowej z agentem na telefonie serwer nie wysyła na ten telefon powiadomień o odpowiedziach tego agenta, bo rozmowa czyta je na głos. Pytania, zatwierdzenia i powiadomienia innych agentów nadal przychodzą. Gdy podglądy są włączone i mieszczą się w zapieczętowanym ładunku, powiadomienie telefonu ma zapieczętowany podgląd odpowiedzi i metadane wiadomości. Changelog Androida tego ranka nowego numeru nie dostał. potwierdzone

Changelog ma 25 ulepszeń i 209 poprawek. Z tych, które widać: na Linuksie, także Ubuntu 24.04 w kontenerze Proxmox, `sudo openbot` i polecenie instalacji z aplikacji znowu działają przy wysokim numerze gniazda. Wcześniej kończyły się tekstem „OpenBot does not answer”, choć OpenBot działał, a nowa instalacja nie łączyła się z kontem. Polecenie instalacji łączy serwer z kontem także wtedy, gdy `/usr/local/bin` nie jest w ścieżce poleceń. Sesja zdalnego pulpitu kończy się minutę po zamknięciu podglądu, który nie wraca. Wcześniej mogła zostać do 30 dni albo do restartu, a po czterech takich telefon pokazywał, że host ma już cztery aktywne sesje, i ponowienie nic nie dawało. Komputer albo serwer musi mieć tę wersję. Agent Grok używa logowania Grok, także gdy na komputerze jest zmienna `XAI_API_KEY`. Wcześniej każda tura kończyła się błędem usługi, choć Grok był połączony. Gdy wątek agenta czeka na odpowiedź albo zatwierdzenie, agent jest w „Needs you” na komputerze i w webie. Klik otwiera ten wątek. Agent, który zrobił kroki i skończył turę bez odpowiedzi, sam jedzie dalej, gdy praca nie jest skończona. Komunikat zostaje tylko wtedy, gdy nie jedzie. Na podłączonym serwerze serwer musi mieć tę wersję. Devin znowu się instaluje i aktualizuje. Wcześniej pobranie Devin 3000.15.14 nie przechodziło sprawdzenia instalacji, bo doszedł w nim nowy katalog. Na Windowsie agent z Computer Use może nacisnąć skrót w aplikacji takiej jak WhatsApp. OpenBot ma sterownik Computer Use 0.69.1. Podłączony serwer musi mieć tę wersję. Logowanie i zapisane sekrety na Windowsie zostają, gdy magazyn haseł Windowsa jest niedostępny. Wcześniej restart wylogowywał, a zdalny pulpit nie startował. Rutyna webhook przyjmuje treść do 512 KiB. Wcześniej limit był 64 KiB i Signal odmawiał większej treści kodem 413. Gdy dane zdarzenia mają ponad 60 000 znaków, agent dostaje początek i ścieżkę pliku na serwerze z całością. Serwer musi mieć tę wersję. Linie tempa na pierścieniach zużycia są domyślnie ukryte. Poza Europą ekran konfiguracji i logowania w webie nie pokazuje już „Help make OpenBot better”, a „Link analytics to my account” jest tam domyślnie włączone i da się je wyłączyć w ustawieniach. W Europejskim Obszarze Gospodarczym, Wielkiej Brytanii i Szwajcarii pole zostaje i startuje puste. Reszty poprawek nie przepisuję. potwierdzone

Sześć zmian bezpieczeństwa. Logowanie OpenBota kończy się po 180 dniach bez użycia. Usługa konta odrzuca sesję i zdejmuje ją z listy urządzeń. Każde użycie zaczyna te 180 dni od nowa. Na Windowsie lokalne serwery MCP i inne narzędzia startują z cross-spawn 7.1.2. Wcześniej spreparowane polecenie albo argument pliku wsadowego, na przykład `npx.cmd`, mogło uruchomić inne polecenia (GHSA-ghv9-86vm-4v8m). Połączenia WebSocket, także konektor WhatsApp, używają ws 8.23.0. Wcześniej druga strona mogła wysłać wiele pingów, a OpenBot odpowiadał na każdy i zajmował coraz więcej pamięci (GHSA-37g9-w4hg-h9qr). Kod logowania e-mailem ma co najmniej jedną cyfrę i jedną literę. Przekaźnik portfela odrzuca prośbę, która nazywa dwa portfele albo dwie płatności. Usługa konta sprawdza podpis pliku ikony umiejętności i obrazków zadania medialnego, nie tylko typ podany przez klienta. Wgrane awatary, loga serwerów, ikony umiejętności, obrazki agentów, karty i paczki umiejętności są podawane z polityką piaskownicy, więc przeglądarka nie uruchamia ich jako strony. potwierdzone

Źródła: [changelog OpenBot 0.82.0](https://openbot.run/changelog#v0-82-0),
[wydanie v0.82.0](https://github.com/nightly-labs/openbot/releases/tag/v0.82.0),
[instalator Windows](https://github.com/nightly-labs/openbot/releases/download/v0.82.0/OpenBot-0.82.0-x64.exe),
[pobieranie](https://openbot.run/download),
[changelog Androida 1.4.15.1](https://openbot.run/changelog?platform=mobile#mobile-v1-4-15-1),
[pobieranie Androida](https://openbot.run/download/android)

### Grok Bot

Grok Bot **1.7.0**, część: klient Windows i macOS. Pliki leżą na serwerze pobierania, ale serwer aktualizacji nadal podaje **1.6.0** jako bieżący. To samo zwraca zapytanie o kanały latest, insider, beta, prerelease, nightly i preview. Pytanie z numeru 1.6.0 nie zwraca nowszego pliku. Oficjalny changelog, sprawdzony 3.12.2026, kończy się na 1.6.0 z 1.12.2026 i nie ma sekcji 1.7.0. ExeAtlas, z datą odświeżenia 3.12.2026, nadal podaje 1.6.0 i nie publikuje sumy 1.7.0. OpenNavo i formuła Homebrew też zostają przy 1.6.0. Instalator Windows 64-bit to Grok_Bot_1.7.0_Setup.exe, 129 380 208 bajtów. Serwer podaje datę zmiany 3.12.2026, 05:28 czasu warszawskiego. Suma SHA-256 policzona 3.12.2026 z tego pliku to 731ccbc68698c620ac89db8513d7b1a385a8fe3521978b03092050241e79f314. W pliku package.json w środku jest numer 1.7.0. Paczka zip na Maca ma 146 405 466 bajtów, a obraz dmg 162 718 457 bajtów. Oba serwer datuje na 3.12.2026, 05:21 czasu warszawskiego. Obrazu dmg nie rozpakowywałem. Porównanie napisów jest z instalatora Windows, 1.7.0 wobec 1.6.0 o sumie 669dcd311c92c9d1ad7a1c82067304919e4f5e587817341165f2354df2e3ef46. Numer na laptopie nie był sprawdzany. W Google Play, sprawdzonym 3.12, jest nadal 1.28.0. Data przy wpisie to 1.12.2026, a „Co nowego” to tylko poprawki. potwierdzone

W tabeli flag doszło 33 pozycji. Wszystkie są domyślnie wyłączone. 37 pozycji zniknęło, w tym `apps_auto_publish_everywhere` i `apps_auto_publish_toggle`. Żadna wspólna flaga nie zmieniła wartości domyślnej. Nowe pliki `.cjs` to tylko tłumaczenia `kit-locales`. W angielskich napisach interfejsu doszło 260 fraz, a 110 zniknęło. Nowy napis może zostać niewidoczny, dopóki serwer go nie włączy, a aktualizator tej wersji jeszcze nie podaje. z kodu

Da się powiązać telefon i pisać do Bota przez iMessage albo RCS. Bot odpowiada tylko z numerów, które dopuścisz. Gdy wiadomość przyjdzie jako SMS, napis każe włączyć iMessage i wysłać ją jeszcze raz. Gdy konto Grok Build, które płaci za odpowiedź, ma nieopłaconą fakturę albo wyczerpany limit, Bot nie odpowiada na tekst i odsyła do rozliczeń albo planu. Kod powiązania da się wysłać na telefon przez iMessage albo RCS. z kodu

Da się zapisać własną umiejętność: lista kroków i kiedy Bot ma jej użyć. Jest napis, że umiejętności jeszcze nie ma, i że Bot przestanie używać wskazanej. Flaga `grok_bot_private_bot_own_skills` jest domyślnie wyłączona. Nie sprawdzałem, czy ekran jest włączony. z kodu

Administrator zespołu łączy SharePoint dla całego zespołu na stronie integracji. Gdy konfiguracja nie jest skończona, napis każe administratorowi ją dokończyć. SharePoint bez zespołu nie łączy się. z kodu

Gdy aplikacja albo rzecz jest w innym zespole, napis każe przełączyć zespół w Ustawieniach. Da się przenieść albo skopiować rzecz na zespół. z kodu

Program pyta, czy dane i rozmowy mogą iść do trenowania i ulepszania Grok Bota. Jest też dłuższy napis, że dane mogą poprawiać produkty, usługi i modele dla wszystkich, z odesłaniem do ustawień prywatności. Limit da się zresetować, zgadzając się na to użycie. Limit wydatków wpisuje się pełnymi dolarami i musi zostać poniżej podanego sufitu. z kodu

Strona pyta, zanim uruchomi rutynę albo użyje konektora. Gdy administrator wyłączył konektory dla stron, jest o tym napis. Narzędzie ustawione na „Needs approval” strona nie uruchomi. z kodu

W czacie da się anulować lot z wyceny zwrotu, która wygasa. Gdy linia nie poda żywej wyceny, Bot nie zgaduje kwoty i każe anulować na stronie linii. Anulować może tylko osoba, która rezerwowała. Da się zostawić rezerwację. z kodu

Rezerwacja może prosić o blokadę karty. Napis mówi, że dziś nic nie schodzi z konta. Autoryzować może tylko właściciel tego Bota. Płatność Linkiem w czacie prosi o potwierdzenie sumy słowem „yes”. z kodu

Sieć firmy może zablokować Grok Bota, także gdy komputer Bota jest zdrowy. Reset wtedy nic nie da. Połączenie wraca samo na VPN albo na sieci z listy. Czat zostaje, a ekranu komputera nie widać, dopóki sieć nie jest dozwolona. Flaga `grok_bot_network_block_notice` jest domyślnie wyłączona. Da się dopisać kolejny firmowy tailnet. Flaga `grok_bot_tailnet_active_team_only` też jest domyślnie wyłączona. z kodu

Zdjęcia z telefonu widać w Grok Bocie tylko na tym telefonie. Da się szukać plików i filtrować po typie, w tym Docs i Videos. Puste szukanie mówi, że nic nie pasuje. z kodu

Jest historia uruchomień rutyny i napis, że uruchomień jeszcze nie było. Gdy nie ma odpowiedzi, napis każe sprawdzić, czy rutyna i tak nie poszła, zanim puścisz ją drugi raz. z kodu

Da się dać Botowi zadanie i kazać mu robić zadania na aplikacjach i plikach innego komputera. Żeby dodać komputer, logujesz się na nim do Grok Bota. Gdy wszystkie zalogowane komputery są połączone, napis mówi właśnie to. z kodu

Publikowanie aplikacji ma nowe napisy: akceptacja regulaminu, przegląd bezpieczeństwa, baza, za którą się płaci, podgląd, który nie jest jeszcze na żywo, i adres, który jest zajęty albo niedozwolony. Gdy zespół wyłączył aplikacje albo plan ich nie obejmuje, jest o tym napis. z kodu

Cursor może założyć użytkownika Bota w Okta, z Tobą jako przełożonym. Po provisioningu Bot pojawia się na liście. Da się zapisać dane logowania, których Bot używa dla zespołu: wklejony token albo identyfikator i sekret klienta OAuth. Napis mówi, że są trzymane bezpiecznie i koledzy ich nie widzą. z kodu

Są też krótkie napisy o aktywnych użytkownikach dziennie, nowych i unikalnych, oraz o rejestracji u sprzedawcy. Nie przypisałem ich osobnego ekranu. z kodu

3.12, 05:34 czasu warszawskiego, blankspeaker pokazuje kartę 37 zmian z 1.6.0 na 1.7.0. Pisze, że to analiza stron trzecich i że może nie być dostępne. Stopka karty ma datę 2.12. Część pozycji ma znacznik „Not rolled out yet”: zgoda strony na rutynę albo konektor, umiejętności, sieci firmy, kod powiązania iMessage albo RCS, rutyna bez uruchomień, filtr typu oraz przeniesienie albo kopia na zespół. Reszta karty jest oznaczona jako nowa w stabilnej. Napisy o pisaniu z telefonu, SharePoint, blokadzie karty, historii uruchomień, tailnecie firmy, Okta, limicie wydatków, zdjęciach z telefonu i anulowaniu lotu przez rezerwującego są w angielskich napisach tego instalatora, jak wyżej. Frazy o skrzynce mailowej Bota, o podobnych produktach i o kopiowaniu tabeli albo arkusza jako Markdown albo HTML w nowych napisach nie znalazłem. zgłoszone

![Karta Grok Bot 1.7.0, 1/4: dane do trenowania, SharePoint, zmiana zespołu, tabele, pliki, umiejętności, publikowanie aplikacji, podgląd pliku i wycena anulowania lotu. Podpis @blankspeaker.](assets/grok-bot/31-2026-12-03-170-1.jpg)

![Karta Grok Bot 1.7.0, 2/4: pisanie z telefonu, nieprzeczytane, sieci firmy, kod iMessage albo RCS, blokada karty, skąd wzięło się miejsce, historia rutyny, zadania na innym komputerze. Podpis @blankspeaker.](assets/grok-bot/32-2026-12-03-170-2.jpg)

![Karta Grok Bot 1.7.0, 3/4: pliki zadania, zadanie dla Bota, krok zakupu, rutyna bez uruchomień, płatność Linkiem, firmowy tailnet, skrzynka Bota, dane logowania i użytkownik w Okta. Podpis @blankspeaker.](assets/grok-bot/33-2026-12-03-170-3.jpg)

![Karta Grok Bot 1.7.0, 4/4: rejestracja na wydarzenie, podobne produkty, zdjęcia z telefonu, limit wydatków, statystyki, szukanie plików, filtr typu, kopia na zespół i anulowanie lotu tylko przez rezerwującego. Podpis @blankspeaker.](assets/grok-bot/34-2026-12-03-170-4.jpg)

Osobny wpis z 3.12, 07:02 czasu warszawskiego, mówi, że testują własne umiejętności: kroki zapisujesz raz, mówisz, kiedy ich użyć, i dodajesz umiejętność do dowolnego Bota, a przy udostępnieniu Bota umiejętności idą z nim. To podgląd. Kroki i „kiedy użyć” są w napisach instalatora. Zdania, że umiejętność jedzie z udostępnionym Botem, w tym porównaniu nie znalazłem. zgłoszone

2.12, 16:36 czasu warszawskiego, blankspeaker pokazuje widżet Grok Bota na ekranie początkowym iPhone’a. W changelogu tego nie ma. To iOS, poza klientem Windows i macOS. zgłoszone

Źródła: [changelog](https://grok.com/product/bot/changelog),
[instalator Windows 1.7.0](https://downloads.cursor.com/grokbot/stable/win32-x64/1.7.0/Grok_Bot_1.7.0_Setup.exe),
[kanał Windows](https://api2.cursor.sh/updates/api/update/win32-x64/sand/0.0.0/stable),
[zip macOS](https://downloads.cursor.com/grokbot/stable/darwin-arm64/1.7.0/Grok_Bot_1.7.0.zip),
[dmg macOS](https://downloads.cursor.com/sand/stable/darwin-arm64/1.7.0/Grok_Bot_1.7.0.dmg),
[kanał macOS](https://api2.cursor.sh/updates/api/update/darwin-arm64/sand/0.0.0/stable),
[ExeAtlas](https://exeatlas.com/en/download/grok-bot/),
[OpenNavo](https://opennavo.com/apps/grok-bot/versions),
[Homebrew](https://github.com/Homebrew/homebrew-cask/blob/master/Casks/g/grok-bot.rb),
[Google Play](https://play.google.com/store/apps/details?id=ai.x.grok.bot),
[karta 1.7.0](https://x.com/blankspeaker/status/2128347209318170875),
[umiejętności](https://x.com/blankspeaker/status/2128369325019140153),
[widżet iPhone](https://x.com/blankspeaker/status/2128151313766875291)

### Visual Studio Code

Visual Studio Code **1.149.0**, część: klient Windows. To najnowsza stabilna wersja na stronie aktualizacji i w wydaniach na GitHubie, z 2.12.2026. Notatka wydania na GitHubie zawiera tylko odsyłacz do strony notatek. Wydanie nie jest przedpremierowe. GitHub podaje publikację 2.12.2026, 15:32 czasu warszawskiego. Instalator użytkownika 64-bit to VSCodeUserSetup-x64-1.149.0.exe, 283 018 928 bajtów. Serwer podaje datę zmiany tego pliku 2.12.2026, 01:00 czasu warszawskiego. Suma SHA-256 z pola kanału aktualizacji i z nagłówka przekierowania instalatora jest ta sama: 1fcc038f6d6828ff944fa41d81b16e576a13515a2bbda865fc36fcb1cce22bca. Commit tej kompilacji to fd90a6deb021003d28f232fd2199a70348aa3d28. Kanał stabilny podaje ten sam numer. Instalatora nie pobierałem. Numer na laptopie nie był sprawdzany. potwierdzone

Plik PDF otwiera się w podglądzie tylko do odczytu, zamiast komunikatu, że to plik binarny. Podgląd używa PDF.js i działa na komputerze oraz w VS Code w przeglądarce. Rozszerzenie, które samo otwiera PDF, nadal je otwiera. Da się szukać tekstem (Ctrl+F): trafienia są podświetlone i policzone. Ctrl+G skacze do strony po numerze albo etykiecie, a Ctrl+Shift+O do punktu spisu. Powiększenie jest w tytule edytora, na pasku stanu albo kółkiem z Ctrl. Da się zaznaczyć i skopiować tekst oraz iść za linkiem w dokumencie. Na macOS jest Cmd, z wyjątkiem Ctrl+G. Gdy plik zmieni się na dysku, podgląd wczytuje się ponownie i zostaje w tym samym miejscu. PDF otwarty ze zmian w kontroli wersji pokazuje obie wersje obok siebie. potwierdzone

Eksperymentalnie da się włączyć kolorowanie składni w WebAssembly (`editor.textMateWebAssembly`). Kolory zostają te same. Notatka mówi, że dla większości języków jest dwa do trzech razy szybsze i zużywa około połowy pamięci na stan każdej linii. Na wykresie JavaScript, 201 040 linii, schodzi z 9,0 s do 3,5 s. Stan linii tego pliku zajmuje 70 MB zamiast 130 MB. Po pokolorowaniu 123 plików w 58 językach proces zajmuje 446 MB zamiast 937 MB. Największy zysk na wykresie ma Rust (3,1 razy), najmniejszy CSS (1,3 razy). Ustawienie czyta się przy starcie okna i dotyczy wszystkich języków. Włącza się je i robi Developer: Reload Window. potwierdzone

![Czas kolorowania: WebAssembly wobec JavaScriptu. Rust 3,1 raza, JavaScript z 9,0 s do 3,5 s na 201 040 liniach.](assets/vscode/textmate-webassembly-speed.webp)

![Pamięć kolorowania: stan linii pliku JavaScript zajmuje 70 MB zamiast 130 MB.](assets/vscode/textmate-webassembly-memory.webp)

Eksperymentalnie da się rysować edytor kartą graficzną (`editor.experimentalGpuAcceleration` ustawione na `on`). Renderer jest w Ruście, skompilowany do WebAssembly, i rysuje edytor na GPU zamiast w drzewie strony. Otwarte edytory przełączają się od razu. Gdy renderer padnie, edytor wraca do dawnego rysowania do przeładowania okna. Notatka mówi, że zwykły plik nie musi być odczuwalnie inny: oba sposoby przewijały go w 120 klatkach na sekundę. Praca procesora spada o 27% przy zwykłym pliku i o 57% przy długich liniach bez zawijania. Przy oknie wypełnionym kodem jak na ekranie 5K, czcionce 10 px, białych znakach, prowadnicach nawiasów, podpowiedziach w linii i tysiącach trafień szukania, przeciąganie paska przewijania spada w dawnym rysowaniu do 68 klatek, a na GPU zostaje 115. Przy głównym wątku spowolnionym cztery razy jest to 43 wobec 114. Pomiary są z MacBooka Pro (M5 Pro, 120 Hz). potwierdzone

Sesja agenta w Dev Container dostaje konfigurację Git, dane logowania oraz agentów SSH i GPG, więc agent może wypychać zmiany, sięgać do prywatnych repozytoriów i podpisywać commity bez ponownego logowania (`chat.agentHost.devContainer.credentialForwarding.enabled`). Sesja z piaskownicą terminala dostaje tylko nazwę i e-mail Git. Z menu … widoku czatu da się wybrać Open in Agents Window i ciągnąć bieżący czat, zamiast zaczynać nowy. Eksperymentalne `chat.agentHost.devContainer.discovery.enabled` dopisuje takie czaty do listy w oknie agentów. Na Windowsie kontener w oknie agentów może iść przez kontenery WSL (`wslc`, WSL 2.9.3 albo nowszy) zamiast Dockera. Ustawienie `chat.agentHost.devContainer.containerEngine`: `wslc` wymusza WSL, `ask` pyta, gdy są oba. Bez Dockera używane są kontenery WSL. To eksperyment. potwierdzone

W oknie agentów zestaw zmian Branch Changes porównuje pracę sesji z gałęzią bazową zapisaną na starcie. Da się wybrać inną: lista zestawu w widoku zmian, wiersz Branch, ikona ołówka. potwierdzone

Gdy kilka sesji stoi obok siebie, da się je układać klawiaturą, tymi samymi skrótami co grupy edytorów. Ctrl+K i strzałka zamienia sesję z sąsiednią. Ctrl+K, Shift i strzałka przesuwa ją i zmienia układ. Ctrl+K, a potem = wyrównuje rozmiar, także grup edytorów. Ctrl+K Ctrl+M rozciąga jedną sesję na całość, drugie naciśnięcie wraca. Da się też przeciągnąć sesję za tytuł na inną, żeby je zamienić. `sessions.splitSizing` ustawione na `distribute` trzyma równy rozmiar przy otwieraniu i zamykaniu. Na macOS jest Cmd zamiast Ctrl. potwierdzone

Eksperymentalnie da się dodać komentarz do pull requesta z okna agentów, bez przechodzenia na GitHub. Trzeba włączyć `chat.experimental.agentsWindowPRComments` i `chat.experimental.agentsWindowEditorComments`. Komentarz stawia się na linii diffa, a Add PR Comment wysyła go do pull requesta, zamiast do agenta. potwierdzone

![Komentarz na linii zmiany w oknie agentów. Przyciski Add PR Comment i Add Feedback.](assets/vscode/pr-comment-in-agents-window.webp)

W widoku zmian da się oddzielić pliki testów od reszty. Polecenie Separate Test Files jest w menu Toggle Details, w podmenu Files View i w menu tytułu widoku Changes. Pasujące pliki wchodzą w zwijaną sekcję Test Files, z licznikiem. W sesji na kilku repozytoriach grupowanie jest w każdym repozytorium. Diff wielu plików układa testy za plikami źródłowymi. Wzorce domyślne w `sessions.changes.testFilePatterns` obejmują typowe testy TypeScript, JavaScript, Pythona, Go, Rusta, C, C++, Ruby, C#, Javy, Kotlina, PHP, Swifta i zwykłe katalogi testów. Format jest jak w `files.exclude`: da się dopisać własny wzorzec albo wyłączyć domyślny wartością `false`. potwierdzone

Eksperymentalnie da się zakładać i prowadzić routery modeli bez pliku YAML (`chat.copilot.modelRouter.enabled`). W wyborze modelu jest karta Routers: da się wybrać router, zobaczyć jego trasy albo wybrać New Router bez wychodzenia z czatu. Szukanie znajduje routery razem z modelami. Żeby nowy czat startował na routerze, `chat.defaultModel` ustawia się na `model-router:` i nazwę pliku routera bez `.model-router.yaml`, na przykład `model-router:daily-driver`. Polecenie Chat: Manage Language Models ma kartę Model Routers. Add Router otwiera formularz: nazwa, opis i dla każdej trasy model, kiedy jej użyć oraz opcjonalna wskazówka dla agenta. Z tej listy da się włączyć Route switching, czyli przejście czatu na inną trasę, gdy praca wyraźnie się zmienia, albo poprawić router przez Edit with AI. Linia nad odpowiedzią mówi, którą trasę i model router wybrał. Jej klik otwiera decyzje obok czatu: oferowane trasy, oceny, co poszło razem z wiadomością i ile trwała decyzja. potwierdzone

![Formularz nowego routera modeli: nazwa, opis i ustawienia tras.](assets/vscode/model-router-form.webp)

W sesjach harnessu Copilot przegląd `/security-review` może dodatkowo szukać danych logowania bez znanego formatu tokenu, na przykład haseł. Włącza to `chat.copilot.securityReview.secretDetection.enabled`. Ustawienie dotyczy nowych i wznawianych sesji i wymaga, żeby organizacja pozwalała na funkcje podglądu. Skan jest wyłączony domyślnie i zużywa kredyty AI w jednostce Secret Protection AI Credit. To podgląd. potwierdzone

Gdy agent długo pracuje, na dole odpowiedzi widać czas pracy i tokeny wyjściowe po komunikacie postępu. Czas nie liczy czekania na potwierdzenie. `chat.responseStats` ustawia, gdzie to widać: po komunikacie (`progressWithMessage`, domyślne), zamiast komunikatu (`progress`), przy tytule czatu (`title`) albo wcale (`off`). `chat.responseStatsTokens`: `speed` pokazuje tempo ostatniego wywołania modelu w tokenach na sekundę (domyślne w stabilnej wersji), a `count` liczbę tokenów odpowiedzi (domyślne w Insiders). Tempo widać tylko wtedy, gdy agent podaje czas wywołania modelu. To eksperyment. potwierdzone

Kartę wbudowanej przeglądarki da się zduplikować: prawy przycisk na karcie i Duplicate Tab otwiera tę samą stronę w nowej karcie obok. potwierdzone

Na Linuksie w sesji Wayland skróty biorą układ klawiatury z kompozytora, a nie z XWayland, który często zgłaszał układ amerykański albo wcześniejszy. Na francuskim AZERTY Ctrl+Z znowu cofa, zamiast zamykać edytor. Na Programmer Dvorak skrót terminala nie powiększa już widoku. Menu i edytor skrótów pokazują znaki tego układu. Zmiana układu w trakcie pracy, na przykład z francuskiego na niemiecki, działa bez restartu. Dotyczy mapy z jednym układem. Mapa z kilkoma, na przykład `us,ru`, nadal jest czytana z XWayland. GNOME dopisuje układ języka systemu, więc na GNOME działa to, gdy układ jest taki jak język systemu. Powrót do XWayland: `keyboard.waylandKeymap` na `false` i restart VS Code. Samo przeładowanie okna nie wystarcza. potwierdzone

W tym wydaniu nie ma nowych wycofań. W nadchodzących zostaje zapis, że lokalny harness jest już wycofany i ma zniknąć w lutym 2027. To samo było w notatkach 1.148. potwierdzone

Źródła: [notatki 1.149](https://code.visualstudio.com/updates/v1_149),
[wydanie 1.149.0](https://github.com/microsoft/vscode/releases/tag/1.149.0),
[instalator Windows](https://update.code.visualstudio.com/1.149.0/win32-x64-user/stable),
[kanał aktualizacji](https://update.code.visualstudio.com/api/update/win32-x64-user/stable/latest),
[Dev Containers](https://code.visualstudio.com/docs/agents/run/dev-containers),
[wykrywanie sekretów](https://docs.github.com/code-security/concepts/secret-security/secret-scanning),
[wycofanie lokalnego harnessu](https://code.visualstudio.com/updates/v1_146#_copilot-harness-and-deprecation-of-the-local-harness)

### Tailscale

Tailscale **1.106.3**, część: klient Windows. To najnowsze stabilne wydanie, z 2.12.2026. Notatki z tego dnia mówią, że 1.106.0, 1.106.1 i 1.106.2 były kandydatami tylko do testów. Kanał stabilny podaje 1.106.3 jako najnowszy. Wydanie v1.106.3 na GitHubie jest z 2.12.2026, 23:29 UTC, czyli 3.12.2026, 00:29 czasu warszawskiego, i nie jest oznaczone jako przedpremierowe. Instalator Windowsa to tailscale-setup-1.106.3.exe, 1 105 968 bajtów. Serwer podaje datę zmiany 2.12.2026, 23:55 czasu warszawskiego. Suma SHA-256 z pliku .sha256 i policzona 3.12.2026 z tego pliku jest ta sama: 45b092afd6455d1286d91797c12539e90bd5716ea65c4b8394208f71dde22b96. Wersji na laptopie i Kanciapku nie czytano. potwierdzone

Na 64-bitowym Windowsie 10 od wersji 1903, gdy włączone jest side loading, jest tryb okienkowy (beta). Na komputerach, które się kwalifikują, instaluje się domyślnie. Zasada HideWindowedUI ustawiona na true chowa ten interfejs. Zostaje klasyczna ikona w zasobniku. Strona zasad podaje, że HideWindowedUI doszło w 1.106.3. potwierdzone

W trybie okienkowym na Windowsie widać ostrzeżenia i powiadomienia o stanie urządzenia. Zasada HiddenNetworkDevices ukrywa wybrane kategorie urządzeń w kliencie: własne, cudze albo otagowane. Gdy wybrane są wszystkie trzy, listy urządzeń nie ma i nie da się znaleźć urządzenia w sieci. Na Windowsie ta zasada doszła w 1.106.3. Wcześniej była na Androidzie, iOS i macOS. potwierdzone

Uścisk WireGuard między obsługiwanymi urządzeniami używa ML-KEM-768 (Noise IKhfs). Chroni przed atakiem „zbierz teraz, odszyfruj później”. potwierdzone

Na Microsoft Azure klient sam generuje tokeny ID do logowania federacją tożsamości obciążenia. Flaga `auth-exchange-attempts` w `tailscale up` ustawia, ile razy powtórzyć wymianę tokenu tej federacji albo klienta OAuth. potwierdzone

Logi klienta po przerwie sieci znowu się wysyłają bez restartu Tailscale. `tailscale status` nie pokazuje już na chwilę nieistotnych ostrzeżeń przy starcie. Na Windowsie `tailscale status` znowu mówi, że jest nowsza wersja. Nieudany restart okna przy aktualizacji nie cofa już całej aktualizacji. Gdy inny proces, na przykład usługa DNS Client, trzyma plik hosts, Tailscale nie zostawia już trwałego ostrzeżenia, że nie nałożył DNS. Zmiana pliku hosts rzadziej przeładowuje go w tej usłudze. Zasady wpisane wprost w rejestrze, a nie przez zasady grupy albo MDM, działają bez restartu usługi. Wcześniej `tailscale syspolicy reload` je zgłaszał, ale nie stosował. Połączenia wychodzące, także DNS-over-HTTPS do resolverów w górze, startują szybciej przy wielu trasach albo interfejsach i mniej obciążają usługę DNS Client. Menu w zasobniku od razu pokazuje zmianę zasady AlwaysOn.Enabled, bez restartu klienta. Klient nie wygląda już na rozłączonego tuż po starcie, gdy wymuszona jest AlwaysOn.OverrideWithReason, a wcześniej rozłączenie było z podaniem powodu. potwierdzone

Na Linuksie przepustowość rośnie, gdy Tailscale rozmawia z wieloma urządzeniami naraz, a `tailscale status` znowu mówi, że jest nowsza wersja. Ten sam dzień changelogu opisuje też macOS, iOS, tvOS i Androida. Tych części nie przepisuję. potwierdzone

Źródła: [changelog 2.12.2026](https://tailscale.com/changelog/#2026-12-02),
[wydanie v1.106.3](https://github.com/tailscale/tailscale/releases/tag/v1.106.3),
[kanał stabilny](https://pkgs.tailscale.com/stable/),
[instalator Windows](https://pkgs.tailscale.com/stable/tailscale-setup-1.106.3.exe),
[suma pliku](https://pkgs.tailscale.com/stable/tailscale-setup-1.106.3.exe.sha256),
[HideWindowedUI](https://tailscale.com/docs/features/tailscale-system-policies#hide-the-new-windows-ui),
[HiddenNetworkDevices](https://tailscale.com/docs/features/tailscale-system-policies#hide-network-devices)

### Strata

Strata **0.2.24**, część: klient Windows. To najnowsze stabilne wydanie, z 2.12.2026. Program i Terminal są w 0.2.24. Control i każdy silnik, Qwen i Inkling na każdym zapleczu, są w 0.1.72. Silnik Hy4 dla plików `.strata` zostaje przy 0.1.67, więc nic się dla niego nie ściąga. Aktualizacja w programie proponuje 0.2.24, a przerwane pobieranie da się wznowić. W Terminalu robi to `strata update`. Klon repozytorium na Windowsie aktualizuje `UPDATE.bat`. Instalator to Strata-0.2.24-windows-x64-setup.exe, 102 365 944 bajtów. Suma SHA-256 z pliku SHA256SUMS tego wydania to a944aa9b775039f8fac02b82228a5f9fa6f7d3c9f5ba189bb8e1125fbeae8e5e. Wersji na Kanciapku nie czytano: endpoint health jej nie podaje. potwierdzone

Program ma nowy wygląd, nazwany Liquid Glass. Jest Harness z pamięcią, która zostaje między czatami, przeglądarka i użycie komputera do zadań agenta, tablica zadań, lista etapów i bieżące tok/s w czacie. Dochodzi dziesięć języków i powłoka Tauri. Ustawienia zostawiają aktywny silnik i jeden poprzedni. Starsze silniki są usuwane. Modele, czaty i ustawienia zostają. potwierdzone

Zarchiwizowany czat jest trzymany 7 dni od archiwizacji. Czat zarchiwizowany przed tą aktualizacją jest trzymany 7 dni od pierwszego startu 0.2.24. Potem taki czat jest kasowany. potwierdzone

Na karcie NVIDIA da się z terminala uruchomić Hy4-Flash 220B w plikach GGUF opublikowanych przez AngelSlim, Q4_K_M z MTP, dwa pliki, 165 GB. Polecenie to `strata launch --family hy4-flash --model-path` i ścieżka pierwszego pliku. Domyślny kontekst to 128K. Pełny model potrzebuje około 128 GB wolnej pamięci RAM. Wariant z 25% ekspertów obciętych potrzebuje mniej. Program sprawdza wskazane pliki i pokazuje to polecenie. Sam modelu w tym wydaniu nie startuje. Nie ma tego w paczce Windows CUDA 12, na AMD, Intel, Mac ani w paczce Spark. Start z starszej wersji zatrzymuje `strata launch --stop`. potwierdzone

Na kartach NVIDIA pamięć kluczy i wartości Inkling 2 Mini jest domyślnie w FP8 (`--kv auto`) i jest o połowę mniejsza. Na RTX 5070 12 GB pod Windowsem, plik SQ-20 v2, dekodowanie dokumentu 4K idzie z 37,5 do 46,3 tok/s, a promptu kodu z 50,5 do 60,5 tok/s. Na RTX A6000, bez sprzętowego FP8, dekodowanie jest o 0,9% do 2,3% wolniejsze. AMD, Mac i Intel zostają przy FP16. Przy 16 żądaniach naraz na AMD i Intel zostaje FP8, jak wcześniej. `--kv fp16` daje te same odpowiedzi co 0.2.23. `--kv fp8` wymusza FP8. Linia startu mówi, który typ wybrano. Domyślne FP8 zmienia tekst odpowiedzi. potwierdzone

Długi prompt na karcie z mało wolnej pamięci wideo rośnie przez wirtualną pamięć CUDA, bez kopiowania. Kontekst jest ustawiany na to, co karta pomieści po załadowaniu szkicownika. `--kv-prealloc` mapuje cały kontekst na starcie. Gdy karta nie pomieści promptu, żądanie jest odrzucane i podana jest liczba tokenów, które się mieszczą. Sprawdzone na Windowsie z RTX 5070. Tekst odpowiedzi różni się od 0.2.23 od 12. tokenu. Na kartach RTX 50 z 16 GB, czyli 5060 Ti, 5070 Ti i 5080, tryb szybki jest odrzucany przed planem pamięci, więc SQ-15 na dokumentach nie wchodzi już w wolną ścieżkę. potwierdzone

Na Radeonie AI PRO R9700 czytanie promptu dokumentu 4K, plik SQ-15, idzie z 2 234 do 3 773 tok/s, a odpowiedzi przy domyślnych ustawieniach są te same co w 0.2.23. Opcjonalny `--fast-kernels` (`STRATA_INK_FAST_KERNELS=1`) przyspiesza dekodowanie o 23% do 55%, a odpowiedzi lekko się różnią. potwierdzone

Dla silników Qwen jest `--deterministic` (`STRATA_DETERMINISTIC=1`): ten sam prompt daje tę samą odpowiedź w każdym uruchomieniu. Domyślnie wyłączone. Dekodowanie jest około 2% wolniejsze. Przy dwóch slotach żądań i poziomie myślenia innym niż domyślny kolejne żądanie używa ponownie promptu czatu, zamiast czytać go od nowa. W przykładzie z notatek pierwszy token wraca po 0,8 s zamiast po 6,6 s. Terminal wymienia presety Inkling jako wbudowane. Preset UD-Q8_K_XL nie jest już odrzucany jako DeepSeek. potwierdzone

Na kartach RTX 50 notatki każą zaktualizować sterownik NVIDIA do 580 albo nowszego, żeby Strata zainstalowała silnik CUDA 13. Paczka CUDA 12, dla sterowników 576 do 579, jest na Inkling na RTX 5070 wolniejsza: kod z 73,5 do 67,1 tok/s, dokument 4K z 56,6 do 49,9 tok/s. Odpowiedzi są te same. Pliki IQ3_S GGUF Inkling na RTX 50 dają inny tekst niż 0.2.23, bo szybka ścieżka tej serii nie jest w tym wydaniu używana dla plików GGUF. Prędkość jest w granicach 4% wobec 0.2.23 na RTX 5070. Plików SQ to nie dotyczy. Silnika Hy4-Flash na Windowsie nie uruchamiano z modelem przed wydaniem. Przeszedł tylko sprawdzenie paczki. Instalator Windowsa puszczono w profilu testowym: samotest, pierwszy start, wczytanie modelu i zadanie agenta z przeglądarką. Nie był to czysty komputer. potwierdzone

Źródła: [wydanie v0.2.24](https://github.com/Niko1221/Strata/releases/tag/v0.2.24),
[długi prompt](https://github.com/Niko1221/Strata/issues/6770),
[presety Inkling](https://github.com/Niko1221/Strata/pull/7533),
[preset UD-Q8_K_XL](https://github.com/Niko1221/Strata/pull/7042),
[instalator Windows](https://github.com/Niko1221/Strata/releases/download/v0.2.24/Strata-0.2.24-windows-x64-setup.exe),
[suma pliku](https://github.com/Niko1221/Strata/releases/download/v0.2.24/SHA256SUMS.txt)

## 2026-12-02

### OpenBot

OpenBot Mobile **1.4.15.1**, część: klient Android. Changelog telefonu z 1.12.2026 podaje ten numer jako najnowszy. Znaczniki przy wpisie to Latest, iOS i Android. Nie ma „In review”. Serwer i klient na komputer zostają przy 0.81.3 z 30.11. Adres pobierania Androida nadal oddaje plik OpenBot-1.4.15.apk z wydania android-v1.4.15. Tagu android-v1.4.15.1 na GitHubie nie ma. Sklepu Google Play nie otwierałem.

W czacie widać, gdy agent zatrzymał się przed końcem prośby, i jest przycisk „Keep working”: wysyła wiadomość, żeby jechał dalej od miejsca przerwania. Właściciel i administrator ustawiają w ustawieniach serwera, ilu agentów serwer może mieć, od 1 do 500. Serwer musi mieć nową wersję OpenBota. Powyżej 100 agentów starsza aplikacja nie połączy się z tym serwerem, dopóki jej nie zaktualizujesz. Lista serwerów, profil i kredyty odświeżają się od razu, gdy zmienią się na innym urządzeniu. Aplikacja pokazuje serwer jako offline, gdy usługa konta zgłosi, że host zszedł, i po jego powrocie łączy się w mniej niż sekundę. Do tego serwer też musi mieć nową wersję. Gdy czytasz czat z agentem, powiadomienia tego czatu schodzą z listy powiadomień telefonu. Wcześniej na Androidzie zostawały i się piętrzyły. Powiadomienia innych agentów, rutyn i wątków bocznych zostają. Limity planu nazywają trzy wiersze zużycia Cursora „Total”, „Cursor models” i „Other models”, jak na komputerze. Logowanie aplikacji MCP albo dostawcy rozpoczęte na telefonie idzie dalej po powrocie z przeglądarki i urywa się dopiero, gdy serwer zostaje nieosiągalny przez 60 sekund przy otwartej aplikacji. Plik stuknięty w czacie pobiera się sam po powrocie do aplikacji albo połączenia i otwiera udostępnianie. Wyłączony własny serwer MCP zostaje w Marketplace jako zainstalowany. Gdy strona odmawia logowania z serwera, karta nie pokazuje już „I'm done”: każe zalogować się w aplikacji OpenBot na komputerze i zamyka się sama po tym logowaniu. Lista modeli pokazuje modele wszystkich kont w puli. Serwer musi mieć nową wersję. Po restarcie albo aktualizacji serwera da się znowu skrócić kontekst istniejącego czatu. Do następnej odpowiedzi menu pokazuje „Context size not known yet”. Sekcji Live Activity i Dynamic Island nie przepisuję: to iOS. potwierdzone

Źródła: [changelog Androida 1.4.15.1](https://openbot.run/changelog?platform=mobile#mobile-v1-4-15-1),
[pobieranie Androida](https://openbot.run/download/android) (plik nadal 1.4.15)

![Changelog 1.4.15.1 z 1.12. Znaczniki Latest, iOS i Android. Sekcja New zaczyna się od przycisku Keep working.](assets/openbot/02-2026-12-02-mobile-1-4-15-1.png)

### Grok Bot

Grok Bot **1.6.0**, część: klient Windows i macOS. Serwer aktualizacji podaje ten numer jako bieżący dla Windows (x64) i dla Maca z Apple silicon (paczka zip). Oficjalny changelog, sprawdzony 2.12.2026, ma sekcję 1.6.0 z 1.12.2026 pod tytułem o stabilniejszych rutynach i rozmowach głosowych. Ta sekcja obejmuje **1.5.0**. Osobnego nagłówka 1.5.0 na stronie nie ma. Wczorajszy wpis mówił, że changelog kończy się na 1.3.0. Dziś jest też pełna sekcja **1.4.0** z 30.11.2026. Instalator Windows 64-bit to Grok_Bot_1.6.0_Setup.exe, 129 092 256 bajtów. Serwer podaje datę zmiany 1.12.2026, 17:35 czasu warszawskiego. Suma SHA-256 policzona 2.12.2026 z tego pliku to 669dcd311c92c9d1ad7a1c82067304919e4f5e587817341165f2354df2e3ef46 i jest taka sama jak na ExeAtlas. Na serwerze jest też instalator 1.5.0, 129 102 088 bajtów, z datą zmiany 1.12.2026, 10:21 czasu warszawskiego. Kanał stabilny już go nie podaje. Tego pliku nie rozpakowywałem. Paczka zip na Maca ma 145 965 758 bajtów, a obraz dmg 162 150 655 bajtów. Oba serwer datuje na 1.12.2026, 17:35 czasu warszawskiego. Formuła Homebrew też jest przy 1.6.0. Sum z tej formuły nie liczyłem ponownie. Obrazu dmg nie rozpakowywałem. Porównanie napisów jest z instalatora Windows, 1.6.0 wobec 1.4.0. Numer na laptopie nie był sprawdzany. potwierdzone

Gdy wyzwalacz Gmaila w rutynie nie może czytać poczty, Bot prosi o połączenie Gmaila albo przenosi rutynę na obserwację albo na harmonogram, który pocztę sprawdza. potwierdzone

Suwak szybkości w ustawieniach Bota i w trakcie rozmowy staje co ćwierć, od 0,5× do 2×. Niewybrana karta głosu ma lżejszą obwódkę. potwierdzone

W rozmowie prośba, żeby zostawić w czacie tekst, kod albo szkic, ląduje w czacie, a na głos jest tylko potwierdzenie. Bot odpowiada w pierwszej osobie. potwierdzone

Po rozmowie Bot może w głównym czacie odczytać, co zostało powiedziane, także ze środka długiej rozmowy. potwierdzone

Gdy Bot zapisuje obserwację podłączonej aplikacji albo strony, mówi, co obserwuje, i nie podaje, jak często sprawdza. potwierdzone

Łączenie Google Docs, Arkuszy albo Prezentacji pyta też o e-mail konta. Odznaczenie własnego uprawnienia tego produktu jest odrzucane, z prośbą o połączenie jeszcze raz. potwierdzone

Nagłówek bezpiecznego formularza nazywa to, co trzyma, na przykład kartę płatniczą, a nie sprzedawcę. potwierdzone

Prognoza deszczu trzyma opad każdego dnia w jednej linii i rysuje szansę deszczu godzinami. Karty arkusza w podglądzie siedzą równo w pasku narzędzi. potwierdzone

Menu konta mówi „Wyloguj”. Okno O programie pokazuje politykę prywatności, regulamin i regulamin Grok Bota razem z resztą okna. Podzielone przyciski mają jaśniejszy separator. Gdy listy aplikacji nie da się wczytać, okno zostawia tytuł i daje „Spróbuj ponownie”. potwierdzone

Rutyna, której strona zostaje zablokowana, pauzuje się i o tym mówi. Jej inne źródła dalej zgłaszają zmiany. Zmiana, która wpadnie w czasie przerwy, jest zgłoszona raz, gdy przerwa się skończy. potwierdzone

Rutyna zapisana na osobistym Bocie sprawdza podłączone aplikacje w zespole, w którym ją zapisano. Niedokończona, albo taka, która przez dzień nic nie czyta, pauzuje się i o tym mówi. Ta sama rutyna udostępniona zespołowi wyłącza się, a Bot mówi o tym w czacie właściciela. potwierdzone

Poproszony o listę rutyn, Bot je wymienia, zamiast odpowiadać z pamięci. potwierdzone

Gdy zapisana karta była zatwierdzona, a sumy kasy nie da się potwierdzić, Bot mówi, że nic nie zostało zapłacone ani złożone i że można nacisnąć Pay. Raport, który wspomina portfel, nie dokleja już do karty zakupu linii o dokończeniu w aplikacji. potwierdzone

Szukanie produktów pomija oferty bez strony produktu. Przy przenosinach pobytu Bot trzyma rezerwację, którą już masz, aż zamiennik jest potwierdzony w sumie, którą zatwierdziłeś. potwierdzone

Przy włączonym „Route traffic through this computer” wygasły token jest wymieniany i sieć komputera wraca sama. Gdy administrator zablokował to ustawienie, Bot mówi, że decyduje administrator. potwierdzone

Komputer Bota dalej się uruchamia dla konta, które dopiero powstało. Gdy łącze z komputerem spadnie, Bot bezczynny na serwerze jest w czacie i na pasku bezczynny, a nie wciąż pracujący. potwierdzone

Link w czacie pokazuje tytuł strony właściwymi znakami, także gdy strona deklaruje starsze kodowanie. Czat z jedną bardzo długą linią bez przerwy otwiera się bez postoju, a pierwszy blok kodu trzyma szerokość od pierwszej klatki. potwierdzone

Przy szukaniu starych czatów Bot znajduje krótkie słowa po chińsku, japońsku i koreańsku. Stara karta, którą czyta, zachowuje więcej z opcji, którą wybrałeś. potwierdzone

Prośba o wyłączenie szkiców wskazuje „Disable drafts for Bot” w menu obok Wyślij. Bot założony przez innego Bota pojawia się na pasku od razu. Czat za długi, żeby Bot mógł go ciągnąć, staje w tym miejscu, zamiast puszczać całą turę od nowa. potwierdzone

Notatki **1.4.0**, część: klient i konto, opublikowane na tej samej stronie. Rutyna może ruszyć, gdy przyjdzie zdarzenie, na przykład mail od potencjalnego klienta, alert Sentry w Slacku albo nowy pull request, więc Bot odpowiada wtedy, a nie przy następnym sprawdzeniu. Od razu da się wyzwalać ze Slacka, GitHuba, Origina, Microsoft Teams, Linear, Sentry, PagerDuty, Gmaila, własnej skrzynki Bota i z webhooków. Filtr puszcza rutynę tylko przy podanych warunkach. Taka rutyna chodzi tylko wtedy, gdy zdarzenie przyjdzie, i nie zużywa kredytów na puste sprawdzenia harmonogramu. potwierdzone

Rutyna, której pozwolisz, może dokończyć zakup do ustawionego limitu albo zostawić kartę zamówienia do zapłaty. W wierszu rutyny jest przycisk „Let this routine buy”. Karta pokazuje, którą zapisaną kartą rutyna płaci, i pozwala ją zmienić. Gdy pozwolenie się skończy, jest „Renew purchase permission”. Ustawia się to kartą w czacie, z maksymalną ceną, Allow i Stop. Wysyłka idzie tylko na zapisany adres w Vault. Ta sama rzecz może być kupiona w innym dozwolonym sklepie. Wczorajszy wpis miał węższy napis o jednym zakupie z kodu instalatora 1.4.0. To jest opis z changelogu. potwierdzone

Karty zakupów i strony produktów pokazują okazje znalezione przez Grok Bota, z wcześniejszą ceną przekreśloną. Płomyk przy cenie otwiera warunki okazji. Da się zapłacić kartą, której jeszcze nie zapisano, przez kartę zamówienia. Strona sklepu otwarta z karty zakupów ma „Copy link”. Produkty znalezione przez pomocnika mogą wypełnić kartę zakupów. potwierdzone

Bot może wysłać na Slacka notatkę głosową jako plik audio i sprawdzić, czy ktoś z zespołu jest aktywny, czy nieobecny. Bot z własną tożsamością na Slacku odpowiada w wątku, w którym go wspomniano. potwierdzone

Da się poprosić Bota o wypisanie ze stron brokerów danych. Potwierdza strony i oznacza każdą jako Done, Waiting albo Blocked. Gdy strona go blokuje, pokazuje ekran. potwierdzone

Bot może wymienić wszystkie rutyny, także te na innych Botach. Osoba zarządzająca może z czatu pobrać, wstrzymać albo usunąć osobistą rutynę członka. Po sprzątaniu skrzynki Bot proponuje sprawdzać ją co miesiąc. potwierdzone

W trakcie rozmowy zamknięcie szybkiego czatu zostawia małą pigułkę z wyciszeniem, rozłączeniem i „Expand chat”. Zweryfikowany numer dzwoniącego wygasa po 30 dniach. Po rozmowie z numeru tymczasowego Bot raz proponuje ustawienie własnego. Przed rozmową zbiera potrzebne dane, na przykład bony albo kredyty, a w rozmowie przekazuje odpowiedzi własnymi słowami. Numer da się zweryfikować albo usunąć kartą. potwierdzone

Gdy pole udostępnienia jest puste, „Share this Bot” proponuje grupy, najpierw zespół i organizację Bota, potem osoby. Udostępnienie, które złamałoby ograniczenie dostępu, jest odrzucane z podanym powodem. potwierdzone

Przy łączeniu Google Docs, Arkuszy albo Prezentacji Bot najpierw proponuje Google Drive. Publiczne profile i strony firm na LinkedIn czyta bez logowania. potwierdzone

Prawy przycisk na pasku bocznym daje „Create section”. Otwartego Bota da się oznaczyć jako nieprzeczytanego albo przeczytanego z wyszukiwania albo skrótem. potwierdzone

Gdy agenci są na innym Twoim koncie, nad polem wiadomości jest pasek „Merge accounts”. Przy pierwszym uruchomieniu na komputerze konta służbowe są pytane, nad czym będą pracować najczęściej. potwierdzone

„Invite teammates” otwiera okno w aplikacji i mówi, czemu konto nie może zapraszać. Członek, który dodaje wtyczkę, dostaje informację, że administrator może dodać ją całemu zespołowi. potwierdzone

Na okresie próbnym obok limitu tygodniowego widać „Trial usage”. Da się dalej wysyłać, dopóki zostają kredyty próbne. potwierdzone

Pomocnicy zadań mogą sami sprawdzić pogodę oraz, gdy te wyszukiwania są włączone w czacie, miejsca, restauracje, loty, hotele albo auta na wynajem. potwierdzone

Boty mają nowy kolor Lemon i nowy głos, Claudia. W każdym czacie, który może zapisywać pracę, Bot może robić strony (Pages). Karty zatwierdzenia, które należą do siebie, pokazują się jako jeden stos do zatwierdzenia naraz. potwierdzone

Strona produktu ma pasek zdjęć, wiersz „Sold by” i opcje wyprzedane. Wstecz jest zawsze u góry po lewej. Zaraz po „Buy now” czat pyta, czy następnym razem Grok Bot ma kupować bez pytania. Hotel albo auto na wynajem ładuje stawki na stronie bez wiadomości w czacie. Cena hotelu prowadzi sumą pobytu. potwierdzone

Szkic na Slacku wygląda jak wiadomość, którą wyśle. Klik karty posta na X otwiera go na X. Dwa szkice na X w jednej wiadomości stoją obok siebie. Szybki czat otwiera się z kursorem w polu wiadomości. Awatar Bota stoi nad polem, gdy pracuje. Karty pogody mają nowe ikony. potwierdzone

W „Connect apps” wtyczki siedzą na półce swojej kategorii i mają własne logo. Okno łączenia wypisuje każde zabezpieczenie w osobnej linii. Wiersze Biblioteki da się przypiąć gwiazdką na górę. Linia „In reply to” przy odpowiedzi na maila otwiera wątek w Gmailu albo Outlooku. Szkic odpowiedzi w Gmailu pokazuje mail, na który odpowiada. potwierdzone

Zapis karty do Vault wymaga kodu bezpieczeństwa. Ustawienia pokazują pozycje Vault po 100, z „Show more”. Karty bezpiecznego formularza pokazują logo strony. potwierdzone

Bot mówi, że zamówienie albo rezerwacja przeszły, dopiero gdy sklep to potwierdzi. Nieudany zakup mówi, gdy sklep nie przyjmuje marki karty. Pay zatrzymuje się wcześniej, gdy bank już odrzucił dane karty. Rutyna, która kupuje sama, płaci tylko wtedy, gdy suma kasy jest w limicie i nie wyższa niż najniższa znaleziona cena. Inaczej czeka na Pay. potwierdzone

„Book” na karcie hotelu startuje na stronie hotelu. Hotel, który nie wczyta stawek, mówi o tym w ciągu 45 sekund. Wygasły wynajem auta otwiera świeże dane, zamiast kończyć się błędem. Pusty czat odrysowuje się, gdy okno wraca. „Scroll to bottom” dochodzi do końca także wtedy, gdy wiadomości jeszcze się przesuwają. Po aktualizacji aplikacja wraca ze swoim oknem. potwierdzone

Trwająca rozmowa przełącza się na nowo podłączony domyślny mikrofon. Dyktowanie zostawia słowa, gdy otwierasz plik albo zmieniasz czat. W rozmowie Bot milczy, dopóki nie ma wiadomości. Prośba o usunięcie aplikacji działa w większej liczbie języków i sformułowań. Karta połączenia pojawia się tylko wtedy, gdy aplikacja mówi, że jesteś wylogowany. potwierdzone

Gdy edytujesz wiadomość na Slacku, Bot pracuje na najnowszym brzmieniu. Czyta pełny tekst długich postów na X. Film wysłany wcześniej w grupie tekstowej dochodzi do Bota później. potwierdzone

Na Macu wbudowany konektor Obsidian zniknął. Zostaje konektor Obsidian ze sklepu. Łączenie QuickBooks nie prosi już o włączenie trybu prywatności. Połączenia wychodzące nie są już odrzucane dla osoby albo numeru w stanie Waszyngton albo Illinois. potwierdzone

W instalatorze Windows 1.6.0, wobec 1.4.0 o sumie 985ea82eb14288056ce7327915c303a04248c2ec4fcd37384842059fbc7d7025, w tabeli flag doszło 11 pozycji. Wszystkie są domyślnie wyłączone. Sześć pozycji zniknęło. Żadna wspólna flaga nie zmieniła wartości domyślnej. Nie doszedł żaden nowy plik `.cjs`. Nowy napis może zostać niewidoczny, dopóki serwer go nie włączy. z kodu

Napis „Quick Chat” z tego instalatora zniknął. Jest „Point and Chat”. Pulpit pyta o zgodę raz, zanim ten widok zobaczy ekran, i chowa się na czas wyboru. Da się go otworzyć skrótem. W napisach są linie do konfiguracji Hyprland i Sway oraz start Grok Bota w tle, żeby po restarcie ten widok był gotowy. W 1.4.0 te same zachowania były opisane przy szybkim czacie. Nie sprawdzałem tego na działającej aplikacji. z kodu

Strona pyta „How was this page?” i ma odpowiedzi „Good page” oraz „Bad page”. Flaga `sand_enable_page_feedback` jest domyślnie wyłączona. z kodu

Jest napis „Suggested routine change” z nazwą rutyny oraz „Instructions now”, „New instructions” i „Runs now”. Gdy ta wersja nie umie pokazać nowego wyzwalacza rutyny, napis każe zaktualizować Grok Bota, żeby go przyjąć. Jest też „Couldn't update this routine”. Nie sprawdzałem, czy karta jest włączona. z kodu

Przy publikowaniu aplikacji da się wygenerować podgląd. Napis mówi, gdy publikowanie jest tu niedostępne, gdy inna aplikacja publikuje ten folder, gdy budowa staje bez komunikatu błędu, gdy podgląd tych zmian się nie zbudował, gdy aplikacja doszła do limitu podglądów, i gdy aktualizacji nie ma jeszcze na domyślnej gałęzi, więc nic nie zostało opublikowane. Jest też napis, że Cursor wyłączył aplikację i goście jej nie otworzą, z odesłaniem do wsparcia. Flaga `grok_bot_apps` jest domyślnie wyłączona. Z tabeli zniknęły `grok_bot_publish_confirm_card` i `grok_bot_site_stage`. Napisy „Anyone with the link” i „Visit app” były już w 1.4.0. z kodu

Gdy lista dozwolonych adresów IP zespołu blokuje sieć, jest o tym napis. Połączenie z siecią firmy albo VPN ma samo wrócić. Jeśli to sieć firmy, napis każe poprosić administratora zespołu o dopisanie jej do listy. z kodu

Na Macu pomocnik potrzebuje nagrywania ekranu oraz sterowania urządzeniem i dostępu do danych. Ustawienia każą przeciągnąć ikonę na każdą listę. Jest też wariant, w którym administrator Maca wpisuje nazwę i hasło albo robi to dział IT. z kodu

Napis, że czaty grupowe odchodzą w podanej dacie, jest już w instalatorze 1.4.0. W 1.6.0 dochodzi flaga `sand_group_chats_sunset_notice`, domyślnie wyłączona. Pozostałe nowe flagi, też domyślnie wyłączone, to `account_merge_progress_ux`, `bugbot_auto_run_clean_comment`, `codebase_telemetry_v2_ssh_hosts`, `grok_bot_stage_flat_nav`, `sand_bot_cookie_recovery`, `sand_egress_tunnel_fast_dial`, `sand_mobile_show_skills` i `security_review_model_disclosure`. Nie przypisałem każdej osobnego ekranu. z kodu

2.12 blankspeaker pokazuje test karty proponowanej zmiany rutyny. Widać nowy harmonogram i powód, porównanie tego, co chodzi teraz i jakie są instrukcje, z nowymi instrukcjami, oraz Update albo Dismiss. Pisze, że to podgląd i że może się zmienić, zanim wejdzie do wydania. Tego samego dnia pokazuje test publikacji aplikacji: miniatura na karcie, Private albo Anyone with the link, adres, wpis w Bibliotece i Visit app. Pod krokami widać przegląd bezpieczeństwa, hosting, budowę i adres. To też podgląd. zgłoszone

1.12, jeszcze przed wydaniem, blankspeaker opisał napisy szykowanego 1.6.0: dostęp prywatności Maca dla pomocnika, kadrowanie awatara, podgląd aplikacji przed publikacją, Instagram przy miejscu i treść pokwitowania podwyższenia. Pisze, że to analiza stron trzecich i że może nie być dostępne. Dostęp prywatności Maca i podgląd publikacji są w angielskich napisach stabilnego 1.6.0, jak wyżej. Osobnej nowej frazy o kadrowaniu awatara i o Instagramie przy miejscu w tym porównaniu nie znalazłem. Wcześniejszy, zastąpiony opis 1.5.0 z tego samego dnia wymieniał też wyzwalacze rutyn, czaty grupowe, uwagi do strony i listę IP zespołu. zgłoszone

Na Reddicie, 30.11, autor wątku pisze, że wsparcie xAI w zgłoszeniu T-L76291 potwierdziło wycofanie czatów grupowych. Od 30.11 są tylko do czytania na desktopie od 1.3.0 i w aplikacjach telefonu. Nie da się w nich pisać, a nowy czat nie zakłada czatu grupowego. Dalej: otwórz czat, wybierz Continue with a Bot i jednego Bota. Otwiera się jego czat ze szkicem ostatnich wiadomości grupy. Rozmowy jeden na jeden zostają. Changelog sprawdzony 2.12 tego nie opisuje. Nie weryfikowałem treści zgłoszenia u wsparcia. zgłoszone

Źródła: [changelog 1.6.0](https://grok.com/product/bot/changelog#v1.6.0),
[changelog 1.4.0](https://grok.com/product/bot/changelog#v1.4.0),
[instalator Windows 1.6.0](https://downloads.cursor.com/grokbot/stable/win32-x64/1.6.0/Grok_Bot_1.6.0_Setup.exe),
[instalator Windows 1.5.0](https://downloads.cursor.com/grokbot/stable/win32-x64/1.5.0/Grok_Bot_1.5.0_Setup.exe),
[kanał Windows](https://api2.cursor.sh/updates/api/update/win32-x64/sand/0.0.0/stable),
[zip macOS](https://downloads.cursor.com/grokbot/stable/darwin-arm64/1.6.0/Grok_Bot_1.6.0.zip),
[dmg macOS](https://downloads.cursor.com/sand/stable/darwin-arm64/1.6.0/Grok_Bot_1.6.0.dmg),
[kanał macOS](https://api2.cursor.sh/updates/api/update/darwin-arm64/sand/0.0.0/stable),
[ExeAtlas](https://exeatlas.com/en/download/grok-bot/versions/1.6.0),
[OpenNavo](https://opennavo.com/apps/grok-bot/versions),
[Homebrew](https://github.com/Homebrew/homebrew-cask/blob/master/Casks/g/grok-bot.rb),
[karta zmiany rutyny](https://x.com/blankspeaker/status/2127954259300028769),
[publikacja aplikacji](https://x.com/blankspeaker/status/2127943747174539617),
[napisy 1.6.0](https://x.com/blankspeaker/status/2127852859630993877),
[lista 1.5.0](https://x.com/blankspeaker/status/2127852767612129568),
[czaty grupowe](https://www.reddit.com/r/GrokBot/comments/1y95o5v/group_chats_suddenly_readonly_group_chats_are/)

## 2026-12-01

### Grok Bot

Grok Bot **1.4.0**, część: klient Windows i macOS. Serwer aktualizacji podaje ten numer jako bieżący dla Windows (x64) i dla Maca z Apple silicon (paczka zip). Oficjalny changelog, sprawdzony 1.12.2026, kończy się na **1.3.0** z 24.11.2026 i nie ma sekcji 1.4.0. Instalator Windows 64-bit to Grok_Bot_1.4.0_Setup.exe, 128 984 176 bajtów. Serwer podaje datę zmiany 30.11.2026, 21:51 czasu warszawskiego. Suma SHA-256 policzona 1.12.2026 z tego pliku to 985ea82eb14288056ce7327915c303a04248c2ec4fcd37384842059fbc7d7025 i jest taka sama jak na ExeAtlas. Paczka zip na Maca ma 145 889 236 bajtów, a obraz dmg z formuły Homebrew 162 038 597 bajtów. Oba pliki serwer datuje na 30.11.2026, 21:53 czasu warszawskiego. Sum z formuły Homebrew nie liczyłem ponownie. Obrazu dmg nie rozpakowywałem. Porównanie napisów jest z instalatora Windows. Numer na laptopie nie był sprawdzany. potwierdzone

W instalatorze Windows, wobec 1.3.0 o sumie 0a141fff67a43684e3a70469eb6d5b0455c40241eae34858d065061e7011f1b7, w tabeli flag doszły 72 pozycje. Wszystkie są domyślnie wyłączone. 43 pozycje zniknęły z tabeli, w tym flaga kilku skrzynek pocztowych Bota. Żadna wspólna flaga nie zmieniła wartości domyślnej. Nowy napis może zostać niewidoczny, dopóki serwer go nie włączy. z kodu

Szybki czat, zanim zobaczy ekran, pyta o zgodę raz, a na czas wyboru chowa się. Zaznaczenie dokłada obraz tego, co wskazano w innej aplikacji. W napisach są też linie konfiguracji Hyprland i Sway oraz własny skrót w ustawieniach GNOME, żeby ten czat otwierać skrótem. z kodu

Da się zająć jeden stały adres e-mail wspólny dla wszystkich Botów na koncie. Po włączeniu adresu nie da się go zmienić, a Boty na tym koncie wysyłają i odbierają z niego pocztę. z kodu

Rutyna, która znajdzie okazję w sklepie dozwolonym dla rutyn, może kupić jedną sztukę od razu kartą domyślną, bez osobnego potwierdzenia podatku i wysyłki, i potem sama się wstrzymać. Napis ogranicza to do własnego Bota, którego nikt inny nie używa, przy włączonym automatycznym zatwierdzaniu w płatnościach. Ten sam zakup był 29.11 zgłoszony w kompilacji testowej 1.4.0-pre.61. W stabilnym 1.4.0 ten napis jest. z kodu

Na darmowym planie Bot może odmówić odpowiedzi na wiadomość i poprosić o wyższy plan. Po podwyższeniu planu w napisach jest podziękowanie i pokwitowanie. z kodu

Da się dodać drugi komputer: otwierasz na nim Grok Bota i logujesz się. Bot może wtedy uruchamiać zadania na aplikacjach i plikach tej maszyny. Dopóki znowu go nie połączysz, Boty nie ruszają zadań na tym komputerze. z kodu

Wybór konta Microsoft, służbowego albo prywatnego (Outlook.com, Hotmail, Live), jest w programie. Flaga `grok_bot_microsoft_account_choice_desktop` jest domyślnie wyłączona. z kodu

Gdy administrator organizacji wyłączy Grok Bota w Slacku, program ma o tym napis. z kodu

Strona podłączonej aplikacji mówi, czy czyta dane, czy wprowadza zmiany i czy uruchamia rutyny. Link z takiej strony otwierasz tylko wtedy, gdy spodziewasz się, że ta strona tam prowadzi. Flagi zgody strony są domyślnie wyłączone. z kodu

W napisach są gotowe pytania o finanse, portfel i podatki oraz „Dodaj więcej szczegółów albo po prostu wyślij”. To samo było zgłoszone w kompilacjach testowych 1.4.0-pre.66 i pre.68. W stabilnym 1.4.0 napisy są. Flaga kursora w komentarzu na kanwie jest domyślnie wyłączona. z kodu

W tej samej tabeli, też domyślnie wyłączone, są między innymi: import hosta agenta z brakującymi częściami, grupy czatów w pasku, ukrywanie opisów przy poleceniach z ukośnikiem, łączenie Google, start wdrożenia od agentów w przeglądarce, ukrywanie zachęt do Grok Bota, zamykanie karty pytania gdy druga strona skończy, wiersz ochrony kodu, import bazy edytora VS Code, zmiana marki stron pomocniczych, publikowanie aplikacji i etykieta modelu w polu wiadomości. Nie sprawdzałem, czy do każdej jest osobny ekran. z kodu

Kompilacje testowe po pre.67 nie mają osobnego publicznego instalatora. 30.11 blankspeaker opisał pre.68 (kursor komentarza i dopisek do wysłania), pre.69 (niedokończony import hosta) i pre.71 (Slack czeka na administratora, kasa rezerwacji, karta pytania zamyka się gdy druga strona skończy, pauza harmonogramu dla siebie, łączenie Google, wdrożenie ląduje na agentach web, ukrywanie zachęt). Tego samego dnia, już po wgraniu instalatora 1.4.0, opisał 1.5.0-pre.0: uwagi do strony, limit odpowiedzi na darmowym planie, pokwitowanie podwyższenia, niedostępne publikowanie aplikacji i etykieta modelu. Część tych napisów jest w stabilnym 1.4.0, jak wyżej. zgłoszone

1.12 na Macu testują ikonę Bota w pasku menu. Klik otwiera ostatnie Boty, szybki czat, otwarcie programu, ustawienia i zakończenie. Autor pisze, że to podgląd i że może się zmienić, zanim wejdzie do wydania. W instalatorze Windows 1.4.0 jest katalog ikon paska menu z indyczą twarzą i flaga `sand_turkey_2026`, domyślnie wyłączona. Napisu „Recent Bots” w tym instalatorze nie znalazłem. zgłoszone

Android **1.28.0** (kod 3371), część: telefon, pakiet `ai.x.grok.bot`. APKMirror wgrał tę wersję 30.11.2026 o 22:54 czasu warszawskiego. Paczka ma 111 133 933 bajtów. „Co nowego” to tylko poprawki. To samo podaje APKPure. APK nie rozbierałem. Osobnej strony Sklepu Play w tej turze nie otwierałem. potwierdzone

Źródła: [changelog](https://grok.com/product/bot/changelog),
[instalator Windows](https://downloads.cursor.com/grokbot/stable/win32-x64/1.4.0/Grok_Bot_1.4.0_Setup.exe),
[kanał Windows](https://api2.cursor.sh/updates/api/update/win32-x64/sand/0.0.0/stable),
[zip macOS](https://downloads.cursor.com/grokbot/stable/darwin-arm64/1.4.0/Grok_Bot_1.4.0.zip),
[dmg macOS](https://downloads.cursor.com/sand/stable/darwin-arm64/1.4.0/Grok_Bot_1.4.0.dmg),
[kanał macOS](https://api2.cursor.sh/updates/api/update/darwin-arm64/sand/0.0.0/stable),
[ExeAtlas](https://exeatlas.com/en/download/grok-bot/versions/1.4.0),
[OpenNavo](https://opennavo.com/apps/grok-bot/versions),
[Homebrew](https://github.com/Homebrew/homebrew-cask/blob/master/Casks/g/grok-bot.rb),
[pre.68](https://x.com/blankspeaker/status/2127375783165665381),
[pre.69](https://x.com/blankspeaker/status/2127376164817957236),
[pre.71](https://x.com/blankspeaker/status/2127487342902747306),
[1.5.0-pre.0](https://x.com/blankspeaker/status/2127524783948754962),
[pasek menu](https://x.com/blankspeaker/status/2127654708211040470),
[Android 1.28.0](https://www.apkmirror.com/apk/spacex-super-intelligence/grok-bot/grok-bot-1-28-0-release/grok-bot-1-28-0-android-apk-download/),
[APKPure](https://apkpure.net/grok-bot/ai.x.grok.bot/download)

### Visual Studio Code

Visual Studio Code **1.148.0**, część: klient Windows. To najnowsza stabilna wersja na stronie aktualizacji i w wydaniach na GitHubie, z 25.11.2026. Notatka wydania na GitHubie zawiera tylko odsyłacz do tej strony. Instalator użytkownika 64-bit to VSCodeUserSetup-x64-1.148.0.exe, 288 557 936 bajtów. Serwer podaje datę zmiany tego pliku 24.11.2026. Suma SHA-256 z kanału aktualizacji to 45eaa6c8e032d0899ae0df14f65803287f682db3c306e0d9e8f66663a5d549b6. Commit tej kompilacji to 661626d0e72f97806550790a98fb87116c9db825. Instalatora nie pobierałem. Numer na laptopie nie był sprawdzany. potwierdzone

Odpowiedzi czatu w Agent Host zaczynają się średnio o 30% szybciej niż w poprzedniej stabilnej wersji. Notatka mówi, że czas startu jest w granicach około 5% starego harnessu. potwierdzone

Gdy agent pracuje, obsługiwany host może nie zasypiać, także po zamknięciu okna. Ustawienie `sessions.keepAwakeWhileWorking` ma tryby `whenPluggedIn` (domyślny, tylko na zasilaniu), `always` (także na baterii) i `never`. Blokada schodzi krótko po końcu pracy. To podgląd. potwierdzone

W trybie skrzynki (Inbox) da się wybrać, co otwiera się po odpowiedzi. Ustawienie `sessions.list.inboxAutoAdvance`: `auto` otwiera następną rozmowę albo nagłówek skrzynki, a przy czytniku ekranu zostaje w bieżącej; `on` zawsze przechodzi dalej; `off` zostaje; `newSession` otwiera nową sesję. Sam tryb włącza `sessions.list.inboxEnabled`. To eksperyment. potwierdzone

W oknie agentów tabela zdalnych środowisk pokazuje status, ostatnią aktywność i system. Connect i New Session zostają w wierszu. Reszta, w tym konfiguracja uruchamiania agenta i aktualizacja starego serwera, jest w More Actions. Filtr w polu szukania sortuje tabelę albo grupuje środowiska po typie albo statusie. potwierdzone

![Tabela zdalnych środowisk: status, ostatnia aktywność i system.](assets/vscode/remote-environments-table.webp)

Gdy połączenie zdalne się nie uda, z powiadomienia albo z More Actions da się otworzyć stronę Troubleshoot. Mówi, co poszło nie tak, i daje czynności, na przykład ponowienie, otwarcie konfiguracji SSH albo restart dystrybucji WSL. Da się też zebrać raport diagnostyczny. potwierdzone

Sprzątanie worktree obejmuje hosty zdalne, które to obsługują. Wiersz i potwierdzenie podają, do którego hosta należy katalog, więc ta sama ścieżka na dwóch maszynach się nie myli. Odłączony albo nieobsługiwany host nie wchodzi do sprzątania. Polecenie Chat: Open Worktree Cleanup jest w palecie poleceń i w menu widoku czatu. Wcześniej sprzątanie było tylko z okna agentów. potwierdzone

Eksperymentalnie da się utworzyć kontener Dev Container dla sesji agenta bez własnego pliku konfiguracji. To Ubuntu z Agent Host i plikami w wolumenie Dockera. Tworzy się go na tym komputerze albo na podłączonym hoście SSH, dystrybucji WSL albo Dev Tunnel, jeśli jest tam Docker. Ustawienia to `chat.agentHost.devContainer.environments.enabled` i `chat.agentHost.devContainer.handoff.enabled`. Przy włączonym handoff agent może sam założyć taki kontener z istniejącej sesji i dokończyć zadanie w nowej sesji w środku. potwierdzone

Eksperymentalnie da się zapisać zestaw reguł piaskownicy pod nazwą i przypisać go zdalnemu hostowi agenta. Robi się to poleceniem Sandbox: Manage Sandbox Profiles. Przypisanie jest zapisane na hoście, więc każde urządzenie, które się z nim łączy, używa tego samego profilu. Polityki organizacji nadal obowiązują, a na hoście musi być aktualny VS Code Server. Ustawienie to `chat.agent.sandbox.profiles.enabled`. potwierdzone

Aplikacja MCP ma przycisk pełnego ekranu. W oknie edytora przenosi ją do obszaru edytora, a w oknie agentów do drugiego paska bocznego. potwierdzone

We wbudowanej przeglądarce da się ustawić własny user-agent (`workbench.browser.userAgent`), na przykład tylko w ustawieniach obszaru roboczego. Da się też zalogować do strony, która używa HTTP Basic. potwierdzone

![Pytanie o login i hasło HTTP Basic we wbudowanej przeglądarce.](assets/vscode/browser-basic-auth.webp)

Na pasku kart jest eksperymentalny przycisk plus (`workbench.editor.newTabButton`). Otwiera menu: pusty plik tekstowy, dokument Markdown, edytor czatu albo karta wbudowanej przeglądarki. Przycisk pamięta ostatni wybór. potwierdzone

W nowym pustym pliku, gdy `workbench.editor.empty.hint` jest `text` (to domyślne), pod pierwszą linią jest lista czynności: wygeneruj kod, otwórz edytor czatu, wybierz język albo otwórz plik w innym edytorze, na przykład Markdown. Pisanie chowa listę. Ustawienie to `workbench.editor.experimental.emptyEditorHintActions`. Ma być mniej przypadkowych kliknięć niż przy linkach w pierwszej linii. potwierdzone

Eksperymentalny algorytm diffa w WebAssembly (`diffEditor.diffAlgorithm` ustawione na `advanced-wasm`) w pomiarach wdrażania liczy diffy ponad dwa razy szybciej w medianie. Różnicę widać przy wielu mocno zmienionych plikach naraz, a nie przy jednym małym pliku. potwierdzone

Eksperymentalny pływający komentarz (`comments.thread.experimental.style` i `chat.experimental.agentsWindowEditorComments`) stoi obok kodu, a nie wstawia się w środek i nie rozpycha linii. Kolejność zostaje jak kolejność linii. Da się go zmienić rozmiar, rozwinąć i zwinąć. potwierdzone

W sesjach harnessu Copilot, gdy `sudo -A`, `ssh` albo `git` prosi o hasło, hasło-frazę albo potwierdzenie, pytanie pojawia się w czacie. Odpowiedź idzie tylko do tego programu i nie jest wysyłana do modelu. Pytania, na które nikt nie może odpowiedzieć, na przykład w Autopilot, są anulowane. Wyłącza to `chat.agentHost.copilot.shellAuthentication.enabled` ustawione na `false`. potwierdzone

![Pytanie w czacie o hasło do sudo. Odpowiedź nie idzie do modelu.](assets/vscode/shell-authentication-sudo.webp)

Protokół Agent Host jest w wersji 1.1.0. Powiązany changelog oznacza ją datą 12.11.2026. Notatka Visual Studio Code wymienia przekazywanie portów TCP i sterowanie ruchem, przenoszenie czatów między sesjami i wybór harnessu dla czatu, umiejętności SEP-2640 przez MCP oraz częściowe odczyty i współpracę z HTTPS. CLI oparte na Rust jest około 40% mniejsze, z niewielkimi różnicami między platformami. Notatka mówi, że przez to połączenia zdalne i hosty agentów mają wstawać szybciej i zużywać mniej zasobów. W tym wydaniu nie ma nowych wycofań. W nadchodzących jest zapis, że lokalny harness jest już wycofany i ma zniknąć w lutym 2027. potwierdzone

Źródła: [notatki 1.148](https://code.visualstudio.com/updates/v1_148),
[wydanie 1.148.0](https://github.com/microsoft/vscode/releases/tag/1.148.0),
[instalator Windows](https://update.code.visualstudio.com/1.148.0/win32-x64-user/stable),
[kanał aktualizacji](https://update.code.visualstudio.com/api/update/win32-x64-user/stable/latest),
[protokół 1.1.0](https://github.com/microsoft/agent-host-protocol/blob/main/CHANGELOG.md#110--2026-11-12),
[wycofanie lokalnego harnessu](https://code.visualstudio.com/updates/v1_146#_copilot-harness-and-deprecation-of-the-local-harness)

### HASS.Agent

HASS.Agent **2.2.1**, część: klient Windows i usługa satelity. To najnowsze oznaczone wydanie na GitHubie, z 7.06.2026. Notatka nazywa je wydaniem poprawkowym. Changelog na stronie i plik notatek w dokumentacji kończą się na **2.2.0** z 19.01.2026 i nie mają wpisu 2.2.1. Adres latest/changelog przekierowuje na dokumentację 2.2. Instalator 64-bit to HASS.Agent.Installer.exe, 47 216 360 bajtów. Suma SHA-256 podana przy tym pliku w wydaniu to 85eb36bbf8e0f428bdb5c689cd8b53def69315af32b24cf867d46fe7c1b5ee55. Jest też instalator 32-bit HASS.Agent.Installer.x86.exe i paczka HASS.Agent.Standalone.zip. Instalatora nie pobierałem. potwierdzone

Od wersji 2.2.0 wbudowany czujnik temperatury GPU zostaje w programie, ale zawsze zwraca 0, bo usunięto bibliotekę Libre Hardware Monitor ze względów bezpieczeństwa. Żeby znowu dostać temperaturę rdzenia karty, w tle musi działać samodzielny Libre Hardware Monitor, a w HASS.Agent czujnik zapytania WMI: zakres `\\.\ROOT\LibreHardwareMonitor`, zapytanie `SELECT value FROM Sensor WHERE Name LIKE "%GPU Core%" AND SensorType = "Temperature"`. potwierdzone

W 2.2.0 da się dodać czujnik obecności człowieka (HumanPresence), czujnik binarny aktywnego okna o podanej nazwie (NamedActiveWindow) i czujnik koloru akcentu Windowsa jako #RRGGBB (AccentColor). Polecenie klawisza da się przytrzymać, bo jest przełącznikiem. WebView da się pokazać na wybranym ekranie. Szybkie akcje obsługują przyciski Home Assistanta (input_button) i domenę wentylatora. Polecenie MonitorSleepPowerPlan gasi ekran przez tymczasową zmianę planu zasilania i nie powinno usypiać komputera. Jest też polecenie uśpienia przez API WinForms (WinFormsSleep). Przy pierwszym uruchomieniu da się sprawdzić połączenie MQTT i włączyć WebSocket. Obsługa WebSocket w MQTT jest oznaczona jako eksperymentalna. Przed migracją ze starej wersji LAB02 program robi kopię konfiguracji. potwierdzone

W tym samym wydaniu są pliki 32-bitowe. Program sprawdza uprawnienia klienta, gdy są kłopoty z uprawnieniami administratora, i usługi, gdy nie działa jako system. Domyślny skrót to Shift+Control+Q, co ma kończyć kłopoty ze skrótem na niemieckim układzie klawiatury. Po zmianie nazwy urządzenia encje MQTT nie zmieniają identyfikatora. Notatka 2.2.0 mówi, że zmiana nazwy działa najlepiej z integracją Home Assistanta 2.1.2. Projekt przeszedł z .NET 6 na .NET 8. Opis nie mówi, co to zmienia w użyciu. W tym wydaniu są też inne poprawki. potwierdzone

W 2.2.1 parametry polecenia otwarcia adresu (LaunchURL) są traktowane dosłownie. Test MQTT przy pierwszym uruchomieniu używa wpisanego loginu i hasła. W poleceniu klawisza da się ustawić Escape, bo okno konfiguracji już się przez to nie zamyka. WebView da się ustawić na monitorze o ujemnej pozycji. Czujnik ostatniej aktywności podaje właściwy czas także po około 25 dniach. Wczytywanie konfiguracji czujników i poleceń satelity nie wpada już w pustą referencję. Wykrywanie skrótów jest poprawione. Pulpity wirtualne działają, bo dołożono brakującą bibliotekę WinRT. Dwie poprawki dotyczą tylko zależności NuGet i notatka nie opisuje skutku w użyciu. potwierdzone

Źródła: [changelog](https://www.hass-agent.io/2.2/changelog/),
[notatki w repozytorium dokumentacji](https://github.com/hass-agent/HASS.Agent-Documentation/blob/main/docs/en/changelog.md),
[wydanie 2.2.1](https://github.com/hass-agent/HASS.Agent/releases/tag/2.2.1),
[wydanie 2.2.0](https://github.com/hass-agent/HASS.Agent/releases/tag/2.2.0),
[instalator 64-bit](https://github.com/hass-agent/HASS.Agent/releases/download/2.2.1/HASS.Agent.Installer.exe),
[temperatura GPU](https://www.hass-agent.io/2.2/setup/sensors/gpu-temperature/),
[integracja 2.1.2](https://github.com/hass-agent/HASS.Agent-Integration/releases/tag/2.1.2)

### NitroSense

NitroSense, część: klient Windows na laptopie Acer Nitro. Osobnego changelogu nie ma. Numer wersji na laptopie nie był sprawdzany. Instalatora nie pobierałem. Acer w ostrzeżeniach z 23.09.2026 i 16.09.2026 każe wgrać **5.2.84** albo nowszą. Pobiera się ją ze strony pomocy po numerze seryjnym albo SNID, w sekcji Application, a potem uruchamia Setup.exe z rozpakowanego pliku. potwierdzone

W wersjach do 5.2.62 włącznie osoba przy komputerze, bez logowania do programu, może przez lokalny WebSocket brokera MQTT wywołać polecenie w programie, w tym child_process.execSync() (CVE-2026-50227). W wersjach do 5.2.63 włącznie ta sama osoba może połączyć się z portem 9993 i wykonać kod w programie, bo w wersji produkcyjnej jest włączone zdalne debugowanie Electrona (CVE-2026-50228). Poprawka 5.2.84 wyłącza ten port. potwierdzone

Ta sama poprawka zamyka też inne luki w NitroSense i PredatorSense. Połączenie WebSocket nie wymaga logowania (CVE-2026-50608). Ta usługa nasłuchuje na wszystkich interfejsach sieci, więc może być dostępna spoza komputera (CVE-2026-50607). W programie jest stały klucz AES: w monitorowaniu systemu (CVE-2026-50606) i w usłudze agenta (CVE-2026-50603). Osoba przy komputerze może tym kluczem odczytać chronione dane albo wykonać niedozwoloną czynność. Usługa agenta przyjmuje połączenie bez logowania (CVE-2026-50604). Zalogowany użytkownik lokalny może przez uprzywilejowaną usługę albo named pipe zmienić rejestr i podnieść uprawnienia (CVE-2026-50605, CVE-2026-50609, CVE-2026-50610). potwierdzone

Osobno linia 3.x. Przed 3.01.3052 zalogowany użytkownik lokalny może uruchomić kod jako SYSTEM i kasować dowolne pliki (CVE-2026-8069, ostrzeżenie z 26.05.2026). Przed tą samą wersją usługa PSAdminAgent pozwala takiemu użytkownikowi kasować dowolne pliki z uprawnieniami systemu (CVE-2026-9789, ostrzeżenie z 29.05.2026). Acer podaje poprawkę **3.01.3056**. Nie wiem, czy laptop jest na linii 3.x czy 5.x. potwierdzone

Źródła: [poradnik](https://community.acer.com/en/kb/articles/78-nitrosense-software),
[MQTT, CVE-2026-50227](https://community.acer.com/en/kb/articles/20052-security-advisory-mqtt-websocket-command-execution-vulnerability-in-nitrosense),
[Electron, CVE-2026-50228](https://community.acer.com/en/kb/articles/20051-security-advisory-electron-devtools-arbitrary-code-execution-vulnerability-in-nitrosense),
[WebSocket bez logowania, CVE-2026-50608](https://community.acer.com/en/kb/articles/19875-security-advisory-authentication-vulnerability-in-nitrosense-and-predatorsense-software-cve-2026-50608),
[nasłuch na wszystkich interfejsach, CVE-2026-50607](https://community.acer.com/en/kb/articles/19879-security-advisory-websocket-exposure-vulnerability-in-nitrosense-and-predatorsense-software-cve-2026-50607),
[stały klucz w monitorowaniu, CVE-2026-50606](https://community.acer.com/en/kb/articles/19873-security-advisory-hard-coded-encryption-key-vulnerability-in-acer-system-monitoring-for-nitrosense-and-predatorsense-software-cve-2026-50606),
[stały klucz w usłudze agenta, CVE-2026-50603](https://community.acer.com/en/kb/articles/19878-security-advisory-hard-coded-encryption-key-vulnerability-in-acer-agent-service-for-nitrosense-and-predatorsense-cve-2026-50603),
[połączenie z agentem bez logowania, CVE-2026-50604](https://community.acer.com/en/kb/articles/19871-security-advisory-unauthenticated-access-vulnerability-in-nitrosense-and-predatorsense-software-cve-2026-50604),
[rejestr, CVE-2026-50605](https://community.acer.com/en/kb/articles/19872-security-advisory-privilege-escalation-vulnerability-in-nitrosense-and-predatorsense-software-cve-2026-50605),
[rejestr, CVE-2026-50609](https://community.acer.com/en/kb/articles/19876-security-advisory-unauthorized-registry-modification-vulnerability-in-nitrosense-and-predatorsense-software-cve-2026-50609),
[rejestr, CVE-2026-50610](https://community.acer.com/en/kb/articles/19877-security-advisory-improper-access-control-vulnerability-in-nitrosense-and-predatorsense-software-cve-2026-50610),
[linia 3.x, CVE-2026-8069](https://community.acer.com/en/kb/articles/19652-predatorsense-and-nitrosense-software-v3-security-vulnerability-information),
[linia 3.x, CVE-2026-9789](https://community.acer.com/en/kb/articles/19670-nitrosense-software-v3-security-vulnerability-information)

### Logi Options+

Logi Options+ **3.0.1033034 i 3.0.1033036**, część: klient Windows. To najnowsza pozycja w notatkach wydania, z 17.11.2026. Notatki nie piszą, który z tych dwóch numerów jest na Windowsie. Przycisk pobierania dla Windows 10 lub nowszego prowadzi do logioptionsplus_installer.exe, 49 944 728 bajtów. Serwer podaje datę zmiany tego pliku 30.09.2026. Suma SHA-256 policzona 1.12.2026 z tego pliku to ebdc8c4d9647a9d17652d2129563c4251d8c74adeee5d3dedca4551633437f7a. Osobnego pliku sum nie ma. Katalog WinGet zapisuje przy tej samej sumie trzy numery: 2.8.981479, 2.9.994631 i 3.0.1024647. Żaden z nich nie jest numerem z notatek z 17.11. Instalator offline ze strony pomocy to logioptionsplus_installer_offline.exe, 775 159 448 bajtów, data zmiany na serwerze 10.11.2026. Tego pliku nie pobierałem, więc nie mam jego sumy ani numeru wersji. Strona pomocy odróżnia instalator offline, który nie dociąga dodatkowych plików. Zwykły plik z 30.09 może więc przy instalacji ściągnąć resztę, a jego data nie jest datą wersji z 17.11. potwierdzone

Pierścień akcji da się prowadzić samą klawiaturą. Otwiera go przycisk urządzenia przypisany do Show Actions Ring albo skrót ustawiony w ustawieniach programu. Tab obraca zgodnie ze wskazówkami zegara, Shift+Tab w drugą stronę. Enter albo spacja wybiera akcję, Esc zamyka pierścień. potwierdzone

Wybór akcji (Action Picker, beta) pokazuje nowe ikony, przeciąganie akcji i prostsze kategorie. Notatka nie opisuje, jak wygląda nowy układ. potwierdzone

Aktywne urządzenia są na początku karuzeli. potwierdzone

W tym samym wydaniu kończy się wsparcie macOS Sonoma. W sekcji poprawek jest zdanie, że przycisk Mobi Fold przypisany do środkowego kliknięcia nie przytrzymuje kliknięcia. Notatka nie mówi, czy to już naprawione. potwierdzone

Źródła: [notatki wydania](https://marketplace.logi.com/releasenotes/optionsplus/en),
[strona pobierania](https://www.logitech.com/en-us/software/logi-options-plus.html),
[instalator Windows](https://download01.logi.com/web/ftp/pub/techsupport/optionsplus/logioptionsplus_installer.exe),
[instalator offline](https://download01.logi.com/web/ftp/pub/techsupport/optionsplus/logioptionsplus_installer_offline.exe),
[opis instalatora offline](https://support.logi.com/hc/en-ca/articles/11570501236119-What-is-the-Logi-Options-offline-installer-and-how-do-I-install-or-upgrade-it),
[WinGet](https://github.com/microsoft/winget-pkgs/tree/master/manifests/l/Logitech/OptionsPlus),
[pierścień akcji](https://support.logi.com/hc/en-gb/articles/17844647906967-Actions-Ring)

### DropIt

DropIt **8.5.1**, część: klient Windows. To najnowsza wersja na stronie projektu i w katalogu plików na SourceForge, z 10.02.2018. Nowszego wydania tam nie ma. Instalator to DropIt_v8.5.1_Setup.exe, 5 354 979 bajtów, plik z 10.02.2018. W tym samym katalogu są też paczka przenośna i źródła. Suma SHA-256 z metadanych tego instalatora na SourceForge to 642b509fd8919a3c8be3275089bd7cd1bf086f2449ad292473a66beccf0f8a8e. Osobnego pliku sum nie ma. potwierdzone

Naprawiono obsługę monitorowania folderów w trybie natychmiastowej reakcji na zmiany (Immediate on-change). Notatka nie mówi, co wcześniej nie działało. potwierdzone

W tym samym wydaniu są drobne poprawki bez opisu. potwierdzone

Źródła: [changelog](https://www.dropitproject.com/changelog.txt),
[strona projektu](https://www.dropitproject.com/),
[katalog 8.5.1](https://sourceforge.net/projects/dropit/files/DropIt/v8.5.1/),
[instalator](https://sourceforge.net/projects/dropit/files/DropIt/v8.5.1/DropIt_v8.5.1_Setup.exe/download)

### FreeFileSync

FreeFileSync **14.13**, część: klient Windows, w tym RealTimeSync. To najnowsza wersja na stronie pobierania, z 16.10.2026. Archiwum wydań odsyła po opis tej wersji na stronę pobierania. Instalator Windowsa to FreeFileSync_14.13_Windows_Setup.exe, 22 175 208 bajtów. Wydawca nie podaje osobnego pliku sum. Suma SHA-256 policzona 1.12.2026 z tego opublikowanego pliku to 550f3706696d6b630cc4f9ea77f6d4c70cb55cffb3be87b35d077ed9f5da212c. potwierdzone

Na Windowsie 10 okno mniej miga przy zmianie rozmiaru. potwierdzone

W tym samym wydaniu kończy się wsparcie OS X 10.11 El Capitan. Na Linuksie i macOS proces nie kończy się już przez błąd złamanego potoku. Na macOS jest obejście sterownika SMB, który gubił czas modyfikacji pliku. Na Linuksie po automatycznej aktualizacji program nie traci już uprawnień. Na Linuksie i macOS program poprawnie zapisuje minimalną wysokość listy par folderów. Notatki tej wersji nie wymieniają RealTimeSync. potwierdzone

Źródła: [strona pobierania](https://freefilesync.org/download.php),
[archiwum](https://freefilesync.org/archive.php),
[instalator Windows](https://freefilesync.org/download/FreeFileSync_14.13_Windows_Setup.exe)

### Everything

Everything **1.4.1.1032**, część: klient Windows, linia stabilna. To najnowsza stabilna wersja na stronie voidtools, z 23.01.2026. Instalator 64-bit to Everything-1.4.1.1032.x64-Setup.exe, plik z 23.01.2026. Suma SHA-256 z pliku wydawcy to c42efad041d4c0bb4d4ac97ae7cbe89f153ec1fe078772392e749c7f5d5282d3. Są też instalatory x86, wersje Lite i paczki ZIP. potwierdzone

Uruchomienie pliku, którego nazwa kończy się kropką, nie wpada już w tę dziurę bezpieczeństwa. Instalator MSI zatrzymuje działające Everything. potwierdzone

Everything **1.5.0.1425b**, część: klient Windows, linia beta. To najnowsza beta w wątku zmian voidtools, z 26.11.2026. Instalacja bety podnosi istniejącą instalację 1.4. Strona główna i strona Everything 1.5 nadal podają do pobrania betę 1.5.0.1424b z 15.10.2026. Plik 64-bit tej nowszej bety to Everything-1.5.0.1425b.x64-Setup.exe, z 26.11.2026, 3 177 640 bajtów. Wydawca nie wystawił pliku SHA-256 pod zwykłym adresem. Suma SHA-256 policzona 1.12.2026 z tego opublikowanego pliku to 8d4ad1c5364ab78471ff71afe5510abbb965ee26c61159ac380c144fa80a2634. Wątek wymienia też instalator x86, paczki ZIP i wersje ARM. potwierdzone

W ustawieniach zaawansowanych da się zmienić menu sortowania, podbijać licznik uruchomień przy otwarciu ścieżki i wybrać, czy ikona w zasobniku otwiera nowe okno. Da się włączyć ponowny skan dysku FAT po jego włożeniu. potwierdzone

Da się wybrać język ormiański (Հայերեն) albo angielski (Kanada). potwierdzone

Polecenie `-path ""` czyści pole wyszukiwania. Pusta ścieżka nie szuka już w bieżącym katalogu. potwierdzone

W tym samym wydaniu format właściwości z systemu właściwości Windowsa jest poprawiony. Indeksowanie atrybutów nie psuje już bazy. Okna dialogowe nie odbierają fokusu. Domyślna wartość window_corner_preference i jej zachowanie są zmienione. Notatka nie mówi, jak wyglądają rogi okna. Przeciąganie plików na Everything przy starych ustawieniach 1.4 jest poprawione, bez opisu skutku. Odświeżenie zindeksowanych właściwości skrótem Ctrl+F5 jest poprawione, też bez szczegółów. Bezpieczeństwo potoku IPC jest poprawione. Notatka tej wersji nie mówi, co się zmienia. potwierdzone

Źródła: [strona główna](https://www.voidtools.com/),
[Changes.txt](https://www.voidtools.com/Changes.txt),
[instalator stabilny](https://www.voidtools.com/Everything-1.4.1.1032.x64-Setup.exe),
[suma stabilna](https://www.voidtools.com/Everything-1.4.1.1032.sha256),
[wątek zmian 1.5](https://www.voidtools.com/forum/viewtopic.php?t=9787),
[strona Everything 1.5](https://www.voidtools.com/everything-1.5/),
[instalator 1.5.0.1425b](https://www.voidtools.com/Everything-1.5.0.1425b.x64-Setup.exe)

### WireGuard

WireGuard **1.1.1**, część: klient Windows. To najnowsze oznaczone wydanie, z 20.09.2026. Samo oznaczenie mówi tylko o podbiciu numeru. Poniższe zmiany są w commitach, które weszły do tego oznaczenia po wersji 1.1 z 7.05.2026. Commity z 22.09 są na gałęzi master bez nowego oznaczenia i nie wchodzą do 1.1.1. Strona instalacji podaje Windows 10 i 11 oraz Server 2016, 2019, 2022 i 2025. Plik dla 64-bitowego Windowsa to wireguard-amd64-1.1.1.msi, z 20.09.2026. Suma SHA-256 tego opublikowanego pliku to 7bfed60ad61b785c914b38b61555a975488e1d3ec472dbfb2fcdf498fca75242. Wydawca nie podaje osobnego pliku sum. Są też pliki arm64 i x86 o tym samym numerze. Mały wireguard-installer.exe z 6.05.2026 tylko ściąga, sprawdza i uruchamia właściwy plik MSI. Program w tej wersji jest zbudowany Go 1.27.1. Opis tej zmiany nie mówi, co to zmienia w użyciu. potwierdzone

Gdy w konfiguracji jest `Table = off`, pole kill-switch przechodzi w stan, którego nie da się ocenić. potwierdzone

Przy imporcie kilku konfiguracji naraz program zapamiętuje nazwę już wczytanego tunelu, więc kolejny plik o tej samej nazwie jej nie nadpisuje. potwierdzone

Zapis konfiguracji zostawia komentarze: nad sekcją, na końcu linii i na końcu pliku. W polach PreUp, PreDown, PostUp i PostDown znak # zostaje w poleceniu. W teście wydania `PostUp = echo '#1 done'` zapisuje polecenie `echo '#1 done'`. potwierdzone

Nazwa tunelu jest odrzucana, gdy część przed pierwszą kropką jest zastrzeżoną nazwą Windowsa: CON, PRN, AUX, NUL, COM1–COM9 albo LPT1–LPT9. Dotyczy to też nazwy z kolejnymi kropkami, na przykład CON.a.txt. potwierdzone

Parser odrzuca punkt końcowy zapisany jako `::0`. potwierdzone

W tym samym wydaniu tłumaczenia interfejsu są odświeżone z Crowdin. Opis nie wymienia języków. W językach bez własnego tłumaczenia separatorów widać przecinek ze spacją albo samą spację, a nie surowy znacznik. Ponowne włączenie tunelu puszcza uchwyt sterownika przy zatrzymaniu, więc restart nie wpada w błąd starego uchwytu. Sprawdzenie aktualizacji doczytuje całą listę wersji, więc urwane pobranie nie kończy się fałszywym błędem, gdy podpis i tak odrzuciłby niepełny plik. Zapis konfiguracji najpierw spłukuje dane na dysk, więc zanik zasilania między zmianą nazwy a zapisem stron nie zostawia pustego pliku pod docelową nazwą. Gdy pierwsze śledzenie katalogu konfiguracji się nie uda, program próbuje jeszcze raz, zamiast już nigdy nie zgłaszać zmian plików. potwierdzone

Źródła: [oznaczenie v1.1.1](https://git.zx2c4.com/wireguard-windows/tag/?h=v1.1.1),
[historia do v1.1.1](https://git.zx2c4.com/wireguard-windows/log/?h=v1.1.1),
[kill-switch](https://git.zx2c4.com/wireguard-windows/commit/?id=30027bd85323dd0b18ab27163d515733e906969c),
[import nazw](https://git.zx2c4.com/wireguard-windows/commit/?id=23225133cda8af41a403b05ad09763f6cc38a910),
[komentarze](https://git.zx2c4.com/wireguard-windows/commit/?id=29de783cf48c938866a53299f9173c518ec9f7cb),
[krzyżyk w skryptach](https://git.zx2c4.com/wireguard-windows/commit/?id=743c2f2286efd40c1e5de3f6d0b97012861e5cde),
[nazwy zastrzeżone](https://git.zx2c4.com/wireguard-windows/commit/?id=706da65f4c94d485c8676cf55983fd03ccc41e1e),
[punkt końcowy ::0](https://git.zx2c4.com/wireguard-windows/commit/?id=78346e0e18202e5271c14d8cbea583c685054b20),
[strona instalacji](https://www.wireguard.com/install/),
[plik MSI amd64](https://download.wireguard.com/windows-client/wireguard-amd64-1.1.1.msi)

### Tailscale

Tailscale **1.104.7**, część: klient Windows. To najnowsze stabilne wydanie, z 12.11.2026. Notatki tej wersji mówią, że Go jest 1.27.4, żeby niektóre urządzenia po drodze przestały zrywać połączenie klienta z serwerem sterującym na początku połączenia TLS. Instalator Windowsa to tailscale-setup-1.104.7.exe. potwierdzone

19.11 dzienniki ruchu w sieci i dziennik zmian konfiguracji da się wysyłać do CrowdStrike Falcon Next-Gen SIEM. To usługa, nie klient Windows. potwierdzone

25.11 serwery przekaźnikowe DERP w Honolulu wyłączono. Region 24 już nie działa. potwierdzone

Źródła: [changelog 1.104.7](https://tailscale.com/changelog/#2026-11-12-client),
[wydanie v1.104.7](https://github.com/tailscale/tailscale/releases/tag/v1.104.7),
[instalator Windows](https://pkgs.tailscale.com/stable/tailscale-setup-1.104.7.exe),
[suma pliku](https://pkgs.tailscale.com/stable/tailscale-setup-1.104.7.exe.sha256),
[CrowdStrike](https://tailscale.com/changelog/#2026-11-19-service),
[Honolulu DERP](https://tailscale.com/changelog/#2026-11-25-service)

### Strata

Strata **0.2.23**, część: klient Windows. To najnowsze wydanie, z 27.11.2026. Program i Terminal są w 0.2.23. Aktualizacja w programie proponuje tę wersję. W Terminalu robi to `strata update`. Instalator Windowsa to Strata-0.2.23-windows-x64-setup.exe.

Da się wybrać pięć plików Inkling 2 Mini: SQ-20 (19,37 GB, nowy układ v2), SQ-15 (14,35 GB), SQ-10 (10,47 GB), GSQ-RCO IQ3_S (11,43 GB, mieści się na jednej karcie 12 GB) i Unsloth UD-Q4_K_XL (17,63 GB). SQ-15 i SQ-10 to te same pliki co w 0.2.22. Plik obrazów Vision v2 ma 0,64 GB. Stary SQ-20 pokazuje „Update available”: instalacja ściąga nowy plik i zostawia stary na dysku, dopóki go nie usuniesz. Silnik z 0.2.22 odmawia nowych plików, więc silnik i model aktualizuje się razem.

Szkicownik DFlash 2 zastępuje DSpark. Dochodzi jeden plik 0,55 GB, ściągany i sprawdzany razem z modelem. Zgaduje kolejne słowa, a model je sprawdza, więc przyjęte słowa liczą się krócej. Jest włączony domyślnie na Radeonach RDNA 2, 3 i 4, na R9700 i Strix Halo, na Apple M5 Max z plikiem SQ-20 v2 oraz na NVIDIA według wielkości karty: od 24 GiB przy do 32 żądaniach naraz, a poniżej 24 GiB przy jednym żądaniu i od 16 naraz. Nie ładuje się, gdy zepchnąłby część modelu z karty. Karty, które trzymają część modelu w pamięci RAM, idą bez niego. Wyjątkiem jest Tesla P100. Na Intel Arc włącza się przez `--draft on`. `--draft off` zawsze go wyłącza.

Tryb szybki jest domyślnie włączony na RTX 5090, RTX 5060 Ti 16 GB, RTX 5070 12 GB, kartach RTX PRO, DGX Spark i Radeonie R9700. Może lekko zmienić dokładne słowa odpowiedzi. `STRATA_INK_SM120=0` go wyłącza. `STRATA_INK_SM120_EXACT=1` zostawia dawne słowa i na RTX 5090 nadal jest szybszy.

Własny model, dopracowanie, scalenie albo kwantyzację innego autora da się dodać z ekranów plików lokalnych albo poleceniem `strata launch --model-path`. `--custom-label` nadaje nazwę. Przyjmowane są pliki `.gguf` dla Qwen3.8-Flash-Next i Qwen3.6-35B-A3B, pliki `.strata` dla HY-4 Flash, a dla Inkling-2-Mini jedne i drugie. Program używa plików tam, gdzie leżą, pokazuje odznakę Custom i nie zmienia nazwy ani nie kasuje pliku. Usunięcie zdejmuje tylko ustawienia Straty dla tego pliku.

W tym samym wydaniu, uzupełnionym 28.11, silnik Inkling na NVIDIA jest 0.1.71. Instaluje go `strata update --yes`. Program zostaje przy 0.2.23. Silniki AMD, Intel i Mac są bez zmian. Czekające żądania startują wcześniej. Na kartach 24 GB część pamięci kontekstu schodzi do pamięci RAM, gdy dzięki temu cały model zostaje na karcie. Długi dokument daje po restarcie tę samą odpowiedź na RTX 5090, RTX PRO 6000, 5000, 4500 i 4000 oraz na DGX Spark. Dawny, nieco szybszy tryb wraca przez `STRATA_INK_5090_PF_ATOMIC=1`. Na kartach 8 GB przy 32 lub więcej użytkownikach brakuje pamięci, tak jak w 0.1.70. Tam zostaje `--parallel 16` albo mniej.

Na Windowsie naprawiono awarię przy starcie z modelami GGUF. Pięć silników Qwen na Windows jest przebudowanych jako 0.1.70. Awaria silnika jest zgłaszana jako błąd silnika, a nie brak pamięci RAM. Przed wydaniem tę poprawkę pokrył test jednostkowy i test startu na RTX 5070, bez uruchomienia prawdziwego modelu GGUF. `strata launch` nie zamraża się już na kilka sekund po naciśnięciu klawisza. Program pamięta port, którego użył, gdy system trzyma port 47831, na przykład przy WSL, Hyper-V albo Dockerze. Nieudany krok narzędzia znika, gdy to samo wywołanie się uda. Jest ustawienie „Hide failed steps”. W katalogu modeli jest Ornith-1.5-35B-A3B.

Notatki podają też, że instalator Windowsa przed wydaniem puszczono na komputerze, który już miał Stratę. potwierdzone

Źródła: [wydanie v0.2.23](https://github.com/Niko1221/Strata/releases/tag/v0.2.23),
[instalator Windows](https://github.com/Niko1221/Strata/releases/download/v0.2.23/Strata-0.2.23-windows-x64-setup.exe),
[suma pliku](https://github.com/Niko1221/Strata/releases/download/v0.2.23/SHA256SUMS.txt)

### Ollama

Ollama **0.40.19**, część: klient Windows. To najnowsze stabilne wydanie, z 26.11.2026. Na Macu z Metal model Inkling 2 szybciej liczy krótką historię, poniżej 1024 kluczy. W opisie tej zmiany pozostałe zaplecza są bez zmian. W tym samym opisie Inkling 2 słabe propozycje robocze, poniżej jednej dziesiątej szansy najlepszego kandydata, są pomijane. Sprawdzenie losuje według ustawień zapytania, więc treść odpowiedzi zostaje ta sama. Runner MLX trzyma bardziej zwarte bufory historii Engram. Notatka nie mówi, co to zmienia w rozmowie. Silnik llama.cpp w tej wersji to b12734, w 0.40.18 był b12651. Notatki nie opisują nowej czynności z tej zmiany silnika. Instalator Windowsa to OllamaSetup.exe. potwierdzone

Źródła: [wydanie v0.40.19](https://github.com/ollama/ollama/releases/tag/v0.40.19),
[Inkling 2](https://github.com/ollama/ollama/pull/19881),
[bufory Engram](https://github.com/ollama/ollama/pull/19913),
[llama.cpp b12734](https://github.com/ollama/ollama/pull/19917),
[instalator Windows](https://github.com/ollama/ollama/releases/download/v0.40.19/OllamaSetup.exe),
[suma pliku](https://github.com/ollama/ollama/releases/download/v0.40.19/sha256sum.txt)

### Docker Desktop

Docker Desktop **4.101.0**, część: klient Windows. To najnowsze wydanie, z 30.11.2026. Aktualizacja może dojść w ciągu tygodnia od tej daty. Maszyna wirtualna Docker VMM jest już ogólnie dostępna. W ustawieniach, w General, potem Virtual Machine Manager, da się ją wybrać i zatwierdzić Apply & restart. Na Windowsie x86_64 potrzebne są funkcje Windows Hypervisor Platform i Virtual Machine Platform. Gdy maszyna ma mniej niż 4 GB pamięci, program podnosi przydział do 4 GB. VMM oddaje nieużywaną pamięć do systemu, skraca start silnika i kontenerów oraz przyspiesza pliki między kontenerem a dyskiem. To osobna maszyna obok WSL 2. Obrazy, kontenery i wolumeny nie przenoszą się przy zmianie maszyny. Da się stawiać klastry kind na Kubernetesie 1.37 i nowszym, gdy konfiguracja jest w formacie v1beta4. Na Windowsie z zapleczem WSL 2 i kartą NVIDIA jest urządzenie `nvidia.com/gpu`, więc `docker run --device nvidia.com/gpu=all` i narzędzia CDI widzą kartę. Aktualizacja do 4.100 chowała istniejące obrazy i kontenery, bo przełączała instalację na magazyn containerd. W 4.101.0 znowu je widać. Nie zostały skasowane. Nowa sieć nie może mieć podsieci nachodzącej na wewnętrzną sieć programu, na przykład 192.168.0.0/16, a kontener nie dostanie stałego adresu z tej sieci. To poprawka CVE-2026-133304. W wydaniu są też nowsze Docker Compose 5.8.1, Engine 29.10.1 i Buildx 0.39.0. Na Windowsie instalacja ze sklepu Microsoftu nie pada już przy wyłączonej funkcji Virtual Machine Platform. Gdy instalacja dodała grupę docker-users, program prosi o wylogowanie i zalogowanie, a nie mówi, że użytkownika w grupie nie ma. Program nie wyłącza już w jądrze WSL 2 zagęszczania pamięci, które psuło połączenia w innych dystrybucjach WSL. W wydaniu są też drobne poprawki: panel nie pada po dobie pracy błędem „too far apart with stepSize of 1 second”, a nieudane odświeżenie tokenu za WAF albo proxy nie wylogowuje. Instalator Windowsa to Docker Desktop Installer.exe, kompilacja 247714. potwierdzone

Źródła: [notatki 4.101.0](https://docs.docker.com/desktop/release-notes/#41010),
[Docker VMM](https://docs.docker.com/desktop/features/vmm/),
[instalator Windows](https://desktop.docker.com/win/main/amd64/247714/Docker%20Desktop%20Installer.exe),
[suma pliku](https://desktop.docker.com/win/main/amd64/247714/checksums.txt)

### Telegram Desktop

Telegram Desktop **7.4.7**, część: klient Windows. To najnowsze wydanie, z 26.11.2026. Do relacji (stories) da się dodać muzykę. Z listy relacji da się przerwać wysyłanie, które jeszcze trwa. Na Windowsie poprawiono rysowanie tekstu. W wydaniu są też poprawki awarii i drobne poprawki. Instalator Windowsa to td-setup-win-x64-7.4.7.exe. potwierdzone

Źródła: [changelog](https://github.com/telegramdesktop/tdesktop/blob/dev/changelog.txt),
[wydanie v7.4.7](https://github.com/telegramdesktop/tdesktop/releases/tag/v7.4.7),
[instalator Windows](https://github.com/telegramdesktop/tdesktop/releases/download/v7.4.7/td-setup-win-x64-7.4.7.exe)

### Handy

Handy **0.10.2**, część: klient Windows. To najnowsze wydanie, z 24.11.2026. Da się ustawić język programu na tajski albo węgierski. Dźwięk włączenia i wyłączenia mikrofonu bierze wielkość bufora z urządzenia, na którym gra. Po aktualizacji z 0.9 ten dźwięk gra też tam, gdzie stały bufor 2048 klatek był odrzucany, na przykład na części słuchawek Bluetooth. Na macOS autor wydania liczy, że program nie stanie już na ekranie pierwszego uruchomienia. Handy na macOS nie czyści już uprawnień dostępności przed pytaniem o nie, bo to czyszczenie blokowało instalację. Plik dla Windowsa to Handy_0.10.2_x64-setup.exe. potwierdzone

Źródła: [wydanie v0.10.2](https://github.com/cjpais/Handy/releases/tag/v0.10.2),
[tajski](https://github.com/cjpais/Handy/pull/2529),
[węgierski](https://github.com/cjpais/Handy/pull/2549),
[bufor dźwięku](https://github.com/cjpais/Handy/pull/2525),
[uprawnienia macOS](https://github.com/cjpais/Handy/pull/2552),
[instalator Windows](https://github.com/cjpais/Handy/releases/download/v0.10.2/Handy_0.10.2_x64-setup.exe)

### Bitwarden

Bitwarden **2026.11.0**, część: klient Windows. To najnowsze wydanie programu na komputer, z 19.11.2026. Od 19 listopada nowy wygląd schodzi stopniowo, przez parę tygodni, do programu na komputerze, strony i rozszerzeń u osób na chmurze Bitwardena. Konta hostowane u siebie dostaną ten wygląd z późniejszym serwerem. Od tej wersji zablokowanie albo odblokowanie jednej podłączonej aplikacji robi to samo w pozostałych na tym samym komputerze. Rozszerzenie i strona w tej samej przeglądarce są spięte od razu. Program na komputerze dochodzi po włączeniu w rozszerzeniu pozycji „Synchronize unlock with desktop”: program musi być uruchomiony i zalogowany na to samo konto. Chrome i Edge łączą się z programem i ze stroną, Firefox tylko z programem. Telefon tego stanu nie dzieli. Do każdej aplikacji logujesz się osobno, bo synchronizacja dotyczy zamka, nie logowania. Nowe konta od wersji 2026.11.0 używają nowszych algorytmów szyfrowania sejfu, klucza publicznego i podpisów. Istniejące konta mają to dostać później, a nowa wersja whitepaperu ukaże się, gdy zmiana zacznie schodzić do nowych kont. Pliki instalatora na GitHubie mają od tej wersji przedrostek bit- dla zwykłej wersji i oss- dla otwartej. Zainstalowany program aktualizuje się sam. Skrypt, który ściąga plik wprost z GitHuba, musi użyć nowej nazwy, na przykład bit-Bitwarden-Installer-2026.11.0.exe. W wydaniu są też drobne poprawki. potwierdzone

Źródła: [notatki wydań](https://bitwarden.com/help/releasenotes/),
[wydanie desktop 2026.11.0](https://github.com/bitwarden/clients/releases/tag/desktop-v2026.11.0),
[wspólny zamek](https://bitwarden.com/help/synchronized-unlock/),
[nowy wygląd](https://bitwarden.com/blog/2026-design-update/),
[instalator Windows](https://github.com/bitwarden/clients/releases/download/desktop-v2026.11.0/bit-Bitwarden-Installer-2026.11.0.exe)

![Nowy wygląd Bitwardena: rozszerzenie, strona sejfu i okno programu.](assets/bitwarden/01-2026-12-01-desktop-2026-11-0.jpg)

## 2026-11-30

### OpenBot

OpenBot 0.81.3, część: serwer i klient na komputer, w tym Windows. Changelog z 30.11 podaje ten numer jako najnowszy. Przy linii, że agent zatrzymał się przed końcem prośby, jest przycisk „Keep working”: wysyła wiadomość, żeby jechał dalej od miejsca przerwania. Działa też na podłączonym serwerze i w kliencie web. Agent sam ciągnie długą prośbę, na przykład listę wielu pozycji, dopóki kolejne tury coś robią. Zatrzymuje się po trzech turach z rzędu bez postępu albo po 30 automatycznych kontynuacjach. Gdy zrobił mniej pozycji, niż prośba kazała, albo pyta, czy jechać dalej z pracą, którą już zlecono, sprawdzenie końca każe mu jechać. Krótki styl odpowiedzi nie skraca już zakresu pracy. Drobiazg, taki jak nazwa albo format pliku, agent wybiera sam i mówi, co wybrał. Pyta tylko wtedy, gdy odpowiedź zmienia wynik. Linia o zatrzymaniu z otwartymi krokami planu pokazuje się też wtedy, gdy agent w ostatniej turze dał odpowiedź. Wiadomość wysłana po tej linii wznawia otwarte kroki sama. Serwer trzyma stałe połączenie z usługą konta, żeby członkowie mogli w kilka sekund widzieć, że serwer zszedł. To połączenie nic nie robi, dopóki usługa konta nie włączy obecności serwera, a ta jest teraz wyłączona. Dopiero wtedy aplikacja na komputerze i klient web pokazują podłączony serwer jako offline od razu i łączą się z powrotem w mniej niż sekundę. Serwer też musi mieć tę wersję. Na Windowsie OpenBot rzadziej zamiera po aktualizacji oraz przy sprawdzaniu, uruchamianiu i zatrzymywaniu programów agentów, także Codex i lokalnego serwera MCP. Gdy Claude Code nie znajdzie zapisanej sesji czatu w chwili startu wiadomości, OpenBot zakłada nową sesję z historią i wysyła wiadomość jeszcze raz. Wcześniej każda wiadomość kończyła się „No conversation found with session ID”, także w rozmowach z WhatsApp i innych czatów. Na podłączonym serwerze czat agenta w aplikacji na komputerze nie przestaje się odświeżać po kolejnych poleceniach. Gdy Google zablokuje modele Gemini planu do godziny resetu („Individual quota reached”), agent Antigravity czeka do tej godziny i pokazuje, kiedy limit wraca, albo przechodzi na model zapasowy. Instalator Windows OpenBot-0.81.3-x64.exe jest na GitHubie. Strona pobierania nie podawała osobnego numeru. Android zostaje przy 1.4.15. potwierdzone

Źródła: [changelog OpenBot 0.81.3](https://openbot.run/changelog#v0-81-3),
[wydanie v0.81.3](https://github.com/nightly-labs/openbot/releases/tag/v0.81.3),
[instalator Windows](https://github.com/nightly-labs/openbot/releases/download/v0.81.3/OpenBot-0.81.3-x64.exe)

### Grok Bot

Kompilacja testowa 1.4.0-pre.67 (jeszcze nie w stabilnym instalatorze; może się nie ukazać). Przy kasie zamówienia widać etykietę rezerwacji. zgłoszone [blankspeaker](https://x.com/blankspeaker/status/2127280362716057936)

![Karta 1.4.0-pre.67: etykieta rezerwacji przy kasie zamówienia.](assets/grok-bot/27-2026-11-30-pre67.jpg)

W 1.4.0-pre.66 na stronie finansów da się stuknąć gotowe polecenie: znaleźć wydatki do obcięcia, wychwycić nowe obciążenia albo przygotować się do podatków. Import bazy zdalnego edytora VS Code jest w tej kompilacji, domyślnie wyłączony i bez ekranu. Późniejszy wpis pokazuje te same polecenia jako test. zgłoszone [blankspeaker, pre.66](https://x.com/blankspeaker/status/2127183672373899357), [test poleceń](https://x.com/blankspeaker/status/2127201637974544684)

![Karta 1.4.0-pre.66: polecenia na stronie finansów oraz wyłączony import bazy edytora.](assets/grok-bot/28-2026-11-30-pre66.jpg)

## 2026-11-29

### OpenBot

OpenBot 0.81.2, część: serwer i klient na komputer, w tym Windows. Changelog z 29.11. Darmowe kredyty idą na jedno konto na skrzynkę Gmail. Adresy, które różnią się tylko kropkami albo dopiskiem po plusie, liczą się jako jedna skrzynka. Konta, które darmowe kredyty już mają, zostają z nimi. W ustawieniach rozszerzenia przeglądarki jest przełącznik „Share browser tabs”. Po aktualizacji dzielenie kart zostaje włączone. Wyłączenie zatrzymuje agentów przed widzeniem i używaniem otwartych kart. Adresy udostępnionych kart nie mają już ciągu zapytania ani fragmentu strony, a przy wyłączonym dzieleniu rozszerzenie nie trzyma w tle połączenia z serwerem. Jeden dostawca trzyma do 100 kont, wcześniej limit był 20. Na podłączonym serwerze, żeby ogarnąć więcej niż 20 kont jednego dostawcy, tę wersję muszą mieć serwer i urządzenie, z którego się łączysz. Agent może klikać, pisać i przewijać w karcie Chrome, którą dzielisz przez rozszerzenie, także gdy ta karta nie jest na wierzchu. Gdy na pasku mieści się jeden pierścień zużycia dostawcy z wieloma kontami, widać konto z największym zapasem. Wiadomość na kanale, której nie da się wysłać, mówi dlaczego: brak połączenia, kanał w archiwum, albo że serwer przyjął wiadomość, ale OpenBot jej nie potwierdził, i wtedy nie proponuje drugiej wysyłki. Wykres zużycia pokazuje wartości dnia pod wskaźnikiem. Po zmianie serwera w aplikacji na komputerze workspace drugiego serwera pojawia się, gdy jest gotowy, bez półtorasekundowej animacji startu. Tura Mistral kończy się, gdy wywołanie narzędzia milczy 30 minut: czat pokazuje „Mistral stopped responding, so OpenBot ended this turn”. Na podłączonym serwerze serwer też musi mieć tę wersję. Telefon znowu dostaje powiadomienia WhatsApp, gdy numer WhatsApp jest podłączony do OpenBota. Zakładka Workflows podłączonego serwera nie powtarza błędu „The host returned data that this app could not safely use.”, gdy saldo kredytów ma część dziesiętną, na przykład 12,5. Aplikacja na komputerze i klient web pokazują to saldo. Na podłączonym serwerze serwer MCP dodany przez członka działa tylko w agentach, którymi ten członek zarządza. Członek nie widzi wartości środowiska i nagłówków serwera MCP, którego nie może zarządzać: nazwy zostają, wartości są kropkami. Członek tylko do podglądu agenta nie zmieni już jego nazwy, obrazka ani miejsca w pasku. Przy pierwszym starcie tej wersji serwer raz ogranicza wcześniej dodane serwery MCP członków do agentów, którymi teraz zarządzają. Na openbot.run płatność, kredyty, licencja albo kasa sprawdzają od razu, że logowanie nadal jest ważne. Odwołane logowanie albo usunięty członek może jeszcze działać najwyżej 60 sekund, bo część odczytów idzie najpierw z kopii bazy. Menu, dymki i wybór modelu są znowu pełne na komputerze, który rysuje na procesorze, na przykład w maszynie wirtualnej albo na pulpicie zdalnym. Logowanie do Gemini używa zmiennych ze ścieżki Server settings, Providers, Gemini, Environment, także proxy. Rozszerzenie Chrome nie czeka bez końca na wyłączony serwer: otwiera pierwszy włączony i zapamiętuje wybrany na później. Wiadomość do agenta Codex w trakcie pracy dostaje odpowiedź także wtedy, gdy Codex skończy turę, zanim ją przeczyta. Strona pobierania nie podawała osobnego numeru. Android zostaje przy 1.4.15. potwierdzone

Źródła: [changelog OpenBot 0.81.2](https://openbot.run/changelog#v0-81-2),
[wydanie v0.81.2](https://github.com/nightly-labs/openbot/releases/tag/v0.81.2)

### Grok Bot

W 1.4.0-pre.64 jest przełącznik zmiany marki stron pomocniczych. Jest wyłączony i niepodpięty do żadnego ekranu. zgłoszone [blankspeaker](https://x.com/blankspeaker/status/2127062409672343728)

![Karta 1.4.0-pre.64: wyłączony przełącznik zmiany marki stron pomocniczych.](assets/grok-bot/29-2026-11-29-pre64.jpg)

W 1.4.0-pre.62 jest wiersz automatyzacji, który ma chronić kod. Jest wyłączony i nie ma do niego ekranu. zgłoszone [blankspeaker](https://x.com/blankspeaker/status/2126941391377060267)

![Karta 1.4.0-pre.62: wyłączony wiersz ochrony kodu.](assets/grok-bot/30-2026-11-29-pre62.jpg)

Kompilacja testowa 1.4.0-pre.61 (jeszcze nie w stabilnym instalatorze; może się nie ukazać). Bot może kupić od razu i pominąć osobne sprawdzenie podatku i kosztów wysyłki. zgłoszone [blankspeaker](https://x.com/blankspeaker/status/2126881476096749647)

![Karta 1.4.0-pre.61: zakup od razu, bez osobnego sprawdzenia podatku i wysyłki.](assets/grok-bot/23-2026-11-29-pre61.jpg)

W 1.4.0-pre.60 jest strona finansów: kwota, saldo, waluta, termin i instytucja, oraz eksport do CSV. Osobny wpis z tej samej kompilacji mówi, że konta widać w jednym miejscu, transakcje mają kwoty i daty, a salda są według instytucji i terminu. zgłoszone [blankspeaker, pre.60](https://x.com/blankspeaker/status/2126820835562602680), [konta i CSV](https://x.com/blankspeaker/status/2126861581913120988)

![Karta 1.4.0-pre.60: strona finansów z eksportem do CSV.](assets/grok-bot/24-2026-11-29-pre60.jpg)

## 2026-11-28

### Grok Bot

W 1.4.0-pre.59 zniknęły te komunikaty: że Bot nie odpowiedział, bo konto Cursor ma nieopłaconą fakturę albo wyczerpany limit; że plik jest za duży na tekst i że Google Drive albo OneDrive w aplikacji Grok Bota go przechowa; że połączenie z Twojego numeru właśnie doszło i że na tej rozmowie Bot tylko mówi; instrukcja kciuka w górę albo w dół na karcie zgody, w tym sformułowania „allow once” i „approve or deny”, oraz że prośba wygasa po 10 minutach; że jesteś tu, bo dodano Cię jako opiekuna tego Bota i możesz zmieniać to, co jest na nim zapisane dla wszystkich; prośba, żeby najpierw dalej budować albo testować Bota, z dopiskiem, że uwagi czynią go przydatniejszym dla zespołu; wyjaśnienie, że Boty mają własny komputer, logują się do narzędzi, kończą pracę i wracają, gdy trzeba Twojej decyzji; dopisek, że wtyczki, pliki i inne informacje zostają prywatne. zgłoszone [blankspeaker](https://x.com/blankspeaker/status/2126760708193042563)

![Karta 1.4.0-pre.59: osiem usuniętych komunikatów.](assets/grok-bot/25-2026-11-28-pre59.jpg)

W 1.4.0-pre.56, domyślnie wyłączone: przełącznik grup czatów w pasku bocznym oraz przełącznik ukrywania opisów w tacce poleceń ze ukośnikiem. zgłoszone [blankspeaker](https://x.com/blankspeaker/status/2126580027060027848)

![Karta 1.4.0-pre.56: grupy czatów w pasku i ukrywanie opisów poleceń, oba wyłączone.](assets/grok-bot/26-2026-11-28-pre56.jpg)

Kompilacje testowe 1.4.0-pre.54 i pre.55 (jeszcze nie w stabilnym instalatorze; może się nie ukazać). W pre.55 zbyt częste klikanie pokazuje prośbę, żeby spróbować za chwilę; pole dodawania osób prosi o imię albo e-mail; zniknęła prośba o włączenie poczty i ostrzeżenie, że Bot nie wyśle ani nie odbierze maila, dopóki jej nie włączysz. zgłoszone [blankspeaker](https://x.com/blankspeaker/status/2126519132183220355)

![Karta Grok Bot 1.4.0 Preview, build 1.4.0-pre.55: Press cooldown message, Add people by name or email i Email mail prompt removed. Podpis @blankspeaker.](assets/grok-bot/19-2026-11-28-pre55.jpg)

W pre.54, domyślnie wyłączone: strona może napisać, że najpierw pyta albo że czyta i zmienia rzeczy, i może pokazać wszystkie konektory; logowanie konektora na komputerze może użyć dokumentu tożsamości klienta. zgłoszone [blankspeaker](https://x.com/blankspeaker/status/2126458913327632741)

### OpenBot

OpenBot Mobile 1.4.15, część: klient Android. Changelog telefonu z 28.11 podaje ten numer jako najnowszy.
Na tej samej stronie znacznik „In review” jest przy iOS. Sekcja New to głównie aplikacja na zegarek, więc jej
tu nie przepisuję. Na Androidzie dyktowanie w czacie trwa, aż stukniesz Stop. Wcześniej na części telefonów
urywało się po około 10 sekundach, bez komunikatu, i dalsze słowa nie wchodziły do wiadomości. Po aktualizacji
ze sklepu, gdy język dyktowania jest Automatic, rozpoznawanie na telefonie słucha języka klawiatury, a nie
pierwszego języka z ustawień telefonu. Pole długiej wiadomości nie czyści się i nie skacze do starszego
fragmentu, gdy przerwiesz pisanie. Twoja wiadomość pokazuje się przed wierszem „Thinking”. Zmiana dostawcy,
modelu albo poziomu rozumowania w trakcie pracy zapisuje się od razu i obowiązuje od następnej tury.
Pierścienie limitu na górze listy agentów pokazują, dla każdego dostawcy, konto z największym zapasem.
Gemini na tej liście ma „No usage reading”, bez paska, tak jak na komputerze. Gdy serwer jest offline,
aplikacja czeka 15 sekund przed następną próbą i podwaja odstęp aż do 5 minut, a budzi tylko serwery
hostowane. Połączenie zostaje, gdy maszyna Signal serwera stanie albo się przeniesie; changelog wymaga
wtedy nowej wersji serwera. Serwer i klient na komputer zostają przy 0.81.1. APK 1.4.15, build 37, jest
na GitHubie jako prerelease z 28.11. Na stronie pobierania nie było osobnego numeru. Sklepu Google Play
nie otwierałem. potwierdzone

Źródła: [changelog Androida 1.4.15](https://openbot.run/changelog?platform=mobile#mobile-v1-4-15),
[APK 1.4.15](https://github.com/nightly-labs/openbot/releases/tag/android-v1.4.15),
[pobieranie Androida](https://openbot.run/download/android)

![Changelog 1.4.15 z 28.11. Znacznik „In review” jest przy iOS. Sekcja New zaczyna się od aplikacji na zegarek.](assets/openbot/01-2026-11-28-mobile-1-4-15.png)

OpenBot 0.81.1, część: serwer i klient na komputer, w tym Windows. Na pasku zużycia każdy pierścień
ma znacznik tempa: pokazuje, ile limitu zostałoby, gdyby zużywać go równo do resetu. Gdy pierścień kończy się
przed znacznikiem, limit schodzi szybciej niż tempo. Po aktualizacji Signal serwery i aplikacje łączą się
z powrotem w kilka sekund. Wcześniej taka aktualizacja mogła trzymać serwer offline około 5 minut, bo każdy
serwer odpytywał usługę konta w tej samej chwili. Rozszerzenie Chrome przy starcie nie otwiera już serwera,
który ukryłeś: bierze ostatnio używany, a gdy ten jest ukryty, pierwszy nieukryty. Terminal w przeglądarce
agenta, na przykład konsola Proxmox, ma znowu zwykłą wielkość liter. OpenBot używa teraz Electron 45.3.4.
Po poleceniu /compact u agenta Claude czat pokazuje tylko „Context compacted”, bez błędu
„Claude ended the turn with no answer”. Tura Gemini, która użyła narzędzi OpenBota, nie jest już oznaczana
jako nieudana, gdy narzędzia ładują się wolno. Na podłączonym serwerze serwer też musi mieć tę wersję.
Zdjęcia agentów, obrazki kanałów i podgląd załączników z podłączonego serwera widać znowu w aplikacji
na komputerze. Na stronie pobierania nie było osobnego numeru tylko dla Windowsa.
potwierdzone

Źródła: [changelog OpenBot](https://openbot.run/changelog#v0-81-1),
[wydanie v0.81.1](https://github.com/nightly-labs/openbot/releases/tag/v0.81.1)

## 2026-11-27

### Grok Bot

@blankspeaker, kompilacje testowe 1.4.0-pre.45 → pre.53. To nie jest stabilne wydanie. Z grupowych czatów, w których zgodziłeś się dzielić konektorami, widać listę osób i to, czy pytać może każdy, czy tylko Twoje prośby się liczą. Zniknęła podpowiedź, że czat grupowy zużywa więcej, bo kilka Botów obrabia każdą wiadomość, oraz sugestia, żeby pisać z jednym Botem. W tej kompilacji zniknęły też ostrzeżenie o procencie tygodniowego limitu, komunikat że limit się wyczerpał, oraz potwierdzenie „konto zaktualizowane”. Gdy rezerwacji lotu nie da się potwierdzić u linii, Bot ma powiedzieć, że i tak może dojść do skutku, i nie rezerwować tego lotu drugi raz. zgłoszone [blankspeaker, pre.45–pre.49](https://x.com/blankspeaker/status/2126313441162142059)

![Grok Bot Daily Preview 1.4.0-pre.45 → pre.49. Podpis @blankspeaker.](assets/grok-bot/20-2026-11-27-pre45-49.jpg)

W pre.49 doszedł brązowy indyk w wyborze kształtu, w kompilacji jest, domyślnie wyłączony. Nima Owji pokazuje ten sam motyw jako awatar na Święto Dziękczynienia, w kilku kolorach. zgłoszone [blankspeaker](https://x.com/blankspeaker/status/2126217781809164637), [nima_owji](https://x.com/nima_owji/status/2126296069164466595)

![Awatar indyka, który Nima Owji pokazuje jako motyw na Święto Dziękczynienia, w kilku kolorach.](assets/grok-bot/21-2026-11-27-turkey.jpg)

pre.50: przy konfiguracji jest wybór własnego urządzenia każdego członka albo jednego wspólnego, do którego Grok Bot może dołączyć przez Tailscale. zgłoszone [blankspeaker](https://x.com/blankspeaker/status/2126315577786663310)

pre.51 i osobna notatka o teście: Bot może napisać, że znalazł specjalną ofertę, także z warunkiem, i oznaczyć ją krótką etykietą „special deal” albo „Special Bot deal”. Osobny wpis mówi, że przy ofercie da się otworzyć jej warunki. Jeszcze niepubliczne. zgłoszone [blankspeaker, pre.51](https://x.com/blankspeaker/status/2126340106038682107), [warunki oferty](https://x.com/blankspeaker/status/2126395966882550115)

pre.52: jeden stały adres e-mail dla wszystkich Botów na koncie (zapis i potwierdzenia); po włączeniu adresu nie da się zmienić. Gdy połączenie z Twojego numeru się zestawi, Bot mówi, że może tylko rozmawiać i nie czyta wiadomości ani nie robi nic poza rozmową. Są też etykiety Recommended groups i Recommended people. zgłoszone [blankspeaker](https://x.com/blankspeaker/status/2126380801063612786)

![Karta 1.4.0-pre.52: wspólny adres Botów, informacja że rozmowa jest tylko głosowa, oraz etykiety polecanych grup i osób.](assets/grok-bot/22-2026-11-27-pre52.jpg)

pre.53, domyślnie wyłączone: przeglądarka w piaskownicy ma ustawienie języka przy wyjściu; strony dostają API danych obok widżetów, przycisków rutyn i konektorów. zgłoszone [blankspeaker](https://x.com/blankspeaker/status/2126398434039267423)

Nima Owji napisał 26.11, że szykuje się darmowy Grok Bot, a 27.11 że zespół poprawia limity płacących i że dostęp zaczynają dostawać też użytkownicy bez planu. W oficjalnym changelogu tego nie ma. zgłoszone [26.11](https://x.com/nima_owji/status/2125999756392730801), [27.11](https://x.com/nima_owji/status/2126222212206084318)

### OpenBot

OpenBot 0.81.0, część: serwer i klient na komputer, w tym Windows. Na płótno da się położyć wideo
(MP4, MOV) i dźwięk (MP3, M4A, WAV, AAC, OGG, FLAC): upuszczeniem, wklejeniem albo wgraniem, tak jak zdjęcie.
Krok zasobu odtwarza klip i może wysłać go do agenta albo do kroku wideo, którego model przyjmuje wideo lub
dźwięk. Na podłączonym serwerze serwer musi mieć tę wersję. Nowe ustawienie serwera „Load remote content in
chats” (Server Settings, General, Privacy) jest domyślnie wyłączone. Dopóki jest wyłączone, czat nie ładuje
nic z innych stron, aż klikniesz: zdjęcie pokazuje „Load picture”, podgląd strony HTML jest bez skryptów,
aż wybierzesz „Run page”. Ustawienie zmienia właściciel albo administrator i dotyczy wszystkich na serwerze,
na komputerze, w kliencie web i na telefonie. W rozszerzeniu Chrome da się wkleić obrazki do czatu agenta,
wątku i kanału. Serwer z wieloma agentami mniej obciąża procesor przy otwieraniu i przewijaniu rozmowy
i trzyma do 64 MB bazy w pamięci, nie około 2 MB. Serwer w tej wersji powiadamia też widżety Apple Watch
o zmianie stanu agentów. potwierdzone

Źródła: [changelog OpenBot](https://openbot.run/changelog#v0-81-0),
[wydanie v0.81.0](https://github.com/nightly-labs/openbot/releases/tag/v0.81.0)

OpenBot Mobile 1.4.14.2, część: klient Android (ten sam numer changelog podaje też przy iOS;
tu jest tylko to, co dotyczy Androida albo serwera). W ustawieniach serwera przy kontach puli doszedł wybór
Spread: agenci idą na konta z największym zapasem limitu. Fill first zostaje domyślne. Serwer musi mieć
nową wersję OpenBota. Da się nacisnąć Wyślij w trakcie dyktowania: aplikacja kończy nagranie, czeka na pełny
zapis i wysyła wiadomość raz. Gdy rozpoznawanie mowy padnie, nie wysyła. Po zerwaniu połączenia z serwerem
ponowienia są po 0,5, 1,2, 2,7 i 4,8 s, a po pięciu nieudanych po 15 s. Włączenie albo wyłączenie VPN lub
Tailscale nie zrywa już całej pracy: aplikacja szuka nowej ścieżki i wczytuje workspace tylko wtedy, gdy
stara ścieżka padła. Połączenie przez przekaźnik OpenBota przechodzi na bezpośrednią ścieżkę, gdy taka jest,
na przykład w tej samej sieci Wi-Fi. Link do fragmentu pliku, taki jak guide.md#install, otwiera plik.
Gdy rutyna kończy się „nic do zgłoszenia”, ale i tak zostawia wiadomość, na telefonie da się ją przeczytać
po stuknięciu wiersza rutyny. potwierdzone

Źródło: [changelog Androida](https://openbot.run/changelog?platform=mobile#mobile-v1-4-14-2)

## 2026-11-26

### Grok Bot

TestingCatalog: zwykłe czaty zużywają około 11% mniej, a rutyny do 50% mniej. To nie jest wpis changelogu. 15.11 Sam Sokolin z zespołu podawał około 7% i do około 15% przy rutynach. zgłoszone [TestingCatalog](https://x.com/testingcatalog/status/2126069984011178293)

TestingCatalog: Quick Chat ma iść skrótem z dowolnej aplikacji, także gdy okno Grok Bota jest zamknięte. Na jego zrzucie Option+Space otwiera kilka takich okien. W kodzie 1.3.0 skrót Quick Chat już był. zgłoszone [TestingCatalog](https://x.com/testingcatalog/status/2125749051048046703)

### OpenBot

OpenBot Mobile 1.4.14, część: klient Android. Właściciel i administrator ustawiają na telefonie
„Threads at the same time” i „Parallel threads per agent” (Server Settings, Agents). Wcześniej było to tylko
na komputerze. Da się ukryć serwer na liście; ukrycie jest na koncie, więc znika też na komputerze i w kliencie
web. Da się usunąć z listy serwer jednego ze swoich komputerów. Rutyna jednorazowa: w „When to run” wybierasz
Once, datę i godzinę. Serwer musi umieć pokazać takie rutyny. W ustawieniach rozmów jest przełącznik pełnoekranowego
aparatu. Gdy strona w przeglądarce agenta prosi o lokalizację, telefon pyta: Block, Allow always albo Allow.
Allow wysyła położenie telefonu tylko do tej karty. Tego samego dnia changelog ma też 1.4.14.1, bez sekcji New,
same poprawki. Plik APK na GitHubie to 1.4.14, build 34, z 26.11: uniwersalny APK ze sklepu, z podpisem aplikacji
z Google Play. To prerelease, żeby nie stał się najnowszym wydaniem aplikacji na komputer. Sklepu Google Play
osobno nie otwierałem. potwierdzone

Źródła: [changelog Androida 1.4.14](https://openbot.run/changelog?platform=mobile#mobile-v1-4-14),
[1.4.14.1](https://openbot.run/changelog?platform=mobile#mobile-v1-4-14-1),
[APK 1.4.14](https://github.com/nightly-labs/openbot/releases/tag/android-v1.4.14),
[pobieranie Androida](https://openbot.run/download/android)

## 2026-11-24

### Grok Bot

Oficjalny changelog dopisał stabilne 1.3.0 (data wpisu 24.11, tytuł „Smarter Slack Bots, restock alerts, org controls”). 21.11 instalator 1.3.0 już leżał na serwerze, a strona changelogu kończyła się na 1.2.3. ExeAtlas 28.11 nadal podaje Windows 1.3.0 z tym samym SHA256 0a141fff…; OpenNavo podaje macOS 1.3.0 z 24.11. Nowszego publicznego numeru na Windows i macOS nie ma. potwierdzone [changelog xAI](https://x.ai/changelog/bot#v1.3.0), [ExeAtlas](https://exeatlas.com/en/download/grok-bot/), [OpenNavo](https://opennavo.com/apps/grok-bot/versions)

Slack: odpowiedź Bota, któremu oddałeś pracę, wraca w wiadomości prywatnej, z przyciskiem Connect, gdy tamtemu Botowi czegoś brakuje. Odpowiedź z wątku można pokazać też na kanale. Wiadomość da się przekazać jako link, a treść z prywatnej rozmowy zostaje w tej rozmowie. Wypowiedzenie imienia Bota w grupowej wiadomości prywatnej budzi go tak jak @. Adresat wpisu może poprosić o jego usunięcie. W rozmowie jeden na jeden Bot może odpisać w głównym oknie, a nie zawsze w wątku. potwierdzone [changelog xAI](https://x.ai/changelog/bot#v1.3.0)

Na rozmowie głosowej pytanie o produkt jest wypowiadane, a karty produktu trafiają do czatu. Bot podaje, kto był na spotkaniu, do którego dołączył. potwierdzone [changelog xAI](https://x.ai/changelog/bot#v1.3.0)

Karta wyprzedanego produktu ma „Notify me”: Bot pilnuje tego sprzedawcy i pisze, gdy towar wróci. Na iPhonie i Androidzie karta jednego produktu pokazuje „Buy now”, gdy da się kupić z czatu. W zamówieniu z kilkoma rzeczami klik pozycji otwiera stronę produktu z opcjami, które były w zamówieniu. Gdy na X Money brakuje środków, zakup jest odrzucany zanim powstanie karta i Bot prosi o doładowanie albo inną płatność. Karta odrzucona przez bank w sejfie ma stan „Needs an update”. potwierdzone [changelog xAI](https://x.ai/changelog/bot#v1.3.0)

Szkic maila może mieć Bcc, na karcie szkicu i w Mac Mail. Wcześniej Bcc było tylko w relacjach z kompilacji testowych. W edytowalnym szkicu Gmaila z podpisem jest „Remove signature”. potwierdzone [changelog xAI](https://x.ai/changelog/bot#v1.3.0)

Ustawienia pokazują urządzenia konta i pozwalają usunąć telefon, który jest offline. Wpisanie @ w czacie pokazuje też Boty zespołu, do których masz dostęp, a których jeszcze nie dodałeś. Widget otwarty przez pomocnika Bota, na przykład karta Salesforce, widać w Twoim czacie. Z podłączonym Ashby Bot odpowiada na pytania rekrutacyjne o kandydatów, rozmowy, oferty pracy i propozycje. potwierdzone [changelog xAI](https://x.ai/changelog/bot#v1.3.0)

Organizacja może ograniczyć członków do łączenia kont tylko we własnych domenach. Logowanie Microsoft kontem służbowym może przy okazji podłączyć Teams. Outlook, kalendarz i OneDrive rozróżniają konto służbowe i prywatne Outlook.com, Hotmail albo Live. Gdy Okta, Warp albo Salesforce zerwie połączenie, Bot przysyła krótką notatkę i kartę logowania. W Teams osoba bez konta Grok Bota i tak może dostać odpowiedź Bota zespołu, raz z wyjaśnieniem, co daje połączenie konta. Admin zespołu może wymagać zatwierdzenia, zanim ktoś wejdzie linkiem zaproszenia, i przeglądać prośby na zakładce Requests. potwierdzone [changelog xAI](https://x.ai/changelog/bot#v1.3.0)

Z dłuższej listy poprawek i zmian, też w changelogu: karta zgody na zakup kończy się stanem Approved, Declined albo Expired; hotele prowadzą ceną za noc w Twojej walucie; oznaczanie obrazu jest zawsze pod ręką (Mark up image na komputerze, Edit na telefonie); z planu osobistego da się założyć zespół i zaprosić ludzi w jednym oknie. Zniknęły przyciski pod kartami zakupów, znaczki Best, Cheapest i Fastest przy lotach oraz Book i Refresh prices pod kartą hotelu. potwierdzone [changelog xAI](https://x.ai/changelog/bot#v1.3.0)

Android: Google Play ma aktualizację z 24.11, a numer w danych strony to 1.27.0 (wcześniej 1.26.0). APKMirror ma ten sam numer, wgrany 23.11 o 13:44 czasu wschodniego. „What’s new” to nadal tylko „Bug fixes and improvements”. APK nie rozbierałem. potwierdzone [Google Play](https://play.google.com/store/apps/details?id=ai.x.grok.bot), [APKMirror 1.27.0](https://www.apkmirror.com/apk/spacex-super-intelligence/grok-bot/grok-bot-1-27-0-release/grok-bot-1-27-0-android-apk-download/)

## 2026-11-23

### Grok Bot

Grok Bot szykuje rutyny, które same kupują: w oknie „Let this routine buy” podajesz stronę przedmiotu,
cenę maksymalną (do 3000 $) i adres wysyłki; gdy rutyna znajdzie okazję, Bot kupuje jedną sztukę domyślną
kartą bez pytania, a potem wstrzymuje rutynę. Zgoda dotyczy tylko sklepu tego przedmiotu i wygasa po zmianie
rutyny (wtedy „Renew purchase permission” albo „Stop buying”). Funkcja nie jest jeszcze ogłoszona.
zgłoszone

Źródło: [nima_owji na X](https://x.com/nima_owji/status/2124735663664681326)

![Okno Grok Bota „Let this routine buy”: gdy rutyna znajdzie okazję, Grok Bot kupuje jedną sztukę
domyślną kartą bez pytania i wstrzymuje rutynę, tylko w sklepie tego przedmiotu. Pola: strona przedmiotu,
cena maksymalna w USD (przykład 79, limit do 3000 $), wysyłka na zapisany adres, przyciski Cancel i
Allow one purchase. Zdjęcie ze znakiem wodnym @nima_owji.](assets/grok-bot/01-2026-11-23-routine-buy.jpg)

![Okno Grok Bota „Let this routine buy” na ciemnym tle: zgoda na zakup wygasła, bo rutyna została
zmieniona; pozwalała kupować w {store} za {price} lub mniej. Przyciski Stop buying, Renew purchase permission
i Done. Zdjęcie ze znakiem wodnym @nima_owji.](assets/grok-bot/02-2026-11-23-purchase-permission-expired.jpg)

## 2026-11-21

### Grok Bot

Grok Bot 1.2.3 na Windows i macOS (18.11, obejmuje też 1.2.1 i 1.2.2): na stronie każdego konektora ustawisz
osobno dla każdego narzędzia „Always allow”, „Auto-review”, „Needs approval” albo „Blocked”.
potwierdzone

Źródła: [changelog xAI](https://x.ai/changelog/bot),
[ExeAtlas](https://exeatlas.com/en/download/grok-bot/)

Przycisk wiadomości w aplikacji MCP (MCP App) wstawia swój tekst do pola czatu, a Ty decydujesz, czy go wysłać;
działa dopiero po kliknięciu w aplikację. To jedyna nowa funkcja, którą widać w kodzie 1.2.3 względem 1.2.0,
bo pozostałe zmiany działają po stronie serwera. potwierdzone
z kodu

Źródło: [changelog xAI](https://x.ai/changelog/bot)

Rutyny: gdy rutyna potrzebuje ponownego zalogowania konektora, karta „połącz ponownie” przychodzi też jako
powiadomienie i wiadomość prywatna na Slacku lub w Teams; do czasu zalogowania rutyna pomija zaplanowane
uruchomienia; rutyna może czytać wcześniejszą rozmowę w czacie, w którym działa.
potwierdzone

Źródło: [changelog xAI](https://x.ai/changelog/bot)

Pamięć Bota jest podzielona na osobne części: osoby i organizacje, Twój profil, polecenia stałe i projekty.
potwierdzone

Źródło: [changelog xAI](https://x.ai/changelog/bot)

Bot najpierw używa konektora strony (albo pokazuje kartę połączenia), a dopiero potem otwiera przeglądarkę.
Prośba o post z X bez podłączonego X pokazuje kartę połączenia X. Każda odpowiedź zachowuje własną kartę MCP App.
Przy lotach Bot przechodzi kroki rezerwacji danej linii, a gdy nie może potwierdzić zakupu, wysyła Ci link zamiast
klikać ponownie. potwierdzone

Źródło: [changelog xAI](https://x.ai/changelog/bot)

Rejestracja w Grok Bocie wymaga ukończenia 18 lat. W zespołach admin może ograniczyć narzędzia wbudowanego
konektora GitHub, który domyślnie jest wyłączony, dopóki reguła MCP zespołu go nie dopuści. Zablokowane konektory
i narzędzia Bot nazywa wprost. potwierdzone

Źródło: [changelog xAI](https://x.ai/changelog/bot)

Poprawki w 1.2.3: zdjęcia i PDF-y wysłane z telefonu trafiają na komputer Bota; pasek limitu znika po dokupieniu
kredytów; ponowne „Send” na karcie szkicu nie zawiesza jej na „Sending”; brakujące narzędzia konektora są
przeładowywane w tej samej odpowiedzi; wydruk opublikowanych stron już się nie przycina.
potwierdzone

Źródło: [changelog xAI](https://x.ai/changelog/bot)

macOS: razem z 1.2.3 w Connect Apps → Mac pojawił się konektor Apple Mail („Search mail and draft replies”),
obok Wiadomości, Notatek, Przypomnień, Kalendarza, Lokalizacji i Kontaktów. Jest włączany po stronie serwera,
a w instalatorze 1.2.3 nie ma go w kodzie. zgłoszone

Źródła: [Kevin_Logan](https://x.com/Kevin_Logan/status/2123150629463867572),
[nzhurakov](https://x.com/nzhurakov/status/2123111767031324935)

![Okno Connect Apps w Grok Bocie na macOS, zakładka Mac: sekcja This Mac z połączonymi aplikacjami
Messages, Mail (Search mail and draft replies), Notes, Reminders, Calendar, Location i Contacts, każda z zielonym
znaczkiem Connected; u góry licznik 29 connected i przycisk Bot templates.](assets/grok-bot/03-2026-11-21-connect-apps-macos.jpg)

Na serwerze xAI jest już stabilny instalator Grok Bot 1.3.0 (Windows, wgrany 20.11 o 19:28 czasu warszawskiego).
Strona pobierania i changelog wciąż pokazują 1.2.3. potwierdzone
zgłoszone

Źródła: [instalator 1.3.0](https://downloads.cursor.com/grokbot/stable/win32-x64/1.3.0/Grok_Bot_1.3.0_Setup.exe),
[blankspeaker](https://x.com/blankspeaker/status/2123890488365522983)

1.3.0, Mac: Bot czyta i wysyła SMS-y/iMessage przez aplikację Wiadomości na Macu (domyślnie każdą wysyłkę
zatwierdzasz, opcjonalnie „Send without asking”) i wysyła e-maile przez Apple Mail.
z kodu zgłoszone

Źródło: [blankspeaker](https://x.com/blankspeaker/status/2123890488365522983)

1.3.0, aplikacja: „Quick chat” otwierany skrótem klawiszowym (opcjonalnie z Grok Botem uruchamianym w tle),
wątki otwierane obok głównego czatu, tagi i wyszukiwarka zadań, miejsce „Ideas” na pomysły Bota, sortowanie i
filtrowanie projektów oraz informacja, kto i kiedy utworzył lub zmienił element.
z kodu zgłoszone

Źródło: [blankspeaker](https://x.com/blankspeaker/status/2123890488365522983)

1.3.0, proponowane rutyny: Bot sam proponuje w czacie cykliczne zadanie (np. poranny skrót skrzynki w dni
robocze o 8:00), a Ty dodajesz je jednym kliknięciem „Add” albo odrzucasz.
z kodu zgłoszone

Źródło: [nima_owji](https://x.com/nima_owji/status/2123886810321256756)

![Okno Grok Bota (Mac), czat z Botem North desk: na pytanie What recurring work should I hand you? Bot
pokazuje kartę Suggested routine Weekday inbox brief, Weekdays at 8:00 AM, z opisem porannego skrótu trzech
najstarszych nieprzeczytanych wątków, licznikiem 1 of 2 i przyciskami Dismiss i Add; obraz ze znakiem wodnym
@nima_owji.](assets/grok-bot/04-2026-11-21-suggested-routine.jpg)

1.3.0, komputer Bota i bezpieczeństwo: w Ustawieniach są „Update”, „Reset” i „Recover Grok Bot's computer”
(odtworzenie z ostatniego snapshotu). Własne reguły auto-review dzielą się na „Allow without asking” i
„Always ask”, a reguły zespołu mają pierwszeństwo. Logowanie na stronach może iść przez 1Password lub kluczem USB
(YubiKey) na Macu, a hasła można importować do sejfu Bota.
z kodu zgłoszone

Źródło: [blankspeaker](https://x.com/blankspeaker/status/2123890488365522983)

1.3.0, zakupy i finanse: Bot płaci bez pytania do ceny z pokazanej karty produktu (plus zapas na podatek i
wysyłkę); jest adres wysyłki i wybór dostawy; rutyna może raz kupić produkt, gdy cena spadnie do ustalonego progu;
jednorazowe karty w Shop i potwierdzenia w Link. W kodzie są też ekrany finansów: transakcje, wydatki według
kategorii oraz pozycje i notowania z kont maklerskich („Show my holdings”, „Prices from your brokers”).
z kodu zgłoszone

Źródło: [blankspeaker](https://x.com/blankspeaker/status/2123890488365522983)

1.3.0, rezerwacje i połączenia: rezerwacja stolika w restauracji z podglądem na żywo, wynajem auta z
podsumowaniem ceny, inne terminy w tym samym hotelu, gdy pokoje się skończą, łączna cena pobytu. Przed telefonem
Bot pyta, czy dzwonić z numeru tymczasowego, czy z Twojego.
z kodu zgłoszone

Źródło: [blankspeaker](https://x.com/blankspeaker/status/2123890488365522983)

1.3.0, w kodzie, ale wyłączone flagami: dyktowanie (grok_bot_dictation), kanał aktywności, wersje skilli, tryb
deweloperski, wgrywanie pluginów jako ZIP, logi połączeń MCP, „mózg” na telefonie (sand_mobile_brain) i przejście
czatów grupowych w tryb tylko do odczytu („Group chats are going away”). Z kodu zniknęły flagi m.in. aplikacji
Apple, sprawdzania zużycia subskrypcji, karty weryfikacji telefonu, odkrywania Botów zespołu, edycji obrazów i
przymierzania ubrań, więc te funkcje są prawdopodobnie włączone na stałe. z kodu

Źródło: [instalator 1.3.0](https://downloads.cursor.com/grokbot/stable/win32-x64/1.3.0/Grok_Bot_1.3.0_Setup.exe)

## 2026-11-18

### Grok Bot

@blankspeaker (17.11, 13:56 czasu warszawskiego): w wersjach testowych 1.2.0-pre.19 → 1.3.0-pre.6 pojawiły się
klucze webhook dla współdzielonych i zespołowych Botów; cena miejsca przy dołączaniu członków zespołu; Bcc w
poczcie Botów zespołowych; oznaczenie „Runs on your computer”; sejf na zapisane karty i dane kontaktowe;
jednorazowe karty Shop Pay; potwierdzanie płatności w Link; dostępność terminów hoteli; rezerwacja aut;
odpowiadanie rozmówcy z czatu podczas połączenia; kopiowanie ID połączenia; cofanie zmian skilla i przegląd jego
bezpieczeństwa (domyślnie wyłączone); blokowanie pluginów przez admina zespołu; usunięcie ostrzeżenia, że trzeba
mieć 18 lat. zgłoszone

Źródło: [blankspeaker](https://x.com/i/status/2122675166216069371)

![Grafika Grok Bot Daily Preview 2/3 (1.2.0-pre.19 → 1.3.0-pre.6, 27 zmian, 10 buildów): karty Saved
cards and contact info vault, Shop Pay one-time cards, Confirm payments in Link, Manage saved cards, Clear cart,
Hotel date availability, Car rental booking, Answer a call from chat, Copy call ID oraz Pages & files.](assets/grok-bot/05-2026-11-18-daily-preview-2.jpg)

Odpowiadanie z czatu podczas połączenia (test): Bot wstrzymuje rozmowę telefoniczną i pyta Cię w wątku,
np. „Which gate is the truck at?”; wpisujesz odpowiedź, a Bot przekazuje ją rozmówcy.
zgłoszone

Źródło: [blankspeaker](https://x.com/i/status/2122691464715239495)

![Okno Grok Bota: karta Phone call z pytaniem rozmówcy Which gate is the truck at?, licznikiem
Respond in 6:19, wpisaną odpowiedzią Gate 4 i przyciskami Skip i Send; nad nią komunikat Reply here with your
answer. The call is waiting.](assets/grok-bot/06-2026-11-18-answer-call-from-chat.jpg)

Jednorazowe karty Shop Pay (test): każdy zakup dostaje jednorazową wirtualną kartę, więc numer Twojej karty
nie trafia do zamówienia; zakup zatwierdzasz przyciskiem „Approve in Shop” na stronie Shop.
zgłoszone

Źródło: [blankspeaker](https://x.com/i/status/2122707037184553065)

![Okno Grok Bota: wynik wyszukiwania naszywki Starship Milestone Ship Catch za 15 dolarów ze SpaceX
Store i karta Shop Pay Waiting for your approval z prośbą o zatwierdzenie jednorazowej karty na 15 dolarów i
przyciskiem Approve in Shop.](assets/grok-bot/07-2026-11-18-shop-pay-one-time-card.jpg)

## 2026-11-17

### Grok Bot

Wyszła stabilna wersja Grok Bot 1.2.0 na Windows i macOS (17.11); oficjalny changelog nadal kończy się na 1.0.1,
więc lista zmian pochodzi z analizy kodu. potwierdzone

Źródła: [OpenNavo](https://opennavo.com/apps/grok-bot/versions),
[ExeAtlas](https://exeatlas.com/en/download/grok-bot/),
[blankspeaker](https://x.com/blankspeaker/status/2122503071502938487)

Pisanie do Bota z Wiadomości (iMessage): łączysz telefon kodem QR albo wysyłasz wiadomość na adres e-mail Bota;
Bot odpowiada tylko z połączonych telefonów. z kodu
zgłoszone

Źródła: [blankspeaker](https://x.com/blankspeaker/status/2122503071502938487),
[bhaskarreddy86](https://x.com/bhaskarreddy86/status/2122547956889145621)

Rozmowy telefoniczne: możesz zakończyć rozmowę, którą prowadzi Bot, albo ją przejąć (przełączenie na Ciebie lub
inny numer); Bot dostaje nowy numer telefonu i sam informuje o nim kontakty.
z kodu zgłoszone

Źródło: [blankspeaker](https://x.com/blankspeaker/status/2122503071502938487)

Zakupy: opcja „Auto-approve” pozwala Botowi kupować bez dodatkowego potwierdzenia, z limitem kwoty i dziennym
limitem; przy zmianie ceny lub sumy Bot znowu prosi o zgodę. z kodu
zgłoszone

Źródło: [blankspeaker](https://x.com/blankspeaker/status/2122503071502938487)

Konektory: logowanie przez firmowe SSO, użycie już istniejącego konektora zamiast tworzenia nowego, kilka kont
jednej usługi z etykietami („praca”, „prywatne”) i nowa lista „Connected apps” z odłączaniem.
z kodu zgłoszone

Źródło: [blankspeaker](https://x.com/blankspeaker/status/2122503071502938487)

Dodawanie wiadomości do Bota z linku (z potwierdzeniem; linki z podejrzanymi znakami są blokowane) oraz cofanie
zmian w skillu, które wprowadził Bot („Roll back”). z kodu

Źródło: [blankspeaker](https://x.com/blankspeaker/status/2122503071502938487)

Aktualizacje: powiadomienie w aplikacji, automatyczny restart do nowej wersji i obsługa wycofanych lub nieudanych
pobrań (aplikacja wraca do poprzedniej wersji i ponawia później). z kodu

Źródło: [blankspeaker](https://x.com/blankspeaker/status/2122503071502938487)

Podróże i miejsca: status wyszukiwania lotów i plan podróży, lista hoteli ze zdjęciami oraz minimapa miejsca;
poza tym kopiowanie diagramu jako PNG, a przegląd bezpieczeństwa może zablokować publikację aplikacji.
z kodu

Źródło: [blankspeaker](https://x.com/blankspeaker/status/2122503071502938487)

W kodzie, ale wyłączone flagami (włączane po stronie serwera): drzewo i zapisy w Bibliotece, odkrywanie Botów
zespołu, linki do skilli w czacie, podgląd plików, zadania na telefonie (sand_mobile_tasks).
z kodu

Źródło: [instalator 1.2.0](https://downloads.cursor.com/grokbot/stable/win32-x64/1.2.0/Grok_Bot_1.2.0_Setup.exe)

Android: w Google Play jest wersja 1.26.0 (aktualizacja z 14.11, opis tylko „Bug fixes and improvements”);
użytkownicy zgłaszają nową ikonę pasującą do aplikacji X i Grok. potwierdzone
zgłoszone

Źródła: [Google Play](https://play.google.com/store/apps/details?id=ai.x.grok.bot),
[dimech_cayden](https://x.com/dimech_cayden/status/2122585971296285047)

Reklama Grok Bota na Sphere w Las Vegas, nad torem F1 („Every driver needs their crew”).
potwierdzone

Źródło: [@bot na X](https://x.com/bot/status/2122386524297974128)

## 2026-11-16

### Grok Bot

Kompilacje testowe 1.2.0-pre.7 → pre.13: własny numer telefonu Grok Bota (połączenia), powiadomienie o
aktualizacji w aplikacji, kopiowanie diagramu jako PNG, wygaszanie tekstu na końcu przewijania i drzewo w
Bibliotece; zniknął komunikat o sprawdzaniu ustawień zespołu. Może się jeszcze zmienić przed wydaniem.
zgłoszone

Źródła: [blankspeaker](https://x.com/blankspeaker/status/2122003066874691999),
[podsumowanie Kevina Logana](https://x.com/Kevin_Logan/status/2122024599932055781)

Nowy wykres zużycia: pokazuje, na co poszły kredyty Grok Bota w tygodniowym limicie (Ty, rutyny, Bot-to-Bot),
z podziałem na źródła albo na Boty. zgłoszone

Źródło: [Brian Roemmele](https://x.com/BrianRoemmele/status/2122039379808100747)

![Karta Grok Bot usage: 88% tygodniowego limitu (12–19 lis), podział Ty 58%, rutyny 28%, Bot-to-Bot 2%
i wykres dzienny z przełącznikiem By source / By Bot.](assets/grok-bot/08-2026-11-16-usage-chart.jpg)

## 2026-11-15

### Grok Bot

Więcej użycia w każdym planie: około 7% więcej, a przy uruchomieniach rutyn do około 15% więcej, dzięki
optymalizacjom harnessu. Napisał o tym Sam Sokolin z zespołu Grok Bota, a Elon Musk to podał dalej.
potwierdzone

Źródła: [Sam Sokolin](https://x.com/i/status/2121303079803089179),
[Elon Musk](https://x.com/elonmusk/status/2121628295234023654),
[TestingCatalog](https://x.com/testingcatalog/status/2121636249903710411)

Czat w osobnym oknie: klikasz prawym przyciskiem Bota w pasku bocznym, wybierasz New window i możesz mieć
otwartych kilka okien. Jeszcze w przygotowaniu. zgłoszone

Źródło: [Nima Owji](https://x.com/nima_owji/status/2121823497278361778)

![Grok Bot: menu kontekstowe Bota Scout w pasku bocznym z zaznaczoną opcją New window, obok osobne
okno z czatem Scouta.](assets/grok-bot/09-2026-11-15-chat-new-window.jpg)

Automatyczne zatwierdzanie zakupów, nowe szczegóły: Bot i tak pyta, gdy zmieniła się cena lub suma, zakup
przekracza limit, płatność się nie udała albo wyczerpał się dzienny limit automatycznych zakupów. Po udanym
zakupie pisze, że kupił rzecz w danym sklepie. Jeszcze w przygotowaniu. zgłoszone

Źródło: [Nima Owji](https://x.com/nima_owji/status/2121656694673404242)

W kompilacjach testowych od 1.1.0-pre.117 do 1.2.0-pre.6 (23 zmiany) widać m.in.: logowanie do konektorów przez
SSO organizacji, wspólne konta konektorów dla Bota zespołowego, pisanie do Bota z aplikacji Wiadomości (parowanie
kodem QR), usuwanie fabryk (Factories), dodawanie wiadomości z linku, automatyczny restart po pobraniu
aktualizacji, zatwierdzanie wydatków X Money, pełnoekranowy podgląd plików i arkuszy oraz podgląd HTML. Mogą się
zmienić przed wydaniem. zgłoszone

Źródło: [blankspeaker](https://x.com/blankspeaker/status/2121605499909247372) (nieoficjalna analiza)

## 2026-11-14

### Grok Bot

Analiza wersji 1.1.0 na Windowsa (13.11) przez porównanie instalatorów 1.0.3 i 1.1.0: dodano 239 tekstów
interfejsu i 56 przełączników funkcji, a 12 przełączników usunięto. Oficjalny
[changelog](https://x.ai/changelog/bot) nadal kończy się na 1.0.1.

Działa od razu: otwieranie przy logowaniu, czyli Grok Bot startuje w tle po włączeniu komputera.
Tylko macOS. zgłoszone z kodu

Źródło: [Luis Barragan](https://x.com/luisbarragan/status/2121415310553284707)

![Grafika Grok Bot 1.1.0: karta Open at login jest oznaczona Live now, a Factories, Outcomes i Live
meeting notes jako Switched off.](assets/grok-bot/10-2026-11-14-open-at-login.jpg)

Zapraszanie współpracowników z planu osobistego, który zmienia się wtedy w plan zespołowy płatny za osobę.
Może zależeć od konta. zgłoszone

Źródło: [naoki_wakayama_](https://x.com/naoki_wakayama_/status/2121470575524938162)

![Japońskie okno zapraszania współpracowników z polami nazwy zespołu i adresu e-mail oraz przyciskiem
wysłania zaproszenia.](assets/grok-bot/11-2026-11-14-invite-collaborators.jpg)

W kodzie, ale wyłączone (mogą być włączane stopniowo): Factories — kilka Botów pracuje po kolei,
według harmonogramu albo po kliknięciu, i mają osobną sekcję w pasku bocznym.

Źródła: [blankspeaker](https://x.com/blankspeaker/status/2121272907372601573),
[Nima Owji](https://x.com/nima_owji/status/2121220923176915178)

![Okno Grok Bota z napisem Your Bots can work as a factory oraz przyciskami Not now i Ask my Bot,
na tle prognozy pogody.](assets/grok-bot/12-2026-11-14-factory-offer.jpg)

![Ciemny widok fabryki Weekly briefing: łańcuch Weekdays at 9:00, bot Scout zbierający źródła i bot
Forge piszący podsumowanie.](assets/grok-bot/13-2026-11-14-factory-weekly-briefing.jpg)

Outcomes: Bot prowadzi powierzony cel i co noc pisze raport ze statusem „na dobrej drodze”, „potrzebuje
Ciebie” albo „wstrzymane”.

Źródło: [Nima Owji](https://x.com/nima_owji/status/2120994827936334230)

![Karta Outcomes bota Scout z zadaniami oznaczonymi Needs you i On track oraz przyciskiem Reply in
chat.](assets/grok-bot/14-2026-11-14-outcomes-card.jpg)

Listen to Convo: nagrywa dźwięk z komputera, robi transkrypcję na żywo i zapisuje notatki. Pokazuje ostrzeżenie
o zgodzie nagrywanych osób.

Źródło: [Luis Barragan](https://x.com/luisbarragan/status/2121417781564621177)

Automatyczne zakupy: Bot płaci sam do ustawionego limitu (od 50 do 5000 USD za zamówienie) kartą, przez
X Money albo Link.

Źródło: [blankspeaker](https://x.com/blankspeaker/status/2121305948002324973)

![Okno Vault: Confirm purchases ustawione na Auto-approve, limit 50 USD za zamówienie oraz metody Visa,
X Money i Link.](assets/grok-bot/15-2026-11-14-auto-approve-vault.jpg)

Komentarze do fragmentu: zaznaczasz akapit, tabelę albo komórkę i komentarz trafia do Bota.

Źródło: [blankspeaker](https://x.com/blankspeaker/status/2121287648014893234)

![Notatka Starbase note.md z fioletową ramką wokół akapitu Drive i polem komentarza Which road is the
only way in?](assets/grok-bot/16-2026-11-14-comment-on-selection.jpg)

Statystyki Bota: liczba wiadomości i osoby, z którymi pracował w ostatnich 7, 30 i 90 dniach.

Źródło: [Nima Owji](https://x.com/nima_owji/status/2121183316925632794)

![Karta Usage bota Scout: 186 wiadomości, 4 osoby i lista współpracowników z liczbą wiadomości z 90
dni.](assets/grok-bot/17-2026-11-14-bot-usage-card.jpg)

Tylko w kodzie, nikt tego jeszcze nie opisał z kodu: aplikacja na telefon,
którą łączy się z komputerem przez kod QR; Bot w grupowych czatach SMS, który odpowiada na wiadomości zaczynające
się od „Grok”; rutyny uruchamiane nowym mailem w Gmailu; archiwizowanie wszystkich zadań naraz i wyszukiwanie w
archiwum; wynajem aut (cena, limit kilometrów, płatność przy odbiorze) i przycisk rezerwacji; przymierzanie
produktów na zdjęciu; wybór, czy wiadomość wysyła Enter, czy skrót klawiszowy; doładowania i resety limitu użycia.

Włączane stopniowo przez serwer, niezależnie od wersji: zaznaczanie fragmentu zdjęcia do edycji i
własny adres e-mail Bota.

Źródła: [wpis aitoolsonx](https://x.com/aitoolsonx/status/2121359424103280781),
[wpis @grok](https://x.com/grok/status/2121496234011623706)

![Grafika Edit any part of an image: po lewej zaznaczone białe drzwi z poleceniem make the door red,
po prawej te same drzwi już czerwone i golden retriever.](assets/grok-bot/18-2026-11-14-edit-part-of-image.jpg)

W wersji 1.0.3 (12.11) doszedł przełącznik „Use my X account for reads”. Po jego włączeniu Bot czyta X
przez Twoje konto, z jego limitami.

Źródło: [Luis Barragan](https://x.com/luisbarragan/status/2121048156104471027)

Na Reddicie, Hacker News i w Google Play nie znalazłem nic o tych wersjach.

## 2026-11-12

### Grok Bot

Wyszła wersja 1.0.3 na Windowsa, bez oficjalnych notatek. Co się w niej zmieniło, ustaliłem dopiero
14.11.

Źródło: [ExeAtlas](https://exeatlas.com/en/download/grok-bot/)

## 2026-11-11

### Grok Bot

Wyszła wersja 1.0.1, także na Windowsa:

• Dołączanie Bota do spotkań w Meet, Zoomie i Teams (plany Team, Enterprise i Ultra).
• Suwak szybkości mowy od 0,5x do 2x.
• Pliki do 250 MB.

Źródło: [changelog xAI](https://x.ai/changelog/bot)
