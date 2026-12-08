# Spring Data — Domande senior per una mattinata

## 1. Fondamenti e ciclo di vita delle entità

1. Qual è la differenza tra Spring Data, JPA e Hibernate, e quali responsabilità hanno i repository Spring Data?
JPA è una specifica che definisce uno standard per il mapping di entità, Hibernate è un ORM che implementa JPA, 
Spring Data è un modulo di Spring che può usare Hibernate e semplifica l'accesso ai dati 

2. Come funziona `save()` in Spring Data JPA, come distingue un'entità nuova da una esistente e perché può essere importante usare l'oggetto restituito?

save() in Spring Data JPA, serve per salvare o aggiornare un'entità se già esiste, distingue un entità già esistente grazie all'id e Version not null, 
se l'entità esistente è annotata con @Version fa un update condizionale e aggiornamento versione implementando automaticamente l'optimistic locking. 
L'oggetto restituito può essere utile perchè è un entità managed da Hibernate

3. Cos'è il persistence context, cosa distingue un'entità managed da una detached e come funziona il dirty checking?
Il persistence context è il contesto di persistenza di Hibernate, un entità restituita da esso e non creata con new è managed. 
All'interno di una transazione il dirty checking permette di aggiornare automaticamente le entità managed senza chiamare .save()

4. Qual è la differenza tra `save()`, `flush()` e commit della transazione, e quando possono emergere gli errori del database?
save() dentro una transazione rende l'entità managed dal persistence context, 
flush() esegue la query sul db ma in modo temporaneo senza commit, 
commit finalizza il salvataggio se la transazione è andata a buon fine.

## 2. Query, caricamento dei dati e prestazioni

5. Quando sceglieresti query derivate dal nome del metodo, `@Query` con JPQL o SQL nativo e `Specification` per filtri dinamici?
Per query semplici userei query derivate dal nome, @Query per query più complesse, mentre Specification per filtri di ricerca avanzati con campi opzionali

6. Quando useresti DTO o proiezioni invece delle entità, e come gestiresti relazioni `LAZY` e `LazyInitializationException` al confine tra service e controller?
Userei DtoProjection per disaccoppiare la logica di presentazione dalla persistenza e evitare il problema N+1 in caso di relazioni lazy 
ed evitare così anche LazyInitializationException che avviene quando uso l'entità nel metodo REST, ossia quando l'entità non è più gestita dal persistence context.

7. Come riconosceresti un problema N+1 osservando le query eseguite, e come sceglieresti tra fetch join e `@EntityGraph` per risolverlo?
Se all'interno di un ciclo for vedo una chiamata get alla relazione di un entità lazy riconosco il problema N+1,
o lo riconosco dai log delle query se ci sono molte query ripetute sempre sulla stessa relazione
se prima non è stata ottenuta tale entità con fetch join.
Scelgo fetch join se il recupero della relazione mi serve solo in quel contesto

