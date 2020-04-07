# Deutsche Post Direkt ADDRESSFACTORY für Magento® 2

Das ADDRESSFACTORY System von Deutsche Post Direkt erlaubt es Ihnen, Ihre Adressdaten von Deutsche Post Direkt korrigieren, anreichern und um Dubletten bereinigen zu lassen. 

Das Modul _Addressfactory_ für Magento® 2 ermöglicht Ihnen die automatische Analyse und Korrektur von Versand-Adressen in Ihrem Shopsystem durch Deutsche Post Direkt.

## Inhaltsverzeichnis

[[_TOC_]]

## Voraussetzungen

Die nachfolgenden Voraussetzungen müssen für den reibungslosen Betrieb des Moduls erfüllt sein.

### Magento® 2

Folgende Magento® 2-Versionen werden vom Modul unterstützt:

* Open Source 2.3.0 und neuer
* Commerce 2.3.0 und neuer

### PHP

Folgende PHP-Versionen werden vom Modul unterstützt:

* PHP 7.1.3 und neuer

Weitere Informationen finden Sie auch in diesen Dateien im Modulpackage:

* `README.md`
* `composer.json`

Im Zweifelsfall sind die Versionsangaben in der Datei *composer.json* maßgeblich.

## Hinweise zur Verwendung des Moduls

### Zugangsdaten

Das Modul kommuniziert mit dem Service *ADDRESSFACTORY DIRECT* von Deutsche Post Direkt. Zur Nutzung sind entsprechende Zugangsdaten notwendig, welche Sie von Deutsche Post Direkt erhalten.

Weitere Informationen: https://www.deutschepost.de/de/d/deutsche-post-direkt/datafactory.html

Das Modul verfügt nicht über einen Sandbox-Modus. Es sind in jedem Fall Zugangsdaten erforderlich.

### Installation

Installieren Sie das Modul gemäß der Anweisungen in der Datei *README.md*, die Sie im Modulpackage finden. Achten Sie darauf, alle Anweisungen exakt zu befolgen und keine Schritte zu überspringen.

### Deinstallation

Befolgen Sie die Anleitung aus der Datei *README.md* im Modulpackage, um das Modul zu deinstallieren. Die Datei *README.md* ist im Package enthalten.

## Konfiguration

Die Konfigurations-Einstellungen finden Sie im Magento® 2 Adminpanel unter:

```
Stores → Konfiguration → Kunden → Kunden Konfiguration → Deutsche Post Direkt
```

Im diesem Konfigurationsbereich können folgende Einstellungen vorgenommen werden:

### Allgemeine Konfiguration: 

