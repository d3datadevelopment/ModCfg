---
title: Changelog
---

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased](https://git.d3data.de/D3Private/ModCfg/compare/7.5.1.0...rel_7.x)

## [7.5.1.0](https://git.d3data.de/D3Private/ModCfg/compare/7.5.0.0...7.5.1.0) - 2026-12-17
## Added
- Added support for OXID eShop 7.6.

## Fixed
- Prevented an exception on the admin dashboard when a plugin is unavailable.
- Excluded CI configuration files from encoding.

## [7.5.0.0](https://git.d3data.de/D3Private/ModCfg/compare/7.4.1.0...7.5.0.0) - 2026-06-29
## Added
- Added support for OXID eShop 7.5 and PHP 8.5.

## Changed
- Improved license validation and activation handling.
- Improved module state management.
- Improved export filename sanitization.
- Improved module ID detection and query sorting.
- Normalized configuration and license data handling.
- Improved encoder/decoder robustness.
- Improved exception handling and logging.
- Improved controller error rendering.
- Improved database query handling using prepared statements.
- Improved maintenance routines and parameter validation.
- Updated CI configuration and test setup.
- Updated PHPStan configuration for PHP 8.5 compatibility.

## Security
- Restricted file system and HTTP(S) access to safer defaults.
- Restricted MIME type resolution to secure defaults.
- Improved input validation and secure data handling.
- Removed obsolete shell command execution functionality.
- Prevented ambiguous SQL column references.

## Removed
- Removed obsolete PHPStan configuration.
- Removed MySQL 8 incompatible multilingual datetime columns from database views.

## Fixed
- Fixed activation form handling.
- Fixed encoding issues in the file generator.
- Fixed various maintenance-related issues.
- Fixed edge cases in encoder/decoder processing.
- Fixed several minor issues and improved overall stability.

## [7.4.1.0](https://git.d3data.de/D3Private/ModCfg/compare/7.4.0.0...7.4.1.0) - 2026-05-21
### Fixed
- deal with empty "getSqlActiveSnippet" return

### Changed
- replace D3 DI container
- remove business logic from Symfony services

## [7.4.0.0](https://git.d3data.de/D3Private/ModCfg/compare/7.3.0.0...7.4.0.0) - 2026-02-16
### Added
- CLI command to set license key to a specified module
- d3:modcfg:log:cleanup command to oe-console
- d3:modcfg:log:status command to oe-console
- d3:modcfg:cleartmp command to oe-console
- d3:modcfg:modules:setup command to oe-console

### deprecated
- d3maintenance CLI command
- d3cleartmp CLI command
- d3modules_install CLI command

## [7.3.0.0](https://git.d3data.de/D3Private/ModCfg/compare/7.2.0.0...7.3.0.0) - 2026-02-05
### Added
- disable view update button if view updates are disabled
- mySQL8 utf8_ -> utf8mbX_ collation handling
- installable in OXID 7.4
- CI capabilities

### Changed
- default log type if no one is set

### Fixed
- incomplete cache file prefixes
- logout in setup wizard

## [7.2.0.0](https://git.d3data.de/D3Private/ModCfg/compare/7.1.2.0...7.2.0.0) - 2025-07-02
### Added
- installierbar in OXID 7.3
- Konverter von d3LogLevel zu Monolog LogLevel
- ermöglicht Debug Modus als Log Level zu konfigurieren
### Changed
- ergänze Dateinamenbereinigung um Umlaute und Akzente
### Fixed
- veralteter Template Cache Pfad
- Multilang Handling für Konfigurationsobjekte
- Bereinigung verwaister Einträge prüfte auf Versandkostenzuordnungen
- Syntaxfehler im Twig Pagenavigation Template

## [7.1.2.0](https://git.d3data.de/D3Private/ModCfg/compare/7.1.1.1...7.1.2.0) - 2025-01-21
### Added
- installierbar in OXID 7.2
### Changed
- Encode / Decode Aufrufe aktualisiert
### Fixed
- undefinierte Datenbankfelder werden mit Standardwert vorbelegt

## [7.1.1.1](https://git.d3data.de/D3Private/ModCfg/compare/7.1.1.0...7.1.1.1) - 2024-10-24
### Fixed
- getMaxLanguage Zähler berücksichtigt Sprach-ID 0
- rtoken-URL korrigiert

## [7.1.1.0](https://git.d3data.de/D3Private/ModCfg/compare/7.1.0.0...7.1.1.0) - 2024-08-30
### Added
- Psr3Adapter um d3log an Schnittstellen fuer PSR-kompatible Logger anzubinden
### Deprecated
- Transaktionslog

## [7.1.0.0](https://git.d3data.de/D3Private/ModCfg/compare/7.0.1.0...7.1.0.0) - 2024-06-26
### Added
- Multilanguage-Verwendung von ModProfile und ModCfg einstellbar am jeweiligen Datenbank-Eintrag
- d3log ist PSR-3 kompatibler

### Changed
- D3 Services vom OXID DI Container entkoppelt
- date auf DateTime umgestellt
- Encoder + Decoder optimiert
- Datenbank Extra Attribute normalisiert (für ON UPDATE CURRENT TIMESTAMP in MariaDb)
- Dateisystemfunktionen optimiert (verwendet nun i.d.R Symfony bzw. Guzzle)
- Dateigrößenformatierung in separate Klasse ausgelagert
- Download-Funktion in separate Klasse ausgelagert

### Fixed
- Syntaxfehler in DIC Konfiguration

### Removed
- veralteten Installationsprozess bereinigt
- alternative Server-zu-Server-Verbindung entfernt

## [7.0.1.0](https://git.d3data.de/D3Private/ModCfg/compare/7.0.0.0...7.0.1.0) - 2024-04-19
### Added
- Symfony DBAL Services im Dependency Injection Container
- Fehlerbehandlung in Dateiexistenzprüfung
- Templates auf Rechte & Rollen angepasst
- verarbeitet "geplante" Ausnahmen auch bei aktiviertem Exceptionlog
- prepared statement Generator nutzt Standard-Argumenttypen
- Datenbankspalten "oxtimestamp" aktualisieren beim Update das Datum

### Changed
- als deprecated markierten Databaseprovider ersetzt
- Liste der unkodierten Dateien ergänzt

### Fixed
- Shebang in Shellscripten

## [7.0.0.0](https://git.d3data.de/D3Private/ModCfg/compare/6.1.2.0...7.0.0.0) - 2024-02-09
### Added
- installierbar in OXID 7.0.0,0
- Dateistruktur an v7-Module angepasst
- Templates für Twig hinzugefügt
- Twig-Extension-Bibliothek hinzugefügt
- dekodiert Icon- und Logotags im Twig Admin Theme

### Changed
- kann Installationsassistent noch während der Ausführung des Aktivierungsevents starten

### Removed
- veralteten Code entfernt
- nicht installierbar in OXID < Version 7
- nicht installierbar in PHP < Version 8

## 6.2.0.0 (2024-02-28)
### Added
- Rechte und Rollen Prüfungen in Templates integriert
- Nur-Lesen-Attribute für eingeschränkt bearbeitbare Eingabefelder hinzugefügt
- Kompatibilitätsadapter erkennt abweichende Versionsangaben des O3-Shop

### Changed
- Fehler beim Verbinden zu Remoteservern werden gefangen und behandelt
- Ausnahmebehandlung reicht Exception weiter (Paypal Checkout verwendet Exceptions für reguläre Abläufe)

### Fixed
- falsche Shebang in der Vorlage für Shell-Scripte korrigiert

### removed
- Dependency Injection Container

## 6.1.2.0 (2023-03-03)
### Added
- installierbar in OXID 6.5.2 (CE 6.14)
- DI-Container wird aus separatem Paket bezogen und ist nicht mehr Teil des Connectors

## [6.1.1.0](https://git.d3data.de/D3Private/ModCfg/compare/6.1.0.0...6.1.1.0) - 2022-12-20
### Added
- installierbar in OXID 6.5.1 (CE 6.13)
- Logstatus kann auch mit Ganzzahlen (z.B. aus Konstanten) definiert werden
- fängt alle Exceptions, die während des Loggings auftreten

## 6.1.0.0 (2022-08-29)
### Added
- installierbar in OXID 6.5 (CE 6.12)
- Caches für Thememapping und Modulkonfiguration eingefügt

### Changed
- duplizierte Modulprofile erhalten neues Erstellungsdatum
- Syntax bei Querybuilder generierten Abfragen ergänzt
- undefinierte Aktivierungsfehler ergänzt
- protokolliert keine Shutdownfehler, wenn diese keine Informationen enthalten
- Dokumentation ergänzt
- DIContainer wird nun kompiliert ausgeliefert
- DIC-Cache wird für jeden Shopmandanten separat angelegt
- Tests ergänzt
- veraltete Methodenaufrufe aufgelöst

### Fixed
- verhindert Fehler beim Schreiben von Ausnamen ins Log, wenn noch keine Connectorkonfiguration angelegt wurde
- sichert SQL-Ausführung weiter ab
- zeigt ModCfg-Module in der Modulliste auch, wenn diese der erste Eintrag sind

### Removed
- abgekündigte Thememappingfunktionen in erweiterter Theme-Klasse, verwende statt dessen die Methoden in der d3thememapping-Klasse

---

## 6.0.2.0 (2021-12-17)

### Added
- make installable in OXID 6.4

### Changed
- prevent admin error, while empty modulelist file register for health check
- make CLI check compatible to PHP internal server
- don't break update in CLI
- CLI use translations from defined language and from admin area
- write CLI outputs to STD pipes instead of outputting to display

### Fixed
- syntax error in maintenance query

## [1.1.0.0](https://git.d3data.de/D3Public/ModuleName/compare/1.0.0.0...1.1.0.0) - 2018-05-29

## 6.0.1.0 (2021-08-03)

### Added
- installierbar in OXID 6.3.1

---

## 6.0.0.0 (2021-04-26)

### Added
- installierbar in OXID 6.3.0
- Tests aktualisiert

---

## 5.3.7.0 (2021-04-26)

### Added
- installierbar in OXID 6.2.4
- Tests ergänzt

### Changed
- FontAwesome auf Version 5.15.3 aktualisiert
- fehlende Dateiregistrierungen nachgetragen

---

## 5.3.6.0 (2021-03-08)

### Added
- Wartungsbefehl in CLI eingefügt, mögliche Tasks:
  - d3log-Tabelle bereinigen
  - d3log-Status ausgeben
- Installationsprozess zeigt Warte-Cursor während der Bearbeitung
- Loglevel ergänzt
- Unzer-Logo ergänzt
- Tests ergänzt
- sh-Pattern für Profihost-Server mit PHP 7.3 und 7.4 ergänzt
- Methoden zur Konvertierung ungültiger Dateinamen eingefügt
- CLI Utils eingefügt

### Changed
- prepared statement builder behandelt sprintf Parameter passend
- Testbasis für Module angepasst, deren ModulId von der ModCfgId abgeleitet werden kann
- FAQ-Links aktualisiert
- d3LogInterface ergänzt
- Deaktivierung von ModCfg-Einträgen wird während Tests nicht ausgeführt
- Dokumentation aktualisiert

### Fixed
- Installationsprozess in CLI generiert Datenbank-Views neu
- Artikelfeldtabellennamengenerierung für Sprache 0 korrigiert
- DIC-Definition für MultiLanguageModel-Klasse korrigiert

---

## 5.3.5.0 (2020-12-09)

### Added
- installierbar in OXID 6.2.3

### Fixed
- Fehler bei Generierung von Datenbanktabellennamen behoben

---

## 5.3.4.1 (2020-11-20)

### Added
- Exceptions aus Setup werden mitgelogged

### Changed
- fehlende Übersetzungsbausteine ergänzt

### Fixed
- fehlerhafte Tabellenfeld-umbenennen-Abfrage korrigiert

---

## 5.3.4.0 (2020-11-06)

### Added
- verwendete Aktivierungsidents werden gespeichert, um Lizenzschlüssel ohne Neueingabe erneut abzurufen
- CSS-basierte Loaderanimation integriert
- Erweiterungen der Themeklasse zu d3thememapping verschoben, um als internal markierte Klasse nicht verändern zu müssen

### Changed
- Aktion zum Entfernen doppelt registrierter TPL Blöcke optimiert
- Adminbereich für Templateblöcke zeigt nur Einträge des aktuellen Mandanten
- Templates um veraltete Contents bereinigt
- Layout des Aktivierungsassistenten optimiert

### Fixed
- fehlerhaft angebotene Sprachschalter im Adminbereich entfernt

---

## 5.3.3.0 (2020-10-01)

### Added
- .env-Dateien können im Adminbereich eingesehen und verändert werden

### Changed
- Aktivierungsevents werden nicht mehr beim Speichern von Moduleinstellungen ausgeführt
  - Preventivmaßnahmen verhinderten das Speichern
- URL zur Modulaktivierung wird nun auch bei Subdomains von localhost passend ermittelt

### Fixed
- generierte Admin-URL korrigiert
  - im Fall von mandantenabhängigen URLs wurden Adressen erstellt, die ein Logout zur Folge hatten

---

## 5.3.2.0 (2020-09-11)

### Added
- Überladungsmöglichkeit für Testscripte erweitert

### Changed
- Ermittlung des Source-Verzeichnisses erfolgt aus Konstanten und Klassen des OXID-Shops
- Logo wird von externer skalierbarer Ressource geladen

### Fixed
- Querygenerierung in Installationsprozessen korrigiert
- falsche UTF-8-Konvertierung im Loader der shopzuzuordnenden Objekte entfernt

---

## 5.3.1.1 (2020-04-28)

### Fixed
- Korrektur der install2shop-Beziehung, wenn Shopid gegen Shopbit geprüft wird
- Ungequotete Datenbankwerte ergänzt, Syntax für "ALTER TABLE ADD" und "ALTER TABLE CHANGE" geändert

---

## 5.3.1.0 (2020-04-21)

### Added
- Instanz des DIC-Handlers kann entfernt werden
- ContainerMockCreator hinzugefügt

### Changed
- d3metadata wird vom Kompilieren ausgenommen
- Hinzufügen und Entfernen zusätzlicher Logtypes übernimmt die Änderung automatisch in die aktuelle Loginstanz
- ModprofileList verwendet Parameter von Prepared Statements

### Fixed
- Modprofile View-Tabellenname wird bei Nicht-Multilangfeldern subshopabhängig vergeben

---

## 5.3.0.0 (2020-03-31)

### Added
- Kompatibilität zu OXID 6.2 hergestellt

---

## 5.2.2.0 (2020-03-25)

### Added
- CLI-Aufruf, um TMP-Ordner gezielt zu leeren

### Changed
- Anforderungen von oxideshop-metapackage zu oxideshop-ce für Projekte ohne Metapackage geändert
- Standardsortierung für Log-Eintraäge im Admin angepasst

### Fixed
- typografische Anführungszeichen in der Dokumentation ersetzt

---

## 5.2.1.0 (2019-11-07)

### Added
- Support für MariaDB 10.2.x eingefügt

### Changed
- Quellen für die Assetgenerierung eingefügt
- HelpCenter-Links angepasst
- Dokumentation angepasst

### Fixed
- passend registrierte Moduldateien werden nicht mehr als überzählig gemeldet
- Abbrüche bei Command Line Aufrufen entfernt
- fehlerhaften Datenbanktabellennamen in der Installationprüfung korrigiert

---

## 5.2.0.2 (2019-07-16)

### Added
- UnitTests eingefügt

### Changed
- veraltetete Bibliothek (guzzle/http) ersetzt

### Fixed
- Anzeige verfügbarer Modulversionen im Admin korrigiert
- fehlenden Tabellenindex (Datenbank) für unique oxmapid-Felder eingefügt
- Datenbankabfrage für multilangbeschränkte modprofile-Objekte korrigiert

---

## 5.2.0.1 (2019-05-13)

### Fixed
- Exception bei OpenSSL Decrypt-Meldungen verhindert, da dies unerwartetete Abbrüche verursacht

---

## 5.2.0.0 (2019-05-07)

### Added
- integriert Unit-tests für eigene Testabdeckung und als Basis für andere Module
- Dependency Injection Container hinzugefügt
- Wave-Theme zum Theme-Mapping hinzugefügt
- Commandline Modulsetup Task hinzugefügt

### Changed
- Datenablage optimiert, verhindert Fehlzuweisung in Multimandanten-Installationen
- Lizenzverarbeitung optimiert
- Prepared Statement SQL Generator ergänzt
- Featurebit-Berechnung angepasst
- Klassenkombinationen aufgelöst

---

## 5.1.1.7 (2018-12-14)

### Changed
- Installationsprozess verhindert unnötigen Multishoptabellenprüfung in Nicht-Enterprise-Shops
- Dokumentation angepasst
- Systemprüfung entfernt

---

## 5.1.1.6 (2018-11-29)

### Changed
- prepared statement Query-Generator für Doctrine named parameters erweitert

### Fixed
- Lizenzdatenspeicherung für Mandantenwechsel innerhalb eines Prozesses angepasst
- korrigiert veraltete metadata-Informationen in passendem Mandanten (anstatt nur im 1.)

---

## 5.1.1.5 (2018-10-23)

### Added
- Unterstützung für Feldtyp "set" in mySQL-Datenbanken

### Changed
- Expired-Info-Mail wird erst nach erfolgreichem Ermitteln des Aktiv-Status verwendet (verursachte in seltenen Fällen eine Endlosschleife)
- Erweiterungsregistrierung des Benutzerrollen-Backends verwendet FQNS

---

## 5.1.1.4 (2018-09-17)

### Added
- Query Generator für prepared statements (nur für Debugging)

### Changed
- konkrete Klassennamen durch fully qualified namespaces ersetzt
- Pagenavigation Generator aktualisiert
- fängt Ausnahmen in automatischer Installation ab und zeigt deren Meldung an
- CSV-Generator optimiert

---

## 5.1.1.3 (2018-08-30)

### Added
- Stylesheets werden aus LESS-Dateien erzeugt
- Zufallsgenerator für Zeichenketten hinzugefügt

### Changed
- vollständige Kompatibilität zur OXID Compilation 6.1.0 hergestellt
- Dokumentation zu HTML-Format geändert
- Moduldateiliste kann aus Namespaceklassennamen der Metadata generiert werden

---

## 5.1.1.2 (2018-08-10)

### Added
- Migrationsdatei zu Oxid 6.x hinzugefügt (docs/migration_to_OXID_6.x.md)

### Changed
- Kompatibilität zu Oxid Shop 6.0.3 und der Oxid Compilation 6.1.0 hergestellt

---

## 5.1.1.1 (2018-06-06)

### Fixed
- Einstellungs-Überladung korrigiert - verwendet Einstellungen der Hauptsprache, wenn in aktueller Sprache keine Einstellungen gespeichert wurden

### Changed
- kleine Textänderungen in der Installationsroutine

---

## 5.1.1.0 (2018-05-15)

### Added
- Datenbank-Query-Cache-Check hinzugefügt
- sh-Vorlagen-Templates für PHP 7.1 und 7.2 bei Profihost hinzugefügt

### Changed
- Freigabe für OXID eShop 6.2
- FontAwesome auf Version 5 aktualisiert
- Lizenzformulare im Admin werden erst auf Anforderung geladen
- zusätzliche Admin-Bedienelemente werden nur bei aktiviertem Connector dargestellt
- vendormetadata entfernt

### Fixed
- Speicherung mehrsprachiger Konfigurationseinstellungen korrigiert (#7476)
- getSqlActiveSnippet verwendet ForceCoreTable-Parameter
- fehlende Templates in Metadata nachgetragen

---

## 5.1.0.1 (2018-04-26)

### Changed
- Klassenname von d3counter korrigiert (#7393)

---

## 5.1.0.0 (2017-12-18)

### Added
- composerfähige Installation
- Migrationsqueries (von OXID 4.10 / 5.x)
- Bereinigung der genierten Bilder auch für andere Objekttypen

### Changed
- als deprecated markierten Code entfernt

---

## 5.0.0.0 (2017-11-23)

**Minor version upgrade notice: there are some backward-incompatible changes to this release.**

### Added
- Log-Export auch für modulspezifische Log-Auswertungen möglich
- Template-Block-Verwaltung eingefügt
- Versionsnummern-Konverter für sauberes Handling mit der B2B-Edition integriert

### Changed
- Umarbeitung für OXID 6

---

## 4.5.0.0

- Icon-Bibliothek Font Awesome auf Version 4.7.0 aktualisiert
- Admin-Url-Generator korrigiert (verhindert seltenes Logout beim Verwenden dieser URLs)
- Filter für Transactionlog eingefügt
- #5718 + #5717: zusätzliche Indizes für d3tranactionlog und zugehörige Tabellen gesetzt
- #5740: Tabellenengines auf InnoDB umgestellt
- #5684: Log-Exporttyp "CSV" entfernt
- ClearTmp-Infobereich umgestellt
- Modul auf ionCube-Verwendung angepasst
- Dashboard zeigt Informationen zu relevanten Expire-Dates der installierten Module
- Testlizenzen werden im Modulnamen entsprechend dargestellt
- cURL folgt Redirect-Angaben
- Lizenz prüft Shop-Edition
- Feature-Bits integriert
- Zeichensatz-Vorbelegung für Update-Dateien eingefügt
- Remotecache optimiert
- Hinweis bei versuchter Deaktivierung des Modul-Connectors eingefügt
- Protokoll von allgemeinen Shop-Exceptions werden nicht dem Connector zugeordnet
- Update- und Lizenzserver werden über https angesprochen
- Modul-Titel in UTF-8-Installationen korrigiert
- SQL-Exporte korrigiert
- #6329: fehlerhafte Datenbankstruktur bei lückenhaften Sprach-IDs korrigiert

---

## 4.4.1.0

- Meldung über unerfüllte Connector-Abhängigkeit kann temporär übergangen werden
- "Lizenzdetails" zeigt auch kompletten Lizenzschlüssel
- automatische Installation: Interaktion mit Backenduser für kundenspezifische Installation (#5549)
- Theme-Mapping auf modulspezifische Variablennamen umgestellt
- Code-Optimierungen, um Notices zu vermeiden

---

## 4.4.0.0

- verarbeitet mCrypt-vermeidende Lizenzinformationen
- Theme-Mapping eingefügt
- konfigurierbare Mandantenunabhängigkeit bei relevanten Installationsaufgaben eingefügt
- d3log-Tabellenstruktur optimiert
- Logtyp-Listen werden nach Priorität sortiert
- für Einsatz mit ionCubeLoader (anstelle von Zend Guard) angepasst (#5489)
- veraltete Methodenaufrufe ersetzt
- .htaccess-Änderungen für Apache 2.4 korrigiert

---

## 4.3.7.0

- Installationsassistent: Funktion zur Änderung der Tabellen-Engine eingefügt
- .htaccess-Änderungen für Apache 2.4 eingefügt

---

## 4.3.6.2

- Lizenzablehnungsgründe werden in Log-Tabelle geschrieben
- Hintergrund-Logo in Adminbereichen entfernt

---

## 4.3.6.1

- Fehlerbehebung für nicht verfügbares Objekt während Neuinstallation

---

## 4.3.6.0

- Methode zur Ermittlung der Parent-Theme-Id eingefügt
- Systembefehle können als klickbare Wartungsaufgaben eingerichtet werden (Ausführbarkeit via PHP vorausgesetzt)
- "TMP leeren" ist als "ausblendbar" konfigurierbar
- Connector-Versions-Prüfung für Module optimiert
- "TMP leeren"-Optik an eShop 4.10.x angepasst
- Downloads berücksichtigen PHP 5.5 und 5.6
- Admin-Layout für optimale Darstellung der Module angepasst (deaktivierbar)
- D3-Logo im Backend wird via SSL geladen, wenn SSL aktiviert
- Menüicons eingefügt
- Log für Lizenzabfrage eingefügt
- Seitentitel korrigiert

---

## 4.3.5.0

- Kompatibilität für OXID 4.10.x / 5.3.x eingefügt
- nicht funktionierenden Entwicklermodus korrigiert
- Icons auf FontAwesome-Schriftarten umgestellt
- Modulinstallation prüft auf vordefinierte Connectorversion (sofern im Modul angegeben)
- fehlende Templateparameter ergänzt

---

## 4.3.4.1

- "verfügbare Module"-Liste überarbeitet
- Laden vom ModCfg-Instanzen bei Mandantenwechsel optimiert
- Bugfix für gelöschte Multishop-Tabellen-Standardeinträge
- vermeidet Initialisierung eines undefinierten List-Objektes in Adminlist

---

## 4.3.4.0

- zusätzliche Indizes zu log2transactionlog-Tabelle eingefügt
- vermeidet die Verwendung mehrerer oxconfig-Instanzen
- Shoprevisionsprüfung korrigiert
- Portnummernprüfung in Domaincheck eingefügt (#4875)
- Bugfix für Install/Update von ModCfg-Einträgen in Multishopinstallationen
- Aktualisierung der Metadaten überarbeitet

---

## 4.3.3.7

- Mandantenwechsel in automatischer Installation für überladene oxconfig-Klasse angepasst
- Prüfen-Funktion in Wartung integriert
- ModCfgExceptions um zusätzliche Debug-Daten ergänzt
- Navigationslinks in PageNavigation um Sprachparameter des Frontends ergänzt
- fehlendes oxtimestamp-Feld nachgetragen
- Multimandanteninstallation über config-Parameter deaktivierbar (nur EE)

---

## 4.3.3.6

- Beschreibungstext für Installationsschritte eingefügt
- Multishop-Installation optimiert
- Fehler bei Standard-Datenbankfeldwerten = null korrigiert
- unbekannte (unbenutzte) Lizenzoptionen werden ausgeblendet

---

## 4.3.3.5

- Lizenzprüfung optimiert
- Bugfix für wechselnde Installationsmethode bei Meldungsaktion
- Bugfix für fehlerhaft zusammengestellte SQL-Queries bei primary indexes
- Bugfix für Fehlermeldung bei differierenden Modulversionsnummern im Support-Tab

---

## 4.3.3.4

- Eingabefeld für Aktivierungsident und Lizenzschlüssel zusammengefasst
- Installationstemplates optimiert
- Auflistung der Updatescripte prüft auf Existenz der Verzeichnisse innerhalb der OXID-Verzeichnisliste
- Bugfix für unvollständige Datenbankabfrage bei individuellen oxartextends-Felder innerhalb der Wartungsaufgaben
- Installationsassistent: Endlosschleife bei "Meldung bestätigen" in bestimmten Konstallationen korrigiert
- Deinstallationsanleitung in Dokumentation aufgenommen

---

## 4.3.3.3

- Bugfix für falsche Methodendefinition in 4.7/4.8
- Admin-Templates optimiert

---

## 4.3.3.2

- Wartungsaufgaben von Nicht-Shop-Standardfeldern bereinigt
- Installationsassistent: Index-Cache-Nutzung bei "Tabelle erstellen" optimiert
- Installationsassistent: Ausführung im Debug-Modus korrigiert
- Installationsassistent: Prüfung auf veraltete Indizes
- Installationsassistent: Metarefresh wird nur für registrierte Module ausgeführt
- Installationsassistent: veraltete Parameter entfernt
- Installationsassistent: temporäre Aktion wird generell zurückgesetzt
- Update-Scriptliste optimiert
- Fehler bei nicht sofort verfügbarer oxmodule-Erweiterung unterbunden
- Installationsassistent: "Meldung bestätigen" korrigiert
- Precheck auf aktuelle Version angepasst
- Endlosschleife bei Updates von alten Connector-Versionen beseitigt
- Exceptionbehandlung für Fehler beim Laden des Konfigurationsobjektes eingefügt
- Notices werden in Scriptdurchlauf vermieden

---

## 4.3.3.1

- Moduldownloads für automatische Updates an Serveränderungen angepasst
- Fehlerprotokoll für abgebrochene curl-Verbindungen eingefügt
- Precheck angepasst

---

## 4.3.3.0

- SH-Generator um neue PHP-Versionen vervollständigt
- Bugfix in Installationsautomatik bei Installation des FileUpload-Moduls
- unnötige Index-Konvertierungen beim Anlegen neuer Tabellen korrigiert

---

## 4.3.2.2

- verhindert noch nicht verfügbares Update unter PHP 5.5 / PHP 5.6

---

## 4.3.2.1

- keine "Ungültige Lizenz"-Ausnahmebehandlung bei inaktiven Modulen in Modulverwaltung (z.B. beim Ersteintrag des Lizenzschlüssels)
- Installationsoption "Indizes prüfen" prüft auf passende Feldliste
- Sprachermittlung aus Datenbankfeldnamen korrigiert

---

## 4.3.2.0

- Konfigurationsvariante integriert
- Fehlerbehandlung optimiert
- Datenbankabfragen optimiert
- Installationsassistent: Eintragskonvertierung für Multilang-Tabellen angepasst
- Installationsassistent: Update-Queries werden um nicht definierte Felder vervollständigt
- Installationsassistent: Einfüge-Operation versucht nicht, bisherige Datenbankeinträge zu laden
- Installationsassistent: Update-Query vervollständigen Multilang-Tabellen
- Installationsassistent: Suchalgorithmus für Setup-Anweisungsdateien optimiert
- Installationsassistent: case insensitivity in Enum-Feldtypprüfung integriert

---

## 4.3.1.1

- Abbruch von Modulinstallation durch fehlerhaft generierte Datenbankabfrage beseitigt

---

## 4.3.1.0

- veraltete Moduldateien werden gelöscht
- fehlerhafte Vervollständigung zu aktualisierender Datenbankeinträge korrigiert
- Dateilisten-Cache optimiert
- Prüfung auf nicht genutzte Dateien verwendet "block"-Einträge aus metadata
- konfigurierbare Pagination
- Installationsoption "confirmMessage" optimiert

---

## 4.3.0.0

- Verwendung von Multilang- und Multishop-Tabellen (via View-Tabellen) statt interner Anpassung
- Installationsoption: Anzeige unregistrierter Moduldateien
- Installationsoption: DB-Strukturänderungen (Felder / Indizes) können einzeln aktualisiert werden
- Installationsoption: confirmMessage speichert Confirmation
- nicht mehr verwendete Installsteps (Version 1) entfernt
- übersprungene Installationsschritte gelten nur noch für spezifische Modulversion
- Blog Feed Caching integriert
- (optionale) Modulaktivierung in automatische Installation eingefügt

---

## 4.2.2.0

- Kompatibilitätshandling für oxmodule::getModuleFullPath eingefügt
- Anpassung der Lesereihenfolge für Remoteaufrufe

---

## 4.2.1.0

- erweitertes Caching für Updateinformationen integriert (#3267)
- SH-Generator integriert (#3236)
- Multishop-Registrierung (EE) für automatische Installation integriert (#3248)
- Modulprofile erhalten Multishophandling (ab EE 5.2.0)
- fehlertolerantere Abfrage auf "duplicated tpl blocks"

---

## 4.2.0.1

- nicht verwendete Klassen aus metadata entfernt
- Precheck um weitere Anforderungen ergänzt
- Remote module data werden gecached
- Modulupdates werden nur für den aktuellen Mandanten geprüft (nur EE)
- Shopbit-Berechnung nach d3bit verschoben

---

## 4.2.0.0

- Umsetzung für OXID 4.9 / 5.2 (abwärts kompatibel bis 4.7 / 5.0)

---

## 4.1.0.1

- Bugfix für nicht ausführbares TMP leeren während Connector-Installation integriert

---

## 4.1.0.0

- Wartungsfunktionen eingefügt
- Modulprofile können Datentyp wechseln
- Empfänger für Lizenzhinweis-Mails ist anpassbar
- Schnellzugriff für TMP leeren integriert
- Modulauflistungen werden sortiert
- TMP leeren kann vordefinierte Dateien vom Löschen aussparen
- Installationsoption "alte Moduldateien löschen" integriert

---

## 4.0.2.0

- fehlende Klassenregistrierung "d3_cfg_log_cleanup" nachgetragen
- Installationsoption "einmalige Hinweismeldung" integriert
- Mehrfachmeldungen bei veralteter Lizenz korrigiert

---

## 4.0.1.0

- Ablösung der manuell gepflegten Anforderungsprüfung zur automatischen Installationsprüfung
- Bugfix für d3log-Exception bei Fehler 404-Seite eingefügt

---

## 4.0.0.2

- Cache-Liste downloadbarer Bibliotheken wird bei Update bereinigt
- Update-Assistent wird bei Ausführung des Installationsassistenten unterdrückt

---

## 4.0.0.1

- Prüfung auf existierende Parent-Methode korrigiert

---

## 4.0.0.0

- 4 Basisbibliotheken werden in einer Gesamtbibliothek zusammengefasst
- Prüfung auf existierende Parent-Methoden prüft nun auch in Modul-Erweiterungen (optional)

---

# ModCfg

## 3.10.3.0
- Bibliothek-Module werden nicht als "inaktiv" markiert, wenn sich Extensions ändern
- Parameter-Container korrigiert

## 3.10.2.1
- Metadaten korrigiert

## 3.10.2.0
- Parameter-Container eingefügt
- Kurzbeschreibungsfeld für Profile gekürzt

## 3.10.1.0
- interne Strukturänderungen

## 3.10.0.2
- Modul-Meta-Refresh deaktiviert nicht die betroffenen Module
- Admin-Profilliste filtert nach Gruppen
- Profile um Kurzbeschreibungsfeld ergänzt
- Aktiv-Prüfung für Profile ist Admin-Liste korrigiert
- Methodenreichweite verändert (_d3getFolderTitle() -> public)
- Vermeiden von Notices

## 3.10.0.1
- Layoutfehler korrigiert

## 3.10.0.0
- Umstellung auf "automatische Installation"
- Seitennavigation enthält Shop-Parameter (EE)

## 3.9.0.7
- "lokale Verwendung" der Lizenzschlüssel korrigiert
- Verwendung der Revisionsnummer gegen Versionsnummer getauscht

## 3.9.0.6
- inkompatibler Templateaufruf bereinigt
- isAvailable-Check korrigiert

## 3.9.0.5
- Aktivierung korrigiert, wenn Admin unter SSL läuft
- inaktive Listeneinträge werden in Admin gezeigt
- fehlendes pagenavigation-Template eingefügt

## 3.9.0.4
- Lizenzschlüsselprüfung korrigiert

## 3.9.0.3
- Verfügbarkeitsprüfung prüft auf korrekte Anzahl der Basis-Bibliothek-Einträge
- Lizenzcache korrigiert
- "Eintrag duplizieren" speichert keine Einstellungen

## 3.9.0.2
- problematisches "on update current_timestamp" aus Struktur entfernt

## 3.9.0.1
- Fehler beim Speichern der Log-Einstellungen korrigiert

## 3.9.0.0
- Modulprofile eingefügt

## 3.8.0.0
- PHP 5.4 Überprüfung angepasst
- Fehlerbehandlung erweitert
- Erweiterbarkeit verbessert

## 3.7.0.1
- Feldvererbung korrigiert (Moduleinstellungen waren nicht in Sprache >0 abrufbar

## 3.7.0.0
- Übersicht über verfügbare (nicht installierte) Module eingefügt
- erweiterte Counter integriert

## 3.6.0.0
- Enterprise Edition: Rechte&Rollen auch für D3-Module nutzbar

## 3.5.0.0
- Verwaltung weiterer Keysets integriert (Nutzung der Serials durch andere Partner)

## 3.3.0.0
- Lizenzaktivierung über D3-Server aktiviert

## 3.2.0.0
- Template-Includes vereinheitlicht

## 3.1.0.0
- Aktivierungs-Assistent eingearbeitet

## 3.0.0.4
- Autoupdate korrigiert
- Smarty-Plugins in Modul-Verzeichnis verschoben

## 3.0.0.3
- Fehler in der ModCfg-Instanz-Verwaltung behoben

## 3.0.0.1
- Lizenzprüfung für lokale Installtionen korrigiert

---

# Install

## 2.6.1.0
- Fehlermeldung in Installation entfernt
- Ausführung in CLI stoppt Ausführung nicht
- UTF-DB-Inhalte werden vor Update konvertiert
- Installationsassistent prüft auch in "setup"-Verzeichnis auf Install-Scripte
- Behandlung für Erweiterung von ENUM-Feldern eingefügt

## 2.6.0.1
- verhindert weitere Meta-Refresh-Aktionen

## 2.6.0.0
- Bibliotheken verwenden "automatische Installation"
- Collation-Cache korrigiert
- Modul-Prüfungen werden auf Versionsnummern anstatt Revisionsnummern durchgeführt
- zeigt Hinweis, wenn Bibliotheken automatisch deaktiviert werden
- DB-Index-Typen korrigiert
- manueller Installationsstart setzt SkipFlag zurück

## 2.5.0.1
- PRIMARY INDEX Query angepasst

## 2.5.0.0
- Kollationshandling in automatische Installation eingefügt

## 2.4.1.0
- RegExp-Generator implementiert

## 2.4.0.1
- Groß-/Kleinschreibungsabhängiger Feld-Cache eingefügt
- genereller SQL- und CSV-Export eingefügt
- Installation bricht bei fehlenden Methoden ab
- simpleXML erweitert
- Datenverschiebefunktion für automatische Installation eingefügt
- NULL-Handling bei automatischer Installation verbessert
- Admin-Navigation wird nach Installation aktualisiert

## 2.4.0.0
- weitere Methoden für automatische Installation eingefügt
- PHP 5.4-Überarbeitungen

## 2.3.0.2
- Verlinkung geändert
- zusätzliche DB-Feld-Eigenschaften implementiert

## 2.3.0.0
- Performance-Optimierung
- Installation stellt Anzahl der Steps dar

## 2.2.0.3
- Bug in Rename-Job beseitigt

## 2.2.0.2
- Performance-Optimierung
- oxconfig-Methoden eingefügt

## 2.2.0.1
- fehlerhafte Query-Generierung bei Rename-Updates korrigiert

## 2.2.0.0
- Feature in Updateinstallation: Informationsseite

## 2.1.0.8
- Kommunikation zum Updateserver sehr langsam: behoben

## 2.1.0.7
- Löschen- und Entfern-Methoden eingefügt, Cache-Behandlung korrigiert

...

## 2.0.0.2
- ModCfg-Instanz-Handler angepaßt
- Demoshopmodus anzeigen lassen, wenn Funktionseinschränkungen aktiv sind
- DB-Index-Installation eingefügt
- Lizenz-Aktivierung eingearbeitet

## 2.0.0.1
- falsche Weiterleitung bei automatischer Installation korrigiert

---

# Logging

## 2.4.1.0
- gruppierte Loglevel definiert
- Infomail liefert aufschlussreichere Daten
- Smarty-Fehler können geloged werden
- leere Logs werden nicht geschrieben
- Log-Textfeld auf Typ "Text" vergrößert

## 2.4.0.0
- verwendet automatische Installation

## 2.3.0.2
- Transactionlog neue Methode hinzugefügt

## 2.3.0.1
- Error-Info-Mail korrigiert
- Transaction-Log nutzbar integriert

## 2.3.0.0
- Transaction-Log umgearbeitet

## 2.2.0.0
- Transaction-Log integriert
- Log speichert nun Profil-ID

## 2.1.0.1
- DB-Struktur für bessere Performance verändert
- verwendet zentrale Export-Methoden
- löscht nur Log-Einträge des gewählten Mandanten
- Export ist nach Klassen und Sessions selektierbar
- Exceptions immer anzeigbar (optional)
- Exceptions werden in Log geschrieben

## 2.1.0.0
- Log-Übersicht kann modulspezifisch in andere Erweiterungen integriert werden

## 2.0.0.6
- SQL-Export liefert alle Zeilen
- DB Struktur verändert (auto increment index)

## 2.0.0.5
- Log-Bit-Beschreibung geändert
- oxshopcontrol::start() übergibt komplette Parameterliste

## 2.0.0.4
- Tabellentyp eingefügt
- Level-Benennung geändert

...

## 2.0.0.1
- Testmodus implementiert
- DB-Indizes korrigiert

---

# ClearTmp

## 2.1.0.0
- verwendet "automatische Installation"

## 2.0.0.4
- Methodendeklaration korrigiert
- Templates angepasst

## 2.0.0.3
- Methodendeklaration korrigiert
- Frontend-Clear-TMP eingefügt, kann z.B. Views ohne Adminbereich aktualisieren

## 2.0.0.2
- verwendet registrierte Template anstelle von festen Pfadnamen

## 2.0.0.1
- ModCfg-Instanz-Handler aktualisiert
