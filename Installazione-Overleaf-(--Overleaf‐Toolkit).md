# Guida all'installazione di Overleaf usando Overleaf-Toolkit   
È disponibile anche una [Guida ufficiale](https://github.com/overleaf/toolkit/blob/master/doc/quick-start-guide.md).  

## Installazione Dependencies
Le dependencies sono solo docker e bash. Bash dovrebbe essere già presente se state usando Ubuntu server. Per instalalre docker si deve eseguire il comando        
`$ sudo apt install docker`

## Installazione toolkit:
Per scaricare il toolkit è sufficente seguire questo comando che sscarica il toolkit da github:   
`git clone https://github.com/overleaf/toolkit.git ./overleaf-toolkit`    
Poi sarà necessario creare la configurazione di base con il comando:    
`bin/init`

## Cambiare configurazione:
Sarà necessario inserire le proprie impostazioni in base alle proprie necessità modificando i file contenuti in `config/`, per informazioni aggiuntive leggi [Struttura Toolkit](https://github.com/SimoSera/sharelatex/wiki/Funzionamento-di-Overleaf-Toolkit#struttura).

## Avviare Overleaf:
Per avviare tutti i servizi utilizzare il comando:    
`sudo bin/up`   
Questo comando avvierà i servizi in modalità "verbose", se desideri avviare in background aggiungi l'opzione `-d`.