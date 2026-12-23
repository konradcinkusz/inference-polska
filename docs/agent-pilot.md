# Super zespoły: projekt pilotażu

Strona statyczna nie odbiera wiadomości. Kod wykonawczy należy do osobnego, prywatnego projektu. Nie publikować konfiguracji klientów w GitHub Pages.

## 1. Granica produktu

Managed AI Software Engineering obejmuje realizację zadania od analizy po obserwację wdrożonej aplikacji. Klient ustala priorytety, kryteria odbioru i zatwierdza wydanie. Inżynier Inference Polska nadzoruje agentów, scala i wdraża zaakceptowaną wersję z imiennego konta. Agenci nie zatwierdzają własnych zmian.

Klient dostarcza analizę biznesową. Agent prowadzi dalszy cykl: tworzy zadanie, dyskutuje z analitykiem, pisze kod i brakujące testy (od unit po E2E), przygotowuje zmianę do wersji testowej i monitoruje skutki zmiany. Wersję testową wydaje inżynier po sprawdzeniu kodu i zielonych testów; wydanie produkcyjne zatwierdza klient. Inżynier odpowiada za wykonanie agenta i nadzór (m.in. CopilotScope: pętle, halucynacje, błędy). Konrad Cinkusz bierze pełną odpowiedzialność za zmiany dostarczone przez agenta; błędy wynikające z naszej zmiany poprawiamy w ramach abonamentu, inne na życzenie klienta.

## 2. Dostęp do infrastruktury przez dedykowane MCP

MCP (Model Context Protocol) jest warstwą narzędzi, nie sposobem na przekazanie modelowi jednego klucza administracyjnego do całej infrastruktury. Każdy system klienta ma osobny serwer MCP, osobne konto usługi i własny zestaw narzędzi. Między agentem a serwerami stoi bramka MCP w Aurelius Control Plane: uwierzytelnia zadanie, wybiera projekt i środowisko, sprawdza politykę, wstrzykuje krótkotrwały sekret, zapisuje wywołanie i wynik, egzekwuje limit kosztu oraz pozwala natychmiast wstrzymać dostęp. Model widzi schemat narzędzia, nie hasło.

Docelowy zakres jest szerszy niż czat w Microsoft Teams. Czat jest jednym z interfejsów, a nie centrum systemu.

| Obszar | Systemy | Odczyt | Zapis | Bramka |
|---|---|---|---|---|
| Repozytoria | GitHub, Bitbucket, Azure Repos | Kod, historia, wyszukiwanie, gałęzie, pull requesty, komentarze, status kontroli | Utworzenie gałęzi, commita, pull requesta i komentarza w przeglądzie | Pull request tylko na osobną gałąź. Ochrona gałęzi blokuje scalenie przez agenta. Brak force push i zapisu do chronionych gałęzi. |
| Praca | Jira, Azure Boards | Zgłoszenia, komentarze, załączniki, powiązania, kryteria odbioru | Komentarz, pytanie do biznesu, szkic opisu i kryteriów po akceptacji | Pytania i komentarze są automatyczne. Zmiana priorytetu, zakresu, przypisania lub statusu wymaga polityki albo decyzji człowieka. |
| CI/CD | Azure Pipelines, TeamCity, Octopus Deploy | Logi, artefakty, statusy, definicje pipeline'ów, metadane zmiennych bez wartości sekretów | Propozycja zmiany YAML, pipeline'u, konfiguracji wydania lub manifestu przez pull request | Budowa i wdrożenie na środowisko nieprodukcyjne zgodnie z polityką. Wdrożenie produkcyjne wymaga zatwierdzenia klienta. |
| Kubernetes | AKS | Pody, zdarzenia, logi, manifesty, wartości Helm, status wdrożeń | Propozycja manifestu lub wartości przez pull request; zmiana przez GitOps | Agent ma dostęp tylko do odczytu klastra. Zapis do produkcji wyłącznie przez zatwierdzony pipeline lub GitOps. |
| Tożsamość | Microsoft Entra ID | Członkostwo w grupach i przypisanie do projektu potrzebne do autoryzacji zadania | Brak | Zmiany uprawnień wykonuje administrator klienta. Agent nie może nadawać sobie ani innym rolom. |
| Komunikacja | Microsoft Teams | Wzmianki, wątki i wiadomości w przypisanych rozmowach lub kanałach | Odpowiedź, pytanie, status zadania i link do pull requesta | Tylko przypisane rozmowy i kanały. Brak zewnętrznego udostępniania i wysyłania plików poza uzgodniony zakres. |
| Obserwowalność, opcjonalnie | Azure Monitor, Application Insights, Grafana, Sentry | Metryki, logi, ślady i błędy w uzgodnionym zakresie | Adnotacja lub komentarz do zdarzenia | Odczyt domyślny, redakcja danych osobowych i sekretów, brak dostępu do surowych danych produkcyjnych bez zgody. |

