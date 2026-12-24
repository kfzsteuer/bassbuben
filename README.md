# BassBuben & BassBaddies Website (Testversion)

Live: https://kfzsteuer.github.io/bassbuben/

Die Startseite steckt in `index.html`, dazu kommen `impressum.html` und `datenschutz.html`. Daneben liegen nur `img/` (Fotos, Logo), `video/` (stumme Schleifen) und `fonts/`.

## Selbst ändern

1. **Nächster Termin:** nach `NÄCHSTER TERMIN` suchen. Text, Ticketlink und `data-ende` ändern. Nach `data-ende` verschwindet der Termin von selbst.
2. **Neuer Abend:** im Archiv einen `<details>`-Block kopieren und anpassen, neueste oben.
3. **Farben:** Drei dunkle Grüntöne mit weißer Schrift (`--laub` Hauptfläche, `--weide` Awareness und Archiv, `--schatten` dunkelste Fläche) plus Stickergelb. Sie stehen ganz oben im CSS bei `:root`, in `index.html`, `impressum.html` und `datenschutz.html`.

Jede Schleife gibt es doppelt: `name.mp4` für große Bildschirme und `name-klein.mp4` fürs Handy, dazu je ein Standbild als `.webp`.

Dies ist die Testversion mit `noindex`. Online ist die Seite unter https://bassbuben.org, dort liegen die Dateien bei STRATO im Ordner `bassbuben-neu`. Beim Hochladen die Zeile mit `noindex` weglassen.

**Rechtliches:** Kommt ein neuer Dienst dazu (Newsletter, Formular, Statistik, eingebettete Videos), zuerst `datenschutz.html` ergänzen und das Datum bei „Stand“ ändern.
