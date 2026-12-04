# F1 Fan Hub

A static Formula 1 fan site with team and driver profiles, circuits, statistics, and a quiz. It uses HTML, CSS, and vanilla JavaScript with snapshots of season data stored as JSON.

[Open the live site](https://mihaipmc.github.io/F1Presentation/)

![F1 Fan Hub showing team cards and driver lineups](docs/teams.webp)

## Run locally

From the repository root, start a local server with Python 3.

```sh
python3 -m http.server 8000
```

Open [localhost:8000](http://localhost:8000). The site loads JSON over HTTP. The login page is a browser-only demo that stores its data in local storage. Use fictional credentials.

- `data/` contains the circuits, drivers, statistics, and quiz questions.
- `images/` contains the visual assets.
- `script/` and `styles/` contain the JavaScript and CSS for each page.

## Related project

[Formula One Oracle Database](https://github.com/MihaiPMC/formula-one-oracle-database) models racing seasons, standings, driver contracts, and team budgets in Oracle SQL and PL/SQL.
