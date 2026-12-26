# HA Heatpump Flow Card

Animierte Home-Assistant-Karte für Wärmepumpen – entworfen für die **Daikin Altherma 4 mit ECH₂O-Speicher**, aber mit jeder Wärmepumpe nutzbar.

### Gezeichnete Grafik

![Vorschau](images/preview.png)

### Mit integrierten Daikin-Altherma-4-Grafiken

| | Dunkel | Helles Theme |
|---|---|---|
| **Heizkörper** | ![Heizkörper dunkel](images/altherma-heizkoerper-dunkel.png) | ![Heizkörper hell](images/altherma-heizkoerper-hell.png) |
| **Fußbodenheizung** | ![FBH dunkel](images/altherma-fbh-dunkel.png) | ![FBH hell](images/altherma-fbh-hell.png) |

Oben links: mit Enthärtung und Leckageschutz. Unten rechts: Abtauen aktiv, Absperrventil geschlossen (gelbes Schild).

## Funktionen

- Außengerät mit drehendem Lüfter (Verdichter läuft) und Abtau-Animation (Frost, Eiskristalle, Tropfwasser)
- Umwälzpumpen mit drehendem Laufrad – Geschwindigkeit folgt der Pumpenleistung in %
- Wasserfluss in den Rohren mit einheitlich ausgerichteten Richtungspfeilen, sobald die jeweilige Pumpe läuft
- Innen-/Außentemperatur als Haus-Symbol
- VL/RL-Temperaturen direkt an den Anschlüssen von Heizkörper bzw. FBH
- Optionaler Strang „Enthärtung“ mit Durchfluss, Tagesverbrauch, Härte (Eingang → Weichwasser), Salzreichweite, Status und Leckageschutz-Symbol (grün = ok, gelb = abgesperrt, rot = Leck) – passend zur JUDO-Integration [ha-judo-isoft](https://github.com/mibragri/ha-judo-isoft)
- Sprachen: Deutsch, English, Français, Nederlands, Italiano
- Speicher mit Innengerät, Wärmetauscher-Wendel mit temperaturabhängiger Färbung, senkrechtem Heizstab und Mischer
- Warmwasser mit Zirkulationspumpe, Sollwert, Speicherüberhöhung (leistungsstark)
- Wärmeverteilung wählbar: **Heizkörper**, **Fußbodenheizung**, **beides** (2 Heizkreise mit Pumpe und Mischer) oder **mehrere Heizkreise** (2–4, je Kreis Heizkörper oder FBH)
- Mehrstufiger Heizstab: bis zu 3 Stufen, jede Stufe leuchtet als eigenes Segment, der Chip zeigt z. B. „Heizstab 2/3“
- Pumpen mit Leistung in % und/oder Drehzahl; Speicherpumpe wahlweise statt oder zusätzlich zur Mischerstellung
- Strom, Wärme, COP, Betriebsmodus und SG-Ready in der unteren Leiste
- Alle Datenpunkte im visuellen Editor auswählbar, nicht belegte werden ausgeblendet
- Klick auf einen Wert öffnet den Detail-Dialog der Entität
- Skaliert von der kleinen Karte bis zum Vollbild-Panel

## Darstellung / Hintergrund

Im Editor unter **„Hintergrund“** wählbar – es muss nichts manuell kopiert werden:

| Option | Beschreibung |
|---|---|
| Gezeichnete Grafik | Standard, komplett dynamisch, für jede Wärmepumpe |
| Bild: Daikin Altherma 4 (integriert) | Mitgelieferte Bilder für Heizkörper bzw. Fußbodenheizung. Bei 2 Heizkreisen wird die gezeichnete Grafik verwendet. |
| Eigenes Bild | Im Editor per **Bild hochladen**, **Aus Medien wählen** (mit Suche über alle Bilder in „Meine Medien“ und hochgeladenen Bildern) oder URL eintragen |

Die integrierten Bilder haben einen transparenten Hintergrund und passen sich so dem Dashboard an (mit „Hintergrund vom HA-Theme übernehmen“ auch hellen Themes). Sie enthalten keine Texte, Pumpen oder Fühler – Beschriftungen (in der gewählten Sprache), Pumpen, Temperaturen, Haus-Symbol, Mischer, Enthärtungs-Strang und Zirkulation ergänzt die Karte dynamisch und nur, wenn eine Entität hinterlegt ist.

Darüber liegen die Animationen: Wasserfluss, Lüfter, Abtauen, Verdichter, Heizstab, Pumpen, Speicherfärbung und Wärmeabgabe.

### Positionen für eigene Bilder

„Positionier-Raster anzeigen“ einschalten und unter „Positionen anpassen“ nur die Abweichungen eintragen (Angaben in % von Bildbreite/-höhe):

```yaml
overlay:
  labels:                 # [x, y] oder [x, y, "start"|"end"]
    vl_temp: [23.6, 46.6]
  captions:               # Beschriftungen: primary, primary2, dhw, unit, tank, emitter, softener
    unit: [18.6, 96.8]
  flows:                  # Punkte "x,y x,y ..." entlang des Rohrs
    primary_vl: "29.1,49.5 29.1,26.9 60.4,26.9 60.4,40.7"
  pumps:                  # [x, y, Radius]
    primary: [32.64, 40.09, 1.7]
  house: [3, 13.2]                      # Haus-Symbol links oben
  mixer: [68.6, 47.4]                   # Mischer-Symbol
  softener_pipe: "100,42.45 79.95,42.45 79.95,29.5"
  circ_pipe: "77.6,26.9 77.6,29.5"
  fan: [13.2, 67.1, 6.8, 10.6]          # Mitte x, y, Radius x, Radius y
  frost: "3.4,49.3 37.4,49.8 35.6,82.5 30.3,88.4 4.3,79.3"   # Umriss Außengerät
  compressor: [23.6, 63, 5.7, 18]       # x, y, Breite, Höhe
  tank: [57.5, 58, 12.5, 25]
  heater: [68.6, 59, 68.6, 80]          # Linie x1, y1, x2, y2
  emitters:
    z1: [79, 55, 17.4, 28]
```

Fluss-Schlüssel: `primary_vl`, `primary_rl`, `circ`, `soft`, `z1_vl`, `z1_rl`, `z2_vl`, `z2_rl`. Pumpen: `primary`, `z1`, `z2`, `circ`.

## Installation über den Marketplace

1. In Home Assistant **Einstellungen → Marketplace** öffnen (bis HA 2026.10: HACS)
2. Nach **„HA Heatpump Flow Card“** suchen → **Herunterladen**
3. Browser neu laden (Strg+F5)

<details>
<summary>Falls die Karte (noch) nicht im Katalog auftaucht: als benutzerdefiniertes Repository hinzufügen</summary>

1. Marketplace bzw. HACS öffnen → oben rechts ⋮ → **Benutzerdefinierte Repositories**
2. Repository: `https://github.com/IngoPodolak/heatpump-flow-card`, Typ: **Dashboard**
3. „HA Heatpump Flow Card“ suchen → **Herunterladen**
4. Browser neu laden (Strg+F5)

</details>

## Manuelle Installation

1. Beide Dateien aus `dist/` (`heatpump-flow-card.js` und `heatpump-flow-card-images.js`) nach `/config/www/` kopieren
2. Einstellungen → Dashboards → ⋮ → Ressourcen → `/local/heatpump-flow-card.js` als JavaScript-Modul hinzufügen

## Konfiguration

Karte im Dashboard hinzufügen und nach **„HA Heatpump Flow Card“** suchen – alles weitere im Editor.
Ein vollständiges YAML-Beispiel für die Altherma 4 steht in [`beispiel-konfiguration.yaml`](beispiel-konfiguration.yaml).

| Option | Beschreibung |
|---|---|
| `title` | Titel (optional) |
| `heating_type` | `radiator`, `floor`, `both` oder `multi` (mehrere Heizkreise) |
| `zone_count` | Anzahl Heizkreise bei `multi`: `2`, `3` oder `4` (Standard 3) |
| `language` | `auto` (HA-Sprache), `de`, `en`, `fr`, `nl`, `it` |
| `softener` | `true` = Strang „Enthärtung“ anzeigen |
| `softener_flow` | Aktueller Durchfluss (l/h) |
| `softener_daily` | Tagesverbrauch |
| `softener_hardness`, `softener_input_hardness` | Weichwasser- und Eingangshärte – zusammen als „21 → 6 °dH“ |
| `softener_salt_range` | Salzreichweite (Tage) |
| `softener_status` | Status (z. B. JUDO: `normal`, `regenerating`, `valve locked`, `leakage protection`) |
| `softener_vacation`, `softener_connected` | Urlaubsmodus, Verbindung |
| `leak_alarm`, `leak_valve` | Leckage erkannt (an = Alarm) / Absperrventil offen |
| `background` | `drawn` (Standard), `altherma` (integriertes Bild) oder `custom` |
| `background_image` | Eigenes Bild bei `custom`: Upload, URL oder `media-source://…` |
| `show_grid` | Positionier-Raster im Bild anzeigen |
| `overlay` | Positionen im Bild-Modus anpassen (siehe oben) |
| `theme_background` | `true` = Hintergrund vom HA-Theme statt dunkel |
| `zone1_mixer` | Mischer Speicher im Innengerät (Stellung), beschriftet mit „Speicher“ |
| `dhw_pump_speed` | Speicherpumpe (Leistung oder Drehzahl) – unter „Speicher“, statt oder zusätzlich zur Mischerstellung |
| `bypass_valve` | Zweiter Mischer im Innengerät (Stellung), beschriftet mit „Bypass“ |
| `outdoor_temp`, `indoor_temp` | Außen-/Innentemperatur |
| `indoor_setpoint` | Solltemperatur innen (unter dem Haus) – Sensor, Zahl oder Klima-Entität |
| `compressor` | Verdichter läuft |
| `defrost` | Abtauen aktiv |
| `vl_temp`, `rl_temp` | Vor-/Rücklauf Wärmepumpe |
| `pump`, `pump_speed` | Umwälzpumpe läuft / Leistung in % (oder Drehzahl) |
| `pump_rpm` | Zusätzlicher zweiter Wert, z. B. Drehzahl in U/min |
| `pressure` | Druck im Heizsystem |
| `power`, `heat_power`, `cop`, `mode` | Strom, Wärme, COP, Betriebsmodus |
| `sg_ready` | SG-Ready-Zustand in der unteren Leiste; Stufe 1–4 bzw. `forced_off` / `free_running` / `recommended_on` / `forced_on` wird als Wort angezeigt (Sperre, Normal, Empfehlung, Anlaufbefehl) |
| `dhw_temp`, `dhw_setpoint` | Brauchwasser Ist / Soll |
| `tank_top_temp`, `tank_bottom_temp` | Speicher oben / unten |
| `dhw_active`, `dhw_boost`, `heater_rod`, `circulation` | WW-Bereitung, Überhöhung, Heizstab (Stufe 1), Zirkulation |
| `heater_rod_2`, `heater_rod_3` | Weitere Heizstab-Stufen (optional) – je Stufe ein Segment im Heizstab |
| `zone1_name`, `zone1_vl_temp`, `zone1_rl_temp`, `zone1_pump`, `zone1_pump_speed`, `zone1_pump_rpm` | Heizkreis 1 |
| `zone2_…` bis `zone4_…`, `zoneN_mixer` | Heizkreise 2–4 (bei `both` bzw. `multi`), ab Kreis 2 mit eigenem Mischer |
| `zone1_type` … `zone4_type` | Bei `multi`: `radiator` oder `floor` je Heizkreis |

Ein-/Aus-Datenpunkte akzeptieren `binary_sensor`, `switch`, `input_boolean` oder Zahlen-Sensoren (> 0 = an).
Ist für einen Heizkreis keine Pumpe gewählt, gilt er als aktiv, wenn die Umwälzpumpe läuft und keine Brauchwasserbereitung aktiv ist.

## Designs

Die Karte folgt dem Stil-Umschalter (`hc-style-card`) und lässt sich im Editor einzeln einstellen: Dunkel, Hell, OLED, Smart Mirror, Frosted Glass, Frosted Hell, Liquid Glass, Window Glow (`design:`).
