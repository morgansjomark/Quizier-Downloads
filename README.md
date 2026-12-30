# Quizier på ny Windows-PC med quizier.app

[Last ned Quizier for Windows x64](https://github.com/morgansjomark/Quizier-Downloads/releases/latest/download/Quizier-Windows-x64.zip) · [Alle utgivelser og kontrollsummer](https://github.com/morgansjomark/Quizier-Downloads/releases)

PC-en kjører spillet og viser TV-bildet. Mobilene kobler seg til via [quizier.app](https://quizier.app/play). Både PC-en og mobilene trenger internett, men de kan være på forskjellige nettverk. Spillerne trenger ingen GitHub-konto.

## 1. Last ned spillet og veiviseren

1. [Last ned spillet](https://github.com/morgansjomark/Quizier-Downloads/releases/latest/download/Quizier-Windows-x64.zip) hvis du ikke har det fra før. Velg **Pakk ut alle** i Filutforsker. Finn mappen med `Quizier.exe` og `Quizier-Online.cmd`.
2. [Last ned Quizier-Oppsett.exe](https://github.com/morgansjomark/Quizier-Downloads/releases/download/windows-0dbfe9e/Quizier-Oppsett.exe) på PC-en. Veiviseren kan kjøres direkte fra Nedlastinger. Du trenger ikke å laste ned spillet på nytt.

## 2. Sett opp relénøkkelen én gang

Relénøkkelen gir PC-en lov til å opprette rom på quizier.app. Bare spillverten trenger den. Den følger ikke med nedlastingen. Bruk en PC og en Windows-konto du stoler på.

1. Finn filen `.env.quizier-relay` på maskinen som allerede har tilgang. På Mac ligger den i Quizier-prosjektmappen. I Finder viser du skjulte filer med **⌘ + Shift + punktum**.
2. Kopier filen til en privat USB-minnepinne og koble den til PC-en. Behold originalen på Mac-en.
3. Åpne **Quizier-Oppsett.exe**. Trykk **Velg nøkkelfil …** og velg filen på minnepinnen. Har du allerede nøkkelen i en passordbehandler, kan du i stedet lime den inn i det skjulte feltet.
4. Trykk **Test og lagre**. Veiviseren tester tilgangen mot quizier.app. Den lagrer nøkkelen lokalt først når testen lykkes. Hvis du allerede har en nøkkelfil, må du bekrefte før den erstattes.
5. Velg **Ferdig**. Fjern den midlertidige nøkkelfilen fra minnepinnen når du er ferdig med den.

Nøkkelen ligger som en tekstfil i Windows-profilen din. Hold den privat. Du trenger ikke å legge den i spillmappen eller sende den til spillerne.

<details>
<summary>Manuelt oppsett og eksisterende miljøvariabel</summary>

Hvis du vil gjøre oppsettet manuelt, åpner du `%LOCALAPPDATA%` i Filutforsker og lager mappen `Stuekveld` hvis den mangler. Kopier filen dit med nøyaktig dette navnet, uten `.txt` på slutten.

```text
%LOCALAPPDATA%\Stuekveld\.env.quizier-relay
```

Hvis miljøvariabelen `QUIZIER_RELAY_KEY` er satt, bruker spillet den først. Veiviseren kan da teste tilgangen uten å opprette en ny fil. Rett eller fjern variabelen hvis den har en gammel verdi.

</details>

## 3. Åpne rommet og bli vert

1. Dobbeltklikk **Quizier-Online.cmd** i spillmappen. Du skal se **Bli vert** og en QR-kode merket **Kun for deg**.
2. Skann den første QR-koden med vertens telefon. Skriv inn navnet ditt og velg **Åpne spillerrommet** hvis du ikke blir med automatisk. Denne koden gir vertstilgang og kan brukes én gang.
3. Når TV-en viser **quizier.app** og en firesifret romkode, kan de andre skanne den nye QR-koden. De kan også gå til [quizier.app](https://quizier.app/play) og skrive inn romkoden.
4. Velg **Quizkveld**, **Enkeltspill** eller **Eget spill** på vertstelefonen. Start spillet når alle har tatt plass.

La gjerne én spiller bruke mobildata. Hvis vedkommende kan bli med og vises på TV-en, fungerer tilkoblingen via quizier.app.

## 4. Avslutt eller start på nytt

Åpne **Vert** på telefonen og velg **Avslutt spillet**. Velg **Ja, avslutt** for å nullstille poengene og sende alle tilbake til samme spillerrom. Ingen trenger å skanne på nytt. **Avbryt** lar spillet fortsette som før.

Neste gang holder det å starte **Quizier-Online.cmd**. Ved oppdatering pakker du ut spillet i en ny mappe. Nøkkelen blir liggende i Windows-profilen din.

## Hvis det stopper

| Det du ser | Hva du kan gjøre |
| --- | --- |
| «Denne PC-en mangler tilgang» | Kjør veiviseren fra samme Windows-konto som du spiller med. |
| «Ugyldig nøkkel for quizier.app» | Velg originalfilen i veiviseren på nytt. En eventuell miljøvariabel `QUIZIER_RELAY_KEY` har prioritet over filen. |
| Veiviseren får ikke bekreftet tilgangen | Sjekk internett og at du har valgt riktig fil. Den tidligere nøkkelfilen beholdes ved feil. |
| «Samme Wi-Fi» på TV-en | Du har startet et lokalt rom. Lukk spillet og start **Quizier-Online.cmd**. |
| «Kobler til quizier.app …» blir stående | Åpne [driftssjekken](https://quizier.app/health) på PC-en. Svaret skal være `ok`. Sjekk nettilgangen og at du bruker gjeldende nøkkel. |
| En spiller får vertstilgang | Lukk rommet, åpne et nytt og la verten skanne den første QR-koden alene. |
| «Avslutt spillet» mangler | Oppdater PC-spillet, last mobilsiden på nytt og sjekk at du er vert i et pågående ordinært spill. |

Vil dere spille på samme lokalnett uten relénøkkel, kan dere bruke **Quizkveld med vert.cmd**. **Test Pass the Bomb.cmd** starter en kort lokal test med fem roboter.
