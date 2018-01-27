# Progettazione
In questa sezione sono descritte le scelte effettuate per risolvere il problema. Il modulo per la classificazione è stato creato in modo tale da poter interagire correttamente con il sistema esistente ma anche indipendentemente da esso. Al problema alla base di questo lavoro si è aggiunto anche quello di dover ottenere i punti dello spazio, il dataset, attraverso file. Per questo motivo, i problemi da risolvere sono i seguenti:
* creazione di un modulo di importazione di un dataset, con un formato ben preciso
* definizione di una funzione di costo che classifichi un dataset, in base all'appartenenza di ogni punto con un fuzzy set trapezoidale per la fase di ottimizzazione

I moduli in questione sono stati integrati con il sistema, la cui esecuzione principale è centralizzata in un modulo main, che ha il compito di utilizzare i moduli per risolvere ogni sotto problema e di comporre una pipeline coerente con gli obiettivi di questo studio. 

Prima di entare nel dettaglio della descrizione di ogni soluzione, è mostrato un diagramma delle componenti che descrive in maniera astratta la struttura del progetto e uno di sequenza che descrive l'interazione fra i moduli progettati, aggiornati. 