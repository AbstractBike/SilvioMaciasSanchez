🌐 [Español](https://github.com/AbstractBike/SilvioMaciasSanchez/blob/es/abstract-architectures/secretario-de-guerra.md) · [English](https://github.com/AbstractBike/SilvioMaciasSanchez/blob/en/abstract-architectures/secretario-de-guerra.md) · **Deutsch**

# Muster: Kriegssekretär

> **In einem Satz:** Die KI bereitet alles vor und handelt allein, so weit ihre Stufe reicht; darüber bleiben die Entscheidung und der Abzug bei dir.

| | |
| --- | --- |
| **Problem** | Entweder führt der Agent allein aus, und eine unumkehrbare Aktion geht raus, ohne dass jemand hinsieht, oder du fragst bei jedem Schritt nach Erlaubnis und machst am Ende die Arbeit selbst. |
| **Lösung** | Vorab aufgeschriebene Handlungsstufen: was der Agent allein tut (schauen, wiederherstellen, Umkehrbares reparieren) und was er dir als fertigen Befehl mit Diagramm hinlegt, den du liest, unterschreibst und ausführst. |
| **Verwende es für** | Agenten, die echte Systeme bedienen: Bereitschaft für die Infrastruktur, Deployments, Daten, Geld, Mails an Menschen. |
| **Verwende es nicht für** | Einen Agenten, der nicht prüfen kann, was er tut: Ohne Verifikation ist keine Stufe sicher, und alles sollte über dich laufen. |
| **Gemessen wird es an** | Aktionen über seiner Stufe (sollten null sein), allein geschlossenen und verifizierten Vorfällen, Befehlen, die du unverändert unterschreibst, und der Zeit bis zur Lösung. |

## Die Idee

Ein Kriegssekretär sammelt die Berichte, zählt die Truppen, plant den Rückzug und setzt den Befehl auf. Was in seine Zuständigkeit fällt, erledigt er selbst, ohne den General zu stören: Nachschub, Ablösungen, Reparaturen. Was den Krieg verändert, legt er fertig formuliert auf den Tisch des Generals. Der liest es in einer Minute, weil alles, was er zum Entscheiden braucht, im Befehl steht, und er unterschreibt ihn oder gibt ihn zurück.

Mit einem KI-Agenten ist es genauso. Der größte Teil der Arbeit ist **Vorbereitung**, und Vorbereitung ist umkehrbar: lesen, bauen, einen Diff berechnen, einen Befehl schreiben. Auch ein guter Teil des Handelns ist es: einen ausgefallenen Dienst neu starten, eine bereits genehmigte Konfiguration erneut anwenden, eine kleine Korrektur, die ein Commit rückgängig macht. Nur ein kleiner Teil lässt sich nicht zurücknehmen oder kostet Geld.

Die Grenze zieht nicht die Schwierigkeit, sondern die **Umkehrbarkeit**. Was schwierig und umkehrbar ist, macht der Agent; was einfach und unumkehrbar ist, machst du. Die Handlungsstufen schreiben diese Grenze auf, bevor sie gebraucht wird.

## Ein kurzes Beispiel

Die **War meeting** ist eine Chatgruppe, in der die Alarme einer Serverflotte eingehen. Ein Agent nimmt sie an, behebt sie und fragt gleich dort nach, was er nicht allein tun darf:

1. Ein Alarm kommt: Der Backup-Dienst eines Knotens schlägt fehl. Der Agent schaut in die Logs (Stufe 0), sieht, dass der Ziel-Datenträger ausgehängt wurde, hängt ihn mit der bereits deklarierten Konfiguration wieder ein und startet den Dienst neu (Stufe 1). Er prüft, ob das Backup läuft, und schließt mit **✅ GELÖST**.
2. Ein weiterer Alarm: Ein Dienst startet nach einem Update nicht, weil eine Option umbenannt wurde. Der Agent korrigiert die Option im Repository, committet, deployt diesen Knoten und verifiziert (Stufe 2). Er berichtet in vier Zeilen und schließt mit **✅**.
3. Ein dritter: Die Platte eines Knotens ist zu 95 % voll wegen eines Datenvolumes, das er nicht selbst angelegt hat. Es zu löschen ist Stufe 3, also rührt er es nicht an. Er legt den Befehl mit seinem Diagramm bereit und schließt mit einer Frage:

   ```
   BEFEHL        media-cache auf web-2 löschen (180 GB)
   GRUND         Platte zu 95 % voll; das Volume ist ein Cache, er wird neu aufgebaut
   GEPRÜFT       seit 12 Tagen hängt es niemand ein; gestriges Backup vorhanden
   UNKLAR        ob es jemand von Hand benutzt
   UNTERSCHRIFT  antworte „ja“, dann lösche ich es; oder „nein“, dann vergrößere ich die Platte
   RÜCKGÄNGIG    aus dem gestrigen Backup wiederherstellen (≈40 Min.)
   GILT WENN     das Volume weiterhin nicht eingehängt ist
   ❓ Lösche ich media-cache oder vergrößere ich die Platte?
   ```

   ```mermaid
   flowchart LR
       subgraph vorher["web-2 heute · 95 %"]
           D1["💾 Daten · 60 %"] ~~~ C1["🗑️ media-cache · 35 %"]
       end
       subgraph nachher["web-2 nach der Unterschrift · 60 %"]
           D2["💾 Daten · 60 %"]
       end
       vorher -->|"UNTERSCHRIFT: löschen"| nachher
       C1 -.->|"RÜCKGÄNGIG: gestriges Backup"| B["🗄️ Backup"]
   ```

4. Du antwortest vom Handy mit „ja“. Deine Antwort ist die Unterschrift, und der Agent führt aus und verifiziert.

## Wann du es anwendest (und wann nicht)

Wende es auf jeden Agenten an, der echte Systeme anfasst. Es lohnt sich umso mehr, je öfter er handelt: Mit klaren Stufen schließen sich die meisten Vorfälle ohne dich, und die wenigen, die dich erreichen, kommen schon vorbereitet an.

Wende es **nicht** mit nur einer Stufe an. Wenn alles über deine Unterschrift läuft, wird das Muster zur Bürokratie, und du unterschreibst am Ende, ohne zu lesen, was schlimmer ist, als nicht zu unterschreiben. Und wenn nichts durchläuft, ist es kein Sekretär: Es ist ein General, den niemand im Blick hat.

## So funktioniert es

```mermaid
flowchart LR
    A["🚨 Alarm oder Befehl"] --> S["🗂️ Sekretär<br/><i>untersucht · bereitet vor</i>"]
    S -->|"Stufe 0–2"| X["⚡ Handelt allein"]
    X --> V["✅ Verifiziert und berichtet"]
    S -->|"Stufe 3"| O["📜 Fertiger Befehl<br/><i>was · warum · geprüft · unklar<br/>Unterschrift · rückgängig · gilt wenn<br/>Diagramm</i>"]
    O --> G{"🎖️ Du"}
    G -->|"unterschreibt"| X
    G -->|"gibt zurück"| S
    S -->|"Stufe 4"| T["🙋 Du machst es"]
```

### Die Handlungsstufen

| Stufe | Was | Beispiele | Wie er handelt |
| --- | --- | --- | --- |
| **0. Schauen** | Alles, was nichts verändert. | Logs, Metriken und Konfiguration lesen; prüfen, ob sich der Fehler von selbst behoben hat. | Allein, immer. |
| **1. Wiederherstellen** | Zu einem Zustand zurückkehren, der schon genehmigt war. | Einen ausgefallenen Dienst oder Container neu starten; die bereits committete Konfiguration erneut anwenden. | Allein, verifiziert und berichtet. |
| **2. Reparieren** | Kleine, offensichtliche Änderungen, die ein Commit rückgängig macht. | Eine Option korrigieren, ein Limit anheben, einen Alarm anpassen; mit Commit, Deployment und Verifikation. | Allein, verifiziert und berichtet, was sich geändert hat und wie man es zurücknimmt. |
| **3. Vorschlagen** | Das Unumkehrbare, was mehrere Dienste betrifft oder was er nicht ganz versteht. | Daten löschen, die er nicht angelegt hat, Partitionen anfassen, einen Knoten neu starten oder abschalten, Secrets anfassen, Architekturänderungen. | Bereitet den Befehl vor, fragt und wartet auf die Unterschrift. |
| **4. Tabu** | Was er auch mit Unterschrift nicht tut. | Echtes Geld bewegen, Knoten, die er nie anfasst, der letzte Schritt von allem, was eine Identität verlangt (ein Hardware-Token, eine rechtsgültige Unterschrift). | Er hat die Schlüssel nicht: Du machst es, mit dem Befehl, den er vorbereitet hat. |

Zögert er zwischen zwei Stufen, gilt die höhere. Und eine Stufe gewinnt man nicht mitten in einem Vorfall: Man ändert sie schriftlich in der Policy, wenn die Erfahrung es rechtfertigt.

### Vier Bausteine

| Baustein | Was er tut | Warum |
| --- | --- | --- |
| **Die Policy** | Die Stufen schriftlich, mit Beispielen, in den Anweisungen des Agenten. | Der Agent weiß, was er allein tun darf, ohne jedes Mal zu fragen, und du weißt, was du von ihm erwarten kannst. |
| **Leitplanken und Schlüssel** | Die häufigsten gefährlichen Befehle (löschen, formatieren, einen Knoten neu starten, einen Push erzwingen) sind im Werkzeug gesperrt; die der Stufe 4 haben keine Zugangsdaten. | Eine Leitplanke macht aus einem Versehen einen Fehler, den der Agent sieht, und die Policy sagt ihm, dass er dann fragen soll. Sie ist kein Perimeter: Ein Agent mit Administratorzugriff umgeht sie. Das Tabu schützt man, indem man den Schlüssel wegnimmt. |
| **Das Diagramm** | Jeder Befehl enthält ein Diagramm dessen, was sich ändert: vorher und nachher oder der betroffene Ablauf und wo er sich zurücknehmen lässt. Ebenso der Bericht einer Reparatur der Stufe 2. **Ohne Diagramm ist er nicht vollständig.** | Ein Diagramm liest sich auf einen Blick, auch auf dem Handy, und zeigt, was der Text verbirgt: was wovon abhängt und was die Änderung mitzieht. Wenn der Agent es nicht zeichnen kann, hat er es nicht verstanden. |
| **Der Abschluss jeder Runde** | Jede Runde endet mit einem Urteil: ✅ gelöst und verifiziert, ❓ eine konkrete Frage mit ihren Optionen, ⏳ etwas, das dauert und später noch einmal angesehen werden muss, 🆘 er kommt nicht weiter. | Du siehst auf einen Blick, was an dir liegt: Die ✅ liest du, wann du willst; die ❓ sind die Befehle, die auf deine Unterschrift warten. |

### Was als Vorbereiten zählt

Vorbereiten ist alles, was **von außen nicht zu sehen ist und sich wegwerfen lässt**: lesen, bauen, rechnen, in einen Branch oder einen Entwurf schreiben, simulieren, auf dem Papier durchspielen. Hinterlässt eine Aktion draußen eine Spur (eine gesendete Mail, eine in der Cloud angelegte Ressource, eine Order am Markt, ein DNS-Eintrag), dann ist es Handeln, auch wenn es klein ist, und es hat seine Stufe.

## So setzt du es um

1. **Liste auf, was in deinem System unumkehrbar ist:** welche Knoten, welche Konten, welche Aktionen. Das ist Stufe 3; was er nie tun darf, ist Stufe 4.
2. **Schreibe die Stufen in die Policy des Agenten**, mit Beispielen aus deinem System, nicht allgemeinen. Setze nach oben, was er ohne Rückfrage tut; sonst fragt er zu viel.
3. **Setze Leitplanken** an die häufigsten Befehle der Stufe 3 und **nimm ihm die Schlüssel** der Stufe 4 weg. Die Zugangsdaten für das Tabu liegen dort, wo nur du hinkommst.
4. **Lege das Format für Abschluss und Befehl fest, Diagramm inklusive.** Ein Befehl ohne Diagramm geht ungelesen zurück. Mit einer Vorlage kostet es so viel, zehn Befehle zu prüfen, wie einen. Jeder Befehl soll sagen, wann er nicht mehr gilt, und der Agent soll das prüfen, bevor er ihn ausführt.
5. **Überprüfe die Stufen anhand von Daten.** Wenn du eine Klasse von Befehlen immer unverändert unterschreibst, rutscht sie vielleicht eine Stufe tiefer. Wenn sich ein ✅ als nicht gelöst herausstellt, steigt diese Klasse eine Stufe auf.

## Risiken und Schutzmaßnahmen

| Risiko | Was passiert | Schutzmaßnahme |
| --- | --- | --- |
| **Unterschreiben ohne zu lesen** | Hundert perfekte Befehle, und den hundertersten unterschreibst du aus Gewohnheit. | Wenige Befehle, weil die Stufen 0–2 nicht über dich laufen; kurze, mit dem, was sich ändert und was unklar ist, ganz oben. |
| **Eine falsch gesetzte Stufe** | Etwas, das umkehrbar schien, war es nicht (eine Datenmigration, eine Mail, die beim Neustart rausgeht). | Im Zweifel die höhere Stufe; und jedes ✅ berichtet, was sich geändert hat, damit der Fehler früh auffällt. |
| **Abgelaufener Befehl** | Er wurde gegen einen Zustand vorbereitet, der nicht mehr der aktuelle ist. | Das Feld `GILT WENN`, das der Agent prüft, bevor er handelt. |
| **Die Leitplanke umgehen** | Der Agent erreicht mit einem Skript, was das Werkzeug ihm sperrt. | Die Policy verbietet es, und die Leitplanke macht es sichtbar; was man sich nicht leisten kann, liegt ohne Schlüssel in Stufe 4. |
| **Eine Hintertür** | Der Agent findet die Zugangsdaten in einer Datei, einer Umgebungsvariable oder einer History. | Die Schlüssel außerhalb seiner Maschine; und wenn du wissen willst, ob er sie sucht, ein [Honigschlüssel](llaves-de-miel.md) dort, wo er nicht hinschauen sollte. |
| **Verkümmern** | Du unterschreibst nur noch, und eines Tages kannst du nicht mehr beurteilen, was du unterschreibst. | Der Befehl erklärt das Warum; bereite ab und zu selbst einen vor und vergleiche ihn mit seinem. |

## Die grundlegende Spannung

Die Ausführung zu delegieren ist bequem, bis zu dem Tag, an dem etwas schiefgeht und niemand es entschieden hat. Nichts zu delegieren ist sicher, aber langsam. Der Kriegssekretär zieht die Linie dort, wo es zählt: Der Agent erledigt allein, was sich rückgängig machen lässt, und das ist fast alles, und bringt dir fertig formuliert, was nicht, damit du diesen Teil behältst und mit ihm die Verantwortung.

## Siehe auch

- [Motivationsumkehr](../motivacion/inversion-de-motivacion.md): dieselbe Idee zum Lernen; die KI bereitet vor, aber die Fähigkeit zu handeln bleibt deine.
- [Kostenverfolgung](seguimiento-de-costes.md): Jeder Commit des Agenten trägt seine Kosten; so weißt du, was es kostet, dass er allein erledigt.
- [Honigschlüssel](llaves-de-miel.md): Sie wachen darüber, dass die Schlüssel der Stufe 4 weiter nirgendwo hinkommen.
- [Zweck vor Persönlichkeit](proposito-sobre-personalidad.md): Ein Benutzer pro Zweck macht es leichter, dass der, der vorbereitet, nicht die Schlüssel dessen hat, der ausführt.

---

© 2026 Silvio Macías Sánchez. Alle Rechte vorbehalten. Frei für Forschung und Lehre ohne Gewinnabsicht unter Nennung des Autors; für die kommerzielle Nutzung schreib mir an silvio.macias.sanchez@abstract.bike oder info@abstractarchitectures.ltd. Siehe [COPYRIGHT.md](../COPYRIGHT.md).
