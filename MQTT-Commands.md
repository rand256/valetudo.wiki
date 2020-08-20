In Arbeit!

**Topic**: valetudo/rockrobo/command

|Payload   |Beschreibung   |
|---|---|
|start   |Reinigung starten   |
|stop   |Reinigung stoppen   |
|pause   |Reinigung pausieren   |
|locate |Roboter ruft "ich bin hier"|
|return_to_base|Zurück zur Basis|

**Topic**: valetudo/rockrobo/custom_command
|Payload   |Beschreibung   |
|---|---|
|JSON|Raumreinigung für Raum mit Id 16; "Flur" und Raum mit Id 18 starten|
    {
      "command": "segmented_cleanup",
      "segment_ids": [
        16,
        "Flur",
        18
      ],
      "repeats": 1
    }