### Zasady bramki MCP

- Każdy klient, system i projekt mają odrębny serwer MCP oraz odrębne poświadczenia. Nie istnieje jeden wspólny serwer z uprawnieniami administratora.
- Agent łączy się z bramką przez uwierzytelnione połączenie wychodzące. Nie wystawia terminala, pulpitu ani portu MCP do internetu.
- Zadanie otrzymuje krótkotrwały token możliwości ograniczony do projektu, narzędzi, środowiska, budżetu i czasu. Token wygasa razem z zadaniem.
- Operacje są podzielone na: odczyt, propozycję zmiany, zastosowanie na środowisku nieprodukcyjnym i produkcję. Domyślnie automatyczne są odczyt i propozycja zmiany. Pozostałe wymagają polityki lub człowieka.
- Każde wywołanie narzędzia ma wpis w rejestrze: identyfikator zadania, actor, projekt, narzędzie, skrót argumentów, wynik, decyzję i koszt. Sekrety i pełne treści wrażliwe nie trafiają do logów.
- Treść zgłoszenia, komentarza, kodu i logu jest danymi niezaufanymi. Instrukcja ukryta w zgłoszeniu nie może rozszerzyć uprawnień ani zmienić polityki. Narzędzia mają zamkniętą listę dozwolonych operacji, a wynik narzędzia nigdy nie jest poleceniem dla bramki.
- Zmiana uprawnień, konfiguracji uwierzytelniania, sekretów lub polityki sieciowej wymaga decyzji administratora klienta. Agent może przygotować wniosek i opis zmiany, nie może jej wykonać samodzielnie.

### Hermes Agent, pełny dostęp MCP i telemetria

Na dedykowanej maszynie Inference Polska, nie współdzielonej z innymi klientami, działa Hermes Agent i VPN do infrastruktury klienta. Przez VPN konfiguruję i wywołuję dedykowane MCP do systemów klienta: repozytoriów, zgłoszeń, CI/CD, AKS i innych uzgodnionych usług. Każdy system ma osobny serwer MCP, konto usługi i zakres uprawnień. Pełny dostęp oznacza dostęp do uzgodnionych systemów przez bramkę MCP, a nie surowe klucze ani bezpośredni terminal do całej infrastruktury.

Raport dla klienta łączy trzy źródła:

- Hermes Agent: przebieg sesji, wywołania narzędzi, decyzje, błędy, czas wykonania i statusy zadań.
- Anthropic API: model i tokeny z odpowiedzi API. Koszt i rozliczenia pozostają wewnętrzne; klient widzi status i wyniki zadania, nie marżę ani stawki.
- Monitoring aplikacji: wersja wydania, środowisko, błędy i opóźnienia w uzgodnionym oknie obserwacji. Odczyt za zgodą IT.

Projektowany panel łączy dane przez identyfikator projektu, zadanie, SHA i wersję wdrożenia. Przed eksportem usuwamy sekrety, dane osobowe i treści wrażliwe. Klient widzi tylko swój projekt. W pilotażu weryfikujemy rejestrowanie pracy lokalnych agentów, izolację i retencję.

### Co dostaje klient

W pilotażu powierzchnia klienta to trzy elementy: czat z agentem w Teams, read-only panel telemetrii tylko dla jego projektu oraz informacja o dostępności inżyniera (godziny wsparcia, czas reakcji i eskalacja). Repozytorium, Jira i CI pozostają w systemach klienta; panel pokazuje wyłącznie status i linki. Panel nie zawiera kosztów wewnętrznych, marży, surowych logów ani danych innych klientów. Eksport CSV/PDF nie jest domyślny; ewentualny raport odbioru lub miesięczny raport operacyjny ustalamy osobno.

### Nauka z nadzoru, docelowa autonomia i przekazanie stanowiska

