# Närmast vinner

Partyspel för mobilen där närmast svar vinner. En person skapar spelet, de andra går med via QR-kod eller spelkod.

- 1–20 platser eller frågor per omgång, 10 sekunder var
- Efter omgången länkar varje plats och fråga till Wikipedia
- Värdens mobil minns vad som spelats och undviker att upprepa det
- Poäng för avstånd och snabbhet, gemensam resultatlista på alla mobiler
- Värdens mobil samlar in resultaten, så håll sidan öppen där

## Spelen

Värden väljer spel i lobbyn och kan byta mellan omgångarna utan att någon behöver gå med på nytt.

- **Karta:** pricka ut platser på en blindkarta (Östergötland, Stockholms län, Sverige, Europa eller världen)
- **Årtal:** när hände det?
- **Antal:** hur högt, långt eller många?
- **Festkväll:** blandade rundor av spelen ovan

## Festkväll

Värden väljer **Festkväll** i lobbyn och sätter ihop upp till åtta rundor: karta, årtal eller antal, 1–10 frågor per runda. Poängen följer med mellan rundorna, värden startar varje runda och kvällens sista fråga ger dubbla poäng.

## Visa på tv

1. Öppna spelet på en dator som är kopplad till tv:n.
2. Skriv in spelkoden och välj **Visa på tv**, sedan **Helskärm** nere till höger.

Tv:n spelar inte själv. Den visar QR-kod, fråga, nedräkning, allas svar vid facit, ställning och prispall. Tappar den kontakten fortsätter spelet på mobilerna.

## Ändra frågorna

Frågorna ligger i [`fragor/artal.csv`](fragor/artal.csv) och [`fragor/antal.csv`](fragor/antal.csv). En rad är en fråga:

```
fråga,svar,min,max,enhet,wikipedia
Hur hög är Mona Lisa?,77,30,250,cm,https://sv.wikipedia.org/wiki/Mona_Lisa
```

- `min` och `max` är reglagets ändar. Lägg inte svaret mitt emellan varje gång.
- Bara heltal. Rader där svaret ligger utanför min–max, eller som saknar Wikipedialänk, hoppas över.
- `artal.csv` har ingen kolumn för enhet.

## Ändra platserna

Platserna ligger i mappen [`platser`](platser), en fil per karta. En rad är en plats:

```
namn,latitud,longitud,område,wikipedia
Ulriksdals slott,59.3904,18.0165,Stockholms län,https://sv.wikipedia.org/wiki/Ulriksdals_slott
```

- Lägg till, ändra eller ta bort en rad direkt på GitHub. Ändringen syns i spelet efter någon minut (ladda om sidan).
- Koordinater skrivs med punkt som decimaltecken.
- Varje plats måste ha en artikel på Wikipedia, i första hand svenska, annars engelska. Rader utan sådan länk hoppas över.
- Sätt citattecken runt ett fält som innehåller kommatecken, t.ex. `"Washington, D.C."`.

Spelet läser filerna via webben, så det går inte att öppna `index.html` direkt från datorn.

## Tekniskt

Mobilerna kopplas ihop med [PeerJS](https://peerjs.com). Karta: [Natural Earth](https://www.naturalearthdata.com).
Städer: [GeoNames](https://www.geonames.org) (CC BY 4.0).
Östergötlandskartan: kust © [OpenStreetMap](https://www.openstreetmap.org/copyright)-bidragsgivare, sjöar och åar [GSHHG](https://www.soest.hawaii.edu/pwessel/gshhg/) och OpenStreetMap, tätorter från SCB, länsgräns [geoBoundaries](https://www.geoboundaries.org).

Stockholms län: stränder i innerstan och sevärdheternas lägen © OpenStreetMap-bidragsgivare (ODbL), skärgården från GSHHG.
