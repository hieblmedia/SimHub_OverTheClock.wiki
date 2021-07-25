Schritte zur Fehleranalyse:
SimHub muss in der Regel nicht neu installiert werden. Daher müsst ihr dies gar nicht erst versuchen.

1.)  
Overlay im Browser öffnen:  
Die Dev-Konsole öffnen (mit F12).  
Seite neu Laden und bei Konsole die Zeilen in Rot aufklappen und einen Screenshot machen (https://prnt.sc/11ornce)

2.)  
In SimHub:
Auf System Logs gehen (ganz unten im Menü). Dort oben Rechts auf "Open logs folder" klicken und die letzten releventen Logfiles schicken (https://prnt.sc/11os1lo)

3.)  
[Nur auf Nachfrage] - Falls der Fehler durch spezifische Einstellungen entstanden ist:  
Hier bitte die Settings-Datei mit schicken  
-- Diese befindet sich in `[SimHubInstallOrdner]\SimHub\PluginsData\OverTheClockPlugin\OverTheClockPluginSettings.json`  
Da würde mir generell sehr stark helfen wenn ihr selbst verfolgen könnt was für eine Einstellung oder eine Kombination von mehreren den Fehler verursacht hat.

4.)  
[Nur auf Nachfrage] - SimHub Replay mit schicken:  
Ggf ist es nötig das ich die übertragenen Daten einsehen muss. Dazu müsst ihr ein kurzes Replay in SimHub erstellen.
Dazu einfach rechts oben auf "Record" klicken bis und danach wieder auf Live. (Include Monitor Screenshots brauche ich nicht - https://prnt.sc/11oswgr).
Das Replay befindet sich dann in `[SimHubInstallOrdner]\SimHub\Replays\IRacing\[timestamp].telemetry.json`.  
Die Datei dann einfach in Fahrer Ablage im Google Drive oder so hochladen da diese je nach dauer recht groß werden kann.

5.)  
[Erst nachdem alle Daten gesammelt wurden] - Einstellungen zurücksetzen  
5.1: Ihr könnt die Einstellungen jedes Profils einzeln zurücksetzen. (Siehe: https://prnt.sc/11otqmh).  
5.2: Falls 5.1 auch nicht hilft kann auch die `[SimHubInstallOrdner]\SimHub\PluginsData\OverTheClockPlugin\OverTheClockPluginSettings.json` gelöscht werden. (dann SimHub neu starten)  
5.3: Falls mein Plugin andere Sachen blockiert. Einfach temporär mein Plugin deaktivieren (https://prnt.sc/11ou9fa)  
5.4: Wenn alles nicht hilft mit mir in Verbindung setzen um gemeinsam zu schauen.  
