Atomisk Artikkel-lagring

<html>
<body>
<!--StartFragment--><p data-pm-slice="1 3 []">Denne modulen sørger for atomisk lagring av artikler til en Obsidian-vault og en SQLite-database. Formålet er å sikre at dataene er konsistente på tvers av både filsystemet og databasen.</p><h2>Prosessflyt (Atomisk Skrivesekvens)</h2><p>Dette diagrammet viser hvordan en artikkel blir behandlet fra den kommer inn som rådata til den er trygt lagret.</p><pre><code>graph TD
    Start([Rådata inn]) --&gt; S1[1. Generer unik ID &amp; Filnavn]
    S1 --&gt; S2
    
    subgraph "Ekstern Interaksjon"
    S2[2. Finn, last ned og vask bilder]
    end
    
    S2 --&gt; S3
    
    subgraph "Obsidian Vault"
    S3[3. Skriv .md-fil til disk]
    end
    
    S3 --&gt; S4
    
    subgraph "SQLite Database"
    S4[4. Skriv metadata til elementer-tabell]
    end
    
    S4 -- "Suksess" --&gt; Slutt([Fullført vellykket])
    S4 -- "Feil i DB" --&gt; S5[5. Rollback: Slett .md-fil]
    S5 --&gt; SluttFeil([Krasj med feilmelding])

    style Start fill:#f9f,stroke:#333,stroke-width:2px
    style Slutt fill:#ccf,stroke:#333,stroke-width:2px
    style SluttFeil fill:#ffcccc,stroke:#f00,stroke-width:2px
    style S5 fill:#ffcccc,stroke:#f00,stroke-width:1px,stroke-dasharray: 5 5
</code></pre><h2>Funksjonsoversikt</h2><p>Her er en oversikt over de interne komponentene som gjør jobben.</p>
Funksjon | Ansvarsområde | Beskrivelse
-- | -- | --
lagre_artikkel | Orkestrator (API) | Hovedfunksjonen som styrer hele sekvensen og håndterer feil.
_lag_slug | Tekstvask | Gjør om tittelen til en URL-sikker streng for filnavn.
_bygg_markdown | Formatering | Genererer YAML-frontmatter og setter inn innholdet i en MD-mal.
_behandle_bilder | Bildehåndtering | Skanner tekst etter bilde-URL-er og koordinerer nedlasting.
_last_ned_bilde | Nettverk | Utfører selve HTTP-hentingen og lagrer bildet binært på disk.
_finn_ext | Filtype-detektiv | Analyserer MIME-type og URL for å finne riktig endelse.
_skriv_til_db | Database | Utfører SQL INSERT og aktiverer Foreign Keys via PRAGMA.

<h2>Fil- og Datastruktur</h2><h3>Fysisk lagring i Vault</h3><p>Når lagringen er ferdig, vil filene ligge organisert slik:</p><pre><code>vault_rot/
├── artikler/                  &lt;-- Hovedmappe for artikler
│   ├── [kilde_mappe]/         &lt;-- Valgfri undermappe per kilde
│   │   └── d4f6a8b2-slug.md
│   └── d4f6a8b2-slug.md
└── ressurser/
    └── bilder/                &lt;-- Sentralt bildearkiv for alle artikler
        ├── d4f6a8b2.jpg       &lt;-- Navngitt med UUID8 for unikhet
        └── c1a3e5g7.png
</code></pre><h3>Metadata i SQLite (tabell: elementer)</h3><p>Databasen lagrer følgende nøkkelinformasjon for hver artikkel:</p><ul><li><p><strong>guid</strong>: Fullstendig UUID4 for artikkelen (brukes som unik nøkkel).</p></li><li><p><strong>vault_sti</strong>: Den relative stien til fila slik at den kan åpnes fra databasen.</p></li><li><p><strong>bilder_json</strong>: En JSON-liste over alle bilder som ble lastet ned.</p></li><li><p><strong>hentet</strong>: Tidsstempel (ISO) for når artikkelen ble lagret lokalt.</p></li></ul><!--EndFragment-->
</body>
</html>