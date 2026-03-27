# Datameister Blender MCP — Matthew Samuel

Sollicitatieproject voor Datameister. Dit project toont aan hoe je een AI-agent (Claude) via een **Model Context Protocol (MCP)** laat samenwerken met Blender om een 3D-pokerruimte te genereren — volledig via prompts in natuurlijke taal, zonder handmatig te modelleren.

---

## Wat is dit project?

Het originele Blender MCP-project (open source, door Siddharth Ahuja) maakt het mogelijk om vanuit Claude code te schrijven die Blender bestuurt. Ik heb dit project als basis genomen, een aantal kritieke tekortkomingen geïdentificeerd, en deze opgelost in een verbeterde versie.

Het eindresultaat: een 3D-pokerruimte gegenereerd door Claude in Blender, via mijn aangepaste MCP-addon.

---

## Bestanden

| Bestand | Beschrijving |
|---|---|
| `mcpOriginal.py` | De originele Blender MCP-addon (open source, v1.2) |
| `mcpUpdated.py` | Mijn verbeterde versie van de addon (v1.3) met state-aware reasoning |
| `datameister.blend` | Het Blender-projectbestand met de gegenereerde 3D-pokerruimte |
| `datameister.blend1` | Automatisch backup-bestand van Blender (zelfde inhoud) |
| `rapport.html` | Interactief rapport met uitleg over wat ik gedaan heb en waarom |
| `pre_update_pokerroom.png` | Screenshot van de pokerruimte vóór de verbeteringen |
| `post_update_pokerroom.png` | Screenshot van de pokerruimte ná de verbeteringen |
| `claude_post_update.png` | Screenshot van Claude's werkproces met de verbeterde MCP |
| `inspiratie_room_blog.png` | Inspiratiefoto die als referentie gebruikt werd |
| `Screenshot 2026-03-27 at 05.34.52.png` | Werkscherm screenshot |

---

## Hoe werkt de MCP?

```
Prompt (natuurlijke taal)
    → Claude genereert bpy Python-code
        → MCP (TCP-server in Blender) voert de code uit
            → Blender past de scene aan
                → Feedback (stdout + screenshot) terug naar Claude
```

De addon draait als Blender-plugin en luistert op poort `9876`. Elke tool call — zoals `execute_code`, `get_scene_info`, of het downloaden van een 3D-asset — komt binnen als JSON en wordt uitgevoerd zonder handmatige tussenkomst.

---

## Wat heb ik verbeterd? (`mcpOriginal.py` → `mcpUpdated.py`)

Het origineel werkte op basis van "blind execution": Claude voerde code uit en kon enkel via een screenshot zien wat er veranderd was. Dat leidt tot plaatsingsfouten die moeilijk te debuggen zijn.

Ik heb **3 gerichte verbeteringen** aangebracht:

### 1. `get_scene_info` — Uitgebreide scene-data

| | Origineel | Bijgewerkt |
|---|---|---|
| Aantal objecten | Max 10 | Alle objecten (geen limiet) |
| Data per object | Alleen `location` | `location`, `rotation_euler`, `scale`, `visible`, `parent` |
| Bounding boxes | Nee | Ja — `bbox_min`, `bbox_max`, `dimensions` in meters (world-space) |

### 2. `execute_code` — Automatische scene delta

Na elke code-uitvoering krijgt Claude nu een `scene_delta` terug:

```json
{
  "executed": true,
  "result": "Spelers geplaatst",
  "scene_delta": {
    "added":   ["P0_torso", "P0_hoofd", ...],
    "removed": [],
    "moved":   ["Stoel0_zit"],
    "total_objects": 187
  }
}
```

Claude weet nu exact wat er veranderd is, zonder een screenshot te hoeven analyseren. Ook werd `mathutils` toegevoegd aan de exec-namespace (ontbrak in het origineel, wat crashes veroorzaakte bij vector math).

### 3. `smart_camera_frame` — Nieuw MCP-commando

In het origineel kon de AI de viewport-camera niet sturen. Na een plaatsing toonde de screenshot altijd het oude camerastandpunt. Met `smart_camera_frame` kan Claude de camera automatisch richten op de geselecteerde objecten — de volgende screenshot toont altijd wat relevant is.

---

## Rapport bekijken

Open `rapport.html` in een browser voor een interactief overzicht met:
- Uitleg over de originele MCP-werking
- Een gedetailleerde diff van alle wijzigingen
- Voor/na vergelijking van Claude's feedback
- Screenshots van het eindresultaat

---

## Gemaakt door

**Matthew Samuel** — Sollicitatie Datameister, maart 2026
