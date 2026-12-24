# BassBuben & BassBaddies Website (Testversion)

Live: https://kfzsteuer.github.io/bassbuben/

Alles steckt in `index.html`. Daneben liegen nur `img/` (Fotos, Logo), `video/` (stumme Schleifen) und `fonts/`.

## Selbst ändern

1. **Nächster Termin:** nach `NÄCHSTER TERMIN` suchen. Text, Ticketlink und `data-ende` ändern. Nach `data-ende` verschwindet der Termin von selbst.
2. **Neuer Abend:** im Archiv einen `<details>`-Block kopieren und anpassen, neueste oben.
3. **Farben:** Die Seite nutzt nur drei Grüntöne (`--schatten`, `--weide`, `--laub`) plus Stickergelb. Sie stehen ganz oben im CSS bei `:root`.

Jede Schleife gibt es doppelt: `name.mp4` für große Bildschirme und `name-klein.mp4` fürs Handy, dazu je ein Standbild als `.webp`.

Vor dem echten Livegang die Zeile mit `noindex` löschen.
