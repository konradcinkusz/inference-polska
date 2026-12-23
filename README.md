# Inference Polska

## Linki do stron

Adresy poniżej dotyczą domyślnej publikacji GitHub Pages. Własną domenę można ustawić przez `SITE_URL`.

| Strona | Link |
|---|---|
| Strona główna | [inference-polska](https://konradcinkusz.github.io/inference-polska/) |
| Managed AI Software Engineering: oferta główna | [agent/](https://konradcinkusz.github.io/inference-polska/agent/) |
| Agent: interaktywna mapa pracy | [agent/mapa/](https://konradcinkusz.github.io/inference-polska/agent/mapa/) |
| Agent: cennik i kalkulator | [agent/cennik/](https://konradcinkusz.github.io/inference-polska/agent/cennik/) |
| Agent: diagram decyzji | [agent/przeplyw/](https://konradcinkusz.github.io/inference-polska/agent/przeplyw/) |
| Oferta główna: prezentacja | [agent/prezentacja/](https://konradcinkusz.github.io/inference-polska/agent/prezentacja/) |
| Oferta v2: Azure AI Foundry | [agent/v2/](https://konradcinkusz.github.io/inference-polska/agent/v2/) |
| Oferta v2: prezentacja | [agent/v2/prezentacja/](https://konradcinkusz.github.io/inference-polska/agent/v2/prezentacja/) |
| Aplikacja dla przedsiębiorcy | [aplikacja/](https://konradcinkusz.github.io/inference-polska/aplikacja/) |
| Filmy i prezentacje | [filmy/](https://konradcinkusz.github.io/inference-polska/filmy/) |
| Informacja o przetwarzaniu danych | [prywatnosc/](https://konradcinkusz.github.io/inference-polska/prywatnosc/) |

Widoczność aplikacji w menu i sitemap zależy od `pages/aplikacja/instalator.json`.

Strona internetowa usługi **Inference Polska**: gotowy raport z analizy sprawy na podstawie dokumentów, zamawiany zdalnie. Domyślnie analiza odbywa się w **trybie online** (treść trafia szyfrowanym połączeniem przez API do dostawcy modelu, Anthropic, USA; domyślnie nie służy do trenowania modeli, u dostawcy jest przechowywana do 30 dni). **Tryb offline**, bez wysyłania czegokolwiek poza biuro, jest dostępny jako opcja i jest jedyny dla dokumentacji medycznej, danych objętych tajemnicą zawodową i danych szczególnych kategorii. Rozmowa wstępna jest bezpłatna i zdalna (Google Meet). Ceny: 150 zł brutto (online) albo 450 zł brutto (offline) za każde rozpoczęte 50 stron, w cenie raport i 3 rundy pytań, standardowo do 7 dni.

## Szablon i układ

Szablon domyślny: `templates/klasyczny/index.html` (HTML, CSS i JavaScript w jednym pliku, bez zależności). Układ: stała lewa kolumna (nazwa, menu, przycisk rezerwacji), po prawej treść: nagłówek z ceną i zdaniem o trybie domyślnym, oferta i cena, krótka granica usługi, zwijane szczegóły, przykładowy raport (ukryty, patrz niżej), trzy kroki, cztery przykłady spraw, usługi dodatkowe (według zmiennych `SHOW_*`), „Kim jestem”, kontakt. Tryb online (jak działa, warunki, porównanie z własnym czatem AI, kiedy nie online) oraz w „Kim jestem” film i publikacje są w popupach (`<dialog class="pop">`, przyciski `data-open`; bez JavaScriptu wyświetlają się jako zwykłe bloki). Pozostałe szczegóły (droga materiału online, analiza offline, układ raportu, granice usługi) są w zwijanych blokach `<details>`; odnośnik do kotwicy wewnątrz zwiniętego bloku sam go otwiera. Drugi szablon „ekrany” (jeden ekran, jedna informacja, przewijanie `scroll-snap`) wybiera się zmienną repozytorium `SITE_TEMPLATE=ekrany`; brak zmiennej oznacza `klasyczny`, nieznana wartość przerywa publikację. Uwaga: treść szablonu „ekrany” nie została jeszcze dostosowana do nowej treści (tryb online domyślnie, popupy, dane firmy), więc obie wersje się rozjeżdżają.

Sekcja „Przykładowy raport” jest w szablonie ukryta komentarzem HTML (znacznik `[[TODO: przykładowy_raport_pdf]]`). Aby ją odkryć: dodaj prawdziwe raporty PDF do `assets/raporty/`, usuń komentarz i wpisz nazwy plików. Nie generuj fikcyjnych raportów.

Dodatkowe strony: `prywatnosc/index.html` (szkielet informacji o przetwarzaniu danych z Załącznika nr 1 regulaminu, źródło: `pages/prywatnosc/index.html`) `aplikacja/index.html` (strona aplikacji dla przedsiębiorcy: pierwszy ekran z logo, przyciskiem pobrania i strzałką do opisu; źródło: `pages/aplikacja/index.html`, ustawienia w `pages/aplikacja/instalator.json`) oraz `filmy/index.html` (dziesięć interaktywnych prezentacji).

## Co jest w repozytorium

| Plik | Opis |
|---|---|
| `templates/klasyczny/index.html` | Szablon strony głównej. |
| `pages/agent/` | Oferta główna Managed AI Software Engineering: ścieżka w sześciu krokach (obietnica, jak to działa, co widzi klient, bezpieczeństwo i odpowiedzialność, cena, bezpłatna rozmowa). Materiały dodatkowe (kalkulator, diagram decyzji, mapa pracy, prezentacja, v2) są tylko w stopce. Projekt pilotażu: `docs/agent-pilot.md`. |
| `pages/agent/v2/` | Osobny wariant Azure AI Foundry, linkowany ze stopki oferty głównej, z własną prezentacją i projektem `docs/agent-pilot-v2.md`. |
| `pages/agent/mapa/` | Interaktywna mapa typowego workflow: sześć faz, bramki człowieka, decyzje i pętle feedbacku. |
| `pages/agent/cennik/` | Managed AI Software Engineering: kalkulator abonamentu według pakietu i okresu umowy, schematy pracy i drogi kodu oraz FAQ. |
| `pages/agent/przeplyw/` | Diagram decyzji strony klienta i inżyniera Inference Polska. Na początku pokazuje dwie pętle feedbacku: biznesową do klienta i techniczną do inżyniera. Szczegóły wyjątków są rozwijane pod diagramem. |
| `pages/prywatnosc/index.html` | Szkielet strony z informacją o przetwarzaniu danych (pola `[[TODO: ...]]` do uzupełnienia). |
| `pages/aplikacja/` | Strona `aplikacja/` i jej ustawienia `instalator.json`: `widoczna` (false = strona jest zbudowana, ale bez odnośnika w menu i w sitemap, z `noindex`), `url` (https adres instalatora; pusty = przycisk „Instalator wkrótce”), `wersja`, `rozmiar`, `sha256` (przy ustawionym `url` wersja i suma kontrolna są wymagane, build przerywa się bez nich). Aby opublikować: wgraj instalator (np. do wydania w repozytorium albo na hosting plików), wpisz `url`, `wersja`, `sha256`, ustaw `widoczna: true`, uzupełnij znacznik `[[TODO: warunki licencji ...]]` i zrób commit do `main`. |
| `filmy/index.html` | Dziesięć interaktywnych prezentacji (film 6 jest ukryty do publikacji aplikacji; menu filmów przewija się, gdy kafelki nie mieszczą się na ekranie): analiza spraw, prywatna AI w gabinecie, kim jestem, „akta z pułapkami” (MIX-02), „Dlaczego warto rozwiązywać problemy na prywatnej AI” (wycieki danych w Polsce, każdy fakt oznaczony jako potwierdzony albo hipotetyczny, stan na 15.11.2026). Film 6 „Aplikacja dla przedsiębiorcy” opisuje instalator i licencję (tekst lektora: klawisz N). Film 7 „Palantir w Polsce, etyka danych i AI” (ok. 2,5 minuty, stan na 28.11.2026) jest dla osób zainteresowanych prywatną AI: umowa MON–Palantir, wycieki rozmów z AI, praktyczne zasady, a na końcu oferta Inference Polska i zaproszenie na rozmowę wstępną. Film 8 „Kim jestem: pełna prezentacja” (17 kadrów) rozwija krótki film 3: droga zawodowa, co zbudowałem, badania i publikacje (DOI), wykształcenie, projekty otwarte (CopilotScope, agent-eval-bench, AgentHelm i inne; Second Key, context-pin i Aurelius oznaczone „w budowie”), dwie książki (kompletne szkice), narzędzia i zasady pracy; treść pochodzi z repozytorium `konrad-cinkusz-cv-maker`, bez nazw pracodawców i bez danych o dostępności czy stawkach. Film 9 „Wypłaszczenie kompetencji” (14 kadrów) jest dla prawników i stawia obok siebie model pionowy (piramida kancelarii, zysk z godzin zespołu) i poziomy (każdy prawnik z własnym narzędziem): zwolnienie z modelu pionowego jako szansa (animacja wyjścia z piramidy do własnej praktyki, proces w czterech krokach i warunek: właściwe użycie lokalnej AI), co narzędzia wyrównują (wykonanie), co zostaje po stronie człowieka (osąd, specjalizacja, zaufanie), jedna osoba z siłą zespołu, reguły płaskiego rynku (oznaczone jako ocena autora), granice (uprawnienia, klienci, sprawdzanie), licencja 299 zł na rok i zaproszenie na rozmowę wstępną; adres `filmy/#wyplaszczenie`. Film 10 „Rynek spraw” (12 kadrów) pokazuje platformę w przygotowaniu: anonimowe ogłoszenie ze skanerem danych osobowych, oferty tylko od zweryfikowanych prawników z abonamentem, dokumenty tylko dla wybranego prawnika (zaszyfrowany, jednorazowy link), abonament zamiast prowizji, moderację z uzasadnieniem, stan prac i zapis e-mailem; dane w nim są syntetyczne albo opisane jako przykład; film jest w pliku i w menu tylko przy `SHOW_RYNEK_OPIS=true` (`build-site.py` wycina go razem ze scenami i tekstem lektora, gdy opis rynku jest ukryty; znaczniki `/*RYNEK:START*/` i `/*RYNEK:END*/` w `filmy/index.html`, trzy pary); adres `filmy/#rynek`. Skróty klawiszowe 1–9 i 0 (film 10) uruchamiają film z menu. Jedyne wejście to odnośnik „Filmy” w stopce. |
| `scripts/build-site.py` | Buduje stronę: usuwa elementy oferty wyłączone zmiennymi `SHOW_*`, sprawdza, czy frazy ukrytych usług nie zostały poza blokami ofert, podstawia dane firmy, generuje `sitemap.xml`, `robots.txt` i JSON-LD. |
| `scripts/check-links.py` | Sprawdza, czy każdy lokalny `href` i `src` (oraz kotwica) w zbudowanej stronie istnieje. Uruchamiany w workflow wdrożenia, przerywa je przy braku pliku. |
| `.github/workflows/deploy-pages.yml` | Wdraża stronę na GitHub Pages. |
| `.github/workflows/build-docs-pdf.yml` | Ręczne budowanie PDF-ów z `docs/papers/*.tex` (regulamin). Uruchom dopiero po ukończeniu regulaminu. |
| `assets/` | Zdjęcie, `akta/` (16 fikcyjnych akt wejściowych w PDF, na stronie są cztery), `google-calendar.png`, `og-image.svg` i `og-image.png` (grafika 1200×630 do podglądów linków). |

Strona ma jasny i ciemny motyw (domyślnie zgodny z systemem, przełącznik w pasku). Strona jest statyczna: bez cookies, bez zewnętrznych skryptów, czcionek i formularzy. Rezerwacja odbywa się poza stroną, w Kalendarzu Google. Jedyny element zewnętrzny to filmy YouTube (`youtube-nocookie.com`, identyfikator w `data-yt`), których odtwarzacz ładuje się dopiero po kliknięciu.

## Publikacja (GitHub Pages + GitHub Actions)

Workflow `deploy-pages.yml` publikuje stronę przy każdym pushu do `main` (oraz ręcznie przez *Run workflow*). Jednorazowo: **Settings → Pages → Build and deployment → Source → GitHub Actions**. Zmiana zmiennej repozytorium **nie uruchamia** publikacji: po zmianie uruchom ręcznie **Actions → Deploy to GitHub Pages → Run workflow**.

## Konfiguracja (zmienne repozytorium)

**Settings → Secrets and variables → Actions → Variables.** Dane firmy i adres strony (puste pole daje na stronie widoczny znacznik `[[TODO: nazwa]]`, a w JSON-LD jest pomijane):

| Zmienna | Znaczenie |
|---|---|
| `EMAIL_KONTAKT` | adres kontaktowy (docelowo we własnej domenie); używany w stopce, w kontakcie i w przycisku „Kopiuj adres” |
| `TELEFON` | telefon w stopce i JSON-LD (strona nie podaje danych firmy: Inference Polska to projekt, JDG zawieszona) |
| `SITE_URL` | adres strony z `https://` (canonical, `og:url`, sitemap); domyślnie adres github.io |

Adres rezerwacji w Kalendarzu Google jest w obiekcie `CONFIG` (`BOOKING_URL`) na początku skryptu szablonu; `CONFIG.EMAIL` jest podstawiany ze zmiennej `EMAIL_KONTAKT`.

## Widoczność oferty

Każdą usługę można ukryć bez zmiany kodu: wiersz na liście oferty (`SHOW_*`) i opis (`SHOW_*_OPIS`).

| Zmienna | Co ukrywa |
|---|---|
| `SHOW_ANALIZA`, `SHOW_ANALIZA_OPIS` | wiersz i cała sekcja głównej usługi: oferta, zwijane bloki, kroki, przykłady |
| `SHOW_PYTANIE`, `SHOW_PYTANIE_OPIS` | „Szybkie pytanie” (100 zł brutto, zawsze offline) |
| `SHOW_GABINET`, `SHOW_GABINET_OPIS` | „Prywatna sztuczna inteligencja w Twoim gabinecie” (zawsze offline) |
| `SHOW_PROTOTYP`, `SHOW_PROTOTYP_OPIS` | „Prototyp w tydzień” |
| `SHOW_KSIAZKA`, `SHOW_KSIAZKA_OPIS` | „Książka na zamówienie” |
| `SHOW_KONTRAKT`, `SHOW_KONTRAKT_OPIS` | „Kontrakt programistyczny” razem z kalkulatorem stawek |
| `SHOW_RYNEK`, `SHOW_RYNEK_OPIS` | „Rynek spraw”: zapisy prawników i klientów przez e-mail (dwa przyciski `mailto` na adres kontaktowy strony), platforma w przygotowaniu. **Domyślnie ukryte**: sekcja pojawia się dopiero po ustawieniu obu zmiennych na `true`; film „Rynek spraw” w `filmy/` zależy od `SHOW_RYNEK_OPIS` |

Wartość `true` albo `false`; brak zmiennej oznacza widoczne (wyjątek: `SHOW_RYNEK` i `SHOW_RYNEK_OPIS`, które bez zmiennej są ukryte); inna wartość przerywa publikację. Wszystkie wzmianki o danej usłudze (też w menu, tekście i skryptach) są w blokach `<!--offer:KLUCZ:row|desc-->`. Build przerywa się, jeśli frazy ukrytych usług zostały poza takimi blokami.

## Podgląd lokalny

```bash
SHOW_PYTANIE=false SHOW_PYTANIE_OPIS=false SHOW_PROTOTYP=false SHOW_PROTOTYP_OPIS=false SHOW_KSIAZKA=false SHOW_KSIAZKA_OPIS=false SHOW_KONTRAKT=false SHOW_KONTRAKT_OPIS=false python3 scripts/build-site.py _site
python3 scripts/check-links.py _site
python3 -m http.server 8000 -d _site
```

Katalog `_site/` jest w `.gitignore`.

## Autor

Konrad Cinkusz

© 2026 Konrad Cinkusz
