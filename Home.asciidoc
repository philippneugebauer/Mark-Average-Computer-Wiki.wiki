*Notendurchschnittsrechner-Wiki*

Aktuelle Version: 2.13

[Changelog](https://github.com/flippus/Mark-Average-Computer-Wiki/wiki/Changelog)

Eingesetzte Java-Version: 1.7

Download: https://github.com/flippus/Mark-Average-Computer-Wiki/raw/master/rechner21.jar

*Erstellen einer eigenen Modultabelle:*

Die Modultabellen sind in XML umgesetzt und sind folgendermaßen strukturiert:

  <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
  <ns2:Degrees xmlns:ns2="http://uniba.de/ppn/rechner">
      <id>131021220</id>
      <kontextStudium>-1</kontextStudium>
      ...
      <name>Ma WI</name>
  </ns2:Degrees>

Die +id+ steht hierbei für eine generierte Zufallszahl, die das Programm automatisch errechnet. Daran muss nichts geändert werden.
Das +Kontextstudium+ stellt die Modulgruppe dar, die nicht zum Schnitt zählt und unter diesen Namen vermutlich nur an der WIAI-Fakultät bekannt ist. Falls es so etwas nicht existiert, setzt man den Wert einfach auf +-1+.
Der +Name+ ist zur einfacheren Unterscheidung und wird später im Menu angezeigt, wenn die Modultabelle geladen ist.

Modulgruppen lassen sich einfach durch einen folgenden Eintrag und in beliebiger Anzahl hinzufügen.
Das erste Item steht für den Modulgruppennamen, das Zweite für die maximal mögliche ECTS-Anzahl in der Modulgruppe und das Dritte für die minimal nötige ECTS-Anzahl, die aber nicht vorhanden sein muss!

    <modulGroups>
        <item>A1 WI</item>
        <item>42</item>
        <item>24</item>
    </modulGroups>

Falls es möglich ist, modulgruppenübergreifend ECTS aufzuteilen, muss noch folgendes Konstrukt eingefügt werden:

   <modulGroupsOverallReduce>
       <item>A3 Seminare</item>
       <item>33</item>
       <item>1</item>
   </modulGroupsOverallReduce>

Dabei steht das erste Item für den Namen der Modulgruppe, der mit der Modulgruppe aus modulGroups komplett übereinstimmen muss. Das Zweite für die maximal mögliche ECTS-Anzahl. Das Dritte ist für eine mögliche Unterscheidung, wenn man ECTS nicht über alle Modulgruppen beliebig verteilen kann. Dann muss man verschiedene Zahlen für die aufeinanderfolgenden Modulgruppenkürzungen verwenden.

Als letztes ein komplettes Beispiel einer Modultabelle (Master WI).
Diesen Inhalt kopiert man in eine Textdatei und benennt die Endung von .txt in .xml um, danach muss nur noch das Programm gestartet und die XML-Datei geladen werden:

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