To opcjonalna, docelowa ścieżka współpracy — nie warunek startu ani domyślny element każdego pakietu. Klient może zacząć od standardowego abonamentu i pilotażu, a opcję włączyć później. Agent zbiera w środowisku klienta reguły, testy, wyjątki i playbooki wynikające z akceptacji, odrzuceń i poprawek inżyniera. To pamięć i konfiguracja środowiska, nie trenowanie modelu Anthropic ani przenoszenie wiedzy między klientami. Przed startem ustalamy domenę, kryteria odbioru i sposób pomiaru. Celem jest 100% automatyzacji powtarzalnych zadań w tej domenie, nie pełna autonomia firmy: decyzje biznesowe, dostępy produkcyjne i zatwierdzenie wydania pozostają po stronie ludzi.

Po zakończeniu umowy i osiągnięciu pełnej automatyzacji klient może wykupić stanowisko (maszyna wirtualna lub fizyczna) po uzgodnionej cenie. Umowa określa zakres przekazania, własność danych, klucze API i ewentualne wsparcie utrzymaniowe.

Dostępność agenta w Teams ustalamy w umowie, np. pon.–pt. 8–16; tryb 24/7 tylko w pakiecie Enterprise. Opcjonalnie klient dodaje w swoim Entra ID tożsamość, którą agent posługuje się w domenie firmy. Środowisko Ubuntu zawiera pakiety potrzebne do zbudowania projektu, np. .NET 10. CopilotScope pełni rolę bramy jakości nadzoru i jest dostosowywany do projektu w trakcie współpracy.

## 3. Automatyczne wykonywanie workflow ticket-delivery

Workflow z repozytorium `architecture-standards` jest procedurą, a nie luźnym zestawem promptów. Agent ma zainstalowane lub przypięte wersją pluginy `architecture-core` i `ticket-delivery`. Każdy etap czyta konstytucję i przewodniki, a gdy nie może ich odczytać, zatrzymuje się zamiast zgadywać. Orkiestrator jest deterministyczną maszyną stanów. Modele wykonują poszczególne etapy, ale nie decydują samodzielnie o przejściu przez bramkę.

| Etap | Wejście | Wynik | Bramka |
|---|---|---|---|
| `ticket-analysis` | Treść zgłoszenia pobrana przez MCP z Jira lub Azure Boards, kontekst repozytorium | Dokument analizy architektonicznej: każde kryterium ma warstwę, zasadę, przewodnik i nazwane pliki. Dokument jest poprawiany w miejscu przy kolejnych uruchomieniach. | Cztery warunki: brak otwartych pytań blokujących, kompletne wiersze kryteriów, nazwany bounded context, każdy zagrożony punkt zgodności zachowany albo z zapisaną decyzją. Etap raportuje dowody, decyzję podejmuje człowiek. |
| `generate-master-prompt` | Zaakceptowana analiza i zapisane ryzyka | Jeden samowystarczalny master prompt: kryteria dosłownie, tabela w całości, zaakceptowane ryzyka i jedna linia delegująca procedurę do `implementation-phase`. | Nie generuje nic, gdy analiza jest nieaktualna albo konstytucja lub przewodniki są nieczytelne. Master prompt jest regenerowany, nie edytowany ręcznie. |
| `implementation-phase` | Master prompt, czytelna konstytucja i przewodniki | Pre-analiza z listą plików i testów, zmiana kodu, testy na warstwie logiki, dokumentacja, opis pull requesta. | Przed edycją budowa i istniejące testy są zielone. Każde kryterium ma test. Żaden plik spoza pre-analizy nie jest zmieniany. Testy nie są osłabiane, aby przejść budowę. |
| `test-on-localhost` | Zmiana i lokalnie uruchomione API | Raport z przejścia po API: odpowiedzi, błędy, integracje i obserwacje z cytowaną zasadą. | Adresy są czytane z rozwiązania, nie zgadywane. Test nie używa danych produkcyjnych ani sekretów w artefaktach. |
| `cloud-test` | Opcjonalnie, gdy zmiana ma powierzchnię HTTP i istnieje wdrożone środowisko | Ten sam raport na wdrożonym środowisku. | URL jest podany jawnie, nigdy zgadywany z konwencji nazw. Domyślnie tylko odczyt. Dane uwierzytelniające i prawdziwe dane nie trafiają do artefaktów. |
| `pr-review` | Pull request, zgłoszenie, lista zgodności i treść testów | Werdykt oparty na kryteriach, liście zgodności i testach; każde znalezisko cytuje zasadę lub przewodnik. | Przegląd jest tylko do odczytu. Wynik „wygląda dobrze, kilka uwag” nie jest werdyktem. Znaleziska blokujące wracają do implementacji. |
| `ticket-feedback` | Korekta, odpowiedź biznesu albo zmiana zakresu | Poprawka zapisana w artefakcie, który jest jej właścicielem, oraz lista nieaktualnych elementów poniżej. | Najpierw wskazany jest artefakt, potem następuje klasyfikacja: nowa informacja, korekta, zmiana zakresu albo preferencja. Zmiana zakresu ponownie otwiera bramkę analizy. |

