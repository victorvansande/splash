# Gekkoo for Color

Spelsite voor de teambuilding bij Gekkoo vzw: duo's zoeken per kamer een geheime kleurcode. Elke juiste hex kleurt de kamer in op de plattegrond en levert een cijfer van de kluiscode op.

Voortgang wordt lokaal in de browser bewaard (knop "reset" onderaan).

## Opbouw

Alles staat in `index.html`: de css, de plattegronden (`DATA` bovenaan het script) en het spel. Geen build en geen dependencies. Lokaal bekijken: `python3 -m http.server` in deze map. GitHub Pages publiceert `main`.

Lettertypes staan zelf gehost in `fonts/` (Bagel Fat One, Bricolage Grotesque, Martian Mono en Gochi Hand, alle vier onder de SIL Open Font License, zie `fonts/OFL.txt`). `og.jpg` is de linkafbeelding: een schermafdruk van de demo, met verzonnen kleuren.

Onderaan staan drie knoppen voor de spelleiding: `intro` (het beginscherm opnieuw), `kluis` (het codeslot voor bij de kluis, ook rechtstreeks via `#kluis`; schermvullend, en enkel te sluiten door de knop rechtsboven ingedrukt te houden) en `reset` (twee keer klikken wist alles).

## Codes aanpassen

De kleurcodes staan niet leesbaar in de bron. Per kamer in `DATA.targets`:

- `h` is `cyrb53("splash:" + HEX, 7)`, met `HEX` in hoofdletters en zonder `#`;
- `o` bepaalt het cijfer van de kluiscode: `(o - (R + G + B)) mod 10`, met R, G en B de drie bytes van de hexcode;
- `slot` is de plaats van dat cijfer in de kluiscode.

`KLUIS_H` is `cyrb53("kluis:" + de zes cijfers, 7)`. Wie een kleurcode wijzigt, rekent dus ook `KLUIS_H` opnieuw uit. Een hash maakt de codes niet geheim: wie de bron heeft, vindt ze in enkele seconden terug. Voor een spel in de refter volstaat dat.

## Demo

`#demo` (of de link "Bekijk het spel in actie" op het beginscherm) speelt een ronde van ongeveer een minuut: de duo's vertrekken, de klok loopt, zes kleuren gaan binnen en de kluis gaat open. De demo gebruikt zes kleuren uit het palet van Gekkoo, nooit de echte codes, en bewaart niets: een echte spelstand in de browser blijft staan.

## Ontwerp

Het portaal is de werktafel van de Kleurmusketiers: papier met korrel, plakband, een stempel, kleurstalen voor de kluiscode en de plattegronden als vellen op tafel. Bij de start is alles half grijs (`--sat` 0,5); elke ontgrendelde kamer geeft de pagina meer kleur terug. Elke merkkleur mengt naar een grijs met ongeveer dezelfde helderheid, zodat de tekst erop leesbaar blijft. Bij minder beweging (systeeminstelling) valt de confetti weg en zijn de zoom en het rad korter.

