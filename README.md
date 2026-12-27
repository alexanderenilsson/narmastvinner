# Närmast vinner

Pricka ut städer på en blindkarta. En person skapar spelet, de andra går med via QR-kod eller spelkod.

- Östergötland, Stockholms län, Sverige, Europa eller världen, 1–20 platser, 10 sekunder per plats
- Efter omgången länkar varje plats till Wikipedia
- Värdens mobil minns spelade städer och undviker att upprepa dem
- Poäng för avstånd och snabbhet, gemensam resultatlista på alla mobiler
- Värdens mobil samlar in resultaten, så håll sidan öppen där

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
