Welcome to the vdr-plugin-skinelchihd wiki!
skinElchi HD Plugin

# Beschreibung
Das Elchi HD Skin ist die Weiterentwicklung des skinElchi-Plguins um dem VDR ein frischeres Design zu geben und die Möglichkeiten neuerer VDR-Versionen auszunutzen. U.a. unterstützt der Skin jetzt TrueColor und SVG-Kanal-Logos und ist Multithreading-fähig für Hintergrundtasks wie Scrolling oder Einlesen der EPG-Bilder.

Highlights sind neben dem 3D-Look das sanfte Scrollen von überlangen Textzeilen, sowie die automatisch wechselnden EPG-Bilder in der Programmvorschau und in den Aufnahme-Infos.

# Installation und Aufruf
Die Installation erfolgt wie bei jedem VDR-Plugin üblich:

- cd <VDR>/PLUGINS/src
- tar xf vdr-skinelchihd-<version>.tar.bz2
- ln -s skinelchihd-<version> skinelchihd
- cd ../..
- make plugins
Anschließend noch die Datei 50-skinelchihd.conf ind das args-Directory des VDR kopieren (normal /etc/vdr/conf.d)
und die Parameter darin nach Bedarf anpassen.

Zusätzlich müssen noch die Dateien im themes Unterverzeichnis in das VDr theme Verzeichnis (<configdir>/themes) kopiert werden
 

# Kommandozeilen-Parameter
SkinElchi bietet die Möglichkeit, Kanallogos und Bilder zu EPG-Infomationen anzuzeigen. Der Pfad zu den Logos und Bildern wird SkinElchi über Kommandozeilen-Parametern mitgeteilt:
 
>-l <LogoPath>,  --logopath=<LogoPath>
>	Pfad zu SVG-Kanallogos 	Default ist <ResourceDir>/plugins/skinelchihd/logos
>-e <ImageDir>, --epgimages=<ImageDir>
>	Pfad zu EPG-Bildern
>	Default ist <CacheDir>/plugins/skinelchihd/epgimages

# Screenshots
Einige Screenshot mit dem Theme "Moose":
img:
![alt text](/path/to/img.jpg "Title")

link: 
This is an [example link](http://example.com/).

[![Channel Display](/FireFlyVDR/vdr-plugin-skinelchihd/wiki//images/xs_channel.jpg "Channel Display")](/FireFlyVDR/vdr-plugin-skinelchihd/wiki//images/channel.jpg)
[![Replay Display](/FireFlyVDR/vdr-plugin-skinelchihd/wiki//images/xs_replay.jpg "Replay Display")](/FireFlyVDR/vdr-plugin-skinelchihd/wiki//images/replay.jpg)
[![Event Display](/FireFlyVDR/vdr-plugin-skinelchihd/wiki//images/xs_event.jpg "Event Display")](/FireFlyVDR/vdr-plugin-skinelchihd/wiki//images/event.jpg)
[![Recording Display](/FireFlyVDR/vdr-plugin-skinelchihd/wiki//images/xs_recording.jpg "Recording Display")](/FireFlyVDR/vdr-plugin-skinelchihd/wiki//images/recording.jpg)
