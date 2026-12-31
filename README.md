# Strömlöst

Ett mysryligt spel i förstaperson, i webbläsaren. Snöstormen har tagit strömmen, något har vaknat i mörkret och det äter säkringar. Håll ut till klockan sex.

Det finns fyra svårighetsgrader: Lätt, Normal, Svår och Mardröm. Varelsen dyker upp i ett slumpat mörkt rum.

Under Grafik på startkortet går det att välja Enkel, Hög eller Max. Automatisk sänker effekterna om spelet börjar gå trögt.

- Tänd, släck och byt säkringar vid dosorna på väggarna.
- Dela husbatteriet mellan lamporna, värmepumpen och billaddaren.
- Lys på varelsen så flyr den.

Spelet fungerar med pekskärm eller med tangentbord och mus.

## Köra spelet

Lägg ut mappen på en webbserver, till exempel GitHub Pages: **Settings → Pages → Deploy from a branch → main → / (root)**.

## Riktiga lampor (valfritt)

Med en Homey Pro kan dina egna lampor följa spelet.

1. Skapa en API-nyckel i Homeys webbapp under **Inställningar → API-nycklar**. Den behöver kunna läsa och styra enheter. Vill du använda en discolampas egen blinkeffekt behöver den även kunna starta flödeskort.
2. Öppna **Homey-inställningar** i spelet, skriv Homeys lokala IP-adress och klistra in nyckeln.
3. Välj vilken lampa som hör till vilken plats i huset.

Telefonen eller datorn måste vara på samma nät som din Homey. Webbläsaren kan fråga om sidan får nå enheter på det lokala nätet.

### Högtalare

Sonos-högtalare som finns i Homey kan spela spelets ljud. Varelsen hörs i rummet där den är, och svagt om den är i rummet bredvid. Välj rum för varje högtalare under **Högtalare** och slå på **Ljud i högtalarna**.

Nyckeln måste få starta flöden, och spelet måste ligga på webben så att högtalarna kan hämta filerna i `ljud/`. Volymen kan aldrig bli högre än 30 %.

Adressen och nyckeln sparas bara i din webbläsare och skickas bara till din Homey. **Lägg aldrig in nyckeln i koden.** Knappen "Glöm min Homey" tar bort uppgifterna.

Blinkande ljus kan utlösa epileptiska anfall. Blixtrandet går att stänga av i menyn.

## Tredjepartskod

`three.min.js` är [three.js](https://threejs.org) r160, MIT-licens.
