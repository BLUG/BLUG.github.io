# BLUG – Bergen Linux User Group

Nettside for Bergen Linux (and BSD) User Group, bygget med [Hugo](https://gohugo.io/) og det lokale temaet `themes/blug/`.

Temaet bruker bare HTML og CSS, uten JavaScript, npm-pakker eller eksterne Hugo-moduler. Menyen er tilgjengelig på alle skjermstørrelser, og fargene følger systemets lys-/mørkmodus. YouTube-videoer vises som lenker, ikke innebygde spillere som laster tredjepartsskript.

## Komme i gang

### Installer mise

Vi bruker [mise](https://mise.jdx.dev/) for å håndtere verktøy. Selve nettsiden trenger bare Hugo. Installer mise først:

```bash
curl https://mise.run | sh
```

Følg instruksjonene for å aktivere mise i shellet ditt. Se [mise.jdx.dev](https://mise.jdx.dev/getting-started.html) for detaljer.

### Sett opp prosjektet

```bash
git clone git@github.com:BLUG/BLUG.github.io.git
cd BLUG.github.io
mise install       # Installerer verktøyene i mise.toml
```

### Kjør utviklingsserver

```bash
mise run serve
```

Siden er nå tilgjengelig på [http://localhost:1313](http://localhost:1313).

### Bygg for produksjon

```bash
mise run build
```

### Test

```bash
mise run test
```

Testene bruker Python-standardbiblioteket og bygger i midlertidige mapper. De kontrollerer at sidene er JavaScript-frie, at lokale lenker og bilder finnes, og at møteoversikter, paginering og grunnleggende tilgjengelighetsstruktur fungerer.

To testmøter i januar og februar 2027 ligger som utkast i `content/events/`.
For å forhåndsvise dem under «Neste møte» og «Kommende møter»:

```bash
hugo server --buildDrafts --disableLiveReload
```

Testmøtene publiseres ikke ved vanlig produksjonsbygging.

### Endre utseende og forside

- Temaets maler og CSS ligger i `themes/blug/`.
- Introduksjonen og medlemslenkene ligger i `content/_index.md`.
- Kontaktinformasjon ligger i `config/_default/params.yaml`, og menyen i `config/_default/menus.yaml`.
- Neste møte og kommende/tidligere møter velges ved bygging, med `date_end` (eller `date`) som sluttid. GitHub Actions bygger siden hver fredag for å oppdatere oversikten.

## Legge til et nytt møte

Møter ligger i `content/events/`. Lag en ny fil med navn etter mønsteret `YYYY-MM-tema.md`:

```bash
cp content/events/2021-11-nextcloud.md content/events/2025-05-mittforedrag.md
```

Rediger frontmatteren (YAML mellom `---`) i den nye filen:

```yaml
---
title: "Tittel på foredraget"
date: "2025-05-29T18:30:00+02:00"
date_end: "2025-05-29T20:30:00+02:00"
summary: "Kort beskrivelse som vises på forsiden"
event: "BLUG"
event_url: "https://www.meetup.com/Bergen-Linux-and-BSD-User-Group/events/..."
location: "Media City Bergen - 'Pressekonferanse-rommet'"
authors:
  - "Navn på foredragsholder"
featured: true
links:
  - name: MeetUp
    url: "https://www.meetup.com/..."
---

Brødtekst med beskrivelse av foredraget i Markdown.

Dersom foredraget filmes, legg til video etter at den er lastet opp:

{{</* youtube VIDEO_ID */>}}
```

### Tips

- **Video**: Bruk `{{</* youtube VIDEO_ID */>}}` for å legge til en lenke til YouTube-videoen uten å laste en innebygd spiller.
- **Bilder**: Legg bildefiler i `assets/media/` og referer til dem med `image: filename: "filnavn.jpg"` i frontmatteren.
- **Lenker**: Bruk `links:`-arrayet for MeetUp, Facebook og andre lenker.

## Publisering

Pushing til `master` trigger automatisk bygging og publisering til GitHub Pages via GitHub Actions. Siden blir tilgjengelig på [blug.linux.no](https://blug.linux.no).
