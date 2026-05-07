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

<html>
<body>
<!--StartFragment--><h2 data-pm-slice="1 4 []">Funksjonsoversikt</h2><p>Her er en oversikt over de interne komponentene som gjør jobben.</p>
Funksjon | Ansvarsområde | Beskrivelse
-- | -- | --
lagre_artikkel | Orkestrator (API) | Hovedfunksjonen som styrer hele sekvensen og håndterer feil.
_lag_slug | Tekstvask | Gjør om tittelen til en URL-sikker streng for filnavn.
_bygg_markdown | Formatering | Genererer YAML-frontmatter og setter inn innholdet i en MD-mal.
_behandle_bilder | Bildehåndtering | Skanner tekst etter bilde-URL-er og koordinerer nedlasting.
_last_ned_bilde | Nettverk | Utfører selve HTTP-hentingen og lagrer bildet binært på disk.
_finn_ext | Filtype-detektiv | Analyserer MIME-type og URL for å finne riktig endelse (jpg, png).
_skriv_til_db | Database | Utfører SQL INSERT og håndterer integritet via PRAGMA-innstillinger.

<!--EndFragment-->
</body>
</html>

<h2>Fil- og Datastruktur</h2><h3>Fysisk lagring i Vault</h3><p>Når lagringen er ferdig, vil filene ligge organisert slik i Obsidian-mappen din:</p><pre><code>vault_rot/
├── artikler/                  &lt;-- Hovedmappe for artikler
│   ├── [kilde_mappe]/         &lt;-- Valgfri undermappe per kilde
│   │   └── d4f6a8b2-slug.md
│   └── d4f6a8b2-slug.md
└── ressurser/
    └── bilder/                &lt;-- Sentralt bildearkiv for alle artikler
        ├── d4f6a8b2.jpg       &lt;-- Navngitt med UUID8 for unikhet
        └── c1a3e5g7.png
</code></pre><h3>Metadata i SQLite (tabell: elementer)</h3><p>Databasen lagrer følgende nøkkelinformasjon for hver artikkel:</p><ul><li><p><strong><code>guid</code></strong>: Fullstendig UUID4 for artikkelen.</p></li><li><p><strong><code>vault_sti</code></strong>: Den relative stien til fila slik at den kan åpnes fra databasen.</p></li><li><p><strong><code>bilder_json</code></strong>: En liste over alle bilder som ble lastet ned for denne spesifikke artikkelen.</p></li><li><p><strong><code>hentet</code></strong>: Tidsstempel for når artikkelen ble lagret lokalt.</p></li></ul><!--EndFragment-->
</body>
</html>