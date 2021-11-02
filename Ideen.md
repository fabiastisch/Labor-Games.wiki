# Dungeon

## Dungeon Generierung
je nach Resistenzen, andere Gegener, andere Fallen, andere Dungeonfarben

## Bossräume
- Unterschiedliche räume, rund, eckig, länglich gezogen 

## Würfel
Spieler würfelt ein Würfel beim Betreten eines Dungeons (oder Ebene)
- Würfel ändert Schwierigkeit
- Würfel startet Zufallsereignisse (mehr gold, mehr exp, mehr Fallen etc.)

## Pre-Dungeon Modifier
- Größerer Dungeon
- Mehr/Weniger Gegner
- Mehr/Weniger Fallen
- Gegner HP
- Schadenmodifier

## Quest Traps mit Loot oder Secret Room

- Temporäre Buffs (Exp multi, hp gen, dmg multi, etc.)
- Static Buffs (Cash, Exp)
- Town NPC / Klassen freischalten
### Items
- Item / Item-Shards (x Shard geben (random) Item)
- Item Verbesserungen

# Charakter
## Charaktersheet
- Die 8 Passives
- 4 ActiveSlots
- 4 PassiveSlots
- 3 HiddenPassiveSlots
- 2 HiddenActiveSlots
- 1 CharakterName
- Charakter Bild ? 
- Das Level System für die Passives (Radar Chart 1)
- Das Resistenzen Radar Chart
  - Mit den 5 Schadens Typen, 100 ist Max Wert 
  - Wenn man einen Wert auf 100 hat und diesen nicht Einlockt, dann geht dieser beim Leveln von anderen Resistenzen zurück
  - Immer der Höchste wert geht zurück, wenn die Maximale Punktzahl von 100 Erreicht wurde
  - Falls kein Wert zurück gehen kann und 100 Punkte erreicht sind, können keine Weiteren Resistenzpunkten erzeugt werden
- Genaue Stats wie Leben, Stärke .... also nicht wie beim LevelChart der Passiven

## Stats die für den Charakter verwendet werden
- HP
- Stärke
- Magie
- Mana (nicht sicher)
- Ausdauer (nicht sicher)
- Movementspeed
- Charisma

## Schadensreduktionen
- Total Damage Reduction
- Armor
- Magic Resist
- Resistenzen
  - Giftresistenz
  - Blitz resistenz
  - Frostresistenz
  - Feuerresistenz
  - Schattenresistenz  

## Schadens und Stat Verwertung
- Schaden (Basisstärke * (1 + Prozentstats) + Bonus)
- Hp (80 Hp / Stufe)
- Stärke (5/ Stufe)
- Abillity (5/ Stufe)
- Movementspeed (.05/ Stufe)
- Charsima (5/ Stufe)
- Jede Klasse Startet mit gewissen Werten, abhängig von der Klasse bei 2 bekommt man jeweils die Hälfte ansonsten volle Stats)
- Fähigkeiten haben jeweils Scaling mit allen Stats (Zauber 1.0 mit Abillity oder Stärke, 0.02 Charisma, 0.02 Movementspeed)
- Charisma sorgt neben bei dafür, dass man im Shop billiger Items bekommt. (Vielleicht auch etwas Debuff Resistenz)  

## Debuff Ideen
- Überrumpelt, Gegner ist Langsamer und greift langsamer an
- Charmed, Man greift Verbündete an
- Stunned, man kann sich nicht bewegen und nicht angreifen
- Geschwächt, man macht weniger Schaden
- Angeschlagen, man bekommt mehr Schaden
- Geslowed, man bewegt sich langsamer
- Vergifted, schaden über Zeit
- Frierend, wie Geslowed blos auch mit der Angriffsgeschwindigkeit
- Entwaffnet, man kann nicht Angreifen
- Exposed, die Critrate gegen dich ist Erhöht
- Verdammt, Kritischer Schaden ist um 50% erhöht gegen Dich

## Waffen und Ausrüstungen (Temporär, verliert man nach dem Run)
- Waffen beeinflussen Skills
- Waffen & Ausrüstung austauschbar
- Schaden- und Resistent typen
  - Physischen 
  - Magischen 
  - Blitz
  - Frost
  - Feuer
  - Schatten
- Seltenheitsgrad für Waffen & Ausrüstungen
  - Schlecht (Basestats * 0.5)
  - Gewöhnlich(Basestats * 1)
  - Außergewöhnlich (Basestats * 1.5)
  - Mystisch (Basestats * 2)
  - Legendär (Basestats * 2.5)

## Waffen & Ausrüstungseffekte
Effekte welche von dem Seltenheitsgrad sowie dem Elementtyp des Gegenstandes abhängt.
