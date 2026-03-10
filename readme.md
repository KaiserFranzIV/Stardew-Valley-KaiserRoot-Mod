# KaiserRoot Mod

Die **KaiserRoot** Mod erweitert Stardew Valley um die majestätische "Kaiser-Wurzel" und die dazugehörige "Mega Goldene Hacke".

## 🛠️ Features
- **Neue Frucht:** Die "Kaiser-Wurzel" – ein wertvolles Item, das bei Verzehr die Energie vollständig wiederherstellt.
- **Anbaubar:** "Kaiser-Samen" sind bei Pierre im SeedShop erhältlich.
- **Werkzeug:** Die "Mega Goldene Hacke" erlaubt die Bearbeitung eines 7x7 Feldes.

## 📦 Installation
1. Stelle sicher, dass **SMAPI** und **Content Patcher** installiert sind.
2. Lade den `KaiserRoot`-Ordner herunter.
3. Entpacke den `KaiserRoot`-Ordner in `Stardew Valley/Mods`-Ordner.
4. Starte das Spiel über die SMAPI-Konsole.

**ODER**

4. Gehe auf Steam und bei Stardew Valley -> `Eigenschaften`
5. In die Startoptionen folgenden Pfad angeben:
`"C:\Program Files (x86)\Steam\steamapps\common\Stardew Valley\StardewModdingAPI.exe" %command%`

### 👉🏻 Wenn man die Hacke verwenden will muss man in der SMAPI CMD folgenden Befehl eingeben
`player_add "(T)KaiserFranzIV.MegaHoe"`

## ⚙️ Technische Spezifikationen (Für Entwickler)
Die Mod basiert rein auf `Content Patcher` (`EditData` & `Load`) und benötigt keine Abhängigkeiten wie *Json Assets* oder *SpaceCore*. Ausserdem ist die Logik für die Goldene Hacke `Selber geschrieben`. [Siehe Modding Guide](https://stardewvalleywiki.com/Modding:Modder_Guide/Get_Started)

| Item | Preis | Typ | Essbarkeit |
| :--- | :--- | :--- | :--- |
| Kaiser-Wurzel | 10.000g | Basic | 10000 |
| Kaiser-Samen | 100g | Seeds | - |
| Kaiser-Eintopf | 15.000g| Food |  100000 |
| Goldene-Hacke | - | Tool | - |

## ⚠️ Troubleshooting / Häufige Fehler
* **Pflanze nicht pflanzbar?** - Prüfe, ob die ID in `Data/Crops` exakt mit der ID in `Data/Objects` übereinstimmt. 
    - Hinweis: In `Data/Crops` darf die ID **nicht** mit `(O)` beginnen.
* **Textur sieht abgeschnitten aus?**
    - Die Asset-Datei `kaiser_crop.png` muss zwingend ein Raster von **16x32 Pixel** pro Frame einhalten. Abweichungen führen zu Darstellungsfehlern.
* **Änderungen werden nicht übernommen?**
    - Stardew Valley lädt Daten beim Start. Bitte das Spiel nach Bearbeitung der `content.json` immer komplett neu starten.

---
*Erstellt von KaiserFranzIV | Version 1.0.0*