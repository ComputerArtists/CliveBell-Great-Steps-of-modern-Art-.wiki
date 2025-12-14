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