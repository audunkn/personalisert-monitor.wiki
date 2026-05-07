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

<html>
<body>
<!--StartFragment--><html><head></head><body><h2 data-path-to-node="9" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">2. Praktisk Funksjonsoversikt (Arkitektur)</h2><p data-path-to-node="10" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Dette viser hvordan den offentlige funksjonen <code data-path-to-node="10" data-index-in-node="46" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">lagre_artikkel</code> (API-et) orkestrerer en rekke spesialiserte, interne hjelpefunksjoner (merket med <code data-path-to-node="10" data-index-in-node="143" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">_</code>) for å utføre oppgaven.</p>
Funksjon | Ansvarsområde | Input-eksempel | Output-eksempel
-- | -- | -- | --
lagre_artikkel | Orkestrator (API). Koordinerer ID-generering, bildebehandling, filskriving og databaseskriving. Håndterer rollback ved feil. | url, tittel, innhold, db_sti, vault_rot | element_id (UUID4-streng)
_lag_slug | Tekstvask. Gjør en tittel URL-trygg for filnavn. Fjerner særnorske tegn (æøå) og spesialtegn. | "Slik lærer du Python 3!" | "slik-laerer-du-python-3"
_bygg_markdown | Formatering. Setter sammen YAML-frontmatter, tittel og innhold til et komplett Markdown-dokument. | element_id, url, tittel, behandlet_innhold | En lang streng klar for lagring som .md.
_behandle_bilder | Bilde-Orkestrator. Skanner innholdet (MD/HTML) etter bilde-URL-er, laster dem ned unikt, og erstatter URL-ene i teksten med lokale stier. | rått_innhold, vault_rot | (vasket_innhold, [bilde1.jpg, ...])
_last_ned_bilde | Nettverk & Lagring. Validerer URL, gjør HTTP GET, genererer unikt 8-tegns filnavn, og skriver binærdata til disk. | [https://eksempel.no/foto.png](https://eksempel.no/foto.png), målmappe | ../ressurser/bilder/a1b2c3d4.png (eller None)
_finn_ext | Bilde-detektiv. Bestemmer filendelse (.jpg, .png, etc.) ved å prioritere MIME-type fra serveren, med fallback til URL-suffix. | "image/jpeg", https://.../fil.JPG?w=10 | "jpg"
_skriv_til_db | Database. Oppretter kobling, aktiverer fremmednøkler (PRAGMA foreign_keys = ON), og utfører INSERT i elementer-tabellen.

</body></html><!--EndFragment-->
</body>
</html>