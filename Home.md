Welcome to the wiki for the **CCTV Camera Database**: an open (CC0) dataset of 29,000+ CCTV and IP camera models from 230+ brands. Every spec comes from a manufacturer datasheet or official product page.

The data itself lives in this repo. The website at **[cctv-database.com](https://www.cctv-database.com)** is a viewer for it. This wiki holds the how-to guides and reference notes that don't fit in the README.

## Start here

| I want to… | Read |
|---|---|
| Download or query the data, or use the API | [Using the Data](Using-the-Data) |
| Get a camera's stream into Frigate, Home Assistant or Blue Iris | [Stream URLs by Brand](Stream-URLs-by-Brand) |
| Understand a field, a missing value or an "alias" | [FAQ](FAQ) |
| Tell us a config worked (or didn't) on my camera | [Reporting a Working Config](Reporting-a-Working-Config) |

## Contributing

- **Missing camera?** Open an [Add a camera](../issues/new/choose) issue. No coding is needed: give the brand, the model and a link to the official datasheet.
- **Wrong value?** Open a [Correct an existing entry](../issues/new/choose) issue with the datasheet link that shows the right value.
- **Code or data PRs:** see [CONTRIBUTING.md](../blob/main/CONTRIBUTING.md) and [INGEST-METHODOLOGY.md](../blob/main/INGEST-METHODOLOGY.md).

## Reference docs in the repo

These are versioned with the data, so they live in the repo rather than the wiki:

- [README](../blob/main/README.md): overview, data formats, static API
- [COVERAGE.md](../blob/main/COVERAGE.md): how complete each field is, per brand
- [docs/glossary.md](../blob/main/docs/glossary.md): terms (WDR, IK rating, Smart IR…)
- [CHANGELOG.md](../blob/main/CHANGELOG.md): what changed in each release
- [schema/camera.schema.json](../blob/main/schema/camera.schema.json): the record format
