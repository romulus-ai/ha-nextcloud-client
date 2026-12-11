# Nextcloud Sync

## Voraussetzungen

- Home Assistant OS oder eine Supervised-Installation
- Eine erreichbare Nextcloud-Instanz
- Ein eigenes Nextcloud-App-Passwort
- Optional: Mosquitto Broker und die MQTT-Integration fuer Sensoren

## Konfiguration

Nach dem Speichern einer geaenderten Konfiguration muss die App neu gestartet
werden.

```yaml
nextcloud:
  url: https://cloud.example.com
  username: homeassistant
  password: APP_PASSWORT
sync_interval: 300
timeout: 3600
max_retries: 2
max_parallel_jobs: 2
mqtt_enabled: true
mqtt_discovery_prefix: homeassistant
debug: false
syncs:
  - id: backups
    name: Home Assistant Backups
    enabled: true
    local: /backup
    remote: /HomeAssistant/Backups
    interval: 300
    upload_limit: 0
    download_limit: 0
    exclude:
      - "*.tmp"
```

## Globale Optionen

`nextcloud.url` ist die HTTPS-Basis-URL der Nextcloud-Instanz. Ein Pfad wie
`/remote.php/dav` darf nicht angehaengt werden. Unverschluesseltes HTTP wird
nicht akzeptiert.

`nextcloud.username` ist der Nextcloud-Benutzername.

`nextcloud.password` sollte ein eigens fuer diese App erzeugtes App-Passwort
sein.

`sync_interval` ist das Standardintervall in Sekunden. Jeder Job besitzt
zusaetzlich ein eigenes Intervall.

`timeout` beendet einen einzelnen `nextcloudcmd`-Lauf nach der angegebenen
Anzahl Sekunden. Erlaubt sind 60 bis 86400 Sekunden.

`max_retries` gibt die Anzahl weiterer Versuche nach einem fehlgeschlagenen
Lauf an. Zwischen Versuchen wird exponentiell gewartet.

`max_parallel_jobs` begrenzt die Anzahl gleichzeitig laufender
`nextcloudcmd`-Prozesse auf einen Wert zwischen 1 und 4.

`mqtt_enabled` aktiviert MQTT Discovery. Ein fehlender MQTT-Dienst verhindert
die Synchronisation nicht, die Sensoren bleiben dann jedoch aus.

`mqtt_discovery_prefix` muss dem Discovery-Praefix der MQTT-Integration
entsprechen. Der Standard ist `homeassistant`.

`debug` startet `nextcloudcmd` mit `--logdebug` und schreibt dessen komplette
Ausgabe zeilenweise ins App-Protokoll. Das App-Passwort wird dabei durch `***`
ersetzt, `nextcloudcmd` selbst protokolliert keine Authorization-Header. Die
Ausgabe ist sehr umfangreich; die Option sollte nur zur Fehlersuche aktiviert
und danach wieder ausgeschaltet werden. Standard ist `false`.

## Job-Optionen

`id` ist eine dauerhafte, eindeutige ID. Erlaubt sind Kleinbuchstaben, Zahlen,
Unterstrich und Bindestrich. Die ID sollte spaeter nicht geaendert werden, da
sie fuer Statusdateien und Entity-IDs verwendet wird.

`name` ist der Anzeigename in Protokollen und Home Assistant.

`enabled` schaltet den Job ein oder aus.

`local` ist ein absoluter Pfad unter `/backup`, `/share` oder `/media`.
Ueberlappende Pfade mehrerer Jobs werden abgelehnt. Fehlt der Ordner, legt die
App vor dem Abgleich nur die letzte Pfadebene an. Ist schon der uebergeordnete
Ordner nicht vorhanden, wird der Job mit einem Fehler uebersprungen und beim
naechsten Intervall erneut versucht; die uebrigen Jobs laufen weiter.

Externe Datentraeger lassen sich unter **Einstellungen > System > Speicher >
Speicher hinzufuegen > Local disk** mit der Verwendung *Media* oder *Share*
einbinden und erscheinen dann unter `/media/<Name>` bzw. `/share/<Name>`. Als
`local` sollte ein Unterordner auf dem Datentraeger verwendet werden, zum
Beispiel `/media/nc_usb/nextcloud`. So wird bei getrenntem Datentraeger nichts
auf dem internen Speicher angelegt.

`require_mount` ist optional und standardmaessig `false`. Mit `true` prueft die
App vor jedem Lauf, ob zwischen `/media`, `/share` bzw. `/backup` und `local`
ein eingehaengter Datentraeger oder eine Netzwerkfreigabe liegt, etwa
`/media/nc_usb`. Ist das nicht der Fall, wird der Job ohne Abgleich und ohne
Anlegen von Ordnern mit dem Fehler `storage is not mounted` uebersprungen und
im naechsten Intervall erneut geprueft. Fuer Jobs auf externen Datentraegern
sollte die Option aktiviert werden; fuer Ordner auf dem internen Speicher, etwa
`/backup`, darf sie nicht gesetzt werden.

`remote` ist ein Ordner innerhalb von Nextcloud. Der Nextcloud-Wurzelordner
kann aus Sicherheitsgruenden nicht als Ziel verwendet werden. Der Ordner muss
vor dem ersten Abgleich in Nextcloud angelegt werden.

`interval` ist das Intervall dieses Jobs in Sekunden und muss mindestens 60
Sekunden betragen.

`upload_limit` und `download_limit` begrenzen die Uebertragungsrate in KB/s.
Beide Felder sind optional, leer oder `0` bedeutet unbegrenzt.