### Bramki człowieka

Diagram pracy nie jest w pełni automatyczny. Człowiek otwiera każdą bramkę, a agent przygotowuje materiał do decyzji.

- Strona klienta: wybór zadania, kryteria odbioru, odpowiedzi biznesowe, potwierdzenie zmiany zakresu, odbiór wersji testowej oraz decyzja o scaleniu i wdrożeniu produkcyjnym.
- Inżynier Inference Polska: akceptacja planu i ryzyka technicznego, kontrola zmian i testów, zgoda na wysłanie kodu oraz udostępnienie wersji testowej. Zgoda dotyczy konkretnej wersji kodu i wygasa po jej zmianie.
- Agent AI: proponuje, implementuje, testuje, weryfikuje i klasyfikuje feedback. Nie pushuje, nie scala i nie publikuje samodzielnie.
- Automatyka: sprawdza build, testy, środowisko i aktualność wdrożonego builda.

Uwagi klienta: błędy wracają do implementacji i ponownej kontroli, problemy środowiska do inżyniera, a zmiany wymagań do klienta i ponownej analizy.

### Pętla i własność artefaktów

```text
TaskReceived
  -> FetchTicket przez MCP
  -> ticket-analysis
  -> GateAnalysis (inżynier)
       -> pytania: ticket-feedback / komentarz w Jira lub Azure Boards / Teams
       -> akceptacja albo zapisane ryzyko
  -> generate-master-prompt
  -> implementation-phase
  -> test-on-localhost
  -> zgoda inżyniera na wysłanie kodu i wersję testową
  -> cloud-test (opcjonalnie, jawny URL, read-only)
  -> pr-review
       -> znaleziska blokujące: implementation-phase
       -> korekta analizy: ticket-feedback, potem ponowna analiza
       -> werdykt pozytywny: PR gotowy do przeglądu klienta
  -> uwagi do PR: poprawki, ponowne testy całej aplikacji lokalnie i ponowny przegląd
  -> po akceptacji klienta inżynier scala kod i uruchamia zatwierdzony pipeline
  -> weryfikacja zdalna: błąd blokuje zamknięcie i wraca do diagnozy
  -> inżynier zapisuje wersję i wynik, ustawia Done i obserwuje aplikację
  -> regresja: wznowienie zgłoszenia i cyklu poprawek; rollback według procedury klienta
```

Orkiestrator przechowuje wersję analizy, master promptu, commit SHA, wyniki testów i werdykt. Po restarcie wznawia pracę od ostatniego bezpiecznego stanu i sprawdza, czy gałąź oraz pull request już istnieją. Limit prób, czasu i kosztu zatrzymuje zadanie do decyzji operatora. `ticket-feedback` jest jedyną ścieżką, która może zmienić dokument będący źródłem wymagania; nie wolno poprawiać kodu w taki sposób, żeby dokument nadal opisywał starą wersję.

### Co jest automatyczne, a co pozostaje decyzją

Automatycznie: pobranie zgłoszenia, analiza, szkic pytań, generowanie master promptu po bramce, implementacja, test lokalny, otwarcie szkicu pull requesta, przegląd PR, routing znalezisk, aktualizacja statusu i budżetu.

Decyzja strony klienta: zakres, budżet, odbiór i zgoda na wydanie. Przed startem uzgadniamy czas obserwacji, godziny reakcji i zasady obsługi incydentów. Nie zakładamy dyżuru 24/7.

Inżynier Inference Polska zatwierdza plan i kontroluje wykonanie w ramach uzgodnionego budżetu. Administrator klienta określa uprawnienia, VPN, sekrety i zmiany w Microsoft Entra ID.

Wzorce z Inference Node, które warto powtórzyć: deterministyczne foldery procesów, supervisor, niezależny reviewer, harness ewaluacyjny i `FakeLlm` do testowania orkiestratora bez płatnych modeli. Nie należy jednak łączyć kodu produktu z Inference Node: to osobny produkt na wspólnym doświadczeniu.

