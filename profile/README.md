# NextRound Dev

[NextRound Dev](https://nextrounddev.github.io/) builds open-source tools for working with Counter-Strike 2 data at [NextRound](https://nextroundai.ru/).

[![NextRound Dev · CS2 Demo Parser](https://raw.githubusercontent.com/NextRoundDev/nextround-cs2-parser/main/docs/dev-preview.png)](https://nextrounddev.github.io/nextround-cs2-parser/)

### Turn a CS2 demo into data

Open a replay in your browser and explore the scoreboard, rounds, kills, bomb events and grenades. Your demo stays on your device. You can also try a fictional 2v2 round without a file.

[**Open the parser**](https://nextrounddev.github.io/nextround-cs2-parser/) · [Source code](https://github.com/NextRoundDev/nextround-cs2-parser) · [Python and CLI](https://github.com/NextRoundDev/nextround-cs2-parser#try-it) · [На русском](https://github.com/NextRoundDev/nextround-cs2-parser/blob/main/README.ru.md)

[Export a FACEIT demo to CSV and JSON](https://nextrounddev.github.io/nextround-cs2-parser/faceit-demo-to-csv.html) · [Инструкция по выгрузке демо](https://nextrounddev.github.io/nextround-cs2-parser/faceit-demo-to-csv-ru.html)

For a folder of FACEIT replays, use the CLI to export one JSON file, a scoreboard and five CSV tables per match.

```sh
nextround-cs2 --batch demos --out results
```

The parser uses the Rust decoder from [LaihoE and the demoparser contributors](https://github.com/LaihoE/demoparser). Our parser handles compressed files, match events by round and exports for analysis.

[Report a problem](https://github.com/NextRoundDev/nextround-cs2-parser/issues) with a small, anonymized example. Please keep private demos and player details out of public issues.
