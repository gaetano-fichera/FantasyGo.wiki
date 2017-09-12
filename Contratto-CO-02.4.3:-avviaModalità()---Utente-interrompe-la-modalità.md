


  
    
**Contratto CO/02.4.3**: avviaModalità() - Utente interrompe la modalità    
**Operazione**: avviaModalità()    
**Riferimenti**: **Caso d’Uso**: UC/02 ModalitàNearPvE    
**Pre-Condizioni**: Un'istanza di regoleDiSoddisfazione è stata creata;    
Gli attributi di regoleDiSoddisfazione sono stati inizializzati.    
L'Utente esprime la volontà di avviare la ModalitàNearPvE nella zona in cui si trova     
**Post-Condizioni**: Chiedere al MGiocatore la sua posizione     
Istanziare un oggetto della classe MZonaDiCaccia in base alla posizione acquisita dal MGiocatore (ZonaDiCaccia si preoccuperà di istanziare i mostri ad essa relativa)     
Prelevare un mostro casuale dall'oggetto MZonaDiCaccia      
Prelevare MPersonaggio dall'oggetto MGiocatore      
Istanziare un oggetto della classe MBattaglia      
Avviare il caso d'uso elaboraBattaglia iterativamente finchè non vengano soddisfatte le Regole di Soddisfazione, ad ogni fine elaboraBattaglia MZonaDiCaccia verrà aggiornata in base alla posizione corrente del giocatore se questa è variata     
L'Utente esprime la volontà di voler interrompere la Modalità. La Modalità NearPvE eseguirà il suo metodo terminaModalità()

 
 
 
 