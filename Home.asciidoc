*Notendurchschnittsrechner-Wiki*

Aktuelle Version: 2.0b

Eingesetzte Java-Version: 1.7

*Erstellen eines eigenen Modultabelle:*

Die Modultabellen sind in xml umgesetzt und sehen in der Struktur folgendermassen aus:

  <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
  <ns2:Degrees xmlns:ns2="http://uniba.de/ppn/rechner">
      <id>131021220</id>
      <kontextStudium>-1</kontextStudium>
      ...
      <name>Ma WI</name>
  </ns2:Degrees>

Die +id+ steht hierbei fuer eine generierte Zufallszahl, die das Programm automatisch errechnet, daran muss also nichts geaendert werden.
Das +Kontextstudium+ stellt die Modulgruppe dar, die nicht zum Schnitt zaehlt und unter diesen Namen vermutlich nur an der WIAI-Fakultaet bekannt ist. Falls es so etwas bei dir nicht existiert, setze den Wert einfach auf +-1+.
Der +Name+ ist zur einfacheren Unterscheidung fuer dich und wird dir dann spaeter im Menu angezeigt, wenn diese Modultabelle geladen ist.

Modulgruppen lassen sich einfach durch einen folgenden Eintrag und in beliebiger Anzahl hinzufuegen.
Das erste Item steht fuer den Modulgruppennamen, das Zweite fuer die maximal moegliche Ects-Anzahl in der Modulgruppe und das Dritte fuer die minimal noetige Ects-Anzahl, die aber nicht vorhanden sein muss!

    <modulGroups>
        <item>A1 WI</item>
        <item>42</item>
        <item>24</item>
    </modulGroups>

Falls es moeglich ist, modulgruppenuebergreifend Ects aufzuteilen, muss noch folgendes Konstrukt eingefuegt werden:

   <modulGroupsOverallReduce>
       <item>A3 Seminare</item>
       <item>33</item>
       <item>1</item>
   </modulGroupsOverallReduce>

Dabei steht das erste Item fuer den Namen der Modulgruppe, der mit der Modulgruppe aus modulGroups komplett uebereinstimmen muss, das Zweite fuer die maximal moegliche Ects-Anzahl und das Dritte ist fuer eine moegliche Unterscheidung, wenn man Ects nicht ueber alle Modulgruppen beliebig verteilen kann. Dann muss man verschiedene Zahlen fuer die aufeinanderfolgenden Modulgruppenkuerzungen verwenden.

Als letztes nochmal ein komplettes Beispiel einer Modultabelle (Master WI):

 <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
 <ns2:Degrees xmlns:ns2="http://uniba.de/ppn/rechner">
    <id>131021220</id>
    <kontextStudium>-1</kontextStudium>
    <modulGroups>
        <item>A1 WI</item>
        <item>42</item>
        <item>24</item>
    </modulGroups>
    <modulGroups>
        <item>A2 AI, Info, BWL</item>
        <item>30</item>
        <item>12</item>
    </modulGroups>
    <modulGroups>
        <item>A3 Seminare</item>
        <item>6</item>
    </modulGroups>
    <modulGroups>
        <item>A4 Masterarbeit</item>
        <item>30</item>
    </modulGroups>
    <modulGroupsOverallReduce>
        <item>A1 WI</item>
        <item>54</item>
        <item>0</item>
    </modulGroupsOverallReduce>
    <modulGroupsOverallReduce>
        <item>A2 AI, Info, BWL</item>
        <item>54</item>
        <item>0</item>
    </modulGroupsOverallReduce>
    <name>Ma WI</name>
 </ns2:Degrees>
