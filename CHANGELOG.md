# Änderungsprotokoll / Changelog

Alle Versionen von SpedHub. Server- und Client-Version stehen jeweils im ersten Punkt, wenn sich der Client geändert hat.

_All SpedHub releases (German)._

## 1.8.11 – 2026-12-20 – MDP: alle Zwischenstopps

- Client 1.7.45: Bei MDP-Touren (Multidrop-Plugin) mit mehreren Zwischenstopps werden jetzt alle Empfänger erfasst – mit Fracht, Gewicht und Erlös. Bisher stand nur das Endziel in der Tour.
- MDP: Auftrag zweimal angenommen, Spiel unterwegs neu gestartet oder Ablieferung nach Mitternacht – die Route wird trotzdem vollständig und mit richtigem Datum gewertet.

## 1.8.10 – 2026-12-19 – Bus-Saison-Events

- Neu: Bus-Saison-Events – eigene Events nur für Busunternehmen. Sie laufen parallel zu den Lkw-Events; Speditionen sehen sie nicht und Busunternehmen sehen die Lkw-Events nicht.
- Wie beim Lkw: bis zu 3 Aufgaben mit eigener Prämie, Bonus für alle Aufgaben mit Titel, Gemeinschaftsziel für alle Busunternehmen und eine Rangliste – sortiert nach bedienten Halten, damit nicht nur Kurzstrecken gewinnen.
- Statt Frachten zählen Ziele, Halte und Fahrqualität: Mindest-km, Mindestzahl Halte, alle Halte bedient, Pünktlichkeit in %, Mindest-Fahrkomfort sowie Start- und Zielstadt.
- Städte unterwegs auf drei Arten: eine davon reicht, alle müssen angefahren werden oder feste Route in genau dieser Reihenfolge (z. B. Hamburg → Köln → Düsseldorf, Zwischenhalte erlaubt). Wählbar sind nur Städte mit echter Bushaltestelle im Spiel; beim Anlegen zeigt SpedHub, ob die Route schon als Bus-Auftrag gefahren wurde.
- Gezählt werden nur Bus-Aufträge aus dem Spiel (Bus-DLC) mit echten Haltestellen. Zählt eine Tour nicht, steht in „Deine Event-Touren“ für jede Aufgabe genau, warum.
- Admin → Events: neuer Tab „Bus-Events“ mit Vorlagen fürs ganze Jahr (Ostern, Sommer, Oktoberfest, Halloween, Weihnachten, Silvester). Das Gemeinschaftsziel zählt je Event wahlweise bediente Halte oder Touren.
- Lkw-Events: In der Frachtauswahl stehen nur noch Frachten, die es im Spiel wirklich gibt (Grundspiel und DLCs laut Spieldateien) – alte Event-Frachten wie „Halloween Treats“ sind raus. Steht in einem Event noch eine solche Fracht, ist sie im Admin-Bereich mit ⚠ markiert und muss vor dem Speichern entfernt werden; Fahrer sehen sie nicht.
- Eigene Abzeichen-Namen: Bei selbst angelegten Events (Lkw und Bus) legst du im Admin-Bereich die Namen der Abzeichen fest – je Aufgabe, für alle Aufgaben (Spedition bzw. Busunternehmen und Fahrer) und fürs Gemeinschaftsziel. Leer = Standardname; das Symbol bleibt die Medaille.
- Event-Seite: Unter jedem Event stehen nur noch dessen eigene Abzeichen – geholte hell, offene blass. Die ganze Sammlung findest du im Profil.
- Portal: Busunternehmen sehen den Menüpunkt „Saison-Events“, sobald ein Bus-Event läuft.

## 1.8.9 – 2026-12-19 – Krypto: Ø-Kaufpreis (DCA)

- Mein Leben → Krypto: Bei jedem Coin, den du besitzt, steht jetzt dein Ø-Kaufpreis (DCA, inkl. Gebühren) – in der Liste und beim Coin, dazu wie viel Prozent der Kurs gerade über oder unter deinem Ø liegt.
- Beim Kaufen siehst du vorher, ob dieser Kauf über oder unter deinem Ø liegt und auf welchen Wert sich dein Ø dadurch ändert. Danke für die Idee aus der Community!

## 1.8.8 – 2026-12-19 – Straßenkarte im Dispatcher und in der Disposition

- Neu: Straßenkarte im Ingame-Dispatcher (Alt+D) – unter dem Auftrag siehst du die Route von der Start- zur Zielfirma mit Kilometern und ungefährer Fahrzeit.
- Läuft das Spiel, zeigt die Karte auch deine Position und gestrichelt die Leerfahrt zur Startfirma. Die Position frischt sich alle 30 Sekunden auf.
- Neu: Straßenkarte in der Disposition (Auftrag anlegen) – unter der Zusammenfassung, mit „Karte größer“. Mit gewähltem Fahrer erscheinen seine Position (live oder zuletzt bekannt) und die Leerfahrt zur Startfirma.
- Die Route kommt aus der SpedHub-Navigation und wird je Strecke nur einmal berechnet – das schont den Server.

## 1.8.7 – 2026-12-19 – Nur noch dunkles Design

- SpedHub gibt es nur noch im dunklen Design – im Portal, im Launcher und im Cockpit. Der helle Modus und die Umschalter dafür sind entfernt.
- Wer bisher „hell“ oder „wie System“ eingestellt hatte, sieht SpedHub automatisch dunkel – an den eigenen Einstellungen musst du nichts ändern.
- Dispatcher mit eigenem Auflieger: Eine Fracht wird nicht mehr abgelehnt, wenn sie laut Spieldateien auf deinen Aufbau passt – z. B. Stahlseile auf einer Schiebeplane (Krone Profiliner). Bisher reichte es schon, dass im Spielstand alle Angebote dafür auf einem anderen Aufbau standen.

## 1.8.6 – 2026-12-19 – MDP-Multidrop als eine Tour

- Touren mit dem Multidrop-Plugin MDP werden jetzt als EINE Tour mit allen Empfängern abgerechnet (Launcher 1.7.42): Zwischenstopps mit Stadt, Firma, Uhrzeit und Auszahlung stehen in der Halteliste.
- Die geplante Strecke enthält den Umweg über die Zwischenstopps – die Realwirtschaft bezahlt damit die ganze Route.
- Als Spielerlös gilt der Gesamtbetrag der Route laut MDP. Divisionsziele wie „Zustell-Marathon“ und „Multidrop-Tour“ zählen die Stopps mit.

## 1.8.5 – 2026-12-16 – Lager: Sammelfahrten einlagern, Ampel in den Qualitätsranglisten

- Büro → Lager: Eine Sammelfahrt aus dem FrachtKontor (mehrere Ladepunkte, Ziel ist die Lager-Stadt) wird jetzt Ware für Ware eingelagert – jede auf einem eigenen Lagerplatz, mit ihrem eigenen Gewicht. Bisher kam nur die erste Ware mit dem Gesamtgewicht ins Lager.
- In der Liste „Einlagern“ steht bei solchen Touren „Sammelfahrt · n Waren“. Sind weniger Plätze frei als Waren an Bord, sagt SpedHub das vorher.
- Qualitätsranglisten: Oben zeigt eine Ampel, ob deine Spieleinstellungen für Realismus und Qualität passen, und was du im Spiel einschalten musst. Die Ampel steht nur hier – nicht mehr auf der Startseite des Launchers.
- Launcher-Startseite: Die Kacheln der SpedHub-Konvoi-Server sind entfernt.

## 1.8.4 – 2026-12-16 – Qualitätsranglisten, Konvoi-Server entfernt

- Neu unter Ranglisten → Qualitätsranglisten: Qualität (SpedHub Quality Index), Sicherheit, Wirtschaft, Realismus und Zuverlässigkeit – für Fahrer und Speditionen, ETS2/ATS, Lkw/Bus, Monat, Saison und Gesamt. Die klassischen Ranglisten (Fairfahrer/Raser, Kilometer, Saisons) bleiben unverändert und sind weiter beim Öffnen gewählt.
- Gewertet wird Qualität statt Menge: Quoten je Tour und je Kilometer, keine Summen. Wenige Touren werden zum Durchschnitt hingezogen, Mindestmengen verhindern Zufallsplätze. Kleine Speditionen haben dieselben Chancen.
- Realismus und Qualität nur mit eingeschalteter Müdigkeitssimulation, eingeschalteten Verkehrsdelikten und eingeschalteter Kraftstoffsimulation (Optionen → Gameplay) – geprüft während der ganzen Tour (Launcher ab 1.7.40). Ohne diese Einstellungen zählt die Tour ganz normal überall, nur nicht in diesen beiden Listen.
- Speditionen zeigen eine Teilnahmequote (Anteil der Kilometer mit gültigen Einstellungen): ab 70 % volle Punkte, unter 40 % keine Platzierung. Wer nicht teilnehmen möchte, kann sich in „Meine Auswertung“ ab dem nächsten Monat abmelden.
- Meine Auswertung: Teilwerte, die Touren, die am meisten Punkte gekostet haben, Verlauf der letzten 6 Monate und die Simulationsprüfung der eigenen Touren.
- Launcher → Schnellzugriff: Die Kacheln „SpedHub ETS2 Konvoi“ und „SpedHub ATS Konvoi“ und die Anleitung „So fährst du im SpedHub Konvoi mit“ sind entfernt – die SpedHub-Konvoi-Server sind abgeschaltet. Ein Launcher-Update ist dafür nicht nötig.
- Administration → Einstellungen: Die Einstellungen der Konvoi-Server sind entfernt.
- Divisionen: Wochenaufgaben nur noch mit Frachten, die es im Spiel wirklich gibt. Frachten aus Mods (z. B. „Insulin“ aus einem Frachtmod) wurden bisher manchmal als Aufgabe gewählt, obwohl die meisten Fahrer sie gar nicht haben. Laufende Aufgaben mit so einer Fracht werden automatisch durch eine Sonderaufgabe ersetzt – erledigter Fortschritt bleibt.

## 1.8.3 – 2026-12-15 – Stückgut: Ladung wieder entfernen

- FrachtKontor → Stückgut: In der Tour-Übersicht rechts lässt sich jede Ladung mit dem Papierkorb wieder aus der Tour nehmen. Ihre Halte fallen weg, die Reihenfolge wird neu berechnet und das Angebot steht wieder links im Markt. Wird die letzte Ladung entfernt, wird die Tour nach Rückfrage verworfen.
- FrachtKontor → Stückgut: Neue Auswahl „Auflieger“ (Aufbau-Art) zeigt nur die passende Fracht. Dazu „Sortieren“: passend zuerst, Preis, Preis je km, Entfernung, Stellplätze oder kürzeste Strecke. Die Wahl wird gemerkt.
- Lkw und Auflieger zeigen jetzt überall den zugewiesenen Fahrer in Klammern – z. B. „FZ-020 · B MV 2279 (Anna)“, ohne Fahrer „(/)“. Gilt für FrachtKontor (Zuweisen, Auflieger-Liste), Disposition (neuer Auftrag), Finanzen (Kostenstellen) und alle Auswahlfelder. Ein Auflieger ohne eigenen Fahrer zeigt den Fahrer seiner Zugmaschine. Auch in der Werkstatt, in den Fuhrpark-Listen (Spalte Zugmaschine) und im Busunternehmen bei den Bussen.
- Bus-Touren: Im Fahrtenbuch steht jetzt „Miet-Bus“ statt „Miet-Lkw“, und in der Abrechnung der Tour „Bus-Miete“ bzw. „kein Abzug – eigener Bus“ statt Lkw-Miete. Gebucht wurde schon immer als Bus-Miete – nur die Anzeige war falsch.

## 1.8.2 – 2026-12-14 – Dispatcher wieder wie vorher

- Registrierung: Von einem Internetanschluss (IP-Adresse) lassen sich höchstens 2 neue Konten pro Tag anlegen – gegen massenhaft angelegte Wegwerf-Konten.
- Neue Konten können erst eine Firma gründen, wenn ihre E-Mail-Adresse bestätigt ist – oder 24 Stunden nach der Registrierung. Einer bestehenden Firma beitreten geht sofort. Die Bestätigungs-Mail kommt bei der Registrierung, unter Profil → Konto & Sicherheit lässt sie sich neu anfordern. Wer seine E-Mail-Adresse ändert, bestätigt die neue Adresse erneut.
- Administration → Benutzer & Firmen: neuer Reiter „Gleiche IP“ – Konten, die sich eine IP-Adresse teilen (Registrierung und Anmeldungen der letzten 30 Tage), stehen zusammen und lassen sich mit einem Klick alle sperren. Admins und das Team sind ausgenommen.
- Launcher 1.7.38: Der Ingame-Dispatcher läuft wieder wie vor 1.7.36 – nach dem Beenden des Spiels stellt SpedHub das Speicherformat wieder automatisch auf Text (empfohlen, standardmäßig an). Wer seit 1.7.36 Probleme beim Schreiben von Aufträgen hatte: Launcher aktualisieren, Spiel einmal beenden und neu starten – dann geht es wieder.
- Die Erkennung der HaulMP-Gliederzug-Touren und das ausgeblendete Overlay im Pausenmenü bleiben erhalten.

## 1.8.1 – 2026-12-12 – Leuchtende Firmenlogos überall

- Realwirtschaft – Fahrtenbuch: Die „Abrechnung (voraussichtlich)“ einer freien Fahrt, die noch in der Tourenprüfung wartet, zeigt jetzt den Realwirtschafts-Preis (höchstens 4,00 €/km bzw. 8,00 $/mi) mit Rechenweg. Bisher stand dort der Erlös laut Spiel – abgerechnet wurde aber immer schon der Realwirtschafts-Preis.
- Neugründung: Nach dem Auflösen einer Firma kann man erst nach 2 Tagen neu gründen, und höchstens 3 Gründungen in 30 Tagen. Darüber hinaus nur mit Freigabe durch SpedHub (Support-Ticket). Einer bestehenden Firma beitreten geht weiterhin jederzeit.
- Speditionswechsel: Wer innerhalb von 7 Tagen zweimal in eine andere Spedition gewechselt ist, ist danach 5 Tage für einen weiteren Wechsel gesperrt – oder SpedHub gibt ihn per Support-Ticket frei. Springer-Einsätze als Freelancer zählen nicht.
- Firmennamen brauchen jetzt mindestens 3 Buchstaben – Namen nur aus Zahlen oder einem wiederholten Zeichen („233“, „uuu“) gehen nicht mehr.
- Aufräumen: Selbst aufgelöste Firmen ohne eine einzige gelieferte Tour werden nach 24 Stunden automatisch endgültig gelöscht.
- Administration → Benutzer: neuer Knopf „Gründung/Wechsel“ – zeigt Gründungen und Wechsel des Kontos und gibt eine Neugründung oder einen Wechsel einmalig frei (7 Tage gültig). Wird eine Sperre ausgelöst, bekommen die Admins eine Meldung.
- Benachrichtigungen: Nach einem Firmenwechsel erscheint oben in der Glocke nicht mehr „1 neue bei <alte Firma> – Antippen, um dorthin zu wechseln“. Angezeigt werden nur noch Firmen, in denen man noch Mitglied ist.
- Realwirtschaft – Finanzen: Der Hinweis „Touren liegen über dem Höchstpreis“ prüft nur noch Touren seit dem Wechsel in die Realwirtschaft. Bisher erschienen nach dem Umstellen auch alle Touren aus dem Standard-Modus (dort galt der Spielerlös) als Verstoß.
- Casino: Neuer Knopf „Vollbild“ oben in der Casino-Leiste – gilt für alle Spiele (Poker, Blackjack, Uno, Spielautomaten und die 20 Spiele). Das Casino füllt dann den ganzen Bildschirm, der Banner verschwindet, die Leiste bleibt oben. Beenden mit „Vollbild beenden“ oder Esc.
- Casino – Sonntags-Jackpot: Die Jackpot-Seite aktualisiert sich jetzt selbst (in der Viertelstunde vor dem Start alle 5 Sekunden). Startet ein Jackpot, bei dem du eingecheckt bist, kommst du automatisch an den Tisch. Die Benachrichtigung „Der Jackpot startet!“ führt direkt an den Tisch statt in die Lobby.
- Discord-Meldung einer Lieferung: Umsatz, Auszahlung, Pro km und Gewinn zeigen jetzt, was die Spedition wirklich bekommt (Rechnung abzüglich Schaden/Verspätung) – bisher stand dort der Erlös laut Spiel, was in der Realwirtschaft viel zu hoch war. Weicht der Spielerlös ab, steht er in Klammern dahinter. Der Gewinn rechnet alle Buchungen zur Tour ein (Miete, Sprit, Bonus). Bonus „Sicherer Fahrer“ zeigt in der Realwirtschaft +10 %.
- Kaffeekasse: Das „Leuchtende Firmenlogo“ ist jetzt ein animierter Leucht-Rahmen – umlaufender Gold-Blau-Energiering, pulsierende Aura, Lichtstreif und kreisende Funken. Und es erscheint überall, wo euer Logo auftaucht: Ranglisten (Podest und Liste), Firmenliste, Seitenleiste. Bei „Bewegung reduzieren“ bleibt er ruhig.
- Administration → Gelöscht: Auch Busunternehmen, die ihr Inhaber selbst aufgelöst hat („Nur Busunternehmen auflösen“), lassen sich jetzt endgültig entfernen.
- Administration → Firmen: Neuer Knopf „Endgültig löschen“ bei archivierten Firmen (Bestätigung mit dem Firmennamen). Damit wird auch der Name für eine Neugründung frei.
- Administration → Firmen: Filter „Alle | Aktiv | Archiviert | Gesperrt“ mit Anzahl. Unter „Archiviert“ lassen sich alle angezeigten Firmen auf einmal endgültig löschen (Bestätigung ENTFERNEN).
- Lohn: Gelieferte Touren, die noch in der Tourenprüfung warten, werden in der Abrechnung und unter „Mein Lohn“ angezeigt („3 warten auf Freigabe“) – bisher stand dort ohne Erklärung 0 €.

## 1.8.0 – 2026-12-11 – Casino: 20 neue Spiele

- Mein Leben → Casino → Spiele (neu): 20 zusätzliche Spiele gegen das Casino – Brummi Roulette (europäisch), Brummi Baccarat, Brummi Dragon Tiger, Brummi Sic Bo, Truck Dice (Craps), Brummi Video Poker (Jacks or Better), Brummi Three Card Poker, Brummis Cargo Drop (Plinko), Brummis Gefahrgut (Mines), Brummis Crazy Wheel, Brummis Highway Crash, Brummis Coin Flip, Brummi Keno, Brummi Bingo und sechs neue Automaten: Brummis Hot Wheels, God of Trucks, Brummis Candy Truck, Brummis Gold Transport, Brummis Highway Legends und Brummis Heavy Haul.
- Alles wie gewohnt mit Spielgeld aus deinem Privatkonto – Einsatz wird abgebucht, Gewinne gehen direkt aufs Privatkonto. Keine zweite Währung, kein Echtgeld.
- Jedes Spiel hat seine Regeln, die Gewinntabelle und die Auszahlungsquote direkt im Spiel (ⓘ). Alle Quoten wurden mit mindestens einer Million Runden je Spiel nachgerechnet.
- Das Ergebnis bestimmt allein der Server. Jede Runde hat eine eigene Runden- und Transaktions-ID; doppelt gesendete Klicks oder ein Verbindungsabbruch buchen nie doppelt. Offene Runden (Video Poker, Gefahrgut, Freispiele, Truck Dice …) laufen nach dem Neuladen an derselben Stelle weiter.
- Grenzen: Höchsteinsatz und möglicher Höchstgewinn je Runde stellt die Verwaltung ein. Eine Runde startet nur, wenn der Casino-Topf den möglichen Gewinn decken kann. Tageslimit, Spielpause und Selbstsperre aus dem Spielerschutz gelten auch für die neuen Spiele.
- Lobby mit Kategorien (Tischspiele, Kartenspiele, Würfelspiele, Glücksräder, Zahlen und Ziehung, Schnelle Spiele, Automaten), Suche, Favoriten und deiner Bilanz je Spiel (heute, 7 und 30 Tage). Funktioniert auch auf dem Handy und im Cockpit.
- Verwaltung → Casino: neue Tabelle „Zusatzspiele“ mit Freigabe je Spiel, Grenzen und tatsächlicher Auszahlungsquote je Spiel. Neue Spiele sind bis zur Freigabe nur für die Verwaltung sichtbar.
- Kaffeekasse: Das gekaufte „Leuchtende Firmenlogo“ wird im Firmenprofil jetzt auch wirklich angezeigt. Der Leuchtring wurde bisher gesetzt, bevor die Seite fertig aufgebaut war, und ging dadurch verloren.
- Lager: Sammelladung. Im Bestand lassen sich jetzt mehrere Posten anhaken – auch verschiedene Waren – und zusammen ausliefern (höchstens 26 t und 10 Posten). Es entsteht ein gemeinsamer Auftrag im Ingame-Dispatcher (Alt+D); im Spiel steht die Kühlware bzw. die schwerste Ware auf dem Auflieger. Jeder Posten bekommt seinen Lagerbonus nach seiner eigenen Liegezeit, anteilig nach Gewicht am Frachterlös. Zusammenstellen darf jeder, der ausliefern darf. „Zurück ins Lager“ nimmt die ganze Sammelladung zurück.
- Disposition → Aufträge: neue Ansicht „Eigene | Automatische | Alle“ (Standard: Eigene, die Wahl wird gemerkt). Automatisch erzeugte Aufträge tragen ein „Auto“-Schild.
- Automatische Aufträge kann die Leitung jetzt selbst an- und ausschalten und die Anzahl offener Aufträge (0–10) festlegen – direkt über der Auftragsliste. Beim Ausschalten oder Verringern verschwinden überzählige, noch nicht übernommene automatische Aufträge sofort.
- Neue automatische Aufträge kommen nach und nach: höchstens 2 je Stunde statt bis zu 10 auf einmal.

## 1.7.37 – 2026-12-11 – Server schneller

- Telemetrie: Lenkzeiten und Positionen eines Pakets werden in einem Schreibvorgang gespeichert statt Zeile für Zeile. Das war der häufigste Grund für „SpedHub reagiert verzögert“.
- „Zuletzt gesehen“ wird gesammelt alle 30 Sekunden geschrieben statt bei jeder Anfrage.
- Divisionen: Passende Touren je Aufgabe (10 Minuten) und die Vorschau der nächsten Woche (30 Minuten) werden gemerkt statt bei jedem Abruf neu gesucht.
- Streamer-Bausteine: Der Ranglisten-Platz kommt aus einer alle 3 Minuten berechneten Rangliste statt bei jedem Abruf dreimal neu.

## 1.7.36 – 2026-12-10 – Zwei Inhaber je Spedition

- Zwei Inhaber je Spedition: Ein Inhaber kann unter Firma › Firmenprofil (oder im Team) ein Mitglied zum Mitinhaber machen – mit genau denselben Rechten. Höchstens zwei Inhaber.
- Ein Inhaber kann den anderen nicht entfernen oder sperren; der andere gibt selbst ab („Inhaberschaft abgeben“ → Geschäftsführer) oder verlässt die Firma. Verlassen und Konto löschen geht für einen Inhaber, solange der andere bleibt.
- Jeder der beiden Inhaber kann die Spedition allein auflösen, Sanierung beantragen und die Firma übertragen. Das automatische Aufräumen löscht einen inaktiven Inhaber, der andere führt dann allein weiter.
- Administration: Die Firmenliste zeigt beide Inhaber.

## 1.7.35 – 2026-12-10 – Karteileichen automatisch aufräumen

- Inaktive Konten und Speditionen werden automatisch aufgeräumt (einmal am Tag um 2 Uhr nachts): nach 30 Tagen Erinnerung (Mitteilung und E-Mail), nach 45 Tagen Archiv (Anmelden hebt es auf), nach 50, 55 und 59 Tagen letzte Warnungen per E-Mail, nach 60 Tagen endgültige Löschung. Gezählt wird ab dem 1. Dezember 2026.
- Ist der Inhaber einer noch aktiven Spedition betroffen, wird die Inhaberschaft automatisch an das ranghöchste aktive Mitglied übertragen (Geschäftsführer zuerst).
- Root Control Center › Inaktivität: Zeitplan, wer wann dran ist, Hauptschalter und „Nie löschen“-Ausnahmen. Vor jedem Löschlauf wird eine Sicherung gemacht.
- Datenschutzerklärung um die automatische Löschung ergänzt.
- FrachtKontor: Nach einer gelieferten Etappe ist die nächste sofort im Dispatcher – auch wenn die Tour noch in der Tour-Prüfung wartet. Abgerechnet wird jede Etappe wie bisher nach der Freigabe (die Leitung kann alle zusammen freigeben).
- Realwirtschaft-Prüfung: kein falscher Alarm mehr bei Aufträgen aus Frachtmarkt, FrachtKontor und Wirtschaft – geprüft werden nur freie Fahrten (höchstens 4,00 €/km bzw. 8,00 $/mi) und eigene Aufträge (SpedHub-Höchstpreis).
- Server schneller: Fahrtenbuch (Spalte „Ergebnis“) und die Realwirtschaft-Prüfung in den Finanzen suchen die Buchungen jetzt über Indizes statt die ganze Buchhaltung zu durchsuchen – sie haben den Server bis zu 7 Sekunden blockiert.
- Fehler behoben: Ein riesiges Sparziel (50 Billiarden €) ließ den monatlichen Fahrerleben-Lauf und einen Gehaltslauf abbrechen. Das Konto wird automatisch repariert, Sparziele sind auf 1 Mrd. € begrenzt, Geldbeträge allgemein auf 10 Billionen €.

## 1.7.34 – 2026-12-09 – Casino im SpedHub Cockpit

- Casino im SpedHub Cockpit: neue App „Casino“ auf dem Ingame-Bildschirm – Brummi Royal (Poker), Brummi Uno, Brummi Blackjack, die Automaten und der Sonntags-Jackpot, genau wie im Portal und mit demselben Privatkonto. Angemeldet wird automatisch über den Launcher.
- Die Casino-App lässt sich auch auf dem zweiten und dritten Bildschirm (Tablet) öffnen.
- Im Cockpit zeigt das Portal nur das Casino – ohne Seitenleiste und Kopfleiste, damit die Tische auf den Bildschirm im Lkw passen.

## 1.7.33 – 2026-12-09 – Finanzen verständlich, Kostenstellen je Fahrer

- Finanzen: Übersicht, Monatsbericht (PDF), Abschlüsse und Buchungsjournal rechnen jetzt überall gleich und nutzen dieselben Begriffe: Gewinn vor Steuer, Gewinnsteuer, Ergebnis nach Steuer. Gewinn und Verlust stehen in denselben Gruppen wie im Monatsbericht.
- Kostenstellen neu: Zeitraum (Monat oder Jahr) und Fahrer wählbar, jede Kostenstelle aufklappbar bis zur einzelnen Buchung – mit „Warum?“ in einfachen Worten und dem Rechenweg. Kosten ohne Fahrzeug oder Standort stehen unter „Firma allgemein“.
- Fahrer vergleichen: eingenommen, Kosten, Ergebnis gesamt und je km, Sprit, Schäden, Strafen und Abbrüche je Fahrer – mit Einstufung im Vergleich zum Durchschnitt der Spedition.
- Fahrtenbuch: neue Spalte „Ergebnis“ (was der Spedition von der Tour bleibt). In der Tour stehen alle Buchungen einzeln mit Begründung, gemeldete, noch nicht abgerechnete Schäden werden angezeigt.
- Realwirtschaft: Rechnungen zeigen „Frachtlohn Realwirtschaft“ mit Rechenweg statt „laut Spiel“. Neue Prüfliste für die Leitung: Touren, deren Frachterlös über dem Höchstsatz liegt.
- Buchungsjournal-Export (CSV): Summenzeile und ein deutlicher Hinweis, welche Filter gesetzt waren – der Dateiname nennt die Filter.
- Ausgeschiedene Mitarbeiter sowie verkaufte und ausgemusterte Lkw und Auflieger verschwinden ganz aus den Listen. Alte Touren und Buchungen behalten ihre Namen.
- Pinnwand: Benachrichtigungen und @-Vorschläge im dunklen Design wieder lesbar.
- Mod-Manager: Mods bis 10 GB und Link-Mods – Mods, die man nicht weitergeben darf, mit Beschreibung und Link zur Originalquelle.

## 1.7.32 – 2026-12-09 – Divisionen für ETS2, ATS und Mixed

- Divisionen je Spiel: jede Division lässt sich für ETS2 und für ATS einzeln freischalten. General Cargo ist in beiden Spielen kostenlos, Kurier, Begleitfahrzeug und Bus gibt es nur in ETS2.
- Umschalter ETS2 · ATS · Mixed in allen Divisionsbereichen: Division freischalten, Meine Divisionen, Division Aufgaben, Übersicht und Archiv. Stufe, Kilometer, erfüllte Aufgaben und der Schalter aktiv/deaktiviert gelten je Spiel.
- Mixed: jede Aufgabe gibt es als ETS2- und als ATS-Variante. Jeder Fahrer entscheidet, in welchem Spiel er sie fährt – beides zählt zusammen auf dieselbe Aufgabe.
- Echte ATS-Aufgaben: SpedHub kennt jetzt die ATS-Spielwelt aus dem Spiel – alle Bundesstaaten mit Städten, Firmen und Frachten (deutsche und englische Namen).
- Bestehende Divisionen sind jetzt die ETS2-Divisionen – Stufe, Kilometer und Mitglieder bleiben erhalten. Mitglieder gelten für beide Spiele.
- Die Aufgabe „Höchstens 2 Touren je Fahrer“ gibt es nicht mehr. Geplante bekommen eine andere Bedingung, bei laufenden zählt ab sofort jede Tour.
- Mod-Manager: Mods auch als .zip, .rar oder .7z hochladen – der Launcher entpackt sie beim Installieren.
- Firmenprotokoll ohne IP-Adressen (Datenschutz).

## 1.7.31 – 2026-12-08 – Mod-Manager

- Neu: Mod-Manager. Im Portal unter „Mods“ Mods für ETS2 und ATS entdecken, bewerten und kommentieren – „Im Launcher installieren“ schickt sie an deinen SpedHub-Launcher.
- Hochladen für alle: .scs- oder .zip-Mods bis 4 GB (abgebrochene Uploads lassen sich fortsetzen). Jede Mod wird von der Verwaltung geprüft und freigegeben. Archive mit Programmen (.exe, .dll …) werden abgelehnt; wer hochlädt, bestätigt die Rechte an der Mod.
- Launcher → Mods: alle Dateien im Mod-Ordner mit Version und Status, Aktivieren/Deaktivieren (Ordner „mod-deaktiviert“), Löschen in den Papierkorb, Updates einzeln oder „Alle Updates installieren“. Jede Datei wird per Prüfsumme (sha256) geprüft.
- Modpakete für Firmen und Konvois: die Leitung stellt Mods zusammen, jeder installiert die fehlenden mit einem Klick.
- Nach dem Start prüft der Launcher, ob es für deine Mods Updates gibt. Neue Mods einmal im Spiel unter Profil → Mod-Manager aktivieren.
- Server: weniger Last beim Zählen der Welt-Daten (Entfernungen, Aufträge) – das bremste den Server nach jedem Spielstart spürbar.

## 1.7.30 – 2026-12-08 – Cockpit nur auf dem Tablet

- SpedHub Cockpit: Neuer Schalter „Nur auf dem Tablet“ (Launcher → Cockpit → Einrichten → Steuerung). Dann erscheint das Cockpit nur auf Tablet oder Handy, der Bildschirm im LKW bleibt der normale – das Spiel zeichnet dort nichts, das spart Leistung (mehr FPS). Aus: wie bisher im LKW und auf dem Tablet.

## 1.7.29 – 2026-12-08 – Handy-Menü · Overlay-Editor · Leitstand-Meldungen

- Mein Leben → Glück und Casino: Beim Öffnen erscheint ein Hinweis zum Glücksspiel – auch mit Spielgeld kann es süchtig machen. Hilfe gibt es kostenlos und anonym bei www.check-dein-spiel.de. Auf Wunsch sperrt SpedHub dich dauerhaft für Casino und Glück: einfach im Hinweis „Dauerhafte Sperre beantragen“ oder ein Ticket an den Support.
- Handy und Android-App: Im Menü „Mehr“ öffnet ein Tipp auf einen Menüpunkt jetzt die richtige Seite – vorher sprang die App sofort zurück auf die Startseite.
- Overlay Studio: Widgets lassen sich auch im Modus „Live aus dem Spiel“ verschieben – vorher brach jeder Zug nach spätestens einer Sekunde ab.
- Overlay im Spiel: Im Bearbeiten-Modus (Alt+O) zieht man jetzt immer das ganze Overlay, egal wo man es anfasst. Einzelne Widgets ordnet man im Overlay Studio an.
- Leitstand: „Unfallreparaturen warten auf die Schadenregulierung“ erscheint nur noch, solange der Schaden wirklich offen ist. Werkstattaufträge zu Schäden, die es nicht mehr gibt, werden automatisch erledigt.
- Casino: Nach einer beendeten Partie gibt es bei allen Spielen „Nochmal spielen“ – gleicher Tisch neu, die Mitspieler setzen sich mit einem Klick dazu. Der Kontostand oben aktualisiert sich nach jeder Blackjack-Runde.
- Cockpit auf Tablet und Handy: Der Lkw-Bildschirm füllt das Gerät aus; oben schaltest du zwischen Lkw-Bildschirm und den Tablets um.

## 1.7.28 – 2026-12-07 – Casino (Poker, Blackjack, Uno) · OnlyTrucks · Sonderzahlungen an Fahrer · Kaffeekasse im Firmenbereich

- Mein Leben → Casino (neu, Brummi Edition): Brummi Royal (Texas Hold'em No Limit), Brummi Blackjack und Brummi Uno – mit den eigenen Brummi-Karten und -Tischen. Spielt gegen Fahrer aller Speditionen oder kostenlos gegen Computergegner in drei Stärken (Anfänger, Fortgeschritten, Profi). Öffentliche und private Tische, Passwort, Raumcode, Einladungen, Schnellspiel, Bereit-Knopf, Zugtimer, Tisch-Chat, Zuschauen, Wiederverbinden.
- Casino – Turniere und Geld: Bei Poker, Uno und Blackjack-Turnieren zahlen alle denselben Teilnahmebetrag, der Sieger bekommt den ganzen Topf – ohne Gebühr. Wer vor dem Start aufsteht, bekommt sein Geld zurück. Blackjack am Geldtisch zahlt aus dem Casino-Topf: Blackjack 3:2, Versicherung 2:1, Dealer hält auf Soft 17, sechs Decks. Ab 5.000 € Einsatz kommt eine Warnung. Alles ist Spielgeld vom Privatkonto – kein Echtgeld, keine Käufe, keine Auszahlung.
- Casino – Sonntags-Jackpot: Jeden Sonntag pro Spiel ein Jackpot zwischen 25.000 € und 150.000 € (Blackjack 18 Uhr, Uno 19 Uhr, Poker 20 Uhr). Kostenlos anmelden, 15 Minuten vorher einchecken, ab 5 Spielern geht es los. Der Sieger bekommt den ganzen Jackpot.
- Casino – fair und sicher: Gemischt wird nur auf dem Server mit kryptografischem Zufall, jeder Zug wird dort geprüft, niemand sieht fremde oder kommende Karten. Partien überstehen einen Server-Neustart; bei einem technischen Abbruch wird alles erstattet. Regelwerk für jedes Spiel auf Deutsch und Englisch, Bestenlisten nach Siegen, eigene Statistik und Spielhistorie.
- Casino – Spielerschutz: eigenes Tageslimit, Spielpause (24 Stunden, 7 oder 30 Tage) und freiwillige Sperre (30 Tage bis 1 Jahr), Töne und Animationen abschaltbar. Während einer Privatinsolvenz ist das Casino gesperrt.
- Mein Leben → OnlyTrucks (neu): eine eigene Creator-Plattform für eure virtuellen Trucks – eine augenzwinkernde Parodie, keine Erotik. Creator-Profil mit Profil- und Titelbild anlegen, Bilder hochladen (bis 10 je Beitrag), anderen folgen, liken, kommentieren und Favoriten speichern. Startseite mit eurem Feed, „Entdecken“ mit Suche, Filtern (ETS2/ATS, Marke, Kategorie, Hashtags), Creator der Woche und Truck der Woche.
- OnlyTrucks – Abos, Einzelkäufe, Trinkgeld: Creator legen einen Abo-Preis für 30 Tage fest (kostenlos bis 10.000 €) und bestimmen je Beitrag, wer ihn sieht: alle, nur Follower, nur Abonnenten, einzeln freischaltbar (bis 5.000 €) oder beides. Trinkgeld bis 10.000 € in 24 Stunden je Creator. Bezahlt wird nur mit Spielgeld vom Privatkonto – kein Echtgeld, keine Auszahlung, kein Minus. Von jeder Einnahme behält OnlyTrucks 10 % ein. Abos verlängern sich nur, wenn ihr das einschaltet und genug Guthaben da ist; bei einer Preiserhöhung erst nach eurer Zustimmung.
- OnlyTrucks – Nachrichten und Creator-Studio: private Nachrichten mit Bildern, Gelesen-Anzeige, Suche, Archiv, Blockieren und Melden. Creator können exklusive Bilder als bezahlte Nachricht anbieten – abgebucht wird erst, wenn der Empfänger sie freiwillig freischaltet. Das Creator-Studio zeigt Abonnenten, Follower, Aufrufe und Einnahmen mit Verlauf der letzten 30 Tage, dazu alle Buchungen mit Vorgangsnummer.
- OnlyTrucks – Extras: Truck-Garage mit eigener Seite je Truck, Wunschlisten, Geschenk-Abos, geplante Beiträge und Enthüllungen mit Countdown, angeheftete Beiträge, Ranglisten aus echten Daten, Fan-Abzeichen und Wettbewerbe mit Abstimmung und Preisgeld.
- OnlyTrucks – Schutz: Gesperrte Bilder liefert der Server nur an Berechtigte aus (ohne Abo oder Kauf gibt es nur ein verwischtes Mini-Bild). Aufnahmedaten (EXIF) werden beim Hochladen entfernt. Jede Zahlung hat eine Vorgangsnummer, ein Doppelklick bucht nicht doppelt. Melden, Blockieren und eine Verwaltung für das SpedHub-Team mit Sperren, Erstattungen und Protokoll. Während einer Privatinsolvenz sind Ausgaben bei OnlyTrucks gesperrt.
- Finanzen → Sonderzahlungen (neu): Die Leitung kann einem Fahrer jederzeit eine Sonderzahlung überweisen – Mitarbeiter wählen, Betrag und Grund eingeben, fertig. Die Firma bucht den Betrag sofort als Boni, der Fahrer bekommt ihn aufs Privatkonto. Wie beim Gehalt gehen 34 % pauschale Abzüge ab; ein deutlicher Hinweis zeigt vor dem Überweisen, wie viel beim Fahrer ankommt. Höchstens 150.000 € brutto je Fahrer und Monat, das Firmenkonto darf dabei nicht ins Minus rutschen.
- Finanzen → Kaffeekasse (neu im Firmenbereich): Die Kaffeekasse, in die eure Fahrer einzahlen, ist jetzt auch im Firmenbereich zu sehen – mit Stand, Spendern und Buchungen. Bisher gab es sie nur unter „Mein Leben“.
- Leitstand – Wartungsmeldung korrigiert: „Lkw brauchen eine Wartung“ zählt nur noch Lkw, bei denen wirklich eine Wartung fällig ist. Unfallreparaturen, die auf die Schadenregulierung warten, und von Hand geplante Werkstattaufträge stehen jetzt in eigenen Zeilen. Vorher blieben sie in der Wartungsmeldung stehen, obwohl die Lkw längst gewartet waren.

## 1.7.27 – 2026-12-04 – Haustiere zum Kümmern · Privatkredit und Insolvenz · Sanierung · LoadAnything · Krypto reagiert auf Spieler

- Mein Leben → Haustier (neu): Katze, Hund, Papagei und – neu und am teuersten – der Hai (25.000 €, 350 €/Monat) bekommen ein eigenes Pflegefenster. Füttern, Spielen, Pflegen und Schlafen mit eigenen Bildern und Animationen; Hunger, Laune, Energie und Sauberkeit sinken mit der Zeit. Jede Aktion bringt XP, dein Tier steigt im Level. Eigener Name möglich, dazu eine Rangliste aller Haustiere nach Level. Füttern 15 € und Pflegen 25 € (Hai 60 € und 80 €), Spielen gratis alle 30 Minuten. Geht es dem Tier schlecht, zählt es nicht mehr für die Lebensqualität. Wer sein Tier hungern lässt oder 7 Tage lang vernachlässigt, verliert es ans Tierheim (mit Warnung vorher, ohne Erstattung). Tiere aus dem Tierheim können andere Spieler für 80 % des Neupreises adoptieren – mit Name und Level, aber völlig geschwächt.
- Mein Leben → Kredit (neu): Privatkredit in fünf Stufen (5.000 € bis 100.000 €, 6 bis 36 Monate, 6 bis 15 % Zinsen) mit Bonitätsprüfung. Die Bonität (0 bis 100) ergibt sich aus Einkommen, Kontoführung, Kontoalter und Zahlungsmoral und wird mit Begründung angezeigt. Feste Monatsrate zum Monatsbeginn, höchstens 35 % des Nettogehalts, immer nur ein Kredit, vorzeitig ablösen ohne Aufschlag. Geplatzte Rate: 25 € Mahngebühr; nach drei in Folge wird der Kredit gekündigt. Dazu Privatinsolvenz als Ausweg: auf Antrag sofort, aber nur bei echter Überschuldung (60 Tage im Minus, Schulden über drei Nettogehältern), höchstens alle 6 Monate, mit 30 Tagen Rückschau auf verschenktes Geld. Besitz, Aktien und Coins werden verwertet (Haustiere, Sammelkarten und Profil-Shop bleiben), danach 90 Tage Wohlverhaltensphase mit 1.200 € Freibetrag je Gehalt – dann ist der Rest erlassen.
- Bank → Sanierung (neu): Der Ausweg für überschuldete Speditionen – die Firma bleibt bestehen. Antrag nur durch den Inhaber, läuft sofort an, wenn das Konto 60 Tage im Minus ist und die Schulden deutlich über dem Vermögen liegen; höchstens alle 6 Monate, mit 30 Tagen Rückschau auf überwiesenes Geld. Zwangsvollstreckung: alle Fahrzeuge und Auflieger bis auf einen Lkw werden verwertet, das Sparkonto wird aufgelöst. Daraus werden zuerst Darlehen anderer Speditionen bedient – was nicht reicht, ist für den Geldgeber verloren. Kredite der Hausbank und das restliche Minus werden erlassen. Danach 90 Tage Auflagen: kein neuer Kredit, kein Darlehen, Hinweis „in Sanierung“ am Firmenprofil.
- LoadAnything (Plugin von eronax) wird unterstützt: Aufträge aus dem LoadAnything-Markt erscheinen jetzt als normale Tour in SpedHub – mit Fracht, Start, Ziel, Kilometern, Gewicht und dem Erlös aus dem Plugin. Geliefert und abgebrochen werden erkannt, Aufträge mit mehreren Abladestellen (Multi-Drop) zählen als eine Tour mit dem Gesamterlös samt Bonus. Der Launcher liest dafür die Logdatei des Plugins mit; am Plugin selbst wird nichts verändert. Zur Sicherheit gilt: höchstens 120 € je Kilometer und mindestens 60 % der Strecke gefahren, sonst geht die Tour in die Prüfung.
- Sammelkarten-Markt übersichtlicher: Beim Verkaufen wählst du jetzt, wie viele gleiche Karten du auf einmal anbietest (vorbelegt sind alle doppelten). Im Markt stehen gleiche Angebote eines Anbieters zusammen in einer Kachel („12× verfügbar“) statt zwölfmal einzeln. Dazu Sortieren (günstig, teuer, neu, Kartennummer, Seltenheit) und eine Suche nach Karte, Nummer oder Anbieter. Eigene Angebote lassen sich einzeln oder alle auf einmal zurückziehen. Bis zu 60 offene Angebote je Fahrer.
- Mein Leben → Krypto: Die Kurse reagieren jetzt zusätzlich auf euch. Jeder Kauf hebt den Kurs, jeder Verkauf drückt ihn – beim kleinen HupeCoin deutlich, beim großen SpedCoin kaum. Abgerechnet wird zum Durchschnitt aus altem und neuem Kurs; „hochkaufen und sofort wieder verkaufen“ kostet deshalb nur Gebühren. Vor dem Handel siehst du, wie stark du den Kurs bewegst. Große Käufe und Verkäufe (ab 5 %) erscheinen als Schlagzeile, sehr große Aufträge müssen in Teilen gehandelt werden.

## 1.7.26 – 2026-12-04 – Gewinnsteuer 15 % laufend einbehalten · Sammelkarten · Mein Leben: Krypto, Aktien, Profil-Shop

- Finanzen – Gewinnsteuer 15 % statt 30 %, laufend einbehalten: Die Steuer wird nicht mehr als ein großer Betrag am Monatsende abgezogen. SpedHub behält sie sofort ein – bei jeder Tour 15 % vom Tour-Ergebnis (Erlös und Boni abzüglich der Kosten der Tour, nur bei Gewinn), bei Prämien und Boni 15 % vom Betrag. Beim Monatsabschluss wird nur noch verrechnet: Zu viel Einbehaltenes kommt als Gutschrift zurück, eine Nachzahlung gibt es nicht. Übergang: Touren vor diesem Update werden einmalig beim Dezember-Abschluss versteuert (15 %).
- Fahrtenbuch (Portal und Launcher): Jede Tour zeigt jetzt „Tour-Ergebnis“, „Gewinnsteuer 15 %“ und „Bleibt nach Steuer“.
- Finanzen → Übersicht: neuer Kasten „Gewinnsteuer – laufender Monat“ (Gewinn bisher, Steuer darauf, schon einbehalten, voraussichtliche Gutschrift) und „Monatsberichte (PDF)“ mit Monatsauswahl – auch ältere Monate. Der Bericht ist neu aufgebaut: Kontoverlauf vom Anfangs- zum Endstand, Steuer mit Rechenweg, Erträge und Aufwendungen in Gruppen mit Zwischensummen, Investitionen und Überweisungen einzeln. Stornierte Buchungen zählen nicht mehr mit.
- Tourenprüfung: Auffällige Touren (zum Beispiel ein Erlös weit über dem Auftragswert) kann die Spedition nicht mehr selbst abrechnen – nur ablehnen. Freigeben kann sie nur SpedHub; die Tour bleibt offen, bis SpedHub entschieden hat.
- Neu – Sammelkarten „SpedHub Collection Series 01“ (Mein Leben): 100 Karten in fünf Seltenheiten. Ein Päckchen kostet 500 € vom Privatkonto und enthält 3 zufällige Karten (Standard 80 %, Selten 15 %, Episch 4 %, Legendär 0,9 %, Limited Edition 0,1 % je Karte; doppelte sind möglich, jeder kann jede Karte ziehen). Mit Aufreiß-Animation, Album und Markt: Karten zu freien Preisen verkaufen (5 % Marktgebühr) oder Karte gegen Karte tauschen. Für 10, 50 und 100 verschiedene Karten gibt es Errungenschaften im Profil. Rein kosmetisch – kein Vorteil im Betrieb.
- Mein Leben (Spielerwünsche): Privatüberweisung an andere Fahrer, Kontoauszug je Monat mit Anfangs- und Endstand, neue Luxusgüter (Heimkino, Luxusuhr, Motorrad, Wohnmobil, Sportwagen, Motorboot) und Wohneigentum (Eigentumswohnung, eigenes Haus – dann fällt keine Miete mehr an).
- Sammelkarten: neues Set „SpedHub TCG Set 02 – Maskottchen Edition“ mit 100 Brummi-Karten (R, SR, SSR, UR, LEG). Im Kartenbereich oben zwischen „Series 01“ und „Set 02“ umschalten – jedes Set hat eigene Päckchen (500 €), ein eigenes Album und eigene Errungenschaften (10, 50, 100 Karten). Der Markt zeigt beide Sets, getauscht wird innerhalb eines Sets.
- Mein Leben → Aktien (Spielerwunsch): Aktien der SpedHub-Speditionen über das Privatkonto kaufen und verkaufen. Der Kurs wird einmal am Tag festgestellt: 5 € plus 1 € je 10.000 € Transporterlös der Spedition in den letzten 28 Tagen (stornierte Touren zählen nicht). 1 % Gebühr je Kauf und Verkauf, höchstens 10.000 Aktien je Spedition. Die Spedition selbst bekommt oder verliert dabei nichts.
- Mein Leben → Krypto (neu): fünf erfundene Coins – SpedCoin, DieselCoin, Asphalt, MautToken und HupeCoin – über das Privatkonto kaufen und verkaufen, auch in Bruchteilen (ab 50 €). Der Server würfelt alle 10 Minuten neue Kurse, dazu kommen ein paar Mal pro Woche Schlagzeilen mit Kurssprüngen. Verlauf über 24 Stunden und 7 Tage, eigener Bestand mit Gewinn/Verlust, Rangliste der größten Gewinner und Verlierer. 2 % Gebühr je Kauf und Verkauf (mindestens 5 €), höchstens 500.000 € Kurswert je Coin. Reines Spielgeld: Käufe der Spieler bewegen den Kurs nicht, die Spedition bekommt oder verliert nichts, und auf lange Sicht verlieren die Coins leicht an Wert.
- Bank (Spielerwunsch): Sparkonto der Spedition – Geld vom Geschäftskonto zurücklegen und jederzeit zurückholen, ohne Gebühr und ohne Zinsen. Zählt nicht zum Kontostand, ist weder Aufwand noch Ertrag.
- Büro → Lager (Spielerwunsch): Der Lagerbestand hat jetzt einen eigenen Reiter (Bestand, Einlagern, Ausliefern).
- Neues Navi (Spielerwünsche): Im Multiplayer (HaulMP, TruckersMP, Konvoi) erscheinen neben den Kollegen alle SpedHub-Fahrer auf demselben Server, mit Firmenkürzel. Bei Bus-Touren zeigt die untere Leiste den nächsten Halt und den Endhalt mit Kilometern.
- Ranglisten: gekaufte Rahmen und Titel aus dem Profil-Shop erscheinen auch dort.
- Mein Leben → Profil-Shop (neu): Rahmen ums Profilbild (auch animiert), Titel hinter dem Namen, Banner fürs Profil, Ausweis-Designs und Sticker-Pakete für Kommentare – sichtbar im Profil, an der Pinnwand und in der Fahrerliste. Dazu der Trophäenschrank: bis zu 6 Stücke aus Besitz und Sammelkarten im Profil ausstellen (3 Plätze frei, weitere je 25.000 €). Rein optisch.
- Pinnwand: Eigenen Beitrag über den Stern hervorheben – 2 Tage ganz oben anheften (15.000 €, jeder Fahrer einmal im Monat, immer nur ein Beitrag gleichzeitig) oder mit farbigem Rahmen versehen (1.000 €).
- Sammelkarten-Markt: Auktionen – Startpreis und Laufzeit (24 Stunden oder 3 Tage) festlegen, Gebote werden vom Privatkonto reserviert und beim Überbieten sofort zurückgebucht; ein Gebot in den letzten 5 Minuten verlängert um 5 Minuten. 5 % Marktgebühr vom Zuschlag.
- Mein Leben → Kaffeekasse (neu): Fahrer zahlen vom Privatkonto in die Kasse ihrer Spedition ein. Die Leitung kauft davon ein leuchtendes Logo, ein Banner fürs Firmenprofil oder eine Firmenfeier mit Urkunde für alle Mitglieder. Getrennt vom Firmenkonto, zählt nie als Umsatz oder Gewinn.
- Mein Leben neu sortiert: Reiter „Übersicht“, „Wohnen“, „Einkaufen“, „Sammelkarten“, „Glück“ und „Konto“ – die Kennzahlen stehen immer oben, der gewählte Reiter wird gemerkt.
- Mein Leben → Glück: Rubbellose zum Freirubbeln (20 €, drei gleiche Symbole gewinnen bis 10.000 €) und Wochenlotterie (Los 50 €, höchstens 20 je Woche; sonntags 20 Uhr gewinnt ein Los den Topf aus 80 % aller Einsätze).
- Mein Leben → Einkaufen: nach Gruppen sortiert, neu sind Einrichtung in drei Stufen, Haustiere (Katze, Hund, Papagei), Versicherungen (Hausrat, Handy, Zahn, Rechtsschutz) sowie Scheine und Kurse. Dazu passiert jetzt höchstens einmal im Monat etwas Unerwartetes (kaputte Waschmaschine, Zahnarzt, Steuerrückzahlung …) – mit der passenden Versicherung zahlst du nur 10 %.
- Sammelkarten: Karten verschenken (kostenlos an einen Benutzernamen) und veredeln – 5 doppelte Karten einer Nummer plus Gebühr (100 € bis 2.500 € je nach Seltenheit) lassen die Karte im Album dauerhaft glänzen. Album, Markt und Angebote sind einklappbar.
- Bus-Fenster (und Begleitfahrt-Fenster): liegt nur noch über dem Spiel. Ist das Spiel minimiert, ein anderes Programm vorne oder das Spiel beendet, verschwindet es vom Desktop und kommt zurück, sobald das Spiel wieder vorne ist.
- Overlay (Spielerwunsch): neuer Baustein „Frachtschaden“ (Overlay Studio → Auftrag) und Warnung ab 5 % Frachtschaden.
- Kurierfahrten im Lieferwagen (auch HaulMP): Eine Tour mit mehreren Stopps bleibt jetzt EINE Tour. Bisher wurde sie nach der ersten Zustellung als fertig abgeschlossen und jeder weitere Stopp als neue Fahrt gezählt. Erlös und Kilometer aller Stopps werden zusammengezählt; die Tour erscheint rund 20 Sekunden nach der letzten Zustellung als geliefert.

## 1.7.25 – 2026-11-30 – Multidrop als eine Tour · Tourenprüfung · Dispatcher: nur passende Frachten

- Multidrop (Mod von Gelex): Eine Multidrop-Route zählt jetzt als EINE Lkw-Tour mit Zwischenstopps – bisher entstand je Empfänger eine eigene Tour. Ziel ist der letzte Empfänger; Erlös und Erfahrungspunkte sind die Summe aller Etappen, die Strecke ist die der ganzen Route (vorher wurde sie mehrfach gezählt).
- Fahrtenbuch: In den Details einer Multidrop-Tour steht die Liste „Multidrop-Stopps“ mit Empfänger, Fracht, Ankunft und Verdienst je Stopp – im Launcher und im Portal.
- Dispatcher – eigener Auflieger: Frachten, die laut Spieldateien nicht auf den Aufbau deines Aufliegers passen, sind nicht mehr wählbar und werden beim Schreiben abgelehnt. Bisher konnten solche Aufträge geschrieben werden – im Spiel kamen dann 0 Tonnen und nur die Mindestvergütung heraus.
- Neu – Tourenprüfung (freiwillig): Unter Firma → Wirtschaftsmodus gibt es den Zusatz „Touren manuell abrechnen“. Mit Haken wird keine Tour mehr automatisch abgerechnet – jede gelieferte Tour wartet unter Büro → Tourenprüfung (erster Tab, mit Zähler), bis die Leitung sie abrechnet oder mit Begründung ablehnt; mehrere auf einmal abrechnen geht auch. Was 7 Tage ungeprüft bleibt, rechnet SpedHub automatisch ab; Freelancer sind ausgenommen. Gilt in beiden Wirtschaftsmodi, Recht: „Fahrten prüfen“.
- Hinweis: Als Multidrop erkannt werden Routen, die mit laufendem SpedHub-Launcher (ab 1.7.25) angenommen werden. Bereits gefahrene Etappen bleiben als Einzeltouren stehen.

## 1.7.24 – 2026-11-27 – Mehrere Bildschirme & Tablets · Tablet an der Windschutzscheibe · Bus-Tablet-Fix · Pinnwand-Bilder · Bus-Divisionen

- SpedHub Cockpit – Mehrere Bildschirme: bis zu 3 zusätzliche Tablets gleichzeitig, jedes ein eigener Bildschirm mit eigenem Home und eigenen Apps/Tabs (z. B. 3 Tablets mit 3 verschiedenen Tabs). Ein- und ausschalten im SpedHub Cockpit unter „Controls“; dazu eine Bildschirm-Auswahl, und der Mauszeiger bleibt auf dem gewählten Bildschirm.
- SpedHub Cockpit: Das Tablet lässt sich jetzt überall an der Windschutzscheibe anbringen (wie die Wimpel) – als Eck-Variante und am Armaturenbrett-Set.
- SpedHub Cockpit – Bus-Tablet-Fix: Das in der Werkstatt gekaufte Armaturenbrett-Tablet blieb in Bussen schwarz (Volvo 9700, MAN Lion’s Coach, Scania Touring u. a.). Jetzt zeigt es im Bus das volle Cockpit; der eingebaute Busbildschirm bleibt die normale Karte. Im Lkw unverändert.
- SpedHub Cockpit: Das Umschalten per Rechtsklick (Cockpit an die bzw. von der Scheibe) ist zuverlässiger – der Steuerkreis erscheint nur noch bei aktiver Bedienung.
- Pinnwand: Das 2. bis 5. Bild eines Beitrags wurde nicht angezeigt (nur das erste Bild war freigegeben) – jetzt werden alle Bilder eines Beitrags korrekt geladen.
- Divisionen (Bus): Die Aufgaben nutzen jetzt nur noch Städte mit echten Bushaltestellen – aus den Spielständen der Fahrer geprüft (Vanilla plus alle Karten-DLCs, ohne Karten-Mods). Keine Halte mehr in Städten ohne Haltestelle.
- Divisionen: Nachtschicht-Aufgaben (22–5 Uhr) wurden entfernt – sie kamen in fast jeder Division vor und wollte keiner fahren (laufende werden noch gewertet).
- Divisionen: Aufgaben mit 4,5 Sternen wurden entfernt; die Sterne-Ziele wurden angepasst.
- Admin: Bei jeder Spedition lässt sich jetzt der Inhaber ändern (neuer „Inhaber“-Knopf). Der bisherige Inhaber wird automatisch Geschäftsführer, mit Benachrichtigung und Eintrag im Prüfprotokoll.

## 1.7.23 – 2026-11-24 – Einrichtung stürzt nicht mehr ab · Sprachsteuerung nur mit dem Cockpit · Mikrofon wählbar · kein Störgeräusch · Pfeiltasten wieder frei

- SpedHub Cockpit: Die Einrichtung stürzt nicht mehr ab (Fehler „STATUS_BREAKPOINT“ beim Schritt „Wie schnell sollen die Karten entstehen?“). Auslöser war das neue Windows-WebView2 158 vom 19.11.: Es stürzte ab, wenn sich in der Vorschau der Einrichtung eine App mit Animation öffnete. Dort öffnen sich Apps jetzt ohne Übergangsanimation – im Lkw bleibt sie.
- SpedHub Cockpit: Stürzt die Anzeige des Programms ab (Fehler „STATUS_BREAKPOINT“, meist WebView2 oder Grafiktreiber), lädt sie sich von selbst neu. Passiert es wieder, startet sie beim nächsten Mal ohne Grafikbeschleunigung und zeigt statt der leeren Fehlerseite, was zu tun ist (u. a. WebView2 neu installieren).
- Das alte Cockpit-Fenster geht nie mehr auf – auch nicht ohne Einrichtung, über das Tray-Menü oder „Cockpit beim Start öffnen“. Ist das SpedHub Cockpit noch nicht eingerichtet oder ausgeschaltet, steht im Fenster, was zu tun ist. Das alte SpedHubNavi-Plugin wird nicht mehr gebraucht.
- Sprachsteuerung gehört jetzt ganz zum SpedHub Cockpit: Sie läuft nur, wenn das Ingame-Cockpit installiert und eingeschaltet ist und ein Gemini-Schlüssel hinterlegt ist. Ingame-Cockpit aus oder deinstalliert, Schlüssel gelöscht → Sprachsteuerung aus. Eigener An/Aus-Schalter unter Konten › Sprachsteuerung.
- Mikrofon wählbar: im Programm SpedHub Cockpit unter Konten › Sprachsteuerung, mit Pegel-Anzeige.
- Gemini-Stimme: Das Störgeräusch am Ende jedes Satzes ist weg – das Ende wird erkannt, Knacksen und Kratzen abgeschnitten und weich ausgeblendet, bei Ansagen und bei Antworten.
- „Hey Cockpit“ wird strenger erkannt: deutlich weniger Fehlauslöser durch Spielgeräusche oder Gespräche, und bei Geräuschen kein „Ich habe dich nicht verstanden“ mehr.
- Pfeiltasten: ← und → lenken wieder (sie wechselten Titel/Sender und wurden dem Spiel weggenommen). Titel/Sender weiter und zurück liegen jetzt auf Num * und Num / – frei änderbar unter Einstellungen › Tasten, auf Wunsch auch mit Interaktionstaste.

## 1.7.22 – 2026-11-24 – Gemini-Stimme ohne Kratzen

- Gemini-Stimme ohne Kratzen: Ansagen, Antworten und der Ton beim Zuhören laufen jetzt über eine dauerhaft offene Tonausgabe (wie die Gemini-Antworten selbst) – vorher öffnete und schloss der Windows-Player das Tongerät nach jedem Satz, das kratzte.

## 1.7.21 – 2026-11-24 – Sprachsteuerung mit Gemini wie ein Beifahrer · Cockpit am PC und Handy · Twitch

- SpedHub Cockpit (neu, Ingame): Neue Twitch-App mit Anmeldung unter „Konten“ und in der Einrichtung. TikTok scrollt jetzt mit dem Mausrad (im Feed ein Video pro Raste) und LIVEs laufen weiter, statt abzubrechen.
- Sprachsteuerung mit Google Gemini (wie bei Huxxi Roleplay): Du sprichst, Gemini versteht dich und antwortet mit Stimme – Navigation, Radio, Musik, Erinnerungen, Aufträge und Fragen zum Lkw. Einrichten im SpedHub Cockpit unter „Konten“ (oder in der Einrichtung): eigenen kostenlosen Gemini-API-Schlüssel einfügen, die Anleitung steht dabei. Mehrere Schlüssel werden bei vollem Kontingent automatisch gewechselt, die Verbindung baut sich nach Abbrüchen selbst neu auf. Sprechtaste einmal drücken oder „Hey Cockpit“ sagen. Ohne Schlüssel läuft alles wie bisher.
- Neues SpedHub Cockpit jetzt auch am PC und auf Tablet/Handy: „Am PC öffnen“ zeigt den Bildschirm aus dem Lkw als eigenes Fenster (z. B. auf dem 2. Monitor) – mit allen Apps, auch Spotify, TikTok und Twitch, bedienbar mit Maus, Mausrad und Tastatur, auch ohne laufendes Spiel. „Auf Tablet oder Handy öffnen“ zeigt dasselbe per QR-Code im Heimnetz, bedienbar per Finger (Tastatur über den ⌨-Knopf). Ist das neue Cockpit ausgeschaltet, kommt wie bisher das alte.
- Alles mit der Gemini-Stimme: Antworten, Erinnerungen und neu die Navi-Ansagen im neuen Cockpit (rund 20 s vor dem Abbiegen und „Jetzt …“ kurz davor, Kreisverkehr mit Ausfahrt, Ankunft) – in der Sprache des Cockpits, in der gewählten Gemini-Stimme. Beim Motorstart begrüßt dich das Cockpit, beim Motor aus verabschiedet es sich – dabei geht alle Musik aus (Radio, Spotify, YouTube, Apple Music, Player). Der Lautsprecher-Knopf auf der Karte schaltet die Navi-Ansagen ein und aus. Jeder Satz wird einmal von Gemini gesprochen und dann auf dem PC behalten. Gemini reagiert schneller: Das Weckwort erkennt jetzt das schnelle Sprachmodell, und Gemini antwortet ohne Nachdenkpause und merkt das Satzende früher.
- Sprachsteuerung navigiert jetzt im neuen SpedHub Cockpit („navigiere nach Hamburg“, „zur nächsten Tankstelle“, „Navigation beenden“, „zeig die Karte“) – die Route geht ans Navi des Spiels und die Karte öffnet sich im Lkw; das alte Cockpit-Fenster geht dabei nie mehr auf. Navi-Ansagen wiederholen sich nicht mehr, und die Gemini-Stimme wird am Satzende sanft ausgeblendet statt zu knacken.
- Sprachsteuerung deutlich schneller: Was das Cockpit selbst kann (Radio, Musik, Navi, Fragen zum Lkw …), führt es sofort aus, ohne auf Gemini zu warten – nur alles andere geht an Gemini, und zwar als Text statt noch einmal als Ton. Die Gemini-Stimme spricht klarer (in der Sprache des Cockpits), und Störgeräusche am Satzende werden abgeschnitten. Neu-Verbinden mit Gemini läuft still im Hintergrund.
- Neues Ingame-Cockpit: Das Spiel stürzt nicht mehr beim Zeichnen ab, wenn ein anderes Plugin (z. B. Huxxi's Roleplay) sich ebenfalls in die Bildausgabe einhängt – das Cockpit-Plugin hängt sich nicht mehr über die Umleitungen anderer Plugins drüber, sobald sein Bildschirm einmal lief.
- Sprachsteuerung mit Gemini wie RoadMate bei Huxxi: Gemini kennt jetzt alle Fahrdaten – Gang, Drehzahl, Motor, Licht, Wischer, Öl- und Wassertemperatur, Bremsluft, Warnleuchten, Verbrauch, AdBlue, Fracht-Schaden, Kilometerstand und Bußgelder (in ATS in Meilen, mph, Gallonen und °F).
- Neues Cockpit im Lkw: „Wo bin ich?“ mit nächster Stadt und Tankstellen, Rastplätzen, Werkstätten, Hotels und Händlern in der Nähe (Entfernung und Richtung), Orten auf der Route voraus und dem Wetter im Spiel; „Wie weit ist es nach München?“ mit Strecke, Fahrzeit, Ankunft und Städten unterwegs – ohne die Route zu ändern; „Bring mich zu einer Tankstelle in Hamburg“; „Gibt es eine Tankstelle auf meinem Weg?“ setzt sie als Zwischenstopp, das Ziel bleibt; „Wo muss ich als Nächstes hin?“ sagt die nächsten Abbiegungen.
- Gemini meldet sich von selbst (einstellbar: jede Meldung, ohne Spam oder still): Tank unter 15 % mit der nächsten Tankstelle auf der Route, Pause bald fällig, länger zu schnell, Bußgeld, Warnleuchten – und fragt bei Dunkelheit „Soll ich das Licht anmachen?“ bzw. bei Regen nach den Scheibenwischern (Antwort einfach „Ja“).
- „Mach das Licht an“, „Fernlicht an“, „Scheibenwischer an“: das Cockpit drückt deine Taste im Spiel (einstellbar unter Sprachsteuerung › Tasten im Spiel; nur wenn das Spielfenster vorn ist).
- Fragen aus dem Internet wie im alten Cockpit: Fußball, Nachrichten, echtes Wetter, Wissen, Preise und mehr; Stadt-Geschichte aus Wikipedia; Pannenhilfe-Gespräch bei einer Panne; wählbare Art zu reden (freundlich, locker, direkt).
- Anzeige oben im Cockpit, sobald „Hey Cockpit“ oder dein eigener Name erkannt ist: „Hört zu …“, „Denkt nach …“, „Schaut im Internet nach …“, „Schaut auf der Karte nach …“, „Spricht …“ oder was nicht geklappt hat – auch auf dem zweiten Monitor und dem Handy. Dazu ein kurzer Ton beim Zuhören (abschaltbar).
- Navigation per Sprache reagiert sofort (das Cockpit im Lkw wartet auf die Anfrage, statt jede Sekunde nachzufragen).

## 1.7.20 – 2026-11-23 – Pinnwand: bis zu 5 Bilder pro Beitrag · Ingame-Cockpit-Leiste

- Pinnwand: Bis zu 5 Fotos oder GIFs pro Beitrag – im Portal und im Launcher, mehrere auf einmal auswählen oder per Drag & Drop. Die Bilder erscheinen im Beitrag als Kacheln; ein Klick öffnet die Großansicht, darin blätterst du mit den Pfeilen, den Pfeiltasten oder per Wischen. Bei eigenen Beiträgen kannst du die Fotos nachträglich bearbeiten.
- Ingame-Cockpit: Passt nicht alles in die Leiste links (kleiner Navi-Bildschirm im Lkw, große Symbole), fallen zuerst die zusätzlichen Apps weg – Karte, Einstellungen (Zahnrad) und Start bleiben immer sichtbar. Vorher wurde die Leiste unten abgeschnitten und die Einstellungen waren nicht mehr erreichbar.

## 1.7.19 – 2026-11-23 – Öffentliche Konvois & Events aller Speditionen

- Konvois & Events: Unter der eigenen Liste stehen jetzt alle öffentlichen Konvois und Events der anderen Speditionen (und die Events der Partner-Speditionen) der nächsten 60 Tage – mit Spedition, Spiel, Treffpunkt, Strecke, Server und Teilnehmerzahl, filterbar nach ETS2/ATS.
- Konvois & Events: Mit „Ich bin dabei“ kannst du dich bei fremden öffentlichen Events anmelden – auch ohne Spedition. Der Veranstalter bekommt eine Benachrichtigung und sieht Gäste mit ihrer Spedition in der Teilnehmerliste.
- Konvois & Events: Die Sichtbarkeit „Öffentlich“ heißt jetzt „Öffentlich (alle SpedHub-Fahrer)“.

## 1.7.18 – 2026-11-22 – Autopilot (ETS2LA) im Anti-Cheat, Bilder und Logs im Support, Hashtags auf der Pinnwand, wartende Touren abbrechen

- Anti-Cheat: Autopilot (ETS2LA) wird erkannt. Ist das Plugin im Spiel geladen, zählt keine Tour dieser Spielsitzung – kein Geld, keine Rangliste, kein Event. Im Spiel und im Launcher kommt einmal je Spielstart der Hinweis „Na, keine Lust zu fahren?“.
- Anti-Cheat (Admin): neuer Reiter „Autopilot“ mit allen Fahrern, Speditionen und Touren, bei denen ETS2LA erkannt wurde.
- Support: Bis zu 5 Bilder je Nachricht anhängen – im Launcher per Knopf, Strg+V oder Hineinziehen, im Portal per Knopf. Die Bilder werden vorher verkleinert.
- Support: „Logs mitsenden“ packt mit einem Klick Launcher-Protokoll, Spiel-Logs von ETS2 und ATS sowie Plugin-, Spiel- und Systeminfos in eine Zip – ohne Anmeldedaten, der Benutzername wird ersetzt. Auch nachträglich mit „Logs senden“.
- Support im Portal: „Logs aus dem Launcher senden“ – der Launcher schickt sie dann von selbst. Das Support-Team kann Logs anfordern; der Launcher fragt kurz nach und schickt sie mit einem Klick.
- Support-Team: Bilder im Ticket ansehen, Log-Pakete herunterladen. Anhänge werden 30 Tage nach dem Schließen des Tickets gelöscht.
- Pinnwand: #Hashtags werden klickbar und zeigen alle Beiträge mit diesem Hashtag. Oben stehen die beliebtesten Hashtags der letzten 7 Tage, beim Tippen von # kommen Vorschläge. Höchstens 10 Hashtags je Beitrag.
- Startseite: Ist der Auftrag im Spiel gerade nicht aktiv (anderer Spielstand, anderes Profil, im Spiel verworfen), zeigt der Fracht-Kasten „Wartet auf Fortsetzung“ mit Erklärung und dem Knopf „Tour abbrechen“.
- Behoben: Im Fracht-Kasten fehlte seit 1.7.17 die Reststrecke („– km“).
- Events: Wer gerade im Busunternehmen steht, sieht bei den Saison-Events wieder die Zahlen seiner Spedition statt 0.

## 1.7.17 – 2026-11-22 – Fahrstil-Note, Unfallerkennung, Kippwarnung, Pedale im Overlay, gefahrene Strecke, Reichweite wie im Cockpit (Plugin 1.5.0)

- Telemetrie-Plugin 1.5.0: liest jetzt auch Beschleunigung, Gas/Bremse/Kupplung/Lenkung, Räder und Untergrund, alle Auflieger, AdBlue-Verbrauch und die Reichweite aus dem Cockpit. Der Launcher spielt das neue Plugin beim nächsten Start von selbst ein – danach das Spiel einmal neu starten.
- Fahrstil-Note je Tour (1,0 sehr sanft bis 6,0 sehr ruppig): Vollbremsungen, zu schnelle Kurven, ruckartiges Anfahren, Vollgas-Anteil, Unfälle, Kippgefahr und Blinker. Steht im Fahrtenbuch (Launcher und Portal).
- Unfallerkennung: Ein harter Aufprall mit neuem Schaden steht als Unfall im Fahrtenbuch (Tempo, Stärke, Schaden, Uhrzeit) – im Spiel kommt der Hinweis „Unfall erkannt“.
- Kippwarnung im Overlay: bei starker Seitenneigung oder wenn Räder abheben („Kippgefahr!“).
- Blinker-Quote: Abbiegen und Spurwechsel mit und ohne Blinker werden gezählt.
- Untergrund: Asphalt, Schotter, Erde, Gras … live im Overlay und als Anteil je Tour im Fahrtenbuch.
- Neue Overlay-Angaben: Fahrstil-Note, Vollbremsungen, Kurven zu schnell, ruckartig angefahren, Vollgas-Anteil, Unfälle, Blinker gesetzt, Untergrund, abseits von Asphalt, Liftachse, AdBlue, Ø AdBlue, Schaden je Auflieger (Doppel- und Dreifachkombi), Knickwinkel – alle einzeln ein- und ausschaltbar.
- Neuer Overlay-Baustein „Pedale und Lenkung“ für Streamer: Balken für Kupplung, Bremse und Gas, Lenkrad und Gang – flüssig bis 10× pro Sekunde.
- Fahrtenbuch: „selbst eingeparkt“ oder „automatisch geparkt (Spiel)“ bei jeder gelieferten Tour.
- Overlay: neue Angaben Gefahrene Strecke (ab Tourstart), Gesamtstrecke der Tour und Fortschritt in Prozent.
- Overlay: Die Reichweite stimmt jetzt – sie kommt aus dem Cockpit des Spiels (vorher aus dem Durchschnittsverbrauch, der oft viel zu niedrig war).
- Bus-Fenster: Bei Bus-Aufträgen aus dem Spiel steht unter „Nächster Halt“ wieder der nächste Zwischenhalt – vorher sprang die Anzeige nach jeder Übertragung auf die Endhaltestelle.

## 1.7.16 – 2026-11-22 – Begleitfahrt-Fenster im Spiel, 500 m mit 10 s zum Heranfahren, Formen für Bus- und Begleitfahrt-Fenster

- Neues Begleitfahrt-Fenster im Spiel: öffnet sich, sobald der Absicherungsdienst läuft (Alt+D → Begleitfahrzeug). Es zeigt, wen du begleitest, Strecke, Abstand live (grün = zählt), gemeinsame Kilometer mit Balken bis 50 km, den Zustand und den voraussichtlichen Betrag für die Spedition.
- Neues Fenster „Begleitet von“ für den Fahrer des Schwertransports: wer ihn gerade absichert und wie weit der Begleiter weg ist.
- Begleitfahrt: Gezählt wird jetzt bis 500 m Abstand. Fällt der Begleiter zurück, hat er 10 Sekunden Zeit, wieder heranzufahren – das Fenster zählt die Sekunden herunter.
- Overlay Studio → neuer Tab „Begleitfahrt-Fenster“: beide Fenster einzeln an- und ausschalten, Form, Design, Farben, Durchsichtigkeit, Größe, Ecken und jede Angabe einzeln.
- Bus-Fenster und Begleitfahrt-Fenster gibt es jetzt in fünf Formen: Kasten, Minimal, Leiste oben, Leiste unten und Seitenpanel – mit Vorschau genau wie im Spiel.
- Alle diese Fenster lassen sich mit Alt+O frei verschieben; die Position wird je Fenster und Form gespeichert.

## 1.7.15 – 2026-11-22 – Begleitfahrten im Fahrtenbuch, Abstand bis 1 km

- Begleitfahrten stehen jetzt im Fahrtenbuch – im Launcher und im Portal: beim Begleiter „Begleitfahrt für …“ mit Fracht und Strecke, beim Schwertransport „Begleitet von …“. Dazu die gemeinsamen Kilometer und der Status: läuft, bezahlt (mit Betrag) oder zählt nicht (mit Grund).
- Begleitfahrt: Der Begleiter darf jetzt bis zu 1 km vor oder hinter dem Schwertransport fahren (vorher etwa 300 m).
- Alt+D → Begleitfahrzeug zeigt den Abstand jetzt so, wie man ihn im Spiel sieht (Meter), und sagt, ab wann es zählt.
- Schwerlast-Frachten wie Windkraftwerksturm und -gondel, Transformator, Lokomotive, Mobilkran oder Yacht werden sicher als Schwertransport erkannt – auch wenn der Auflieger-Name nicht übertragen wird.
- Mit gestartetem Absicherungsdienst heißt die Fahrt im Van jetzt „Begleitfahrt“ statt „Freie Fahrt“ – im Fahrtenbuch und bei Kollegen unterwegs, mit dem begleiteten Fahrer, Ziel und Fracht des Schwertransports.
- Freie Fahrten zeigen keine Tempo-Wertung mehr (vorher stand dort „Fairfahrer-Tour, Grenze 100 km/h“ – auch im Lieferwagen).

## 1.7.14 – 2026-11-21 – Begleitfahrten nur mit Absicherungsdienst, Raser-Wertung für Lieferwagen, alle im Spiel bei „Kollegen unterwegs“

- Begleitfahrten zum Schwertransport zählen nur noch mit gestartetem Absicherungsdienst (Alt+D → Begleitfahrzeug) – und nur für genau den gewählten Transport. Zufällig daneben fahren bringt kein Geld.
- Mit gestartetem Absicherungsdienst erfasst der Launcher die Fahrt ohne Auftrag immer, auch wenn „Freie Fahrten aufzeichnen“ aus ist.
- Kurierfahrten im Lieferwagen werden jetzt in Fairfahrer und Raser gewertet: Raser ab 131 km/h in der Realwirtschaft, ab 140 km/h bei SpedHub Standard – mit dem 10-Sekunden-Warner wie beim Lkw.
- Der Warner im Spiel nennt jetzt die richtige Grenze (Lkw, Bus oder Lieferwagen).
- Kollegen unterwegs (Launcher und Portal): Jeder, der das Spiel gestartet hat, steht jetzt in der Liste – auch im Menü, im Stand oder ohne erfasste Fahrt. Ohne Fahrt stehen Fracht, Strecke, Fortschritt und Ankunft auf „–“, darunter der Status (z. B. Im Menü). Oben steht, wie viele im Spiel sind und wie viele fahren.

## 1.7.13 – 2026-11-21 – Begleitfahrten zum Schwertransport werden wieder bezahlt

- Begleitfahrt im Lieferwagen (HaulMP-Vans): Der Launcher erfasst die Fahrt ohne Auftrag jetzt immer als freie Fahrt – auch wenn „Freie Fahrten aufzeichnen“ ausgeschaltet ist. Vorher gab es dann keine Fahrt, an der die Begleitung zählen konnte, und die Spedition des Begleiters bekam nichts.
- Läuft der Absicherungsdienst (Alt+D → Begleitfahrzeug), zählt die freie Fahrt ebenfalls immer.
- Bezahlt wird wie bisher: ab 50 km gemeinsamer Strecke, höchstens zwei Begleiter, Standard 50 % / Realwirtschaft 30 % vom Frachterlös anteilig – für die eigene Spedition und Partner.

## 1.7.12 – 2026-11-21 – Auflieger: „An Zugmaschine“, freie Fahrten mit Auflieger, Hinweis bei nicht erkanntem Auflieger

- Auflieger, die fest an einer Zugmaschine hängen, stehen im Fuhrpark und im FrachtKontor jetzt auf „An Zugmaschine“ (mit Nummer) statt auf „Verfügbar“. Während einer Tour stehen sie wie bisher auf „Im Einsatz“. Der Filter „Verfügbar“ zeigt nur noch freie Auflieger.
- Disposition und FrachtKontor: Einen Auflieger, der an einer anderen Zugmaschine hängt, kann man nicht mehr einplanen – SpedHub sagt, an welcher Zugmaschine er hängt.
- Freie Fahrt mit eigenem Auflieger (ohne Fracht, z. B. leer zur Ladestelle): Der Auflieger wird erkannt, steht auf „Im Einsatz“ und bekommt Abnutzung für die gefahrenen Kilometer.
- Wird ein eigener Auflieger nicht erkannt (Kennzeichen im Spiel passt nicht zum Fuhrpark), steht bei der Tour ein Hinweis mit dem Kennzeichen aus dem Spiel und denen im Fuhrpark.

## 1.7.11 – 2026-11-21 – Neue Lkw-Divisionen: Langstrecke ab 1.500, 2.500 und 3.000 km

- Neu: drei Lkw-Divisionen für richtig lange Touren – „Langstrecke“ (ab 1.500 km), „Extrem-Langstrecke“ (ab 2.500 km) und „Ultra-Langstrecke“ (ab 3.000 km). Es zählt nur die Länge der Tour, Grenzen sind egal.
- Die Wochenaufgaben sind wie bei den anderen Divisionen aufgebaut und jede Woche zufällig: feste Fracht und Strecke, nur Fracht (Start und Ziel beliebig) oder nur Strecke – immer aus echten Frachtangeboten mit passender Länge. Bei Aufgaben ohne feste Strecke muss jede Tour mindestens die Länge der Division haben.
- Jede Aufgabe stammt aus einem echten Frachtangebot im Spiel: nur Frachten aus den Spieldateien, nur Städte und Firmen der Karte. Die benötigten DLCs stehen genau dabei – nach Start- und Zielstadt und Fracht.
- Weil lange Touren dauern, verlangen die Aufgaben weniger Lieferungen je Woche (ab 1.500 km etwa zwei Drittel, ab 2.500 km zwei Fünftel, ab 3.000 km ein Drittel – mindestens eine).

## 1.7.10 – 2026-11-21 – Personenverkehr: Bus-Touren aus dem Busunternehmen zählen, Events: gleiche Fracht zählt

- Behoben: In Speditionen mit eigenem Busunternehmen zählten die Bus-Touren der Busfahrer nicht für die Aufgaben der Division „Personenverkehr“ der Spedition. Die Linie wurde im Launcher zwar als „fährt“ angezeigt, nach der Ankunft blieb die Aufgabe aber offen – das galt für Linien und Bedingungen wie „Mindestens 8 Haltestellen“. Bus-Touren zählen jetzt dort, wo der Fahrer Mitglied der Division ist. Schon gefahrene Touren der laufenden Aufgaben werden einmal nachgewertet.
- Behoben: Aufträge innerhalb derselben Stadt (z. B. von einer Firma in Hannover zu einer anderen in Hannover) ließen sich nicht bearbeiten – beim Speichern, etwa zum Verlängern des Liefertermins, kam „Lade- und Entladeort sind identisch“. Gleiche Stadt ist jetzt erlaubt, solange Versender und Empfänger verschiedene Firmen sind.
- Behoben: Fahrten ohne Auftrag (freie Fahrt) kosteten die Spedition keinen Kraftstoff. Jetzt wird der Verbrauch wie bei jeder Tour abgerechnet (Verbrauch laut Spiel × Dieselpreis der Firma). Wer „Tankereignisse aus dem Spiel“ eingestellt hat, zahlt wie bisher jedes Tanken.
- Behoben: Ein Auflieger der Spedition stand im Fuhrpark weiter auf „Verfügbar“, während er gezogen wurde. Jetzt steht er während der Fahrt auf „Im Einsatz“ und danach wieder auf „Verfügbar“ (bei FrachtKontor-Fahrten auf „Reserviert“).
- Behoben: Manche Auflieger bekamen keine Abnutzung, obwohl sie gefahren wurden – wenn das Kennzeichen im Spiel nicht zum Fuhrpark passte. Ist der Auflieger im Auftrag festgelegt (Disposition oder FrachtKontor), verschleißt jetzt genau dieser.
- Behoben: Im Dispatcher und im Portal standen bei manchen Firmen fremde Namen (z. B. „DACHSER“, „Skoda“, „Equinor“) statt der Namen aus dem eigenen Spiel („Steinbruch“, „Scout“ …). Sie stammten aus dem Spiel eines anderen Fahrers mit Mods. Jetzt sieht jeder die Namen seines eigenen Spiels: ohne Mods die Namen aus dem Spiel, mit Mods die Namen aus seinen Mods – genau wie auf seiner Karte. Im Portal zeigt die Disposition an einen Fahrer dessen Namen; ohne Fahrer die Namen aus dem Spiel, Firmen nur aus Mods sind mit „(Mod)“ markiert.
- Behoben: Bei Saison-Events und eigenen Events zählte eine Fracht nur unter genau dem gewählten Schlüssel. Dieselbe Fracht gibt es im Spiel oft mehrfach (z. B. „Äpfel“ für verschiedene Auflieger) – jetzt zählt jede Fracht mit gleichem Namen. Lieferungen der laufenden Events werden einmal nachgewertet.

## 1.7.9 – 2026-11-20 – Eigene Events, Lkw und Auflieger in der Disposition, Tiefbett und Tieflader getrennt, DLC-Prüfung im Dispatcher, Event-Prämien in jedem Wirtschaftsmodus gleich

- Behoben: Bei Saison-Events (zum Beispiel den Weihnachtstouren) und bei Fahrer-Events bekam eine Spedition in der Realwirtschaft nur ein Zehntel der Prämie. Events zahlen jetzt in jedem Wirtschaftsmodus dieselbe Prämie – genau den Betrag, der beim Event steht.
- Nachzahlung: Wer in der Realwirtschaft schon Event-Aufgaben geschafft hat, bekommt den fehlenden Teil automatisch nachgebucht – die Spedition aufs Firmenkonto, die beteiligten Fahrer aufs eigene Konto, im selben Verhältnis wie bei der Auszahlung. Dazu kommt eine Benachrichtigung; die Buchungen tragen den Zusatz „Nachzahlung“.
- Neu: Eigene Events. Neben den Saison-Events zu den Feiertagen kann es jetzt jederzeit eigene SpedHub-Events geben – mit eigenem Namen, ein bis drei Aufgaben, eigenen Frachten, Start- und Zielstädten und Prämien. Sie laufen wie die Saison-Events (Event-Seite, Launcher, Rangliste, Abzeichen, Gemeinschaftsziel) und können auch gleichzeitig mit einem Saison-Event laufen – eine Tour zählt dann für beide.
- Neu: Bei Event-Aufgaben steht bei DLC-Frachten und DLC-Städten das DLC in Klammern, zum Beispiel „Betonträger (Heavy Cargo Pack)“. So siehst du sofort, ob du für eine Fracht oder ein Ziel ein DLC brauchst. Aufgaben können jetzt auch eine Startstadt haben und mehrere Städte zur Auswahl („Ziel Hamburg oder Rotterdam“).
- Behoben: Im FrachtKontor und im Ingame-Dispatcher hieß es oft „kommt im Spielstand des Fahrers vermutlich nicht vor (Karte/DLC)“, obwohl alles installiert war – auch Touren nach Island ließen sich deshalb kaum planen. SpedHub prüft jetzt anhand der Spieldaten, ob Start, Ziel oder Fracht zu einem DLC gehören, und vergleicht das mit den DLCs, die der Launcher im Spielordner findet. Fehlt wirklich etwas, steht das DLC beim Namen dabei.
- Neu: Unter „Auftrag disponieren“ legst du jetzt auch Lkw und Auflieger der Spedition fest. Wählst du einen Fahrer, werden sein Lkw und dessen fester Auflieger vorgeschlagen. Mit einem Auflieger der Spedition fährt der Fahrer im Spiel genau mit diesem, ohne Auswahl wie bisher mit einem Auflieger aus dem Frachtmarkt. Das Feld „Frachtpreis“ ist dort weg – der Preis kommt aus dem Spiel bzw. dem Wirtschaftsmodus der Spedition.
- Neu: Beim Zuweisen eines Auftrags im Portal wählst du den Auflieger der Spedition – der Fahrer fährt dann im Spiel genau mit diesem (eigener Auflieger, er muss angekuppelt sein). Auch bei „Ins Spiel senden“ lässt sich ein bestimmter Auflieger festlegen. Im Ingame-Dispatcher steht, welcher Auflieger vorgesehen ist, und ob der angekuppelte passt.
- Behoben: SpedHub unterscheidet jetzt Tiefbett und Tieflader – im Spiel sind das verschiedene Aufbauten mit eigenen Frachten. Gekaufte Tiefbett-Auflieger werden einmalig richtig eingeordnet, der angekuppelte Auflieger heißt im Dispatcher richtig, und Frachten, die auf beide passen, werden für beide angeboten. Das Containerchassis (Gooseneck) zählt als Container, nicht mehr als Tieflader.
- Administration: Der Bereich „Events“ ist leichter zu bedienen. Frachten und Städte wählt man aus Listen mit Suche (alles aus dem Spiel, Grundspiel und DLCs, keine Mod-Inhalte), Aufgaben klappen zu einer Zeile zusammen und die mögliche Gesamtprämie wird mitgerechnet.

## 1.7.8 – 2026-11-18 – SpedHub Life: Lizenzschlüssel für das Roleplay im Spiel

- Neu: Unter „Konto, Sicherheit & Geräte“ (Konto-Menü oben rechts) steht dein persönlicher Lizenzschlüssel für SpedHub Life, das Roleplay-Plugin im Spiel. Im Spiel öffnest du das Tablet (Tab), gehst auf Einstellungen und trägst den Schlüssel bei „SpedHub Life aktivieren“ ein.
- Mit „Neuen Schlüssel erzeugen“ machst du den alten ungültig, zum Beispiel wenn du ihn aus Versehen weitergegeben hast. Das Plugin bekommt beim Prüfen nur deinen Anzeigenamen und deine aktive Spedition.
- Der Launcher öffnet sich jetzt immer dort und so groß, wie du ihn zuletzt geschlossen hast – auch maximiert und auf dem zweiten Bildschirm. Ist dieser Bildschirm nicht mehr da, öffnet er sich in derselben Größe mittig.

## 1.7.7 – 2026-11-17 – Absicherungsdienst: Schwertransporte mit dem Lieferwagen begleiten

- Neu: Absicherungsdienst. Im Ingame-Dispatcher (Alt+D) gibt es den Tab „Begleitfahrzeug“: Dort stehen alle Schwer- und Spezialtransporte der eigenen Spedition und von Partnern, die gerade unterwegs sind. „Absicherungsdienst starten“ wählen, im Lieferwagen ohne Auftrag losfahren und dicht vor oder hinter dem Transport bleiben. Ein Spielstand ist nicht nötig. Im Launcher steht dann „Auftrag: Absicherungsdienst“ mit gemeinsam gefahrenen Kilometern und Abstand.
- Bezahlung: Liefert der Schwertransport gültig ab, bekommt die Spedition des Begleiters einen Anteil am Frachterlös – Standard 50 %, Realwirtschaft 30 %, anteilig nach gemeinsamer Strecke. Der Begleitete verliert nichts. Gezählt wird ab 50 km gemeinsamer Strecke, höchstens zwei Begleiter je Transport. Bricht der Transport ab, zählt die Begleitung nicht.
- Als Schwertransport gelten Spezialtransporte aus dem Spiel, Schwerlast- und Maschinen-Frachten sowie Tieflader und Schwerlast-Auflieger. Begleitungen erkennt SpedHub auch ohne Start über Alt+D, wenn ein Lieferwagen auf freier Fahrt dicht an einem Schwertransport der eigenen Spedition oder eines Partners fährt.
- Neue Division „Begleitfahrzeug“ mit vier Wochenaufgaben: Begleitschutz (jede Begleitfahrt), Begleit-Kilometer, Lange Begleitung (ab 250 km) und Von A bis Z (mindestens 80 % der Strecke). Alle jederzeit machbar.
- Die Fahrt-Ansicht zeigt, wen eine Fahrt abgesichert hat bzw. wer einen Schwertransport begleitet hat – mit Kilometern und Betrag. In den Finanzen steht der Anteil als „Begleitfahrten“.
- Personenverkehr: Der Hinweistext nennt jetzt den Bus-DLC statt TruckersMP.

## 1.7.6 – 2026-11-17 – Auflieger-Miete im FrachtKontor, verkaufte Fahrzeuge weg aus dem Fuhrpark, Stellplätze richtig gezählt, Fracht bleibt beim eigenen Auflieger

- FrachtKontor: Wer eine Fahrt ohne eigenen Auflieger der Spedition fährt (Auflieger aus dem Spiel), zahlt jetzt Auflieger-Miete wie beim Lkw – 10 % vom Frachterlös jeder Etappe, in der Realwirtschaft 3 %. Mit einem eigenen SpedHub-Auflieger entfällt sie. Die Planung weist darauf hin. Bei allen anderen Touren gibt es weiterhin keine Auflieger-Miete.
- Fuhrpark: Verkaufte Lkw und Auflieger verschwinden aus der Liste, statt als „verkauft“ drin zu bleiben. Fahrten und Buchungen dazu bleiben erhalten.
- Behoben: „Alle 10 Stellplätze sind belegt“, obwohl ein Standort noch freie Plätze hatte (z. B. Niederlassung Hamburg mit 11 Stellplätzen und 5 Lkw). Die Stellplätze der Standorte zählen jetzt in der Gesamtzahl mit.
- Ingame-Dispatcher (Alt+D): Beim Umschalten auf „Eigener Auflieger“ bleibt die Fracht eines Auftrags aus der Disposition jetzt ausgewählt – vorher war sie weg und musste neu eingetragen werden. Passt die Fracht nicht zum Aufbau des eigenen Aufliegers, sagt das der Dispatcher beim Schreiben in den Spielstand.

## 1.7.5 – 2026-11-17 – Keine Wochenend-Aufgaben mehr, Lkw-Divisionen wieder mit vier Fracht-Aufgaben

- Divisionen: Aufgaben mit echter Zeit gibt es nicht mehr – „Wochenendfahrt“ (Lkw), „Wochenendverkehr“ und „Sonntagsausflug“ (Bus) fallen weg. Jede Aufgabe ist an jedem Tag zu jeder Zeit machbar. Aufgaben mit Uhrzeit im Spiel (z. B. Nachtschicht) bleiben, die kann jeder jederzeit fahren.
- Laufende Wochenend-Aufgaben dieser Woche werden einmal automatisch als erledigt abgeschlossen, damit niemand bis Samstag warten muss. Geplante, noch nicht gestartete Runden bekommen stattdessen eine andere Bedingung.
- Lkw-Divisionen: wieder vier konkrete Wochenaufgaben aus echten Angeboten der Spielwelt (Fracht, Strecke oder beides) – wie vor 1.6.94. Sonderaufgaben kommen nur noch als Ersatz, wenn für einen Platz keine passende Fracht da ist. Gilt ab der nächsten Runde; alle vier lassen sich mit einem Klick in den Dispatcher legen.
- Bus-Divisionen, Personenverkehr und Kurierfahrer bleiben wie sie sind (zwei Linien und zwei Bedingungen bzw. vier Bedingungen).

## 1.7.4 – 2026-11-17 – Alle in der Rangliste, Freelancer-Rangliste, Personenverkehr nur mit Bus-DLC, Ruhe beim Server-Alarm

- Ranglisten: Jeder Fahrer steht immer in der Rangliste und jede Spedition immer im Firmenverzeichnis. Die Schalter „In der Community-Rangliste erscheinen“ und „Im öffentlichen Firmenverzeichnis anzeigen“ gibt es nicht mehr. Die Spedition steht bei jedem Fahrer dabei und ist überall anklickbar. Welche Bereiche das Firmenprofil zeigt, legt die Spedition weiter selbst fest.
- Fahrerrangliste: Auch Fahrer ohne Tour im gewählten Zeitraum stehen drin – unten, ohne Platz und mit 0 km. In der Busfahrer-Liste steht beim Fahrer das Busunternehmen, in der Lkw-Liste die Spedition.
- Neu: Freelancer-Rangliste unter Ranglisten → Freelancer. Gewertet werden Fahrer ohne feste Spedition, umschaltbar zwischen Lkw und Bus und zwischen Fairfahrer und Raser.
- Behoben: Der Alarm „SpedHub reagiert verzögert“ kam ständig, obwohl die Seite flott lief. Ursache war die Zählung der Spielwelt (Millionen Frachtangebote) im Hintergrund-Prozess: Ein Zählschritt blockierte über 2 Sekunden. Jetzt zählt er in kleinen, sich anpassenden Stücken mit Pausen.
- Server-Überwachung: Der Alarm „reagiert verzögert“ richtet sich nach den Web-Prozessen, die den Spielern antworten. Hängt nur der Hintergrund-Prozess, gibt es ab 20 Sekunden am Stück eine eigene, leise Warnung „hintergrund“.
- Division Personenverkehr (Speditionen): Die Wochenaufgaben entstehen jetzt wie bei den Busunternehmen – zwei zufällige Linien aus den Haltestellen des Bus-DLC von SCS nach den Regeln der Division (200–800 km, 2–4 Zwischenhalte) und zwei Bedingungen. Keine TruckersMP-Linien mehr. Linien lassen sich mit „Übernehmen“ in den Ingame-Dispatcher legen. Laufende Runden alter Art werden einmal umgestellt, schon gefahrene Bus-Touren dieser Woche werden neu geprüft.
- Bushaltestellen: Haltestellen von Mod-Karten und das „TruckersMP HQ“ werden nicht mehr als Haltestelle des Bus-DLC übernommen.

## 1.7.3 – 2026-11-17 – Lieferwagen ohne Tempogrenze

- Kurierfahrten im Lieferwagen haben keine Tempogrenze mehr: kein Warner „Sicherer Fahrer“ und kein Fairfahrer-Warner, kein Bonus und kein Abzug – im Fahrtenbuch steht beim Fahrstil „Keine Wertung“. Für Lkw gilt weiter 95 km/h in der Realwirtschaft und 100 km/h im SpedHub-Standard, für Reisebusse 110 km/h.

## 1.7.2 – 2026-11-16 – Kurierfahrten im Lieferwagen mit Kurierbörse, Disposition und Division Kurierfahrer, Lieferwagen im Fuhrpark, Bus: alle gefahrenen Halte zählen

- Neu: Kurierfahrten im Lieferwagen. Kurieraufträge aus dem Spiel werden erfasst und zählen in der Spedition wie eine Lkw-Tour – mit Erlös, Strecke und Schaden laut Spiel. Benötigt das Telemetrie-Plugin 1.4.0, das der Launcher automatisch einspielt.
- Kurierfahrten mit mehreren Zustellungen (Multidrop) laufen als eine Tour, wie eine Bus-Linie: Jede Zustellung wird als Halt festgehalten, der Erlös aller Zustellungen zusammengezählt, Ziel ist die letzte Adresse.
- Kurierbörse: Der Launcher liest die Kurier-Angebote jedes Fahrers aus seinem Spielstand und meldet sie an SpedHub (bei neuem Spielstand, höchstens alle 10 Minuten). Jeder Fahrer hat im Spiel andere Angebote – die Disposition sieht unter Disposition → Kurierbörse je Fahrer, was er gerade annehmen kann, mit Ware, Lieferwagen, Entfernung, Kundenwunsch und Restzeit.
- Kurier-Disposition: Ein Angebot aus der Kurierbörse eines Fahrers zuweisen – der Fahrer wird benachrichtigt und findet den Auftrag unter Frachtmarkt → Kurieraufträge. Er nimmt genau dieses Angebot im Spiel an; SpedHub erkennt die Kurierfahrt am Start (gleiche Start- und Zielfirma) und schließt den Auftrag bei der Zustellung ab. Abgelaufene Angebote fallen automatisch weg.
- Neue Division „Kurierfahrer“ in der Spedition (5.000 €): Es zählen nur Kurierfahrten. Die vier Wochenaufgaben sind Bedingungen, die jeder mit seinen eigenen Angeboten erfüllen kann – z. B. Zustell-Marathon, Stadt-Express bis 60 km, Regionalkurier, Fernkurier, Paket heil, pünktlich beim Kunden, sperrige Ladung, Multidrop-Tour, Nachtkurier.
- Fuhrpark: Fünf Lieferwagen zum Kaufen in der Spedition, in der Fahrzeugauswahl unter „Lieferwagen (HaulMP)“ – Kleiner (30.080 €), Kompakter (41.880 €), Kurier- (45.180 €), Großer (47.480 €) und Koffer-Lieferwagen (57.080 €), Preise wie beim Händler im Spiel.
- Bus-Aufträge aus dem Spiel: Bediente Halte werden vollständig gezählt. Bisher wurde die Zahl manchmal auf eine ähnliche, kürzere Linie gekürzt (z. B. 3 statt 8 Halte) – Bedingungen wie „Mindestens 8 Haltestellen“ schlugen dann fehl. Halte, die der Launcher nur als „Zwischenhalt“ erfasst hat, bekommen ihre Stadt über die Lage. Betroffene Fahrten der letzten Tage werden einmal nachgebessert und neu gewertet.
- Ingame-Dispatcher: Fehlende Frachten behoben. War der Server beim Öffnen kurz ausgelastet, merkte sich der Dispatcher eine leere Frachtliste für 10 Minuten – dann fehlten alle Frachten aus den Spielständen anderer Fahrer. Jetzt versucht er es nach 15 Sekunden erneut und behält bis dahin die zuletzt geladene Liste.
- Strecken mit Fähre (z. B. Genua → Split): In der Disposition („Auftrag anlegen“) und im Ingame-Dispatcher stehen jetzt beide Touren zur Wahl – kurz mit Fähre (Entfernung laut Spiel) oder lang über Land (SpedHub-Straßennetz) –, jeweils mit km und Frachtpreis. Bei „über Land“ schreibt der Dispatcher den Auftrag ohne Fähre und mit der langen Strecke ins Spiel, damit Entfernung und Lieferfrist im Spiel passen.

## 1.7.1 – 2026-11-16 – Drei neue Rundreise-Divisionen, Linienfahrten zählen nach Stadt, Bus-Divisionen immer mit zwei Linien, Overlay ohne Hinweis beim Umschalten

- Neue Bus-Divisionen: Rundreise Kompakt (800–1.500 km, 5.000 €), Rundreise Klassik (1.500–2.500 km, 8.000 €) und Rundreise Europa (ab 2.500 km, 15.000 €). Start- und Endhalt liegen immer in derselben Stadt; jede Woche gibt es zwei Rundreise-Linien und zwei Bedingungen.
- Bus-Linienfahrten: Es zählt nur die Stadt – ob Busbahnhof, Stadtzentrum oder Sehenswürdigkeit ist egal. Mehrere Halte nacheinander in derselben Stadt zählen als ein Halt.
- Bus-Linienfahrten: Die Städte müssen genau der Linie entsprechen – keine zusätzliche Stadt dazwischen, keine ausgelassene, gleiche Reihenfolge. Zählt eine Fahrt nicht, steht der genaue Grund dabei (z. B. „Zusätzlicher Halt in Osnabrück“).
- Bus-Linienfahrten dieser Woche, die wegen eines Halts an einer Sehenswürdigkeit nicht gewertet wurden, prüft der Server einmalig neu und zählt sie nach.
- Bus-Divisionen: Jede Division bekommt jetzt jede Woche zwei Linien. Bisher fand der Server bei wenigen bekannten Haltestellen oft nur eine und füllte den zweiten Platz mit einer Bedingung auf – jetzt sucht er alle möglichen Strecken systematisch durch. Jede Linie hält weiter genau die Werte der Übersicht ein.
- Overlay: Beim Ein- und Ausschalten mit der Taste erscheint kein Hinweis mehr im Spiel und keine Windows-Meldung. Ob das Overlay an ist, sieht man am Overlay selbst und in den Einstellungen. Warnungen (Verkehrsfunk, Blitzer, Sicherer Fahrer) kommen weiter, auch wenn das Overlay aus ist.
- Server: Findet der Hintergrund-Prozess für eine alte Linien-Aufgabe keinen Ersatz, versucht er es erst nach 6 Stunden wieder statt jede Stunde. Fertig berechnete Linien werden zwischengespeichert, statt bei jedem Aufruf der Vorschau neu gerechnet zu werden.

## 1.7.0 – 2026-11-16 – Bus-Divisionen passen zur Übersicht, neue Division Fernbus, Bus-Overlay richtig, Profile-Tools mit Bus-Tools

- Bus-Divisionen: Jede Linie hält jetzt genau die Werte aus der Übersicht ein – Strecke, Zahl der Zwischenhalte und jeder Abstand, gerechnet in echten Straßen-km ohne Fähre. Vorher entstanden Linien von mehreren tausend km im Linienverkehr, und die angezeigten km („ca. 250 km“) waren viel zu niedrig, weil der Server falsche Stadtlagen benutzt hat.
- Bus-Divisionen: Die Werte in der Übersicht passen jetzt zur Karte (benachbarte Städte mit Haltestelle liegen meist 100–180 km auseinander): Linienverkehr 200–600 km, Ausflugsfahrten 250–700 km, Nachtlinien 250–700 km, Großraumbus 350–1.100 km, Premium-Service 300–800 km. Fernreise (400–1.200 km) und Internationaler Reiseverkehr (600–2.500 km) bleiben.
- Neue Division Fernbus (10.000 €): Linien ab 2.500 km, nach oben offen, 3–8 Zwischenhalte mit 200–900 km Abstand. Nur hier gibt es Linien über 2.500 km.
- Bus-Divisionen: Laufende Linien-Aufgaben, die nicht zur Übersicht passen, werden nach dem Update einmal durch eine passende Linie ersetzt. Fortschritt auf der alten Linie verfällt, offene Dispatcher-Aufträge dafür werden storniert.
- Divisionsseite: Wer eine Linie fährt, sieht jetzt den richtigen nächsten Halt. Vorher zählte der Start als Zwischenhalt – nach Aarhus stand Aarhus noch als nächster Halt da. Die km dahinter sind als „bis zum Endhalt“ beschriftet.
- Bus-Overlay und Bus-Fenster: Fahrgäste an Bord kommen jetzt aus dem Spielstand und ändern sich an jedem Halt (vorher stand die ganze Tour die Zahl, die erst am letzten Zwischenhalt einsteigt). Die km zum nächsten Halt stimmen (geplante km der Etappe minus Gefahrenes, auf der letzten Etappe das Spiel-Navi). Im Overlay stehen der echte Start und der nächste Halt statt nur der letzten Etappe.
- Stadtlagen: Der Server nimmt die Lage jeder Stadt aus den Kartendaten. Aus Fahrten gelernte Lagen waren teils hunderte km daneben – bei Bus-Aufträgen meldet das Spiel als Start den Beginn der letzten Etappe. Gespeicherte Lagen werden einmal korrigiert, Cockpit und Karte zeigen Haltestellen an der richtigen Stelle.
- Einstellungen: „Truck Tools“ heißt jetzt „Profile-Tools“ und hat zwei Unter-Tabs: Truck-Tools und Bus-Tools.
- Bus-Tools (ETS2 mit DLC „Coaches“): Für den aktuellen Bus gibt es Motor und Getriebe tauschen (alle Busse aus dem DLC), Teleport, Bus unterwegs wechseln, Kennzeichen, Reparieren und Volltanken – einzeln und für alle eigenen Busse –, freien Tankstand und Kilometerstand. Im Profil kommen Bus-Erfahrung, Bus-Fähigkeiten (je bis Stufe 3, wie im Spiel) und „Alle Haltestellen entdecken“ dazu; Konto, Garagen und Städte teilen sich Lkw- und Bus-Modus.
- Truck-Tools: Wer gerade im Bus-Modus gespeichert hat, bearbeitete bisher mit den Lkw-Funktionen den Bus. Jetzt ändern die Truck-Tools immer den Lkw (mit seinem Auflieger), die Bus-Tools den Bus.

## 1.6.99 – 2026-11-15 – Personal in Spedition und Busunternehmen, Cockpit-Aussehen zurückholen, Server-Verbund verteilt um

- Team → Mitarbeiter: Spedition und Busunternehmen teilen sich das Personal – egal welche Firma zuerst gegründet wurde. In der Spedition schaltet ein Schieberegler „Busfahrer“ frei, im Busunternehmen „Lkw-Fahrer“. Wer zuerst ein Busunternehmen hatte und dann eine Spedition gründet, bekommt beide automatisch verbunden; die bisherigen Busfahrer bleiben. Verlässt jemand die Firma, aus der er freigeschaltet wurde, endet auch die Freischaltung. Festgehalt gibt es nur in einer der beiden Firmen.
- Cockpit: Wer in den Einstellungen „Bisheriges Aussehen“ gewählt hatte, kam nicht mehr zum neuen Cockpit zurück. Jetzt gibt es im bisherigen Cockpit unter Einstellungen → Aussehen den Knopf „Zum neuen Cockpit wechseln“.
- Server-Verbund: Hängt ein Web-Prozess (über 1,5 s Verzögerung, 20 Sekunden lang), verteilt der Verteiler seine Fahrer auf die freien Prozesse, und er bekommt keine neuen Fahrer mehr – vorher warteten alle Fahrer dieses Prozesses, während die anderen fast nichts zu tun hatten.

## 1.6.98 – 2026-11-15 – Busunternehmen mit eigenem Ausbau, Fahrtenbuch im Launcher wie im Portal, verständliche Update-Fehler

- Server-Verbund: Wer sich in den ersten Sekunden nach einem Neustart verband, blieb dauerhaft beim Hintergrund-Prozess hängen – der war mit den geplanten Aufgaben ohnehin voll ausgelastet, und die Web-Prozesse liefen fast leer. Jetzt bedienen nur die Web-Prozesse die Fahrer. Außerdem zählt nur noch der Hintergrund-Prozess die Spielwelt, und beim Hochfahren werden nicht mehr gleich alle Web-Prozesse gestartet.
- Cockpit: Die Wahl zwischen „SpedHub-Karte“ und „Spiel-Navi“ steht jetzt unter Einstellungen → Karten → Kartenquelle (vorher oben auf der Karte, wo sie die Tempo-Anzeige verdeckte).
- Cockpit, Spiel-Navi: Die Karte aus dem Spiel lässt sich jetzt mit + und − zoomen (bis 2,5-fach), der Zoom bleibt gespeichert.
- Ingame-Navi 0.5.1: Mit „Spiel-Navi“ zeigt das Cockpit im Lkw jetzt nur noch auf dem Tablet rechts – der Tacho behält das normale Navi des Spiels. Vorher lag es auf beiden Bildschirmen, flackerte oder stand auf dem Kopf.
- Bus-Divisionen: Die Linien passen jetzt zur echten Spielwelt – nur Städte mit Busbahnhof (keine Kraftwerke, Industriegebiete oder Grenzübergänge), jeder Abschnitt über Straßen fahrbar (keine Fähre, kein Umweg quer übers Meer). Linienverkehr und Großraumbus haben deshalb weniger, dafür echte Zwischenhalte: Linienverkehr 80–300 km mit 2–4 Zwischenhalten, Großraumbus 120–450 km mit 3–6.
- Bus-Divisionen: Städte stehen bei den Linien auf Deutsch (z. B. Danzig, Mailand, Kopenhagen).
- Bus-Divisionen: Die Aufgabe „Hin und zurück – Linie und danach die Gegenrichtung“ gibt es in keiner Division mehr.
- Cockpit, Bus-Touren: Auf der letzten Etappe zeigt das Cockpit den Restweg des Spiel-Navis, wenn die eigene Route zur Stadtmitte statt zur Haltestelle führt (vorher z. B. 900 m statt 10 km bis „Malmö (S)“).
- Bus-Divisionen: Linien kommen jetzt auch, wenn der Server die Lage vieler Städte noch nicht aus Fahrten kennt – die Haltestellen-Städte nehmen ihre Lage dann aus dem Routen-Netz. Vorher zeigten die Divisionen in so einem Fall nur vier Bedingungen und keine Linie (z. B. auf einem frischen Test-Server).
- Bus-Touren aus dem Spiel: Wer schneller als der Fahrplan ist, bekommt die zu Ende gefahrene Tour nicht mehr als „abgebrochen“ gemeldet – am letzten Halt zählt jetzt auch, dass das Navi kurz vorher nur noch wenige Kilometer bis zum Ziel zeigte. Verschwindet der Auftrag mitten in der Tour kurz (Spielstand geladen, neu verbunden), wartet die Tour 3 Minuten statt 8 Sekunden und läuft danach einfach weiter.
- Busunternehmen, Büro → Ausbau: eigene Bus-Spezialisierungen statt der Lkw-Spezialisierungen – Regionalverkehr (bis 250 km), Ausflugsfahrten, Fernreisen (ab 400 km), Nachtlinien, Internationaler Reiseverkehr, Großraumbus und Premium-Service. Je +8 % auf jede passende Bus-Tour; freigeschaltet mit 5 bzw. 10 passenden Bus-Touren und Reputation ab Bronze. Gezählt wird wie bei den Bus-Divisionen.
- Busunternehmen, Investitionen: Lagerhaus, Logistikzentrum, Schwertransport- und Gefahrgutbereich gibt es dort nicht mehr. Neu: Reisebüro (+3 % auf jede Bus-Tour), Busbahnhof (+5 % auf jede Bus-Tour und 5 Stellplätze, braucht das Reisebüro), Fahrgast-Servicecenter (für Premium-Service) und Reiseleitung & Fernreise-Abteilung (für Internationalen Reiseverkehr). Texte sprechen von Bussen und Fahrterlös statt von Lkw und Frachterlös.
- Cockpit: neue Ansicht „Spiel-Navi“ – statt unserer eigenen Routenberechnung zeigt das Cockpit die Navi-Karte direkt aus dem Spiel, mit genau der Route, die das Spiel fährt (auch Umleitungen, Fähren und eigene Wegpunkte). Umschalten unter Einstellungen → Karten → Kartenquelle; alles andere am Cockpit bleibt gleich. Am PC, auf dem Tablet/Handy und im Lkw-Display. Braucht das Ingame-Navi ab 0.5.1.
- Festtags-Design Weihnachten: deutlich mehr Weihnachtslicht – bunte, leise funkelnde Lichterkette entlang der Girlande und senkrecht an der Seitenleiste, rote, goldene und grüne Kugeln dazu goldene Sterne, und dichterer Schnee, der auch auf hellen Seiten zu sehen ist. Auch auf der öffentlichen Startseite sped-hub.com. Wie bisher liegt nichts über Knöpfen, und bei „Bewegung reduzieren“ bleibt alles still.
- Launcher, Fahrtenbuch: Die Tour im Detail zeigt jetzt dasselbe wie im Portal – bei Bus-Touren die Halte mit Ankunft, Ein- und Aussteigern, Fahrplan und Fahrgast-Sternen, dazu Verbrauch gesamt, Fähre oder Zug, Auftragsnummer, „also … mehr pro Tour“, die Erklärung zur Miete und das Datum mit Jahr.
- Launcher-Updates: Statt des englischen Fehlertexts steht jetzt, was los ist (z. B. „Server hat zu lange nicht geantwortet“), die technische Ursache unter „Details“. Klappt es mehrmals nicht, gibt es den Knopf „Setup herunterladen“. Fehlgeschlagene Updates landen mit Version und Ursache im Fehlerprotokoll des Servers.
- Server: Das Entfernungsnetz lädt nach dem Start und einmal am Tag im Hintergrund in kleinen Stücken – vorher stand der Server dabei 4–5 Sekunden still und die ersten Auftragsvorschläge warteten.
- Server: FrachtKontor-Städte, Stückgut und die Städteliste antworten schneller (weniger Datei- und Datenbankzugriffe je Anfrage).
- Bus-Divisionen: Jede Woche vier neue, zufällige Aufgaben je Busunternehmen – Aufgabe 1 und 2 sind Linien von Stadt zu Stadt mit festen Zwischenhalten (nur Haltestellen aus dem offiziellen Bus-DLC, Reihenfolge muss stimmen, keine Zeitvorgabe), Aufgabe 3 und 4 zwei wechselnde Bedingungen (z. B. Fahrgast-Sterne ab 3,8 oder ohne Kratzer). Länge und Zahl der Halte passen zur Division (z. B. Fernreise 400–1.200 km, Ausflugsfahrten als Rundfahrt, International über mindestens zwei Länder). Wie oft: 2 / 4 / 6 / 8 Fahrten je nach Fahrerzahl, für die ganze Division zusammen – jeder darf beliebig oft fahren. Man sieht, wer die Linie gerade fährt, wer sie geschafft hat und welche Fahrt nicht gewertet wurde (mit Grund). „Übernehmen“ legt die Linie mit allen Halten in deinen Ingame-Dispatcher (Alt+D → Bus → Meine Touren). Unter „Division freischalten“ stehen Strecke, Halte und Abstand je Division.
- Server-Verbund: Der Server nutzt jetzt mehrere Prozessorkerne – so viele, wie er gerade braucht. Ein Verteiler nimmt alle Anfragen an und reicht sie an 2 bis 6 Web-Prozesse weiter (je einer pro Kern), dazu ein Hintergrund-Prozess für geplante Aufgaben. Ist der Server ausgelastet, startet automatisch ein weiterer Web-Prozess; ist 10 Minuten wenig los, wird einer beendet und gibt Kern und Speicher wieder frei. Jeder Fahrer bleibt immer beim selben Prozess; wer gerade fährt, Echtzeit-Meldungen, Anmeldesperren und Steam-Anmeldung gelten im ganzen Verbund. Fällt ein Prozess aus, übernimmt ein anderer und Ersatz startet. Abschaltbar mit "verbund": false in der config.json. Ohne Verbund rechnen Routen für die Cockpit-Navigation auf eigenen Rechenhelfern.
- Server-Dashboard: neue Kachel „Server-Verbund“ mit Liste aller Prozesse (Auslastung, Verzögerung, Benutzer, Anfragen, Speicher) bzw. „Hauptkern“ ohne Verbund und neuer Bereich „Server messen“ – zeichnet 30 Sekunden auf, womit der Server wirklich rechnet (Programmteile, Funktionen, Aufrufer). Startet auch von selbst, wenn der Server 2 Minuten lang verzögert antwortet. „Rechenzeit nach Vorgang“ zeigt zusätzlich Speicherbereinigung, Anmeldeprüfung, Echtzeit-Meldungen, Dateien und was noch nicht zugeordnet ist.

## 1.6.97 – 2026-11-14 – Server deutlich schneller, keine Geister-Tour nach der Lieferung

- Server: Die Dateien der Oberfläche werden nur noch einmal verpackt und dann aus dem Speicher geliefert. Browser und Launcher fragen „unverändert?“ und laden nichts doppelt. Vorher wurde jede Datei bei jedem Aufruf neu entpackt und gepackt – bei vielen Fahrern gleichzeitig lag die Antwortzeit dauerhaft bei 1–2 Sekunden und der Arbeitsspeicher wuchs um Gigabytes.
- Server: Daten-Antworten werden schneller gepackt (3–5× weniger Rechenzeit, kaum größer).
- Server: Neue Entfernungen werden nur noch ins Entfernungsnetz ergänzt, statt das ganze Netz neu zu laden – das hielt den Server bisher jedes Mal 4–5 Sekunden an.
- Server-Dashboard: Neue Tabelle „Rechenzeit nach Vorgang“ zeigt, womit der Server die letzten 15 Minuten beschäftigt war – auch viele kleine Anfragen, die zusammen bremsen. Beim Arbeitsspeicher steht jetzt zusätzlich der Puffer-Speicher.
- Launcher: Nach einer Lieferung entstand manchmal eine zweite Tour mit 0 km (z. B. beim Werkstattbesuch am Ziel), die beim nächsten Auftrag pausiert hängen blieb. Ein gerade gelieferter oder abgebrochener Auftrag startet jetzt 60 Minuten lang keine neue Tour.
- Cockpit-Radio: Die Senderliste ist jetzt nach Musikrichtung sortiert – Sim-Radios, Pop & Charts, Rock, Metal, Gothic & Hard Rock, Schlager & Discofox, Party, Dance & Elektro, Hip-Hop & RnB, Oldies & Jahrzehnte, Country & Blues, Chill & Lounge, Regionalsender & Mix, Weihnachten, Hörspiel & Filmmusik. Neu dabei: 89.0 RTL Freaky Friday und Radio Schwarzeseele.
- Overlay aus heißt jetzt wirklich aus: Ohne eingeschaltetes Overlay erscheint im Spiel nichts mehr von selbst – kein Bus-Fenster, keine Blitzer- und Verkehrswarnungen, keine Warnung „Sicherer Fahrer“, keine Errungenschaften. Was du selbst per Taste auslöst (z. B. Halt bestätigen, Melden), kommt weiterhin. Neue Installationen starten mit ausgeschaltetem Overlay – einschalten oben im Overlay Studio mit „Overlay im Spiel anzeigen“.
- Overlay Studio: neuer Tab „Bus-Fenster“ – eigener Schalter an/aus, Designs (Dunkel, Hell, SpedHub Blau, Hoher Kontrast, Durchsichtig), eigene Farben für Hintergrund, Schrift und Akzent, Durchsichtigkeit, Größe (80–150 %), Ecken, Rahmen, Schriftschatten und Position – mit Vorschau.

## 1.6.96 – 2026-11-14 – Bus: Freie Fahrt ohne Auftrag, Touren überstehen das Spielende, Benachrichtigungen je Firma

- Auch TruckersMP-Bus-Aufträge und SpedHub-Linien werden beim Beenden des Spiels nicht mehr abgeschlossen – die Tour wartet auf Fortsetzung.
- SpedHub-Linie und TruckersMP-Auftrag: Weiter mit dem nächsten offenen Halt, sobald du wieder im Bus sitzt.
- Eine wartende Bus-Tour wird nach 7 Tagen ohne Fortsetzung mit den bedienten Halten abgerechnet (wie pausierte Lkw-Touren). Kilometer zählen erst wieder nach der Fortsetzung.
- Firmenlinien und SpedHub-Linien: höchstens 10 Haltestellen je Linie.
- Bus ohne Auftrag ist jetzt Freie Fahrt – wie beim Lkw. Eine Bus-Tour gibt es nur mit einem Bus-Auftrag (Spiel oder TruckersMP) oder einer SpedHub-Linie (Firmenlinie übernommen / eigene Haltestellen). Frei herumfahren erzeugt keine abgebrochenen 0-km-Bus-Touren mehr.
- Freie Fahrt im Bus und dann eine SpedHub-Linie übernommen: Die Freie Fahrt endet, die Bus-Tour der Linie beginnt automatisch.
- Benachrichtigungen je Firma getrennt: Die Glocke zeigt nur die Firma, in der du gerade bist (Spedition oder Busunternehmen) – dazu deine persönlichen Meldungen. Oben in der Glocke steht, wie viele neue es in deiner anderen Firma gibt; ein Tipp wechselt dorthin.
- Handy-Benachrichtigungen mit Firmenkürzel vorne (z. B. „[RGV] Neuer Auftrag“) und je Firma einstellbar: alle, nur wichtige oder aus (Mein Bereich → Benachrichtigungen).
- Level-Meldungen gehören zur Firma der Tour, mit der du aufgestiegen bist.
- Busunternehmen auflösen, Spedition bleibt: Im Firmenprofil des Busunternehmens heißt der Knopf jetzt „Nur Busunternehmen auflösen“. Aufgelöst wird nur das Busunternehmen – die Spedition bleibt komplett erhalten. Busfahrer müssen vorher nicht mehr gesperrt werden: Sie bleiben in der Spedition, ihre Bus-Touren zählen danach wieder dort. Zur Bestätigung den Namen des Busunternehmens eintippen.
- Discord-Bot 1.6.0 (braucht diese Version): Tickets heißen jetzt „name-thema“ (z. B. „anna-fehler-melden“), mit Priorität 🔴🟠🟡🟢 vorn im Namen. Neu: Übernehmen-Knopf, Textbausteine, Formular mit eigenen Fragen, Weiterleiten, interne Team-Notizen, Schließen-Anfrage, Ticket für ein Mitglied öffnen, Liste nach Priorität, Sperren und Wieder öffnen.
- Discord-Bot: Nach dem Schließen gibt es eine Bewertung mit 1–5 Sternen per DM – sie erscheint öffentlich im Bewertungs-Kanal. Die Übersicht im Portal zeigt den Schnitt und die Zeit bis zur ersten Antwort.
- Discord-Bot: Supportzeiten je Wochentag. Außerhalb steht im Ticket, dass das Team gerade nicht im Dienst ist.
- Discord-Bot: Support-Warteraum im Sprachkanal mit Ansagen (mitgeliefert oder eigene Aufnahme hochladen), Wartemusik und Meldung ans Team mit „Ich übernehme“.
- Discord-Bot: Vorschläge mit Abstimmung, eigene Sprachkanäle (z. B. „➕ Konvoi starten“), Livestream-Meldungen für Twitch und YouTube, Prüfung für neue Mitglieder (Captcha), Zähler für Mitglieder und Boosts. Alles einstellbar unter Administration → Discord-Bot.
- Busunternehmen, Division Ausflugsfahrten: Es zählen jetzt auch Vertrags-Touren aus dem Dispatcher (Alt+D → Bus) – als „Ausflugsfahrt“ geschrieben oder als Rundfahrt, die zum Start zurückkehrt (mindestens ein Zwischenhalt). Vorher zählten nur Touren mit Halt an einem Aussichtspunkt, deshalb blieb die Division bei 0. Touren dieser Woche werden einmal nachgezählt. Bei Bus-Aufgaben steht nicht mehr der Hinweis „mindestens 200 km“ – für Busse gibt es keine Mindestlänge.

## 1.6.95 – 2026-11-14 – Cockpit zeigt den nächsten Halt, Bus-Touren überstehen Spielende

- Cockpit: Bei Bus-Touren steht unter dem Abbiege-Pfeil jetzt der nächste Halt (mit Entfernung) statt des Endhalts. Der Extra-Punkt am Endhalt auf der Karte entfällt – die nummerierten Halte zeigen den Weg.
- Während einer Bus-Tour übernimmt das Cockpit nicht mehr das „Ziel aus der Spielkarte“ (das Spiel trägt dort immer den Endhalt ein, bei Rundkursen ist das der Start).
- Bus-Aufträge aus dem Spiel werden beim Beenden des Spiels nicht mehr abgebrochen: Die Tour wartet und läuft nach dem Neustart an derselben Etappe weiter (wie bei Lkw-Touren).

## 1.6.94 – 2026-11-15 – Bus-Touren (Beta), Firmenlinien, neue Divisions-Aufgaben, Ausbau (Beta) mit Lager, Versicherungen wöchentlich

- Cockpit, Bus-Touren: Die Navigation führt zum nächsten Halt und nicht mehr zum Endhalt. Ursache: Das Spiel legt bei Bus-Aufträgen alle Halte als Wegpunkte in seine Route – „Ziel aus der Spielkarte“ hat daraus den Endhalt übernommen. Während eines Bus-Auftrags gilt jetzt nur noch der nächste Halt (am PC und auf dem Tablet).
- Cockpit, Bus-Touren: Die Entfernung zum nächsten Halt stimmt – vorher stand dort teils die Strecke bis zum Endhalt.
- Versicherungen: Alle Tarife kosten jetzt wöchentlich und deutlich mehr – passend zu den Löhnen. In der Realwirtschaft gelten eigene, niedrigere Wochenbeiträge (etwa ein Achtel), dort sind auch Selbstbeteiligung und Deckung ein Achtel. Beispiel Lkw-Kasko Basis/Komfort/Premium je Lkw: 2.500/4.000/6.000 € (Real 300/500/750 €), Bus-Kasko je Bus: 2.000/3.200/4.800 € (Real 250/400/600 €). Die neuen Preise gelten ab sofort mit dem Update. Kündigen geht zum Ende der Woche.
- Realwirtschaft, Bus: Bus-Touren werden jetzt wie Lkw-Frachten von SpedHub bezahlt und liegen auf demselben Niveau: Fahrgäste × km × 0,06 € + 20 € je Halt, Ausflug +25 %, Schnell-Auftrag −10 %, pünktlich +10 %, höchstens 3,00 € je km. Der Lohn laut Spiel steht nur noch zum Vergleich in der Abrechnung; der Bus-Fahrtenmarkt und die Disposition zeigen gleich den Real-Fahrpreis. In der Standardwirtschaft bleibt alles wie bisher.
- Realwirtschaft, Gebrauchtmarkt (Spedition und Busunternehmen): jede Woche 10 Angebote zu 20–45 % vom Neupreis, davon mindestens 3 Schnäppchen unter 30 %. Bezahlt wird sofort. Gebrauchte verschleißen nur noch 25 % schneller (vorher 50 %).
- Ratenkauf für Neufahrzeuge: Laufzeit jetzt 3 oder 6 Monate (vorher bis 12). Laufende Ratenkäufe bleiben unverändert.
- Ranglisten → Realwirtschaft: Busunternehmen haben eine eigene Rangliste – oben umschalten zwischen „Lkw-Speditionen“ und „Busunternehmen“.
- Fuhrpark: Weitere Kennzeichen hat jetzt jedes ein eigenes Feld – mit „+“ hinzufügen, mit „×“ entfernen. Neben jedem Feld steht, was es im Monat kostet.
- Fahrtenbuch: Bus-Touren zeigen jeden Halt mit Ankunftszeit, Ein- und Aussteigern und ob der Fahrplan eingehalten wurde.
- Ranglisten: Fahrer-Rangliste mit Umschalter Alle / Lkw-Fahrer / Busfahrer. Im Profil stehen Lkw- und Bus-Kilometer getrennt.
- Bus-Anzeige im Spiel: „Nächster Halt“ mit Entfernung, gelb „Gleich anhalten“ kurz vor dem Halt, grün „Halt erreicht“ beim Stehen.
- Neue Taste „Halt bestätigen“ (Alt+I): Für Bus-Mods und TruckersMP-Busse ohne Auftrag aus dem Spiel zählt der Halt sofort – ohne 15 Sekunden Feststellbremse.
- Neue Taste „Haltestelle anlegen“ (Alt+Shift+I): legt eine eigene Haltestelle an der aktuellen Stelle an. Sie gilt für die ganze Firma.
- Firmenlinien mit Takt (Fahrten → Firmenlinien): Die Leitung legt feste Linien an, z. B. „Linie 1 alle 2 Stunden“. Fahrer übernehmen eine Abfahrt, auch in Gegenrichtung.
- SpedHub-Linie: Linien mit eigenen Haltestellen fährt man im Spiel ohne Auftrag. Der Launcher erkennt die Halte, SpedHub zählt Fahrgäste und zahlt je km und Halt (Realwirtschaft wie alle Bus-Touren).
- Fahrgast-Sterne: Sanftes Bremsen, ruhiges Anfahren und langsame Kurven bringen bis zu 5 Sterne. Ab 4 Sternen gibt es Trinkgeld (3 %, ab 4,5 Sternen 5 % vom Fahrterlös).
- Büro → Ausbau wirkt jetzt auf jede Tour (Spielaufträge, Dispatcher, FrachtKontor; Logistikzentrum und Reputation auch Bus) – nicht mehr nur auf Wirtschaftsaufträge.
- Spezialisierung: +8 % auf jede passende Tour. Freigeschaltet nach 10 (Nah-/Fernverkehr) bzw. 5 passenden Lieferungen und Reputation ab Bronze.
- Reputation bringt etwas: Bronze +1 %, Silber +2 %, Gold +3 %, Platin +5 % auf jede Tour, ab Silber 5–15 % Rabatt auf Investitionen, ab Gold +1 Spezialisierung.
- Lagerhaus mit echtem Lager (20 Plätze): Lieferungen in die Lager-Stadt einlagern, später mit Zielstadt ausliefern (Ingame-Dispatcher). Lagerbonus 15 % bis 14 Tage, danach 8 %. Kühlware hält 7 Tage, andere 28. Lagergeld 100 € je Platz und Woche.
- Logistikzentrum: +5 % auf jede Tour und +20 Lagerplätze. Werkstatt: −15 % auf alle Reparaturen und Wartungen.
- Alle Investitionen etwa ein Drittel so teuer (z. B. Stellplatz 8.000 €, Niederlassung 50.000 €). Realwirtschaft: ein Achtel davon. Schon gekaufte Investitionen zahlen ab sofort die neuen Monatskosten.
- Stellplätze braucht weiterhin jeder Lkw. Alles andere ist freiwillig.
- Firmenkasse: eigene Zeilen „Ausbau-Bonus“, „Lagerbonus“ und „Lagergeld“ – mit Erklärung, woher jeder Prozentpunkt kommt.
- Realwirtschaft: Fähren und Züge kosten jetzt denselben Anteil vom echten Frachtpreis wie im Spiel (wie die Maut). Vorher wurde der volle Spielpreis abgezogen – oft mehr als der halbe Frachterlös.
- Ohne laufende Tour (Leerfahrt) kostet die Überfahrt ein Zehntel vom Spielpreis. Standard-Wirtschaft unverändert (Spielpreis 1:1).
- Bus-Touren: Maut, Fähre und Zug richten sich in der Realwirtschaft nach dem Bus-Fahrpreis.
- Divisionen: viele neue Wochenaufgaben, Lkw und Bus getrennt. Je Woche 2 feste Fracht-/Strecken-Aufgaben und 2 Sonderaufgaben passend zur Division (z. B. Weite Reise, Hin und zurück, Nachtschicht, Ohne Kratzer, Europa-Tour, Konvoi, Spritsparer, Baustelle versorgen, Hafen-Shuttle, Medizin-Express).
- Busunternehmen: neben „Touren der Division“ jede Woche 3 wechselnde Bus-Aufgaben (z. B. Volle Busse, 5-Sterne-Fahrer, Lange Linie, Firmenlinie, Länder-Hopping, Nachtbus).
- Ziel jeder Aufgabe wie bisher nach der Zahl der Fahrer in der Division (1 Fahrer 2 Touren … ab 4 Fahrern 8).
- Launcher: pausierte Tour (anderes Profil) lässt sich auf der Startseite selbst abbrechen („Tour abbrechen“, zur Sicherheit zweimal klicken).

## 1.6.93 – 2026-11-13 – Bus: Navigation zu jedem Zwischenhalt – Schnell-, Vertrags- und Ausflugs-Touren

- Cockpit: Bei allen Bus-Touren aus dem Spiel (Schnell, Vertrag, Ausflug) navigiert das Cockpit jetzt wirklich zum nächsten Zwischenhalt statt direkt zum Endhalt – auch bei Halten an Sehenswürdigkeiten (z. B. „Stadtzentrum von Dresden“). Vorher kannte die Navigation nur Halte in Städten.
- Bus: Das Spiel schreibt die Strecke einer Bus-Tour erst mit dem nächsten automatischen Spielstand, oft erst Minuten nach der Annahme. SpedHub wartet jetzt bis zu 30 Minuten darauf; bis dahin kommt der nächste Halt aus der Telemetrie.
- Cockpit: Sehenswürdigkeiten ohne Stadt im Namen (z. B. Großglockner) lernt SpedHub: Erreicht ein Fahrer den Halt, kennt das Cockpit aller Fahrer danach seine Lage. Bis dahin zeigt das Cockpit die Werte des Spiel-Navis statt einer falschen Route zum Endhalt.
- Bus: Halte heißen wie im Spiel (z. B. „Stadtzentrum von Dresden“ statt „Dedresden“).

## 1.6.92 – 2026-11-13 – Busunternehmen: Reisebusse, Versicherungen und Erlöse, mehrere Kennzeichen

- Busunternehmen: Der Fahrterlös jeder Bus-Tour kommt wieder in den Finanzen an – auch wenn das Spiel nicht alle Haltestellen meldet. Bus-Touren der letzten Wochen ohne Erlös werden einmalig nachgebucht.
- Busunternehmen: Im Fuhrpark gibt es nur noch Reisebusse – aus dem Bus-DLC „Coaches“ zu den Händlerpreisen im Spiel (Scania Touring HD 12,9 m und 13,7 m, MAN Lion's Coach und Lion's Coach L, Volvo 9700 DD). Lkw sind dort nicht mehr kaufbar.
- Busunternehmen: Eigene Versicherungen – Bus-Kasko, Fahrgast- & Haftpflichtversicherung (erstattet Bußgelder aus Unfällen) und Werkstatt & Pannenhilfe. Auflieger-Kasko entfällt; laufende Tarife wurden auf die passenden Bus-Tarife umgestellt.
- Fuhrpark: Bis zu 5 Kennzeichen je Fahrzeug, für Fahrzeuge derselben Baureihe im Spiel. Das erste ist kostenlos, jedes weitere kostet monatlich 5.000 € mehr (5.000 / 10.000 / 15.000 / 20.000 €) – für Speditionen und Busunternehmen.
- Launcher, Division: Deutlicher Umschalter „Lkw-Spedition / Busunternehmen“ – Divisionen und Wochenaufgaben beider Firmen ansehen, starten und abschließen.
- Cockpit: Bei Bus-Touren stehen alle Halte auf der Karte (erledigt, nächster Halt, Endhalt). Die Leiste unten zeigt den nächsten Halt mit Kilometern und den Endhalt mit der Reststrecke.
- Portal: Das Fahrtenbuch gibt es zusätzlich unter „Speditionen / Fahrer“.
- Discord: Bus-Touren, Busfahrer-Rangliste, Meilensteine, Errungenschaften, Events und Leihfahrer der Busunternehmen können in eigene Coaches-Kanäle gehen (Bot 1.5.0). In der Tour-Meldung steht bei „Fahrgäste“ jetzt die Zahl statt „–“.

## 1.6.91 – 2026-11-13 – Bus: Navigation zu jedem Zwischenhalt

- Bus: Das Cockpit navigiert bei Touren mit Zwischenhalten zu jedem Halt der Reihe nach, nicht mehr gleich zur Endhaltestelle. Die Telemetrie des Spiels nennt nur die letzte Etappe – SpedHub liest die komplette Strecke jetzt aus dem Spielstand, den das Spiel beim Annehmen speichert.
- Bus: Im Fahrtenbuch stehen Start, alle Zwischenhalte und Ziel mit richtigem Namen. Vorher wurde bei mehreren Etappen ein Zwischenhalt als Start angezeigt und die Ankunft am Zwischenhalt als Ankunft am Ziel gezählt.
- Bus-Fenster im Spiel: Lässt sich jetzt mit Alt+O (Overlay bearbeiten) frei verschieben; die Position bleibt gespeichert. Eine feste Position unter Einstellungen ersetzt sie wieder.

## 1.6.90 – 2026-11-13 – Bus-Touren mit Zwischenhalten richtig erfasst

- Bus: Touren mit Zwischenhalten werden nicht mehr fälschlich als „abgebrochen“ erfasst. Das Spiel beendet den Auftrag am letzten Halt so schnell, dass die Ankunft oft nicht mehr gemeldet wurde – jetzt zählt die Tour, wenn die letzte Etappe erreicht ist.
- Bus: Bei Vertragsfahrten wird die Zahl der Fahrgäste nachgetragen, sobald sie an der Haltestelle eingestiegen sind (vorher stand „–“ im Fahrtenbuch).

## 1.6.89 – 2026-11-13 – Standardkarte streng getrennt, Bus-DLC im Profil, viele Fehler behoben

- Standardkarte und Kartenmods streng getrennt: Maßstab ist jetzt die Karte aus den Original-Spieldateien (Grundspiel und alle offiziellen Karten-DLCs). Städte und Firmen, die es dort nicht gibt, erscheinen auf der Standardkarte nirgends mehr – auch keine Mod-Firmen in Standard-Städten.
- FrachtKontor: Städte in anderer Schrift (София, Αθήνα, Πάτρα) werden richtig zugeordnet. Vorher meldete der Dispatcher fälschlich „gibt es in diesem Spielstand nicht“. Offene Aufträge werden beim Serverstart repariert.
- Dispatcher: Start ist beim Öffnen immer die letzte Lieferung (Stadt und Firma) – auch auf einem neuen PC.
- Dispatcher, eigener Auflieger: Firmen neuer Karten-DLCs (z. B. Island) gehen, sobald SpedHub ihr Gelände aus einem normalen Auftrag gelernt hat; klare Meldung statt „Kartendaten zu alt?“.
- Dispatcher, Bus: Fähren auf einer Teilstrecke werden in den Fahrplan eingerechnet.
- Cockpit: „Pause fällig“ zeigt „–“, wenn das Spiel keine laufende Müdigkeit liefert (Müdigkeit aus oder Multiplayer), statt bei z. B. 8:59 h stehen zu bleiben.
- Leitstand: „Lkw brauchen eine Wartung“ zählt jedes Fahrzeug nur einmal. Unfallreparaturen schließen sich, sobald der Schaden reguliert oder abgelehnt ist – auch alte.
- Profil: Der Bus-DLC „Coaches“ wird erkannt und steht in einer eigenen Gruppe „Busse“. Neue DLCs lädt der Server sofort nach, sobald ein Fahrer einen noch unbekannten DLC meldet.
- Launcher: Deutliche Warnung, wenn eine Bus-Tour mit einem Telemetrie-Plugin vor 1.3.0 gefahren wird – dann Spiel beenden, SpedHub aktualisiert das Plugin.

## 1.6.88 – 2026-11-12 – Busunternehmen strikt getrennt, Freelancer Bus

- Busunternehmen strikt getrennt: Im Busunternehmen gibt es keinen Frachtmarkt, kein FrachtKontor, keine Auflieger und keine Lkw-Divisionen mehr. Das Menü zeigt nur noch Bus: Fahrten (Fahrtenmarkt, Busbetrieb), Busse, Fahrten prüfen. Fracht-Seiten sind auch per Link gesperrt.
- Busunternehmen: eigene Texte auf der Startseite, die Firmenliste zeigt nur Busunternehmen, die Rangliste öffnet direkt die Busunternehmen-Wertung.
- Firmenmenü oben links: getrennte Zugänge für Lkw (Spedition finden, Spedition gründen) und Bus (Busunternehmen finden, Busunternehmen gründen) – beide Seiten bleiben immer erreichbar.
- Startkapital: Jedes Busunternehmen bekommt dasselbe Startkapital wie eine Spedition – auch die bereits gegründeten, einmalig nachträglich.
- Kein Umbuchen mehr zwischen Spedition und Busunternehmen: getrennte Kassen.
- Lkw-Tour, während das Busunternehmen aktiv ist: zählt in der Spedition, wenn der Fahrer dort aktiv ist – sonst bleibt sie im Fahrtenbuch, wird aber nicht gewertet.
- Einstieg: Das Fenster „Wie möchtest du fahren?“ hat jetzt sechs Wege – Lkw und Bus, jeweils Freelancer, suchen oder gründen. Die Auswahl im Registrierungsformular entfällt.
- Freelancer Bus: Freelancer gibt es für Lkw und Bus, beides gleichzeitig ist möglich (Umschalter auf der Freelancer-Startseite). Busunternehmen sehen unter „Leih-Busfahrer“ nur Bus-Freelancer, Speditionen nur Lkw-Freelancer.
- Bus-DLC „Coaches“ (ETS2 1.62): Bus-Aufträge aus dem Spiel werden erkannt. Das Telemetrie-Plugin 1.3.0 liest den Bus-Auftrag (Haltestellen, Fahrplan, Fahrgäste, Vergütung), der Launcher macht daraus eine Bus-Tour mit echten Halten. Eine offene Fracht-Tour wird dabei pausiert und läuft danach weiter.
- Dritte Tour: Sind schon zwei Touren offen (eine pausiert, eine laufend) und du nimmst eine weitere an, wird die älteste automatisch abgebrochen. Die neue Tour zählt immer, nichts blockiert mehr – auch Bus-Aufträge aus dem Spiel werden so immer erfasst.
- Bus-Aufträge aus dem Spiel: Start und Ziel kommen jetzt direkt aus dem Auftrag (nicht mehr über die Position geschätzt), die Tour beginnt mit der Abfahrt, Vergütung und Fahrplan-Pünktlichkeit stammen aus dem Spiel. Kein TruckersMP-Hinweis mehr bei Aufträgen aus dem Spiel.
- Cockpit und Overlay bei Bus-Aufträgen: Route zum Ziel, Start und Ziel, Fahrgäste statt Fracht, Vergütung und Auftragsart werden angezeigt.
- Fahrtenbuch: Bus-Touren haben eigene Begriffe – Bus statt Lkw, Fahrgäste und Haltestellen statt Fracht, Abfahrt und Ankunft, Bus-Miete, Fahrterlös; die Auflieger-Zeilen entfallen.
- Neu in den Einstellungen: „Bus-Fenster im Spiel anzeigen“ – das kleine Bus-Fenster lässt sich abschalten.
- Dispatcher: neuer Tab „Bus“ (ETS2, DLC „Coaches“) – eigene Buslinien mit Start, bis zu 8 Zwischenhalten und Ziel (höchstens 10 Haltestellen) in den Spielstand schreiben, als Linienverkehr oder Ausflugsfahrt, mit Abfahrtszeit. Die Linie erscheint im Spiel unter „Vertrag“ (eigener Bus) und „Schnell“; die Vergütung berechnet das Spiel.
- Busse dürfen in ETS2 110 km/h fahren: Erst darüber läuft der 10-Sekunden-Warner; Fairfahrer-Wertung und Bonus „Sicherer Fahrer“ rechnen bei Bus-Touren mit 110 km/h.
- Portal: neuer Menüpunkt „Client Download“ (Setup für Windows) unter den Saison-Events. Im Busunternehmen heißt die Liste der TruckersMP-Linien jetzt „TMP Fahrtenmarkt“.
- Firmenwechsel im Portal wirkt sofort – das Portal lädt sich nach dem Wechsel selbst neu.
- Busunternehmen: neuer Fahrtenmarkt – SpedHub stellt Bus-Fahrten mit bis zu fünf Haltestellen zusammen. Übernehmen, im Launcher-Dispatcher (Tab „Bus“) in den Spielstand schreiben, im Spiel unter „Vertrag“ fahren. Der Markt füllt sich sparsam höchstens alle 30 Minuten auf.
- Busunternehmen: Disposition ist zurück – die Leitung stellt eine Linie mit bis zu 10 Haltestellen zusammen und weist sie einem Fahrer zu. Der Fahrer findet sie im Dispatcher unter „Bus-Aufträge“.
- Busunternehmen: eigene Divisionen mit je vier Wochenaufgaben – Linienverkehr (kostenlos, jeder Fahrer gehört automatisch dazu), Ausflugsfahrten, Fernreise, Nachtlinien, Internationaler Reiseverkehr, Großraumbus und Premium-Service. Freischalten mit Firmenguthaben ab 15.000 €.
- Errungenschaften: 46 eigene für Busunternehmen (Touren, Kilometer, Fahrgäste, Haltestellen, Fahrplan, Team, Divisionen) und 18 neue Bus-Errungenschaften für Fahrer.

## 1.6.87 – 2026-11-12 – Neue Startseite, Busunternehmen gründen, Stückgut

- Neue Startseite: neues Design mit echten Bildern aus Portal, Cockpit und Spiel, eigene Abschnitte für Cockpit, Busunternehmen und alle Besonderheiten. Live-Karte und Zahlen sind geblieben – neu mit der Anzahl der Busunternehmen. Die Menüleiste oben ist besser erkennbar.
- Busunternehmen gründen: neuer Knopf im Firmenmenü. Wer eine Spedition besitzt, bekommt das Busunternehmen dazu (eigene Fahrer, Kasse und Flotte, strikt getrennt). Ohne Spedition entsteht ein eigenständiges Busunternehmen. Wer mit einem Busunternehmen startet, kann später trotzdem eine Spedition gründen.
- Alles freiwillig: Ohne Busunternehmen zählen Bus-Touren wie bisher ganz normal in der Spedition.
- Busunternehmen: eigenes Portal im Bus-Look, sobald es ausgewählt ist. Bewerbungen mit „Möchte fahren“ – Lkw, Bus oder beides; Fahrer können in beiden Firmen sein.
- Registrierung: neue Auswahl zwischen Speditionsunternehmen und Busunternehmen. Das ist nur der Start – das jeweils andere lässt sich später jederzeit gründen.
- FrachtKontor: neuer Reiter „Stückgut“ – mehrere Teilladungen auf einen Auflieger, bis er voll ist. Anzeige von Stellplätzen und Gewicht, Halte selbst ordnen oder „Beste Reihenfolge“ berechnen lassen, eigene Teilladungen anlegen. Jeder Fahrer darf seine Stückgut-Tour selbst zusammenstellen.
- Fahrtenschreiber: neuer Schalter „Aus“ neben Spielzeit und Echtzeit, für jeden Fahrer einzeln. Ausgeschaltet gibt es keine Auswertung und keine Verstöße; die Daten bleiben erhalten.
- Firmen-Link: passt sich beim Umbenennen der Firma automatisch an. Der alte Link leitet 14 Tage weiter und wird danach frei. Ausgestellte Dienstausweise bleiben prüfbar.
- Alle neuen Texte gibt es auch auf Englisch.

## 1.6.86 – 2026-11-11 – Neue Cockpit-Karte für alle Spieler

- Neu: Der Server liefert die neue Cockpit-Karte an alle Cockpits aus. Die Kartendatei (…-neu.wpk) entsteht mit „Karte (neu) verpacken.bat“ und wird im Portal unter Live-Karte → Kartendatei hochladen eingespielt – oder liegt im Ordner „karten“ neben dem Server.
- Cockpit 1.6.86: Rückfahrkamera, echte App-Symbole, Mediathek, Kalender, Wetter, Mixer und das neue Aussehen am Handy – siehe Änderungen im Launcher.

## 1.6.85 – 2026-11-10 – Nichts mehr abgeschnitten, Server bleibt flüssig

- Portal: Reiterleisten (z. B. Administration, Disposition, Finanzen) brechen am PC in eine zweite Zeile um, statt rechts abgeschnitten zu werden – alle Reiter sind ohne seitliches Rollen erreichbar.
- Portal: Tabellen kürzen lange Texte nicht mehr mit „…“ und schieben keine Spalten mehr aus dem Bild – der Text bricht um. In der Anti-Cheat-Liste bleiben die Knöpfe „Stornieren“, „Freigeben“ und „Storno zurücknehmen“ immer sichtbar.
- Portal: Kennzahlen-Kacheln zeigen lange Beträge vollständig; der Name der Spedition in der Seitenleiste darf zwei Zeilen haben. Am Handy bleibt alles wie bisher.
- Server: Die Warnung „SpedHub reagiert verzögert“ nach Lieferungen kam etwa alle 10 Minuten wieder, weil dann zwei Dinge neu berechnet wurden: das Entfernungsnetz aus den Spielständen und der Straßenfaktor für geschätzte Entfernungen. Beides wird jetzt nur noch selten neu geladen (Netz nur bei neuen Entfernungen und höchstens alle 3 Stunden, Straßenfaktor alle 6 Stunden und nur aus den letzten Fahrten).
- Server: Auftragsvorschläge haben eine Zeitgrenze von 0,3 Sekunden für neue Entfernungen – dauert es länger, werden die restlichen Touren in diesem Durchgang ausgelassen und beim nächsten Mal berücksichtigt. Im Server-Dashboard steht bei langsamen Vorgängen jetzt, welcher Teilschritt wie lange gedauert hat.

## 1.6.84 – 2026-11-10 – Island ist da: neue Karte und Event „Iceland Tourist“

- Neu: Island (ETS2-DLC „Iceland“) ist eingebaut – 14 Städte mit Firmen, 20 neue Firmen und vier Fährverbindungen (Hirtshals und Ålesund nach Seyðisfjörður, Europoort nach Þorlákshöfn, Brjánslækur – Stykkishólmur).
- Navigation im Cockpit: Das Routen-Netz kennt Island samt Fähren – die Route führt bis auf den Firmenhof. Die Live-Karte zeigt die Insel mit Straßen, Städten und Gebäuden.
- Dispatcher, Disposition, Frachtmarkt, FrachtKontor und Divisionen: Island-Städte, Firmen, Entfernungen und echte Frachtangebote kommen wie gewohnt aus den Spielständen. Wer das DLC nicht hat, bekommt keine Island-Aufträge.
- Neu: Event „Iceland Tourist“ – eine Woche, fünf Aufgaben für jeden einzelnen Fahrer. Zählt automatisch bei jeder passenden Lieferung, ohne Anmeldung. Zu finden unter Saison-Events und als Hinweis auf der Startseite.
- Die Aufgaben: 1. Ankunft auf der Insel (eine Fracht vom Festland nach Island) · 2. Ringstraße Süd (eine Fracht nach Höfn, mindestens 450 km) · 3. Hauptstadt-Achse (zwei Frachten von Reykjavík nach Akureyri) · 4. Westfjorde (nach Ísafjörður oder Patreksfjörður, unter 5 % Frachtschaden) · 5. Fisch für den Osten (Kühlware von Húsavík oder Þórshöfn nach Egilsstaðir, pünktlich).
- Belohnungen: je Aufgabe +500 XP und 5.000 € aufs Konto der Spedition, für die gefahren wurde (ohne Spedition aufs eigene Konto). Für alle fünf zusätzlich +2.000 XP, 25.000 € und die limitierte Errungenschaft „Iceland Tourist 2026“. In der Realwirtschaft sind die Beträge an deren Preise angepasst.
- Island-Boom: Solange das Event läuft, bringen Frachten nach Island 10 % mehr. Der Boom schaltet sich mit dem Event ein und nach sieben Tagen von selbst wieder aus.
- Im Launcher gibt es nach jeder Lieferung einen Hinweis, ob die Tour gezählt hat – und wenn nicht, warum (zum Beispiel „Nur 430 km – mindestens 450 km nötig“).
- Profil: Iceland wird in der DLC-Übersicht als Karten-DLC geführt; Nordic Horizons, Farm Machinery und Special Transport werden jetzt auch über den Dateinamen erkannt.
- Administration → Events: Fahrer-Events mit Start, Ende, „Vorzeitig beenden“ und Zahlen (Teilnehmer, geschaffte Aufgaben, ausgezahlte Prämien).
- Karte erzeugen: Das Kartenwerkzeug kennt jetzt Iceland und bricht bei künftigen Karten-DLCs nicht mehr am Routen-Netz ab.

## 1.6.83 – 2026-11-10 – Dispatcher ohne falsche DLC-Meldung, DLCs selbst freigeben, Erlös aus dem Spiel

- Dispatcher: Keine falsche Meldung „DLC fehlt“ mehr. Kennt dein Spiel den vorgeschlagenen Auflieger nicht (kam aus dem Spielstand eines Fahrers mit Mods), wählt SpedHub selbst einen Original-Auflieger mit passendem Aufbau aus deinem Spiel – z. B. Zugmaschinen auf dem Tieflader.
- Frachtauswahl, Divisionsaufträge, Frachtmarkt und FrachtKontor bieten nur noch Frachten aus den Original-Spieldateien an (Grundspiel und offizielle DLCs) – keine Mod-Frachten anderer Fahrer und keine Frachten aus dem jeweils anderen Spiel mehr.
- Dispatcher: Aufträge, bei denen nur der Frachtname eingetragen ist, werden über den Namen erkannt.
- Aufliegerschaden: Der Verschleiß, den der Auflieger schon vorher hatte, zählt nicht mehr als Schaden der Tour. Gemessen wird ab dem ersten Ankuppeln.
- Blinker, Warnblinker und Rundumleuchte blinken im Overlay, im Cockpit und im Ingame-Navi jetzt immer – auch wenn in Windows die Animationseffekte ausgeschaltet sind.
- Realwirtschaft: Die Maut richtet sich nach dem echten Tourpreis (gleicher Anteil wie im Spiel) statt 1:1 aus dem Spiel – z. B. 9,57 € statt 300 €.
- Server: Die Hänger von 4–5 Sekunden nach Ablieferungen, im Dispositionsassistenten und in der stündlichen Betriebsanalyse sind behoben (Entfernungen für die Auftragsvorschläge jetzt rund 60-mal schneller).
- Administration: Neuer Reiter „Abgebrochen“ unter Anti-Cheat – abgebrochene Touren auswählen und löschen; Abbruchgebühr, Maut, Bußgelder und Erlöse der Tour werden automatisch zurückgebucht (mit Grund im Kassenbuch, die Speditionsleitung wird benachrichtigt).
- Profil → DLCs: Neuer Knopf „Bearbeiten“ – erkennt SpedHub einen gekauften DLC nicht, hakst du ihn selbst mit „Habe ich“ an (orange „selbst ✓“). Dazu der Filter „Fehlend“. Von Steam erkannte DLCs bleiben wie bisher grün.
- Fahrtenschreiber: Jeder Fahrer wählt oben selbst zwischen Spielzeit und Echtzeit (Launcher und Website). Ohne eigene Wahl gilt die Einstellung der Spedition.
- Disposition (SpedHub Standard): Disponierte Aufträge werden jetzt immer mit dem Erlös aus dem Spiel bezahlt – das eigene Preisfeld und die Kürzung auf den Richtpreis entfallen. Die Realwirtschaft bleibt unverändert.
- Die Server-Version wird im Dashboard wieder richtig angezeigt.

## 1.6.82 – 2026-11-09 – Eigene Ziele, Abbiegungen werden angesagt, kein Flackern mehr

- Cockpit: Eigene Ziele ohne Auftrag – neuer Knopf ⚑ „Ziel“: Stadt oder Firma suchen, nächste Tankstelle/Rastplatz/Werkstatt oder zuletzt benutzte Ziele antippen. Lange auf die Karte drücken setzt das Ziel genau dort. Ist das Ziel erreicht oder beendet (×), führt das Cockpit wieder zum Auftragsziel.
- Cockpit: Ziel aus der Spielkarte – setzt du im Spiel auf der Weltkarte selbst eine Route, übernimmt das Cockpit sie nach dem Speichern (F5) oder beim nächsten Autosave, samt Ansage „Ziel aus der Spielkarte übernommen“. Löschst du die Route im Spiel, endet sie auch im Cockpit.
- Ingame-Navi (Display im Lkw): Der Abbiege-Hinweis sitzt jetzt klein neben der Geschwindigkeit (Pfeil und Entfernung, ab 2 km mit Text), die Ankunftsleiste unten ist eine schmale Zeile (Ankunft · Strecke · Rest; Antippen zeigt alles). Die Karte bleibt oben und unten frei. Das Cockpit-Fenster und Tablet/Handy bleiben wie bisher.
- Navigation: Abbiegungen in der Stadt wurden oft gar nicht angesagt (nur Kreisverkehre). Ursache: Ein Weg, der über zwei Ecken wieder auf die Route führt, galt als „Nebenspur“ statt als echte Abzweigung. Jetzt zählt jede Abzweigung, die deutlich in eine andere Richtung führt – im Test mit 8 Städten stieg die Zahl der angesagten Manöver von 13 auf 43.
- Navigation: Autobahn-Ausfahrten wurden teils nicht angesagt – die Anzeige sprang gleich auf das übernächste Manöver („in 10 km …“). Ursache: Ausfahrt und Autobahn laufen oft lange dicht nebeneinander, die Autobahn galt dann als „Nebenspur“. Jetzt wird jede Stelle, an der die Route die Autobahn verlässt, als Ausfahrt erkannt.
- Navigation: Ausfahrten und Spurwahl auf der Autobahn werden zusätzlich früh angesagt (rund 1 Minute vorher, bei 90 km/h ca. 1,5 km), dann ca. 20 Sekunden vorher und „Jetzt …“. Ansage jetzt richtig: „die Ausfahrt rechts nehmen“.
- Cockpit-Karte: Die rote Route lief auf langen Strecken dem Pfeil davon (kurz vor dem Ziel teils deutlich voraus). Ursache war die Glättung der Linie in 1.6.81. Jetzt rastet der Pfeil auf der gezeichneten Linie ein, und die Linie beginnt in jedem Bild genau am Pfeil.
- Navigation: Passiert die Route dieselbe Kreuzung zweimal oder kommt sich selbst nahe, sprang die Position auf den späteren Teil – die spätere Abbiegung wurde zur falschen Zeit angesagt und danach nie mehr. Behoben.
- Navigation: „…, danach …“ nur noch, wenn das nächste Manöver direkt folgt (höchstens 150 m).
- Server: Dispositionsassistent, Hinweise der Unternehmenszentrale und FrachtKontor blockierten die Website bis zu 4–5 Sekunden („SpedHub reagiert verzögert“). Ursache war ein Datenbank-Index aus 1.6.80, der Entfernungsschätzungen ausgebremst hat – behoben, die Schätzung ist jetzt rund 40-mal schneller.
- Launcher und Streamer-Overlay flackerten: die Karte „Pausiert“ verschwand bei jeder Aktualisierung kurz (alles darunter sprang), und die Info-Leiste für OBS zeichnete sich samt Logo ständig neu. Behoben – gezeichnet wird nur noch, wenn sich wirklich etwas ändert.
- Realwirtschaft: Die Abbruchgebühr einer Tour kam 1:1 aus dem Spiel (z. B. 12.000 €) – bei Realwirtschafts-Preisen (z. B. 650 € Erlös) völlig unverhältnismäßig. Jetzt gilt derselbe Anteil wie im Spiel vom Realwirtschafts-Preis der Tour: 12.000 € Gebühr bei 30.000 € Auftragswert = 40 % → bei 957 € Tourpreis 382,80 €. Ohne bekannten Auftragswert ein Zehntel der Spielgebühr. Im Standard-Modus bleibt alles wie bisher.

## 1.6.81 – 2026-11-09 – Navigation: zuverlässige Ansagen und neuer Kartenlook

- Navigation: Sprachansagen kommen jetzt nach Zeit statt nach Metern – rund 20 Sekunden vor jeder Abbiegung eine Vorwarnung („In 400 Metern rechts abbiegen“) und kurz davor „Jetzt rechts abbiegen“. Dadurch passt der Zeitpunkt in der Stadt genauso wie auf der Autobahn.
- Navigation: Keine doppelten Ansagen mehr – auch wenn die Route neu berechnet wird, kommt dieselbe Ansage nicht zweimal. Es spricht immer nur ein Satz; „Jetzt …“ unterbricht eine weniger wichtige Ansage, nichts wird mehr abgeschnitten.
- Navigation: Die Ansage „Neue Route“ bei jeder Neuberechnung ist weg – die Route wird still neu berechnet, die nächste Abbiegung wird ganz normal angesagt.
- Navigation: Neu in den Cockpit-Einstellungen – Zeitpunkt der Ansagen „Früh“, „Normal“ oder „Spät“.
- Navigation: Fährt man mehr als 200 m neben der Route (zwei Messungen hintereinander), wird sofort neu berechnet – ein einzelner Ausreißer löst nichts aus.
- Cockpit-Karte (dunkel): neuer Look – dunkelgrauer Grund, Autobahnen und Schnellstraßen orange, normale Straßen hellgrau. Die Route ist rot mit hellem Rand, die gefahrene Strecke blau. Die Routenlinie wird geglättet: keine Zacken und Knicke mehr an Kreuzungen und Auffahrten.
- Cockpit-Karte: keine Haken, Stummel und Querstriche mehr neben den Straßen – die zusätzliche Hilfslinie aus dem Navigationsnetz ist entfernt. Die Route liegt weiter immer auf durchgehender Fahrbahn.
- Einstellungen: ganz unten neu „Open-Source-Hinweise“ mit den genutzten freien Bausteinen und ihren Lizenzen.

## 1.6.80 – 2026-11-09 – Bank & Überweisungen, Touren pausieren, echte Kilometer

- Dispatcher: Frachten lassen sich jetzt ab JEDER Firma laden – auch dort, wo du noch nie warst, und auch wenn die Firma im Spielstand gerade keine Angebote hat. Fehlende Angebote legt der Launcher selbst an, die Firma erscheint danach im Frachtmarkt des Spiels.
- Dispatcher: Beim Öffnen stehen Startstadt und Startfirma schon auf dem Ort deiner letzten Lieferung.
- Neu: Bank & Überweisungen (Büro). Jede Spedition hat ein Geschäftskonto mit eigener Kontonummer (z. B. SH53-9321-7384-52). Überweisungen und Darlehen an andere Speditionen mit Pflicht-Verwendungszweck (Auftrag, Partnerschaft, Darlehen, Sonstiges). Überweisbar ist nur selbst verdientes Geld – das Startkapital nie. Gebühr immer: bis 10.000 → 3 %, bis 50.000 → 5 %, darüber 8 %. Darlehen mit 4–8 % Zinsen (legt der Geber fest), Raten jede Woche automatisch. Nur zwischen Speditionen mit gleicher Wirtschaft. Überweisungen zählen nie als Umsatz oder Gewinn für Ranglisten, Errungenschaften oder Level. FrachtKontor, FK-Markt, Divisionen und Partner zahlen weiter automatisch wie bisher.
- Dispatcher: Frachten mit eigenem Spezialauflieger (z. B. „Krone Cool Liner“, Autotransporter, Glas- und Wandplatten) wurden fälschlich als „DLC nicht installiert“ abgelehnt – behoben (ETS2: 31 Frachten, ATS: 19). Diese Frachten sind selbst ein Auflieger und gehen nur mit „Auflieger aus dem Spiel“ – dafür gibt es jetzt eine klare Meldung.
- FrachtKontor: Überführungsfrachten werden nicht mehr für eigene Auflieger geplant.
- Kilometer: Auf schnellen Strecken gingen bis zu 85 % der gefahrenen Kilometer verloren (z. B. 264 statt 1.926 km), dadurch auch falscher Verbrauch. Behoben – die Strecke einer Lieferung kommt jetzt 1:1 aus dem Lieferbericht des Spiels (genau die Kilometer, die das Spiel anzeigt).
- Neu: Tour pausieren mit zwei Profilen – fängst du in einem anderen Profil eine neue Tour an, wird die offene Tour pausiert statt abgebrochen. Lädst du ihr Profil wieder, geht sie genau dort weiter (Kilometer, Kraftstoff und Fahrzeit vom ersten Teil zählen mit, die Zeit dazwischen ist Pause). Beide Touren werden ganz normal gewertet. Höchstens zwei Touren gleichzeitig; eine pausierte Tour wartet höchstens 7 Tage, dann gilt sie als abgebrochen. Zu sehen im Launcher (Cockpit), als Hinweis im Spiel und im Fahrtenbuch („Pausiert“ bzw. „in 2 Teilen gefahren“).
- Alle bisherigen Touren wurden einmalig korrigiert: fehlende Kilometer werden aus dem Kilometerstand des Spiels nachgetragen. Ranglisten, Statistik, Level/XP und Errungenschaften rechnen damit überall mit den tatsächlich gefahrenen Kilometern; Divisions- und Saison-Aufgaben zählen ebenfalls die gefahrene Strecke. Geld und Abrechnungen bleiben unverändert.
- Neu: Hinweis „Anderer Lkw als im Fuhrpark“ beim Tourstart, wenn du eine andere Marke fährst als deinen zugewiesenen Lkw – mit Knopf „Chef fragen: kaufen“. Alle drei Lkw-Hinweise zeigen jetzt die Miete (z. B. −10 % vom Frachterlös). Abschaltbar unter Overlay Studio → Hinweise.
- Server: FrachtKontor-Pflege und -Angebote bis zu 50-mal schneller (vorher bis 7 Sekunden am Stück), mehr Arbeitsspeicher für die Website (8 GB). Server-Warnung „reaktion“ erst ab 3 Sekunden Verzögerung.
- Administration: In der Benutzerliste wurden die Knöpfe rechts abgeschnitten – sie brechen jetzt um.

## 1.6.79 – 2026-11-09 – Absturz behoben, Discord-Bot auf der Website

- Wichtig – Absturz behoben: Seit 1.6.76 lud die Auswahl der Divisionsaufträge alle passenden Frachtangebote auf einmal in den Speicher. Bei Millionen Frachtangeboten lief der Speicher voll, sobald jemand die Divisionen öffnete – der Server stürzte ab und startete immer wieder neu (Website nicht erreichbar, Fehler 502). Jetzt wird nur eine kleine Stichprobe gezogen: wenige MB statt Gigabyte, Millisekunden statt Sekunden.
- Server: Hänger-Melder – blockiert der Server länger als 10 Sekunden, steht in daten/protokolle/haenger.log sofort, welche Anfrage oder Aufgabe gerade lief. Stürzt er ab, schreibt er zusätzlich einen Absturzbericht in denselben Ordner.
- Server: Sicherungen laufen jetzt wirklich in einem eigenen Thread – im fertigen Server-Programm lief die Sicherung bisher trotzdem im Hauptthread. Die Website bekommt 8 GB Arbeitsspeicher statt 4 GB als Reserve.
- Neu für die Plattformleitung: Administration → Discord-Bot. Alle Einstellungen des SpedHub-Discord-Bots stehen jetzt auf der Website statt in der .env – Kanäle und Rollen werden aus Listen gewählt, Änderungen gelten im Discord nach spätestens einer Minute, ohne Neustart des Bots.
- Discord-Bot: Übersicht mit Zustand (online, Version), offenen Tickets, Beitritten, Schutz-Eingriffen und den letzten Ereignissen. Jedes Modul lässt sich mit einem Schalter an- und ausschalten.
- Discord-Bot: Willkommensnachricht, private Nachricht an neue Mitglieder und Abschiedsnachricht frei schreiben – mit Vorschau im Discord-Look. „#“ tippen fügt einen anklickbaren Kanal ein, „@“ eine Rolle. „Test an mich senden“ schickt die Nachricht zur Probe per DM.
- Discord-Bot: Ticket-Themen, Ticket-Panel und Rollen-Knöpfe auf der Website bearbeiten und mit einem Klick in einen Kanal setzen.
- Discord-Bot: neuer Schutz – Betrugslinks (gefälschte Discord-, Steam- und Nitro-Seiten) werden gelöscht, junge Discord-Konten markiert, bei vielen Beitritten in kurzer Zeit (Raid) werden Einladungen pausiert und das Team benachrichtigt.
- Discord-Bot: neues Protokoll im Team-Kanal – gelöschte und bearbeitete Nachrichten, Beitritte, Austritte und Rollenänderungen.
- Discord-Bot: Beim ersten Kontakt übernimmt SpedHub alle bisherigen Werte aus der .env. Token und Bot-Schlüssel bleiben nur in der .env. Dafür nötig: Bot-Version 1.4.0.
- Server: Die Website hat auf dem Server Vorrang vor anderen Programmen, und für Datei- und Sicherungsarbeit stehen mehr Hintergrund-Threads bereit.

## 1.6.78 – 2026-11-09 – FK-Markt und schnellere Sicherungen

- Neu: FK-Markt im FrachtKontor – Speditionen bieten geplante Kontor-Fahrten an, jede andere Spedition kann sie übernehmen. Unter FrachtKontor → FK-Markt: alle Angebote, eigene Angebote und übernommene Fahrten.
- FK-Markt anbieten: in einer geplanten Kontor-Fahrt „Im FK-Markt anbieten“ (Disposition). Der Anbieter legt seinen Anteil fest – 10 bis 40 % des Frachtlohns –, dazu die Frist zum Übernehmen und die Lieferfrist. Den größeren Teil bekommt immer die Spedition, die fährt.
- FK-Markt übernehmen: Die Fahrt wird zur eigenen Kontor-Fahrt der übernehmenden Spedition und wird wie gewohnt geplant, zugewiesen und per Alt+D gefahren. Sprit, Maut, Lohn und Miete trägt die fahrende Spedition; Events und Wochenaufgaben zählen für sie.
- FK-Markt abrechnen: Nach der Lieferung (vom Spiel gemeldet, mit Anti-Cheat) bekommt der Anbieter seinen Anteil als „Vermittlungsprovision FK-Markt“, bei der fahrenden Spedition steht er als „Anteil Anbieter FK-Markt“.
- FK-Markt Strafe: Wer übernimmt und storniert oder die Lieferfrist verpasst, zahlt 50 % des Frachtlohns an den Anbieter, bekommt automatisch eine 1-Stern-Bewertung, und die Fahrt geht als Entwurf an den Anbieter zurück. Übernimmt niemand bis zur Frist, kommt die Fahrt ebenfalls zurück.
- FK-Markt Bewertung: Nach jeder Lieferung bewerten sich beide Speditionen (1–5 Sterne, Stichworte, Kommentar). Bewertung, gelieferte Fahrten und Pünktlichkeit stehen an jedem Angebot.
- FK-Markt fair: nicht an eigene Speditionen (gleicher Inhaber, Mutter/Tochter, Busunternehmen) oder Speditionen mit gemeinsamen Mitgliedern, nur im gleichen Wirtschaftsmodus, höchstens 5 offene Angebote und 3 übernommene Fahrten je Spedition.
- Server: Die nächtliche Sicherung legt den Datenbank-Schnappschuss und die Prüfung jetzt in einem eigenen Thread an – der Server blieb dabei bisher bis zu 90 Sekunden stehen.
- Server: Die Zahlen der Spielwelt (Frachtmarkt, Welt-Status) werden im Hintergrund gezählt – der Frachtmarkt hing dabei bis zu 14 Sekunden.
- Server: Betriebsanalyse schneller (Rückladungen je Stadt über einen Index); im Bremsen-Protokoll steht jetzt jede Regel einzeln.
- FK-Markt Bewertungen: 24 Stunden nach der Lieferung kommt eine Erinnerung, dazu ein Hinweis in der Zentrale. Wer mehr als 2 Bewertungen länger als 48 Stunden offen hat, kann im FK-Markt nichts Neues anbieten oder übernehmen, bis er bewertet hat – laufende Fahrten und Geld bleiben unberührt.
- FK-Markt Bewertungen: Ohne Bewertung vergibt SpedHub nach 72 Stunden automatisch Sterne nach den Fakten (pünktlich und ohne Schaden = 5 Sterne), sichtbar als „automatisch“. Am Angebot steht, wie viele ihrer Fahrten eine Spedition selbst bewertet hat. Neuer Reiter „Zu bewerten“ im FK-Markt.
- Neues Abzeichen „Fairer Partner“ für 10 selbst bewertete FK-Markt-Fahrten.
- Launcher unter Linux (z. B. CachyOS): Die Einstellung heißt jetzt „Beim Anmelden am System starten“ statt „Mit Windows starten“ – der Autostart funktioniert dort wie gewohnt.
- Launcher: Der Bereich „Ingame-Karte für die Live-Karte“ erscheint nur noch für Administratoren der Plattform. Behoben: Dort stand „nullnullnull“.
- Server: Hänger-Wächter – antwortet der Server 3 Minuten lang nicht, startet der Dienst ihn automatisch neu (protokolliert). Dazu ein kurzer nächtlicher Neustart um 04:30 (nach der Sicherung, wartet, bis sie fertig ist).
- Server: Nach einem Start laufen die stündlichen Aufgaben erst nach 5 Minuten – zuerst verbinden sich alle Launcher in Ruhe.
- Discord-Bot: In den Errungenschaften stand „{n}“ statt der Zahl (z. B. „Fahre {n} Touren …“) – jetzt steht die richtige Zahl drin.
- Server: Keine großen stündlichen Durchläufe mehr – Divisionsaufträge entstehen bei Bedarf, sobald jemand der Spedition die Divisionen öffnet (höchstens alle 15 Minuten je Spedition). Die übrigen Aufgaben laufen versetzt: FrachtKontor-Pflege alle 3 Stunden (1, 4, 7 … Uhr), Betriebsanalyse alle 6 Stunden (2, 8, 14, 20 Uhr), Divisions-Rückfall alle 6 Stunden (5, 11, 17, 23 Uhr) – nie zusammen und nie mit der Sicherung um 3 Uhr.
- Kontor-Entwürfe bleiben 48 statt 6 Stunden erhalten; wird einer verworfen, bekommt der Fahrer eine Nachricht. Auf stornierten Kontor-Fahrten steht jetzt der Grund.
- Neu: Lkw-Hinweis beim Tourstart – passt das Kennzeichen im Spiel nicht zum eigenen Lkw oder ist kein Lkw zugewiesen, erscheint mittig im Spiel ein Fenster (auch bei ausgeschaltetem Overlay) mit „Kennzeichen übernehmen“ bzw. „Chef fragen“, „Später“ und „Nicht mehr anzeigen“ – per Klick oder Taste 1/2/3. Bereits gebuchte Lkw-Miete wird beim Übernehmen erstattet. Dieselben Knöpfe stehen im Fahrtenbuch bei der Tour.
- Launcher: Telemetrie und Overlay laufen weiter, auch wenn der Server kurz hängt – Serveranfragen laufen jetzt im Hintergrund. Das Spiel gilt erst nach 45 statt 15 Sekunden ohne Daten als beendet (Ladebildschirme).
- „Protokoll an den Administrator senden“ landet jetzt als Support-Ticket (an das offene Ticket angehängt oder als neues Ticket „Launcher-Protokoll“) – vorher nur im Fehlerprotokoll.

## 1.6.77 – 2026-11-08 – Eigene Kontor-Fahrten, Tour-Prüfung, keine doppelten Namen

- Keine doppelten Namen mehr: Ein Anzeigename kann nur noch einmal vergeben werden – bei der Registrierung (auch mit Steam) und beim Umbenennen im Profil. Verglichen wird so, wie man es liest: „Moshpit Jim“, „moshpit_jim“ und „MoshpitJim“ gelten als gleich, ebenso Groß-/Kleinschreibung, Akzente und Zeichen wie . _ -.
- Keine doppelten Speditionsnamen: Beim Gründen und Umbenennen einer Spedition oder eines Busunternehmens prüft SpedHub, ob es den Namen schon gibt (auch anders geschrieben, z. B. „RGV Logistik“ und „R.G.V.-Logistik“).
- Bestehende Konten und Speditionen behalten ihren Namen – geprüft werden nur neue Namen und Umbenennungen.
- Fuhrpark: Lkw leichter zu finden – der Scania von 2016 heißt jetzt „S (2016)“ und „R (2016)“ (vorher „Next Generation“), der aktuelle Volvo „FH (FH5 / FH6)“ (vorher nur „FH“). Bereits gekaufte Lkw behalten ihre Bezeichnung.
- Neu für Admins und das Support-Team: Tour-Prüfung unter Administration bzw. SpedHub-Support. Fahrer (Name, Benutzername) oder Spedition (Name, Kürzel) suchen, Touren nach Zeitraum, Status, Fracht, Stadt oder Kennzeichen filtern – mit „Nur Touren mit Problem“.
- Tour-Prüfung: Je Tour steht im Klartext, was vom Spiel ankam und warum sie nicht abgerechnet oder gewertet wurde – z. B. Lieferung nie beim Server angekommen, Anti-Cheat, wartet auf Prüfung, fürs Saison-Event zu kurz oder zu viel Schaden, und warum der Lkw als Miete statt als eigener gerechnet wurde (mit Lösung). Nur ansehen, die Spedition muss nicht zustimmen.
- FrachtKontor: Neu „Eigene Fahrt planen“ – Start (Stadt und Firma), Ziel und Fracht selbst wählen, aus den echten Spieldaten. Vorschau mit Strecke, Gewicht, Aufbau und Frachtlohn (in der Realwirtschaft mit „Lohnt sich die Tour?“). Vorschläge, welche Ziele die Startfirma im Spiel beliefert, sind mit einem Klick übernommen.
- Eigene Fahrten laufen wie Angebote: mehrere Ladungen in einer Fahrt, Überführung des SpedHub-Aufliegers wird automatisch eingeplant, Zuweisen und Etappen im Ingame-Dispatcher (Alt+D), Abrechnung wie gewohnt. Der Frachtlohn wird genauso berechnet wie bei Angeboten. Eigene Fahrten sind mit „Eigene Fahrt“ markiert.
- Wo die Disposition alle Kontor-Fahrten plant, können Fahrer keine eigenen Fahrten anlegen – wie bei den Angeboten.

## 1.6.76 – 2026-11-08 – Busunternehmen, Support-Team, schnellerer Server

- Neu: Busunternehmen – ersetzt die Tochtergesellschaft. Der Inhaber gründet es unter Firma → Busunternehmen, höchstens eins je Spedition. Ohne Busunternehmen bleibt alles wie bisher: Lkw- und Bus-Touren zählen in der Spedition.
- Busunternehmen: gehört fest zur Spedition – kein Firmenwechsel. Die Leitung schaltet Busfahrer frei; nur deren Bus-Touren zählen im Busunternehmen, ihre Lkw-Touren und die Bus-Touren aller anderen bleiben in der Spedition.
- Busunternehmen: eigenes Konto ohne extra Startkapital. Geld lässt sich in beide Richtungen umbuchen (Finanzen verwalten) – Umbuchungen zählen nicht als Gewinn oder Verlust.
- Busunternehmen: Übersicht mit Bus-Touren, Kilometern, bedienten Halten, Vollständigkeit und Pünktlichkeit, Busfahrer-Liste und letzte Bus-Touren. Fahrer finden es unter Division → Busbetrieb.
- Busfahrer bekommen im Busunternehmen nur den leistungsabhängigen Lohn (je km, je Tour, Boni) – Festgehalt und Stundenlohn zahlt weiter die Spedition, nichts doppelt. Wer die Spedition verlässt, ist auch kein Busfahrer mehr.
- Ranglisten → Spedition Community: neuer Umschalter „Speditionen | Busunternehmen“ – Busunternehmen haben ihre eigene Rangliste.
- Bestehende Tochtergesellschaften laufen weiter. Der Inhaber kann eine davon unter Firma → Busunternehmen in sein Busunternehmen umwandeln. Neue Tochtergesellschaften gibt es nicht mehr.
- Öffentliches Profil: Die Spedition zeigt ihren Busbetrieb, das Busunternehmen seine Spedition. Busunternehmen stehen nicht als eigene Firma im Verzeichnis.
- Server schneller: Die stündlichen Divisionsaufträge zogen ihre Strecken bisher mit einer Sortierung über alle Frachtangebote – der Server hing dabei jede Stunde 8 bis 30 Sekunden. Jetzt werden Strecken gezielt gezogen und 3 Stunden zwischengespeichert (im Test mit 550.000 Frachtangeboten: von 9,5 s auf 1,6 s insgesamt, je Spedition höchstens 0,3 s).
- Server schneller: FrachtKontor-Pflege läuft je Spedition mit Pausen – statt bis zu 9 Sekunden am Stück höchstens noch Bruchteile einer Sekunde.
- Server schneller: Städteliste des FrachtKontors, Zahlen der Spielwelt (Frachtmarkt, Welt-Status) und die Frachtangebote je Stadt werden länger zwischengespeichert – die regelmäßigen Bremsen von 0,6 bis 1 Sekunde kommen deutlich seltener.
- Neu: SpedHub-Support-Team – Admins machen Helfer unter Administration → Benutzer & Firmen mit „Zum Support“ zum Team. Der Support sieht nur den Bereich „SpedHub-Support“ mit Support (Tickets, Support-Sitzungen), Benutzer & Firmen, Anti-Cheat und Community-Livestreams und kann diese komplett nutzen.
- Support-Team: Server, Einstellungen, Sicherungen, Updates, Spenden und alle anderen Admin-Bereiche bleiben Admins vorbehalten. Rollen vergibt nur ein Admin, und Konten von Admins oder vom Team kann der Support nicht sperren, löschen oder deren Passwort zurücksetzen.
- Support-Team: bekommt neue Support-Tickets wie die Admins als Benachrichtigung.

## 1.6.75 – 2026-11-08 – Zuverlässige Updates, Einstellungen springen nicht mehr

- Behoben: Launcher 1.6.73 und 1.6.74 konnten keine Updates laden (Fehler „app-update.yml“ fehlt) – die Update-Beschreibung fehlte im Installer. Der Installer bringt sie wieder mit, und der Launcher legt sie zur Sicherheit selbst an, falls sie fehlt.
- Launcher-Updates zuverlässiger: Klappt ein Update nicht (z. B. Server kurz nicht erreichbar), versucht der Launcher es nach 1, 3 und 10 Minuten erneut statt erst nach 20 Minuten. Hängt ein Download, wird er neu angestoßen.
- Server: Einmalige Aufgaben nach einem Update (z. B. Touren einsortieren, Arbeitsverträge anlegen) laufen in kleinen Schritten – der Server bleibt dabei erreichbar, kein Fehler 502 mehr nach dem Neustart.
- Behoben: In den Launcher-Einstellungen sprang die Seite nach oben, sobald nach Updates gesucht oder ein Update geladen wurde. Jetzt wird nur noch die Update-Karte aktualisiert – die Seite bleibt stehen und der Fortschritt läuft sichtbar mit.
- Launcher: Mehrere Aktualisierungen derselben Seite kurz hintereinander werden zusammengefasst – die Scrollposition bleibt erhalten.

## 1.6.74 – 2026-11-08 – Fairfahrer & Raser, Arbeitsvertrag, Ingame-Navi mit Maus

- Neu: Fairfahrer- und Raser-Ranglisten (Abstimmung der Community). Grenze ETS2 100 km/h, ATS 80 mph. Wer schneller fährt, bekommt einen 10-Sekunden-Warner – wieder darunter, passiert nichts. Nach 10 Sekunden am Stück wird die Tour zur Raser-Tour, nur diese eine Tour. Abgebrochene Touren werden nicht gewertet.
- Ranglisten: neuer Umschalter „🟢 Fairfahrer | 🔴 Raser“ in Meine Spedition, Fahrer Community, Spedition Community und Realwirtschaft (Portal und Launcher), voreingestellt ist Fairfahrer. Fahrer und Speditionen stehen in beiden Listen – jeweils mit ihren Touren, Kilometern, Gewinn und Erlös. „Du bist auf Platz …“ bezieht sich auf die gewählte Liste.
- Alle bisherigen Touren wurden einsortiert: anhand der Höchstgeschwindigkeit (über der Grenze = Raser-Tour). Sie sind im Fahrtenbuch mit ↺ markiert.
- Fahrtenbuch: neue Spalten „Status“ (🟢 Fair, 🔴 Raser oder „Keine Wertung“) und „Max. Tempo“ (bei Raser-Touren rot). Die bisherige Status-Spalte heißt jetzt „Lieferstatus“.
- Tour-Abrechnung: Box unter der Karte mit Höchstgeschwindigkeit, Grenze und ob die Tour für die Fairfahrer- oder Raser-Rangliste zählt (bei Raser-Touren mit der Spielzeit des Verstoßes). Oben steht als Abzeichen der Wirtschaftsmodus der Spedition – „Realwirtschaft“ oder „SpedHub Standard“ – und dazu eine neue Kachel „Wirtschaft“.
- Live-Anzeige im Overlay, im Streamer-Overlay (OBS) und im Cockpit: 🟢 FAIR, ⚠️ Countdown „Sek. bis Raser-Tour – runter auf 100!“ (ATS: 80 mph) und 🔴 RASER-TOUR. Im Spiel erscheint der Warner mit Countdown oben. Das Cockpit sagt an: „Achtung, zu schnell. Noch 10 Sekunden, dann wird die Tour als Raser-Tour gewertet.“
- Cockpit: Das SpedHub-Logo steht jetzt in jedem Tab in der linken Spalte – im Fenster, auf dem Tablet und im Ingame-Navi.
- Ingame-Navi: Spotify, Amazon Music, YouTube und YouTube Music spielen jetzt auch, wenn nur das Navi im Lkw läuft – ohne offenes Cockpit-Fenster. Der Ton kommt über Windows. Einmal anmelden musst du dich weiterhin im Cockpit-Fenster am PC.
- Ingame-Navi (Plugin 0.2.0): Neue Maus-Bedienung – kurzer Rechtsklick, und die Maus gehört dem Navi: Ein Mauszeiger erscheint direkt auf dem Navi, Linksklick klickt, das Mausrad scrollt. Die Kamera dreht sich dabei nicht mit. Nochmal kurz rechts klicken oder Esc gibt die Maus ans Spiel zurück. Funktioniert jetzt auch, wenn die Maus im Spiel die Kamera dreht, und mit zwei Monitoren.
- Ingame-Navi (Plugin 0.2.0): Behoben – bei manchen Mods (z. B. mit eigenen Grafiken) fehlten mit dem Plugin Kamera-Spiegel und Himmel. Das Plugin übernimmt jetzt nur noch sein eigenes Navi-Bild.
- Ingame-Navi (Plugin 0.2.0): Tempo des Mauszeigers einstellbar in SpedHubNavi.ini unter [maus] tempo.
- Neu: Arbeitsvertrag – entsteht automatisch beim Eintritt in eine Spedition und ist von Spedition und Fahrer digital signiert. Drin steht alles, was die Spedition festlegt: Vergütung, Rolle, Position, Abteilung, Niederlassung, Wirtschaftsmodus, Einstellungen und Firmenregeln.
- Arbeitsvertrag: Ändert die Spedition davon etwas, entsteht automatisch eine neue Version – der Fahrer bekommt eine Nachricht, ältere Versionen bleiben im Archiv. Bestehende Fahrer bekommen ihren Vertrag einmalig mit ihrem Eintrittsdatum.
- Arbeitsvertrag als PDF mit Firmenlogo und SpedHub-Wasserzeichen: unter Personalakte (Fahrer) und bei jedem Mitarbeiter unter Personal (Leitung). Ein Prüf-Link auf dem PDF zeigt, ob der Vertrag echt und aktuell ist.
- Firmen- und Freelancer-Ausweis: SpedHub-Logo als feines Wasserzeichen im Hintergrund und neuer Knopf „Ausweis herunterladen (PNG)“ – scharf in 1600 × 1000, zum Teilen in Discord.
- Behoben: Am Handy rutschten Personalnummer, Eintritt und Spiele auf dem Ausweis unter die Fußleiste. Auf schmalen Bildschirmen zeigt der Ausweis jetzt die zwei wichtigsten Felder und kürzt lange Rollen.
- Behoben: Auf der Seite Personalakte stand beim Ausweis „Level [object Object]“.

## 1.6.73 – 2026-11-08 – Ingame-Navi und Spotify im Cockpit

- Neu: SpedHub Ingame-Navi – das Cockpit direkt auf dem Navi-Bildschirm im Lkw (ETS2, DirectX 11). Karte mit Route, Tacho, Auftrag, Lenkzeiten, Radio und Musik-Apps live im Spiel. Dafür gibt es das SpedHub-Navi-Plugin im SpedHub-Discord: SpedHubNavi.dll in den Ordner „Euro Truck Simulator 2\bin\win_x64\plugins“ legen, SpedHub starten, fertig.
- Ingame-Navi bedienen: kurzer Rechtsklick schaltet die Maus-Bedienung an oder aus, dann mit Linksklick direkt auf das Navi klicken – Tabs wechseln, Radio und Musik steuern, Regler ziehen. Rechte Maustaste halten bleibt Umschauen wie gewohnt. Ohne laufenden Launcher zeigt das Navi einen Hinweis; zum Entfernen die Datei einfach wieder löschen.
- Spotify und Amazon Music laufen jetzt direkt im Cockpit-Fenster – genau wie YouTube und YouTube Music. SpedHub bringt dafür den nötigen Abspiel-Baustein für geschützte Musik mit. Einmal im Fenster anmelden, die Anmeldung bleibt gespeichert.
- Apps im Cockpit: Die Google-Anmeldung für YouTube und YouTube Music klappt jetzt (vorher „Dieser Browser ist möglicherweise nicht sicher“), ohne Flackern.
- Apps im Cockpit: In YouTube Music funktionieren „Nächster Song“ und „Vorheriger Song“ jetzt zuverlässig, auch per Sprache.
- Apps im Cockpit: Der Lautstärkeregler steuert jetzt zuverlässig die App, die gerade im Cockpit läuft – auch per Sprache („Hey Cockpit, Musik auf 30 Prozent“).

## 1.6.72 – 2026-11-08 – Musik-Apps im Cockpit

- Cockpit (Testversion): Neuer Tab „Apps“ neben dem Radio – Spotify, Amazon Music, YouTube und YouTube Music. Zeigt Song, Künstler, Cover und Fortschritt; Pause/Weiter, nächster und vorheriger Song, Lautstärke nur der Musik-App (das Spiel bleibt gleich laut). Auch auf Tablet und Handy.
- Song suchen und direkt abspielen: im Tab „Apps“ eintippen oder sagen „Hey Cockpit, spiel Thunderstruck auf Spotify“. Spotify und Amazon Music als App am PC, YouTube und YouTube Music im Browser. Beim Suchen kommt die App kurz nach vorn, danach holt das Cockpit das Spiel zurück.
- Hey Cockpit: Neue Befehle „Musik Pause“, „Musik weiter“, „Nächster Song“, „Song nochmal von vorn“, „Musik lauter/leiser“, „Spotify öffnen“ und „Was läuft gerade?“ (auch für die Musik-Apps).
- Hey Cockpit: „Pause“ (oder „Ich bin im Discord“, „Nicht zuhören“) beendet jetzt das Zuhören – vorher wurde es als Frage nach der Lenkzeit-Pause verstanden. Im Gespräch antwortet das Cockpit nicht mehr auf Sätze, die es nicht versteht (z. B. wenn du mit anderen redest), und hört nach drei solchen Sätzen von selbst auf.
- Hey Cockpit: „Spiel meine Lieblingssongs“ startet deine Lieblingssongs in Spotify, YouTube Music oder YouTube (gewählte App) – nicht mehr das Radio. „Spiel meine Playlist Trucker Hits“ startet deine eigene Playlist. Im Tab „Apps“ gibt es dafür den Knopf „Meine Lieblingssongs“.
- Hey Cockpit reagiert nur noch, wenn du „Hey Cockpit“ sagst – kein dauerhaftes Zuhören mehr nach einer Antwort (der Gesprächsmodus ist für alle ausgeschaltet und lässt sich in den Cockpit-Einstellungen wieder einschalten). Das Weckwort wird auch erkannt, wenn die Erkennung es etwas anders schreibt („Kokpit“, „Cockpid“ …).
- Bessere Spracherkennung: neue Stufe „Beste Erkennung (Turbo)“ in den Cockpit-Einstellungen (547 MB, für schnelle PCs). Längere Sätze werden nicht mehr zu früh abgeschnitten, und Musik-Befehle werden genauer erkannt.
- Apps im Cockpit: Lautstärkeregler für die Musik-App (Schieber plus −/+), zeigt die aktuelle Lautstärke. Per Sprache: „Musik auf 40 Prozent“, „Mach die Musik lauter“, „Dreh die Musik runter“ – läuft das Radio nicht, gelten auch „Lauter“, „Leiser“ und „Lautstärke 50 Prozent“ für die Musik-App.
- Die KI im Cockpit (wenn eingeschaltet) kann jetzt auch Musik-Apps bedienen: Songs und Playlists starten, Pause, Weiter, nächster Song, Lautstärke – auch bei frei formulierten Sätzen.
- Apps im Cockpit: Das Cover des laufenden Songs wird jetzt angezeigt.
- Hey Cockpit: Wer erst „Hey Cockpit“ sagt und dann den Befehl, wird jetzt zuverlässig verstanden – das Cockpit wartet 15 Sekunden auf den Befehl, gemessen ab dem Sprechen (vorher gingen Befehle verloren, wenn die Erkennung länger brauchte). „Danke“ oder „Cockpit beenden“ wirken nur noch nach „Hey Cockpit“, nicht bei normalem Reden.
- Hey Cockpit versteht mehr: „Spiel Helene Fischer“ sucht den Song in der gewählten Musik-App (wenn es keinen Radiosender so gibt), „Spiel in Spotify …“, „Starte Spotify Lieblings-Playlist“, „Volle Lautstärke“, „Lautstärke 10 Prozent“. Doppelt erkannte Sätze werden zusammengefasst. Die KI stellt die Lautstärke ohne Zahl nicht mehr auf 10 %.
- Apps im Cockpit: YouTube läuft jetzt als Video direkt im Cockpit-Fenster – mit Zurück, Startseite, Pause/Weiter, nächstes Video, Vollbild und Lautstärke. Suchen startet das erste passende Video, „Meine Lieblingssongs“ spielt deine „Mag ich“-Videos. Die YouTube-Anmeldung bleibt gespeichert.
- Hey Cockpit: Sobald du Spotify, YouTube, YouTube Music oder Amazon Music nennst, bedient das Cockpit nur diese App – keine Internetsuche, keine KI-Antwort, kein Radio. Zum Beispiel „Spiel auf Spotify Böhse Onkelz Erinnerung“, „Spotify Pause“, „Spotify auf 30 Prozent“, „Öffne Amazon Music“.
- Apps im Cockpit: YouTube Music läuft jetzt genauso direkt im Cockpit-Fenster – Songs suchen und abspielen, Lieblingssongs („Mag ich“), Pause/Weiter, nächster und vorheriger Song, Lautstärke. Auch per Sprache: „Hey Cockpit, spiel Thunderstruck auf YouTube Music“.
- Hey Cockpit mit eigenem Namen: In den Cockpit-Einstellungen beim Sprachassistenten einen beliebigen Namen eintragen (z. B. „Jarvis“, „Brummi“) – dann reagiert er auf „Hey Jarvis“ bzw. einfach „Jarvis“. Kleine Hörfehler werden verziehen, „Hey Cockpit“ geht immer zusätzlich.

## 1.6.71 – 2026-11-07 – Standardkarte und ProMods getrennt

- Standardkarte und Kartenmods getrennt: Speditionen auf der Standardkarte sehen keine Städte mehr, die es nur in Kartenmods wie ProMods gibt – weder im Frachtmarkt, FrachtKontor, bei Divisionsaufträgen und Tourvorschlägen noch in den Auswahllisten der Disposition. SpedHub lernt das aus den Spielständen der Fahrer: Eine Stadt, die nur in Spielständen mit ProMods vorkommt, gilt als Mod-Stadt.
- Kartenbasis der Spedition: einstellbar unter Firma → Einstellungen → Divisionen (Standardkarte oder ProMods). Ist nichts eingestellt, entscheidet die Mehrheit der Fahrer (ihr letzter Spielstand mit oder ohne ProMods). Offene Divisionsaufträge mit Mod-Städten werden bei Standard-Speditionen automatisch ersetzt.
- Dispatcher – eigener Auflieger: Beim Übernehmen eines Auftrags (z. B. FrachtKontor-Etappe) wird jetzt die richtige Startfirma vorgewählt, auch wenn sie gerade keine Angebote im Frachtmarkt hat, und die Fracht aus dem Auftrag übernommen. Gibt es eine Stadt im eigenen Spielstand nicht (Karten-DLC oder Kartenmod wie ProMods fehlt), sagt der Dispatcher das jetzt klar, statt die Felder leer zu lassen.

## 1.6.70 – 2026-11-07 – SpedHub Realwirtschaft

- SpedHub Realwirtschaft: Zweiter Wirtschaftsmodus für Speditionen – „SpedHub Standard“ (wie bisher) oder „SpedHub Realwirtschaft“ mit echten Frachtpreisen: höchstens 4,00 €/km in ETS2 und 8,00 $/mi in ATS statt des Spielerlöses.
- Wirtschaftsmodus wählen: beim Gründen einer Spedition, einmalig im Hinweis nach diesem Update und unter Firma → Wirtschaftsmodus (in den ersten 14 Tagen sofort, danach zum nächsten Monatsanfang).
- Realwirtschaft: Divisionspreise und -prämien, Event-Prämien und der Leihfahrer-Lohn passen sich an die echten Frachtpreise an.
- Realwirtschaft: Strenge Regeln – höchstens 95 km/h in ETS2 und 130 km/h (80 mph) in ATS. Wer länger als 10 Sekunden schneller fährt, bekommt keinen Bonus „Sicherer Fahrer“ und 10 % Abzug vom Frachterlös. Der Launcher erkennt den Modus der Spedition selbst und warnt mit Countdown an der richtigen Grenze.
- Bonus „Sicherer Fahrer“ in ATS: Die Grenze im Standard-Modus liegt jetzt bei 150 km/h (vorher 100 km/h).
- Realwirtschaft: Weniger Miete ohne eigene Ausstattung – Lkw-Miete 3 % (statt 10 %) und Mietniederlassung 2 % (statt 5 %) vom Frachterlös.
- Realwirtschaft: Bonus „Sicherer Fahrer“ +10 % (statt +5 %) – wer sich an 95 km/h (ATS 130 km/h) hält, bekommt mehr.
- Nur in der Realwirtschaft – Division → Effizienz-Logistik: kostenlose Division mit fünf Wochenzielen (Gewinn je km, Verbrauch, keine Bußgelder, Touren ohne Schaden, wenig Leerkilometer), je erreichtem Ziel 2.000 €.
- Nur in der Realwirtschaft – Disposition → Tourrechner „Lohnt sich die Tour?“: Erlös minus Sprit, Maut, Fahrerlohn und Verschleiß. Das Ergebnis steht auch direkt an jedem FrachtKontor-Angebot (Portal und Launcher).
- Nur in der Realwirtschaft – Finanzen → Wochenbericht: Gewinn und Kosten je km, größte Kostenposten, Leerkilometer, Verbrauch und höchste Schadenskosten der Woche.
- Nur in der Realwirtschaft – Büro → Gebrauchtmarkt: jede Woche sechs gebrauchte Lkw 40–70 % unter Neupreis, dafür mit mehr Kilometern und 50 % schnellerem Verschleiß. Gekaufte Lkw sind in der Fahrzeugliste als „Gebraucht“ gekennzeichnet.
- Spritspar-Abzeichen: Der sparsamste Fahrer jeder Woche bekommt ein Abzeichen und eine Nachricht – zu sehen unter Ranglisten → Meine Spedition und im Wochenbericht.
- Neue Rangliste „Realwirtschaft“ unter Ranglisten: Speditionen im Realwirtschafts-Modus nach Gewinn, Gewinn je km und Marge.
- Administration: Suchleiste in der Firmenübersicht (Name, Kürzel, Inhaber) und Wirtschaftsmodus je Spedition jederzeit sofort änderbar.
- Leitstand: Die Meldung „Lkw brauchen eine Wartung“ verschwindet jetzt, sobald der Lkw gewartet oder repariert ist (auch verkaufte oder stillgelegte Lkw lösen keine Meldung mehr aus). Die Meldung nennt außerdem, welche Lkw es betrifft.
- Overlay: Positionen links, oben mittig und unten links werden zuverlässig übernommen – auch wenn „im Spiel frei verschieben“ noch eingeschaltet war.
- Launcher: Im Overlay Studio und in den Einstellungen bleibt die Seite nach einem Klick stehen, statt zu springen.
- Pinnwand (Portal und Launcher): Lange Beiträge werden ab 6 Zeilen gekürzt – mit „Mehr anzeigen“ klappt der ganze Text auf.
- Pinnwand: Formatierung wie bei Discord – **fett**, *kursiv*, __unterstrichen__, ~~durchgestrichen~~, ||Spoiler||, `Code`, Codeblöcke, Überschriften (#), Zitate (>), Listen (-), kleiner Text (-#) und Links mit eigenem Text [Text](Link).
- Pinnwand: Fotos bis 50 MB hochladen – auch animierte GIFs (PNG, JPG, WEBP, GIF), mit Fortschrittsanzeige.
- Profil → Fahrtenbuch: Ein Klick auf eine Fahrt öffnet wieder die Fahrt im Detail (vorher „Seite nicht gefunden“).
- Administration → Benutzer & Firmen → Gelöscht: Konten, die ihr Besitzer selbst gelöscht hat, und Speditionen, die ihr Inhaber selbst aufgelöst hat, lassen sich endgültig aus der Datenbank entfernen. Andere Konten werden nie automatisch gelöscht.
- Fahrtenschreiber: Neuer Verlauf der Lenk- und Ruhezeiten der letzten 3 Spielwochen – Tag für Tag als Zeitleiste mit Strecke, Fracht und Gewicht, Tagessummen, Wochen- und Doppelwochen-Lenkzeit und markierten Verstößen. Ein Klick auf einen Tag zeigt jede Fahrt, Arbeit, Pause und Ruhezeit mit Uhrzeit (Spielzeit).
- Der Verlauf steht überall, wo der Fahrtenschreiber auftaucht: im Launcher, im Cockpit (auch auf Tablet und Handy) und im Portal unter Profil → Fahrtenschreiber.
- Neuer Firmenausweis im Look eines echten Ausweises: Logo und Farben der Spedition, Profilbild, Name, Rolle, Kennzahlen und Level. Freelancer bekommen einen eigenen Freelancer-Ausweis mit Fahrer-ID.
- Fahrtenschreiber: Feste Ladezeit – das Spiel lässt beim Laden keine Zeit vergehen. Darum zählen je Tour 30 Minuten Beladen (direkt vor der Abfahrt) und 30 Minuten Entladen (direkt nach der Lieferung) als Arbeit. Lenkzeit wird dabei nie ersetzt; im Verlauf steht „Beladen“ bzw. „Entladen“.
- Anti-Cheat behoben: Auflieger-Mods wurden teils fälschlich als Wirtschafts-Mod erkannt. Viele Auflieger-Mods definieren Frachten mit größeren Einheiten (z. B. 1 Einheit = 5 t) – der Lohn je Einheit ist dann höher, je Tonne aber gleich. Der Launcher vergleicht jetzt den Frachtlohn je Tonne.
- Start (Launcher und Portal): Automatische Divisionsaufträge heißen unter „Als Nächstes“ jetzt „Auto-Auftrag · Name der Division“ – damit sie nicht mit den Wochenaufgaben verwechselt werden.
- Start: Bei den Wochenaufgaben gibt es jetzt einen Knopf „Übernehmen“ – die Aufgabe liegt dann als fertige Tour in deinem Dispatcher (im Spiel Alt+D).

## 1.6.69 – 2026-11-07 – Städtesuche im FrachtKontor und schönere Discord-Meldungen

- FrachtKontor (Launcher und Portal): Standort-Stadt per Name suchen – ganzen Namen oder einen Teil eintippen (z. B. „dort“ → Dortmund, „malmo“ → Malmö), statt nur nach dem Anfangsbuchstaben.
- SpedHub-Discord: Lieferungen im Live-Kanal zeigen oben die Spedition mit Firmenlogo, darunter klein den Fahrer – dazu alle Kennzahlen und die Routenkarte wie bei den Webhooks. Fahrer ohne Spedition erscheinen als „SpedHub Freelancer“.
- SpedHub-Discord: Freie Fahrten ohne Fracht werden im Live-Kanal nicht mehr gemeldet.
- SpedHub-Discord: „fahren gerade“ zeigt jetzt dieselbe Zahl wie „Fahrer live“ im Portal – Fahrer in Pause und mit verborgenem Profil zählen mit (Namen bleiben verborgen), der Zähler aktualisiert sich alle 5 Minuten.
- SpedHub Freelancer: Die Freelancer-Rangliste (Portal, Launcher und Discord) zeigt nur noch Fahrer, die gerade Freelancer sind, und zählt nur Touren, die als Freelancer gefahren wurden – wer fest in einer Spedition fährt, steht nicht mehr drin.
- SpedHub-Discord: Die Rolle „🚛 Unterwegs“ bekommen jetzt alle Fahrer, die gerade fahren – nicht mehr nur die ersten 25 (Discord-Bot 1.3.1).
- SpedHub-Discord: Die Freelancer-Rangliste zeigt nur Fahrer, die ihr Profil freigegeben haben.

## 1.6.68 – 2026-11-07 – SpedHub Freelancer und Leihfahrer

- Neu: SpedHub Freelancer – SpedHub geht jetzt auch ohne Spedition. Wer keiner Spedition angehört, ist automatisch Freelancer und fährt sofort los. Beim ersten Start fragt SpedHub „Wie möchtest du fahren?“: Freelancer (Standard), Spedition suchen oder Spedition gründen. Wechseln geht jederzeit; wer eine Spedition verlässt, ist automatisch wieder Freelancer.
- Lohn, Ruf und Fachgebiet: Jede normale Ingame-Fracht bringt einen festen Lohn je Tour und Kilometer aufs Freelancer-Konto. Der Ruf entsteht aus Pünktlichkeit, Frachtschaden und den Bewertungen der Speditionen, das Fachgebiet automatisch aus den gefahrenen Frachten. Freelancer haben eine eigene Rangliste und erscheinen in keiner Speditions- oder Divisions-Rangliste.
- Freelancer-Division: Jeden Montag 5 neue Wochenaufgaben, gemischt aus allen Tourarten. Mitmachen ist freiwillig – Anmeldung per Klick bis Mittwoch 23:59; wer nicht teilnimmt, wird nicht bestraft. Wer teilnimmt, wird sonntags wie bei den Divisionen der Speditionen abgerechnet: 100 % volle Prämie, ab 80 % anteilig, darunter Strafe (25 % der Prämie). Prämien etwa die Hälfte einer echten Division, kein Division-Level, keine Teamaufgaben.
- Neu für Speditionen: Menüpunkt „Leihfahrer“ (Leitung, direkt unter Partner). Dort stehen alle Freelancer mit Ruf, Fachgebiet und Leistung der letzten 30 Tage. Anfragen für eine Anzahl Touren oder einen Zeitraum, auf Wunsch nur für eine bestimmte Division. Höchstens 5 offene Anfragen je Spedition, ein Freelancer immer nur in einem Einsatz.
- Springer-Einsatz: Nimmt der Freelancer an, ist er für die Dauer des Einsatzes Mitglied mit der Rolle „Springer“ (ohne Verwaltungsrechte). Seine Touren zählen für die Spedition und ihre Division. Die Spedition zahlt nach jeder Tour den Lohn (fester Freelancer-Satz je Tour + km) und eine Gebühr von 15 % des Frachterlöses – beides erscheint in den Finanzen als „Leihfahrer: Lohn“ und „Leihfahrer: Gebühr vom Frachterlös“.
- Fest übernehmen: Nach der 5. Fracht bei einer Spedition fragt SpedHub den Springer, ob er fest dazu möchte. Sagt er ja, entscheidet die Speditionsleitung: fest übernehmen oder ablehnen – dann gibt es 14 Tage keine Springer-Einsätze dieses Fahrers bei der Spedition. Nach jedem Einsatz bewerten sich beide Seiten mit Sternen.
- Launcher: Auf der Startseite gibt es für Freelancer eine eigene Karte mit Lohn, Ruf, Rang, Springer-Anfragen (annehmen oder ablehnen), der Frage „fest dazu?“ und den Wochenaufgaben zum Teilnehmen.
- Discord-Bot 1.3: Lieferungen im Look der Speditions-Webhooks (Spedition mit Logo, alle Kennzahlen, Routenkarte), Live-Ranglisten für Fahrer und Speditionen, „Gerade unterwegs“-Tafel, Leihfahrer- und Freelancer-Tafel, Zähler-Kanäle, automatische Rollen (Unterwegs, Kilometer, Level, Freelancer), Meilensteine, Errungenschaften, Fahrer des Tages, öffentliche Konvois als Discord-Events mit Erinnerung, Radio rund um die Uhr mit aktuellem Titel.
- Administration: Lohn je Tour und km, Leihfahrer-Gebühr, Prämienanteil der Freelancer-Division, Sperrtage und Grenzen sind unter Einstellungen → SpedHub Freelancer einstellbar.
- Behoben: Der Bot-Schlüssel wurde nach dem Erzeugen in der Administration nicht angezeigt.

## 1.6.67 – 2026-11-07 – Streamer-Bausteine für OBS

- Neu: Einstellungen → Streamer. Bausteine für OBS mit eigenem Link: Kilometer-Zähler (heute, Woche, Monat, Jahr oder gesamt – als Text, Karte oder Balken mit Ziel), aktuelle Tour, Touren & Verdienst, Ranglisten-Platz, eigenes Ziel, Lieferungs-Einblendung und Info-Leiste.
- Die Zahlen kommen automatisch aus SpedHub und laufen während der Fahrt live mit – nichts mehr von Hand rechnen. Farben, Hintergrund, Größe und Text sind einstellbar, mit Live-Vorschau. Das SpedHub-Logo steht immer links – wählbar als längliches Logo (animiert, Standard, oder still) oder rundes Logo (animiert oder still).
- Läuft nur auf deinem PC (127.0.0.1) und ist mit einem geheimen Schlüssel im Link geschützt. Das Overlay im Overlay Studio bleibt unverändert.

## 1.6.66 – 2026-11-07 – Navigation: durchgehende Karte, zuverlässige Ansagen

- Neu: Schnittstelle für den SpedHub-Discord-Bot. Im Portal unter Profil & Einstellungen → „SpedHub-Discord“ verknüpfst du dein Discord-Konto (Code per /verknuepfen im Discord). Die Plattformleitung erzeugt den Bot-Schlüssel unter Administration → Einstellungen.
- Navigation: Die Karte im Cockpit zeigt jetzt jede befahrbare Verbindung. Wo der Kartendatei an Kreuzungen, Auffahrten oder Ortsdurchfahrten ein Stück Straße fehlte, wird es aus dem Straßennetz der Navigation ergänzt – keine sichtbaren Unterbrechungen mehr.
- Navigation: „Ausfahrt nehmen“ kommt nur noch, wenn die Autobahn dort wirklich weiterläuft und du sie verlässt. Vorher gab es die Ansage oft mitten auf der Strecke, wenn sich nur die Straßenart in den Kartendaten änderte.
- Navigation: Keine Ansagen mehr für Nebenspuren, Spuraufteilungen und Straßen, die nur eine Kurve machen. Angesagt wird nur, wo es wirklich einen anderen Weg gibt.
- Navigation: „Jetzt …“ kommt an der Stelle, an der sich die Fahrbahnen sichtbar trennen – nicht mehr schon am Beginn der Ausfahrtspur.
- Navigation: Fährst du neben der Route (gleich wird neu berechnet), schweigt die Sprachausgabe, statt eine falsche Ansage zu machen.
- Behoben: Route und „nächste Tankstelle“ verlangten auf dem Server noch eine Beta-Einladung – jetzt für alle.

## 1.6.65 – 2026-11-07 – Cockpit auf Tablet & Handy (Beta)

- Neu (Beta): Das Cockpit gibt es jetzt auch auf Tablet und Handy. Am Cockpit-Knopf „Auf Tablet oder Handy öffnen“ wählen, den QR-Code mit der Kamera scannen – das Cockpit läuft im Browser, ganz ohne App. Mit „Zum Startbildschirm hinzufügen“ startet es wie eine App.
- Auf dem Handy im Hochformat eine eigene, kompakte Ansicht: Abbiegehinweis, Tempo mit Tempolimit, Karte, Ankunft, Tank und Lenkzeit. Im Querformat und auf dem Tablet wie am PC.
- Sicher: Läuft nur in deinem Heimnetz, ist ab Werk ausgeschaltet und lässt nur Geräte mit Schlüssel rein. Unter Einstellungen → „Cockpit auf Tablet & Handy“ siehst du alle Geräte, kannst einzelne trennen oder einen neuen Schlüssel erzeugen.
- Vom Tablet aus lässt sich das Radio am PC steuern (Sender, Lautstärke, Favoriten). Sprachansagen sind auf dem Gerät einzeln einschaltbar.
- Behoben: Der Cockpit-Knopf im Launcher meldete bei manchen Fahrern noch „Zugriff auf Einladung“ – das Cockpit ist jetzt überall für alle offen. Auch „Beim Start automatisch öffnen“ funktioniert wieder für alle.
- Behoben: Der Wirtschafts-Anti-Cheat hat bei Auflieger-Mods angeschlagen, die eigene Frachten mitbringen (z. B. Schwerlast- oder Spezialladungen). Neue Frachten zählen jetzt nicht mehr in den Durchschnittsverdienst, auffällig ist nur noch eine neue Fracht mit völlig unrealistischem Lohn. Normale Auflieger- und Realismus-Mods sind damit erlaubt.

## 1.6.63 – 2026-11-06 – Server schneller, Launcher bei kleinem Fenster

- Behoben: Der Server hing einmal pro Stunde bis zu 110 Sekunden („SpedHub reagiert verzögert“, Fehler 502). Ursache waren die automatischen Divisionsaufträge, die jedes Mal alle je gesehenen Frachtangebote in den Speicher geladen haben. Jetzt sucht die Datenbank selbst eine Auswahl heraus und merkt sie sich 30 Minuten. Außerdem laufen die stündlichen Aufgaben jetzt in kleinen Häppchen, sodass der Server zwischendurch weiter antwortet.
- Behoben: Bei kleinem Launcher-Fenster brachen Knöpfe und der Telemetrie-Status in der oberen Leiste um, und einiges rutschte unter die Fensterknöpfe. Jetzt werden zuerst die Beschriftungen ausgeblendet (die Symbole bleiben), dann wird der Status gekürzt.
- Neu: Der Cockpit-Knopf im Launcher zeigt jetzt „Cockpit“ mit einem „BETA“-Abzeichen.

## 1.6.62 – 2026-11-06 – Cockpit (Beta) für alle

- Neu: Das Cockpit ist jetzt für alle freigeschaltet – ohne Anmeldung zur Beta. Es bleibt eine Beta-Version, unten links steht das SpedHub-Logo mit „BETA“.
- Neu: „Was Cockpit alles kann“ – eigene Seite im Cockpit (Fragezeichen in der unteren Leiste) mit allen Sätzen für „Hey Cockpit“: Fahren, Tank, Auftrag, Navigation, Pause, Spedition, Radio, Internet und KI.
- Neu: Tastenkürzel direkt im Cockpit unter Einstellungen: Cockpit öffnen/schließen (Standard Alt+C), Zuhören-Taste für den Sprachassistenten und die Radio-Tasten.
- Behoben: Die Zuhören-Taste für den Sprachassistenten und die Radio-Lautstärke-Tasten ließen sich im Launcher unter Tastenkürzel nicht speichern.
- Neu: Radio im Cockpit mit Suche (Name, Musikrichtung, Sprache), Sortierung (Gruppe, meistgehört, zuletzt gehört, A–Z, Musikrichtung) und Favoriten: Stern antippen – Favoriten und deine meistgehörten Sender stehen ganz oben.
- Behoben: Werkstätten wurden in der Navi-Karte mit einer Kaffeetasse angezeigt. Jetzt Schraubenschlüssel für Werkstätten und ein eigenes Haus-Symbol für Garagen. „Navigiere zur nächsten Werkstatt“ führt jetzt wirklich zur Werkstatt, „Rastplatz“ zum Rastplatz.
- Behoben: Bei einem Auftrag aus dem Frachtmarkt, bei dem du den Auflieger erst beim Versender abholen musst, hat das Cockpit keine Route angezeigt. Jetzt führt es erst zum Abholort („Abholung: …“) und nach dem Beladen zum Ziel – wie das Spiel-Navi.
- Neu: Auf der Seite „Was Cockpit alles kann“ steht jetzt auch, was die KI zusätzlich kann und wie stark Spracherkennung und KI deinen Rechner belasten (mit Empfehlung je Grafikkarte).

## 1.6.61 – 2026-11-06 – Hey Cockpit: echte Internetsuche und weniger Unsinn

- Neu: Cockpit sucht im ganzen Internet, nicht nur bei Wikipedia. Er liest die besten Treffer kurz durch und antwortet nur mit dem, was dort steht, und nennt die Seite („Laut adac.de …“). Steht dort nichts Passendes, sagt er das, statt etwas zu erfinden. Du kannst auch direkt sagen: „Such im Internet nach …“ oder „Google mal …“.
- Behoben: Fragen wie „Wie hat der HSV gespielt?“ landeten bei Wikipedia und ergaben Unsinn. Fußballfragen gehen jetzt immer an die Bundesliga-Daten, auch wenn die Erkennung den Verein falsch schreibt. Hat das Spiel am aktuellen Spieltag noch nicht stattgefunden, nennt er das letzte Ergebnis und das nächste Spiel.
- Behoben: Sagst du „Das ist falsch“, sucht er nicht mehr irgendetwas im Internet, sondern entschuldigt sich.
- Behoben: „Was kostet Diesel?“ fragt jetzt im Internet nach dem Preis, statt deinen Tankinhalt anzusagen.
- Neu: Größeres KI-Modell „Groß“ (4,7 GB) zur Auswahl. Es ist deutlich klüger und erfindet weniger, braucht aber eine Grafikkarte mit mindestens 8 GB Speicher.

## 1.6.60 – 2026-11-06 – Hey Cockpit: Gesprächsmodus zuverlässiger

- Besser: Im Gesprächsmodus antwortet Cockpit auf alles, was du sagst – ohne jedes Mal „Hey Cockpit“. Versteht es etwas nicht, sagt es das jetzt, statt zu schweigen.
- Behoben: „Cockpit beenden“ wurde oft nicht erkannt. Jetzt klappt es auch, wenn die Erkennung es etwas anders schreibt („Cockpit beende“, „Cockpit, hör auf“, „Feierabend“, „Das war's“), wenn du zwischen „Cockpit“ und „beenden“ kurz absetzt oder wenn Cockpit gerade noch mit einer Antwort beschäftigt ist.

## 1.6.59 – 2026-11-06 – Hey Cockpit: KI für alle Themen und Internet

- Neu: Die KI redet über alles – Wissen, Geschichte, Technik, Kochen, Ratschläge oder einfach Plaudern – nicht nur über das Spiel. Sie antwortet jetzt auch, wenn du sie ohne „Hey Cockpit“ im Gesprächsmodus etwas fragst.
- Neu: Internet-Abfragen. Cockpit schaut für dich nach Bundesliga-Ergebnissen, Spieltagen und Tabellen (1. bis 3. Liga), aktuellen Nachrichten (tagesschau.de), dem echten Wetter einer Stadt (Open-Meteo) und Wissensfragen (Wikipedia). Es sagt dann immer „Ich habe im Internet nachgeschaut“ und nennt die Quelle. Gesendet wird nur die Suchanfrage.
- Neu: Schalter „Internet an/aus“ im Cockpit unter Sprachassistent. Fußball, Nachrichten und Wetter gehen auch ohne KI.
- Neu: „Kerstin aktivieren“ oder „Stimme auf Thorsten“ wechselt die Stimme, „Ist die KI an?“ sagt dir den Stand der KI, „Welche Befehle kannst du?“ erklärt alles.
- Besser: Ergebnisse wie 2:2 werden als „2 zu 2“ gesprochen.

## 1.6.58 – 2026-11-06 – Cockpit: Anzeige während des KI-Downloads

- Behoben: Während die KI oder die Spracherkennung geladen wurde, verschwanden die Einstellungen des Sprachassistenten im Cockpit („An object could not be cloned“). Jetzt siehst du den Fortschritt.

## 1.6.57 – 2026-11-06 – Lokale KI: Download behoben

- Behoben: Die lokale KI meldete „KI-Programm nicht gefunden“ und startete nicht. Der Launcher sucht das Programm jetzt in den letzten Versionen mit flexibleren Dateinamen und hat zusätzlich feste Ausweich-Adressen.

## 1.6.56 – 2026-11-06 – Hey Cockpit: lokale KI und flüssigere Stimme

- Neu: Lokale KI für „Hey Cockpit“ (im Cockpit unter Sprachassistent einschaltbar). Damit versteht das Cockpit frei formulierte Wünsche („mach mal ein bisschen Mucke“, „ich bin müde, wo kann ich anhalten?“), beantwortet allgemeine Fragen und unterhält sich mit dir. Die KI läuft komplett offline auf deinem PC – nichts wird verschickt. Wählbar: Klein (1,1 GB) oder Mittel (2,1 GB, empfohlen), Rechnen auf der Grafikkarte (schnell) oder dem Prozessor. Klappt die Grafikkarte nicht, wechselt sie von selbst zum Prozessor.
- Die KI nutzt dieselben Aktionen wie die festen Befehle (Navigation, Radio, Erinnerungen, Nachrichten …) und kennt deine aktuellen Fahrdaten. Sätze, die nicht an das Cockpit gerichtet sind, übergeht sie im Gesprächsmodus still.
- Stimme flüssiger: gleichmäßigerer Sprechrhythmus und kürzere Pausen bei Thorsten und Kerstin. Der Tempo-Regler wirkt jetzt auch für diese Stimmen.
- Bessere Aussprache: Uhrzeiten („21 Uhr 40“ statt „21 Uhr 40 Uhr“), AdBlue, km/h, Prozent, Euro und Abkürzungen werden richtig gesprochen.
- „Wo kann ich anhalten/schlafen?“ führt jetzt zum nächsten Rastplatz.

## 1.6.55 – 2026-11-06 – Hey Cockpit: schnellere Antworten

- Schneller: Whisper rechnet jetzt nur so viel Ton, wie du wirklich gesprochen hast (vorher wurde jeder Satz wie 30 Sekunden behandelt). Kurze Befehle werden dadurch etwa 3-mal schneller erkannt.
- Tipp: „Whisper genau“ ist der beste Mittelweg. „Sehr genau“ ist deutlich langsamer und nur bei sehr starken Prozessoren sinnvoll; „schnell“ antwortet am flottesten.

## 1.6.54 – 2026-11-06 – Hey Cockpit: neue Spracherkennung (Whisper)

- Neu: „Hey Cockpit“ nutzt jetzt Whisper – eine moderne Spracherkennung, die komplett offline auf deinem PC läuft (nichts wird verschickt oder gespeichert). Sie versteht freies Deutsch deutlich besser als die alte Windows-Erkennung: Du musst keine festen Sätze mehr sagen.
- Beim ersten Einschalten werden Programm und Sprachmodell einmalig geladen (Genau: etwa 180 MB). Im Cockpit unter Sprachassistent wählbar: Whisper schnell (57 MB, für schwächere PCs), genau (empfohlen) oder sehr genau (515 MB, starke CPU). Die alte Windows-Erkennung bleibt als Ausweich-Option.
- SpedHub erkennt selbst, wann du sprichst und wann der Satz zu Ende ist – auch bei Motor-, Lüfter- oder Spielgeräuschen. Typische Fehlerkennungen bei Rauschen oder Musik werden herausgefiltert, und während das Cockpit antwortet, hört es sich nicht selbst zu.
- Im Cockpit siehst du, was zuletzt erkannt wurde und wie lange die Erkennung gebraucht hat.

## 1.6.53 – 2026-11-06 – Hey Cockpit: Gesprächsmodus und viele neue Befehle

- Neu: Gesprächsmodus. Einmal „Hey Cockpit“ sagen – danach einfach weiterfragen, ohne jedes Mal „Hey Cockpit“. Das Cockpit hört zu, bis du „Cockpit beenden“, „Danke Cockpit“ oder „Tschüss“ sagst. Ohne Frage endet es nach 3 Minuten (einstellbar: 1, 3, 5, 10 Minuten oder nie). Sätze, die es im Gespräch nicht versteht, übergeht es still – so stört es nicht, wenn du mit anderen redest.
- Navigation: „Navigiere mich zum Lieferziel“ stellt die Route im Cockpit wieder auf das Ziel der Fracht. Außerdem „… zum Abholort“, „… zum Firmensitz“, „Wo ist die nächste Tankstelle?“ und „Wo bin ich?“.
- Auftrag und Spedition: nächster Auftrag vom Dispatcher, Stand der Divisions-Aufgabe, dein Platz in der Spedition, XP und Level, Erfolge, wer gerade unterwegs ist, Touren der Woche oder des Monats, letzte Chat-Nachricht vorlesen. „Schick an die Spedition: bin in 20 Minuten da“ – das Cockpit liest die Nachricht vor und sendet erst nach deinem „Ja“.
- Lkw: „Ist alles in Ordnung mit dem Lkw?“ prüft alle Warnungen auf einmal. Dazu Kühlwasser, Öl, Luftdruck, Handbremse, Gang, Drehzahl, Tempomat, Motor und welcher Lkw. „Komme ich pünktlich an?“ nennt jetzt auch den Zeitpuffer, „Wie lange darf ich noch fahren?“ die Lenkzeit.
- Außerdem: „Erinnere mich in 30 Minuten an eine Pause“, „Radio in 10 Minuten aus“, „Spiel etwas Rockiges“, „Sag das nochmal“, ein Witz für unterwegs und eine Begrüßung.

## 1.6.52 – 2026-11-06 – Hey Cockpit: Erkennung bricht nicht mehr ab

- Behoben: Die Windows-Spracherkennung brach nach wenigen Wörtern mit „Tonstrom zu Ende“ ab, weil SpedHub zwischendurch weniger Ton lieferte als angefragt. Jetzt wartet SpedHub immer, bis genug Ton da ist – die Erkennung hört dauerhaft zu.
- Cockpit: Liefert das Windows-Standardmikrofon keinen Ton, steht das jetzt direkt in den Einstellungen – mit dem Hinweis, wo man es in Windows umstellt.

## 1.6.51 – 2026-11-06 – Hey Cockpit: Erkennung hört dauerhaft zu

- Behoben: Die Windows-Spracherkennung meldete direkt nach dem Start „Tonstrom zu Ende“ und hörte auf. Der Ton wird jetzt erst angeschlossen, wenn er wirklich fließt, und nach einer Unterbrechung neu verbunden – die Erkennung hört dauerhaft mit.
- Klappt das mit dem gewählten Mikrofon trotzdem nicht, schaltet das Cockpit automatisch auf „Direkt über Windows-Spracherkennung“ um und sagt dir Bescheid.

## 1.6.50 – 2026-11-06 – Hey Cockpit: Mikrofon wird wieder verstanden

- Behoben: Beim Sprachassistenten kam der Ton des gewählten Mikrofons zwar an (der Pegel schlug aus), die Windows-Spracherkennung hat ihn aber nie gelesen – das Cockpit reagierte deshalb nicht.
- Hört die Erkennung trotzdem einmal auf, startet sie jetzt von selbst neu. Liest sie das gewählte Mikrofon gar nicht, schaltet das Cockpit nach etwa 40 Sekunden automatisch auf das Windows-Standardmikrofon um und sagt dir Bescheid.
- Cockpit-Einstellungen: Neben dem Pegel steht jetzt, ob die Erkennung mithört, wie oft sie Sprache bemerkt hat und was sie zuletzt gehört hat.

## 1.6.49 – 2026-11-06 – Unterstützer-Abzeichen und Kostenbalken

- Neu: Unterstützer-Abzeichen hinter dem Namen – überall, wo Namen stehen (Seitenleiste, Ranglisten, Pinnwand, Mitglieder …). Rotes Herz für eine einmalige Spende (bleibt für immer), Stern für monatliche Unterstützer: Bronze ab dem 1., Silber ab dem 6., Gold ab dem 12. Monat.
- Im Profil steht „Unterstützer seit …“ bzw. „Monatlicher Unterstützer · Gold · 14 Monate“. Beträge werden nie angezeigt.
- Neu: Kostenbalken über dem Spenden-Knopf und im Spenden-Fenster – zeigt, wie viel der monatlichen Serverkosten gedeckt ist.
- Spenden bringen weiterhin keine Vorteile im Tool – alle Funktionen bleiben für alle kostenlos. Das Abzeichen ist ein reines Dankeschön.
- So bekommst du dein Abzeichen: Schreib bei deiner Spende auf Ko-fi deinen SpedHub-Namen in die Nachricht, z. B. „@deinname“.

## 1.6.48 – 2026-11-06 – Anti-Cheat: Realismus-Mods und Storno-Korrektur

- Behoben: Beim Stornieren einer Tour aus einem schon abgeschlossenen Monat blieb die Ertragsteuer auf ihren Gewinn stehen – dadurch rutschte das Firmenkonto ins Minus. Die Steuer wird jetzt mit zurückgebucht; das Konto steht danach genau so, als hätte es die Tour nie gegeben. Bereits stornierte Touren werden beim Update automatisch korrigiert.
- Behoben: Mods, mit denen man normal oder weniger verdient (z. B. „Realistic Economy“, „Real Economy Reloaded“), sperren keine Touren mehr. Der Launcher rechnet unterm Strich: Nur wer mit einer Mod mehr verdient als normal oder mehr XP bekommt, fährt mit einer Wirtschafts-Mod.
- Auch mit dem Launcher 1.6.47 zählen Touren mit Realismus-Mods wieder, solange der Verdienst im normalen Rahmen liegt. Touren, die seit 1.6.47 nur deshalb gesperrt waren, werden automatisch freigegeben und abgerechnet – die Fahrer bekommen eine Nachricht.
- Admin → Anti-Cheat: Neue Liste „Gemeldete Wirtschafts-Mods“. Eine Mod mit einem Klick erlauben – sie zählt dann nie als Cheat, ihre gesperrten Touren werden freigegeben. Die Storno-Vorschau zeigt jetzt auch die zurückgebuchte Ertragsteuer.

## 1.6.47 – 2026-11-06 – Anti-Cheat: Geld- und XP-Mods

- Neu: Anti-Cheat. Jede Tour wird mit dem Original-Höchstverdienst aus den Spieldateien verglichen. Liegt sie mehr als das 3-Fache darüber (Geld oder XP), gilt sie als Cheat-Verdacht: kein Geld für Fahrer und Spedition, keine Ranglisten, XP, Erfolge, Saison oder Divisionen.
- Launcher: Wirtschafts-Mods werden erkannt (Mods, die Verdienst, Frachtlöhne oder XP verändern). Solange so eine Mod aktiv ist, zählen deine Touren nicht – oben im Launcher erscheint eine rote Warnung. Kartenmods wie ProMods sind weiter erlaubt.
- Portal: Neuer Bereich „Anti-Cheat“ für die Leitung (Telemetrie → Anti-Cheat) und für SpedHub-Admins über alle Speditionen. Touren einzeln, mehrere oder alle eines Fahrers stornieren – Erlöse, Gehaltsanteil und XP werden genau zurückgebucht und die Touren fallen aus allen Wertungen. Storno zurücknehmen und Fehlalarm freigeben jederzeit möglich.
- Fahrtenbuch: Stornierte Touren und Touren mit Cheat-Verdacht sind markiert, mit Grund.

## 1.6.46 – 2026-11-06 – Divisions-Aufgaben im Dispatcher

- Neu: Divisions-Wochenaufgaben mit einem Klick in den Dispatcher. Im Launcher und im Portal hat jede laufende Aufgabe den Knopf „In meinen Dispatcher“ – Start, Ziel und Fracht kommen aus der Aufgabe, bei „beliebig“ sucht SpedHub eine echte Tour aus der Spielwelt.
- Dispatcher (Alt+D): Neuer Tab „Divisions-Aufgaben“. Bist du in mehreren Divisionen, wählst du oben die Division. „Jetzt annehmen“ füllt das Formular komplett aus, danach nur noch „In Spielstand schreiben“ – auch mit eigenem Auflieger. Mit ↻ gibt es eine andere passende Firma oder Fracht. Änderst du die Strecke so, dass sie kürzer als 200 km wird, warnt der Dispatcher, dass die Tour nicht für die Aufgabe zählt.
- Portal: Auswahlfelder im Jobbörsen-Formular sind im dunklen Design wieder gut lesbar.

## 1.6.45 – 2026-11-06 – Partner unterwegs

- Neu auf der Startseite: Unter „Kollegen unterwegs“ seht ihr jetzt auch „Partner unterwegs“ – alle Fahrer eurer Partnerspeditionen, die gerade fahren, mit Fracht, Strecke, Fortschritt und Ankunft.
- Konvoi-Server: Unter der Fahrerzahl steht jetzt die richtige Spielversion (aus dem Portal) statt der Version des Server-Programms.
- Launcher: Bei den Wochenaufgaben steht jetzt auch hier der Hinweis, dass eine Tour erst ab 200 km selbst gefahrener Strecke zählt (Fähren und Züge zählen nicht).

## 1.6.44 – 2026-11-05 – SpedHub Konvoi-Server

- Neu im Launcher: SpedHub Konvoi-Server für ETS2 und ATS direkt bei den Spielen. Grün mit Fahrerzahl (z. B. 12/128 online), wenn der Server läuft, rot, wenn er offline ist – aktualisiert sich alle 30 Sekunden von selbst.
- Ein Klick auf den Konvoi-Server kopiert die Such-ID und startet das Spiel – im Spiel nur noch Konvoi → Sitzungen durchsuchen, Strg+V und Beitreten.
- Launcher: Nach einer Änderung in den Einstellungen oder im Overlay Studio bleibt die Seite jetzt stehen und springt nicht mehr ans Ende.

## 1.6.43 – 2026-11-05 – Dispatcher, Overlay und Kartenmods

- Dispatcher: Touren im Frachtmarkt und in „Von der Disposition“ lassen sich jetzt mit dem roten Knopf neben „Übernehmen“ wieder löschen bzw. an die Disposition zurückgeben.
- Overlay: Neuer Schalter „Transparenter Hintergrund“ im Overlay Studio – nur Schrift und Symbole, ohne Rahmen und Hintergrundfarbe.
- Overlay: Wird das Spiel minimiert oder ein anderes Programm geöffnet, blendet sich das Overlay zuverlässiger aus.
- Kartenmods (z. B. ProMods) werden jetzt direkt im Mod-Ordner und im Steam-Workshop erkannt – egal, ob das Spiel läuft.
- Kartenmods: Nach dem „Ja“ liest SpedHub alle Firmengelände direkt aus der Kartenmod aus (dauert ein paar Minuten). Danach funktionieren alle Firmen im Dispatcher sofort, auch mit eigenem Auflieger. Wer dieselbe Kartenmod-Version hat, bekommt die Daten direkt vom Server.
- Kartenmods: Die Anzahl der Städte wird jetzt richtig angezeigt.

## 1.6.42 – 2026-11-05 – Divisionen: gleichnamige Frachten

- Wochenaufgaben erkennen jetzt alle Frachten, die im Spiel gleich heißen – z. B. zählen bei „Autos“ alle Autotransporte, egal von welchem Hersteller oder Werk.
- Neuer Hinweis bei den Wochenaufgaben: Eine Tour zählt erst ab 200 km selbst gefahrener Strecke, Fähren und Züge zählen nicht mit (außer bei Aufgaben mit fester Start- und Zielstadt).
- Pinnwand: Eigene Beiträge und Kommentare lassen sich jetzt bearbeiten (mit Hinweis „bearbeitet“).
- Pinnwand: Fahrer und Speditionen mit @ markieren – beim Tippen erscheinen Vorschläge, Markierte werden benachrichtigt.
- Neue Pinnwand-Einstellungen: Markieren erlauben oder abschalten und Twitch und YouTube direkt verbinden.
- Pinnwand-Glocke: Markierungen, Kommentare und Reaktionen stehen jetzt in einer eigenen Glocke an der Pinnwand – gebündelt und ohne die Hauptglocke zu füllen. Push gibt es nur, wenn dich jemand markiert.
- Speditionen: Wird eure Spedition markiert, erfährt es standardmäßig die Leitung. Unter „Meine Spedition“ in der Pinnwand-Glocke sehen alle Mitarbeiter jede Erwähnung. Einstellbar für die Leitung unter Pinnwand → Einstellungen.
- Jobbörse an der Pinnwand: Speditionen schreiben Stellenanzeigen (Leitung und Personal) – mit Banner, Eckdaten, „Das erwarten wir / Das bieten wir“ und „Jetzt bewerben“. Neuer Reiter „Jobs“ mit Filtern nach Spiel, Stelle und Sprache.
- Bewerbungen mit Chat: Bewerber und Spedition schreiben direkt zusammen. Bewerber finden ihre Bewerbungen unter Pinnwand → Jobs → Gesendete Bewerbungen und können sie dort auch zurückziehen.
- Bewerbungen sind jetzt im Portal unter Büro → Bewerbungen.
- Launcher: Neuer Start-Knopf für TrucklineMP – SpedHub findet den Launcher automatisch, sonst einmal unter Einstellungen → Spiele starten auswählen.

## 1.6.41 – 2026-11-05 – Overlay: übersichtliche Einstellungen

- Overlay Studio neu sortiert: Reiter Aussehen, Inhalte, Allgemein, Warnungen, Tastenkürzel und Streamer & OBS.
- Inhalte als Schalter in festen Abschnitten (Lkw, Kraftstoff, Anhänger, Anzeigen und Lichter, Auftrag, Navigation, Ruhezeit, SpedHub, Sonstiges). Jeder Baustein hat seinen festen Platz im Overlay – Ein- und Ausschalten blendet ihn nur ein oder aus, nichts verrutscht mehr.
- Neues Theme „SpedHub Box“: senkrechte Box mit großer Geschwindigkeit, Gang, Tempolimit und Abschnitten – wahlweise links, mittig oder rechts ausgerichtet.
- Zwei neue Themes: „SpedHub Visual“ (breites Cockpit – Tempo, Gang und Tempolimit in der Mitte, Lkw links, Auftrag rechts; Look Modern oder Flat, umdrehbar für den oberen Bildschirmrand) und „SpedHub Game HUD“ (Kopfzeile, Navigation, Werte und Symbolleiste wie im Spiel).
- Neue Statusleiste mit Symbolen: Blinker, Warnblinker, Licht, Rundumleuchte, Feststellbremse, Motorbremse, Retarder, Tempomat und mehr – jedes Symbol einzeln einschaltbar, leuchtet, sobald es im Lkw aktiv ist.
- Neue Tempo-Warnung: beim Überschreiten des Tempolimits (mit Toleranz) oder einer eigenen Höchstgeschwindigkeit je Spiel färbt sich die Geschwindigkeit, auf Wunsch mit kurzem Warnton.
- Kleinere Verbesserungen und Fehlerbehebungen.

## 1.6.40 – 2026-11-05 – Dispatcher: Aufträge mit eigenem Auflieger

- Dispatcher (ETS2 und ATS): Aufträge mit eigenem Auflieger kommen jetzt als bereits angenommener Auftrag ins Spiel – genau wie beim Annehmen in der Frachtbörse. Nach dem Laden des Spielstands fährst du mit angekuppeltem Auflieger zur grünen Flagge (Ladeplatz der Startfirma), lädst dort und lieferst ans Ziel.
- Startfirma kann jede Firma sein, auch ohne Angebote. Der Ladeplatz an der Startfirma ist wählbar (leicht, mittel, schwer).
- Der Frachtmarkt und alle anderen Angebote im Spielstand bleiben dabei unverändert.
- Kleinere Verbesserungen und Fehlerbehebungen.

## 1.6.39 – 2026-11-05 – Kleinere Verbesserungen

- Dispatcher: Klarerer Hinweis bei Aufträgen mit eigenem Auflieger – das Spiel zeigt sie im Frachtmarkt erst, wenn man in der Startstadt ist.
- Kleinere Verbesserungen und Fehlerbehebungen.

## 1.6.38 – 2026-11-05 – Kleinere Verbesserungen

- Kleinere Verbesserungen und Fehlerbehebungen.

## 1.6.37 – 2026-11-05 – Dispatcher: eigener Auflieger überall

- Dispatcher (ETS2 und ATS): Aufträge mit eigenem Auflieger gehen jetzt ab jeder Firma mit Frachtangeboten – der Auflieger muss beim Schreiben nicht mehr angekuppelt sein. Wer mehrere Auflieger besitzt, wählt aus, welcher fahren soll.
- Mit eigenem Auflieger sind jetzt alle passenden Frachten wählbar, auch solche, die im eigenen Spielstand gerade nirgends angeboten werden (SpedHub kennt sie aus den Spielständen anderer Fahrer).
- Kleinere Verbesserungen und Fehlerbehebungen.

## 1.6.36 – 2026-11-05 – Kleinere Verbesserungen

- Kleinere Verbesserungen und Fehlerbehebungen.

## 1.6.35 – 2026-11-05 – Dispatcher: jede Fracht überall

- Dispatcher und Disposition: Jede Fracht kann ab jeder Firma und in jede Stadt geschrieben werden – auch bei selbst angelegten Aufträgen.
- Fehlerbehebung Dispatcher: Aufträge werden jetzt immer in ein bestehendes Frachtangebot geschrieben. Vorher konnte ein Auftrag in einem gerade abgelaufenen Angebotsplatz landen, den das Spiel beim Laden neu erzeugt – der Auftrag war dann weg.
- Kleinere Verbesserungen und Fehlerbehebungen.

## 1.6.34 – 2026-11-05 – Fehlerbehebung Dispatcher

- Fehlerbehebung Dispatcher: Manche Aufträge kamen nicht im Spiel an, und teils erschien beim Laden des Spielstands ein Fehlerfenster. Ursachen: Der Auftrag wurde in einen gerade abgelaufenen, leeren Angebotsplatz geschrieben, den das Spiel beim Laden neu erzeugt – oder die Fracht stammte aus einem DLC, den man selbst nicht besitzt. In beiden Fällen hat das Spiel den Frachtmarkt neu erzeugt, samt dem SpedHub-Auftrag.
- Der Dispatcher schreibt jetzt immer in ein bestehendes Frachtangebot. Jede Fracht kann weiterhin ab jeder Firma und in jede Stadt geschrieben werden. Frachten aus DLCs, die man nicht installiert hat, werden nicht mehr angeboten (der Launcher liest dafür die eigenen Spieldateien, nur lesen).

## 1.6.33 – 2026-11-04 – Fehlerbehebungen

- Fehlerbehebung: Beim Anlegen von Aufträgen ließen sich viele Städte nicht finden – vor allem Städte, die auf Deutsch anders heißen als in der Landessprache (z. B. Danzig/Gdańsk, Warschau, Prag) und Städte aus Karten-DLCs, in denen noch niemand gefahren war (z. B. Luga). Jetzt findet SpedHub jede Stadt unter ihrem deutschen, englischen und originalen Namen, und Aufträge an Fahrer landen mit der richtigen Stadt im Dispatcher. Der Launcher liest dafür einmalig die Städtenamen aus den Spieldateien.
- Kleinere Verbesserungen und Fehlerbehebungen.

## 1.6.32 – 2026-11-04 – Kleinere Verbesserungen

- Kleinere Verbesserungen an der Kartendarstellung.

## 1.6.31 – 2026-11-04 – Fehlerbehebung Launcher-Fenster

- Fehlerbehebung: Der Launcher konnte nach dem Update unsichtbar im Hintergrund bleiben. Das Fenster erscheint jetzt in jedem Fall, und ein Klick auf das SpedHub-Symbol im Infobereich öffnet es zuverlässig neu.

## 1.6.30 – 2026-11-04 – Server schneller, Dispatcher-Fehler behoben

- Fehlerbehebung: Der Server war erneut zeitweise nicht erreichbar (Fehler 502). Ursache waren das FrachtKontor ab Standort, Tourvorschläge und die Fähren-Abfrage des Dispatchers, die jedes Mal riesige Mengen Frachtangebote lasen. Die laufen jetzt über einen eigenen Schnellindex und Zwischenspeicher.
- Die Datenbank nutzt jetzt deutlich mehr Arbeitsspeicher als Zwischenspeicher – Seiten wie Städte, Frachtmarkt und FrachtKontor laden spürbar schneller.
- Divisionen: Bei Wochenaufgaben zählt jede Tour nur noch ab 200 km (gefahrene Strecke). Ausgenommen sind Aufgaben mit fester Strecke von Stadt A nach Stadt B und Bus-Aufgaben. Aufgaben nur mit Fracht werden nur noch aus Angeboten ab 200 km erstellt.
- Live-Karte: Symbole wie im Spiel-Navi – Tankstellen, Raststätten, Parkplätze, Werkstätten, Lkw-Händler, Fahrervermittlungen, Waagen, Fähren, Züge, Firmen (mit Namen) und feste Blitzer. Wichtige Symbole erscheinen schon beim Rauszoomen, die übrigen beim Reinzoomen.
- Radio: Lauter und leiser im Spiel mit Num + und Num − (unter Einstellungen → Tastenkürzel änderbar). Die Lautstärke wird bei jeder Änderung gespeichert und kurz eingeblendet.
- Spielwelt aus dem Spielstand übernehmen: noch kleinere Teile, damit der Server währenddessen flüssig bleibt.
- Fehlerbehebung Dispatcher: Aufträge, die die Disposition im Portal oder Launcher einem Fahrer zuweist, erscheinen jetzt automatisch beim Fahrer unter „Von der Disposition“ – ohne extra Schritt. Wird die Zuweisung aufgehoben oder der Auftrag storniert, verschwinden sie dort wieder.
- Dispatcher „Eigener Auftrag“: Es sind wieder alle Frachten wählbar, die SpedHub aus den Spielständen der Fahrer kennt (z. B. Zugmaschinen – Volvo), auch wenn der eigene Spielstand sie gerade nicht anbietet. Der passende Auflieger wird automatisch gewählt.

## 1.6.29 – 2026-11-04 – Fehlerbehebung: Server hing zeitweise

- Fehlerbehebung: Der Server war heute mehrmals bis zu einer Minute nicht erreichbar (Fehler 502, „SpedHub reagiert verzögert“). Ursache waren Zufallsabfragen über alle bekannten Frachtangebote des Spiels beim Auffüllen von Frachtmarkt und FrachtKontor. Die laufen jetzt in Millisekunden.
- Spielwelt aus dem Spielstand übernehmen: Große Spielstände werden in kleinen Teilen gespeichert und blockieren den Server nicht mehr.
- Launcher-Startseite und Frachtmarkt laden schneller (Zahlen der Spielwelt werden zwischengespeichert).
- Discord: Die Meldung „Neue Tour“ hat jetzt denselben Look wie die Lieferung – Fahrer mit Bild und Spedition, Start- und Zielfirma, Fracht und Gewicht, Lkw, Spiel, geplante Strecke, Lohn laut Spiel, Lieferfrist, Auflieger, Auftragsart und Startzeit. Bus-Touren ebenso.

## 1.6.28 – 2026-11-04 – Kilometerstand und Wartung repariert, Overlay durchsichtig und nur im Spiel

- Fehlerbehebung Fuhrpark: Der Kilometerstand eines Lkw kam bisher aus dem Tacho des Lkw im Spiel. Fährt man im Spiel einen anderen oder gebrauchten Lkw (z. B. mit 600.000 km), stand der SpedHub-Lkw sofort „600.000 km über der Wartung“. Jetzt zählt SpedHub die Kilometer selbst – nur die mit diesem Lkw gefahrenen Touren.
- Auftrag disponieren: Die Suche nach Fracht, Stadt und Firma findet jetzt auch Teilwörter in beliebiger Reihenfolge – „Zugmaschine Volvo“ findet „Zugmaschinen – Volvo“. Außerdem stehen alle Frachten des Spiels zur Auswahl, auch wenn sie noch in keinem Spielstand vorkam.
- Ingame-Dispatcher (Alt+D): Jede Fracht lässt sich jetzt ab jeder Firma zu jeder Firma ins Spiel schreiben – egal, ob die Firma sie im normalen Spiel verlädt (z. B. „Zugmaschinen – Volvo“). Die Warnung „passt nicht zu Start/Ziel“ entfällt. Kommt die Fracht im eigenen Spielstand gar nicht vor, nimmt SpedHub den passenden Auflieger aus den Spielständen der anderen Fahrer.
- Bestehende Lkw mit falsch hochgesetztem Kilometerstand werden einmalig auf die mit SpedHub gefahrenen Kilometer zurückgesetzt. Automatisch geplante Inspektionen, die nur deswegen entstanden sind, werden entfernt.
- Overlay: Neu „Durchsichtig – nur Texte“ im Overlay Studio unter Aussehen. Hintergrund, Rahmen und Schatten verschwinden, die Schrift bekommt einen leichten Schatten und bleibt auf jedem Hintergrund lesbar.
- Overlay: Ist das Spiel minimiert oder liegt ein anderes Programm vorne, blendet sich das Overlay aus und erscheint wieder, sobald du zurück im Spiel bist. Abschaltbar im Overlay Studio unter Verhalten („Nur im Spiel zeigen“).
- Live-Karte: Die Karte von American Truck Simulator ist da.
- Telemetrie-Plugin 1.2.1: liefert zusätzlich Warn- und Kontrollleuchten aus dem Spiel (z. B. Tank- und AdBlue-Warnung, Öldruck, Batterie, Motorbremse, Differentialsperre, Liftachse, Scheibenwischer). Der Launcher aktualisiert das Plugin, wenn das Spiel geschlossen ist.

## 1.6.27 – 2026-11-04 – Mit Steam anmelden, Discord-Meldung mit Routenkarte, neues Büro-Menü

- Neu: „Mit Steam anmelden“ im Portal und im Launcher – ohne Passwort, über die offizielle Steam-Anmeldung. Bestehende Konten verknüpfen Steam unter Profil → Sicherheit (dort auch wieder lösen). Wer sich nur mit Steam registriert, kann später ein Passwort festlegen.
- Neu: Discord-Meldung zur Lieferung im neuen Look – mit Karte der tatsächlich gefahrenen Route (keine Luftlinie), Fracht, Lkw, Strecke, Dauer, Verbrauch, Tankkosten, Schaden, Umsatz und Gewinn, Bonus „Sicherer Fahrer“ und neuen Errungenschaften. Bus-Touren mit Linie, Halten und Fahrgästen. Abgebrochene Touren bekommen eine eigene Meldung.
- Leitung: Neue Menü-Reihenfolge – Leitstand, Büro, Finanzen, Disposition, Firma, Team, Partner. Konvois & Events gibt es nur noch in der Fahrer-Ansicht.
- Aus „Fuhrpark“ wird „Büro“: Fahrzeuge, Auflieger, Werkstatt, Schäden, Versicherungen, Entwicklung, Ausbau und Niederlassungen an einem Ort.
- Entwicklung zeigt Reputation, Wirtschaftsmodell, Stellplätze und Chronik. Spezialisierungen und Investitionen haben einen eigenen Tab „Ausbau“.
- Lager (Lagerbestände) entfernt.
- Kontomenü oben rechts (Portal und Launcher): neuer Punkt „Mein Bereich“ zum Aufklappen – Karriere, Gehalt, Mein Leben, Urlaub & Krankmeldung, Fahrtenschreiber, Benachrichtigungen, Handy-App und Support direkt erreichbar.
- Fahrtenschreiber: Per Auswahl lassen sich auch die Lenk- und Ruhezeiten der anderen Fahrer der Spedition ansehen – für jede Rolle, im Portal und im Launcher.
- Launcher: „Ansehen“ bei deinem Auftrag unter „Als Nächstes“ öffnet eine Tour-Übersicht wie im Ingame-Dispatcher (Start, Ziel, Fracht, Gewicht, Strecke, Termine, Lohn, Hinweise).
- Launcher: Lässt sich nicht mehr versehentlich doppelt öffnen. Ein zweiter Start holt einfach das offene Fenster nach vorne.
- Launcher: Startet jetzt im Vordergrund – auch, wenn er aus dem Infobereich oder über das Symbol geöffnet wird.
- Launcher braucht deutlich weniger Arbeitsspeicher: Läuft er nur im Infobereich, werden Fenster, Overlay und Hinweisfenster nach kurzer Zeit geschlossen und beim Öffnen sofort neu geladen. Läuft das Radio, bleibt alles geladen.
- Vorbereitet: Festtags-Design für Weihnachten, Silvester und Ostern (dezent, mit Gruß). Ist aus und wird nur bei Festtags-Events eingeschaltet.

## 1.6.26 – 2026-11-04 – Zurück-Knopf, Ranglisten mit Seiten und Testmodus

- Neu: Zurück-Knopf oben links in Portal und Launcher – zeigt, wohin es zurückgeht (z. B. „Zurück · Fahrerprofil“). Auch mit Alt + ← und der Zurück-Taste der Maus.
- Fehlerbehebung Fahrtenbuch: Wer das Spiel während einer Tour beendet (oder das Profil wechselt) und später weiterfährt, bekommt die Tour nicht mehr als „abgebrochen“. Der Launcher merkt sich die Fahrt und setzt sie fort, sobald derselbe Auftrag wieder aktiv ist – mit allen Kilometern beider Teile. Abgebrochen wird nur noch bei einem Abbruch im Spiel oder wenn ein anderer Auftrag angenommen wird. Als geliefert zählt eine Tour nur noch, wenn das Spiel die Lieferung meldet – kein „fast am Ziel“ mehr.
- Fehlerbehebung Launcher: Beim Start standen ETS2 und ATS kurz als „nicht installiert“ da, bis man die Seite wechselte. Die Spiele-Kacheln aktualisieren sich jetzt von selbst, sobald der Launcher die Spiele gefunden hat.
- Ranglisten: ab 50 Plätzen geht es auf weiteren Seiten weiter. Ganz oben steht dein eigener Platz (Fahrer Community) bzw. der Platz deiner Spedition (Spedition Community) – mit „Zu meinem Platz“ springst du direkt hin, deine Zeile ist hervorgehoben.
- Neu für die Plattformleitung: „SpedHub testen.bat“ startet einen lokalen Test-Server und den Launcher im Testmodus – neue Funktionen lassen sich ausprobieren, bevor sie live gehen. Discord, E-Mails und Push sind dabei aus.

## 1.6.25 – 2026-11-04 – Aufgeräumtes Menü, persönliche Bereiche im Profil, Portal ohne weiße Leiste

- Menü in Portal und Launcher neu sortiert: Start, Division, Frachtmarkt, FrachtKontor, Pinnwand, Ranglisten, Speditionen / Fahrer, Live-Karte, Partner, Konvois & Events (im Launcher nur die Bereiche, die es dort gibt, plus Fahrtenbuch).
- „Ich“ ist aus dem Menü raus: Karriere, Gehalt, Mein Leben, Urlaub & Krankmeldung, Fahrtenschreiber, Benachrichtigungen, Handy-App und SpedHub-Support findest du jetzt in deinem Profil unter „Mein Bereich“.
- Das Fahrtenbuch steht im Portal nicht mehr im Menü – es ist als Reiter im Profil und im Launcher.
- Konto & Sicherheit (Passwort, Zwei-Faktor, Geräte) sowie Community & Multiplayer sind jetzt unter „Profil bearbeiten“.
- Karriere: Die Personalakte steht jetzt direkt unter der Karriere. Die alten Dienstgrade der Firma sind entfernt – es zählt das Fahrer-Level.
- Doppelter Menüpunkt „Support“ entfernt (SpedHub-Support bleibt), „Anleitung“ ist über das Fragezeichen oben erreichbar.
- Saison-Events erscheint im Menü nur noch, solange ein Event läuft.
- Alte Dienstgrade und Firmen-XP komplett entfernt: kein „Fahrer in Probezeit“, „Ausbilder“ oder „Senior-Fernfahrer“ mehr – in Team-Listen, Speditionsprofil, Personalakte, Dienstausweis, Disposition und Gehaltsabrechnung steht jetzt das Fahrer-Level. Alte Beförderungs- und Meilenstein-Auszeichnungen (z. B. „Beförderung: Ausbilder“, „Erste Lieferung“, „1.000 Kilometer“) werden nicht mehr angezeigt; Erfolge laufen über die Errungenschaften. Der Gehaltsfaktor der alten Dienstgrade entfällt, die Gehaltserhöhungen nach Level bleiben.
- Launcher: Die Spiele-Kacheln zeigen jetzt die echten Logos von Euro Truck Simulator 2, American Truck Simulator, TruckersMP und HaulMP – groß, freigestellt, mit dem Namen darunter.
- Launcher: Das Portal-Fenster hat keine weiße Windows-Leiste mehr – die Fensterknöpfe sitzen in der Portal-Leiste und passen sich hell/dunkel an.
- Profil: „Aktuelle Tour“ zeigt Start, Ziel und Fracht jetzt auch, wenn der Auftrag vor dem Start des Launchers angenommen wurde. Im eigenen Profil gibt es den DLC-Bereich immer (mit Hinweis, falls noch keine DLCs gelesen wurden).

## 1.6.24 – 2026-11-04 – Neues Fahrerprofil, Datenschutz-Einstellungen und richtige DLC-Bilder

- Neu: Fahrerprofil im neuen Look – großes Titelbild, Kennzahlen-Leiste (km, Lieferungen, Errungenschaften, Follower) und Reiter: Übersicht, Errungenschaften, Statistik, DLCs, Zeitleiste, Fahrtenbuch.
- Profil: „Aktuelle Tour“ mit Start, Ziel, Fracht, noch/gesamt km und Ankunftszeit, solange der Fahrer unterwegs ist.
- Profil: Errungenschaften-Vitrine mit den sechs wertvollsten Errungenschaften, Statistik mit Fahrzeit und Kilometern der letzten 12 Monate, häufigste Lieferung als Route.
- Profil: Fahrtenbuch mit den letzten 5 Touren und „Mehr anzeigen“, im Reiter alle Touren mit Filter ETS2 / ATS / Bus. Gezeigt werden Strecke, Fracht, km, Schaden und Verdienst im Spiel – keine Abrechnung.
- Die Pinnwand im Profil entfällt – gepostet wird auf der öffentlichen Pinnwand.
- Fehlerbehebung: Das Titelbild wurde im Profil nicht angezeigt.
- Neu: Profil bearbeiten → Datenschutz. Profil öffentlich, nur für die eigene Spedition oder privat; jede Angabe einzeln abschaltbar (Über mich, Links, Land, Statistik, Errungenschaften, Fahrtenbuch, DLCs, Zeitleiste, Follower), dazu Live-Karte und Community-Rangliste.
- Fehlerbehebung DLCs: Der DLC-Katalog von Steam wurde nach einer Zeitüberschreitung erst Stunden später neu geladen – dadurch fehlten Namen und Titelbilder. Jetzt mit Wiederholungen und neuem Versuch alle 20 Minuten.
- DLCs: Der Launcher liest die gekauften DLCs zusätzlich aus der Steam-Datei des Spiels (nur App-Nummern, nur lesen) – Zuordnung und Steam-Titelbilder stimmen damit genau.
- Fehlerbehebung: Die Karte in der Tour-Ansicht des Portals zeigt jetzt die echte Straßenkarte mit Start und Ziel – wie im Launcher.

## 1.6.23 – 2026-11-03 – Fehlerbehebung: Buslinien von TruckersMP sofort erkannt, AFK-Manager für HaulMP

- Bus (TruckersMP): Der Launcher liest jetzt das Busprotokoll von TruckersMP mit (nur lesen). Jeder Halt kommt mit der genauen Stadt direkt aus dem Bus Job Dispatcher – vorher wurde die Stadt über die Position geschätzt und z. B. ein Halt in Glasgow als Edinburgh erkannt, dann wurde die Linie nicht gefunden.
- Bus (TruckersMP): Mit dem ersten Halt und der Zahl der Halte steht die Linie meist schon am Start fest. Die Tour endet automatisch nach dem letzten Halt; ein in TruckersMP abgebrochener Auftrag zählt als abgebrochen. Kein 15-Sekunden-Halten mit Feststellbremse mehr nötig.
- AFK-Manager: Funktioniert jetzt auch mit HaulMP. Neue Auswahl „Multiplayer“: Automatisch (erkennt TruckersMP oder HaulMP), TruckersMP oder HaulMP.
- AFK-Manager bei HaulMP: Da HaulMP kein Chatprotokoll schreibt, geht der Text als Zeichen raus (landet nie als Spieltaste im Spiel, falls der Chat zu ist) und gesendet wird erst 2 Minuten nach dem Spielstart.
- Neu: AFK-Manager im Spiel ein- und ausschalten mit Alt+T – ohne Alt+Tab, mit kurzem Banner. Änderbar unter Tastenkürzel.
- Live-Karte: Vorbereitet für eine zweite Karte mit ProMods – Auswahl Automatisch / Standard / ProMods erscheint, sobald die ProMods-Kartendatei auf dem Server liegt (automatisch ProMods bei der Welt „TruckersMP ProMods“).
- Bus (TruckersMP): Als Fahrpreis zählt jetzt die echte Auszahlung von TruckersMP am Ende der Linie (inklusive Abzug für Schäden). Die Tour wird abgeschlossen, sobald TruckersMP den Auftrag beendet – kein Warten mehr am letzten Halt.
- Launcher: „Mein Profil“ und „Profil-Einstellungen“ im Menü oben rechts führen jetzt direkt zur richtigen Seite im Portal – vorher landete man nach der Anmeldung auf der Startseite.
- Launcher-Ranglisten: Fahrer und Speditionen sind jetzt anklickbar und öffnen das Profil bzw. die Speditionsseite.
- AFK-Manager: Das Banner bei Alt+T zeigt Abstand, Text, Multiplayer und wann zum ersten Mal gesendet wird; beim Ausschalten, wie oft gesendet wurde.
- Neu: Impressum und Datenschutzerklärung (Deutsch und Englisch) – unten auf der Webseite neben „Unterstützen“. Bei der Registrierung ist die Datenschutzerklärung jetzt direkt verlinkt.

## 1.6.22 – 2026-11-03 – Fehlerbehebung: AFK-Manager sendet automatisch, Fenster ohne weiße Leiste

- Launcher: Die weiße Windows-Leiste oben ist weg. Minimieren, Maximieren und Schließen sitzen jetzt in der SpedHub-Leiste – in der Farbe des Designs (hell/dunkel). Verschieben über die obere Leiste, Doppelklick maximiert.
- AFK-Manager: Das automatische Senden im eingestellten Abstand hat nie ausgelöst. Grund: Programme wie Lenkrad- oder Controller-Software (und SpedHub selbst) melden Windows ständig Eingaben, daher galt man immer als „aktiv“. Jetzt zählen nur echte Tastatur- und Mauseingaben.
- AFK-Manager: SpedHub prüft im Chatprotokoll von TruckersMP, ob der Text wirklich im Chat angekommen ist. Hat sich der Chat nicht geöffnet, wird das automatische Senden angehalten, damit keine Buchstaben als Spieltasten ankommen (z. B. M = Karte). Wieder freigeben mit „Testen“ oder „Speichern“.
- AFK-Manager: Gesendet wird erst, wenn du mit einem TruckersMP-Server verbunden bist – nicht mehr, während das Spiel lädt oder im Hauptmenü ist.
- AFK-Manager: Der Status zeigt jetzt immer den echten Grund, warum gerade nicht gesendet wird (z. B. „letzte Eingabe vor 12 s“), und jeder Grund steht im Protokoll. „Nächster Versuch“ wird nach jedem Senden neu berechnet.
- Live-Karte: Die Auswahl der Welt (Einzelspieler, TruckersMP Sim 1/Sim 2/Arcade/ProMods, HaulMP, Konvoi) filtert jetzt auch die Fahrer auf der Karte und in der Liste – vorher wurden immer alle angezeigt. Neu: „Alle Welten“. Deine Auswahl bleibt gespeichert.

## 1.6.21 – 2026-11-03 – Errungenschaften, Level 1–1000, DLC-Übersicht und Fehlerbehebungen

- Neu: Errungenschaften wie bei Steam – 103 für Fahrer und 103 für Speditionen, mit Hinweis, Fortschrittsbalken, Seltenheit („7 % der Spieler haben diese“) und Punkten. Rückwirkend für alle bisherigen Fahrten. Übersicht im Profil, Rangliste unter Ranglisten → Errungenschaften.
- Banner im Spiel: Neue Errungenschaften erscheinen unten rechts wie bei Steam (Spieler- bzw. Speditions-Errungenschaft). Nur das Banner lässt sich abschalten: Einstellungen → Verkehrsfunk & Blitzerwarner.
- Neu: Fahrer-Level 1–1000 im Profil mit XP-Leiste. Jedes Level wird etwas schwerer. Das Level bleibt beim Wechsel der Spedition erhalten.
- Alle 50 Level bekommt die Speditionsleitung einen rot markierten Hinweis: Gehaltserhöhung +20 % bis +100 % oder ablehnen (höchstens +300 % auf das Grundgehalt).
- Dienstgrade vergibt nur noch die Leitung – keine automatische Beförderung über XP mehr. Beförderungen und Fahrer des Monats stehen in der Personalakte.
- Launcher: Der Schalter für die Warnung „Sicherer Fahrer“ wurde nicht gespeichert – behoben.
- Overlay: Die Größe sprang nach dem Bearbeiten zurück, wenn man am Fensterrand gezogen hat – jetzt wird sie immer gespeichert, auch über die volle Bildschirmbreite.
- Overlay: Mit Alt+O bekommst du jetzt die Maus – das Overlay holt sich kurz den Fokus, das Spiel bleibt sichtbar, kein Alt+Tab. Fertig mit Alt+O oder Esc, danach hat das Spiel die Maus wieder.
- Dispatcher: Das Fenster passt sich dem Inhalt und deiner Bildschirmhöhe an – alles ist ohne Scrollen sichtbar. Auf kleinen Bildschirmen wird der Inhalt leicht verkleinert. Auswahllisten öffnen bei Bedarf nach oben.
- Anleitungen nennen keine festen Tasten mehr (F5/F9), sondern „Spielstand speichern“ und „Spielstand laden“ – jeder hat seine eigene Belegung.
- Anleitung: Abschnitt zum eigenen Auflieger an den Frachtmarkt-Ablauf angepasst.
- Fahrer Community: Alle Fahrer mit gewerteten Touren stehen jetzt automatisch in der Rangliste (bisher nur, wer „Mitmachen“ geklickt hatte). Abschalten unter Konto → Community & Multiplayer. Auf dem Handy sind Kilometer und Touren immer sichtbar.
- Divisionen (Bus): Prämien für „Kilometer im Linienverkehr“ und „Haltestellen bedienen“ werden jetzt in Touren umgerechnet – vorher wurde jeder Kilometer wie eine ganze Tour bezahlt (1.000 km = 1,5 Mio. €). Jetzt z. B. 1.000 km = 2 Touren = 3.000 €. Strafe und Gesamtprämie der Woche passen sich mit an.
- Neu im Profil: DLC-Übersicht – alle DLCs von ETS2 und ATS mit Steam-Titelbild, installierte farbig, fehlende ausgegraut. Der Launcher liest die installierten DLCs beim Start aus dem Spielordner (nur lesen). Ausblenden unter Profil bearbeiten → Benachrichtigungen & Privatsphäre.
- Passwort vergessen: Der Link steht jetzt immer auf der Anmeldeseite. Ohne E-Mail-Versand führt er zum SpedHub-Discord, dort setzt ein Admin ein temporäres Passwort. Konten ohne E-Mail-Adresse bekommen einen Hinweis.
- Bus-Prämien: Haltestellen- und Kilometer-Aufgaben rechnen mit dem Durchschnitt der echten, gefahrenen Linien (eine Tour = eine ganze Linie).
- Server-Warnung „reaktion“ erst, wenn der Server drei Messungen in Folge verzögert reagiert – einzelne Spitzen erscheinen nur noch im Diagramm.
- Profil: Bei den Auszeichnungen standen interne „XP“-Einträge (Erfahrungspunkte je Fahrt) – die sind jetzt ausgeblendet, es erscheinen nur echte Auszeichnungen.
- Profile anklickbar: Namen in der Community-Rangliste, im Podest und im Team einer Spedition öffnen das Fahrerprofil. Das Team auf der Speditionsseite ist nach Rolle gruppiert und innerhalb nach Rang sortiert.
- Bus (TruckersMP): Alle Linien aus dem Bus Job Dispatcher sind jetzt fest hinterlegt – mit Haltestellen in Reihenfolge, Teilstrecken, Fahrgästen und erwarteter Auszahlung. Eine Tour zählt erst, wenn die Linie bis zur Endhaltestelle gefahren ist; die Auszahlung entspricht dem Dispatcher (anteilig bei ausgelassenen Halten). Die Wochenaufgabe „Linie fahren“ der Division Personenverkehr nennt die Liniennummer aus dem Dispatcher. Ziele für Haltestellen und Kilometer richten sich nach der Länge der echten Linien.

## 1.6.20 – 2026-11-03 – Fehlerbehebung: SpedHub-Discord gut sichtbar verlinkt

- Discord-Icon oben in der Leiste von Launcher und Portal – ein Klick öffnet den SpedHub-Discord. Auch im Tray-Menü des Launchers.
- Webseite: Discord-Button oben, „Discord beitreten“ unter dem Download und ein Link in der Fußzeile.
- Anleitung: Hinweis „Fehler gefunden oder eine Idee?“ mit direktem Link zum Discord.
- Administratoren ändern den Einladungslink unter Administration → Einstellungen → Registrierung & Wartung; leer blendet alle Discord-Links aus.

## 1.6.19 – 2026-11-03 – Fehlerbehebung: Leitstand zählt Division-Aufgaben richtig

- Leitstand: Die Kachel zeigt jetzt die Zahl der noch offenen Division-Aufgaben. Vorher wurden Kilometer, Haltestellen und Touren aller Aufgaben zusammengezählt – daraus wurden z. B. 2.012 „Fahrten“.

## 1.6.18 – 2026-11-03 – Neu: Bonus „Sicherer Fahrer“

- Neu: Bonus „Sicherer Fahrer“ – wer die ganze Tour nicht schneller als 100 km/h fährt (auch in ATS, auch bei Bus-Touren), bekommt +5 % vom Frachterlös für die Spedition. Die Zeile steht in der Abrechnung der Tour – bei verlorenem Bonus mit Grund und Höchstgeschwindigkeit.
- 10 Sekunden zum Bremsen: Wirst du schneller, warnt dich der Launcher oben im Spiel mit Countdown (wie der Blitzerwarner). Bremst du rechtzeitig, bleibt der Bonus. Läuft der Countdown ab, ist er für diese Tour weg – der normale Erlös bleibt.
- Die Warnung lässt sich in den Einstellungen unter „Verkehrsfunk & Blitzerwarner“ abschalten. Administratoren stellen Bonus, Kulanzzeit und Grenze je Spiel unter Administration → Wirtschaft ein.

## 1.6.17 – 2026-11-03 – Overlay frei in der Größe, aufgeräumte Bottom Bar, keine Auflieger-Miete mehr

- Overlay: Im Bearbeiten-Modus (Alt+O) lässt sich das Overlay jetzt direkt in der Größe ändern – an den Rändern und Ecken ziehen. Strg + Mausrad ändert die Schriftgröße, Doppelklick auf die blaue Leiste setzt alles auf Standard zurück. Fertig wieder mit Alt+O.
- SpedHub Bottom Bar: Die Felder verteilen sich gleichmäßig über die ganze Breite und überlappen sich nicht mehr. Lange Werte (Fracht, Ziel) werden mit „…“ gekürzt. Ist die Leiste schmal, fallen zuerst weniger wichtige Felder weg (Kilometerstand, Modell, Telemetrie, Spielzeit).
- Miete je Tour: Auflieger kosten keine Miete mehr. Ohne eigene Ausstattung werden nur noch Lkw-Miete (10 %) und Mietniederlassung (5 %) vom Frachterlös abgezogen.

## 1.6.16 – 2026-11-03 – Dispatcher: Aufträge mit eigenem Auflieger im Frachtmarkt annehmen

- Dispatcher: Aufträge mit eigenem Auflieger werden nicht mehr direkt als beladener, laufender Auftrag in den Spielstand geschrieben. Sie kommen jetzt als Angebot in den Frachtmarkt der Startfirma – mit dem Aufbau deines Aufliegers.
- Im Spiel nimmst du den Auftrag im Frachtmarkt für eigene Auflieger an, fährst zur Startfirma und lädst dort. Danach setzt das Spiel die Navigation zum Ziel selbst.
- Behoben: Bei selbst eingetragenen laufenden Aufträgen fehlte dem Spiel der Abladeplatz – keine Navigation zum Ziel und in manchen Fällen ein Absturz des Spiels.
- Neu im Dispatcher: „Sicherung zurückspielen“ – den Spielstand von vor einem Auftrag mit einem Klick wiederherstellen (der jetzige Stand wird vorher gesichert).

## 1.6.15 – 2026-11-03 – Neu: Community-Livestreams (Twitch und YouTube)

- Neu: „Live aus der Community“ über der Pinnwand – wer gerade auf Twitch oder YouTube live ist, erscheint mit Live-Ring, Plattform-Symbol und LIVE-Kennzeichen. Ein Klick zeigt Titel, Spiel, Vorschaubild und Zuschauer; „Jetzt ansehen“ öffnet den Stream auf der Originalseite.
- Neuer Tab „Livestreams“ in der Pinnwand mit allen laufenden Streams als Karten, Filter für Twitch und YouTube und Suche nach Streamern.
- Profil → Einstellungen → „Meine Streaming-Plattformen“: Twitch per offizieller Anmeldung verbinden (ohne Rechte auf dein Konto), YouTube mit einem Bestätigungscode in der Kanalbeschreibung.
- Freiwillig: Angezeigt wirst du nur, wenn du „Meine Livestreams in der SpedHub-Community anzeigen“ einschaltest (standardmäßig aus). „Trennen“ löscht die Verknüpfung sofort.
- Multistreaming: Wer gleichzeitig auf Twitch und YouTube streamt, erscheint einmal in der Leiste und man wählt die Plattform.
- Nur Trucking: Angezeigt werden nur Streams aus Euro Truck Simulator 2 oder American Truck Simulator – bei Twitch über die Kategorie, bei YouTube über Titel/Tags oder wenn der SpedHub-Launcher das Spiel gerade meldet.
- Automatisch: Neue Streams erscheinen und beendete verschwinden ohne Neuladen, Zuschauerzahlen werden laufend aktualisiert.
- Neu in der Anleitung: „Livestreams: Twitch und YouTube verknüpfen“ – Schritt für Schritt, auch im Launcher über „So geht’s“.

## 1.6.14 – 2026-11-03 – Pinnwand: Reaktionen, Emojis und Clips

- Reaktionen wie bei Facebook: 👍 ❤️ 🥰 😆 😮 😢 😡 – Maus kurz auf „Gefällt mir“ lassen (am Handy lange drücken), dann die Reaktion wählen. Ein normaler Klick gibt 👍. Auch Kommentare lassen sich mit Reaktionen versehen.
- Unter jedem Beitrag steht, wer reagiert hat („Thomas, Flo und 12 weitere“). Ein Klick darauf zeigt die komplette Liste – mit Tabs je Reaktion.
- Emojis beim Schreiben: Über den 😊-Knopf im Beitrag und im Kommentarfeld, mit eigener Trucking-Auswahl 🚚🛣️⛽ und den zuletzt benutzten Emojis.
- Clips bis 30 Sekunden: Videos (MP4 oder WebM, bis 50 MB) direkt in der Pinnwand posten. Sie spielen stumm ab, sobald sie im Bild sind – Antippen schaltet den Ton ein.
- Neuer Tab „Clips“ im TikTok-Stil: ein Clip pro Bildschirm, zum nächsten scrollen bzw. wischen, Reaktionen und Kommentare seitlich.
- Beiträge und Clips werden 60 Tage nach dem Posten automatisch gelöscht, um Speicher zu sparen. In der letzten Woche steht am Beitrag, wann er verschwindet.

## 1.6.13 – 2026-11-03 – Neu: Saison-Events

- Neu: Saison-Events zu den großen Feiertagen – Ostern, Sommer-Urlaubsverkehr, Oktoberfest, Halloween, Weihnachten, Silvester und Neujahr sowie Independence Day und Thanksgiving für ATS. Jedes Event läuft rund 4–5 Wochen.
- Je Event drei Aufgaben für deine Spedition: 12 Touren mit passenden Frachten und wenig Schaden, 10 Touren mit festen Frachten über lange Strecken, 15 Touren mit festen Frachten ab 300 km und besonders vorsichtig gefahren.
- Belohnung: 40.000 €, 45.000 € und 60.000 € je Aufgabe, +80.000 € Bonus für alle drei – bis zu 225.000 € je Spedition. 70 % gehen an die Spedition, 30 % an die beteiligten Fahrer nach ihren Event-Touren. Dazu Abzeichen und Titel für Spedition und Fahrer.
- Gemeinschaftsziel: 1.000 Event-Touren für ganz SpedHub – wird es erreicht, bekommt jede beteiligte Spedition 25.000 € extra.
- Neue Seite „Saison-Events“ im Portal und im Launcher mit Fortschritt, Prämien, deinem Anteil, Rangliste und deinen Event-Touren. Popup zum Start eines Events und bei jeder geschafften Aufgabe; nach jeder Lieferung zeigt der Launcher, ob die Tour gezählt hat – und wenn nicht, warum.

## 1.6.12 – 2026-11-03 – Fix: Spielstand lädt nach Auftrag mit eigenem Auflieger

- Dispatcher / FrachtKontor: Aufträge mit eigenem Auflieger führten zu „Laden des Speicherstands fehlgeschlagen“. Ursache war eine falsch aufgebaute interne Kennung für den neuen Auftrag im Spielstand – sie entspricht jetzt genau dem Format des Spiels.
- Eigener Auflieger: Der Auftrag bekommt jetzt immer eine richtige Lieferfrist (Startzeit und Frist), auch wenn im Spielstand vorher kein anderer Auftrag lief.

## 1.6.11 – 2026-11-03 – Linux: Feinschliff

- Linux: Unter „Spielen“ stehen nur noch ETS2 und ATS (Start über Steam). TruckersMP und HaulMP gibt es unter Linux nicht als eigenes Programm, die Kacheln sind dort ausgeblendet.

## 1.6.10 – 2026-11-02 – SpedHub für Linux (AppImage)

- Neu: SpedHub für Linux als AppImage. Der Launcher erkennt automatisch, ob ETS2/ATS nativ oder über Proton läuft: Nativ baut er eine eigene Linux-Version des Telemetrie-Plugins ein, mit Proton die Windows-Version im Proton-Präfix. Spielstände findet er an beiden Orten (auch bei Steam als Flatpak oder Snap). Fahrten, Fahrtenbuch, Dispatcher, Spedition und Ranglisten sind dieselben wie unter Windows.
- Linux: Autostart über den Autostart-Ordner des Desktops, automatische Updates wie unter Windows. Der AFK-Manager nutzt unter Linux xdotool und xprintidle (X11 bzw. XWayland).
- Download für Linux auf der Startseite und der Anmeldeseite, sobald der Linux-Client mitgebaut wurde.

## 1.6.9 – 2026-11-02 – Dispatcher: nur Frachten, die Start und Ziel im Spiel kennen

- Dispatcher: SpedHub prüft jetzt, ob die Startfirma eine Fracht im Spiel überhaupt verlädt und die Zielfirma sie annimmt. Passende Frachten stehen oben in der Liste, unpassende sind markiert und es erscheint ein Hinweis. Hintergrund: Bei einer unpassenden Fracht kann das Spiel beim Laden „Änderungen am Spiel festgestellt“ melden und alle Lieferungen abbrechen.
- Fehlt die Fracht eines Auftrags im Spielstand, wählt der Dispatcher als Ersatz nur noch eine Fracht, die Start- und Zielfirma kennen.
- Frachtmarkt im Dispatcher: Auch geschätzte Tourvorschläge gehen nur noch an Zielfirmen, die die Fracht im Spiel annehmen.

## 1.6.8 – 2026-11-02 – Hotfix: Frachtmarkt im Dispatcher, Support-Sitzung live, fehlende Fracht

- Frachtmarkt im Dispatcher (Alt+D): Neuer Tab „Frachtmarkt“ – Aufträge annehmen, ohne aus dem Spiel zu wechseln. Ganz oben stellt SpedHub dir automatisch vier Touren ab der Stadt zusammen, in der du gerade stehst: kurz (bis 200 km), mittel (bis 500 km), länger (bis 1.200 km) und lang (bis 3.000 km). Darunter alle Angebote aus dem Frachtmarkt deiner Spedition. „Übernehmen“ legt den Auftrag für dich an und öffnet ihn direkt zum Schreiben in den Spielstand.
- Dispatcher: „Übernehmen“ bei einem Auftrag der Disposition füllt jetzt immer Start, Ziel und Fracht aus. Gibt es die Fracht des Auftrags in deinem Spielstand gerade nicht (z. B. Fracht-DLC fehlt oder sie wird im Moment nirgends angeboten), wählt SpedHub eine passende Fracht mit möglichst gleichem Aufbau vor und sagt dir das. Du kannst sie ändern – der Auftrag wird trotzdem über Start und Ziel zugeordnet.
- Support-Sitzung: Während der Support in deiner Spedition angemeldet ist, sieht er in Portal und Launcher wirklich nur deine Spedition – nicht mehr seine eigene.
- Support-Sitzung live mitverfolgen: Die Leitung sieht oben ein Band mit der Seite, die der Support gerade geöffnet hat, und seiner letzten Änderung. Unter „Verlauf“ stehen alle Änderungen der Sitzung mit Uhrzeit. Mit „Sitzung beenden“ kann die Leitung den Support jederzeit selbst abmelden. Der Verlauf wird mit dem Ende der Sitzung gelöscht.

## 1.6.7 – 2026-11-02 – Fahrtenbuch für die ganze Spedition, SpedHub-Support mit Tickets

- Launcher-Einstellungen aufgeräumt: Tastenkürzel, AFK-Manager, Radio und Hilfe & Protokolle haben jetzt eigene Tabs. Im Radio-Tab: Lautstärke, übersichtliche Senderliste (Klick = abspielen) und eigene Sender hinzufügen oder entfernen – sie zählen auch bei „nächster Sender“.
- AFK-Manager behoben: Er öffnet den TruckersMP-Chat jetzt selbst mit der Taste, auf der im Tastaturlayout „Y“ steht (deutsche Tastatur: Y und Z sind vertauscht), schreibt dann die Nachricht und schickt sie ab. Vorher wurde die falsche Taste gedrückt – dadurch gingen Menüs auf.
- Fahrtenbuch im Launcher: Spalten Fracht · Route · Strecke · Schaden · Erlöse · Abzüge · Status · Ende mit dezenten Trennlinien; Überschriften und Werte stehen genau untereinander.
- Fuhrpark: Der TruckersMP-Bus HVT Tourvego 16 SHD ist jetzt kaufbar – genauso wie ein Lkw (Marke HVT, im Auswahlmenü unter „Busse (TruckersMP)“) zum Preis wie beim Händler in TruckersMP (465.632 €). Mit Kennzeichen wie im Spiel fällt bei Bus-Touren keine Lkw-Miete an.
- Fahrtenbuch: Erlöse sind grün (im Launcher mit Plus), Abzüge wie die Miete bleiben rot. Beim Öffnen zeigt das Fahrtenbuch immer zuerst die eigenen Fahrten.
- Fahrtenbuch (Portal und Launcher): Oben wählst du „Meine Fahrten“, „Alle Fahrer der Spedition“ oder einen bestimmten Kollegen – und das Spiel (alle, ETS2 oder ATS). Darüber steht eine Übersicht zur Auswahl: Lieferungen, Kilometer, Erlös laut Spiel, Miete gesamt und Ø Frachtschaden. Jede Fahrt lässt sich mit Karte und Abrechnung öffnen – auch die der Kollegen.
- Neu: SpedHub-Support. Im Launcher unter Einstellungen → Hilfe & Protokolle, im Portal unter Ich → SpedHub-Support. Der Launcher hängt auf Wunsch sein Protokoll an – so finden wir Fehler deutlich schneller. Antworten des Supports siehst du direkt dort und bekommst eine Benachrichtigung.
- Support-Hilfe direkt in deiner Spedition: Bei kniffligen Problemen kann der Support anfragen, sich vorübergehend als Leitung in deiner Spedition anzumelden. Die Leitung (bzw. wer das Recht hat, die Firma zu verwalten) bekommt ein Popup mit „Annehmen“ oder „Ablehnen“. Deine Leitung bleibt dabei unverändert, und die Sitzung endet spätestens nach 2 Stunden automatisch.

## 1.6.6 – 2026-11-02 – Divisionen: Spielauswahl, Countdown und Wochenabschluss · Stellplätze je Niederlassung · Bus-Halt nur mit Feststellbremse

- Divisionen: Läuft bei euch noch eine Runde mit gemischten ETS2- und ATS-Aufgaben (unser Fehler bis 1.6.5), könnt ihr sie einmalig auf ETS2 oder ATS umstellen. Die Aufgaben des gewählten Spiels behalten ihren Fortschritt, der Timer läuft weiter.
- Divisionen: Vor dem Start wählt ihr per Auswahlmenü, aus welchem Spiel die Aufgaben kommen – ETS2, ATS oder auf Wunsch gemischt (ETS2 + ATS). Speditionen mit nur einem Spiel bekommen automatisch dessen Aufgaben.
- Divisionen: Vor dem Start sind die kommenden Aufgaben als Vorschau zu sehen.
- Divisionen: Während die Runde läuft, zählt ein Countdown sekundengenau herunter. Sind die 7 Tage um, erscheint ein deutlicher roter Hinweis „Die Divisionsaufgaben sind abgelaufen“.
- Divisionen: Neuer Button „Woche abschließen“ – jederzeit möglich, auch vor Ablauf. Nicht geschaffte Aufgaben werden als nicht erfüllt abgehakt, die Woche wird abgerechnet (Prämie bzw. Strafe wie bisher; vorher steht da, was herauskommt). Danach erscheinen die nächsten Aufgaben. Abschließen und Starten dürfen die Leitung und alle mit dem Recht „Divisionsaufgaben starten“.
- Divisionen: Bei Aufgaben ohne feste Strecke stand bei „Startstadt“ nichts – jetzt steht dort korrekt „beliebig“.
- Niederlassungen: Eine gekaufte Niederlassung bringt 3 Stellplätze mit (auch bereits gekaufte). Weitere Stellplätze und Garagen kauft ihr unter Firma → Entwicklung für einen bestimmten Standort. Ist eine Niederlassung voll, kommt „Kein Platz auf dem Hof“. Die Stellplätze je Standort stehen unter „Fahrzeugstellplätze“.
- Versicherung: Kostet nie mehr 0 € – ohne Fahrzeuge gilt der Mindestbeitrag für 1 Lkw bzw. 1 Auflieger.
- Bus-Touren: Ein Halt zählt nur noch mit angezogener Feststellbremse (15 Sekunden). Warten an der Ampel oder im Stau zählt nicht mehr als Haltestelle.

## 1.6.5 – 2026-11-02 – Dispatcher erkennt Auflieger im neuen Spielstand-Format, Kennzeichen im FrachtKontor

- Dispatcher: Eigener Auflieger und eigener Lkw werden jetzt auch im neuen Fahrzeugformat der Spielstände erkannt (aktuelle ETS2/ATS-Versionen). Vorher hieß es dort „Auflieger nicht angekuppelt“, obwohl er dran war.
- FrachtKontor → Auflieger & Standorte: Das Kennzeichen lässt sich jetzt zusammen mit dem Standort ändern. Es muss genau wie im Spiel lauten, damit keine Auflieger-Miete anfällt.

## 1.6.4 – 2026-11-02 – Route auf der echten Karte, alle DLC-Auflieger, Abrechnung ohne Frachterlös

- Fahrtenbuch im Launcher: Die Route einer Tour wird jetzt auf unserer Live-Karte gezeigt – mit Straßen und Städten, Start (grün) und Ziel (rot). Andere Fahrer werden dort nicht angezeigt.
- Auflieger-Katalog vervollständigt aus den Spieldateien: Jetzt auch alle Auflieger von Schmitz Cargobull, Kässbohrer, Kögel, Tirsan und Wielton (ETS2) sowie Lode King (ATS) – mit Händlerpreis und erlaubten Frachten aus dem Spiel. Insgesamt 85 Auflieger in ETS2 und 33 in ATS.
- Abrechnung: Bei Touren ohne Frachterlös (z. B. Bus-Touren) stehen keine Mietzeilen mit 0,00 € mehr und kein falsches „Alles eigen“ – stattdessen der Hinweis, dass ohne Frachterlös keine Miete berechnet wird.

## 1.6.3 – 2026-11-02 – Auflieger aus dem Spielkatalog, Mods zum Festpreis, Wartung 50.000 km, feste Kredite

- Auflieger kaufen nur noch aus dem offiziellen Spielkatalog: Marke wählen, dann die Art – der Händlerpreis aus dem Spiel steht direkt dabei. Danach nur noch Standort und Kennzeichen. Fest eingebaut sind alle Auflieger aus ETS2 und ATS (SCS, Krone, Schwarzmüller, Feldbinder …); weitere DLC-Auflieger ergänzt der Launcher aus den Spieldateien, ihr Preis bleibt im Rahmen der offiziellen Auflieger gleichen Aufbaus.
- Erlaubte Frachten je Auflieger kommen aus dem Spiel und stehen beim Kauf und beim Auflieger im Fuhrpark – ohne Ladegewicht, Achsen oder sonstige freie Angaben.
- Keine freien Felder mehr: Bei Lkw und Aufliegern lassen sich nur noch Kennzeichen, Fahrer, Auflieger bzw. Zugmaschine, Standort und Notizen ändern. Marke, Modell, Art und Preis sind nach dem Kauf fest.
- Mod-Lkw und Mod-Auflieger: zum festen Preis von 200.000 € (Lkw) bzw. 150.000 € (Auflieger), nur mit Kennzeichen. Bei der ersten Fahrt prüft SpedHub, dass es wirklich eine Mod ist: Ein offizielles Fahrzeug zählt nicht als eigen (es fällt weiter Miete an, die Leitung wird informiert); eine echte Mod wird mit Marke und Kennung festgeschrieben.
- Wartung fest alle 50.000 km – für Lkw und Auflieger. Auflieger haben jetzt einen Kilometerstand und verschleißen wie Lkw. Die Werkstatt zeigt Lkw und Auflieger getrennt, beide lassen sich zur Wartung schicken.
- Versicherung: neue Auflieger-Kasko (45 €, 75 € oder 110 € je Auflieger und Monat). Die Lkw-Kasko kostet jetzt 180 €, 290 € oder 420 € je Lkw und Monat; Auflieger zählen dort nicht mehr mit.
- Kredite mit fester Auswahl: 50.000 €, 100.000 €, 250.000 € oder 500.000 €, Laufzeit 2, 3, 4 oder 6 Monate, 8,9 % Zins. Vor dem Abschluss steht da, was du insgesamt zurückzahlst – Monatsrate, Zinsen gesamt und Gesamtbetrag. Laufende Kredite bleiben unverändert.

## 1.6.2 – 2026-11-02 – Miete: Marke und Kennzeichen müssen passen, Dispatcher: angekuppelter Auflieger, keine Doppel- und Langzüge

- Fuhrpark: Neuer Bereich „Auflieger“ – eure Auflieger auf einen Blick, und kaufen lassen sie sich jetzt auch hier („Auflieger kaufen“). Es ist derselbe Kauf und derselbe Bestand wie im FrachtKontor: Was ihr im einen Bereich kauft, steht sofort auch im anderen. Beim Kauf lässt sich gleich das Kennzeichen eintragen.
- Fuhrpark: In der Fahrzeugliste steht jetzt der feste Auflieger jedes Lkw, in der Aufliegerliste die Zugmaschine – so sieht man die Zuordnung Fahrer → Lkw → Auflieger auf einen Blick. Behoben: Den festen Auflieger kann man jetzt auch beim Bearbeiten eines Lkw ändern (bisher nur beim Anlegen).
- Behoben (Portal, vor allem am Handy): Beim schnellen Wechseln im Menü zeigte eine Seite manchmal den Inhalt der vorher angetippten Seite (z. B. Titel „Fuhrpark“, darunter der Leitstand). Jetzt erscheint immer die zuletzt gewählte Seite.
- Mietausstattung: Eigener Lkw und Auflieger zählen jetzt nur, wenn Marke UND Kennzeichen im Spiel mit dem Fahrzeug im Fuhrpark übereinstimmen (Groß-/Kleinschreibung und Schreibweisen wie „Mercedes-Benz“/„Mercedes“ egal). Maßgeblich sind Lkw und Auflieger bei der Lieferung – auch wenn der Auflieger erst unterwegs angekuppelt wurde. Passt etwas nicht, nennt die Abrechnung den Grund (z. B. „Kennzeichen passt, aber die Marke nicht“). Im FrachtKontor gekaufte Auflieger bekommen die Marke aus dem Spiel.
- Behoben: Kennzeichen aus dem Spiel enthalten Formatierung (Plaketten und z. B. die französische Departementnummer als Bild). Dadurch wurden lange Kennzeichen abgeschnitten, und Lkw und Auflieger im Fuhrpark wurden oft nicht erkannt. SpedHub liest jetzt das lesbare Kennzeichen (z. B. „K NV 9793“ oder „AK-668-DL. 67“) – so trägst du es im Fuhrpark ein.
- Niederlassung kaufen: Die Stadt wählst du jetzt aus einer Liste der Städte im Spiel (bei ETS2 und ATS auch das Spiel). Eine Spedition kann bis zu 10 Niederlassungen haben – jede in einer eigenen Stadt. Stellplätze, Garagen und Betriebshof kommen an einen vorhandenen Standort in der gewählten Stadt oder eröffnen dort einen neuen.
- Behoben (Dispatcher): Ein angekuppelter eigener Auflieger wurde manchmal als „nicht angekuppelt“ gemeldet. Ursache: Nach dem ersten Öffnen blieb der Dispatcher beim zuerst gewählten Spielstand – ein neuer Schnellspeicherstand (F5) wurde beim „Aktualisieren“ nicht übernommen. Jetzt nimmt er bei jedem Öffnen und Aktualisieren den neuesten Spielstand (außer du hast selbst einen anderen gewählt) und weist auf neuere Spielstände hin.
- Behoben (Dispatcher): Je nach Spielversion steht der angekuppelte Auflieger an einer anderen Stelle im Spielstand – beide Stellen werden jetzt geprüft.
- Dispatcher: Standardmäßig wird das Profil geöffnet, in dem zuletzt gespeichert wurde.
- Behoben (Dispatcher, Auflieger aus dem Spiel): Statt Doppel-, B-Double- oder Langzug-Kombinationen schreibt der Dispatcher jetzt Einzelauflieger. Gibt es eine Fracht im Spielstand nur auf einer Kombination, nimmt er einen Einzelauflieger mit gleichem Aufbau (mit passender, kleinerer Menge). Kombinationen gibt es nur noch auf Wunsch („Auch Doppel- und Langzüge zeigen“) und nur dort, wo sie zugelassen sind.

## 1.6.1 – 2026-11-02 – Mietausstattung je Tour, Fahrtenbuch mit Tour im Detail

- Mietausstattung je Tour: Wer ohne eigene Ausstattung fährt, mietet sie – Lkw-Miete 10 %, Auflieger-Miete 5 % und Mietniederlassung 5 % vom Frachterlös. Kein Abzug, wenn dem Fahrer ein eigener Lkw bzw. Auflieger zugewiesen ist oder die Spedition eine Niederlassung hat. So lohnt es sich, die eigene Spedition aufzubauen.
- Eigener Lkw und Auflieger zählen nur, wenn genau dieses Fahrzeug gefahren wurde: Das Kennzeichen im Spiel muss mit dem im Fuhrpark übereinstimmen (Groß-/Kleinschreibung, Leer- und Bindestriche egal). Die Abrechnung nennt den Grund, falls doch Miete anfällt – z. B. „gefahren wurde DU SH 731, zugewiesen ist L-1 (DU SH 730)“.
- Fahrtenbuch: Jede Fahrt zeigt, welche Miete angefallen ist (Miet-Lkw, Miet-Auflieger, Mietstandort oder „Alles eigen“), und lässt sich anklicken – im Portal und im Launcher.
- Neu: Tour im Detail – Route mit Karte, Lade- und Entladeort mit Land, Fracht und Gewicht, geplante und gefahrene Strecke, Fahrzeit im Spiel und real, Schaden, Verdienst, Strafen und XP, Lkw und Auflieger mit Kennzeichen, Verbrauch, Tanken, Maut und Höchstgeschwindigkeit.
- Abrechnung je Tour: Frachterlös, Abzüge des Kunden, jede Miete als eigene Zeile und die Gutschrift für die Spedition – dazu, wie viel mit eigener Ausstattung mehr übrig bliebe.

## 1.6.0 – 2026-11-02 – Feste Regeln für Finanzen, Fuhrpark und Standorte, Auflieger aus dem Spiel

- Standorte und Stellplätze legt jetzt SpedHub fest: Niederlassungen lassen sich nicht mehr frei anlegen, Stellplätze, laufende Kosten, Art und Stadt sind nicht mehr von Hand änderbar. Neue Standorte gibt es unter Firma → Entwicklung → Investitionen – neu dabei die Niederlassung (150.000 €, 1.500 €/Monat) für eine weitere Stadt. Name, Anschrift, Leitung und Notizen bleiben frei. Lagerbestände gibt es nur noch im Lagerhaus.
- Auflieger aus dem Spiel: Im FrachtKontor kauft ihr nur noch Original-Auflieger aus dem Spiel (auch DLC-Auflieger) zum Händlerpreis im Spiel. Den Katalog liest der Launcher aus euren Spieldateien.
- Fester Auflieger je Zugmaschine: Beim Lkw lässt sich ein fester Auflieger zuordnen. Er zieht an den Standort des Lkw mit, und beim Zuweisen eines Auftrags mit diesem Lkw trägt die Disposition ihn automatisch ein.
- Rechnungen entstehen nur noch automatisch aus gelieferten Aufträgen – „Rechnung anlegen“ gibt es nicht mehr. Kunden zahlen nach fester Zahlungsmoral.
- Kredite mit festen Konditionen: Betriebsmittelkredit 9,9 % (12 oder 24 Monate) und Investitionskredit 7,9 % (24 oder 36 Monate). Der Kreditrahmen ist 2× der Umsatz der letzten 90 Tage, mindestens 50.000 €, höchstens 2 Mio. €.
- Laufende Kosten zeigt SpedHub jetzt selbst an (Standorte, Leasing, Kreditraten, Versicherungen, Betriebskosten) – eigene Einträge sind nicht mehr möglich.
- Monatsabschluss und Gehaltslauf laufen automatisch zum Monatsende – ohne Knopf.
- Lkw nutzen sich beim Fahren ab (Verschleiß aus dem Spiel, mindestens 1 % je 1.000 km). Werkstatt und Schäden kosten feste Preise: 350 € plus 120 € je Prozent Verschleiß, je nach Preisklasse des Lkw (×0,8 bis ×1,6); Auflieger 150 € plus 40 € je Prozent. Wartungsvertrag und eigene Werkstatt geben weiter Rabatt.
- Schluss mit Geld aus dem Nichts: Keine manuellen Buchungen im Journal mehr, Stornos nur noch für alte Handeinträge, und frei eingetragene Auftragspreise werden auf einen festen Satz je km und Fracht begrenzt.

## 1.5.9 – 2026-11-01 – Einheitliches Wirtschaftsmodell, Lesbarkeit, Speditionen wiederherstellen

- Einheitliches Wirtschaftsmodell: Spielmodus und Schwierigkeitsgrad gibt es nicht mehr. Jede neue Spedition startet gleich mit 250.000 € Startkapital im Wirtschaftsmodus – ohne Stellplätze. Stellplätze kauft ihr vom Firmenkonto unter Unternehmensentwicklung → Investitionen: neu einzelne Stellplätze (+1, 25.000 €) und Garagen (+3, 60.000 €), dazu wie bisher Betriebshöfe (+5). Bestehende Speditionen behalten ihre bisherigen Stellplätze und ihren Fuhrpark.
- Neu: Lkw lassen sich einem Standort zuweisen (Fuhrpark → Feld „Standort“). Hat eine Spedition mehrere Standorte, steht jeder Lkw an seinem – höchstens so viele, wie der Standort Stellplätze hat.
- Behoben (Portal und Launcher): Auf manchen Windows-PCs lagen bei fetter Schrift die ersten Buchstaben übereinander (z. B. in Benachrichtigungen und Namen). Auswahllisten (Rolle, Status, Filter …) zeigen ihre Einträge wieder lesbar an, und der Firmenname bleibt auch auf hellen Titelbildern gut lesbar.
- Plattformleitung: Eine versehentlich aufgelöste Spedition lässt sich jetzt wiederherstellen – im Root Control Center unter Firmen „Reaktivieren“ oder im Portal unter Administration → Benutzer & Firmen auf „aktiv“ setzen. Der Inhaber ist danach wieder Mitglied, seine Divisionen und die abgebrochenen Kontor-Fahrten kommen zurück.
- Behoben: Plattform-Administratoren ohne eigene Spedition sahen den Menüpunkt „Administration“ nicht mehr.

## 1.5.8 – 2026-11-01 – Radio-Senderliste, Dispatcher: nur zugelassene Auflieger

- Radio: Seit dem neuen Spielradio liefert das Spiel keine Internet-Senderliste mehr mit – deshalb stand nur SimFM zur Auswahl. SpedHub bringt jetzt eine eigene Liste mit rund 170 Sendern mit – SimFM bleibt an erster Stelle, danach Sim-Radios, UKW-Radios und Internetradios (Alt+N schaltet weiter). Eigene Sender aus der live_streams.sii im Dokumente-Ordner werden weiterhin ergänzt.
- Behoben (Dispatcher): Aufträge mit einem Auflieger, der im Start- oder Zielland nicht zugelassen ist (z. B. Doppel- oder Langzüge), ließen sich schreiben – beim Laden verwarf das Spiel dann den Spielstand und man musste einen neuen Ort wählen. Der Dispatcher nimmt jetzt einen Auflieger, den das Spiel auf dieser Strecke selbst anbietet; gibt es keinen, kommt vorher ein verständlicher Hinweis statt eines kaputten Spielstands. Gilt auch für Aufträge mit eigenem Auflieger.
- Behoben: Wer seinen Dokumente-Ordner verschoben hat (z. B. nach D:\Users\Name\Documents oder in OneDrive), bekam in Truck Tools, Dispatcher und Spielwelt „Kein Profil gefunden“. SpedHub sucht den Spielstand-Ordner jetzt automatisch auf allen Laufwerken und in OneDrive. Neu unter Einstellungen → Spielstand-Ordner: Ordner sehen und bei Bedarf von Hand wählen.

## 1.5.7 – 2026-11-01 – 12 Sprachen, Tastenkürzel frei belegen, Divisionen: 2 Touren je Fahrer

- Neu: SpedHub in 12 Sprachen – Deutsch, Englisch, Polnisch, Russisch, Türkisch, Französisch, Spanisch, Portugiesisch (Brasilien), Italienisch, Niederländisch, Tschechisch und Ukrainisch. Bei der Installation wählst du die Sprache im Auswahlmenü; beim ersten Start nach dem Update fragt der Launcher einmal nach. Im Portal steht die Sprache im Kontomenü und auf der Startseite oben rechts. Fehlt irgendwo eine Übersetzung, erscheint der englische Text.
- Divisionen: Wochenaufgaben richten sich jetzt nach einer einfachen Regel – 2 Touren je Fahrer: 1 Fahrer 2 Touren, 2 Fahrer 4, 3 Fahrer 6, ab 4 Fahrern höchstens 8 Touren je Aufgabe. Die Division selbst bleibt unbegrenzt. Haltestellen- und Kilometeraufgaben im Personenverkehr zählen entsprechend (8 Halte bzw. 500 km je Tour).
- Spedition auflösen: Bist du als Inhaber allein in deiner Spedition, kannst du sie jetzt selbst auflösen (Firma → Profil → Mitgliedschaft). Zur Bestätigung tippst du den Namen ein; offene Fahrten werden storniert, die Daten bleiben archiviert.
- undefined
- Tastenkürzel: Neuer Abschnitt unter Einstellungen → Tastenkürzel. Jedes Kürzel lässt sich frei belegen – Launcher, Ansichten im Spiel, Radio, Verkehr melden, Dispatcher und Overlay. Doppelte oder von Windows belegte Kürzel werden rot markiert, ↺ stellt den Standard wieder her. Die Alt-Kürzel bleiben der Standard.
- Anleitung überarbeitet: neue Themen zu Tastenkürzeln, Verkehrsfunk & Blitzerwarner, Truck Tools, Bus-Touren und Handy-App; veraltete Angaben (alte Launcher-Leiste, nur zwei Sprachen) entfernt.

## 1.5.6 – 2026-11-01 – Truck Tools im Launcher, FrachtKontor ohne eigenen Auflieger

- Neu im Launcher: Truck Tools (Einstellungen → Truck Tools) – Spielstand bearbeiten. Auflieger: Kennzeichen, Ladungsgewicht, Leergewicht, Länder-Sperre aufheben, reparieren, unterwegs wechseln. Lkw: Motor und Getriebe tauschen, Logo entfernen, Position setzen (Teleport), unterwegs wechseln, Kennzeichen, reparieren, tanken (auch frei bis 1000 %), Kilometerstand. Profil: Kontostand, Erfahrung, Fähigkeiten und ADR, alle Garagen, Städte und Händler; Profil sichern, klonen, umbenennen, Einstellungen kopieren; Entwicklermodus und große Konvois. Vor jeder Änderung wird automatisch gesichert; das Spiel darf offen bleiben – danach den Spielstand neu laden.
- FrachtKontor: Fahrten gehen jetzt auch ohne SpedHub-Auflieger. Dann fährst du jede Etappe mit dem Auflieger, den das Spiel zur Fracht stellt. Bisher blieb die Fahrt mit „Bitte einen Auflieger wählen“ im Entwurf hängen und kam nie im Dispatcher an.
- Ältere Launcher bleiben mit dem Server verbunden, auch seit er über https://sped-hub.com läuft.
- Behoben: Das Bus-Symbol bei Bus-Touren war im Launcher riesig groß.

## 1.5.5 – 2026-11-01 – FrachtKontor, Android-App, Bus-Touren, Verkehrsfunk und Blitzerwarner

- Neu: FrachtKontor – Frachten ab dem Standort deines Lkw (live aus dem Spiel, mit Umkreis und Aufbau-Filter), Fahrten mit mehreren Etappen und Sammelladungen, eigene SpedHub-Auflieger mit Standort (kaufen im FrachtKontor), automatische Überführung, wenn der Auflieger woanders steht, Zuweisen an Fahrer, Lkw und Auflieger. Jede Frachtetappe landet im Dispatcher (Alt+D), Überführungen erkennt SpedHub an der Live-Position. Der bisherige Frachtmarkt bleibt daneben bestehen.
- Dispatcher (Beta): Aufträge jetzt auch mit dem eigenen Auflieger. Im Dispatcher „Eigener Auflieger“ wählen – passende Frachten für deinen Aufbau werden vorgeschlagen, nach dem Laden des Spielstands ist der Auflieger beladen und der Auftrag läuft. Die Disposition kann das beim „Ins Spiel senden“ gleich mit festlegen.
- Neue Startseite unter sped-hub.com: zeigt vor der Anmeldung, was SpedHub kann – Live-Karte, FrachtKontor, die wichtigsten Funktionen, Einstieg in drei Schritten und aktuelle Zahlen der Plattform. Anmeldung und Registrierung haben eigene Adressen (#/anmelden, #/registrieren).
- Info-Fenster über dem Spiel (Bus-Tour, Alt+G, Alt+E …) lassen sich jetzt platzieren: links oder rechts, jeweils oben, Mitte oder unten – im Overlay Studio unter „Verhalten“.
- Neue Tastenkürzel – immer nur Alt + eine Taste: Alt+Y Launcher, Alt+O Overlay mit der Maus bearbeiten, Alt+D Dispatcher (vorher Strg+D), Alt+Z Desktop-Begleiter, Alt+L Live-Karte, Alt+H Radio. Außer Launcher und Desktop-Begleiter sind alle Kürzel nur aktiv, solange das Spiel läuft.
- Radio: Neben SimFM (bleibt Standard) stehen jetzt alle Sender aus der Senderliste des Spiels zur Auswahl – nach Sprache sortiert, einstellbar per Auswahlliste in den Einstellungen. Im Spiel: Alt+H an/aus, Alt+N nächster Sender.
- Neue Ansichten im Spiel (gleiche Taste nochmal schließt): Alt+G Spielinfos, Alt+X Auftrag, Alt+F Freunde (gefolgte Fahrer online), Alt+S TruckersMP-Server, Alt+W Verkehr in der Nähe, Alt+E Zusammenfassung der Fahrt. Bei Bus-Touren öffnet sich die Bus-Ansicht von selbst.
- Neu: Bus-Touren werden automatisch erfasst – zum Beispiel aus dem Bus-Dispatcher von TruckersMP. Der Launcher erkennt den Bus und zählt jede Haltestelle, an der du mindestens 15 Sekunden mit Feststellbremse hältst. Fahrtenbuch, Gehalt und Ranglisten zählen mit.
- Buslinien: SpedHub lernt die Linien aus den gefahrenen Touren und erkennt sie beim nächsten Mal wieder – mit Vollständigkeit (alle Halte in der richtigen Reihenfolge) und Pünktlichkeit. Zu finden unter Division → Buslinien.
- Neue Division „Passenger Transport – Personenverkehr“ mit vier Wochenaufgaben: Linie fahren, Haltestellen bedienen, pünktlich und vollständig, Kilometer im Linienverkehr. Vorbereitet für das Bus-DLC von SCS.
- Neu: Verkehrsfunk – Unfall, Stau, Blitzer, Baustelle, Gefahrenstelle und Wartezeit an Grenze/Fähre melden. Melden mit einer Taste: Alt+A Unfall, Alt+Q Stau, Alt+M zähfließender Verkehr, Alt+R Baustelle, Alt+V liegengebliebenes Fahrzeug, Alt+B Blitzer, Alt+P Moderator (nur TruckersMP/HaulMP). Auf eine Warnung reagieren: Alt+J noch da, Alt+U weg, Alt+K 30 Minuten stumm.
- Warnungen erscheinen oben in der Mitte über dem Spiel mit kurzem Signalton – nur für Stellen vor dir in deiner Fahrtrichtung. Meldungen gelten nur in deiner Welt: Einzelspieler, TruckersMP (je Server) oder HaulMP.
- Stau wird zusätzlich automatisch erkannt, wenn mehrere SpedHub-Fahrer am gleichen Abschnitt länger als zwei Minuten langsam fahren.
- Blitzerwarner für die festen Blitzer im Spiel: Warnung bei 2 km, 1 km, 500 m, 200 m und 100 m – rot und blinkend, wenn du zu schnell bist. Alles einzeln einstellbar unter Einstellungen → Verkehrsfunk & Blitzerwarner.
- Live-Karte: Verkehrsmeldungen und Blitzer auf der Karte, Weltauswahl und Knopf „Melden“ – auch am Handy, gemeldet wird an der Position deines Lkw im Spiel.
- Neu: SpedHub als Android-App – zum Download im Kontomenü unter „Handy-App (Android)“, ohne Play Store. Öffnet SpedHub im Vollbild mit eigenem App-Symbol.
- Push-Benachrichtigungen aufs Handy: neue Aufträge, Benachrichtigungen und private Nachrichten kommen direkt an – auch wenn die App geschlossen ist. Ein- und ausschalten unter Einstellungen → Benachrichtigungen & Privatsphäre.
- Komplett neue Handy-Ansicht des Portals: Leiste unten mit den wichtigsten Bereichen und „Mehr“, Menü zum Ausklappen, Tabellen als übersichtliche Karten, Filter hinter einem Knopf, Dialoge als Blatt von unten.
- Zurück-Taste am Handy schließt geöffnete Dialoge und das Menü, statt die Seite zu verlassen.
- Nachrichten und Team-Chat am Handy: erst die Liste, dann die Unterhaltung im Vollbild; Kanäle als wischbare Leiste.
- Fahrerprofil am Handy: Profilbild mittig, Follower und Folgt als Leiste, Knöpfe in voller Breite.
- Dispositionsboard am Handy: Spalten zum Wischen.
- Plattformleitung: Android-App unter Administration → Sicherungen & Updates hochladen. Die Verknüpfung von App und Website richtet der Server dabei automatisch ein.
- SpedHub unterstützen: Der Hinweis zu Ko-fi erscheint einmalig nach dem Update, danach jederzeit über „♥ Spenden“ unten links unter deinem Namen, im Kontomenü und im Launcher (Einstellungen und Infobereich). SpedHub bleibt kostenlos – Spenden bringen keine Vorteile.

## 1.5.4 – 2026-11-01 – Fahrerprofile, Pinnwand, Nachrichten und Live-Karte für alle

- Zeitleiste im Fahrerprofil als Lebenslauf: automatisch nur Registrierung, Spedition beigetreten und Spedition verlassen (mit Dauer) – neuester Eintrag oben.
- Discord-Status „Spielt SpedHub“: Der Launcher zeigt in Discord Spiel, Strecke, Fracht und Restkilometer. Abschaltbar unter Einstellungen → Erfassung & Sichtbarkeit.
- Live-Karte: Fahrer anderer Speditionen werden jetzt angezeigt – vorher sah man nur die eigene Spedition. Wer nicht für alle sichtbar sein will, schaltet es unter Einstellungen → Benachrichtigungen & Privatsphäre ab (die eigene Spedition sieht ihn immer).
- Neu: Fahrerprofil für jeden Spieler – mit Profilbild, Titelbild, Spedition und Kürzel, Links (Steam, TruckersMP, Twitch, YouTube, Discord …), Statistiken für ETS2 und ATS, häufigsten Lieferungen, Auszeichnungen und Zeitleiste. Zu finden unter „Speditionen / Fahrer“ → Fahrer.
- Profilen folgen und im Profil eine eigene Pinnwand: Andere können dir etwas ins Profil schreiben (abschaltbar).
- Neu: Pinnwand für alle – Beiträge mit Text, Foto und Link, Kommentare und „Gefällt mir“. Im Portal und im Launcher zwischen Start und Frachtmarkt.
- Private Nachrichten zwischen Spielern: Briefsymbol oben rechts mit Zahl der ungelesenen Nachrichten. Blockieren ist möglich.
- Oben rechts dein Profilbild mit Speditionskürzel und Menü: Mein Profil, Einstellungen, Nachrichten, Abmelden. Unter Einstellungen füllst du dein Profil aus.
- Mein Firmenprofil: Knopf „Kündigen“ – Spedition mit Begründung (mindestens 100 Zeichen) verlassen. Website- und Discord-Links stehen jetzt unter dem Steckbrief.
- Leitstand: statt „Aufträge überfällig“ und „ohne Fahrer“ steht dort, wie viele Division-Fahrten noch offen sind – „Ansehen“ führt direkt zur Division. Die Live-Zentrale ist entfernt (die Live-Karte ersetzt sie).
- Dispatcher: Bei Touren mit Fähre oder Zug war die Lieferzeit nach dem Laden schon überschritten. Die Überfahrtszeit wird jetzt wie im Spiel übernommen – die Lieferzeit ist genauso lang wie bei normalen Frachten.
- Lkw verkaufen: Du bekommst fest 30 % vom Kaufpreis – ein Klick, keine Preiseingabe.
- Lkw kaufen in drei Schritten: Spiel → Marke → Modell. Der Kaufpreis (Händlerpreis im Spiel, Grundausführung) steht groß darunter – für alle ETS2- und ATS-Lkw.
- Kartendateien für alle: Liegt ets2.pmtiles bzw. ats.pmtiles im Ordner „karten“ neben der Server-exe, sehen alle Fahrer die Karte automatisch – ohne Hochladen.

## 1.5.3 – 2026-10-31 – Einfacher: Frachtmarkt, zentrale Wochenaufgaben, Lkw aus dem Spiel

- Live-Karte: die ganze Karte von ETS2 (und ATS, sobald die Kartendatei hochgeladen ist) – sofort sichtbar, mit allen Fahrern, die gerade unterwegs sind. Im Launcher zwischen Ranglisten und Einstellungen, im Portal unter Fahrer.
- Division Aufgaben: die vier Aufgaben stehen jetzt als Karten nebeneinander – Spiel, Startstadt, Zielstadt, Fracht und Liefermenge untereinander. Rahmen grün = erledigt, orange = fast fertig (ab 50 %), rot = offen.
- Divisionsaufgaben starten per Klick: Erst ab „Division Aufgabe starten“ laufen die 7 Tage. Starten dürfen Inhaber, Geschäftsführung, Dispositionsleitung, die Divisionsleitung und alle mit dem neuen Recht „Divisionsaufgaben starten“. Automatischer Start jeden Montag bleibt in den Divisions-Einstellungen wählbar.
- Divisionen lassen sich aktivieren und deaktivieren. Aufgaben gibt es nur noch für Divisionen, in denen Fahrer eingesetzt sind.
- Reiter umbenannt: „Division Aufgaben“ (vorher Meine Divisionen) und „Meine Divisionen“ (vorher Alle Divisionen).
- Fuhrpark: Lkw lassen sich einem Fahrer der Spedition zuweisen (Fahrzeug → Bearbeiten → Fahrer). Der Fahrer bekommt eine Benachrichtigung.
- Lkw kaufen ganz einfach: erst ETS2 oder ATS wählen, dann Lkw und Variante suchen. Der Preis ist genau der Händlerpreis im Spiel und wird vom Firmenkonto abgebucht.
- Ratenkauf: 4,5 % Zinsen, Laufzeit 3, 6 oder 12 Monate, mindestens 40 % Anzahlung. Alle übrigen Felder beim Anlegen sind weggefallen.
- Updates kommen sofort an: Der Launcher fragt jede Minute beim Server nach. Wird ein Update hochgeladen, meldet er sich spätestens nach einer Minute mit „Update verfügbar“.
- AFK-Manager überarbeitet: TruckersMP wird zusätzlich über das Spielfenster und den TruckersMP-Launcher erkannt, der Text wird wie echte Tastendrücke getippt, und läuft das Spiel mit Administratorrechten, sagt der Launcher genau, was zu tun ist. „Testen“ zeigt eine Diagnose.
- Portal aufgeräumt: „Aufträge“ heißt jetzt „Frachtmarkt“ und enthält nur noch den Frachtmarkt und „Nächste Touren“. Dir zugewiesene Aufträge stehen oben im Frachtmarkt.
- Nächste Touren: nur noch Touren, die an deinem Standort oder in einer Stadt höchstens 200 km entfernt starten – die nächsten zuerst.
- „Fahrten“ heißt „Fahrtenbuch“. Mein Dienst, Dienstplan und Live-Karte sind dort entfernt.
- Division im Portal wie im Launcher: Wochenstand als Kacheln, Aufgaben untereinander mit Spiel, Startstadt, Zielstadt, Fracht (wie im Spiel, Deutsch oder Englisch) und Zielmenge.
- Wochenaufgaben: Unter jeder Aufgabe klappst du auf, wer gerade eine passende Tour fährt (mit Strecke und Rest-Kilometern, ganz oben) und wer schon geliefert hat (mit Datum und Uhrzeit).
- Ranglisten im Portal und Launcher: Meine Spedition, Fahrer Community und Spedition Community. Saisonarchiv, Auszeichnungen und Fahrerbewertung sind dort entfernt.
- „Partner & Events“ heißt „Partner“; „Konvois & Events“ ist ein eigener Menüpunkt.
- Neu unter Fahrer: „Speditionen“ mit deinem Firmenprofil und der Firmenliste aller Speditionen – jede anklickbar.
- Fuhrpark: Beim Anlegen wählst du den Lkw aus einer durchsuchbaren Liste aller Lkw und Varianten aus ETS2 und ATS. Der Launcher liest sie aus deinen Spieldateien, Mod-Lkw aus deinem Mod-Ordner; andere Mod-Lkw trägst du selbst ein.
- Werkstatt: Lkw nur noch „Zur Wartung schicken“ – die Wartung läuft automatisch, danach ist der Lkw wieder einsatzbereit und die Kosten sind gebucht.
- Entfernt: Server-Hosting, Wirtschaftsaufträge, Großaufträge, der Bereich „Wirtschaft & Zahlen“, Anhänger, Reservierungen sowie „Regeln & Wirtschaft“ – diese Regeln legt SpedHub für alle gleich fest.
- Divisions-Wochenaufgaben jetzt zentral von SpedHub: jede Woche 4 feste Aufgaben je Division – eine konkrete Fracht, eine konkrete Strecke oder beides. Für alle Speditionen mit gleicher Division, gleichem Spiel und gleicher Kartenbasis identisch; niemand kann sie ändern oder tauschen.
- Nur echte Spielinhalte: Aufgaben entstehen ausschließlich aus Frachtangeboten, die in echten Spielständen beobachtet wurden – getrennt nach ETS2/ATS und Standardkarte/ProMods. Benötigte DLCs werden aus den Spielständen ermittelt und angezeigt. Fehlen Daten, gibt es keine Ersatzaufgabe.
- Alle Divisionsmitglieder zählen automatisch – kein „Mitmachen“ mehr nötig. Die Zielmenge folgt einer festen Staffel nach Mitgliederzahl; neue Mitglieder erhöhen sie, Austritte senken sie nie. Rang unter allen Speditionen mit derselben Aufgabe.
- Die Speditionsleitung verwaltet nur die Mitglieder (hinzufügen, entfernen, Mehrfachauswahl, Suche, mehrere Divisionen je Fahrer) und wählt die Kartenbasis ihrer Wettbewerbsklasse.
- Launcher: liest beim Einlesen des Spielstands zusätzlich die aktiven DLCs und Mods (nur lesen) und überträgt jeden Spielstand dafür einmal neu.
- Ingame-Overlay frei verschieben: überall hin (auch an den Rand und auf andere Bildschirme), nichts springt mehr zurück. Neu: Strg+Umschalt+M schaltet das Verschieben direkt im Spiel an und aus; im Verschiebe-Modus ist die ganze Fläche Griff.
- Overlay schneidet nichts mehr ab: Passen mehr Widgets nicht in die eingestellte Größe, wächst das Overlay automatisch mit; die untere Leiste bricht in weitere Zeilen um. Die Vorschau im Overlay Studio zeigt das genauso.
- Neues Update-Fenster im Launcher: Sobald ein Update bereitliegt, erscheint „Update verfügbar“ mit den Neuerungen – „Jetzt installieren“ oder „Später installieren“ (dann jederzeit unter Einstellungen → Updates, spätestens beim Beenden von SpedHub). Zusätzlich Hinweis im Ingame-Overlay und als Windows-Benachrichtigung; der Launcher sucht alle 20 Minuten nach Updates.
- Ein Spieler gehört immer nur zu einer Spedition: Bewerben oder Einstellen geht erst nach dem Austritt.
- Statistik-Fehler behoben: Fahrten mit nur einem Hinweis (z. B. Kilometerstand nach Werkstatt oder Fähre passt nicht) verschwanden still aus Profil, Statistik und Ranglisten. Sie zählen jetzt; beim Update werden betroffene Fahrten einmalig nachgewertet. Echte Auffälligkeiten (z. B. unmögliches Tempo) gehen weiter zur Prüfung.
- Doppelte Fahrten behoben: Der Launcher legte nach jeder Lieferung eine zweite „Fahrt“ mit 0 km an (der Auftrag stand noch kurz in der Telemetrie). Das erzeugte viele falsche Prüffälle. Behoben im Launcher; alte Geisterfahrten verwirft der Server automatisch.
- Launcher aufgeräumt: „Aufträge“ heißt jetzt „Frachtmarkt“ (nur noch der Frachtmarkt), „Fahrten“ heißt „Fahrtenbuch“ (ohne Unterpunkt Telemetrie – die steht in den Einstellungen). Bei kleinem Fenster überlappt nichts mehr.
- Division übersichtlich: Aufgaben untereinander mit Spiel, Startstadt, Zielstadt, Fracht und Zielmenge. Frachtnamen genau wie im Spiel – auf Deutsch oder Englisch je nach eingestellter Sprache (der Launcher liest sie aus den Spieldateien). Oben: Zeit übrig, Erfüllung, Prämie und Strafe.
- Ranglisten: „Meine Spedition“ zeigt alle Fahrer, „Community“ zeigt jetzt alle Speditionen – auch ohne Fahrten im Zeitraum.
- AFK-Manager: TruckersMP wird jetzt zuverlässig erkannt (über das im Spiel geladene TruckersMP-Modul statt nur über den Programmnamen – der TruckersMP-Launcher beendet sich nach dem Start).
- Keine Tempo-Prüfung mehr: „Unplausible Durchschnittsgeschwindigkeit“ und „Höchstgeschwindigkeit“ entfallen – SpedHub hat keine Geschwindigkeitsbegrenzung. Die Prüfung rechnete Spiel-Kilometer gegen echte Zeit und schlug deshalb bei fast jeder längeren Tour an. Alle Fahrten, die nur deswegen hingen, werden beim Update automatisch freigegeben und abgerechnet.
- Lenkzeit wird vollständig gezählt, auch wenn der Server langsam antwortet.
- Niederlassungen und andere Einträge lassen sich auch mit leeren Feldern (z. B. ohne Kosten) speichern.
- Benachrichtigungsglocke funktioniert wieder (Portal) und ist neu im Launcher.

## 1.5.1 – 2026-10-29 – Neues Design, Partnerschaften und genaue Ankunftszeit

- Neues, übersichtliches Design für Portal und Launcher: höchstens 8 Hauptpunkte, Unterseiten als Tabs, ruhige Karten. Im Portal wechselst du oben links zwischen „Fahrer“ und „Leitung“.
- Schnellsuche mit Strg+K: Seiten, Aufträge, Fahrer, Fahrzeuge und Städte sofort finden.
- Neue Startseite: deine aktuelle Fahrt als Strecke mit Ankunft in echter Uhrzeit, „Kollegen unterwegs“ (wer fährt was von wo nach wo), nächste Aufträge, Wochenaufgaben und deine Woche.
- Leitstand für die Leitung: alles, was heute zu erledigen ist, mit einem Klick – Bewerbungen, Aufträge ohne Fahrer, Partneranfragen, Werkstatt und mehr.
- Speditions-Partnerschaften: Anfrage und Zustimmung, Hilfe bei Divisionsaufgaben (Prämie wird nach Beitrag geteilt), Aufträge direkt an Partner weitergeben, gemeinsame Konvois und Events, Partner-Chat und Bündnis-Rangliste.
- Ankunftszeit im Overlay und im Launcher korrigiert: Die Restzeit wird jetzt in echte Minuten umgerechnet (gemessener Uhrlauf des Spiels und dein tatsächliches Tempo) – auch in Städten und bei geänderter Zeitskala.

## 1.5.0 – 2026-10-29 – Freiheit, Divisionen und Community

- Fahr, was du willst: Jede normale Ingame-Fracht (Frachtmarkt, Schnellauftrag, Firmenauflieger, externe Aufträge) wird automatisch erfasst – ohne SpedHub-Auftrag. Freie Fahrten ohne Fracht kannst du im Launcher einschalten.
- Eigene Firmenaufträge mit Titel, Priorität, Anhängertyp, Division und Anweisungen. Vergabe direkt, an eine Division, für alle Fahrer, als interne Ausschreibung oder an mehrere Fahrer. Auftragsvorlagen für wiederkehrende Touren.
- Frachtbörse mit Tourenlänge (kurz, mittel, lang ohne Obergrenze), vielen Filtern, Meilen für ATS und Hinweisen auf Karten-Erweiterungen.
- Divisionen: 20 Fachbereiche von Kühltransport bis Schwertransport, freischaltbar mit virtueller Firmenwährung, Mitglieder, Leitung, Statistiken und Ranglisten.
- Jede Division bekommt automatisch Arbeit: laufend neue Divisionsaufträge aus echten Ingame-Frachten (Startfirma, Ziel und Fracht gibt es so im Spiel) und jede Woche neue Divisionsaufgaben – direkt ab dem Kauf, ohne dass jemand etwas anlegen muss. Freiwillig, mit fairer Skalierung und Prämie.
- Server-Hosting: Der Dedicated Server wird bei Bedarf automatisch auf dem Root-Server installiert (mit Wiederholung, falls sich SteamCMD gerade selbst aktualisiert), der Fortschritt ist live sichtbar, und fehlende server_packages werden klar benannt.
- Live-Zentrale: alle Fahrer mit Status, Fracht, Route, Ankunft, Auftragsart, Division und Multiplayer-Umgebung.
- Ranglisten in der Spedition und in der Community (Fahrer, Speditionen mit Gesamt- und Effizienzwertung), Saisons mit Archiv und Podest-Auszeichnungen.
- Öffentliche Speditionsprofile mit Logo, Titelbild, Links, Divisionen und Auszeichnungen – plus Speditionsverzeichnis mit Filtern.
- Discord: jedes Ereignis (neue Tour, Tour beendet, Bewerbung, neue Frachtangebote, Aufträge, Divisionen, Ranglisten …) kann einen eigenen Webhook bekommen.
- Overlay Studio im Launcher: acht Designs, Editor mit Farben, Schrift, Widgets per Ziehen, Live-Vorschau, Tastenkürzel und Streamer-Ansicht für OBS.
- Neues SpedHub-Logo und dieses Fenster mit allen Neuerungen nach jedem Update.
- AFK-Manager für TruckersMP (Launcher → Einstellungen): eigener Text in einstellbaren Abständen in den Chat – nur wenn das Spiel vorne ist, der Lkw steht und du nichts drückst. Nutzung auf eigene Verantwortung.
- Launcher: neue Bereiche Telemetrie (welche Werte dein Spiel liefert), Meine Aufträge mit offenen Aufträgen der Spedition, Divisionen und Ranglisten – plus Multiplayer-Umgebung in den Einstellungen.
- Mehr Sicherheit: Die Website läuft auf dem Server ohne Administratorrechte, Sicherungen sind verschlüsselt und werden nach dem Erstellen geprüft (täglich, wöchentlich, monatlich und vor jedem Update).
- Geschlossener Test: Neue Konten gibt es vorerst mit Einladungscode. Ankündigungen und Wartungshinweise erscheinen oben auf der Website.
- Für Betreiber: Root Control Center – eigene Serververwaltung mit Zwei-Faktor-Anmeldung, Live-Auslastung, Sicherungen, Updates, Alarmen und Wartungsmodus.

## 1.4.0 – 2026-10-28 – Unternehmenszentrale und Hosting

- Unternehmenszentrale mit Hinweisen, Berichten und Prognosen mit Rechenweg.
- Internationale Transporte zwischen ETS2 und ATS mit virtueller Seefracht und Wechselkurs.
- Fahrerassistent (Overlay) mit Modi, Designs und Hinweisen.
- Kostenloses Server-Hosting: 5 Plätze für ETS2-/ATS-Dedicated-Server.

## 1.3.0 – 2026-10-27 – Lebendige Wirtschaft

- Wirtschaft aus echten Spielfirmen mit Lagern, Lieferketten und Wirtschaftsaufträgen.
- Großaufträge, Wirtschaftsereignisse und Smart Dispatch mit Folgeaufträgen.
- Mein Dienst mit Fahrzeugkontrolle und Schichtbericht; Unternehmensentwicklung mit Reputation und Investitionen.
