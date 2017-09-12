
**UC/01 Elabora Modalità Near PvE **
     
**Portata**: Applicazione Fantasy Go    
**Livello**: Obiettivo Giocatore    
**Attore Primario**: Giocatore     
**Parti Interessate e interessi**: **Giocatore**: Trovare i mostri nella zona di caccia in cui si trova. Calcolo rapido e preciso dei danni inflitti e subiti durante ogni Battaglia, poiché ogni eventuale vittoria permette al proprio Personaggio di ottenere un bottino.    
**Pre-Condizioni**: Il Giocatore si trova in una zona di caccia.    
**Post-Condizioni**: La Modalità Near PvE terminano. Il Personaggio raccoglie tutti i bottini ottenuti dalla eventuale vittoria di ogni Battaglia.     
                                                **Flusso Principale**: 
**Azione dell’attore **                                     **Responsabilità del Sistema**
1. Il Giocatore arriva nella zona di caccia.    
2. Il Giocatore seleziona la modalità Near PvE.      
3. Il Giocatore imposta le regole di soddisfazione.      
4. Il Giocatore avvia la modalità Near PvE.      
                                                              5. Il Sistema ricerca un mostro nella zona di 
                                                                 caccia che appartenga allo stesso livello del     
                                                                 Personaggio del Giocatore.    
                                                              6. include(Elabora Battaglia)    
                                                              7. Il Sistema calcola il bottino.                             
                                                              Il Sistema ripete i passi 5-6-7 finché:    
                                                              - non sono soddisfatte le regole di soddisfazione;     
                                                              - a. il Personaggio non perde una Battaglia;    
                                                              - b. il Giocatore non interrompe la Modalità.    
                                                              8. Il Sistema riscontra che il Personaggio ha 
                                                                 vinto tutte le Battaglie e sono state 
                                                                 sodddisfatte le regole di soddisfazione.    
                                                              9. Il Sistema rende disponibili al Personaggio 
                                                                 tutti i bottini ottenuti.    
                                                              10. Il Sistema restituisce il Personaggio 
                                                                  Giocatore. 
                                                              11. Il Sistema avvisa il Giocatore del successo 
                                                                  delle Battaglie.     
                                                              12. Il Sistema termina la modalità Near PvE.    
13. Il Giocatore può accedere al proprio Personaggio 
ed ai bottini da esso ottenuti.
 
 