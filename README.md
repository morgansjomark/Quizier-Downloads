# Quizier på ny Windows-PC med quizier.app

[Last ned Quizier for Windows x64](https://github.com/morgansjomark/Quizier-Downloads/releases/latest/download/Quizier-Windows-x64.zip) · [Alle utgivelser og kontrollsummer](https://github.com/morgansjomark/Quizier-Downloads/releases)

PC-en kjører spillet og viser TV-bildet. Mobilene kobler seg til via [quizier.app](https://quizier.app/play). Både PC-en og mobilene trenger internett, men de kan være på forskjellige nettverk. Spillerne trenger ingen GitHub-konto.

## 1. Pakk ut spillet på PC-en

1. Høyreklikk ZIP-filen i Filutforsker og velg **Pakk ut alle**. Velg en ny mappe, for eksempel under Dokumenter.
2. Åpne mappen **Quizier**. Sjekk at `Quizier.exe` og `Quizier-Online.cmd` ligger ved siden av hverandre. La resten av filene ligge der de er.
3. Dobbeltklikk **Quizier-Online.cmd**. På en ny PC uten relénøkkel oppretter startfilen en mappe og viser meldingen «Denne PC-en mangler tilgang til quizier.app». Det er normalt første gang. Trykk en tast for å lukke vinduet.

## 2. Flytt relénøkkelen én gang

**Relénøkkelen gir en spillmaskin lov til å opprette rom på quizier.app.** Bare maskiner du stoler på skal ha den. Den følger ikke med nedlastingen. Spillerne trenger bare QR-koden eller den firesifrede romkoden.

1. Finn filen `.env.quizier-relay` på maskinen som allerede har tilgang. På Mac ligger den i Quizier-prosjektmappen. I Finder viser du skjulte filer med **⌘ + Shift + punktum**.
2. Kopier selve filen til PC-en via en privat overføring, for eksempel en USB-minnepinne du har kontroll over. Behold originalen på Mac-en. Unngå å lime inn innholdet i en melding, og hold filen utenfor spillmappen.
3. Åpne Filutforsker på PC-en. Lim inn denne stien i adressefeltet og trykk **Enter**.

   ```text
   %LOCALAPPDATA%\Stuekveld
   ```

4. Lim inn filen der. Hvis mappen mangler, åpne `%LOCALAPPDATA%` og lag mappen `Stuekveld`. Kontroller at den fullstendige filstien er

   ```text
   %LOCALAPPDATA%\Stuekveld\.env.quizier-relay
   ```

   Behold punktumet først i filnavnet. Filen skal ikke ende på `.txt`. Fjern den midlertidige kopien fra minnepinnen når du er ferdig.

## 3. Åpne rommet og bli vert

1. Dobbeltklikk **Quizier-Online.cmd** igjen. Du skal se **Bli vert** og en QR-kode merket **Kun for deg**.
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
| «Denne PC-en mangler tilgang» | Kontroller filnavnet og mappen i trinn 2. Bruk samme Windows-konto som du kopierte filen til. |
| «Ugyldig nøkkel for quizier.app» | Kopier originalfilen på nytt. En eventuell miljøvariabel `QUIZIER_RELAY_KEY` har prioritet over filen. |
| «Samme Wi-Fi» på TV-en | Du har startet et lokalt rom. Lukk spillet og start **Quizier-Online.cmd**. |
| «Kobler til quizier.app …» blir stående | Åpne [driftssjekken](https://quizier.app/health) på PC-en. Svaret skal være `ok`. Sjekk nettilgangen og at du bruker gjeldende nøkkel. |
| En spiller får vertstilgang | Lukk rommet, åpne et nytt og la verten skanne den første QR-koden alene. |
| «Avslutt spillet» mangler | Oppdater PC-spillet, last mobilsiden på nytt og sjekk at du er vert i et pågående ordinært spill. |

Vil dere spille på samme lokalnett uten relénøkkel, kan dere bruke **Quizkveld med vert.cmd**. **Test Pass the Bomb.cmd** starter en kort lokal test med fem roboter.
