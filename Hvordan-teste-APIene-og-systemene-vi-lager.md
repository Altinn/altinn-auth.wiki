# Authentication
Denne veiledningen gir en oversikt over viktige begreper, oppsett av testdata og metoder for å opprette en Systembruker i Altinn i testsamenheng. 

- [1. Begreper](#1-begreper)
- [2. Testdata Setup](#2-testdata-setup)
  - [2.1 Ressursregisteret](#21-ressursregisteret)
  - [2.2 Tilgangsstyring og Tokens](#22-tilgangsstyring-og-tokens)
    - [1. Maskinporten-token](#1-maskinporten-token)
    - [2. Sluttbruker-token / Altinn-token](#2-sluttbruker-token--altinn-token)
- [3. Opprettelse av Systembruker](#3-opprettelse-av-systembruker)
  - [3.1 API-dokumentasjon](#31-api-dokumentasjon)
  - [3.2 Metoder for opprettelse](#32-metoder-for-opprettelse)
- [4. Sluttbrukerstyrt Opprettelse av Systembruker](#4-sluttbrukerstyrt-opprettelse-av-systembruker)
  - [4.1 GUI](#41-gui)
  - [4.2 SmartCloud Test-GUI](#42-smartcloud-test-gui)
- [5. Leverandørstyrt Opprettelse av Systembruker](#5-leverandørstyrt-opprettelse-av-systembruker)
- [6. Testscenarier](#6-Testscenarier)
- [7. Verifikasjon mot Authorization](#7-ytterligere-verifikasjon-mot-Authorization)

<img src="https://docs.altinn.studio/nb/authentication/guides/systemauthentication-for-systemproviders/delegering2.png" alt="Opprett systembruker på system" width="30%"> 

## 1. Begreper
- **Partyid**: En intern ID brukt i Altinn (knyttet til Altinn2). Eksempel: `51686389`.

## 2. Testdata Setup

### 2.1 Ressursregisteret
For å opprette ressurser i ressursregisteret, gå til [Altinn Studio Dev](https://dev.altinn.studio/). Bruk din GitHub-konto knyttet til Altinn. Dette er nødvendig for å kunne opprette et system i **Systemregisteret**.
For å endre på ressurser gå til [Resource Admin](https://dev.altinn.studio/resourceadm/ttd/ttd-resources)

### 2.2 Tilgangsstyring og Tokens

#### 1. Maskinporten-token
For leverandørstyrte endepunkter har vi opprettet en egen Maskinporten-klient du kan benytte: [Maskinporten-klient](https://sjolvbetjening.test.samarbeid.digdir.no/integrations/89708189-bb7f-475b-b0ac-0219f3271318).

**Egenskaper for Maskinporten-klienten:**
- **Navn**: `SystembrukerForSpesifikkOrgVegard`
- **Leverandørs orgnummer**: `312605031`

Denne Maskinporten-klienten benyttes i våre [E2E-tester](https://github.com/Altinn/altinn-authentication/tree/main/test/Altinn.Platform.Authentication.SystemIntegrationTests).

#### 2. Sluttbruker-token / Altinn-token

Dersom du trenger å gjøre forespørsler mot API på vegne av en sluttbruker, eller ønsker å slippe å bruke Maskinporten-token, kan du benytte [Altinn-testtools-token-generator (passordbeskyttet)](https://altinn-testtools-token-generator.azurewebsites.net/api/GetEnterpriseToken?env=at22&scopes=altinn:authentication/systemuser.request.write&org=digdir&orgNo=991825827&ttl=60000).

**URLer**

1. **Sluttbruker-token** (for personlig autentisering på vegne av spesifikk bruker):  
   [GetPersonalToken?env=at24&scopes=altinn:instances:read&pid=21883047939&userid=20012755&partyid=50651214&authLvl=3&ttl=3000](https://altinn-testtools-token-generator.azurewebsites.net/api/GetPersonalToken?env=at24&scopes=altinn:instances:read&pid=21883047939&userid=20012755&partyid=50651214&authLvl=3&ttl=3000)

**Merk**: Endepunktet bruker `GetPersonalToken`, og parametrene inkluderer `pid`, `userid`, og `authLvl` for autentisering av sluttbruker.

2. **Enterprise-token** (for systemautentisering på vegne av organisasjon):  
   [GetEnterpriseToken?env=at22&scopes=altinn:authentication/systemuser.request.write&org=digdir&orgNo=991825827&ttl=60000](https://altinn-testtools-token-generator.azurewebsites.net/api/GetEnterpriseToken?env=at22&scopes=altinn:authentication/systemuser.request.write&org=digdir&orgNo=991825827&ttl=60000)

**Merk**: Endepunktet bruker `GetEnterpriseToken`, og parametrene inkluderer `org` og `orgNo` for identifisering av organisasjon.

**Viktig**: For å få tilgang til token-generatoren, trenger du brukernavn og passord. Kontakt en person i Authentication- eller Authorization-teamet for tilgang.

## 3. Opprettelse av Systembruker

### 3.1 API-dokumentasjon
For mer informasjon om autentisering, se API-dokumentasjonen: [System Authentication for API Providers](https://docs.altinn.studio/nb/authentication/guides/systemauthentication-for-apiproviders/).

### 3.2 Metoder for opprettelse
Du kan opprette en systembruker ved å bruke en av følgende metoder:

- **E2E-test**: Bruk vår integrasjonstest: [System Integration Tests](https://github.com/Altinn/altinn-authentication/tree/main/test/Altinn.Platform.Authentication.SystemIntegrationTests).
- **Bruno**: Et verktøy som snart blir tilgjengelig i repoet.

## 4. Sluttbrukerstyrt Opprettelse av Systembruker

### 4.1 GUI
Opprett systemtilgang ved å bruke GUI:
- [Lag ny systemtilgang i AT22](https://authn.ui.at22.altinn.cloud/authfront/ui/auth/overview)
- [Lag ny systemtilgang i TT02](https://authn.ui.tt02.altinn.no/authfront/ui/auth/overview)

***

### 4.2 SmartCloud Test-GUI
Opprett systemtilgang for sluttbruker via SmartCloud:
- [SmartCloud GUI i TT02](https://smartcloudaltinn.azurewebsites.net)

## 5. Leverandørstyrt Opprettelse av Systembruker
- Dokumentasjon og veiledning for leverandørstyrt opprettelse kommer snart.

### 6. Testscenarier
#### 6.1 Systembruker
- Sluttbrukerstyrt opprettelse av systembruker
- Leverandørstyrt opprettelse av systembruker
- Hent systembruker for vendor
- https://platform.at22.altinn.cloud/authentication/api/v1/systemuser/byExternalId?systemUserOwnerOrgNo=314168267&systemProviderOrgNo=314330897&clientId=ab885416-d64d-4606-94aa-18878d7c4ec1 - brukt av Maskinporten for å validere systembruker
- Testing av feilscenarier: https://github.com/Altinn/altinn-authentication-frontend/issues/441
- Systembrukerforespørsel skal expire etter 10 dager (må i databasen for å manipulere utløpsdato manuelt for å unngå ventetid, så har ingen e2e-test her)
- Systsembruker opprettet med orgnummer som externalRef og en annen bruker som oppretter egen unik externalRef, se hva man får treff på når man forsøker å hente Systembruker uten å angi externalRef til Maskinporten

##### 6.2 Systembruker med Apps.
- Per nå (leveranse 3) henter vi alle rettigheter for en app som er definert i altinnstudio hos Access Management, og sender alt vi får i responsen til delegerings-APIet. Et testscenario her kan være å sette sammen ulike konfigurasjoner for en App og se at du får opprettet Systembruker med appen. En videre sjekk bør handle om bruksmønsteret til appen med systembrukertoken (kost/nytte-vurdering).

### 7. Ytterligere verifikasjon mot Authorization
Systembruker lar deg ikke per nå slå opp hvilke rettigheter du har på en enkel måte, men man kan sjekke dette direkte i databasen til Authorization:
- `SELECT resourceregistrydelegationchangeid, delegationchangetype, resourceid_fk, offeredbypartyid, coveredbypartyid, coveredbyuserid, performedbyuserid, performedbypartyid, blobstoragepolicypath, blobstorageversionid, created, fromuuid, fromtype, touuid, totype, performedbyuuid, performedbytype
	FROM delegation.resourceregistrydelegationchanges
	WHERE touuid = 'a6355a68-86b8-4344-8a81-REDACTED' --Din SystemUserUuid her
	ORDER BY resourceregistrydelegationchangeid ASC;`