
Eine ausführliche Dokumentation ist als PDF hier auf [github](https://github.com/thgnaedi/DeepRain/blob/master/Docs/Langdokumentation.pdf) zu finden.

you can find our english report as pdf [here](https://github.com/thgnaedi/DeepRain/blob/master/Docs/paper/report.pdf).

Inhalt

1.	Grundlegendes zum Projekt	1
2.	Deep Learning	2
3.	State-of-the-art Wettervorhersage mit Deep Learning	3
4.	Datenanalyse	4
5.	Literaturverzeichnis	5



1.	Grundlegendes zum Projekt


Das Teamprojekt DeepRain bestehend aus fünf Studierenden aus den Masterstudiengängen MSI und BIT startete im Wintersemester 18/19 an der HTWG Konstanz. Das Ziel ist innerhalb eines Jahres einen lauffähigen Algorithmus auf Github (thgnaedi/DeepRain) zur Verfügung zu stellen. Dieser soll mit Hilfe von Deep Learning in der Lage sein, das Wetter in Konstanz, bzw. den Niederschlag im Zeitraum von einer Stunde vorherzusagen. Betreut wird das Projekt während dem Jahr von Prof. Oliver Duerr. 

Eine möglichst korrekte Wettervorhersage hat viele, gut ersichtliche Vorteile. Das fängt bei dem recht alltäglichen Verlassen des Hauses mit- oder eben ohne den Regenschirm an, je nach Wettervorhersage, und dem Vertrauen darauf, dass diese Vorhersage auch stimmt und man nicht nass wird. Vorhersagen mit Deep Learning-Unterstützung finden auch eine sehr wichtige Verwendung in der Katastrophenvorhersage und dem Katastrophenmanagement (Hanif et al. 2019, S. 763). Bei der Energieversorgung spielt es auch eine wichtige Rolle, zum Beispiel bei der Planung der Auslastung von Solar-Panels (Andre Gensler et. al., S. 2). Die Wettervorhersage an sich wird jedoch bisher noch nicht mit Deep Learning-Techniken generiert, dies ist erst ab diesem Jahr bei einigen Anbietern angedacht (Christoph Fröhlich 2019). 

Im Rahmen des Teamprojekts stand zu Beginn ein Eindenken in die Prozesse des Maschine-Learnings an und bereits vorhandene Forschung zu recherchieren. Dann stand erstmal die Datenbeschaffung im Vordergrund und die Qualitätsbewertung der vorhandenen Daten. Später im Projekt ging es dann an die Entwicklung des Algorithmus. Der Verlauf dieser Arbeit lehnt sich diesen auch in Abbildung 1 dargestellten Prozess an. 


2.	Deep Learning


Deep Learning basiert auf der Optimierung von künstlichen neuronalen Netzen (KNN) und ist eine Weiterentwicklung von Maschine Learning (Georgevici und Terblanche 2019, S. 1). Ziel von neuronalen Netzen ist es die Aufgabenlösung in ähnlicher Weise zu ermöglichen wie es im menschlichen Gehirn geschieht. Kern ist hier das “Lernen” und das Lösen von Problemen. Neuronale Netze haben sich vor allem wegen ihrer Fähigkeit der Verarbeitung von ständig wachsenden Datenmengen und -komplexität etabliert (Welsch et al. 2018, S. 373). 


In einem künstlichen neuralen Netzwerk müssen nicht im Vorhinein Vermutungen über Zusammenhänge festgelegt werden sondern diese werden im Lernprozess vom Netz ermittelt (Backhaus et al. 2018, S. 581). Ein Neurales Netz ist so aufgebaut, dass es einen bekannten Input gibt, der dann durch einen Hidden-Layer, das aus Neuronen besteht läuft in dem das Lernen stattfindet und ein Output generiert wird. Hier können einige Variablen, die den Output beeinflussen, festgelegt werden. 


Die Neuronen modifizieren dabei die Daten und leiten diese dann weiter (Welsch et al. 2018, S. 373). Es kann sich auch zwischen einer biologischen oder einer technischen Simulation von Neuronen entschieden werden (Spektrum Verlag 2014). Die technische Simulation wird zur Datenverarbeitung und Mustererkennung meist bevorzugt (Spektrum Verlag 2014). Dieser Zusammenhang wird in Abbildung 2 dargestellt. In dieser Abbildung wird auch ersichtlich, wodurch sich ein Deep Neural Network von einem neuralen Netz unterscheidet. Hier wird gleich mit mehreren Hidden-Layers, die hintereinander liegen gearbeitet. Die Verwendung mehrere Hidden-Layers führt dabei laut Backhaus et al. (2018) zu erfahrungsgemäß korrekteren Lernergebnissen. 
Das „Lernen“ hängt dann vom Grad der Aktivierung der einzelnen Neuronen ab. Dieser wird durch die bisherigen Ergebnisse durch eine ermittelte Gewichtung einzelner Neuronen bestimmt. Diese Gewichtung wird im Verlauf des Lernens im Netz im besten Fall immer mehr optimiert (Backhaus et al. 2018, S. 586).


In unserem Projekt soll mithilfe von neuronalen Netzen das Lernen aus bisherigen Wetterdaten ermöglicht werden, sodass dann eine möglichst korrekte Wettervorhersage durch das Netz für eine Stunde in die Zukunft generiert wird.



3.	State-of-the-art Wettervorhersage mit Deep Learning


Über Deep Learning und auch Machine-Learning, Neuro- und Lingual-Programming findet sich einige Literatur. Jedoch steht die Nutzung zur Wettervorhersage noch am Anfang (Christoph Fröhlich 2019). Dies wird auch dadurch unterstützt, dass auf GitHub zum aktuellen Stand (März 2019) gerade einmal eine Handvoll Repositories zum Thema Deep Learning und Wettervorhersage existiert. 
 Verfahren werden verbessert, die Lernverfahren den Menschlichen Lernen immer ähnlicher, die Entwicklung ist stetig steigend und wie oben erwähnt sind noch viele Bereiche wie u.a. die Wettervorhersage ergründbar (Wick 2017, S. 103). Im Bereich der Wettervorhersage bietet sich in Anlehnung an Abbildung 3 in den meisten Fällen das Supervised Learning, da eine möglichst genaue Vorhersage das Ziel ist. Aber auch das nicht-überwachte Lernen kann interessante Schlüsse zulassen, um eventuell unbekannte Muster zu finden (Welsch et al. 2018, S. 371). 



4.	Datenanalyse


Es wurden im Projekt unterschiedliche Daten auf ihre Quantität, Qualität und Verwendbarkeit untersucht. In diesem Schritt betrifft die Datenqualität erstmal die äußerlichen Merkmale, die tatsächliche Ähnlichkeit und der Vergleich von Regendaten folgt in einem späteren Kapitel. 
Für das Projekt werden zum einen die tatsächlichen Niederschlagsdaten in Konstanz zum späteren Vergleich benötigt, zum anderen Radardaten, beides möglichst in ein bis zehnminütlicher Auflösung und möglichst von aktuell bis einige Jahre in die Vergangenheit reichend. 
Wetterradardaten werden von öffentlichen und privaten Anbietern erhoben und sind in unterschiedlichen Qualitäten und unterschiedlicher Datenmenge verfügbar. Der Email-Verkehr mit Meteogroup, einem privaten Wetterdienstleiter zeigte, dass die Daten der Wetterstationen Konstanz Südkurier und Konstanz Dettingen von uns nicht verwendet werden konnten. Die Daten von Windy sind zwar öffentlich zugänglich, jedoch nicht dowloadbar, welches eine Voraussetzung für verwendete Daten ist. Die Daten die Anbieters Kachelmann sind bis ins Jahr 2015 online verfügbar jedoch müssten hier die Nutzungsrechte eindeutig geklärt werden. 
Die umfangreichsten Radardaten werden von der Deutschen Wetterstation zur Verfügung gestellt, daher wurde sich im Team für die Verwendung dieser Daten entschieden. 

 


5.	Literaturverzeichnis


Andre Gensler et. al.: Deep Learning for Solar Power Forecasting – AnApproach Using Autoencoder andLSTM Neural Networks 2018. Online verfügbar unter https://www.researchgate.net/profile/Andre_Gensler/publication/313590613_Deep_Learning_for_solar_power_forecasting_-_An_approach_using_AutoEncoder_and_LSTM_Neural_Networks/links/5acf275baca2723a3344e0f3/Deep-Learning-for-solar-power-forecasting-An-approach-using-AutoEncoder-and-LSTM-Neural-Networks.pdf, zuletzt geprüft am 10.03.2019.
Backhaus, Klaus; Erichson, Bernd; Plinke, Wulff; Weiber, Rolf (Hg.) (2018): Multivariate Analysemethoden. Eine anwendungsorientierte Einführung. 15., vollständig überarbeitete Auflage. Berlin: Springer Gabler.
Christoph Fröhlich (2019): Sonne, Regen, Schneefall: Warum zeigen alle Wetter-Apps etwas anderes an? Wird es heute nochmal sonnig? Muss ich für den Wochenendtrip einen Regenschirm einpacken? Immer mehr Menschen nutzen Wetter-Apps für die Wettervorhersage. Doch warum spuckt eigentlich jede andere Ergebnisse aus? Stern.de. Online verfügbar unter https://www.stern.de/digital/smartphones/wetter-app--warum-zeigt-eigentlich-jede-eine-andere-vorhersage-an--8153322.html, zuletzt geprüft am 11.03.2019.
Georgevici, Adrian Iustin; Terblanche, Marius (2019): Neural networks and deep learning: a brief introduction. In: Intensive care medicine. DOI: 10.1007/s00134-019-05537-w.
Hanif, Muhammad; Tahir, Muhammad Atif; Rafi, Muhammad; Shaikh, Furqan (2019): Flood Detection Using Social Media Big Data Streams. In: Sherif Sakr und Albert Y. Zomaya (Hg.): Encyclopedia of Big Data Technologies, Bd. 18. Cham: Springer International Publishing, S. 761–771.
Spektrum Verlag (2014): neuronale Netze. Online verfügbar unter https://www.spektrum.de/lexikon/neurowissenschaft/neuronale-netze/8653_data_005, zuletzt aktualisiert am 04.12.2014, zuletzt geprüft am 17.04.2019.
thgnaedi/DeepRain. Online verfügbar unter https://github.com/thgnaedi/DeepRain/tree/master, zuletzt geprüft am 26.04.2019.
Welsch, Andreas; Eitle, Verena; Buxmann, Peter (2018): Maschinelles Lernen. In: HMD 55 (2), S. 366–382. DOI: 10.1365/s40702-018-0404-z.
Wick, Christoph (2017): Deep Learning. In: Informatik Spektrum 40 (1), S. 103–107. DOI: 10.1007/s00287-016-1013-2.
