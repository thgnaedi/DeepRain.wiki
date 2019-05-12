## ToDo:
Training auf echte Bilder
Sigmoid im letzten layer = suboptimal!

# Netzarchitekturen:

Die Radarbilder sind als 2D graustufen Bilder abgespeichert. Für die Verarbeitung solcher Daten eignen sich grundsätzlich Convolution Layer bzw. Netze sehr gut, da diese, im gegensatz zu Fully-Connected layern, Lokale zusammenhänge berücksichtigen können und so hoffentlich eine gute Vorhersage treffen können.

Um unser Ziel, eine kurzzeit Regenvorhersage, erreichen zu können, werden die Daten wie folgt generiert.
Zunächst werden die Radarbilder auf eine für uns sinnvoll scheinende größe Zugeschnitten. Für die ersten versuche wird diese größe 100 x 100 Pixel betragen. Ein solches Bild alleine kann aber noch keine veränderung zeigen, also wie sich die Regenfront verschiebt bzw. woher der Wind kommt. Um auch dieses Verhalten abbilden zu können, werden mehrere Einzelaufnahmen hintereinander geschachtelt. Somit ist wie in untenstehender Abbildung ein verlauf erkennbar. 

![ToDo Bild einfügen](https://upload.wikimedia.org/wikipedia/commons/2/21/OpenGL_Tutorial_TODO.png)

Nach diesem Schritt sind unsere Daten also um eine Dimension gewachsen, die Bisherigen X,Y koordinaten werden um eine Zeitachse erweitert. Diese Struktur kann als dreidimensionaler Tensor (X,Y,T) an ein Neuronales Netz übergeben werden.

## CNN

Im ersten Schritt erstellen wir ein einfaches Convolution Netzwerk, welches als Input fünf Zeitlich versetzte Bilder der größe 100 x 100 als input erhält. Als Label, welches es zu erlernen gilt, wird das zeitlich nächste Bild verwendet. Ein einzelnes Sample besteht für diesen Versuch also aus sechs unterschiedlichen Bildern.
Das erste Netz ist in folgendem [Skript](https://github.com/thgnaedi/DeepRain/blob/CNN_Modeling/NetworkTypes/networkBox.py) in der Methode ```get_simple_net```definiert. Das Netz besteht aus zwei nacheinander folgenden Convolution Layern, welche jeweils mit einem 3x3 Kernel neue Features erzeugen. Zunächst werden die eingehenden fünf Kanäle durch 32 Kernel verarbeitet. die so entstandenen Kanäle, werden anschließend von dem zweiten Convolution Layer in einen Kanal zusammengefasst. Das so entstehende Bild am output des Netzes ist durch die verarbeitung ohne Padding auf eine Größe von 96x96 Pixel geschrumpft. Da ein Schrumpfen der Ausgabe nicht erwünscht ist, dient dieses Netz lediglich dazu, einen ersten Eindruck in die Problemstellung zu erhalten.
Als Fehlerfunktion wird der MSE verwendet. Hierfür wird die Ausgabe zunächst durch eine flatten Operation in einen eindimensionalen Vektor umgewandelt, welcher nun Elementweise durch den MSE mit dem Label verglichen wird.
Zum Lernen dieses "einfachen" Netzes, werden zunächst Syntetische Daten generiert, welche die Komplexität des echten Regenverhaltens deutlich verringern sollen. Durch diese einfachere Komplexität können schneller Ergebnisse erzielt werden, aus welchen sich dann Erfahrungen für die kommende Aufgabe ableiten lassen.
Die Syntetischen Daten beinhalten Nur eine konstante Windstärke in stets die selbe Richtung. Die Regenmengen sind durch zufalls zahlen und anschließendem Gauß-Filter erzeugt und haben ähnlichkeiten zu echten Radarbildern.

Das Netz wird nun über mehrere Epochen auf 2000 unterschiedlichen Sampels Trainiert und anschließend auf ein neu generiertes Sample angewendet. Das so entstehende Ergebnis wird dann mit dem Label verglichen und bewertet.
Untenstehende Abbildung zeigt die Ausgabe des Netzes zu eben diesem neu generierten Sample.

![ToDo Bild einfügen (Label/ausgabe/diff)](https://raw.githubusercontent.com/thgnaedi/DeepRain/CNN_Modeling/Docs/CNN_images/01_CNN_simple.png)

Das Linke Bild zeigt die Ausgabe des Netzes, das Mittlere Bild zeigt das gewünschte Label. Rechts ist der Betrag der Differenz beider Bilder dargestellt.

Das linke Bild weist nur sehr schwache Ausprägungen auf, regenfreie Gebiete gibt es keine. Einzelne starke Merkmale, wie der Helle Punkt im Label oben rechts der mitte, lassen sich in der prediction erahnen, sind aber noch sehr weit von dem Gewünschten Wert entfernt. Dennoch genügt diese sehr schwache Ausgabe als erste Motivation.