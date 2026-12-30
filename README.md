# NorthLine

Et lite supportsystem i Java, laget som gruppeoppgave i Objektorientert programmering 2 ved USN våren 2026.

En registrator melder inn saker. Supportagenter henter dem én og én og markerer dem som fullført. Alt går gjennom en server over TCP, og flere klienter kan være koblet til samtidig.

## Slik henger det sammen

- Klient og server sender Java-objekter til hverandre (`RequestMessage` og `ResponseMessage`).
- Serveren starter en egen tråd for hver tilkobling.
- `TicketStore` er synkronisert, så to agenter ikke kan få samme sak.
- `Ticket` passer selv på hvilke statuser som er lov: `PENDING` → `ASSIGNED` → `COMPLETED`, eller `PENDING` → `CANCELLED`.
- Hendelser logges til `logs/server.log`.

Sakene ligger bare i minnet og forsvinner når serveren stopper.

## Kjøre det

Krever Java 14 eller nyere. Kommandoene er for macOS, Linux eller Git Bash.

```bash
javac -d out $(find src -name "*.java")
```

Start hver av disse i sitt eget terminalvindu, med serveren først:

```bash
java -cp out server.Server
java -cp out client.RegisterClient reg-1
java -cp out client.AgentClient agent-1
```

Serveren bruker port 5000 og skriver ingenting når den starter.

## Hvem gjorde hva

Jeg (Ahmed) laget meldingsklassene i `protocol/`, inkludert `Ticket` og statusreglene, og `Server`. Resten av serveren, loggingen og klientene er laget sammen med de andre på gruppa. Navnene står øverst i hver fil.
