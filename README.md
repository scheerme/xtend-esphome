# Intergas Xtend Monitor & Energy Manager

**Lokale monitoring en dynamische energietarieven voor de Intergas Xtend Eco, met ESPHome en Home Assistant.**

![Platform](https://img.shields.io/badge/platform-ESPHome-18BCF2)
![Integratie](https://img.shields.io/badge/Home%20Assistant-Native%20API-41BDF5)
![Hardware](https://img.shields.io/badge/hardware-M5Stack%20AtomS3R-333333)
![Status](https://img.shields.io/badge/status-experimenteel-orange)

Dit project maakt de lokale gegevens van een Intergas Xtend Eco 5 kW beschikbaar in Home Assistant. Daarnaast kan de ESP32 actuele stroom- en gastarieven rechtstreeks doorgeven aan de economische regeling van de warmtepomp. De Xtend bepaalt vervolgens zelf of verwarmen met elektriciteit of gas voordeliger is.

Alles verloopt lokaal tussen Home Assistant, de ESP32 en de Xtend. Er is geen MQTT-broker, RS485-interface, relaismodule of Intergas-cloudkoppeling nodig voor deze oplossing.

> [!IMPORTANT]
> Dit is een onafhankelijk hobbyproject, getest op een Xtend Eco 5 kW. Het maakt gebruik van een niet-publiek gedocumenteerde HTTP-API. Compatibiliteit met andere modellen en firmwareversies is niet gegarandeerd. Automatisch schrijven naar de Xtend staat bij de eerste installatie uit.

## Functionaliteit

- **Monitoring:** thermisch en elektrisch vermogen, COP, aanvoer- en retourtemperatuur, buitentemperatuur, debiet, CV-waterdruk, compressorfrequentie, ventilatorsnelheid, starts, ontdooicycli en energietotalen.
- **Dynamische tarieven:** actuele all-in stroom- en gasprijzen vanuit Home Assistant, via de ESPHome Native API.
- **Economische regeling:** optionele automatische aansturing van P100, met een autonome watchdog en terugval naar de standaard COP-regeling.
- **Betrouwbare synchronisatie:** authenticatie, vergelijken vóór schrijven, verificatie na schrijven, foutafhandeling en diagnostiek.
- **WiFi-herstel:** automatische herverbindingspogingen, optioneel met een SwitchBot Bot om het fysieke WiFi-knopje van de Xtend te bedienen.
- **Display:** vier lokale statuspagina's, met automatische dimfunctie en handmatige WiFi-retry.

<!-- Optioneel: plaats een geanonimiseerde dashboardfoto in docs/dashboard.png en voeg hier toe:
![Home Assistant-dashboard](docs/dashboard.png)
-->

## Hardware

| Onderdeel | Functie |
| --- | --- |
| M5Stack AtomS3R (ESP32-S3, 128 × 128 display) | ESPHome-controller, WiFi, BLE en lokaal display |
| W5500 Ethernet/PoE-base voor Atom | LAN-verbinding met Home Assistant en voeding via PoE |
| SwitchBot Bot (optioneel) | Fysiek indrukken van het WiFi-knopje van de Xtend |
| Intergas Xtend Eco 5 kW | Warmtepomp met lokaal WiFi-accesspoint |
| Home Assistant met ESPHome | Monitoring, bediening en levering van energietarieven |

De configuratie is afgestemd op deze hardware. De W5500 gebruikt GPIO5 t/m GPIO8; het ingebouwde display en de backlightcontroller gebruiken hun eigen aansluitingen. Een andere ESP32 of Ethernet-base vereist mogelijk aanpassingen aan de pinconfiguratie en displaydriver.

## Architectuur

```mermaid
flowchart LR
    T["ANWB / energieprijsintegratie"] --> HA["Home Assistant"]
    HA <-->|"Native API · Ethernet"| ESP["AtomS3R + W5500"]
    ESP <-->|"Lokale HTTP-API · WiFi"| X["Intergas Xtend Eco"]
    ESP -.->|"Bluetooth"| B["SwitchBot Bot"]
    B -.->|"WiFi-knop"| X
    X --> WP["Warmtepomp"]
    X --> CV["CV-ketel"]
```

De AtomS3R onderhoudt twee netwerkverbindingen: Ethernet voor het thuisnetwerk en WiFi voor het lokale accesspoint van de Xtend (`10.20.30.1`). Hierdoor blijft Home Assistant bereikbaar, ook wanneer de Xtend-verbinding tijdelijk wegvalt.

De thermostaat (in mijn installatie een DIYless Thermostat 3 met Hybrid-regeling) blijft verantwoordelijk voor het wooncomfort. Dit project stuurt geen kamertemperatuur, compressorfrequentie of vorstbeveiliging aan. De keuze tussen warmtepomp en CV-ketel blijft bij Intergas.

## Installatie

1. Maak een back-up van de huidige Xtend-instellingen, in het bijzonder P100, P140, P142 en P144.
2. Voeg de ESPHome-YAML uit deze repository toe aan ESPHome Device Builder. Gebruik een recente ESPHome-versie die de gebruikte Ethernet/WiFi-configuratie ondersteunt.
3. Vul de SSID en het wachtwoord van het Xtend-accesspoint, een eigen ESPHome API-encryptiesleutel en (indien gebruikt) het MAC-adres van de SwitchBot in. Het Bot-adres komt op meerdere plaatsen in de YAML voor.
4. Bewaar persoonlijke gegevens bij voorkeur in `secrets.yaml` en publiceer dit bestand nooit. Schakel SwitchBot-autoherstel niet in zonder aangesloten en geteste Bot.
5. Valideer, compileer en flash de AtomS3R. Sluit de W5500-base aan op het LAN.
6. Activeer het WiFi-accesspoint op de Xtend volgens de Intergas-instructies. Controleer of zowel Ethernet als Xtend-WiFi online zijn.
7. Voeg het ESPHome-apparaat toe aan Home Assistant en controleer de sensoren. Laat de automatische tariefsynchronisatie en economische modus voorlopig uit.

De YAML gebruikt de externe M5Stack-component `lp5562` voor de displayverlichting; deze wordt vanuit de in de configuratie opgenomen Git-repository geladen. Bij andere ESPHome-versies kunnen API- of componentwijzigingen een aanpassing vereisen.

## Dynamische energietarieven

De firmware ondersteunt de volgende parameters:

| Parameter | Omschrijving | Gebruik |
| --- | --- | --- |
| P100 | Hybride bedrijfsmodus | `1` = standaard COP-geregeld; `3` = economisch |
| P140 | Hoog elektriciteitstarief | Actueel all-in stroomtarief in ct/kWh |
| P142 | Laag elektriciteitstarief | Dezelfde waarde als P140 |
| P144 | Gastarief | Actueel all-in gastarief in ct/m³ |

P140 en P142 krijgen dezelfde actuele stroomprijs, zodat de selectie tussen hoog en laag tarief geen invloed heeft op de prijs die de economische regeling gebruikt. Gas wordt alleen bijgewerkt wanneer de afgeronde prijs afwijkt.

### Lokale HTTP-API

| Methode | Endpoint | Doel |
| --- | --- | --- |
| GET | `/api/stats/values?fields=...` | Statistieken uitlezen (polling iedere 30 seconden) |
| POST | `/api/auth` | Authenticeren met de servicecode |
| GET | `/api/params/values` | Actuele parameters uitlezen |
| POST | `/api/params/values` | Gewijzigde parameters schrijven |

De ESP32 bewaart de ontvangen authenticatiecookie in RAM en vraagt zo nodig een nieuwe sessie aan. De POST-payload bevat uitsluitend de te wijzigen parameters, bijvoorbeeld:

```json
{"params":{"P140":53,"P142":53,"P144":185}}
```

Dit komt overeen met € 0,53/kWh stroom en € 1,85/m³ gas. De Xtend retourneert een parameterset waarmee de firmware de wijziging controleert.

Schrijven gebeurt alleen bij een daadwerkelijk verschil, met minstens 60 seconden tussen POST-pogingen. Bij een onzekere uitkomst wordt eerst opnieuw uitgelezen. Ook is er ongeveer ieder uur een leescontrole om afwijkingen te detecteren. De firmware mag alleen de drie tariefparameters wijzigen, plus P100 tussen 1 en 3 als daarvoor expliciet toestemming is gegeven via de schakelaar in Home Assistant.

## Home Assistant-automation

Onderstaand voorbeeld gebruikt de ANWB-all-in-prijssensoren. Een andere energieprovider kan ook, zolang de sensoren actuele prijzen in €/kWh en €/m³ leveren. Pas de entity-ID's en de ESPHome-actienaam aan jouw installatie aan.

De automation wordt uitgevoerd bij een wijziging van de prijs, bij het starten van Home Assistant en elke vijf minuten als heartbeat. Een heartbeat veroorzaakt op zichzelf geen schrijfactie naar de Xtend.

Voeg dit als één item toe aan je bestaande `automations.yaml` (vervang niet het hele bestand):

```yaml
# Append this single list item to automations.yaml. Do not replace your file.
- id: xtend_anwb_energy_price_sync
  alias: "Xtend - ANWB tarieven doorgeven"
  description: "Whole euro cents; 5-minute heartbeat; price-age watchdog; invalid data cancels tariff writes."
  mode: restart
  triggers:
    - trigger: state
      entity_id:
        - sensor.anwb_energie_all_in_current_price
        - sensor.anwb_gas_all_in_current_price
      to: null
    - trigger: time_pattern
      minutes: "/5"
    - trigger: homeassistant
      event: start
  actions:
    - variables:
        electricity_raw: "{{ states('sensor.anwb_energie_all_in_current_price') }}"
        gas_raw: "{{ states('sensor.anwb_gas_all_in_current_price') }}"
        electricity_cents: >-
          {{ (((electricity_raw | float) * 100 + 0.500000001) | int)
             if is_number(electricity_raw) and 0 < (electricity_raw | float) < 100
             else -1 }}
        gas_cents: >-
          {{ (((gas_raw | float) * 100 + 0.500000001) | int)
             if is_number(gas_raw) and 0 < (gas_raw | float) < 100
             else -1 }}
        prices_fresh: >-
          {% set e = states.sensor.anwb_energie_all_in_current_price %}
          {% set g = states.sensor.anwb_gas_all_in_current_price %}
          {% set t = as_timestamp(now()) %}
          {{ e is not none and g is not none and
             0 <= t - as_timestamp(e.last_reported, 0) <= 5400 and
             0 <= t - as_timestamp(g.last_reported, 0) <= 108000 }}
    - action: esphome.intergas_xtend_monitor_set_energy_prices
      data:
        electricity_cents: "{{ electricity_cents | int if prices_fresh else -1 }}"
        gas_cents: "{{ gas_cents | int if prices_fresh else -1 }}"
        valid_for_s: >-
          {{ 600 if prices_fresh and 1 <= (electricity_cents | int) <= 9999
             and 1 <= (gas_cents | int) <= 9999 else 0 }}
        source_now_s: "{{ as_timestamp(now()) | int }}"
        electricity_changed_at: >-
          {{ as_timestamp(states.sensor.anwb_energie_all_in_current_price.last_changed, 0) | int
             if states.sensor.anwb_energie_all_in_current_price is not none else 0 }}
```

De prijzen worden afgerond naar hele eurocenten. De huidige firmware accepteert 1–9999 cent. Nul, negatieve prijzen, ontbrekende waarden en verlopen prijsdata worden niet doorgestuurd als geldige tarieven.

## Watchdog en fallback

De economische watchdog draait op de AtomS3R zelf. Home Assistant hoeft niet online te blijven om de watchdog te laten werken; de ESP32 moet wel actief zijn en de Xtend kunnen bereiken.

| Situatie | Gedrag |
| --- | --- |
| Geldige prijzen ontvangen | Tarieven vergelijken en alleen indien nodig synchroniseren |
| Geen geldige heartbeat gedurende 10 minuten | Geen nieuwe tarief-POST's |
| HA meldt expliciet ongeldige prijzen | Tariefupdates direct pauzeren |
| 60 minuten sinds de laatste geldige prijsontvangst | P100 terug naar `1`, mits automatische modus actief is |
| Afgerond stroomtarief 24 uur ongewijzigd | Eveneens P100 naar `1` |
| Geldige, voldoende recente prijzen terug | Eerst tarieven synchroniseren en verifiëren, daarna P100 naar `3` |
| Xtend-WiFi niet bereikbaar | Geen schrijfacties mogelijk; opnieuw verbinden en daarna controleren |

De 24-uurscontrole is een extra beveiliging tegen een vastgelopen prijsintegratie. Een heartbeat of een wijziging van alleen de gasprijs reset deze controle niet. Een legitiem gelijkblijvend stroomtarief kan de beveiliging ook activeren. De laatst bekende afgeronde stroomprijs en het wijzigingstijdstip worden op de ESP32 bewaard om deze controle na een herstart te kunnen hervatten.

> [!NOTE]
> Automatische tariefsynchronisatie én automatische economische modus moeten aanstaan voordat de watchdog P100 mag wijzigen. Beide schakelaars zijn bij een eerste installatie uitgeschakeld; latere keuzes worden onthouden. Uitschakelen zet P100 niet automatisch terug naar 1. Doe dat indien gewenst handmatig in de Xtend.

## Ingebruikname en diagnose

1. Laat P100 op `1` staan. Druk in Home Assistant op **Xtend tarieven uitlezen** en controleer de bevestigde tarieven.
2. Voer de HA-automation handmatig uit. Controleer **Xtend ANWB tarieven geldig** en de ontvangen prijzen.
3. Druk op **Xtend tarieven eenmalig toepassen**. Controleer de teruggelezen prijzen en de POST-tellers.
4. Herhaal de test na minimaal 60 seconden met ongewijzigde prijzen. De POST-teller mag dan niet toenemen.
5. Schakel pas na een geslaagde test de automatische tariefsynchronisatie in. De automatische economische modus is een aparte opt-in waarmee ook P100 wordt beheerd.
6. Test de fallback en het herstel onder gecontroleerde omstandigheden, voordat je de regeling onbeheerd gebruikt.

Handige diagnose-entiteiten in Home Assistant:

| Entiteit (weergavenaam) | Informatie |
| --- | --- |
| Xtend ANWB tarieven geldig | Zijn de ontvangen prijzen bruikbaar? |
| Xtend bevestigd stroomtarief hoog/laag | Werkelijk uit de Xtend teruggelezen prijzen |
| Xtend bevestigd gastarief | Werkelijk uitgelezen gasprijs |
| Xtend tarieven gesynchroniseerd | Komen de gewenste en bevestigde prijzen overeen? |
| Xtend hybride bedrijfsmodus P100 | Werkelijke economische modus |
| Xtend economische watchdog status | Actieve regeling of reden voor fallback |
| Xtend laatste tariefactie | Resultaat van de laatste API-aanroep |
| Xtend tarief POST pogingen / bevestigd sinds boot | Aantal schrijfverzoeken en bevestigde wijzigingen |
| Xtend stroomtarief ongewijzigd sinds | Leeftijd van de afgeronde stroomprijs |
| Xtend zonder geldige tarieven sinds | Tijd sinds de laatste geldige prijsontvangst |

## Display en WiFi-herstel

| Scherm | Inhoud |
| --- | --- |
| 1 | Ethernetstatus en IP-adres |
| 2 | Xtend-WiFi, IP-adres, herverbindingspogingen en countdown |
| 3 | Warmtepompvermogen en aanvoer-/retourtemperatuur |
| 4 | Actuele tarieven, indicatieve omslag-COP en synchronisatie-/fallbackstatus |

Kort indrukken wisselt van scherm. Ongeveer 1,5 seconde ingedrukt houden start een handmatige WiFi-retry. De displayverlichting dimt na 30 seconden naar circa 33%.

Bij verbindingsverlies volgt eerst een serie van vijf snelle WiFi-pogingen en daarna een oplopende wachttijd van één tot vijf minuten. Indien ingeschakeld kan de SwitchBot na de snelle pogingen het fysieke WiFi-knopje indrukken. Automatisch indrukken is begrensd om herhaaldelijk bedienen bij een langdurige storing te voorkomen. Een verzonden BLE-commando is geen bevestiging van een geslaagde fysieke druk; de werkelijke verbinding en API-data worden daarom afzonderlijk gemonitord.

## Economisch omslagpunt en praktijkresultaten

Een indicatieve omslag-COP is:

```text
Omslag-COP = stroomprijs (€/kWh) × 8,8 / gasprijs (€/m³)
```

Hierbij is 8,8 kWh de aangenomen hoeveelheid bruikbare warmte uit één m³ gas. Bij € 0,53/kWh stroom en € 1,85/m³ gas komt dit uit op **COP 2,52**. Dit is een eigen indicatieve berekening, niet een bevestigde uitlezing van de interne Intergas-drempel.

In mijn installatie met vloerverwarming is bij zacht winterweer een gerapporteerde COP van circa 7–8 per dag haalbaar gebleken, met ongeveer 25–26 °C aanvoer en 1,6–1,7 kW thermisch vermogen in deellast. Dit zijn praktijkwaarden uit de interne Xtend-metingen, geen onafhankelijke laboratoriummetingen of gegarandeerde prestaties. Het hoge rendement is bovendien niet uitsluitend toe te schrijven aan dit project; de installatie en thermostaatregeling spelen een grote rol.

## Bekende aandachtspunten

> [!WARNING]
> **Geheugenslijtage in de Xtend is nog niet opgehelderd.** Bij uurtarieven zijn maximaal 8.760 tariefmomenten per jaar mogelijk, bij kwartiertarieven 35.040. Extra moduswijzigingen of herhaalde pogingen kunnen daar nog bij komen. Een POST kan één of meerdere interne geheugenschrijfacties veroorzaken. Het is nog onbekend of Intergas de tariefparameters permanent opslaat, welk geheugentype daarvoor wordt gebruikt en of wear leveling wordt toegepast. Deze vraag is bij Intergas neergelegd. Laat automatisch schrijven uitgeschakeld als je dit risico niet wilt nemen.

- De HA-automation gebruikt `last_reported` voor een extra ouderdomscontrole (90 minuten voor stroom, 30 uur voor gas). Afhankelijk van de prijsintegratie kan een geldige, gelijkblijvende waarde daardoor tijdelijk worden afgekeurd. Dit is een bekend aandachtspunt; controleer de automation-traces bij onverwachte fallback.
- De normale lees- en schrijfaanroepen voor tarieven werken op de geteste Xtend Eco. De langdurige werking en alle watchdogscenario's zijn nog niet volledig in de praktijk gevalideerd.
- De optionele economische raw-diagnosevelden zijn experimenteel en worden alleen handmatig opgevraagd. Veld `f9c9` gaf op mijn Eco een HTTP-fout. Test onbekende velden niet automatisch of bij een instabiele verbinding.
- De lokale Xtend-API gebruikt HTTP. Houd het accesspoint en de ESPHome-interface lokaal; stel geen service-endpoints bloot aan het internet. Deel geen wachtwoorden, API-sleutels of sessiecookies.

## Feedback en bijdragen

Ervaringen met andere Xtend-modellen, firmwareversies, lokale API-velden, ESPHome-compatibiliteit en de opslag van tariefparameters zijn welkom via GitHub Issues of pull requests. Vermeld bij een probleem bij voorkeur je Xtend-model, firmwareversie, ESPHome-versie en relevante geanonimiseerde logs.

Dit project is niet verbonden aan of ondersteund door Intergas, M5Stack, SwitchBot, ANWB of Home Assistant. Gebruik de configuratie op eigen verantwoordelijkheid en laat de ingebouwde beveiligingen van de installatie intact.
