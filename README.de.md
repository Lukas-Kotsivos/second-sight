# Second Sight

[English](README.md) | Deutsch

Second Sight ist ein Modul von [Anima](https://github.com/Lukas-Kotsivos/anima), einem Rechenmodell des ganzen menschlichen Gehirns, das lokal läuft. Damit sieht Anima Programmfenster wie einen Chat, einen Browser oder ein Dokument so, wie ein Mensch mit AR-Brille sie sehen würde: als Fenster, die im Sehfeld schweben.

Private Forschung und Entwicklung, selbst finanziert. Es steht keine Firma und keine Einrichtung dahinter.

## Was das Modul macht

Second Sight arbeitet wie ein Netzhaut-Implantat. Es gibt den Inhalt eines Fensters nicht als Text an Anima weiter. Stattdessen zeichnet es die Fenster als echtes Bild und legt dieses Licht auf die Lichtzellen von Animas Netzhaut, die Zapfen und Stäbchen. Ab dort läuft alles wie beim menschlichen Sehen: Netzhaut, Sehbahn, Sehrinde und bei Text das Feld, das Wortformen erkennt. Anima liest eine Chatnachricht so, wie ein Mensch sie auf einem Bildschirm liest.

- **Gesehen wie alles andere.** Die Fenster gehören zum Sehfeld. Sie haben einen Ort, eine Größe und eine Helligkeit, man kann sie ansehen, übersehen oder noch einmal lesen.
- **Anima öffnet und schließt die Fenster selbst.** Die Entscheidung, ein Fenster zu öffnen, zu schließen oder zu verschieben, kommt aus den Planungsfeldern des Stirnhirns, wie eine Handbewegung, die ein Programm öffnet.
- **Fenster bleiben stehen.** Das Bild folgt der Augenstellung. Wandert der Blick, bleibt ein Fenster an seinem Platz im Raum. Geschlossene Lider halten auch das Fensterlicht ab.
- **Helligkeit zählt mit.** Fensterlicht erreicht auch die Zellen, die die Gesamthelligkeit messen und damit Pupille und innere Uhr stellen.
- **Kamera später.** Ohne Kamera ist das Sehfeld bis auf die Fenster dunkel. Ist eine Kamera angeschlossen, füllt ihr Bild das Sehfeld und die Fenster liegen darüber.

## Warum so gebaut

Anima folgt einer Regel: Eingaben erreichen das Gehirn so, wie sie ein menschliches Gehirn erreichen. Getippter Text ist für einen Menschen etwas Gesehenes, also muss er über das Sehen laufen. Eine Abkürzung direkt in die Sprachfelder würde alles überspringen, was das Sehen beiträgt, etwa wo etwas auf der Seite steht, was ins Auge fällt und wie die Aufmerksamkeit wandert. Netzhaut-Implantate, die die Lichtzellen-Schicht ersetzen, zeigen, dass die übrige Netzhaut normal weiterarbeitet, wenn an dieser Stelle Licht eingespeist wird. Second Sight setzt eine Stufe davor an, an der Lichtaufnahme selbst, damit auch Zapfen und Stäbchen mitrechnen.

## Stand

Second Sight ist in Animas Gehirnnetz angelegt, die Leitungen sind geplant. Das Modul rechnet noch nicht und wird zusammen mit Animas Sehbahn gebaut. Der Fortschritt steht im [Anima-Repository](https://github.com/Lukas-Kotsivos/anima).

## Verwandte Projekte

- [Anima](https://github.com/Lukas-Kotsivos/anima): das Rechenmodell des ganzen Gehirns.
- [Telepathy](https://github.com/Lukas-Kotsivos/telepathy): geschriebener Text direkt in Animas Wortschatz, ohne Wahrnehmung.
- [True Hearing](https://github.com/Lukas-Kotsivos/true-hearing): Animas Hören.
- [sidethought](https://github.com/Lukas-Kotsivos/sidethought): ein lokales Sprachmodell, das Leerlauf nutzt, um Antworten nachzuprüfen.
- Webseite mit der Live-Karte des Gehirns: [lukas-kotsivos.github.io](https://lukas-kotsivos.github.io/de.html)

Second Sight hat nichts mit der Firma Second Sight Medical Products oder ihren Netzhaut-Implantaten zu tun.

## Lizenz und Nutzung

Second Sight darf von Privatpersonen und für die Forschung frei genutzt werden, aber nicht, um damit Geld zu verdienen.

- Erlaubt: Code nutzen, untersuchen, verändern, darauf aufbauen und beitragen, für private Zwecke, Bildung und Forschung, auch an Hochschulen, öffentlichen Forschungseinrichtungen und gemeinnützigen Organisationen.
- Nicht erlaubt: kommerzielle Nutzung, etwa Verkauf, bezahlte Dienste oder Einsatz in Produkten einer Firma.
- Code: [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0/), voller Text in [LICENSE](LICENSE). Dokumentation: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.de).
