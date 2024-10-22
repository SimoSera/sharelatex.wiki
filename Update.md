# Aggiornamento con bin/upgrade
Il toolkit fornisce un eseguibile per aggiornare `bin/upgrade`.  
Questo comando per prima cosa cerca eventuali aggiornamenti del toolkit e poi eventuali aggiornamenti di Overleaf ma bisogna fare molta attenzione nell'usarlo, leggi i paragrafi seguenti.

# Aggiornamento Toolkit: 
Il toolkit in generale può essere aggiornato senza problemi dato che la versione del toolkit è separata riseptto a Overleaf, come scritto nella [documentazione upgrade](https://github.com/overleaf/toolkit/blob/master/doc/upgrading.md).

Consiglio comunque di eseguire un backup dei file di configurazione in quanto non fa mai male.  
Questo può essere fatto eseguendo il comando `sudo bin/backup-config ../<backup folder>/<backup file name>`.
Per risparmiare spazio si può usare l'opzione `-m` che supporta tar/zip/copy(default), per più informazioni usa `sudo bin/backup-config --help`.

# Aggiornamento Overleaf:

Dopo aver aggiornato il toolkit verrà chiesto anche se si vuole aggiornare la versione di Overleaf.
Questo passaggio può sembrare semplice a prima vista ma spesso per fare un aggiornamento da una versione ad un altra bisogna fare molti step nel mezzo; infatti se proviamo ad aggiornare partendo dalla versione 3.*.* o 4.*.* ci uscirà un warning che ci avverte di leggere le release notes prima di aggiornare in quanto potrebbero essere necessari altri passaggi.

Mi raccomando **NON** ignorare il warning, leggendo le [release notes](https://github.com/overleaf/overleaf/wiki#release-notes) si può capire facilmente che saranno di sicuro necessari altri passaggi.

In generale la regola da seguire è quelle che se stai aggiornando da una versione N.* a una versione N.* probabilmente non è un problema, ma se si prova ad aggiornare a una versione N.*.* a una N+1.*.* (major release) molto probabilmente sono necessari altri passaggi.

In ogni caso prima di fare un aggiornamento è necessario fare un Backup completo, segui la [guida Backup](https://github.com/SimoSera/sharelatex/wiki/Eseguire-Backup).   

Una volta eseguito il backup e letto le release notes si può procedere con l'aggiornamento facendo tutti i salti di versione necessari e nel contempo eseguendo i passaggi necessari.    
Per passare a una versione specifica è sufficente modificare il file `config/version` inserendo la versione a cui vogliamo aggiornare e poi avviare i servizi eseguendo `sudo bin/up`. Si avvierà un download e alla fine si avvieranno i servizi e potremo controllare da qua se tutto sta funzionando correttamente e testare anche dal sito web.    
In caso ci siano errori e desideriamo tornare alla versione precedente dovremo eseguire un'operazione di restore come indicato nella [guida restore].   
Se si riscontra un errore in cui l'aggiornamento sembra interrompersi e poi nei sucessivi tentativi di avvio si riscontrano errori suggerisco di controllare se lo spazio su disco è sufficente e in caso in cui serva spazio si può o espandere oppure (anche se lo sconsiglio per motivazioni di backup) si possono cancellare i vecchi container docker delle versioni precedenti utilizzando il comando `docker prune`, cerca informazioni online.

Per vedere un esempio di processo di update puoi leggere il [processo update].    
Come già detto per aggiornare Overleaf potrebbero essere necessari altri passaggi, questi sono descritti nelle sezioni sottostanti.


# Aggiornamento MongoDB:
Le istruzioni per eseguire l'aggiornamento di MongoDB posso essere trovate in [Updating Mongo version](https://github.com/overleaf/overleaf/wiki/Updating-Mongo-version).    
È sempre suggerito eseguire un backup del database in quanto in caso di problemi durante l'aggiornamento i dati potrebbero danneggiarsi.    





