---
applyTo: "**"
---

# Sandbox i Team Pia

Gjelder når `$__CPLT_WRAPPED` er satt.

- Når du oppretter en lokal arbeidsbranch i en eksisterende checkout fra en remote-branch, bruk `git switch --no-track -c <ny-branch> origin/main`. Bytt ut `origin/main` hvis repoet har en annen standardbranch. Da prøver ikke Git å lagre upstream i den beskyttede `.git/config`.
- Uten upstream må du oppgi hvilken branch du vil hente inn. Bruk for eksempel `git fetch origin && git merge origin/main` fra arbeidsbranchen. Ved første push kan utvikleren sette remote-branchen som upstream med `git push -u origin <ny-branch>` i en vanlig terminal.
- Bruk repoets eksisterende, versjonslåste verktøy og avhengigheter til validering.
- Legg til `-Pkotlin.internal.collectFUSMetrics=false` på Gradle-kommandoer som bruker Kotlin-pluginen, også avhengighetsrapporter. Flagget slår av valgfri bruksstatistikk som ellers prøver å skrive til `~/.gradle/kotlin-profile/`. Bruk det kun på kommandolinjen, ikke i repoenes `gradle.properties` eller CI. Kontroller at flagget fortsatt støttes ved Kotlin-oppgraderinger.
- Ikke ta i bruk en annen runtime eller foreslå utvidede sandboxtillatelser bare for en hjelpekontroll.
- Hvis ingen egnet validator er tilgjengelig med dagens tillatelser, oppgi hva som ikke er kontrollert, og spør hvordan vi skal gå videre. Ikke installer verktøy eller endre tillatelser uten godkjenning.
- Ved sandboxavslag: stopp og forklar avslaget. Ikke omgå sperren med et annet verktøy.