* *Benutzername (Username)*: Geben Sie den Nutzernamen ein, den Sie von Deutsche Post Direkt erhalten haben, siehe [Zugangsdaten](#zugangsdaten).
* *Passwort (Password)*: Geben Sie das Passwort für den o.g. Nutzer ein.

### ADDRESSFACTORY DIRECT Einstellungen:

* *Logging aktivieren (Logging enabled)*: Wenn aktiviert, wird die Kommunikation mit dem *ADDRESSFACTORY DIRECT* Service, je nach Protokollierungsstufe, in `var/log/postdirekt_addressfactory.log` protokolliert.

> Achtung: Logs können sensible Kundendaten enthalten! Die Protokollierung sollte nur zur Fehlerbehebung aktiviert werden. Anfallende Logs sollten regelmäßig gelöscht werden.

* *Log Level*: Auswahl der Protokollierungsstufe
* *Konfigurationsname*: Tragen Sie hier den Name der gewünschten Abgleich-Konfiguration ein, den sie von Deutsche Post Direkt erhalten haben.
* *Mandanten-Name*: Falls Sie die API-Anfragen dieses Moduls einem bestimmten Mandanten zuordnen möchten, tragen Sie hier den Benutzer des Mandanten ein.
* *Nicht zustellbare Bestellungen*: Wenn aktiviert, werden nicht zustellbare Bestellungen automatisch nach der Adressanalyse zurückgestellt.
* *Unzustellbare Bestellungen*: Wenn aktiviert, werden unzustellbare Bestellungen automatisch nach der Adressanalyse storniert.
* *Korrigierbare Bestellungen*: Wenn aktiviert, wird die Versand-Adresse falls möglich automatisch nach der Adressanalyse korrigiert.
* *Automatische Adressen-Analyse*: Entscheiden Sie, ob die die Analyse nur manuell, automatisch via Cron oder automatisch bei Bestellungsabschluss durchgeführt werden soll.

> Nutzen Sie die Option "Analyse bei Bestellungsabschluss" nur, falls im Zusammenhang mit "Analyse via Cron" Probleme auftreten. Wenden Sie sich zuvor an unseren [Support](#technischer_support).

## Modulnutzung

Das Modul stellt im Adminpanel in der Bestellungsübersicht eine separate Spalte *Zustellbarkeits-Status* bereit. Die möglichen Einträge sind:

* Nicht analysiert (Manuelle Analyse oder keine deutsche Adresse)
* Ausstehend (Nur bei "Analyse via Cron")
* Unzustellbar
* Zustellbar
* Möglicherweise zustellbar
* Korrektur empfohlen
* Adresse korrigiert
* Analyse fehlgeschlagen

### Automatische Analyse

#### Analyse bei Bestellabschluß

Die Adressen-Analyse wird automatisch nach Bestellabschluß durchgeführt. Haben Sie alle Optionen in der [Konfiguration](#addressfactory_direct_einstellungen) aktiviert, wird: 

* wenn möglich automatisch korrigiert
* und bei möglicher Zustellbarkeit zurückgestellt (kann manuell wieder freigeben werden)
* bei Unzustellbarkeit storniert

Haben Sie keine automatische Korrektur, Zurückstellung oder Stronierung aktiviert, können Sie diese [manuell](#manuelle_adressen-analyse) vornehmen.

#### Analyse via Cron

Sie können die Versand-Adressen aller neu eingehenden Bestelllungen automatisiert alle 5 Minuten analysieren und je nach [Konfiguration](#addressfactory_direct_einstellungen) aktualisieren lassen.

Es wird empfohlen, den Zustellbarkeits-Status im Auge zu behalten, um eine Anhäufung fehlgeschlagener Analysen zu vermeiden. 

### Manuelle Adressen-Analyse

Die manuelle Adressen-Analyse kann im Adminpanel einzeln oder gesammelt durchgeführt werden (Massenaktion).

#### Einzelanalyse

Um die Versand-Adresse einer einzelnen Bestellung zu analysieren, navigieren Sie zur Bestellungs-Detailseite.

```
Verkäufe → Bestellungen → Ansehen
```

Dort finden Sie unter der Versand-Adresse die _ADDRESSFACTORY DIRECT_ Infobox. 

Klicken Sie auf die Schaltfläche _Zustellbarkeits-Analyse durchführen_ um die Analyse durchzuführen.

Anschließend haben Sie die Möglichkeiten die Versand-Adresse:

* nach dem Vorschlag korrigieren zu lassen
* manuell zu bearbeiten
* die Bestellung zu stornieren oder
* zurückgestellte Bestellungen wieder freizugeben. 

#### Massenaktion

Um mehrere Bestellungen manuell analysieren zu lassen, navigieren Sie zur Bestellliste, wählen die zu analysierenden Bestellungen aus und verwenden die Massenaktion _Post Direkt Adressfactory_ -> _Zustellbarkeit überprüfen_ .
Für *Analyse und Korrektur* verwenden Sie die Massenaktion _Postdirekt Address Factory_ ->  _Zustellbarkeit überprüfen und verbessern_ 

## Datenschutz

Das Modul sendet zur Ausführung der Adressen-Analyse persönliche Kundendaten an den Deutsche Post Direkt *ADDRESSFACTORY DIRECT* Webservice. 

Die übermittelten Daten sind die Versandadresse einschließlich Vorname, Nachname, Straße, Hausnummer, Postleitzahl und Ort.

Bevor Sie diese Daten an Deutsche Post Direkt übertragen, müssen Sie unter Umständen die Einwilligung der betroffenen Kunden einholen, z.B. über einen Hinweis in der Datenschutzerklärung Ihres Shops.

Die Datenschutzerklärung von Deutsche Post Direkt können sie [hier einsehen](https://www.deutschepost.de/de/d/deutsche-post-direkt/deutsche-post-direkt-datenschutz.html).

## Fehlerbehebung

Die Spalte *Zustellbarkeits-Status* in der Bestellliste und die _Adressfactory Direct_ -Infobox der Bestelldetailseite zeigen an, wenn eine Adressen-Analyse fehlgeschlagen ist.

Haben Sie das Logging aktiviert, können Sie im Magento® Log-Verzeichnis in der Log-Datei (`var/log/postdirekt_ADDRESSFACTORY.log`) die Fehlerursache ermitteln.

## Technischer Support

Wenn Sie Fragen haben oder auf Probleme stoßen, werfen Sie bitte zuerst einen Blick in das Support-Portal (FAQ):

[postdirekt.support.netresearch.de](http://postdirekt.support.netresearch.de/)

Sollte sich das Problem damit nicht beheben lassen, können Sie das Supportteam über das o.g. Portal oder per Mail unter postdirekt.support@netresearch.de kontaktieren.


