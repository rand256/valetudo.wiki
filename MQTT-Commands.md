In Arbeit!

## **Topic**: valetudo/rockrobo/command

|Payload   |Beschreibung   |
|---|---|
|start   |Reinigung starten   |
|stop   |Reinigung stoppen   |
|pause   |Reinigung pausieren   |
|locate |Roboter ruft "ich bin hier"|
|return_to_base|Zurück zur Basis|
|return_home|Zurück zur Basis|
|battery|Batteriestatus anfordern|
|status|Status anfordern|
|clean_spot|Spotreinigung an aktueller Stelle starten (nicht in Basis möglich)|
|fan_speed|Saugstärke einstellen|


## **Topic**: valetudo/rockrobo/set_fan_speed

|Payload   |Beschreibung   |
|---|---|
|min |Minimal|
|medium | Mittel |
|high| Hoch |
|max|Maximum|
|mop|minimalste Saugleistung zum Wischen|


## **Topic**: valetudo/rockrobo/custom_command

Payload als JSON:

### Raumreinigung 

für Raum mit Id 16; "Flur" und Raum mit Id 18 starten

    {
      "command": "segmented_cleanup",
      "segment_ids": [
        16,
        "Flur",
        18
      ],
      "repeats": 1
    }

### Karte laden

    {
	"command": "load_map",
	"name": "Floor1"
    }