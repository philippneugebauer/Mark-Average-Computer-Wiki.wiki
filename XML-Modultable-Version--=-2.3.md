Im Folgenden wird nun die Erstellung einer Modultabellendatei und die verschiedenen Einstellungsmöglichkeiten erläutert. Sie sind mit XML umgesetzt und folgendermaßen strukturiert:

  <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
  <ns2:Degrees xmlns:ns2="http://uniba.de/ppn/rechner">
      <ectsNumbers>6</ectsNumbers>
      <ectsNumbers>10</ectsNumbers>
      <id>131021220</id>
      <kontextStudium>-1</kontextStudium>
      ...
      <name>Ma WI</name>
  </ns2:Degrees>

Als ersten listen die +ectsNumbers+ alle möglichen ECTS-Punkte auf, die ein Modul besitzen kann, während die +id+ für eine generierte Zufallszahl steht, die das Programm automatisch berechnet und keiner Anpassung bedarf.
Das +kontextstudium+ stellt eine Modulgruppe dar, die nicht für die Durchschnittsberechnung herangezogen wird. Falls die Studienordnung eine solche Modulgruppe nicht vorsieht, setzt man den Wert einfach auf +-1+.
Der +name+ dient der einfacheren Unterscheidung und wird später im Menu angezeigt, wenn die Modultabelle geladen ist.

Weiterhin lassen sich Modulgruppen jeweils durch den folgenden Eintrag in beliebiger Anzahl hinzufügen.
+lowerLimit+ stellt dabei die ECTS-Anzahl dar, die mindestens in dieser Modulgruppe erbracht werden muss. Im Gegensatz zu den beiden folgenden Attributen ist das +lowerLimit+ aber nicht verpflichtend und wird benötigt, wenn es Wahlmöglichkeiten bei der Summe der einbringbaren ECTS gibt. +name+ repräsentiert den Namen der Modulgruppe in der Prüfungsordnung und wird zur Assoziation der Module für das Kürzen der ECTS-Punkte in der Modulgruppe benötigt wird. +upperLimit+ drückt schließlich die maximal erbringbaren ECTS in dieser Modulgruppe aus.

    <modulGroups>
        <lowerLimit>24</lowerLimit>
        <name>A1 WI</name>
        <upperLimit>42</upperLimit>
    </modulGroups>

Falls es möglich ist, modulgruppenübergreifend ECTS aufzuteilen, muss außerdem folgendes Konstrukt eingefügt werden:

   <modulGroupsOverallReduce>
        <modulGroupNames>B Profilbildung</modulGroupNames>
        <modulGroupNames>B Profilbildung</modulGroupNames>
        <upperLimit>30</upperLimit>
   </modulGroupsOverallReduce>

+modulGroupNames+ listen dazu die Namen aller Modulgruppen auf, auf die die entsprechende Anzahl an ECTS verteilt werden kann. Die Namen müssen hierbei zwingend mit den Namen aus den +modulGroups+ übereinstimmen! +upperLimit+ stellt dann wiederum die maximale Anzahl an ECTS dar, die in diesen Modulgruppen eingebracht werden kann. Man berechnet es durch den Abzug aller Pflicht-ECTS von den für den Studiengang benötigten ECTS und addiert diese Zahl dann auf die Pflicht-ECTS der betroffenen Modulgruppen.

Der folgenden XML-Beispielcode repräsentiert eine Modultabelle des Studiengangs Master WI an der Universität Bamberg.
Diesen Inhalt kann man als Ausgangsbasis in eine Textdatei kopieren, die man dann durch eine Umbenennung der Dateiendung von von .txt in .xml in ein XML-Dokument transformiert. Nach den benötigten Anpassungen, die in den oberen Absätzen erklärt wurden, startet man das Programm und lädt das XML-Dokument:

  <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
    <ns2:Degrees xmlns:ns2="http://uniba.de/ppn/rechner">
      <ectsNumbers>6</ectsNumbers>
      <ectsNumbers>10</ectsNumbers>
      <ectsNumbers>12</ectsNumbers>
      <ectsNumbers>30</ectsNumbers>
      <ectsNumbers>45</ectsNumbers>
      <id>131021220</id>
      <kontextStudium>-1</kontextStudium>
      <modulGroups>
          <lowerLimit>24</lowerLimit>
          <name>A1 WI</name>
	  <upperLimit>42</upperLimit>
      </modulGroups>
      <modulGroups>
          <lowerLimit>12</lowerLimit>
          <name>A2 AI, Info, BWL</name>
          <upperLimit>30</upperLimit>
      </modulGroups>
      <modulGroups>
          <lowerLimit>3</lowerLimit>
          <name>A3 Seminare</name>
          <upperLimit>6</upperLimit>
      </modulGroups>
      <modulGroups>
          <lowerLimit>27</lowerLimit>
          <name>A4 Masterarbeit</name>
          <upperLimit>30</upperLimit>
      </modulGroups>
      <modulGroupsOverallReduce>
          <modulGroupNames>A1 WI</modulGroupNames>
          <modulGroupNames>A2 AI, Info, BWL</modulGroupNames>
          <upperLimit>54</upperLimit>
      </modulGroupsOverallReduce>
      <modulGroupsOverallReduce>
          <modulGroupNames>A3 Seminare</modulGroupNames>
          <modulGroupNames>A4 Masterarbeit</modulGroupNames>
          <upperLimit>33</upperLimit>
      </modulGroupsOverallReduce>
      <name>Ma WI</name>
</ns2:Degrees>
