# Super zespoły v2: Azure AI Foundry

Projekt osobnego wariantu oferty, nie opis wdrożenia. Podział odpowiedzialności, bramki człowieka i procedura `ticket-delivery` są wspólne z [ofertą główną](agent-pilot.md). Różnią się środowiska, rozliczenia i zakres planowanego audytu.

## Środowisko i rozliczenia

Projekty, agenci i modele v2 są konfigurowane w Azure AI Foundry. Kod i testy wymagają osobnego izolowanego środowiska w Azure. Sieć, tożsamości, dostęp do repozytorium i telemetria wymagają konfiguracji oraz zgody klienta. Potwierdzić dostępność modelu, region przetwarzania, retencję i ograniczenia sieciowe przed pilotażem. Azure nie oznacza automatycznie zerowej retencji ani przetwarzania wyłącznie w UE.

- **Azure Inference Polska:** oferta określa koszt usługi, zakres uruchomienia, wliczoną pulę i dopłaty.
- **Azure klienta:** klient płaci za zużycie w swojej subskrypcji. Inference Polska rozlicza uruchomienie, platformę i obsługę. Private oznacza uzgodnione ograniczenia sieci, dostępu i retencji, nie tryb offline.

Limity pracy mają wstrzymywać nowe wywołania. Koszt rozpoczętych operacji może być jeszcze naliczony; alert budżetu Azure nie jest blokadą wydatków.

## Planowany audyt i polityki

- Historia zadania łączy zgłoszenie, sesje i operacje narzędziowe, decyzje człowieka, wersję kodu, testy, PR, odbiór i wdrożenie. Rejestr decyzji nie podlega próbkowaniu śladów diagnostycznych.
- Panel ma pokazywać wyłącznie projekty dostępne użytkownikowi oraz szacunek kosztu odróżniony od faktury. Surowa telemetria nie jest produktem dla klienta. Prompty i odpowiedzi wyłącznie w uzgodnionym zakresie, po redakcji sekretów, z osobną kontrolą dostępu, eksportem i retencją.
- Uzgadniamy modele, zakres danych, DEV/TEST i polityki operacji. Repozytorium pozostaje u klienta. Agent nie scala do `main` ani nie ma dostępu do produkcji i jej sekretów. Ograniczenia egzekwują uprawnienia, sieć i bramka MCP, a nie sam prompt.
- Pakiet do przeglądu prawnego: umowa usługowa, NDA, DPA w razie powierzenia, zasady użycia AI i dostępu; uzgodnić podprocesorów, prawa do kodu, incydenty, odpowiedzialność, eksport i usunięcie kopii.

Przed sprzedażą zweryfikować izolację dwóch syntetycznych projektów, odmowę po cofnięciu uprawnienia, redakcję przed eksportem oraz możliwość powiązania decyzji i dowodów z konkretną wersją kodu. Panele audytu i polityk nie są jeszcze wdrożone.