`exclude` ist eine Liste von Ausschlussmustern im Format des Nextcloud Desktop
Clients. Das Feld ist optional, leer oder `[]` deaktiviert benutzerdefinierte
Ausschluesse.

## Sensoren

Wenn MQTT verfuegbar ist, wird jeder Job als eigenes Geraet angelegt:

- **Status**: `OK`, `warning` oder `Problem`
- **Problem**: aktiv, wenn ein echter Syncfehler vorliegt
- **Last successful sync**: Zeitpunkt des letzten erfolgreichen Laufs
- **Consecutive failures**: Anzahl direkt aufeinanderfolgender Fehler
- **Acknowledge issue**: quittiert die aktuelle Warnung oder den aktuellen Fehler
- **Reset sync database check**: erlaubt nach einer fehlenden Sync-Datenbank
  bewusst einen neuen Erstabgleich (siehe Synchronisationsverhalten)

Der Statussensor enthaelt zusaetzlich unter anderem Laufzeit, Exitcode,
naechsten Lauf und eine gekuerzte Fehlermeldung als Attribute.

Status und Problem-Sensor zeigen immer das Ergebnis des letzten
abgeschlossenen Laufs. Waehrend ein Sync laeuft, bleibt ein bestehender Fehler
also sichtbar; das Attribut `running` ist dann `true`. Ein ungeloester Fehler
bleibt auch nach einem Neustart der App bestehen, bis ein Sync erfolgreich ist.

Nach einer Quittierung wechselt der Status auf `OK` und der Problem-Sensor wird
deaktiviert. Identische Folgeereignisse bleiben quittiert und erhoehen den
Fehlerzaehler nicht. Eine abweichende Warnung oder ein abweichender Fehler wird
erneut angezeigt. Ein erfolgreicher Sync setzt die aktive Quittierung zurueck,
sodass ein spaeter erneut auftretendes Problem wieder gemeldet wird. Die
Quittierung bleibt bei einem Neustart der App erhalten.

Der Button sendet `PRESS` an das folgende MQTT-Topic, das auch direkt verwendet
werden kann:

```text
nextcloud_sync/<job-id>/acknowledge
```

## Synchronisationsverhalten

`nextcloudcmd` synchronisiert immer bidirektional. Neue, geaenderte und
geloeschte Dateien koennen sowohl lokal als auch in Nextcloud uebernommen
werden. Die App implementiert bewusst keine simulierten Einwegmodi.

`nextcloudcmd` legt im lokalen Sync-Verzeichnis eine versteckte
Sync-Datenbank an, zum Beispiel `.sync_18a3a012baf9.db`. Diese Datei gehoert
zum Sync-Zustand und darf nicht manuell geloescht werden.

Sobald die App die Sync-Datenbank eines Jobs einmal gesehen hat, merkt sie sich
das unter `/data/jobs/<job-id>/journal.json`. Fehlt die Datenbank spaeter im
lokalen Ordner, etwa weil ein leerer oder falscher Datentraeger eingehaengt
ist, wird nicht synchronisiert und der Fehler `sync database ... is missing`
gemeldet. Diese Pruefung ist fuer alle Jobs aktiv. Wird `local` geaendert,
beginnt sie fuer den neuen Ordner von vorn.

Soll bewusst neu begonnen werden, etwa mit einem neuen Datentraeger, setzt der
Button **Reset sync database check** die Pruefung zurueck. Der naechste Lauf
ist dann ein Erstabgleich. Der Button sendet `PRESS` an:

```text
nextcloud_sync/<job-id>/reset_journal
```

Vor dem ersten Start sollte ein unabhaengiges Backup vorhanden sein. Der erste
Abgleich sollte mit einem kleinen Testordner durchgefuehrt und im App-Protokoll
kontrolliert werden.

## Fehlerbehebung

Bei einem Konfigurationsfehler beendet sich die App mit einer konkreten Meldung
im Protokoll. Bei Syncfehlern bleiben der letzte Status und die Fehlermeldung
unter `/data/status` erhalten und werden, sofern verfuegbar, per MQTT
veroeffentlicht.

Hat `nextcloudcmd` eine Datei nach einem frueheren Fehler voruebergehend
blockiert, nennt die App die betroffene Datei und die Ursache. Solche Fehler
werden als Warnung gemeldet, nicht durch die kurzen App-Wiederholungen erneut
versucht und erhoehen den Fehlerzaehler nicht. Das konfigurierte Jobintervall
bleibt aktiv, damit andere Dateien weiter synchronisiert werden. Wenn
`nextcloudcmd` eine Wartezeit meldet, enthaelt die Warn-Logzeile den daraus
berechneten voraussichtlichen Zeitpunkt fuer einen erneuten Versuch der Datei.
Der lokale Sync-Journal wird dabei nicht veraendert oder geloescht.

Reicht die Fehlermeldung nicht aus, etwa bei `Connection closed`, kann `debug`
voruebergehend aktiviert werden. Das Protokoll zeigt dann jede HTTP-Anfrage
von `nextcloudcmd` mit ihrer `X-Request-ID`, sodass sich der fehlschlagende
Schritt eines Uploads eingrenzen und mit dem Nextcloud-Serverprotokoll
abgleichen laesst.

Fehlende Sensoren deuten meist darauf hin, dass kein MQTT-Dienst eingerichtet
ist, MQTT Discovery deaktiviert ist oder ein abweichender Discovery-Praefix
verwendet wird.
