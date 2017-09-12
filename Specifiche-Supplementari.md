**1.	Introduzione**
Questo Documento contiene i requisiti di Fantasy Go non descritte nei casi d’uso

**2.	Funzionalità**

**2.1	Sicurezza **

L’utilizzo del gioco prevede la registrazione e l’autenticazione.

**2.2	Usabilità**

Il Sistema deve prevedere una facilità di utilizzo molto alta in quanto gli utenti sono sollevati dai problemi di implementazioni della logica dei personaggi, del combattimento, della mappa e del bottino.

**3.	Prestazioni**

Il Sistema prevede i classici requisiti di prestazioni dovuti al dispositivo su cui viene installato Fantasy Go.

**4.	Sostenibilità**

**4.1	Adattabilità**

Si vuole rendere il sistema flessibile a sviluppi futuri ed ad integrazione di nuove funzionalità rilevate dalle esigenze degli utenti.

**5.	Vincoli di Implementazione**

I leader di Fantasy Go hanno deciso di adottare la tecnologia Java per sviluppare l’app nativamente per Android. Questa garantisce le massime prestazioni su dispositivi Android e  la massima adattabilità ai principi dell'Ingegneria del Software.

L'Architettura fisica dell'applicazione è distribuita su 3 tier: 
Client;
Server;
Database Relazionale.

Nello specifico:
Client: 
Dominio implementato in Java puro;
Vista implementata mediante l'utilizzo di Xml.

Server: 
Classi Java che si interfacciano con il middleware Hibernate;
Persistenza garantita attraverso un servizio di Object-relational Mapping.

Database:
Servizio fornito da mySql.

**6.	Strumenti Per Lo Sviluppo**

Hibernate
GitHub
Android Studio
Visual Paradigm
MySql

**7.	Interfacce**

Xml



**8.	Aspetti Legali**


