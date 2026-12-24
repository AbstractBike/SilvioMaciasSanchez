🌐 [Español](https://github.com/AbstractBike/SilvioMaciasSanchez/blob/es/abstract-architectures/nodo-logico.md) · [English](https://github.com/AbstractBike/SilvioMaciasSanchez/blob/en/abstract-architectures/nodo-logico.md) · **Deutsch**

# Muster: Logischer Knoten

> **In einem Satz:** viele physische Maschinen, ein einziger Arbeitsbaum mit demselben absoluten Pfad auf allen, damit Menschen und Agenten nicht wissen müssen, auf welcher sie gerade sind.

| | |
| --- | --- |
| **Problem** | Jede Maschine legt die Arbeit woanders ab. Die Anweisungen für einen Agenten gelten auf der einen und scheitern auf der anderen, es gibt drei Kopien desselben Repos und niemand weiß, welche die richtige ist, und zwei Agenten kommen sich im selben Ordner in die Quere. |
| **Lösung** | Ein einziger Baum, in der Systemkonfiguration deklariert und auf jeder Maschine identisch, der die Quelle der Wahrheit, das Kanonische und das Flüchtige trennt, mit einem schriftlichen Vertrag, den der Agent im Wurzelverzeichnis findet. |
| **Verwende es für** | Zwei oder mehr Maschinen, auf denen mehrere KI-Agenten, einzeln oder parallel, an denselben Repositories arbeiten. |
| **Verwende es nicht für** | Das Teilen von Dateien zwischen Maschinen im laufenden Betrieb: Der logische Knoten vereinheitlicht die Pfade, er synchronisiert nicht den Inhalt. |
| **Gemessen wird es an** | Pfaden, die nur auf einer Maschine existieren (es müssen null sein), beim Leeren des Flüchtigen verlorener Arbeit (null) und unsauberen kanonischen Checkouts (null). |

## Die Idee

Ein Agent arbeitet mit Pfaden. Er liest sie in seinen Anweisungen, schreibt sie in seine Skripte und wiederholt sie in jedem Befehl. Wenn dasselbe Repository auf dem Laptop unter `~/gits/web` und auf dem Server unter `/srv/code/web` liegt, gilt alles, was der Agent auf der einen Maschine lernt, auf der anderen nicht mehr.

Der logische Knoten dreht das um: **Der Pfad ist die Identität und die Maschine ein Detail**. Das gesamte Arbeitsmaterial hängt an einer einzigen Wurzel, `/logical-node`, mit demselben Baum überall. Eine Anweisung, ein Skript oder eine Notiz, auf einer Maschine geschrieben, gilt auf jeder.

Die Wurzel liegt absichtlich nicht unter `/home`. Das persönliche Verzeichnis ändert sich mit dem Benutzer und mit dem System; ein eigener Pfad nicht.

Die zweite Hälfte der Idee: **Jede Zone sagt, wie viel ihr Inhalt wert ist**. Es gibt eine Quelle der Wahrheit, die du nicht anfasst, eine kanonische Kopie, die immer sauber ist, und eine Arbeitszone, die ohne Vorwarnung geleert werden darf. So weiß der Agent, wo er Unordnung machen darf, ohne zu fragen.

Der logische Knoten ist nur die Struktur. Die Namen setzt [Zweck vor Persönlichkeit](proposito-sobre-personalidad.md) obendrauf: was wie heißt, was du beim Ankommen siehst und was verborgen bleibt. Ändert sich der Zweck, ändern sich die Namen, und die Zonen bleiben dieselben.

## Ein kurzes Beispiel

Du hast einen Laptop, einen Tower und einen Server. Zwei Agenten arbeiten gleichzeitig am Repo `tienda`:

1. Der erste klont nach `/logical-node/work/tienda--claude-pagos`. Der zweite nach `/logical-node/work/tienda--claude-buscador`. Jeder macht nur bei sich Unordnung.
2. Währenddessen bleibt `/logical-node/src/tienda` sauber und auf dem Hauptbranch: Dort schaust du nach, und dort schaut auch jeder andere Agent nach, der nur lesen muss.
3. Der erste wird fertig, integriert die Commits, die der andere schon gepusht hat, und pusht seine eigenen.
4. Am nächsten Tag bekommt ein Agent auf dem Server die Anweisung „lies `/logical-node/src/tienda/README.md`“. Der Pfad ist derselbe, auch wenn die Maschine eine andere ist.
5. Jemand leert `work/`. Nichts geht verloren, weil nichts nur dort gelebt hat.

## Wann du es anwendest (und wann nicht)

Wende es an, wenn sich die Arbeit auf mehrere Maschinen oder mehrere Agenten verteilt, und vor allem, wenn beides zutrifft. Je mehr Agenten parallel arbeiten, desto wertvoller ist die Trennung zwischen dem Kanonischen und dem Flüchtigen.

Wende es **nicht** an, wenn du nur eine Maschine hast und allein arbeitest: Dann reicht dir ein aufgeräumter Ordner. Erwarte auch nicht von ihm, was er nicht leistet. Er ist weder ein verteiltes Dateisystem noch ein Cluster noch ein Backup. Zwei Maschinen teilen die Form des Baums; der Inhalt reist über git.

## So funktioniert es

```mermaid
flowchart LR
    D["📐 Deklaration<br/><i>ein Modul, in git</i>"] -->|"wird angewendet"| M1["💻 Laptop<br/>/logical-node"]
    D -->|"wird angewendet"| M2["🖥️ Tower<br/>/logical-node"]
    D -->|"wird angewendet"| M3["☁️ Server<br/>/logical-node"]
    P["🧑 Mensch oder 🤖 Agent"] -->|"derselbe Pfad"| M1
    P -->|"derselbe Pfad"| M2
    P -->|"derselbe Pfad"| M3
```

### Der Baum

Das ist der Baum eines Knotens mit dem Zweck `logical`: nachdenken, bauen und betreiben.

```
/logical-node/
├── AGENTS.md     der Vertrag: was jeder Ordner ist und was du darin darfst
├── src/          das Kanonische: ein sauberer Checkout pro Repo, src/<repo>
├── work/         das Flüchtige: <repo>--<agent>[-<aufgabe>]
├── .bare/        die Wahrheit: Bare-Repos
└── .archive/     das Ausgemusterte, nur lesbar
```

### Zwei Schichten: die Struktur und der Zweck

Die Struktur legt die Zonen fest. Der Zweck gibt ihnen Namen:

| Zone (die Struktur) | Was sie wert ist | In einem `logical`-Knoten | In einem `winner`-Knoten |
| --- | --- | --- | --- |
| **Die Wahrheit** | Wird nicht von Hand angefasst. | `.bare/` | `.bare/` |
| **Das Kanonische** | Immer sauber. | `src/` | `strategies/` |
| **Das Flüchtige** | Wird ohne Vorwarnung geleert. | `work/` | `work/` |

Der Zweck kann eigene Ordner hinzufügen, etwa `docs/` oder `results/`, ändert aber nichts daran, was jede Zone wert ist. **Wenn ein Name oder eine Ebene im Pfad mit dem Zweck kollidiert, gewinnt der Zweck.** Deshalb stehen weder die Lizenz noch der Kunde noch das Jahr im Pfad: Das sind Daten des Repos, keine Zonen, und sie stehen in seinen Metadaten.

### Vier Bausteine

| Baustein | Was er tut | Warum |
| --- | --- | --- |
| **Der einheitliche Pfad** | Dieselbe absolute Wurzel auf allen Maschinen, außerhalb des persönlichen Verzeichnisses. | Die Anweisungen, Skripte und Notizen eines Agenten gelten auf jeder Maschine, ohne sie zu übersetzen. |
| **Die Deklaration** | Den Baum erzeugt die Systemkonfiguration, in git versioniert. Niemand legt ihn von Hand an. | Eine neue Maschine entsteht gleich mit dem vollständigen Baum, und die bestehenden driften nicht auseinander. |
| **Die drei Zonen** | Sie trennen die Wahrheit, das Kanonische und das Flüchtige. In einem `logical`-Knoten sind das `.bare/`, `src/` und `work/`. | Den Wert einer Datei erkennst du daran, wo sie liegt, und mehrere Agenten arbeiten gleichzeitig, ohne sich in die Quere zu kommen. |
| **Der Vertrag** | Eine `AGENTS.md` im Wurzelverzeichnis, dieselbe Datei auf allen Maschinen und ebenfalls deklariert. | Der Agent liest sie, wenn er ankommt. Ändert sich eine Regel, ändert sie sich mit einem Commit überall. |

### Die Regeln des Vertrags

- **Das Kanonische ist heilig.** In `src/` liegen nur saubere Checkouts des Hauptbranches. Keine Experimente und keine Worktrees.
- **Gearbeitet wird in `work/`,** in einem Ordner mit dem Namen des Repos und dem des Agenten. Er kann ohne Vorwarnung geleert werden: **Nichts, was nur dort existiert, ist ein Ergebnis.**
- **Committe früh und integriere.** Die Commits anderer Agenten werden integriert, nicht bekämpft.
- **Die Lizenz wird geprüft, nie geraten.** Lies sie aus der Datei `LICENSE` des Repos, bevor du eine Zeile kopierst. Wenn du sie nicht lesen kannst, frag nach. Um alle auf einen Blick zu sehen, erzeuge einen Index aus diesen Dateien; schreib ihn nicht von Hand.
- **Es wird archiviert, nicht gelöscht.** Ein totes Repo verlässt das Kanonische, behält sein Bare-Repo und hinterlässt schriftlich, was es war, wann es ausgemustert wurde und warum.

## So setzt du es um

1. **Wähle die Wurzel** und ändere sie nicht mehr: kurz, absolut, außerhalb von `/home` und mit dem Namen des Zwecks, nicht mit deinem.
2. **Deklariere sie.** Unter NixOS genügen ein paar `systemd.tmpfiles`-Regeln in einem Modul, das alle Maschinen gemeinsam haben:

   ```nix
   systemd.tmpfiles.rules = map (d: "d /logical-node${d} 0755 logical users -") [
     ""
     "/.bare"
     "/src"
     "/.archive"
     "/work"
   ] ++ [
     "L+ /logical-node/AGENTS.md - - - - ${./AGENTS.md}"
   ];
   ```

   Ohne NixOS eignet sich genauso jedes Werkzeug, das auf allen Maschinen denselben Zustand herstellt.
3. **Schreibe den Vertrag** in `AGENTS.md`: den Baum, die Regeln und sonst nichts. Er soll auf einen Bildschirm passen.
4. **Migriere schrittweise.** Zuerst das Kanonische, Repo für Repo. Lass einen symbolischen Link vom alten Pfad zurück und entferne ihn, wenn ihn niemand mehr nutzt.
5. **Richte das Backup separat ein.** Es soll Snapshots der Repos nach außen schieben. Lege den Arbeitsbaum nicht auf einen Remote-Mount.

## Risiken und Schutzmaßnahmen

| Risiko | Was passiert | Schutzmaßnahme |
| --- | --- | --- |
| **Glauben, dass er synchronisiert** | Du suchst auf dem Server eine Datei, die nur auf dem Laptop liegt. | Der Vertrag sagt es: Was nicht nach git gepusht wurde, existiert für die anderen Maschinen nicht. |
| **Arbeit, die im Flüchtigen lebt** | Jemand leert `work/` und nimmt zwei Tage ohne Commit mit. | Früh committen und pushen. Vor dem Leeren prüfen, dass nichts Ungepushtes übrig ist. |
| **Ein Agent verunreinigt das Kanonische** | Die anderen lesen einen halbfertigen Stand und halten ihn für den richtigen. | Die Regel im Vertrag und eine Prüfung, die unsaubere Checkouts meldet. |
| **`work/` wächst endlos** | Jede Aufgabe hinterlässt einen Klon und niemand räumt ihn weg. | Das Leeren gehört zum Entwurf: Mach es regelmäßig. |
| **Ein Remote-Mount darunter** | Ein Netzausfall lässt Prozesse hängen oder beschädigt die Objektdatenbank von git. | Der Baum liegt immer auf der lokalen Festplatte. Entferntes wird kopiert, nicht gemountet. |
| **Die Wurzel als zentrale Schwachstelle** | Ein Fehler in der Deklaration erreicht alle Maschinen. | Maschine für Maschine anwenden, beginnend mit der am wenigsten kritischen. |
| **Zwei Repos mit demselben Namen** | In einem flachen Baum haben nicht beide Platz. | Benenne eines nach dem um, was es tut. Woher es stammt, sagt weiterhin sein Git-Remote. |

## Die grundlegende Spannung

Die Maschinen anzugleichen kostet etwas: Du verzichtest darauf, dass jede auf ihre eigene Art organisiert ist. Dafür musst du nicht mehr an sie denken. Der logische Knoten verbirgt nicht, dass es mehrere sind, denn der Inhalt reist weiterhin über git, und das solltest du wissen. Was er wegnimmt, ist der Teil, der nichts beigetragen hat: sich zu merken, wo auf welcher Maschine was liegt.

Die Lizenz aus dem Pfad zu nehmen, hat auch seinen Preis: Du siehst die Erlaubnis nicht mehr, bevor du das Repo öffnest. Dafür sind die Pfade kurz und verschieben sich nicht, wenn ein Repo die Lizenz wechselt. Das ist der Preis dafür, dass der Zweck das Sagen hat, und bezahlt wird er mit der Regel, vor dem Kopieren die `LICENSE` zu lesen.

## Siehe auch

- [Zweck vor Persönlichkeit](proposito-sobre-personalidad.md): die Schicht darüber. Sie gibt dem Benutzer, der Maschine und den Zonen dieses Baums Namen und entscheidet, was verborgen bleibt.
- [Kriegssekretär](secretario-de-guerra.md): Der logische Knoten sagt, wo der Agent arbeitet; die Stufen sagen, wie weit er gehen darf.
- [Kostenverfolgung](seguimiento-de-costes.md): Arbeiten mehrere Agenten an denselben Repos, sagt jeder Commit, wer ihn geschrieben hat und wie viel er gekostet hat.

---

© 2026 Silvio Macías Sánchez. Alle Rechte vorbehalten. Frei für Forschung und Lehre ohne Gewinnabsicht unter Nennung des Autors; für die kommerzielle Nutzung schreib mir an silvio.macias.sanchez@abstract.bike oder info@abstractarchitectures.ltd. Siehe [COPYRIGHT.md](../COPYRIGHT.md).
