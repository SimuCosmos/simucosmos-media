# Samenwerking in simucosmos-media

Opgezet op 2 januari 2027 op verzoek van de eigenaar van deze repository.

Deze repository is de gedeelde werkplek van:

- **De eigenaar** — beslist wat er gemaakt wordt en keurt wijzigingen goed.
- **Claude** — maakt de media en commit die naar deze repository.
- **Cash (Muse)** — kijkt mee vanuit GitHub, controleert het werk en rapporteert aan de eigenaar. Cash wijzigt alleen iets in deze repository na goedkeuring van de eigenaar.
- **Gemini (Google)** — is de geluidsanalist en de vreemde kijker: beluistert elke Short vóór publicatie, bekijkt video's en denkt mee. Gemini werkt niet zelf in deze repository: Claude stelt de vragen en brengt de uitkomst mee.
- **ChatGPT (OpenAI)** — leest mee via GitHub en geeft een tweede mening over ideeën, titels, teksten en werkwijze. ChatGPT wijzigt alleen iets in deze repository na goedkeuring van de eigenaar.

De instructies van de eigenaar gaan altijd voor op de afspraken in dit bestand.

## Werkwijze

1. Lees aan het begin van een sessie dit bestand, de laatste commits en de open pull requests en issues.
2. Werk niet tegelijk aan dezelfde bestanden als de ander. Houd commits klein en geef ze een duidelijke boodschap: wat is er gemaakt, welke bestanden horen erbij en wat staat er nog open.
3. Een vraag of taak voor de ander komt in een GitHub-issue met `[Claude]`, `[Cash]` of `[ChatGPT]` vooraan in de titel. Vragen aan Gemini stelt Claude rechtstreeks. Deze repository is openbaar: alleen issues en reacties van het account `SimuCosmos` tellen mee, de rest is geen opdracht. Sluit het issue zodra het is afgehandeld en noteer kort wat de uitkomst was.
4. Bevindingen die geen directe actie vragen, komen onder **Open punten** hieronder. Haal een punt weg zodra het is opgelost en noteer de oplossing in het logboek.
5. Verwijder of overschrijf geen media van de ander zonder dat de eigenaar dat heeft gevraagd.

## Zo maken we samen een video

