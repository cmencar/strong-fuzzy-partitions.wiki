# Strong Fuzzy Partition
Questo lavoro parte dallo studio delle Strong Fuzzy Partition (SFP), un rappresentazione per la discretizzazione di un insieme di valori continui tramite una serie di insiemi fuzzy. In letteratura sono presenti più tipi di SFP, e le più utilizzate sono le SFP triangolari e le SFP trapezoidali. A differenza delle trapezoidali, in una SFP triangolare esiste un solo punto dello spazio in cui le istanze posso avere un grado di appartenenza all'insieme uguale ad 1. In questo studio ci si concentra sullo studio delle SFP trapezoidali.

Uno degli utilizzi più frequenti delle SFP è quello a seguito di una fase di clustering di dati multidimensionali. I punti di separazione fra i cluster sono proiettati sugli assi, dando origine a dei veri e propri tagli dello spazio. A partire da un insieme di tagli, da un valore minimo m e da un valore massimo M per una dimensione dello spazio, è possibile generare una SFP trapezoidale. Una SFP trapezoidale generata da un insieme di tagli è una collezione di insiemi fuzzy trapezoidali, ognuno dei quali interseca i tagli che lo delimitano esattamente a metà (0.5-cuts).

![](https://github.com/cmencar/strong-fuzzy-partitions/blob/master/wiki-img/TSFP.jpeg)

Un fuzzy set trapezoidale è definito come segue

![](https://github.com/cmencar/strong-fuzzy-partitions/blob/master/wiki-img/TSFP-formula.jpeg)

e si può definire ben formato se e solo se ![](http://mathurl.com/ycv37tod.png). Per ogni SFP devono essere rispettati inoltre i seguenti vincoli:

* i vertici a e b di ogni insieme fuzzy devono coincidere con i vertici c e d dell'insieme fuzzy precedente
* i vertici a e b del primo insieme fuzzy devono coincidere con il valore minimo m
* i vertici c e d dell'ultimo insieme fuzzy devono coincidere con il valore massimo M

Dati i valori di minimo e massimo ed un insieme di tagli su una dimensione, non esiste alcun modo per determinare una SFP in maniera univoca. Esistono potenzialmente infiniti modi per determinare una SFP dati i vincoli descritti. 

## Constant Slope
Il Constant Slope è un algoritmo che consente di generare una SFP trapezoidale associata ad una dimensione a partire da un insieme di tagli, da un valore minimo e da un valore massimo. Tutti i trapezi avranno lo stesso slope (in valore assoluto). Dato un insieme di tagli ![cuts](http://mathurl.com/y8bk8qjr.png), un valore minimo m e uno massimo M è possibile generare una SFP a slope constante ![](http://mathurl.com/y8poxdgy.png) tale che per ![](http://mathurl.com/y8mpoqnn.png) si ha:

* ![](http://mathurl.com/ycr97bqb.png)
* ![](http://mathurl.com/y7xyvge2.png)
* ![](http://mathurl.com/ybpyvcu9.png)
* ![](http://mathurl.com/y7m87b4c.png)
* ![](http://mathurl.com/ya249zza.png)

La generazione avviene tramite il seguente algoritmo:
* Calcolare la differenza tra i tagli ![](http://mathurl.com/ybov8a4f.png), assumendo che ![](http://mathurl.com/ydbk4x6h.png) e ![](http://mathurl.com/y8tnjf2n.png)
* Calcolare la più piccola differenza ![](http://mathurl.com/ycgael3b.png)
* Calcolare lo slope positivo ![](http://mathurl.com/ycevbz7q.png)
* Calcolare lo slope negativo ![](http://mathurl.com/y8mmr47t.png)
* Utilizzare gli slope per costruire i fuzzy set

La costruzione dei fuzzy set avviene secondo le seguenti regole:
* ![](http://mathurl.com/ycwagh4c.png)
* ![](http://mathurl.com/y9chxghx.png)
* ![](http://mathurl.com/y7m87b4c.png)
* ![](http://mathurl.com/ya249zza.png)

Come già anticipato, l'algoritmo descritto si occupa di generare una ed una sola SFP in base ai vincoli definiti. In base a ciò è possibile pensare ad un problema di ottimizzazione che, a partire dalla SFP a constant slope, si occupi di determinare nuove SFP per la discretizzazione, che continuino a rispettare i vincoli iniziali.

## Variable fuzzyness
Questo approccio, alternativo al Constant Slope, si basa sull'idea che la confusione di un insieme fuzzy in una partizione dipenda dall'ampiezza dell'intervallo tra due tagli: minore è tale ampiezza, più marcati sono i relativi insiemi fuzzy. L'entropia è la misura più utilizzata per quantificare la confusione.

La procedura per generare insiemi fuzzy trapezoidali è la seguente:
* Per ogni ![](http://mathurl.com/y7xoh5gz.png), si confrontano i valori ![](http://mathurl.com/2ebvdom.png) e ![](http://mathurl.com/yanzy4la.png) e si seleziona il minore (![](http://mathurl.com/y8ragrhe.png) e ![](http://mathurl.com/yctxju8l.png))
* Se ![](http://mathurl.com/yaosycnl.png), la parte _discendente_ dell'insieme fuzzy ![](http://mathurl.com/y9estauv.png) è definita da una funzione di membership più alta al centro di ![](http://mathurl.com/2ebvdom.png) e ha valore 0.5 a ![](http://mathurl.com/yas33me7.png). Ciò richiede ![](http://mathurl.com/ycn22k6m.png) e ![](http://mathurl.com/y83xafsn.png). Di conseguenza, la parte _ascendente_ dell'insieme fuzzy ![](http://mathurl.com/y7v6cn8x.png) è definita come ![](http://mathurl.com/y932vj7g.png) e ![](http://mathurl.com/yaukb2fv.png), rendendo quindi l'insieme ben formato
* Se invece ![](http://mathurl.com/y7aexw3l.png), lo schema è invertito: la parte ascendente di ![](http://mathurl.com/y7v6cn8x.png) è ![](http://mathurl.com/y7aa8vsp.png) e ![](http://mathurl.com/y79hkqbt.png) e quella discendente di ![](http://mathurl.com/y9estauv.png) è ![](http://mathurl.com/ya7oxkga.png) e ![](http://mathurl.com/y7yu2k2p.png)
* Ovviamente, vale sempre ![](http://mathurl.com/ya7aov9s.png) e ![](http://mathurl.com/ybv4kehm.png)

## Core points
Questo approccio, invece, per definire una SFP, sfrutta l'assunzione che in ogni intervallo tra due tagli sia disponibile un insieme di punti ![](http://mathurl.com/yat4yzj6.png) finito e non vuoto, con il vincolo che tali punti devono appartenere al core (l'insieme di tutti gli elementi con appartenenza uguale ad 1) dell'insieme fuzzy corrispondente alla partizione. 

La procedura per generare insiemi fuzzy trapezoidali è simile a quella definita per l'approccio precedente. In particolare, per ogni ![](http://mathurl.com/y9xwhbnr.png) si considerano l'elemento minimo ![](http://mathurl.com/y8bvntju.png) e quello massimo ![](http://mathurl.com/ybemp447.png).
Inoltre, si considera la distanza tra questi punti e i tagli: ![](http://mathurl.com/y8mwqxal.png) e ![](http://mathurl.com/ybzxrqlg.png) per ![](http://mathurl.com/y6uf99jv.png).
Per ogni _i_ si confrontano i valori di ![](http://mathurl.com/ybfsk4lk.png) e ![](http://mathurl.com/y9x32bq4.png):
* se ![](http://mathurl.com/y6u45oe4.png), allora ![](http://mathurl.com/ycb9o6xp.png) e ![](http://mathurl.com/y7xyz5ae.png)
* altrimenti ![](http://mathurl.com/ybwjpuyy.png) e ![](http://mathurl.com/yavkkwzk.png)

## Particle Swarm Optimisation
La _Particle Swarm Optimization_ (PSO) è una tecnica di ottimizzazione per funzioni continue e non lineari che rientra nell'ambito della Swarm Intelligence (SI). La SI è una branca dell'intelligenza artificiale che prende in considerazione lo studio di sistemi organizzati, in cui le azioni intraprese dai singoli componenti dipendono dai comportamenti di tutti gli altri elementi del sistema, dando vita al concetto di intelligenza collettiva. Questi concetti hanno le radici nelle metodologie su cui si basano gli algoritmi genetici e il calcolo evolutivo, in cui l'obiettivo è quello di partire da un insieme di dati (popolazione) e di simularne l'evoluzione nel corso di alcune epoche, con l'obiettivo di migliorare gli elementi della popolazione secondo certe misure prestabilite. Un algoritmo di ottimizzazione fa esattamente la stessa cosa, muovendosi all'interno di uno spazio di ricerca e finchè non si è raggiunta un'istanza che rappresenta un minimo globale per una certa funzione di riferimento, detta funzione di costo o funzione obiettivo.

La PSO è ispirata al volo degli stormi. Uno stormo svolge in maniera concreta il task che si è appena descritto in maniera astratta. Uno stormo che si muove all'interno di uno spazio di ricerca durante una fase di caccia può essere visto come un'istanza multidimensionale dello spazio delle istanze, che cerca di raggiungere nel modo più efficiente possibile la sua destinazione, ad esempio un campo di mais da cui cibarsi. Gli aspetti che portano un singolo componente di uno stormo a modificare la sua traiettoria di volo si basano fortemente sulla distanza inter-individuale con gli altri uccelli, sulla propria esperienza (acquisita durante tutta la fase di volo) e sulla conoscenza condivisa.

Mantenendo la terminologia utilizzata finora per far riferimento alla metafora dello stormo, è possibile spiegare in maniera generale la procedura che lo muove verso il campo di mais. Ogni uccello si muove attraverso lo spazio di ricerca, valutando in ogni momento quanto è distante dalla sua destinazione secondo alcuni parametri. In ogni momento della ricerca, ogni uccello ricorda la miglior posizione all'interno dello spazio da lui visitato, e lo fa sapere a tutti gli altri elementi dello stormo. In questo modo è possibile sfruttare sia la "memoria autobiografica" di ogni uccello sia la "conoscenza condivisa" all'interno dello stormo, in quanto tutti conoscono la miglior posizione trovata da ciascun membro del sistema. Si assuma che gli elementi dello stormo cambino posizione simultaneamente, e si identifichi ogni movimento collettivo con il nome "epoca". Dopo ogni epoca, ogni elemento aggiorna la propria memoria autobiografica e si controlla qual è la miglior posizione trovata nell'epoca corrente. Se la miglior posizione trovata in questa epoca è migliore di quella trovata nell'epoca precedente, si aggiorna la conoscenza condivisa. Nell'epoca successiva, ogni elemento dello stormo attingerà sia alla propria memoria autobiografica sia alla conoscenza condivisa per sapere verso dove indirizzare il volo, e ripeterà il procedimento appena spiegato fino al raggiungere la propria destinazione.

### Formalizzazione del problema in un contesto bidimensionale
Per una prima formalizzazione del problema si considera per semplicità uno spazio bidimensionale.

* Sia _f_ la funzione obiettivo che data una posizione nello spazio di ricerca restituisce un valore numerico per indicare la qualità di tale posizione. Più è basso il valore _v_ di _f(x, y)_, più _(x, y)_ rappresenta una buona soluzione al problema
* Ogni agente memorizza sia il miglior valore in base a f(x, y), sia la posizione (x, y) ad esso associata
* Sia _n_ il numero di agenti all'interno del sistema
* Siano _pbest[]_, _pbestx[]_ e _pbesty[]_ vettore di _n_ posizioni, in cui per _i = 1, 2,..., n_ si ha che _pbest[i]_ è il valore _v_ associato alla miglior posizione mai visitata dal i-esimo agente all'interno dello spazio di ricerca. La posizione associata al valore _v_ è memorizzata in _pbestx[i]_ e _pbesty[i]_. In sintesi _f(pbestx[i], pbesty[i]) = pbest[i]_
* Sia _gbest_ un valore intero compreso fra 1 ed n, che indica la posizione all'interno del vettore pbest in cui si trova il miglior valore trovato in un dato momento dall'intero stormo
* Siano _presentx[]_, _presenty[]_, _vx[]_ e _vy[]_ vettori di _n_ posizioni. In ogni momento, l'i-esimo agente è dotato di una posizione (_presentx[i]_, _presenty[i]_) e di una velocità associata ad ogni dimensione dello spazio. In questo esempio bidimensionale, _vx[i]_ rappresenta la velocità sull'asse _x_ dell'i-esimo agente (se _vx[i]_ > 0 l'agente si sta spostando verso destra, verso sinistra altrimenti) e _vy[i]_ la velocità sull'asse _y_ dell'i-esimo agente (se _vy[i]_ > 0 l'agente si sta spostando verso l'alto, verso il basso altrimenti)

In ogni epoca vanno aggiornati _pbest[]_ e _gbest_ calcolando i nuovi valori dando in input alla funzione obiettivo _f_ la posizione attuale di ogni agente. Dopo questa fase, l'obiettivo è quello di modificare la velocità di ogni agente confrontandone la posizione attuale con _pbest[]_ e _gbest_. Intuitivamente, se _presentx[i]_ > _pbest[i]_, significa che l'obiettivo valutato in base alla memoria autobiografica dell'i-esimo agente si trova alla sinistra dell'agente, e quindi la sua velocità va aggiornata facendole assumere un valore negativo per cambiare direzione. Stessa cosa si può fare tenendo conto della conoscenza condivisa piuttosto che della memoria autobiografica. La stessa valutazione va fatta anche sull'asse y.

Si utilizzano un parametro di sistema e una componente stocastica per determinare quantitativamente la variazione di velocità su ogni dimensione.

Siano:
* _p-increment_ un parametro di sistema per pesare l'incremento di velocità quando si considera la componente locale (_pbest[]_)
* _g-increment_ un parametro di sistema per pesare l'incremento di velocità quando si considera la componente globale (_gbest_)
* _rand()_ la componente stocastica

A questo punto è facile aggiornare la velocità di ogni agente in base all'aspetto di cui si è deciso di tenere conto.

Aspetto locale:
* se _presentx[] > pbestx[]_ allora _vx[] = vx[] - rand() * p-increment_
* se _presentx[] < pbestx[]_ allora _vx[] = vx[] + rand() * p-increment_
* se _presenty[] > pbesty[]_ allora _vy[] = vy[] - rand() * p-increment_
* se _presenty[] < pbesty[]_ allora _vy[] = vy[] + rand() * p-increment_

Aspetto globale:
* sia _g = gbest_
* se _presentx[] > pbestx[g]_ allora _vx[] = vx[] - rand() * g-increment_
* se _presentx[] < pbestx[g]_ allora _vx[] = vx[] + rand() * g-increment_
* se _presenty[] > pbesty[g]_ allora _vy[] = vy[] - rand() * g-increment_
* se _presenty[] < pbesty[g]_ allora _vy[] = vy[] + rand() * g-increment_

### Formalizzazione del problema in un contesto multidimensionale
Estendendo il problema ad un contesto multidimensionale, occorre sostituire ogni vettore con una matrice D x N, dove D sono le dimensioni dello spazio di ricerca ed N è il numero degli agenti. Non occorre più quindi tenere traccia ad esempio dei vettori _vx[]_ e _vy[]_, ma esclusivamente della matrice delle velocità _v[][]_ (lo stesso vale per i vettori _pbestx[]_, _pbesty[]_, _presentx[]_, _presenty[]_.

Nel paragrafo precedente si è visto come è possibile aggiornare i valori relativi ad una dimensione tenendo conto dell'aspetto locale piuttosto che dell'aspetto globale. L'obiettivo è quello di aggiornare la matrice delle velocità tenendo conto sia dell'aspetto locale sia di quello globale.

La matrice è aggiornata sommando le due componenti, come segue:

_v[][] = v[][] +_

_p-increment * rand() * (pbest[][] - present[][]) +_

_g-increment * rand() * (pbest[][g]) - present[][]_

È possibile notare che le disequazioni enunciate alla fine del paragrafo precedente sono state sostituite con una sottrazione più generale, che cattura tutti i casi catturati dalle disequazioni precedenti producendone lo stesso effetto. Alcuni esperimenti presenti in letteratura hanno affermato che i risultati migliori si ottengono settando _p-increment_ e _g-increment_ allo stesso valore. Il valore che porta ai risultati migliori si è visto essere 2. La formula finale per l'aggiornamento della matrice risulta quindi essere la seguente:

_v[][] = v[][] +_

_2 * rand() * (pbest[][] - present[][]) +_

_2 * rand() * (pbest[][g]) - present[][]_

Come in tutti gli algoritmi evolutivi, la procedura iterativa di aggiornamento della matrice continua finchè un criterio di stop non è raggiunto. I criteri di stop che dopo ogni iterazioni vengono valutati sono i seguenti:
* numero massimo di iterazioni raggiunto (stabilito dall'utente)
* il valore della funzione f all'epoca corrente differisce dal valore di f all'epoca precedente sotto una certa soglia