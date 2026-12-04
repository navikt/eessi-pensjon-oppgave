# eessi-pensjon-oppgave

Oppretter saksbehandlingsoppgaver i Nav Oppgave fra interne Kafka-meldinger.

## Komme i gang

Applikasjonen bruker Kotlin, Spring Boot og Spring Kafka. Bruk JDK-en angitt i
[.java-version](.java-version) og Gradle-wrapperen. Kjør kommandoene fra dette repoet.
Interne avhengigheter hentes fra Navs GitHub Packages-speil, se
[byggekonfigurasjonen](buildSrc/ep-module.gradle). Du må kunne nå pakkespeilet.

```bash
./gradlew build                 # bygg og tester
./gradlew test jacocoTestReport # tester og dekningsrapport
```

## Dataflyt og integrasjoner

[OppgaveListener](src/main/kotlin/no/nav/eessi/pensjon/listeners/OppgaveListener.kt)
konsumerer `KAFKA_OPPGAVE_TOPIC`, lager oppgavebeskrivelsen og sender oppgaven til
Oppgave-API-et via [OppgaveService](src/main/kotlin/no/nav/eessi/pensjon/services/OppgaveService.kt).
Tjenesten bruker også SAF og GCS. Applikasjonen har ikke et REST-API for å opprette oppgaver.

## Lokal kjøring og konfigurasjon

Det følger ikke med en ferdig lokalprofil. Nais bruker `test` i dev og `prod` i produksjon.
`test` er ikke en isolert testmodus: oppstart kan konsumere meldinger og opprette oppgaver.
Avtal testressurser og consumer-grupper før lokal kjøring.

```bash
./gradlew bootRun --args='--spring.profiles.active=test'
```

Utvalgte påkrevde variabler:

| Variabel | Bruk |
|----------|------|
| `KAFKA_OPPGAVE_TOPIC` | Topic for nye oppgaver |
| `OPPGAVE_OPPGAVER_URL` | Oppgave-API-et |
| `SAF_GRAPHQL_URL` | Oppslag i journalmetadata |
| `GCP_BUCKET_NAME` | Lagring knyttet til oppgavebehandlingen |

I tillegg kreves Kafka-/Entra ID-konfigurasjon, tilgang til GCS og øvrige
egenskaper i [application.yml](src/main/resources/application.yml),
[Spring-konfigurasjonen](src/main/kotlin/no/nav/eessi/pensjon/config)
og [dev-manifestet](nais/dev-gcp.yml). Ikke legg credentials i repoet.

## Deploy og drift

Push til `master` kjører [bygg og dev-deploy](.github/workflows/bygg_mainline_og_deploy.yml)
og sender deretter en `deploy-prod`-hendelse til [prod-workflowen](.github/workflows/deploy_prod.yml).
Nais-manifester og topicdefinisjoner ligger i [nais/](nais).

Nais bruker `/internal/isalive` og `/internal/isready` som helsesjekker og
`/actuator/prometheus` for metrikker. Helsesjekkene svarer statisk og bekrefter ikke at
Kafka, Oppgave eller GCS virker. Manifestene konfigurerer logger til Loki og Elastic.

## Vedlikehold og kontakt

Se [oppgradering av avhengigheter](https://github.com/navikt/eessi-pensjon/blob/master/docs/dev/oppgradere_avhengigheter.md)
og [SonarQube/JaCoCo](https://github.com/navikt/eessi-pensjon/blob/master/docs/dev/sonarqube.md).
Teamet er `eessipensjon`. Meld spørsmål og feil som issues i repoet.

## Lisens

[MIT](LICENSE).
