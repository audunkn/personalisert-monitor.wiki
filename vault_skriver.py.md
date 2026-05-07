Atomisk Artikkel-lagring

Denne modulen er ansvarlig for å ta imot rå artikkel-data fra ulike kilder (RSS, manuell klipping, etc.) og lagre dem konsistent, robust og "atomisk" til både Obsidian-vaulten (som filer) og SQLite-databasen (som metadata).

1. Konseptuell Prosessflyt (Atomisk Skrivesekvens)
Dette diagrammet viser de fem logiske stegene i en vellykket lagring, og hvordan systemet ruller tilbake (sletter filen) hvis den siste SQL-skrivingen feiler.

```mermaid
graph TD
    Start([Rådata inn]) --> S1[1. Generer unik ID & Filnavn];
    S1 --> S2;
    
    subgraph "Ekstern Interaksjon"
    S2[2. Finn, last ned og vask bilder];
    end
    
    S2 --> S3;
    
    subgraph "Obsidian Vault"
    S3[3. Skriv .md-fil til disk];
    end
    
    S3 --> S4;
    
    subgraph "SQLite Database"
    S4[4. Skriv metadata til 'elementer'-tabell];
    end
    
    S4 -- "OK" --> Slutt([Fullført vellykket]);
    S4 -- "FEIL (sqlite3.Error)" --> S5[5. Rollback: Slett .md-fil];
    S5 --> SluttFeil([Krasj med feilmelding]);

    style Start fill:#f9f,stroke:#333,stroke-width:2px;
    style Slutt fill:#ccf,stroke:#333,stroke-width:2px;
    style SluttFeil fill:#ffcccc,stroke:#f00,stroke-width:2px;
    style S5 fill:#ffcccc,stroke:#f00,stroke-width:1px,stroke-dasharray: 5 5;
```

2. Praktisk Funksjonsoversikt (Arkitektur)

Dette viser hvordan den offentlige funksjonen lagre_artikkel (API-et) orkestrerer en rekke spesialiserte, interne hjelpefunksjoner (merket med _) for å utføre oppgaven.