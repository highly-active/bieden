[Bieden (kaartspel) - Wikipedia](https://nl.wikipedia.org/wiki/Bieden_(kaartspel))

# Bieden zonder wijs

Bieden is een kaartspel voor vier spelers in twee paren. Hieronder staan de
spelregels voor de variant zonder wijs, met in totaal 141 kaartpunten.

**De lokale afspraken hieronder gaan boven de algemene Wikipedia-regels.**
De Wikipedia-pagina beschrijft voornamelijk een variant met wijs. De daar
genoemde wijs, biedconventies en bijzondere spelvormen gelden daarom niet
automatisch voor deze variant.

## 1. Basisregels en lokale afspraken

Voor deze variant gelden de volgende afspraken:

- Zonder wijs en zonder extra punten: er zijn precies 141 kaartpunten.
- Bieden begint vanaf 100, met verhogingen van 5 of 10.
- Iedere speler heeft maar een biedbeurt.
- Troeven mag ook als je de uitgekomen kleur nog hebt.
- Anders moet je kleur bekennen als je die hebt.
- Troeven en overtroeven zijn niet verplicht.
- Als iemand troef uitkomt, moet je troef volgen als je die hebt.
- De kaartvolgorde is die van de gelinkte Wikipedia-pagina.
- De maat kan ieder potje iemand anders zijn.
- De boomtelling valt voorlopig buiten deze regels.

Voor de basisindeling, deelrichting, eerste bieder en eerste uitkomst is de
Wikipedia-pagina het uitgangspunt. Mogelijke lokale afwijkingen staan in
sectie 10.

Nog open huisregels staan in sectie 10. Die worden pas onderdeel van deze
regels nadat ze zijn vastgesteld.

## 2. Spelers, kaarten en delen

- Vier spelers, in twee paren.
- Partners zitten tegenover elkaar.
- De paren blijven binnen een potje gelijk; bij het volgende potje kan de
  partnerindeling veranderen.
- Gebruik 32 kaarten: zeven, acht, negen, tien, boer, vrouw, heer en aas van
  schoppen, harten, ruiten en klaveren.
- Iedere speler krijgt acht kaarten. Er zijn geen overgebleven kaarten.
- Volgens de bron wordt met de klok mee gedeeld, in twee rondes van vier kaarten.
- De speler links van de deler begint met bieden.
- Bij een volgend potje schuift de deelbeurt volgens de bron een plaats door.

Voorbeelden gebruiken deze vaste zitvolgorde, met de klok mee:

| Speler | Positie | Paar |
| --- | --- | --- |
| Jij | A | Jij en je maat |
| Links | B | Links en rechts |
| Je maat | C | Jij en je maat |
| Rechts | D | Links en rechts |

De speelvolgorde begint steeds bij degene die uitkomt en loopt daarna door
deze zitvolgorde. Als je maat uitkomt, is de volgorde dus:
je maat, rechts, jij, links. "Links" en "rechts" zijn vaste zitplaatsen,
niet de spelers voor en na de huidige leider.

## 3. Bieden

1. De eerste bieder mag passen of een bod vanaf 100 doen.
2. Daarna krijgt iedere volgende speler eenmaal de gelegenheid om te passen
   of het hoogste bod te verhogen.
3. Verhogingen van 5 of 10 zijn toegestaan. Grotere sprongen zijn nog niet
   bevestigd.
4. De biedronde eindigt nadat alle vier spelers aan de beurt zijn geweest.
   Er wordt dus niet doorgeboden totdat drie spelers achter elkaar passen.
5. De hoogste bieder speelt samen met zijn maat voor het geboden puntenaantal.
   Er wordt niet voor een aantal slagen geboden.
6. De hoogste bieder komt uit voor de eerste slag.
7. De kleur van die eerste kaart wordt de troefkleur voor het hele potje.

Met een gelijke bieding neem je het contract niet over: overbieden moet hoger zijn.
Een pas geeft geen zekerheid over de kaarten van een speler.

Voorbeeld:

| Speler | Bieding |
| --- | --- |
| Jij | Pas |
| Links | 100 |
| Je maat | 105 |
| Rechts | Pas |

Je maat komt uit en kiest met zijn eerste kaart de troefkleur.
Jullie moeten samen minstens 105 kaartpunten halen.

Er zijn maximaal 141 kaartpunten te behalen. De precieze lokale grens voor
een toegestaan bod is nog niet bevestigd. Op een raster van 5 punten is 140
het hoogste haalbare normale bod; een bod boven 141 is zonder extra punten
niet haalbaar. Dit is geen bevestiging van een bijzondere bieding van 141.

## 4. Een kaart spelen: wat mag en wat moet?

De **uitgekomen kleur** is de kleur van de eerste kaart van de huidige slag.
De troefkleur blijft gedurende het hele potje dezelfde.

### Als een niet-troefkleur is uitgekomen

- Heb je die kleur, dan moet je die volgen, **tenzij je troeft**.
- Je mag dus ook troeven wanneer je de uitgekomen kleur nog hebt.
- Heb je die kleur niet, dan mag je iedere kaart spelen.
- Je bent in dat geval niet verplicht om te troeven.
- Heb je de uitgekomen kleur wel, dan mag je geen andere niet-troefkleur
  afgooien.

### Als troef is uitgekomen

- Heb je troef, dan moet je een troefkaart spelen.
- Heb je geen troef, dan mag je iedere andere kaart spelen.
- Je hoeft geen hogere troef te spelen dan de troef die al op tafel ligt.

### Overige bepalingen

- Overtroeven is niet verplicht.
- Je hoeft niet te proberen de slag te winnen.
- Je mag ook troeven als je maat op dat moment voorligt.
- Er is geen bevestigde uitzondering voor de troefboer; implementeer die
  niet zonder een aanvullende lokale afspraak.

### Eenduidige bepaling van legale kaarten

Onderstaande pseudocode beschrijft alleen de spelregels, niet de beste zet:

```text
legale_kaarten(hand, uitgekomen_kleur, troefkleur):
    als je uitkomt:
        return alle kaarten in hand

    kaarten_in_kleur = kaarten in hand van uitgekomen_kleur
    troeven = kaarten in hand van troefkleur

    als uitgekomen_kleur == troefkleur:
        als troeven niet leeg:
            return troeven
        return alle kaarten in hand

    als kaarten_in_kleur niet leeg:
        return kaarten_in_kleur samen met troeven

    return alle kaarten in hand
```

## 5. Welke kaart wint een slag?

### Troef, van hoog naar laag

**Boer, negen, aas, heer, vrouw, tien, acht, zeven.**

### Niet-troef, van hoog naar laag

**Aas, heer, vrouw, boer, tien, negen, acht, zeven.**

De winnaar wordt als volgt bepaald:

1. Zijn er troeven gespeeld, dan wint de hoogste gespeelde troef.
2. Zijn er geen troeven gespeeld, dan wint de hoogste kaart van de
   uitgekomen kleur.
3. Een kaart van een andere niet-troefkleur kan de slag nooit winnen.

De winnaar neemt alle vier kaarten van de slag voor zijn paar en komt uit
voor de volgende slag. De winnaar kan dus ook de maat van de bieder zijn.

**Kaartsterkte en puntenwaarde zijn verschillende zaken.**
Een niet-troefheer verslaat bijvoorbeeld een niet-troeftien, ondanks dat de
tien meer punten waard is.

## 6. Punten

| Kaart | Als troef | Als niet-troef |
| --- | ---: | ---: |
| Boer | 20 | 1 |
| Negen | 14 | 0 |
| Aas | 11 | 11 |
| Heer | 3 | 3 |
| Vrouw | 2 | 2 |
| Tien | 10 | 10 |
| Acht | 0 | 0 |
| Zeven | 0 | 0 |

- Alle vier kaarten van een gewonnen slag tellen mee voor het winnende paar.
- De troefkleur bevat 60 punten.
- Iedere andere kleur bevat 27 punten.
- Het totaal is dus 60 + 27 + 27 + 27 = **141 punten**.
- Geen wijs, reeksen, carres, marriage of belote.
- Geen extra punten voor de laatste slag.
- Geen extra punten voor het halen van alle punten of alle slagen.

## 7. Einde en uitslag

Een volledig uitgespeeld potje heeft acht slagen en 141 verdeelde kaartpunten.

- De biedende partij slaagt als haar puntenaantal **minstens** het bod is.
- Anders slaagt de verdedigende partij.
- Een uitslag van bijvoorbeeld 59 tegen 82 betekent dat een bod van 105
  niet gehaald is, ook als de biedende partij meer slagen won.
- Boompunten, strafpunten en het winnen van een hele boom vallen buiten deze
  specificatie.

Een simulator kan herkennen dat de uitslag al vaststaat:

```text
bod_gehaald = punten_bieders >= bod

bod_onhaalbaar =
    punten_bieders + nog_onverdeelde_kaartpunten < bod
```

Equivalent: het bod is onhaalbaar zodra de verdedigers meer dan
`141 - bod` punten hebben. Bij een bod van 100 zijn 42 verdedigingspunten
voldoende; bij 105 zijn 37 voldoende.

Een trainingsspel kan vroeg stoppen zodra de uitslag vaststaat. Dit is geen
vastgestelde huisregel voor een echt potje. Bij vroeg stoppen blijft de score
een tussenstand, geen volledig uitgespeelde eindstand: de ongespeelde kaarten
bevatten nog punten.

## 8. Voorbeelden die een simulator correct moet afhandelen

### Troeven terwijl je kunt volgen

Harten is troef. Klaverennegen is uitgekomen.
Je hebt klaverenaas, hartentien en schoppenzeven.

Je mag klaverenaas of hartentien spelen. Schoppenzeven is niet toegestaan.

### Geen verplichting om te troeven

Harten is troef. Ruitenheer is uitgekomen.
Je hebt geen ruiten, maar wel hartentien en schoppenzeven.

Beide kaarten zijn toegestaan.

### Verplicht troef volgen, niet verplicht overtroeven

Harten is troef. Hartenheer is uitgekomen.
Je hebt hartennegen, hartenzeven en klaverenaas.

Hartennegen en hartenzeven zijn toegestaan; klaverenaas niet.
Hartenzeven mag dus ook al kan hartennegen de heer verslaan.

### De tien is geen hoge niet-troefkaart

Ruiten is troef. De slag bevat, in deze volgorde:
schoppenzeven, schoppennegen, schoppenheer en schoppentien.

Schoppenheer wint. De slag is 13 punten waard.

### Een andere kleur telt wel mee in de punten

Harten is troef. De slag bevat, in deze volgorde:
hartennegen, ruitenacht, schoppennegen en hartenvrouw.

Hartennegen wint. De slag is 16 punten waard.

## 9. Randvoorwaarden voor een simulator

- Leg alle vier handen vast voordat iemand biedt of speelt.
- Voor een willekeurig potje: schud de 32 unieke kaarten en verdeel ze zonder
  terugleggen. Iedere hand heeft precies acht kaarten.
- Verander de verborgen handen niet achteraf om een keuze te belonen,
  te bestraffen of een uitleg passend te maken.
- Toon een speler alleen zijn eigen hand en de publiek gespeelde kaarten.
- Laat bots hun beslissingen baseren op hun eigen hand en publieke informatie,
  niet op de verborgen handen van andere spelers.
- Bewaar beginhanden, biedingen, troefkleur, volledige slagen, een eventuele
  lopende slag, de speler aan zet en punten per paar.
- Leid resterende handen af door gespeelde kaarten uit de beginhanden te halen.
- Controleer kaartbezit en de legale kaarten voordat een zet wordt uitgevoerd.
- Een ongeldige zet verandert de speltoestand niet; meld de reden expliciet.
- Controleer speelvolgorde, slagwinnaar en punten afzonderlijk.
- Bij acht slagen zijn alle 32 kaarten precies eenmaal gespeeld en tellen de
  twee paarscores op tot 141.
- Benoem duidelijk wie welke kaart speelde. Schrijf kaartnamen voluit:
  bijvoorbeeld "schoppenheer", niet alleen een symbool of "heer".
- Een ongedaan gemaakte zet moet ook afgeleide slagen, uitkomsten en scores
  terugdraaien. Laat de oorspronkelijke kaartenverdeling gelijk.
- Een verplichte zet kan in een trainingsinterface automatisch worden
  uitgevoerd, maar toon dan welke kaart namens de speler is gespeeld.
- Houd biedstrategie, botstrategie en seinconventies apart van de spelregels.
  De regels bepalen wat legaal is, niet wat optimaal is.
- Beoordeel een keuze op informatie die toen beschikbaar was. Een goede
  uitkomst bewijst niet dat een keuze goed was, en andersom.

## 10. Open lokale afspraken

Bevestig dit voordat een simulator een volledige dorpswedstrijd ondersteunt:

1. **Iedereen past:** opnieuw delen, verplicht spelen, of een andere regel?
   Wikipedia noemt meerdere varianten; de lokale keuze is niet bevestigd.
2. **Biedgrenzen:** mogen grotere verhogingen dan 10, welke openingsboden
   zijn toegestaan en wat is het maximale bod?
3. **Bijzondere spelvormen:** bestaan pandoer, overleg of andere aparte
   biedingen aan deze tafel? Voorlopig niet opnemen.
4. **Boomtelling:** beginscore, aftrek bij succes, straf bij falen en
   gevolgen voor de andere partij.
5. **Vroeg stoppen:** wanneer mag een echt potje worden afgebroken en hoe
   worden ongespeelde punten eventueel verwerkt?
6. **Seinen:** welke afspraken met gespeelde kaarten zijn toegestaan en
   bekend? Zonder bevestiging geen vaste seincode aan bots of spelers toekennen.
7. **Deelprocedure:** gelden lokaal precies de genoemde deelrichting,
   eerste biedbeurt en twee rondes van vier kaarten?

Gebruik bij ontbrekende antwoorden geen regels uit klaverjassen, bridge of
een andere biedenvariant als stilzwijgende vervanging.
