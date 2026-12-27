# Meter storage engine

Stores the readings of electricity meters in very small files.

![Tool](report/figures/tool.png)

## Features

- Compression made for meter data
- Write log and checksums, safe after a power cut
- Fast sums over long periods

## Results

| 2 016 000 readings | This project | SQLite |
|---|---|---|
| File size | 2.8 MB | 28.3 MB |
| Mean over 13 days | 0.17 ms | 1.54 ms |

Method and limits: [report](report/report.pdf).

## Run it

Needs Node.js 22 or newer. There are no packages to install.

```
npm start              # http://127.0.0.1:4408
npm test
npm run experiments
```

Readings and power cuts were simulated. SQLite is a general database with many more functions.

Developed with AI assistance (Claude).
