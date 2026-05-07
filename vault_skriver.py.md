# Dokumentasjon: `vault_skriver.py`

Denne modulen sørger for atomisk lagring av artikler til en Obsidian-vault og en SQLite-database. Formålet er å sikre at dataene er konsistente på tvers av både filsystemet og databasen.

---

## Prosessflyt (Atomisk Skrivesekvens)

Dette diagrammet viser hvordan en artikkel blir behandlet fra den kommer inn som rådata til den er trygt lagret.

```mermaid
graph TD
    Start([Rådata inn]) --> S1[1. Generer unik ID & Filnavn]
    S1 --> S2

    subgraph "Ekstern Interaksjon"
    S2[2. Finn, last ned og vask bilder]
    end

    S2 --> S3

    subgraph "Obsidian Vault"
    S3[3. Skriv .md-fil til disk]
    end

    S3 --> S4

    subgraph "SQLite Database"
    S4[4. Skriv metadata til elementer-tabell]
    end

    S4 -- "Suksess" --> Slutt([Fullført vellykket])
    S4 -- "Feil i DB" --> S5[5. Rollback: Slett .md-fil]
    S5 --> SluttFeil([Krasj med feilmelding])

    style Start fill:#f9f,stroke:#333,stroke-width:2px
    style Slutt fill:#ccf,stroke:#333,stroke-width:2px
    style SluttFeil fill:#ffcccc,stroke:#f00,stroke-width:2px
    style S5 fill:#ffcccc,stroke:#f00,stroke-width:1px,stroke-dasharray: 5 5
```

---

## Funksjonsoversikt

Her er en oversikt over de interne komponentene som gjør jobben.

| Funksjon | Ansvarsområde | Beskrivelse |
|---|---|---|
| `lagre_artikkel` | Orkestrator (API) | Hovedfunksjonen som styrer hele sekvensen og håndterer feil. |
| `_lag_slug` | Tekstvask | Gjør om tittelen til en URL-sikker streng for filnavn. |
| `_bygg_markdown` | Formatering | Genererer YAML-frontmatter og setter inn innholdet i en MD-mal. |
| `_behandle_bilder` | Bildehåndtering | Skanner tekst etter bilde-URL-er og koordinerer nedlasting. |
| `_last_ned_bilde` | Nettverk | Utfører selve HTTP-hentingen og lagrer bildet binært på disk. |
| `_finn_ext` | Filtype-detektiv | Analyserer MIME-type og URL for å finne riktig endelse. |
| `_skriv_til_db` | Database | Utfører SQL INSERT og aktiverer Foreign Keys via PRAGMA. |

---

## Fil- og Datastruktur

### Fysisk lagring i Vault

Når lagringen er ferdig, vil filene ligge organisert slik:

```
vault_rot/
├── artikler/                  <-- Hovedmappe for artikler
│   ├── [kilde_mappe]/         <-- Valgfri undermappe per kilde
│   │   └── d4f6a8b2-slug.md
│   └── d4f6a8b2-slug.md
└── ressurser/
    └── bilder/                <-- Sentralt bildearkiv for alle artikler
        ├── d4f6a8b2.jpg       <-- Navngitt med UUID8 for unikhet
        └── c1a3e5g7.png
```

### Metadata i SQLite (tabell: `elementer`)

Databasen lagrer følgende nøkkelinformasjon for hver artikkel:

- **`guid`** — Fullstendig UUID4 for artikkelen (brukes som unik nøkkel).
- **`vault_sti`** — Den relative stien til fila slik at den kan åpnes fra databasen.
- **`bilder_json`** — En JSON-liste over alle bilder som ble lastet ned.
- **`hentet`** — Tidsstempel (ISO) for når artikkelen ble lagret lokalt.

---