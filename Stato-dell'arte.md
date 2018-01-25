# Strong Fuzzy Partition
Questo lavoro parte dallo studio delle Strong Fuzzy Partition (SFP), un rappresentazione per la discretizzazione di un insieme di valori continui tramite un serie di insiemi fuzzy. In letteratura sono presenti più tipi di SFP, e le più utilizzate sono le SFP triangolari e le SFP trapezoidali. La differenza fondamentale fra questi due tipi di SFP sta nel fatto che in una SFP triangolare esiste un solo punto dello spazio in cui le istanze posso avere un grado di appartenenza all'insieme uguale ad 1. In questo studio ci si concentra sullo studio delle SFP trapezoidali.

Uno degli utilizzi più frequenti delle SFP è quello di utilizzarle in seguito ad una fase di clustering di dati multidimensionali. I punti di separazione fra i cluster sono proiettati sugli assi, dando origine a dei veri e propri tagli dello spazio. A partire da un insieme di tagli, da un valore minimo m e da un valore massimo M per una dimensione dello spazio è possibile generare una SFP trapezoidale. Una SFP trapezoidale generata da un insieme di tagli è una collezione di insiemi fuzzy trapezoidali, ognuno dei quali interseca i tagli che lo delimitano esattamente a metà (0.5-cuts).

![](https://github.com/cmencar/strong-fuzzy-partitions/blob/master/wiki-img/TSFP.jpeg)

Un fuzzy set trapezoidale è definito come segue

![](https://github.com/cmencar/strong-fuzzy-partitions/blob/master/wiki-img/TSFP-formula.jpeg)

ed si può definire ben formato se e solo se ![](http://mathurl.com/ycv37tod.png). Per ogni SFP devono essere rispettati inoltre i seguenti vincoli:

* i vertici a e b di ogni insieme fuzzy devono coincidere con i vertici c e d dell'insieme fuzzy precedente
* i vertici a e b del primo insieme fuzzy devono coincidere con il valore minimo m
* i vertici c e d dell'ultimo insieme fuzzy devono coincidere con il valore massimo M

Dati i valori di minimo e massimo e un insieme di tagli su una dimensione, non esiste alcun modo per determinare una SFP in maniera univoca. Esistono potenzialmente infiniti modi per determinare una SFP dati i vincoli descritti. La sezione successiva illustra un algoritmo per la generazione di una SFP su una dimensione, a partire da un insieme di tagli, un valore minimo e un valore massimo.

# Constant Slope
Il Constant Slope è un algoritmo che consente di generare una SFP trapezoidale associata ad una dimensione, a partire da un insieme di tagli, da un valore minimo e da un valore massimo. Tutti i trapezi avranno lo stesso slope (in valore assoluto). Dato un insieme di tagli ![cuts](http://mathurl.com/y8bk8qjr.png), un valore minimo m e uno massimo M è possibile generare una SFP a slope constante ![](http://mathurl.com/y8poxdgy.png) tale che per ![](http://mathurl.com/y8mpoqnn.png) si ha:

* ![](http://mathurl.com/ycr97bqb.png)
* ![](http://mathurl.com/y7xyvge2.png)
* ![](http://mathurl.com/ybpyvcu9.png)
* ![](http://mathurl.com/y7m87b4c.png)
* ![](http://mathurl.com/ya249zza.png)

La generazione avviene tramite il seguente algoritmo:

* Calcolare la differenza fra i tagli  assumendo che t0 e tn1
Calcolare la più piccola differenza minD
Calcolare lo slope positivo slope
Calcolare lo slope negativo negslope
Utilizzare gli slope per costruire i fuzzy set
La costruzione dei fuzzy set avviene secondo le seguenti regole:

rule1
rule2
rule3
rule4
Come già anticipato, l'algoritmo descritto si occupa di generare una e una sola SFP in base ai vincoli definiti. In base a ciò è possibile pensare ad un problema di ottimizzazione che, a partire dalla SFP a constant slope, si occupi di determinare nuove SFP per la discretizzazione, che continuino a rispettare i vincoli iniziali. La sezione precedente illustra l'algoritmo utilizzato per l'ottimizzazione.