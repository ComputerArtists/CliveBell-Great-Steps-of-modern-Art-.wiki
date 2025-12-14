### README – Surrealismus: Persistence of Collage

#### Konzept & Inspiration
Dieses Skript ist eine digitale Hommage an den **Surrealismus**, insbesondere an Salvador Dalís Technik der verzerrten Realität und der traumhaften Überlagerung von Bildern (z. B. „Die Beständigkeit der Erinnerung“ mit schmelzenden Uhren).

Die zentrale Idee:  
Die alltägliche Fotografie (ein „normales“ Bild) wird durch eine sinusbasierte Verzerrung in eine fließende, schmelzende Form verwandelt – als würde die Realität selbst zerfließen. Durch additive Überlagerung mehrerer solcher verzerrter Bilder entsteht eine surreale Kollage, die an die Technik des „Exquisite Corpse“ (Leichenexquisit) der Surrealisten erinnert: ein kollektives, unvorhersehbares Traumgebilde.

#### Funktionen & Bedienung
- **O** → Dateidialog öffnen → Bild auswählen → es wird automatisch surreal verzerrt und **additiv** zur bestehenden Kollage hinzugefügt  
- Mehrere Bilder nacheinander laden → chaotische, traumhafte Überlagerung  
- **S** → Aktuelle Kollage speichern (mit Timestamp)  
- **N** → Alles zurücksetzen (weißer Canvas)  

#### Technische Umsetzung
- Pixelbasierte Verzerrung: Jeder Pixel wird durch Sinus- und Kosinus-Funktionen in X- und Y-Richtung verschoben  
- „Schmelz“-Effekt durch vertikale Abwärtsverzerrung (stärker nach unten)  
- Zeitbasierte Animation (frameCount) → die Verzerrung pulsiert leicht, als würde sie atmen  
- Zufällige Skalierung, Position und Intensität pro Schicht → jede Hinzufügung ist einzigartig  
- Leichte Transparenz beim Überlagern → sanfte, traumhafte Mischung der Ebenen

#### Künstlerischer Effekt
Aus der Nähe: chaotische, fließende Verzerrung  
Aus der Distanz oder bei mehreren Schichten: ein neues, unwirkliches Bild entsteht – wie ein kollektiver Traum, den niemand allein geträumt hat.

#### Tipp für beste Ergebnisse
- Verwende kontrastreiche Fotos (Porträts, Landschaften, Alltagsobjekte)  
- Lade 4–8 Bilder nacheinander → der surreale Effekt entfaltet sich erst richtig in der Überlagerung  
- Experimentiere mit ähnlichen Motiven (z. B. mehrere Porträts derselben Person) für unheimliche Doppelungen

> „Alles, was ich sehe, könnte ein Traum sein.“ – Salvador Dalí  
> Dieses Skript lässt genau das geschehen – mit jedem neuen Bild ein Stück tiefer ins Unbewusste.

Viel Spaß beim Schmelzen der Realität! 🕒💧

Salvador Dalí:

[SALVADOR DALÍ UND HANS ARP DIE GEBURT DER ERINNERUNG](https://arpmuseum.org/media/2020_03_saalzettel_dali_de_final.pdf)

[Salvador Dali : paintings, drawings, prints - MoMA](https://assets.moma.org/documents/moma_catalogue_2085_300061969.pdf)

[Salvador Dalí and science, beyond mere curiosity](https://www.salvador-dali.org/wp-content/uploads/2025/07/salvador-dali-and-science_1409308040.pdf)

Surrealismus:

[Surreale Zeiten - Museum Barberini](https://www.museum-barberini.de/files/Surrealismus_KunstGeschichten.pdf)

[André Breton : Manifest des Surrealismus (1924) - SCHLINGENSIEF](https://www.schlingensief.com/downloads/manifest.pdf)

[Der Surrealismus im letzten Jahrhundert – Kunst, Politik und Erotik ...](https://www.rosalux.de/fileadmin/rls_uploads/pdfs/147_behrens.pdf)

Exquisite Corpse:

[Exquisite Corpse - Poppy Z. Brite - Google Books](https://books.google.com.sl/books?id=sNjSPfnFNbUC&printsec=frontcover)

[Exquisite corpse : writing on buildings](https://architecture-history.org/books/Exquisite%20Corpse-%20Writings%20on%20Buildings.pdf)

[Die exquisite Leiche - ein Schreibspiel - Deutschunddeutlich.de](https://www.deutschunddeutlich.de/contentLD/GD/GDiv17lExquisit.pdf)

Leichenexquisit:

[Cadavre Exquis - Wikipedia](https://de.wikipedia.org/wiki/Cadavre_Exquis)

[Exquisite-Corpse](https://www.moma.org/collection/terms/exquisite-corpse)

Fotorealismus:

[Fotorealismus | Oliver Lanz](http://www.oliverlanz.com/wordpress/wp-content/uploads/2011/09/Fotorealismus.pdf)

[Kapitel 5 Fotorealismus aus dem Computer Die Computergrafik ...](https://graphics.uni-konstanz.de/bildmanipulation/download/lesebeispiel_kap5.pdf)

[Der Einfluss der Fotografie auf die bildende Kunst - Uni-erfurt.de](https://www2.uni-erfurt.de/wollhaupt/sharedPdfs/Wechselbeziehungen.pdf)