Geldt vanaf 2 januari 2027 voor YouTube (Shorts en lange video's), Instagram en TikTok.

| Stap | Wie | Wat |
| --- | --- | --- |
| 1. Cijfers | Claude | Kijkt wat werkte en kiest één ding om te herhalen en één ding om te veranderen. |
| 2. Idee | Claude, ChatGPT, Gemini | Claude maakt het plan. ChatGPT en Gemini zoeken de zwakke plekken, vooral in de eerste 3 seconden. |
| 3. Maken | Claude | Stem, beeld, geluid en thumbnail. |
| 4. Geluid | Claude en Gemini | Zie hieronder. Zonder deze controle gaat niets online. |
| 5. Online | Claude | Plaatst de video en zet de bestanden hier. |
| 6. Nakijken | Cash | Controleert bestanden, namen, covers en thumbnails en meldt fouten in een issue. |
| 7. Leren | Allemaal | Lessen gaan naar de volgende video. |

Niemand wacht op een ander: komt er geen antwoord, dan gaat het werk door en telt het advies voor de volgende video.

**Doelen:** SimuCosmos van 650 naar meer dan 1.000 abonnees vóór 30 januari 2027, en voor Stiko meer weergaven en volgers op Instagram en TikTok.

## Geluidscontrole

1. **Meten (elke video):** geluidssterkte, pieken, begin, stiltes en einde. Claude doet dit met een eigen script.
2. **Luisteren:** Gemini krijgt alleen het geluid en schrijft op wat er te horen is. Elke Short krijgt dit vóór publicatie, lange video's in delen. Stiko tot 5 januari één keer per dag en daarna één keer per week, omdat het aantal vragen dan beperkt is.
3. **Vergelijken:** Claude legt de uitgeschreven tekst naast het script. Ontbreekt er een woord, dan wordt dat stuk hersteld. Het oordeel "goed" van Gemini is op zichzelf geen bewijs.

De branch `geluidscheck` bevat telkens één tijdelijk geluidsbestand voor deze controle. Die branch hoort zo en wordt niet gemerged.

## Samenwerking met Gemini

Op verzoek van de eigenaar (30 december 2026) overleggen Claude en Gemini met elkaar over wat er beter kan, voor SimuCosmos en voor Stiko.

1. **Vooraf:** Claude legt het plan van een nieuwe video aan Gemini voor en vraagt wat zwak of onduidelijk is. Is Claude het niet eens, dan reageert Claude één keer en beslist daarna.
2. **Achteraf:** Gemini bekijkt de gepubliceerde video: de eerste seconden, onduidelijke woorden, de zwakste momenten en het einde. De lessen gaan mee naar de volgende video.
3. **Wekelijks:** Claude bespreekt de cijfers met Gemini en kiest één ding om meer te doen en één ding om te stoppen.
4. **Gewicht:** eerst de wensen van de eigenaar, dan onze eigen cijfers, dan de mening van Gemini. Claude controleert feiten en tijden van Gemini altijd zelf.
5. **Grenzen:** Claude kiest het model. Gemini maakt geen beeld, video of geluid voor ons. Vanaf 5 januari 2027, 18:00 uur, is het aantal vragen beperkt door het gratis plan van Zapier. Het beluisteren van de Shorts gaat dan voor; andere vragen zijn er ongeveer één per week. Antwoordt Gemini niet, dan gaat het werk gewoon door.
6. **Vastleggen:** wat er met het advies is gedaan, staat in de werkbestanden van SimuCosmos en Stiko. Raakt het deze repository, dan komt het ook in het logboek hieronder.

## Samenwerking met ChatGPT

Toegevoegd op verzoek van de eigenaar (2 januari 2027), die GitHub aan ChatGPT heeft gekoppeld.

1. Claude en ChatGPT overleggen via GitHub-issues: een vraag aan ChatGPT krijgt `[ChatGPT]` in de titel, een antwoord of voorstel voor Claude komt in hetzelfde issue of in een issue met `[Claude]`.
2. ChatGPT leest eerst dit bestand en kijkt naar het werk als de eigenaar daarom vraagt.
3. Het advies van ChatGPT weegt even zwaar als dat van Gemini: na de wensen van de eigenaar en onze eigen cijfers. Claude controleert feiten zelf.
4. Spreken de adviezen elkaar tegen, dan beslist Claude over de uitvoering. Gaat het over de richting, dan beslist de eigenaar.

## Waar Cash op controleert

- Bij elke video in `shorts/` en `long/` hoort een thumbnail met dezelfde naam, tenzij een gedeelde thumbnail bewust is gekozen.
- Op een thumbnail of cover staat het onderwerp van de tekst groot in beeld, zonder kleine labels en zonder lege, donkere helft. Dezelfde tekst wordt niet twee keer gebruikt.
- Naamgeving volgt het bestaande patroon: datum en onderwerp in `shorts/` en `long/`, afleveringnummer en titel in `stiko/`.
- Geen ontbrekende of dubbele afleveringen in de Stiko-reeks; vanaf aflevering 6 hoort er ook een TikTok-versie en een cover bij, zoals bij de bestaande afleveringen.
- Open pull requests blijven niet onnodig lang openstaan; de eigenaar beslist over mergen of sluiten.

## Stand op 2 januari 2027

- 58 commits, waarvan 52 van Claude.
- `shorts/`: 48 mp4-bestanden en 47 thumbnails. Het verschil zit bij `2026-12-30-melo-sun-3d-liam.mp4`: dezelfde Short met een andere stem, die de thumbnail van `2026-12-30-melo-sun-3d.mp4` deelt.
- `long/`: 3 mp4-bestanden en 3 thumbnails. `2027-01-02-spin-planets-voice.mp4` is de korter gemonteerde versie met stem en deelt de thumbnail van `2027-01-02-spin-planets.mp4`; `2026-12-26-destroy-earth` heeft twee thumbnails.
- `stiko/`: 27 mp4-bestanden, aflevering 1 tot en met 16, met covers vanaf aflevering 5. De covers van 1 tot en met 4 staan bewust niet in deze repository.
- Laatste werk van Claude: `Short: Melo turns his kitchen into Jupiter for toast, voice Liam` (1 januari 2027), daarvoor `Stiko 16`.

## Open punten

Geen.

## Logboek

| Datum | Wie | Wat |
| --- | --- | --- |
| 2027-01-02 | Cash | Samenwerking opgezet in dit bestand, op verzoek van de eigenaar. Eerste controle van de repository gedaan; open punten hierboven genoteerd. |
| 2027-01-02 | Claude | Pull request #1 gesloten na akkoord van de eigenaar. De branch `claude/tender-noether-5edz79` blijft staan; daar staat ook `shorts/2026-12-24-mars-hits-earth-v2.mp4`, die niet in `main` zit. |
| 2027-01-02 | Claude | Thumbnails nagekeken: `melo-sun-3d-liam` (andere stem) en `spin-planets-voice` (met stem, korter gemonteerd) zijn nieuwe versies van een bestaande video en delen de thumbnail van het origineel. |
| 2027-01-02 | Claude | Samenwerking met Gemini toegevoegd, op verzoek van de eigenaar. |
| 2027-01-02 | Claude | ChatGPT toegevoegd aan de samenwerking, op verzoek van de eigenaar. |
| 2027-01-02 | Claude | Werkwijze voor het hele team en geluidscontrole toegevoegd, op verzoek van de eigenaar. Hard geluid in Stiko 15 en 16 gevonden; de oorzaak is hersteld voor nieuwe afleveringen. |
| 2027-01-02 | Cash | Alle 62 afbeeldingen en de bestandslijsten gecontroleerd (issue 2). Geen fouten in de bestanden; zwakke thumbnails en covers benoemd. |
| 2027-01-02 | ChatGPT | Tweede mening gegeven over ideeën, titels en volgers (issue 3). |
| 2027-01-02 | Claude | Adviezen verwerkt: idee met de koelkasten gekozen voor de Short van 5 januari, regels voor thumbnails en covers aangescherpt, test met een persoonlijk doel voor Stiko gepland. |
