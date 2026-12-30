# Middagsplan og handleliste

Ukeplan for middager og handleliste, i nettleseren: https://sabajan-ki.github.io/middag/

- **Uke:** foreslår en uke etter fast rytme (fisk mandag og torsdag, vegetar onsdag, kos på fredag, maks 30 minutter på hverdager). Rytmen kan endres. Samme rett foreslås vanligvis ikke igjen innen tre uker, og ferskvarer gjenbrukes der det går.
- **Handleliste:** samler ingrediensene, slår sammen like varer og sorterer etter butikkavdeling, for ukeshandel eller månedshandel.
- **Middager:** en startbank med vanlige norske hverdagsretter. Du kan legge til egne, merke favoritter og velge bort retter.
- **Oppsett:** porsjoner, ukerytme, rekkefølge i butikken og ingredienser som skal byttes ut.

Planen lagres i nettleseren på enheten din. Du trenger ingen konto. Med «Lagre kopi» og «Hent kopi» kan du ta vare på planen som fil eller flytte den til en annen enhet.

## Dele planen med flere

Dette er valgfritt. Planen lagres da i et Google-regneark du selv eier.

1. Gå til script.google.com og velg **Nytt prosjekt**.
2. Slett innholdet i `Kode.gs`, lim inn [apps-script/Kode.gs](apps-script/Kode.gs) og lagre.
3. Velg funksjonen **oppsett** øverst og trykk **Kjør**. Godkjenn tilgangen. Loggen viser regnearket og nøkkelen.
4. Trykk **Implementer** og **Ny implementering**, og velg typen **Nettapp**. Kjør som: **Meg**. Hvem har tilgang: **Alle**. Kopier adressen, som slutter på `/exec`.
5. Åpne middagsplanen, gå til **Oppsett** og **Del planen med flere**, lim inn adressen og nøkkelen, og trykk **Koble til**.
6. Trykk **Kopier delingslenke** og send den til dem som skal bruke planen.

Lenken inneholder nøkkelen. Den som har lenken, kan se og endre planen.
