# Feedoase

Feedoase macht deinen Feed ruhiger. Die Erweiterung blendet auf Facebook, Instagram und TikTok Beiträge und Kommentare aus, die du nicht sehen willst. Statt des Inhalts erscheint ein schmaler Hinweis, den du jederzeit aufklappen kannst.

Feedoase für Firefox: https://addons.mozilla.org/de/firefox/addon/feedoase/

In diesem Repository liegt die Zentrale Sperrliste von Feedoase, die Datei `sperrliste.json`.

![Schmale Hinweise an der Stelle ausgeblendeter Beiträge](bilder/leisten.png)

**Was Feedoase ausblendet**

* Beiträge und Kommentare von Absendern, die du sperrst
* Beiträge und Kommentare mit Wörtern, die du sperrst
* Einträge der Zentralen Sperrliste: bekannte Personen, Parteien, Medien und Seiten, die viele als belastend empfinden
* Werbung und gesponserte Beiträge
* Inhalte, die als KI-generiert gekennzeichnet sind

**So bedienst du es**

* Ein Klick auf ⛔ neben dem Verfasser eines Beitrags öffnet ein kleines Fenster. Dort wählst du, ob alles von diesem Absender verschwindet oder nur dieser eine Beitrag.
* Feedoase erkennt den Absender an der Adresse seines Profils, nicht am Namen. Andere mit gleichem Namen sind nicht betroffen.
* An der Stelle eines ausgeblendeten Beitrags steht der Grund. „Anzeigen“ zeigt nur diesen Beitrag. Der zweite Link schaltet die ganze Regel ab, zum Beispiel „Werbung wieder zeigen“.
* Absender, die du immer sehen willst, trägst du als Ausnahme ein.
* In den Einstellungen verwaltest du gesperrte Absender, Wörter, Ausnahmen und die Plattformen.

![Fenster nach dem Klick auf ⛔ neben einem Absender](bilder/fenster.png)

**Datenschutz**

* Feedoase sammelt keine Daten und sendet nichts an den Entwickler. Es gibt kein Konto, keine Statistik und keine Werbung.
* Deine Regeln werden nur in deinem Browser gespeichert.
* Die Zentrale Sperrliste ist eine öffentliche Datei in diesem Repository. Dein Browser lädt sie regelmäßig herunter. Dabei sieht GitHub wie bei jedem Seitenaufruf deine IP-Adresse.

**Grenzen**

* Facebook, Instagram und TikTok ändern ihre Seiten oft. Dann kann Einzelnes bis zum nächsten Update durchrutschen.
* Werbung und KI-Inhalte erkennt Feedoase nur, wenn die Plattform sie kennzeichnet.
* Feedoase ist für Firefox auf dem Computer gebaut. Die Apps auf dem Handy werden nicht gefiltert.

**Die Zentrale Sperrliste**

* Die Einträge sind in Gruppen aufgeteilt: Parteien · Medien · Magazine und Onlineportale · Zeitschriften und Schriften · Organisationen und Netzwerke · Onlinekanäle und Personen · Politiker · Fernsehen und Comedy · Reality-TV und Boulevard · Influencer und Streamer · Musik · Sport · Unternehmer · Verbände und Gewerkschaften · Internationale Politik · Historische Personen
* Jede Gruppe hat zwei Schalter. Der erste blendet Beiträge der Absender selbst aus, auch Links auf ihre Webseiten. Der zweite blendet Beiträge anderer aus, die einen dieser Namen erwähnen.
* Zu Beginn sind alle Gruppen eingeschaltet. In den Einstellungen schaltest du jede Gruppe und jeden einzelnen Eintrag ab.
* Niemand wird gesperrt, gemeldet oder gelöscht. Die Liste wirkt nur in deinem Browser. Alle anderen sehen die Plattformen unverändert.
* Feedoase prüft alle 30 Minuten, ob hier eine neue Fassung liegt. Ist GitHub nicht erreichbar, nutzt Feedoase die mitgelieferte Liste.
* Wer eine eigene Liste im selben Format pflegt, trägt ihre https-Adresse in den Einstellungen ein: Zentrale Sperrliste, „Für Fortgeschrittene“.

![Einstellungen, Seite Zentrale Sperrliste](bilder/sperrliste-einstellungen.png)

So sieht die Zentrale Sperrliste in den Einstellungen aus:

* Oben steht, welche Fassung der Liste geladen ist, wann Feedoase zuletzt nach einer neuen gesucht hat und woher sie kommt.
* „Jetzt aktualisieren“ sucht sofort nach einer neuen Fassung.
* „Auf Standard zurücksetzen“ schaltet alles wieder ein und holt Einträge zurück, die du entfernt hast.
* Darunter stehen die Gruppen mit der Zahl ihrer Einträge. „Beiträge von und über sie“ heißt: Beide Schalter der Gruppe sind an.
* Ein Klick auf eine Gruppe klappt sie auf. Dort schaltest du die beiden Schalter oder einzelne Einträge ab.
* Über das Suchfeld findest du eine Person, eine Partei oder ein Medium direkt.

**Aufbau der Datei**

Für alle, die die Liste lesen oder eine eigene bauen wollen.

| Feld | Inhalt |
|---|---|
| `format` | Formatversion, derzeit `1` |
| `version` | Stand der Liste als `Jahr.Monat.Tag.StundeMinute`; eine ältere Fassung als die mitgelieferte wird nicht übernommen |
| `name` | Name der Liste |
| `categories` | Die Gruppen: Kennung und angezeigter Name |
| `entries` | Die Einträge (siehe unten) |
| `wordLists` | Die Wörter für Erwähnungen, eine Liste je Gruppe |
| `hashed` | Profile, die nur als Prüfsumme gespeichert sind, damit kein Name lesbar ist |

Ein Eintrag:

```json
{
  "id": "bild",
  "name": "BILD",
  "category": "medium",
  "keys": [],
  "namePatterns": ["^BILD\\b"],
  "domains": ["bild.de"]
}
```

| Feld | Inhalt |
|---|---|
| `id` | Feste Kennung des Eintrags |
| `name` | Angezeigter Name in Feedoase |
| `category` | Gruppe aus `categories` |
| `keys` | Profilnummern oder Profilnamen mit Plattform, etwa `fb:id:123456`, `fb:u:profilname`, `fb:g:gruppe`. Ist eine Nummer bekannt, zählt nur sie |
| `names` | Genaue Namen, bei Personen auch andere Schreibweisen |
| `namePatterns` | Namensmuster als regulärer Ausdruck, wahlweise mit `flags` (`"i"` = Groß- und Kleinschreibung egal) |
| `domains` | Webadressen; Links darauf werden ausgeblendet |
| `verifiedOnly` | `true`: gilt nur für Profile mit blauem Verifizierungshaken |

Ein Wort in `wordLists`:

| Feld | Inhalt |
|---|---|
| `text` | Das Wort oder die Wortgruppe |
| `mode` | `forms`: Wort mit üblichen Endungen (Standard). `exact`: nur genau so. `prefix`: alle Wörter, die so beginnen |
| `case` | `true`: Groß- und Kleinschreibung muss genau stimmen |

Gehashte Einträge sind die ersten 16 Zeichen von `SHA-256("<salt>:<schlüssel>")` in Hexadezimalschreibweise, der Schlüssel mit Plattform wie bei `keys`.
