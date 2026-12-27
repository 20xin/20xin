# <img src="images/brain.svg" width="34" height="34" alt=""> 20xinaudio

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · **Deutsch** · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Português (Brasil)](README.pt-BR.md) · [Italiano](README.it.md) · [Русский](README.ru.md)

**HIFI-Upsampling, 4-fache Glättung und 28 klassische Röhrenverstärker. Beim Hören direkt zwischen A und B wechseln.**

Windows 10 / 11 x64 · [Windows-Setup](https://github.com/20xin/20xin/releases/download/v1.2.3/20xinaudio_setup_Windows_1.2.3.exe) · [Portable ZIP](https://github.com/20xin/20xin/releases/download/v1.2.3/20xinaudio_1.2.3_Windows_x64.zip) · [Versionen](https://github.com/20xin/20xin/releases/latest) · [Website](https://www.20xin.com/de/)

[Intel macOS 13.4+ · Mac-Testversion ohne Apple-Notarisierung](https://github.com/20xin/20xin/releases/download/v1.2.3/20xinaudio_1.2.3_macOS_x86_64.zip) · [HIFI](https://www.20xin.com/de/#hifi) · [SHA-256](https://github.com/20xin/20xin/releases/download/v1.2.3/SHA256SUMS.txt)

Die App ist ad hoc signiert. Apple hat sie nicht notarisiert. macOS kann den ersten Start blockieren. SHA-256 mit der Website vergleichen. Bei einer Sperre die Meldung aufbewahren und abbrechen. Den Systemschutz eingeschaltet lassen.

## 1.2.3 · Eine vertraute Passage, zwei Klänge

### HIFI-Upsampling · SoXR

Im Routing HIFI wählen und einen lokalen Titel mit 1,0× abspielen. Filter, Obertöne und Pegelausgleich zuerst ausschalten. Bei gleicher Lautstärke vergleichen. Stimmen Quell- und Ausgaberate überein, entfällt die Abtastratenwandlung. Windows bietet gemeinsame und exklusive Ausgabe. Der Mac nutzt Core Audio im gemeinsamen Modus. Je nach Gerät ist Upsampling bis 384 kHz möglich. Fehlende Details der Aufnahme lassen sich so nicht wiederherstellen.

Automatische Gerätewahl für Formatpaare bis 384 kHz. Bei Originaltempo und gleicher Rate entfällt die Wandlung. Präzises Upsampling mit SoXR. Wählt eine hohe Rate mit möglichst 24 Bit oder mehr und aktiviert die Glättung. Abhörpegel, Stummschaltung und Standardgerät bleiben erhalten.

![HIFI-Upsampling](images/hifi-de.webp)

### Abtastglättung   4×

Drei Zwischenwerte pro Abtastintervall ergeben intern die vierfache Dichte. Nach der Bandbegrenzung erfolgt die Ausgabe mit der gewählten Rate.

![Abtastglättung](images/interpolate-de.webp)

### Röhrensimulation · Klassische Verstärker

79 Röhren stehen für Vorstufe, Treiber, Endstufe und Gleichrichter bereit. Jede Stufe lässt sich einzeln überbrücken. Für den Originalklang alle Röhren deaktivieren.

NHA-300B　·　JJ 6SN7 → JJ 6SL7 → Western Electric 300B

28 Verstärker mit eigenem Frequenzgang. Der Klangakzent ist standardmäßig aktiv, beim Hören umschaltbar und pro Ausgabegerät gespeichert. Drive 100 % und True-Peak-Schutz bleiben erhalten. Der Klangakzent betont Unterschiede. Messwerte, technische Daten und Schätzungen dienen zur Annäherung an die Geräte.

![Klassische Verstärker](images/ampmodels-de.webp)

[Röhrensimulation](images/tube-de.webp) · [Dein Klang für jedes Gerät](images/hifi-de.webp)

### A/B-Vergleich

A und B speichern auch in HIFI Ein- und Ausgänge, Mikrofone, Pegel und Klang. Kopieren überträgt die aktive Gruppe. Nach Geräte- oder Formatwechsel geht es an derselben Stelle weiter. Stummschaltung bleibt global.

A einrichten und nach B kopieren. Bei gleichem Pegel nur Filter oder Verstärker wechseln. Ein Geräte- oder Formatwechsel unterbricht kurz und setzt an gleicher Stelle fort.

![A/B](images/ab123-de.webp)

### macOS · Intel · Mac-Testversion ohne Apple-Notarisierung

[Intel macOS 13.4+ · Mac-Testversion ohne Apple-Notarisierung](https://github.com/20xin/20xin/releases/download/v1.2.3/20xinaudio_1.2.3_macOS_x86_64.zip)

Die App ist ad hoc signiert. Apple hat sie nicht notarisiert. macOS kann den ersten Start blockieren. SHA-256 mit der Website vergleichen. Bei einer Sperre die Meldung aufbewahren und abbrechen. Den Systemschutz eingeschaltet lassen.

ZIP entpacken und 20xinaudio.app vollständig in „Programme“ ziehen. Lautstärke senken, einen lokalen Titel hinzufügen, unter Routing den Ausgang und die linken und rechten Kanäle wählen und die Wiedergabe starten.

Gesang und Sprachsteuerung benötigen Mikrofonzugriff. Die App nutzt die gemeinsame Core Audio-Ausgabe. Für Streams den App-Ton erfassen oder ein vorhandenes Loopback-Gerät nutzen. Der Windows-Treiber für das virtuelle Kabel wird auf dem Mac nicht installiert. Einstellungen bleiben auf diesem Mac. Updates für deinen Chip gibt es auf unserer Website.

![macOS · Core Audio](images/mac123-de.webp)

### Gesang · Gesang folgen

Jedes Mikrofon kann der Aufnahme folgen oder die nächste Note der Tonleiter ansteuern. Klang und Effekte sind für beide Mikros getrennt regelbar. Beim Folgen ist die Stärke gesperrt, danach gilt der manuelle Wert. Natürliche Korrekturen gleiten, Hard Tune springt direkt zur Note. Mehr öffnet den gewählten Mikrofonkanal. Jedes Mikrofon kann dem Gesang folgen oder Effekte umgehen. Direkter Zugriff auf Gesang, Hall und Echo.

### Windows · Mit dem 20xin-Kabel streamen

Windows-Installation und Updates enthalten einen von Microsoft signierten Audiotreiber. In der Stream-Ausgabe 20xin output verbinden und in der Streaming-App 20xin input als Mikrofon wählen. Standardgerät beibehalten und den Rückkanal vom Musikeingang trennen. Vor dem Gerätewechsel die Wiedergabe stoppen. Kopfhörer verwenden, doppeltes Monitoring ausschalten und auf Rückkopplung prüfen.

Wenn Windows um Erlaubnis bittet, den Treiberhinweis prüfen. Eine portable Version steht ebenfalls bereit.

<details>
<summary><strong>1.2.3 · HIFI / Fehlerkorrekturen / Player und Routing</strong></summary>

### HIFI

- **A/B-Vergleich**　A und B speichern auch in HIFI Ein- und Ausgänge, Mikrofone, Pegel und Klang. Kopieren überträgt die aktive Gruppe. Nach Geräte- oder Formatwechsel geht es an derselben Stelle weiter. Stummschaltung bleibt global.
- **HIFI-Modus**　HIFI im Routing umgeht Mix, Trennung und Mikrofone. Verstärker zuerst leiser stellen und bei 1,0× mit gleichem Pegel vergleichen.
- **HIFI · Rate und Bittiefe**　Automatische Gerätewahl für Formatpaare bis 384 kHz. Bei Originaltempo und gleicher Rate entfällt die Wandlung. Präzises Upsampling mit SoXR.
- **Automatisch optimieren**　Wählt eine hohe Rate mit möglichst 24 Bit oder mehr und aktiviert die Glättung. Abhörpegel, Stummschaltung und Standardgerät bleiben erhalten.
- **HIFI · 4×-Glättung**　Drei Zwischenwerte je Intervall ergeben vierfache Dichte. Nach der Bandbegrenzung erfolgt die Ausgabe mit der gewählten Rate.
- **Ausgabeformat**　4× gilt intern. Bei 48 kHz Ausgabe kann mit 192 kHz rekonstruiert werden. Die Bittiefe bestimmt die Quantisierung. Verlorene Details bleiben verloren.
- **Gerät und Format**　Gemeinsam folgt dem Systemmixer. Exklusiv automatisch bevorzugt die Quellrate. Manuell sind unterstützte Raten und Bittiefen wählbar.

### Filter und Obertöne

- **HIFI · Live-Klang**　Digitalfilter, H2 und H3 lassen sich während der Wiedergabe anpassen. Lokales HIFI mit einer Quelle rechnet im Decoder und blendet Änderungen ohne erneutes Öffnen des Geräts über.
- **Digitalfilter**　Acht Filter mit linearer oder minimaler Phase und 18-Hz-Hochpass. Das Fragezeichen zeigt den Vergleich mit Grenzfrequenz.
- **Filterbezug**　Die Quelle hält die Grenzfrequenz beim Upsampling konstant. Die Ausgabe folgt der Geräterate. Der 18-Hz-Hochpass bleibt fest. Ohne Filter wirken beide Einstellungen nicht.
- **H2 / H3**　Neue H2- und H3-Stufen bei −35, −30 und −25 dBc. Näher an 0 ist stärker. Bezug ist ein voll ausgesteuerter Sinus. Die Wirkung ist pegelabhängig.
- **Obertonmodus**　28 Verstärker mit eigenem Frequenzgang. Der Klangakzent ist standardmäßig aktiv, beim Hören umschaltbar und pro Ausgabegerät gespeichert. Drive 100 % und True-Peak-Schutz bleiben erhalten.
- **Auto-Dither**　Beim Reduzieren auf 16 oder 24 Bit verteilt leises Dreiecksrauschen den Quantisierungsfehler. Stille, genaue Werte und erhöhte Bittiefe bleiben rauschfrei.
- **Aussteuerungsreserve**　Beide Kanäle absenken, damit Spitzen durch Filter und Obertöne Platz haben. Zum Einstieg −1 dB wählen.

### Fehlerkorrekturen

- **Ton aus**　Nach einem Gerätefehler blieb der Player bisher stumm. Nur ein Klick aktiviert die Stummschaltung. F12 und Rückkopplungsschutz stoppen die Wiedergabe, ohne den Schalter zu ändern.
- **Monitorausgang**　Bei Ausfall oder Lesestillstand eines lokalen Titels mit einer Route wird einmal am selben Gerät und derselben Stelle fortgesetzt. Bei Gerätewechsel oder Fehlschlag stoppt der Player.
- **Titel wiederholen**　Wiederholen endet nicht mehr bei geöffneter Klangansicht. HIFI nutzt bei Normaltempo und einer Route denselben Stream. Stopp aktualisiert den Status sofort.
- **Wiedergabepuffer**　Lange Wartezeiten bei 384 kHz und großem Puffer behoben. Im gemeinsamen Modus werden ungeeignete Vorgaben gelöscht. Bei Ablehnung wird das alte Format versucht.
- **Filter und Obertöne**　Pegelreserve passend zu den Obertönen. Rate und Bittiefe zusammen übernehmen und ohne mehrfachen Stopp fortsetzen.
- **Presets**　Alte Formatnamen werden nicht mehr als Zahlen gelesen. A/B und Einstellungen bleiben erhalten. Sprachbefehle unterscheiden Gesamtmix und Einzelspur besser.
- **Feedback**　Fehler zeigen Schritt und Code an. Entwürfe bleiben lokal. Erneutes Senden desselben Texts verwendet dieselbe ID und verhindert Duplikate.

### Stereo und KI-Spuren

- **Stereo**　Geräteprofile, exklusive Formatanpassung, Spitzenschutz und optionale Obertöne. Verbesserte Dynamik bei Stereo, KI-Trennung und Originaltempo.
- **KI-Trennung**　48-kHz-Gleitkommamix, Spitzenschutz und feste Reihenfolge. Getrennte Notenerkennung für Stimmen und Instrumente bündelt Vibrato und erhält Pausen.
- **Mixer**　Hauptgesang, Harmonien und Instrumente werden getrennt analysiert. Solopausen bleiben erhalten. Gitarre nutzt ein System, Tasten können zwei nutzen. Akkordtöne dürfen einzeln ausklingen.
- **Leitinstrument**　Vibrato wird zusammengefasst. Die erste Gesamtpartitur wird pro Stimme verfeinert. Weniger Fehlnoten in schnellen Läufen und echte Solopausen bei Automatik und Hauptinstrument.
- **Clip-Schutz**　Der True-Peak-Schutz schätzt Spitzen zwischen Abtastwerten und senkt bei drohender Übersteuerung beide Kanäle ab. Gilt auch für Exporte.

### Gesang

- **Tonkorrektur**　Jedes Mikrofon kann der Aufnahme folgen oder die nächste Note der Tonleiter ansteuern. Klang und Effekte sind für beide Mikros getrennt regelbar.
- **Gesang folgen**　Beim Folgen ist die Stärke gesperrt, danach gilt der manuelle Wert. Natürliche Korrekturen gleiten, Hard Tune springt direkt zur Note. Mehr öffnet den gewählten Mikrofonkanal.
- **Effekte aus**　Jedes Mikrofon kann dem Gesang folgen oder Effekte umgehen. Direkter Zugriff auf Gesang, Hall und Echo.
- **Stream-Ausgabe**　Installation und Updates enthalten einen von Microsoft signierten Treiber. 20xin output und 20xin input erscheinen nach Aktivierung des Kabels.
- **20xin input**　Übernehmen und Wiedergabe starten. In der Streaming-App 20xin input als Mikrofon wählen. Doppeltes Mithören deaktivieren.
- **Rückkopplungscheck**　Die Stream-Ausgabe ordnet Rückkanäle zu und verhindert Fehlverbindungen. Rückkopplungsprüfung, übersichtlicheres Routing und überarbeitete Farben.

### Player und Routing

- **Ordner hinzufügen**　Beim Hinzufügen oder Ablegen eines Ordners werden alle Unterordner erfasst. Pfade unterscheiden gleichnamige Titel. F5 ergänzt neue Titel und behält die Reihenfolge bei.
- **Routing**　Systemstandard für Musikeingang und Abhörausgang, mehrere Routen und Prüfung auf doppelte Kanäle und Schleifen. Beim ersten Start erklärt die App die Verkabelung.
- **Klangqualität**　Auto-Dither ist standardmäßig aus. Rate und Bittiefe lassen sich gemeinsam übernehmen. Die Wiedergabe wird nach kurzer Pause fortgesetzt. Vergleichsgrafiken gibt es in Monitor und Abhörausgang.
- **Playlist**　Titelsuche, Sprung nach Anfangsbuchstaben, Wellenform, Tempomenü und Neujahrsdesign. Große Updates lassen sich abschnittsweise fortsetzen und prüfen.
- **Sprachbefehl**　Gesangsmodell, bessere Soloerkennung und feste Spurreihenfolge. Live-Tonhöhe sowie Korrekturen für ältere Presets und die Kanalwahl per Sprachbefehl.
- **UI**　Klassisch dunkel · Mond und Tusche · Frühlingsfest · Aprikose · Polarlicht · Obsidian und Gold
- **www.20xin.com**　Diagnose und Statistik überarbeitet. Klangbegriffe werden nur nach Auswahl zum Teilen übertragen. Offizielle Website www.20xin.com.

</details>

## Noten nach Stimmen

Gesang, Harmonien und Instrumente werden getrennt erkannt. Vibrato wird gebündelt, Solopausen bleiben erhalten und das Notensystem richtet sich nach dem Instrument. Schnelle Läufe und überlagerte Stimmen mit der Aufnahme abgleichen.

**24-Band-Dynamik-EQ · 5 unabhängige Verzögerungen · 29 Mixerkanäle · 80 Effekt-Presets**

### Schwierige Takte in Schleife üben

Drücken Sie am Anfang der Passage A und am Ende B. Der Player wiederholt den Abschnitt sofort. Wellenform und Noten zeigen dieselbe Auswahl.

Ziehen Sie über die Noten oder klicken Sie nach „Bereich wählen“ auf den ersten und letzten Schlag. Beide werden mitgespielt.

Player und Notenansicht nutzen dieselben Punkte. Notation, Tempo und Richtung lassen sich unabhängig davon ändern. Beim Ausschalten bleiben beide Punkte erhalten. „Löschen“ oder ein Titelwechsel entfernt die Auswahl.

Die Musik startet zuerst. Ihr PC erkennt Takt, Akkorde und Melodie im Hintergrund. Links wechseln Sie zwischen Ziffern und Noten, rechts wählen Sie Titel aus.

**60%–200%** · Klicken Sie für die Vollansicht auf die Noten. Mausrad oder +/− zum Zoomen, Klick auf einen Schlag zum Springen, Esc zum Zurückkehren.

Mit Ctrl+F nach Titel, Dateiname oder Pinyin-Initialen suchen. Über die Leiste springen, unten 0,3× bis 3,0× wählen oder die Wellenform ziehen.

- Optionales Gesangsmodell in der Vollansicht. Tonhöhe und Korrektur beim Singen, feste Spurreihenfolge, Titelsuche und Sprung per Wellenform.
- Jeder Schlag hat ein Feld. Hält ein Akkord vier Schläge lang, erscheint er viermal. Rot markiert den aktuellen Schlag, die Linie zeigt den Fortschritt. Grün zeigt den nächsten Wechsel. Der Countdown in Sekunden folgt dem Tempo und der Abspielrichtung.
- Der Player schätzt BPM, Taktart, Tonart und Akkorde lokal. Klicken Sie auf die Taktart vor der Tonart, um die Schläge neu zu gruppieren oder den Taktanfang festzulegen. Das gilt für diesen Titel in der laufenden Sitzung. Freies Tempo und dichte Arrangements können die Erkennung erschweren. Pausen und unsichere Stellen bleiben leer.
- **Updates.** Die App sucht bei jedem Start nach Updates und meldet neue Versionen. Sie bestimmen den Installationszeitpunkt. Beim ersten Start nach einem Update erscheinen die Änderungen in der gewählten Sprache. Alle 11 Sprachen sind verfügbar. Unter **Update → Neuerungen** können Sie die Liste erneut öffnen. Die Versionshinweise passen sich der Textlänge an und haben kleinere Absatzabstände.

![Melodie in Ziffernnotation, Akkorde und Wellenform im Player](images/player-de.png)

![Notenansicht](images/score-de.png)

In der Vollansicht Soloaufnahme für ein Instrument oder die Hauptstimme und einzelne Spuren für Ensembles wählen. Das Gesangsmodell ist enthalten. Musik bleibt lokal. Bei dichtem Zusammenspiel, Pausen und schnellen Tonhöhenwechseln sind Fehler möglich. Die Noten beim Üben mit der Aufnahme abgleichen.

## Kopfhörer und Lautsprecher abstimmen

| Klang | Einstellung |
| --- | --- |
| **Zu wenig Bass** | Ein Low-Shelf-Filter gibt dem Bass mehr Gewicht. Mit dem para&shy;metrischen EQ lassen sich Kick und Bass aus&shy;balancieren. |
| **Dröhnen und langer Nachklang** | Resonanzen gezielt absenken. Dynamischer EQ oder Tiefband&shy;kompressor fangen laute Spitzen ab. |
| **Stimme klingt dumpf** | Über&shy;lagerungen in den unteren Mitten reduzieren und Präsenz anpassen. Nach der Trennung lässt sich der Leadgesang einzeln regeln. |
| **S-Laute oder Becken zu scharf** | De-Esser für Gesang, dynamischer EQ für Höhen. Schwelle und maximale Absenkung schonen leise Details. |
| **Schwache Mitte im Kopfhörer** | Mit Crossfeed, Stereo&shy;breite und Abbildungs&shy;größe die Mitte stabi&shy;lisieren. |
| **Mitte versetzt** | Linken und rechten Kanal auf den Hörplatz abstimmen. Laufzeiten für Tiefen, Mitten und Höhen getrennt regeln und tiefe Frequenzen zentrieren. |

Speichern Sie eine Szene pro Gerät. Kopieren Sie A nach B und vergleichen Sie dieselbe Passage bei ähnlicher Lautheit. Die Bearbeitung wirkt auf das Wiedergabesignal. Das Ergebnis hängt von Treibern, Sitz, Aufstellung und Raumakustik ab.

## Mixing und Mastering

**29 unabhängige Signalwege** für 24 Musikkanäle, 2 Mikrofone, Begleitung, Gesang und Master. Die KI schätzt bis zu 24 Einzelspuren aus einer Stereomischung. Spuren solo abhören, Übersprechen prüfen, Rollen zuweisen und fertige Kanäle für den Automix sperren.

Tonhöhe, Abweichung und Korrektur beim Singen sehen. Feste Spurreihenfolge. Instrument, Kanalnummer oder gesamtes Klangbild anpassen. Aus dem Prüfprotokoll werden nur angewandte Werte geladen.

HTDemucs trennt Gesang, Schlagzeug, Bass, Gitarre, Klavier und Sonstiges. YAMNet und Klangmerkmale helfen bei der weiteren Trennung. Maximal 24 Kanäle stehen bereit. Unklare Klänge bleiben in Sonstige.

![Mixer](images/mixer-de.png) · [KI-Trennung](images/route-de.png)

| Bereich | Funktionen und Werte |
| --- | --- |
| **Mischpult** | 321 Einstellungen × 29 Wege + 16 globale Regler = **9.325 Werte pro Szene**. Fader −48 bis +12 dB, Eingangs&shy;pegel ±18 dB. |
| **Dynamik-EQ** | **24 Bänder pro Signalweg**. 24 Hz–20 kHz, Q 0,2–14, Gain ±15 dB in 0,1-dB-Schritten, Dynamik&shy;bereich ±12 dB. |
| **EQ-Routing** | Stereo, Mitte, Seite, links oder rechts. 8 Detektor&shy;quellen. Attack 0,2–160 ms, Release 10–1.800 ms. |
| **Kompressor** | Verhältnis 1:1–20:1, Attack 0,1–250 ms, Release 8–2.400 ms. Sidechain, Parallel&shy;kompression, Gate und Transienten&shy;bearbeitung. |
| **Multiband** | 3 getrennte Kompres&shy;soren. Trenn&shy;frequenzen 45–650 Hz und 900 Hz–14,5 kHz. Je Band bis 12:1. |
| **De-Esser** | 2,5–14 kHz, bis 18 dB Absenkung. Detektorband solo abhören. |
| **Stereobild** | Breite 0–200 %, Crossfeed 0–80 %, Monobass 0–450 Hz, Rotation ±45°. |
| **Laufzeit** | 5 Regler für Tiefen, Mitten, Höhen, links und rechts. Jeweils **0–40 ms in 0,05-ms-Schritten**. |
| **Hall und Echo** | Vor&shy;verzögerung 0–160 ms, RT60-Einstellung 0,15–9 s, Echo 10–1.500 ms. |
| **Zwei Mikrofone** | 16 Stimmklänge. Separate Tonhöhen&shy;korrektur 0–100 %, Transposition ±5 Halbtöne, Feinstimmung ±50 Cent. Frequenz&shy;selektives Ducking der Begleitung. |
| **Limiter** | Obergrenze −18 bis 0 dB, Release 10–1.000 ms. |
| **Automix** | 26 Mischstile und 80 Effekt-Presets. Ein Stilwechsel ersetzt den bisherigen Automix und behält manuelle Einstellungen bei. |
| **Ein- und Ausgabe** | Bis zu vier Eingangs- und vier Ausgangspaare oder Standardgeräte wählen. Für Streams die Wiedergabeseite des virtuellen Kabels hinzufügen und die Aufnahmeseite als Mikrofon wählen. Doppelte Kanäle und Schleifen werden geprüft. WASAPI · 32–384 kHz |
| **Export** | 24-Bit-PCM-WAV, 32-Bit-Float-WAV, 24-Bit-FLAC, ALAC, MP3 320 kbps, AAC 256 kbps oder Opus 192 kbps. Das Original bleibt erhalten. |

[Mixer](images/mixer-de.png) · [Dynamischer EQ](images/dynamic-eq.png) · [Änderungsplan](images/plan.png) · [Mikrofone](images/vocals-de.png)

## Lokale Sprach- und Textsteuerung

Wählen Sie ein Befehlsmikrofon oder geben Sie Text ein. Der Plan zeigt Ziel, alten und neuen Wert sowie den Grund. Änderungen lassen sich rückgängig machen und per A/B vergleichen.

`mehr Bass` · `Bühne verbreitern` · `Stimme nach vorne`

11 Sprachen für die Oberfläche, 10 für die Spracherkennung. Beide chinesischen Schriftvarianten nutzen Mandarin. Die mitgelieferten Modelle laufen lokal. [Sprachbeispiele](VOICE.md)

<details>
<summary><strong>Installation und Datenschutz</strong></summary>

Windows 10 / 11 x64, .NET Framework 4.8 und Microsoft Visual C++ x64. Das Setup übernimmt die Windows-Anzeigesprache, andernfalls Englisch.

Ab Windows-Version 1.1.18 direkt in der App aktualisieren oder das Update-ZIP außerhalb des Installationsordners entpacken. App schließen, updata/update.exe starten und die installierte 20xinaudio.exe wählen. Für ältere Versionen den vollständigen Installer nutzen.

20xinaudio_setup_Windows_1.2.3.exe · [Update-ZIP · 1.1.18 → 1.2.3](https://github.com/20xin/20xin/releases/download/v1.2.3/20xinaudio_1.2.3_update.zip) · [Quellcode und Bauanleitung](https://github.com/20xin/20xin/releases/download/v1.2.3/FFmpeg-source-and-build.zip)

Das Setup hat keine Windows-Authenticode-Signatur. Vergleichen Sie den SHA-256-Wert mit [SHA256SUMS.txt](https://github.com/20xin/20xin/releases/download/v1.2.3/SHA256SUMS.txt). Updates und Banner erfordern eine Internetverbindung. Nutzungsstatistiken und Fehlerberichte sind freiwillig.

Nutzungs- und Fehlerberichte sind freiwillig. Anzeigenzählung unter Diagnose abschaltbar. IP-Zählung nur mit eigener Zustimmung. Bestätigte Begriffe bleiben 90 Tage ohne Tonaufnahmen gespeichert.

</details>

[Laufzeit](https://learn.microsoft.com/de-de/cpp/windows/latest-supported-vc-redist) · [Datenschutz](PRIVACY.md) · [Lizenzen](LICENSES.md) · [Fehler melden](https://github.com/20xin/20xin/issues) · [Unterstützen](https://www.20xin.com/de/support/)
