---
title: Systemanforderungen
---

* PHP Version
    * 8.x
* PHP Decoder
    * installierter SourceGuardian Loader (PHP ab 8.0)
* Shopeditionen
    * OXID eShop Community Edition (CE)
    * OXID eShop Professional Edition (PE)
    * OXID eShop Enterprise Edition (EE)
    * OXID eShop B2B Edition
* Shopversionen
    * OXID eShop in Compilation Version 
        * 7.0.x
        * 7.1.x
        * 7.2.x
        * 7.3.x
        * 7.4.x
        * 7.5.x
        * 7.6.x
* Templaterenderer und Themes
    * Smarty-Templates
      * admin
    * Twig-Templates
      * admin
* Installation via [Composer](https://getcomposer.org)
* PHP-Bibliothek "OpenSSL"
* PHP-Bibliothek "mbString"
* PHP-Bibliothek "iconv"

Beachten Sie, dass die Ihnen vorliegende Modulversion entsprechend für Ihre genutzte PHP-Version sowie dem auf Ihrem Server vorhandenen Decoder kompatibel ist. Im Zweifelsfall kontaktieren Sie uns und nennen den für Ihren Shop genutzten Decoder und die PHP-Version.

## Verwendung mit der OPcache-Erweiterung

Im Zusammenspiel mit der OPcache-Erweiterung beobachteten wir in der Vergangenheit ungewöhnliche Verhaltensweisen unseres Moduls. Daher empfehlen wir folgende Anpassung:

* deaktivieren Sie in den `opcache.optimization_level`-Einstellungen mit Bit 5 die Control flow graph optimization (Standard in PHP 8 mit deaktiviertem Bit: 0x7FFEBFEF) oder
* deaktivieren Sie die OPcache-Erweiterung komplett

## Auffälligkeiten mit dem benötigten SourceGuardian Loader

Der genannte Loader kann unter Umständen Konflikte mit folgenden PHP-Erweiterungen auslösen:
* XDebug > gleichzeitiger Betrieb beider Extensions ist unseres Wissens nach nicht möglich
* Tideways > setzen Sie die Einstellung `tideways.features.observer=0` in der php.ini

Prüfen Sie bitte, ob die genannten Erweiterungen benötigt werden und deaktivieren Sie diese gegebenenfalls.