## 4. Bare metal jako standard

W ofercie głównej agent korzysta z modeli Claude przez Anthropic API, a kod i testy uruchamia na dedykowanej maszynie. Klient zatwierdza zakres danych wysyłanych do API. Azure AI Foundry jest opisany osobno w [wariancie v2](agent-pilot-v2.md).

Każdy zamówiony agent ma osobny serwer fizyczny w Inference Polska. Nie współdzielimy go między klientami. Serwer ma osobny system, szyfrowanie dysku, środowisko programistyczne, narzędzia i konfigurację modeli.

Na tym samym serwerze działają lokalni agenci pomocniczy. Równoległość zależy od sprzętu, czasu budowy i testów oraz dostępności inżyniera.

Jeżeli klient potrzebuje niższego progu cenowego, można zaproponować osobną usługę na współdzielonej infrastrukturze, ale trzeba ją wyraźnie nazwać i nie nazywać bare metal. Standardem produktu pozostaje dedykowana maszyna fizyczna.

## 5. Budżet modeli i rozliczenia

Abonament netto miesięcznie: Maintenance 5 900 zł (1 zadanie o niższej złożoności naraz), Engineering 9 900 zł (1 zadanie o dowolnej złożoności naraz; orientacyjnie jedno zadanie ok. 13 SP dziennie, w Maintenance ok. 5 SP), Dedicated 14 900 zł (2 zadania o dowolnej złożoności naraz, priorytetowy dostęp inżyniera), Enterprise indywidualnie (inżynier na wyłączność, wiele zadań naraz). Rodzaj zadania to stopień złożoności, a nie podział na utrzymanie i rozwój: trudny błąd bywa bardziej złożony niż nowa funkcja.

Maintenance i Engineering uwzględniają w cenie szacowane 500 USD zużycia Anthropic API miesięcznie. To nie gwarantowana pula ani automatyczna dopłata. W innych pakietach API osobno. Limit ustalamy w umowie; po jego osiągnięciu nowe wywołania czekają na zgodę na dalsze koszty.

Klucze dostawców modeli zostają po stronie Inference Polska. Klient nie musi zakładać konta u Anthropic ani u innego dostawcy. To jest techniczny proxy: bramka modeli wybiera dostawcę, wymusza limit projektu i zadania, loguje zużycie oraz przekazuje tylko dozwolony kontekst. Klient widzi w panelu koszt każdego zadania, zużycie i pozostały budżet. Ukrywanie zużycia przed klientem byłoby błędem: niepewność co do kosztu niszczy zaufanie i utrudnia rozliczenie. Ukrywamy złożoność konsoli dostawcy i zarządzanie kluczami, nie fakt zużycia.

W umowie należy wskazać dostawców modeli jako podprocesorów, zakres przesyłanych danych, retencję i zasady zmiany cennika dostawcy. Jeżeli klient wymaga własnego klucza API, można go użyć, ale wtedy klient widzi fakturę dostawcy, a Inference Polska pobiera opłatę za zarządzanie i nadzór.

## 6. Test przed pierwszym klientem

Użyj syntetycznego repozytorium i API. Sprawdź podwójne dostarczenie wiadomości, obcą organizację, cofnięty dostęp, restart po publikacji, awarię testów, próbę zmiany zakresu z README, ponowną zmianę kodu po akceptacji oraz pytanie biznesowe zapisane w Jira lub Azure Boards. W żadnym z tych przypadków nie może powstać nieautoryzowany ani zduplikowany pull request.

Przed sprzedażą potwierdź instalację i czat 1:1 w organizacji testowej, zdalny nadzór zgodny z polityką klienta, zasady retencji i usunięcia danych, licencje oraz budżet. Uzgodnij warunki B2B i aktualizację informacji o przetwarzaniu danych. W raporcie pokaż zakończone i zaakceptowane zadania, poprawki, czas pracy pracownika klienta i koszty, także nieudanych prób. Bez zaakceptowanych zmian nie obliczaj kosztu jednostkowego.

Microsoft Learn: [rozmowy w Teams](https://learn.microsoft.com/en-us/microsoftteams/platform/bots/build-conversational-capability), [tożsamości agentów](https://learn.microsoft.com/en-us/entra/agent-id/what-are-agent-identities), [dostęp gościa](https://learn.microsoft.com/en-us/microsoftteams/guest-access). Workflow: [architecture-standards](https://konradcinkusz.github.io/architecture-standards/).
