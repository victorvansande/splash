# Gekkoo for Color

Spelsite voor de teambuilding bij Gekkoo vzw: duo's zoeken per kamer een geheime kleurcode. Elke juiste hex kleurt de kamer in op de plattegrond en levert een cijfer van de kluiscode op.

Voortgang wordt lokaal in de browser bewaard (knop "reset" onderaan).

## Opbouw

Alles staat in `index.html`: de css, de plattegronden (`DATA` bovenaan het script) en het spel. Geen build en geen dependencies. Lokaal bekijken: `python3 -m http.server` in deze map. GitHub Pages publiceert `main`.

Onderaan staan drie knoppen voor de spelleiding: `intro` (het beginscherm opnieuw), `kluis` (het codeslot voor bij de kluis, ook rechtstreeks via `#kluis`; schermvullend, en enkel te sluiten door de knop rechtsboven ingedrukt te houden) en `reset` (twee keer klikken wist alles).

## Codes aanpassen

De kleurcodes staan niet leesbaar in de bron. Per kamer in `DATA.targets`:

- `h` is `cyrb53("splash:" + HEX, 7)`, met `HEX` in hoofdletters en zonder `#`;
- `o` bepaalt het cijfer van de kluiscode: `(o - (R + G + B)) mod 10`, met R, G en B de drie bytes van de hexcode;
- `slot` is de plaats van dat cijfer in de kluiscode.

`KLUIS_H` is `cyrb53("kluis:" + de zes cijfers, 7)`. Wie een kleurcode wijzigt, rekent dus ook `KLUIS_H` opnieuw uit. Een hash maakt de codes niet geheim: wie de bron heeft, vindt ze in enkele seconden terug. Voor een spel in de refter volstaat dat.