8. Qual è la differenza tra `Page` e `Slice`, e come pagineresti una query su una relazione uno-a-molti evitando i problemi delle collection fetch join?
Paginerei una query passando Paging al metodo e restituendo il Page(se voglio sapere a priori il numero di elementi) o Slice(che ti fa sapere solo se c'è un successivo oltre limit)
 di un Dto, tramite Dto Projection. 
 Il fetch join con il limit di Pageable può dare problemi caricando ugualmente tutti i dati in memoria  e non va usato.

## 3. Transazioni e comportamento di Spring

9. Dove collocheresti `@Transactional` per coordinare più repository, e perché chiamare un metodo transazionale dalla stessa classe può impedirne l'applicazione?
Applicherei Transactional nel metodo di un service che deve applicare atomicamente delle modifiche a diverse tabelle del db. 
Va chiamato da un bean esterno perchè se chiamato dalla stessa classe non viene invocato il Proxy AOP necessario a far funzionare la transazione 

10. Qual è la differenza tra `REQUIRED` e `REQUIRES_NEW`, e cosa succede se la transazione esterna fallisce dopo il commit di quella interna?
Con REQUIRED se il chiamante è una transazione restiamo all'interno della stessa transazione, 
con REQUIRED NEW se invece si apre una nuova transazione annidata sospendendo temporaneamente la transazione chiamante.
Nel caso di REQUIRED se fallisce quella esterna si fa il rollback anche di quella interna, con REQUIRED NEW no 

11. Quali eccezioni provocano normalmente il rollback, cosa cambia se vengono intercettate e quando può comparire `UnexpectedRollbackException`?
Il rollback è causato solitamente da eccezioni di tipo RuntimeException e 
se vengono intercettate possono essere gestite in modo centralizzato dal ControllerAdvisor restituendo un messaggio HTTP di errore...
meglio non usare il try catch perchè la transazione potrebbe non accorgersi dell'errore(se questa eccezione non esce dal metodo) e non fare il rollback
UnexpectedRollbackException avviene quando si tenta nel catch comunque di eseguire il commit nonostante l'eccezione

12. Cosa significa `@Transactional(readOnly = true)` e quali garanzie puoi realmente attribuirgli?
Non impedisce operazioni di scrittura o aggiornamento, ma ottimizza le prestazioni Hibernate in vista di operazioni di sola lettura
## 4. Concorrenza e aggiornamenti JPA

13. Come useresti `@Version` per evitare un lost update, e come gestiresti il conflitto senza sovrascrivere le modifiche concorrenti?
Marcherei il campo versione dell'entità con @Version e utilizzando .save Spring attua in automatico un compare-and-set, ossia un optimistic locking. 
In caso di conflitto si solleverà un eccezione e si può gestire con un retry

14. Quando sceglieresti un lock pessimistico con `@Lock` al posto dell'optimistic locking, e quali rischi introducono attese, timeout e deadlock?

Scelgo il lock pessimistico se mi aspetto possibili conflitti frequenti, 
si introduce il rischio del deadlock se due processi si bloccano le risorse a vicenda(es. P1 blocca A e gli serve B, P2 blocca B e gli serve A), 
per evitare ciò si cerca di bloccare lo stesso tipo di risorse in maniera ordinata.
Inoltre il lock pessimistico può provocare attese o addirittura timeout che causano eccezioni se le risorse vengono trattenute troppo a lungo.

15. Perché controllare con `existsBy...` prima di inserire non impedisce duplicati concorrenti, e quale ruolo svolge un vincolo unique?
Perchè tra il controllo existsBy e l'inserimento effettivo un processo concorrente potrebbe già aver fatto l'inserimento, 
per questo è importante stabilire il vincolo unique direttamente a livello di database

16. Quali effetti hanno gli aggiornamenti JPQL bulk con `@Modifying` sul persistence context e su `@Version`, e come eviteresti dati obsoleti in memoria?
Gli aggiornamenti JPQL bulk sono gestiti interamente dallo sviluppatore, quindi bisogna implementare l'optimistic locking manualmente e dunque aggiornare anche Version
per non rompere il meccanismo.

Per evitare dati obsoleti in memoria, utilizzo @Modifying(clearAutomatically = true, flushAutomatically = true) in modo da svuotare la cache di primo livello 
subito dopo l'aggiornamento e forzare il ricaricamento dal DB.

## 5. Spring Data MongoDB e test di integrazione

17. Quando useresti `MongoRepository` e quando `MongoTemplate` per query, aggiornamenti condizionali e aggregazioni?
MongoRepository per operazioni semplice, MongoTemplate per aggregazioni complesse, con tanti lookup e bulk update massivi condizionali

18. Come decrementeresti atomicamente una disponibilità con Spring Data MongoDB senza renderla negativa, e come differisce questo approccio dal salvataggio di un documento letto in precedenza?
Lo farei con un update condizionale, controllando che quantità<=disponibilità nell'update. 
Se letto in precedenza nel frattempo può essere stato decrementato da un altro processo, e rischio di far scendere sotto zero il valore.

19. Quando serve una transazione con Spring Data MongoDB e quali requisiti devono soddisfare la configurazione applicativa, le operazioni coinvolte e la topologia del database?
La transazione è necessaria quando devo modificare più collection e un fallimento parziale lascia i dati incoerenti.
Il metodo del service deve essere annotato con @Transactional.

20. Come testeresti repository, rollback e conflitti concorrenti, e quando useresti un database reale con Testcontainers invece di mock o H2?
Dockerizzerei l'applicazione e il database reale, quindi sceglierei Testcontainers con db reale e 
aggiungerei i test del repository che chiamano il db dockerizzato per verificare la correttezza delle query,
testerei i conflitti avviando thread paralleli che concorrono per le stesse risorse