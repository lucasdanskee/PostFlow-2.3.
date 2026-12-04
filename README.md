# PostFlow 2.3 – Smart Automation

Selvstændig webapp til Danskebluser.dk. Ingen AI, eksterne biblioteker, tracking eller API-nøgler. Der genereres ét opslag ad gangen.

## Installation på iPhone

1. Pak projektets ZIP-fil ud. Upload **alle** filer i mappen til en ny, separat HTTPS-adresse (fx Cloudflare Pages eller GitHub Pages). Overskriv ikke den eksisterende PostFlow 2.2.
2. Åbn den nye adresse i Safari. Brug Del → Føj til hjemmeskærm, hvis du ønsker et appikon. Appen kan fungere offline efter første vellykkede indlæsning og cache-installation.
3. Tilføj intro- og produktbilleder under Billeder. Vælg evt. flere produkter og tildel kategorier samlet.
4. Under Opslag vælger du fast eller tilfældigt antal og kategori. Tryk Generér tilfældigt opslag. Skift om ønsket et billede eller beskrivelsen.
5. Tryk Del opslag til TikTok. Hvis browseren understøtter deling af billedfiler, åbnes systemets delingsmenu; vælg TikTok, hvis det tilbydes. Ellers downloades ZIP-filen med nummererede originalbilleder og en tekstfil. Pak den ud i Filer, og gem/vælg billederne i TikTok i nummerorden. Kontrollér rækkefølgen. Beskrivelsen kopieres, hvis browseren tillader det; ellers brug Kopiér tekst eller tekstfilen.
6. Markér først opslaget som udgivet, når du har publiceret det på TikTok.

## Funktioner

- To billedbiblioteker, flere kategorier per produkt, samlet import og kategorisering.
- 112 danske beskrivelser fra start, kategoribaseret udvælgelse, variation af hashtags, søgning og redigering/sletning.
- Billedrotation ud fra antal anvendelser og seneste anvendelse. Tidligere kombinationer fravælges, så vidt det er muligt at finde alternativer. Ved et begrænset bibliotek kan en kombination gentages, og appen viser en besked.
- Fast eller varieret antal produktbilleder. Ét intro først, unikke produktbilleder i tilfældig rækkefølge.
- Historik med genereret, delt/eksporteret og manuelt bekræftet udgivet.
- Deling via Web Share API, hvis tilgængelig; ZIP-eksport med uændrede originale filbytes som alternativ.
- Lokal IndexedDB-lagring og komplet JSON-backup med originale billeder, historik, beskrivelser og indstillinger. Gem backup uden for browseren. Rydning af browserdata eller skift af adresse kan fjerne/adskille lokalt gemte data.

## Version 2.2

Den oprindelige 2.2-kildekode og database var ikke tilgængelig. Denne version er derfor en separat implementering af de kendte 2.2-funktioner og de nye 2.3-krav, ikke en patch af den faktiske 2.2. Det originale visuelle design er ikke verificeret. Ingen eksisterende app er ændret eller sikkerhedskopieret af dette projekt. For at bevare 2.2 skal du beholde dens eksisterende adresse/repository og tage en separat sikkerhedskopi af kildekode og billeder. Den nye app læser ikke automatisk data fra 2.2. Importér de oprindelige billeder manuelt; 2.3-backupformatet er kun til 2.3.

## TikTok

Direkte udgivelse er ikke implementeret: TikToks officielle Content Sharing Guidelines udelukker Direct Post API for et privat værktøj til de konti, ejeren selv administrerer. Share Kit er en native mobil-SDK, ikke en direkte webintegration. Systemets delingsmenu kan ikke garantere, at TikTok accepterer flere billeder, bevarer rækkefølgen eller overfører beskrivelsen. Appen bruger derfor standardfildeling og ZIP som alternativ, ikke bots. En succesfuld deling er ikke bevis på udgivelse.

Officielle dokumenter:
- https://developers.tiktok.com/docs/en/content-sharing-guidelines
- https://developers.tiktok.com/docs/en/share-kit-ios-quickstart-v2
- https://developer.mozilla.org/en-US/docs/Web/API/Web_Share_API

## Teststatus

JavaScript-syntaks kontrolleret med Node. Brugerfladens centrale handlinger testet i Chromium med syntetiske billeder: billedimport, kategorisering, generering, udskiftning, beskrivelsesrotation, fast/tilfældigt antal, ZIP-integritet, udgivelsesmarkering, tekst-CRUD og backup/restore. Browsermiljøet tillod ikke navigation til lokale filer eller testserver, så den automatiske test indlæste HTML direkte i browseren med lagringsfunktionen mock'et. IndexedDB-persistens, offline-installation og fysisk iPhone/TikTok-deling er derfor ikke end-to-end-verificeret. Ingen publicering er foretaget.
