# technologie

| częćś | technologia | opis użycia |
|---|---|---|
|Baza Danych|todo|todo|
|Serwer|flask|todo|

```mermaid
architecture-beta
    group projekt(cloud)[System Kino]

    service db(database)[Baza Danych] in projekt
    service server(server)[Serwer] in projekt

    db:L -- R:server
```
