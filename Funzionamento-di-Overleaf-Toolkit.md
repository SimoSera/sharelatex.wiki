[Overleaf Toolkit](https://github.com/overleaf/toolkit) è il metodo suggerito per gestire il server overleaf.   
**NB**: questo è stato scritto ad ottobre 2024, quando l'ultima versione di overleaf era la 5.1.1, quindi le informazioni potrebbero non essere accurate per versioni future del toolkit

## Struttura:  
quandro avremo installato il toolkit e di seguito overleaf avremo una directory `overleaf/`, nel mio caso il suo percorso è `/home/<utente>/overleaf/` ma per nuove installazioni dovrebbe essere `/home/<utente>/overleaf-toolkit/`.

All'interno della cartella overleaf è presente la seguente gerarchia:
![image](https://github.com/user-attachments/assets/98926da4-9bb1-43cf-95b0-896330970fec)
* `config/` contiene i file/directory che riguardano le configurazioni:
![image](https://github.com/user-attachments/assets/375874eb-e547-4d7e-8262-c7474165ae13)
    * `overleaf.rc`: contiene le variabili per le configurazioni riguardanti le immagini docker dei container mongo, redis e sharelatex (versione e percorso dell'immagine) e le impostazioni riguardanti nginx (certificati tls e indirizzo ip e altro).
    * `variables.env`: contiene i paramentri per le impostazioni di overleaf (website URL, SMTP, email e altro).
    * `nginx/`: directory contiene le impsotazioni di nginx `nginx.conf` e i certificati TLS.
    * `version`: file contenente un unica riga, una stringa contenente la versione di overleaf attualmente utilizzata.
    * `docker-compose.override.yml`: file in cui si possono specificare delle impostazioni che prevalgono sopra quelle di `docker-compose.yml`. È utile se si vuole ad esempio specificare un container esterno per mongodb.
* `bin/` contiene degli eseguibili, sono dei wrapper per facilitare la gestione e il troubleshooting, tutti gli eseguibili sono da utilizzare come se fossero dei comandi, per eseguirli basta scrivere `sudo bin/<comando>`:
![image](https://github.com/user-attachments/assets/4bbbe4ff-8350-4809-aa00-1d0f626ca4a3)
    * `upgrade`: aggiorna il toolkit e la versione overleaf (prima di utilizzarlo leggi:[updagrade info])
    * `doctor`: mostra lo stato del server facendo vari controlli sul corretto funzionamento, utile durante troubleshooting.
    * `mongo`: permette di eseguire comandi nel container mongo
    * `shell`: apre una shell nel container sharelatex
    * `up`: avvia tutti container necessari, se non si vuole rimanere bloccati nell'output usare `-d` (_detached_) (equivalente a `bin/docker-compose up`)
    * `start`: simile a up ma permette di avviare un servizio alla volta (equivalente a `bin/docker-compose start`)
    * `stop`: senza opzioni ferma tutti i container oppure ferma il container indicato nelle opzioni (equivalente a `bin/docker-compose stop`)
    * `docker-compose`: permette di eseguire comandi docker compose (equivalente `docker compose`) con diversi controlli.
    * `backup-config`: eseguibile che crea un backup dei file di configurazione (la cartella `config/`) in una cartella destinzaione.
    * `error-logs`: mostra i log degli errori dei vari servizi, vedi opzione `--help`.
    * `images`: stampa informazioni sulle immagini docker
    * `rename-*`: questi sono script che sono stati aggiungti in quanto in certe versioni hanno rinominato certi parametri delle configurazioni
    * altri comandi: nella lista non sono presenti tutti i comandi in quanto diventerebbe troppo lunga https://github.com/overleaf/toolkit/tree/master/doc/
* `doc`