---
applyTo: "**"
---

# Sandbox i Team Pia

Gjelder når `$__CPLT_WRAPPED` er satt.

- Bruk repoets eksisterende, versjonslåste verktøy og avhengigheter til validering.
- Legg til `-Pkotlin.internal.collectFUSMetrics=false` på Gradle-kommandoer som bruker Kotlin-pluginen, også avhengighetsrapporter. Flagget slår av valgfri bruksstatistikk som ellers prøver å skrive til `~/.gradle/kotlin-profile/`. Bruk det kun på kommandolinjen, ikke i repoenes `gradle.properties` eller CI. Kontroller at flagget fortsatt støttes ved Kotlin-oppgraderinger.
- Ikke ta i bruk en annen runtime eller foreslå utvidede sandboxtillatelser bare for en hjelpekontroll.
- Hvis ingen egnet validator er tilgjengelig med dagens tillatelser, oppgi hva som ikke er kontrollert, og spør hvordan vi skal gå videre. Ikke installer verktøy eller endre tillatelser uten godkjenning.
- Ved sandboxavslag: stopp og forklar avslaget. Ikke omgå sperren med et annet verktøy.
