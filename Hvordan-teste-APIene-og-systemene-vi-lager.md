# Authentication

## Begreper
- **Partyid**: Intern ID hos Altinn (Altinn2-begrep). Eksempel: `51686389`.

## Testdata

### Ressursregisteret
For å opprette ressurser i ressursregisteret, gå til [Altinn Studio Dev](https://dev.altinn.studio/). Bruk din egen GitHub-konto som er knyttet til Altinn. Dette er nødvendig for å kunne opprette et system i Systemregisteret.

## Systembruker
For mer informasjon, se API-dokumentasjonen: [System Authentication for API Providers](https://docs.altinn.studio/nb/authentication/guides/systemauthentication-for-apiproviders/).

### Sende forespørsel for å opprette Systembruker
Dette kan gjøres via:
- [E2E-test](https://github.com/Altinn/altinn-authentication/tree/main/test/Altinn.Platform.Authentication.SystemIntegrationTests)
- **Bruno** (kommer snart på repo)

### Sluttbrukerstyrt opprettelse av Systembruker

#### GUI
Opprett ny systemtilgang via GUI: 
- [Lag ny systemtilgang i AT 22](https://authn.ui.at22.altinn.cloud/authfront/ui/auth/overview)
- [Lag ny systemtilgang i TT02](https://authn.ui.tt02.altinn.no/authfront/ui/auth/overview)

Opprett Systemtilgang for sluttbruker
- [Via egen test-gui "SmartCloud" i tt02](https://smartcloudaltinn.azurewebsites.net)

### Leverandørstyrt opprettelse av Systembruker
- Dokumentasjon og veiledning kommer senere.