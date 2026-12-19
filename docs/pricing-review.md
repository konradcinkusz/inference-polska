# Review cen i modelu rozliczeń

Archiwalne porównanie wariantów. Poniższe ceny i propozycje nie obowiązują. Aktualne zasady: [Managed AI Software Engineering](agent-pilot.md#5-budżet-modeli-i-rozliczenia).

## Co dziś zawiera cena

Obecny cennik Maintenance to 4 900 zł netto/mies. i zawiera 500 USD zużycia Anthropic API. W cenie są też: dedykowany serwer, Hermes Agent, MCP do systemów klienta, telemetria i nadzór inżyniera.

## Dlaczego cena się nie spina

Przy kursie 4,0 zł/USD samo 500 USD to około 2 000 zł. Z 4 900 zł zostaje 2 900 zł. Po odjęciu około 800 zł na dedykowany serwer zostaje 2 100 zł na cały nadzór, wsparcie, administrację i podatki.

- przy 10 godzinach nadzoru: około 210 zł/h,
- przy 20 godzinach nadzoru: około 105 zł/h.

Do tego dochodzi ryzyko kursowe i ryzyko, że klient zużyje cały limit API. Dedykowany serwer, Hermes Agent, pełny dostęp MCP i telemetria to więcej pracy wdrożeniowej i utrzymaniowej niż prosty abonament „agent w chmurze”.

## Rekomendacja

Rozdzielić trzy rzeczy:

1. **Wdrożenie** — jednorazowo, za konfigurację stanowiska.
2. **Abonament platformowy** — serwer, Hermes Agent, MCP, telemetria i nadzór.
3. **Budżet modeli** — osobno, prepaid, z twardym limitem i widocznym zużyciem.

### Proponowana tabela

| Pozycja | Cena netto | Zakres |
| --- | ---: | --- |
| Wdrożenie | 6 900 zł jednorazowo | Dedykowany serwer, Hermes Agent, MCP do 2 systemów, telemetria, polityki dostępu, test i przekazanie |
| Zespół Maintenance | 5 900 zł/mies. | Platforma, serwer, Hermes Agent, MCP, telemetria, do 10 h nadzoru |
| Zespół Developer | 9 900 zł/mies. | Do 20 h nadzoru, więcej integracji i zadań |
| Zespół Dedicated | 14 900 zł/mies. | Do 30 h nadzoru, priorytet, większa liczba agentów |
| Zespół Private | wycena | Lokalne modele i infrastruktura klienta |

Dodatkowe systemy MCP poza dwoma w pakiecie wdrożeniowym: wycena osobna.

### Budżet modeli

Nie wliczać 500 USD API do abonamentu. Klient kupuje prepaid, np. od 500 zł na start. W panelu widzi zużycie, koszt każdego zadania i pozostały budżet. Po wyczerpaniu zadania się zatrzymują do decyzji klienta.

Jeśli klient chce „all-in” z 500 USD w cenie, do abonamentu trzeba doliczyć 2 000–2 500 zł bufora na API i kurs. Wariant all-in dla Maintenance to około 7 900–8 400 zł netto/mies.

## Co to zmienia w ofercie

- 4 900 zł nie jest już ceną „wszystko w cenie”. To cena wejściowa platformy bez budżetu modeli.
- Wdrożenie jest osobną pozycją, bo Hermes Agent, MCP, telemetria i polityki dostępu wymagają pracy przed pierwszym zadaniem.
- Telemetria z Hermes Agent i Anthropic API jest częścią platformy, a nie dodatkiem.
- Pełny dostęp MCP oznacza dostęp przez bramkę MCP do uzgodnionych systemów, nie surowe klucze i nie bezpośredni terminal do całej infrastruktury.

## Do decyzji

- Czy zostajemy przy 4 900 / 8 900 / 12 900 jako cenie platformy bez API, czy wchodzimy w 5 900 / 9 900 / 14 900?
- Czy wdrożenie ma być stałe 6 900 zł, czy zależne od liczby systemów MCP?
- Czy budżet modeli jest prepaid, czy rozliczany po koszcie z marżą serwisową?
