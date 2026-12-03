# MONGODB — DOMANDE DA COLLOQUIO

## 1. FONDAMENTI DI MONGODB

### Cos'è MongoDB e a quale categoria di database NoSQL appartiene?

### Quali sono le principali differenze tra MongoDB e un database relazionale?

### Cos'è un documento in MongoDB?

### Cos'è una collection e in cosa differisce da una tabella?

### Come sono organizzati database, collection e documenti?

### Cosa significa che MongoDB utilizza uno schema flessibile?

### Quali criteri useresti per scegliere MongoDB per una nuova applicazione?

### In quali scenari preferiresti un database relazionale a MongoDB?

### Quali ruoli svolgono i processi `mongod` e `mongos`?

### Cos'è uno storage engine e quale ruolo svolge WiredTiger?

## 2. BSON, TIPI DI DATI E IDENTIFICATORI

### Cos'è BSON e quali differenze presenta rispetto a JSON?

### Quali tipi di dati BSON non hanno un equivalente diretto in JSON?

### Qual è il ruolo del campo `_id` e quali vincoli presenta?

### Cos'è un `ObjectId` e da quali componenti è formato?

### Ordinare per `ObjectId` garantisce sempre l'ordine cronologico esatto di creazione dei documenti?

### Quando sceglieresti un `ObjectId`, un UUID o un identificatore di dominio come `_id`?

### Come vengono rappresentate le date in BSON e come gestiresti i fusi orari?

### Quali differenze ci sono tra `double` e `Decimal128` per la memorizzazione di valori monetari?

### Qual è la differenza tra un campo assente, un campo con valore `null` e un campo con stringa vuota?

### Qual è la dimensione massima di un documento BSON e quando prenderesti in considerazione GridFS?

## 3. MODELLAZIONE DEI DOCUMENTI E RELAZIONI

### Come progetteresti un modello MongoDB partendo dalle query e dai casi d'uso dell'applicazione?

### Qual è la differenza tra embedding e referencing?

### Quando conviene incorporare un documento e quando conviene memorizzarne soltanto il riferimento?

### Come modelleresti una relazione uno a uno?

### Come modelleresti una relazione uno a molti quando il numero di elementi può crescere senza limite?

### Come modelleresti una relazione molti a molti?

### Quali vantaggi e rischi comporta la denormalizzazione?

### Come manterresti coerenti dati duplicati in documenti diversi?

### In che modo i confini di un documento influenzano atomicità, concorrenza e prestazioni?

### Come modelleresti ordini e prodotti per conservare il prezzo e la descrizione validi al momento dell'acquisto?

## 4. VALIDAZIONE ED EVOLUZIONE DELLO SCHEMA

### Come si definiscono regole di validazione per una collection?

### Qual è il ruolo di `$jsonSchema` nella validazione dei documenti?

### Come renderesti obbligatorio un campo e ne controlleresti il tipo?

### Come distingueresti i controlli affidati al database da quelli affidati all'applicazione?

### Quali differenze ci sono tra `validationLevel` e `validationAction`?

### Cosa succede ai documenti già presenti quando introduci nuove regole di validazione?

### Come gestiresti documenti con versioni diverse dello schema nella stessa collection?

### Come aggiungeresti un nuovo campo obbligatorio senza interrompere il servizio?

### Quando sceglieresti una migrazione massiva e quando una migrazione progressiva dei documenti?

### Come garantiresti la compatibilità tra versioni applicative durante un rolling deployment con modifiche allo schema?

## 5. QUERY, FILTRI E PAGINAZIONE

### Qual è la differenza tra `find()` e `findOne()`?

### Come funzionano gli operatori `$eq`, `$ne`, `$gt`, `$gte`, `$lt` e `$lte`?

### Come combineresti condizioni utilizzando `$and`, `$or`, `$in` e `$nin`?

### Come si interrogano i campi di un documento annidato tramite dot notation?

### Qual è la differenza tra filtrare un array con la dot notation e usare `$elemMatch`?

### Come distingueresti in una query i campi assenti dai campi con valore `null`?

### Cos'è una projection e quali vantaggi offre?

### Come funzionano i cursori e quale effetto ha `batchSize` sul recupero dei risultati?

### Quali limiti presenta la paginazione con `skip()` e `limit()` su grandi volumi di dati?

### Come realizzeresti una paginazione per intervallo con un ordinamento stabile e valori di ordinamento non univoci?

## 6. SCRITTURE, AGGIORNAMENTI E ARRAY

### Quali differenze ci sono tra `insertOne()`, `insertMany()` e `bulkWrite()`?

### Qual è la differenza tra `updateOne()`, `updateMany()` e `replaceOne()`?

### Come funzionano gli operatori `$set`, `$unset`, `$inc`, `$min` e `$max`?

### Cos'è un upsert e quale ruolo svolge `$setOnInsert`?

### Come interpreteresti `matchedCount`, `modifiedCount` e `upsertedId` nel risultato di una scrittura?

### Qual è la differenza tra `$push`, `$addToSet`, `$pull` e `$pop`?

### Come funzionano l'operatore posizionale `$`, `$[]` e `$[identificatore]` con `arrayFilters`?

### Quando useresti `findOneAndUpdate()` e come sceglieresti tra il documento precedente e quello aggiornato?

### Quando useresti una aggregation pipeline all'interno di un aggiornamento?

### Quali differenze ci sono tra operazioni bulk ordered e unordered nella gestione dell'ordine e degli errori?

## 7. INDICI: PRINCIPI E TIPOLOGIE

### Cos'è un indice in MongoDB e come funziona a livello logico?

### Quali vantaggi e costi comportano gli indici per letture, scritture, memoria e spazio su disco?

### Quale funzione svolge l'indice sul campo `_id`?

### Qual è la differenza tra un indice su un singolo campo e un indice composto?

### Cos'è un indice unique e come si comporta un indice unique a campo singolo con valori `null` o campi assenti?

### Cos'è un indice multikey e come viene utilizzato per indicizzare gli array?

### Qual è la differenza tra un indice sparse e un indice partial?

### Cos'è un indice TTL e quali garanzie temporali offre sulla cancellazione dei documenti scaduti?

### Quando useresti un indice wildcard e quali compromessi comporta?

### Cos'è una clustered collection e come si distingue da una collection con normali indici secondari?

## 8. INDICI COMPOSTI E PROGETTAZIONE DEGLI INDICI

### Perché l'ordine dei campi in un indice composto è importante?

### Cos'è il prefisso di un indice composto e quali query può supportare?

### Cos'è la linea guida ESR, Equality-Sort-Range, e quando valuteresti un ordine diverso?

### Come progetteresti un indice per una query con filtri di uguaglianza, un intervallo temporale e un ordinamento?

### Quando un indice può soddisfare un ordinamento senza un ulteriore sort?

### Cos'è una covered query e come la progetteresti?

### Come influiscono cardinalità e selettività sull'utilità di un indice?

### Quali limitazioni presentano gli indici composti quando più campi indicizzati contengono array nello stesso documento?

### Come influiscono collation e ricerche tramite espressioni regolari sull'utilizzo degli indici?

### Come individueresti indici ridondanti o inutilizzati e come valuteresti la loro rimozione?

## 9. EXECUTION PLAN E OTTIMIZZAZIONE DELLE QUERY

### Cos'è un execution plan e a cosa serve `explain()`?

### Quali differenze ci sono tra `queryPlanner`, `executionStats` e `allPlansExecution`?

### Cosa indicano gli stage `COLLSCAN`, `IXSCAN`, `FETCH` e `SORT`?

### Quando MongoDB può preferire una collection scan anche se esiste un indice?

### Come interpreteresti `nReturned`, `totalDocsExamined` e `totalKeysExamined`?

### Come riconosceresti da un execution plan una query che esamina molti dati per restituire pochi risultati?

### Quali condizioni possono impedire l'utilizzo di un indice partial?

### Cos'è la plan cache e come può influenzare le prestazioni di query ripetute?

### A cosa serve `hint()` e quali rischi comporta forzare l'utilizzo di un indice?

### Come analizzeresti una query lenta distinguendo problemi di piano, memoria, I/O e trasferimento dei risultati?

## 10. AGGREGATION PIPELINE

### Cos'è una aggregation pipeline e quando la useresti al posto di una semplice query?

### Qual è il ruolo degli stage `$match`, `$project` e `$set`?

### Come funziona `$group` e quale ruolo svolgono gli accumulatori?

### A cosa serve `$unwind` e come gestisce array vuoti e campi assenti?

### Come funziona `$lookup` e quali differenze presenta rispetto a un JOIN relazionale?

### Quando useresti `$facet` per produrre più risultati a partire dagli stessi dati?

### Quali differenze ci sono tra `$out` e `$merge`?

### Come influisce l'ordine degli stage sulle prestazioni e quali ottimizzazioni può applicare MongoDB?

### Quali stage possono sfruttare gli indici e in quali condizioni?

### Quali limiti di memoria e dimensione considereresti e quale ruolo svolge `allowDiskUse`?

## 11. ATOMICITÀ, CONCORRENZA E OPTIMISTIC LOCKING

### Cosa significa che una scrittura su un singolo documento è atomica?

### Perché una sequenza di lettura, modifica in memoria e salvataggio può causare un lost update?

### Come realizzeresti un aggiornamento compare-and-set inserendo il valore atteso nel filtro?

### Come implementeresti l'optimistic locking tramite un campo di versione?

### Quando useresti `$inc` al posto di leggere un contatore e salvarne il nuovo valore?

### Come distingueresti un conflitto di versione da un documento inesistente quando un aggiornamento non trova corrispondenze?

### Come impediresti a due richieste concorrenti di creare documenti con la stessa chiave di business?

### Quali race condition possono verificarsi durante upsert concorrenti e quale ruolo svolge un indice unique?

### Come decrementeresti una disponibilità evitando che diventi negativa in presenza di richieste concorrenti?

### Come distingueresti la gestione interna dei conflitti di WiredTiger dal controllo di concorrenza richiesto alla tua applicazione?

## 12. IDEMPOTENZA E SCRITTURE FUORI ORDINE

### Cos'è una scrittura idempotente e perché è importante quando un'operazione può essere ripetuta?

### Qual è la differenza tra retryable writes del driver e idempotenza della logica applicativa?

### Come impediresti che un evento duplicato produca due volte lo stesso effetto?

### Come modelleresti una chiave di idempotenza e per quanto tempo la conserveresti?

### Come eviteresti che un evento vecchio sovrascriva uno stato aggiornato da un evento più recente?

### Quali differenze ci sono tra usare un timestamp e usare un numero di sequenza per ordinare gli aggiornamenti?

### Come gestiresti eventi fuori ordine che contengono snapshot completi rispetto a eventi che contengono soltanto modifiche incrementali?

### Come applicheresti atomicamente un evento solo se la sua versione è successiva a quella memorizzata?

### Perché un filtro di versione combinato con `upsert: true` richiede attenzione quando il documento esiste già con una versione superiore?

### Come renderesti atomiche la registrazione di un evento elaborato e la modifica dello stato di business?

## 13. TRANSAZIONI

### Quando serve una transazione multi-documento e quando è sufficiente una singola scrittura atomica?

### Quali proprietà ACID offre una transazione MongoDB e quali impostazioni ne influenzano le garanzie?

### Quali topologie di deployment supportano le transazioni multi-documento?

### Qual è il ruolo di una sessione nell'esecuzione di una transazione?

### Un'operazione `updateMany()` è atomica su tutti i documenti coinvolti?

### Quali garanzie di isolamento offre una lettura con read concern `snapshot` in una transazione?

### Quali costi e rischi comportano transazioni lunghe o che coinvolgono molti documenti?

### Qual è la differenza tra `TransientTransactionError` e `UnknownTransactionCommitResult`?

### Quando ripeteresti l'intera transazione e quando riproveresti soltanto il commit?

### Come gestiresti chiamate HTTP, invio di email o pubblicazione di eventi all'interno di una logica transazionale che può essere rieseguita?

## 14. REPLICA SET E ALTA DISPONIBILITÀ

### Cos'è un replica set e quale problema risolve?

### Quali ruoli svolgono primary e secondary?

### Cos'è l'oplog e come viene utilizzato per la replica?

### Come funziona l'elezione di un nuovo primary?

### Cosa accade alle letture e alle scritture durante un failover?

### Cos'è il replication lag e quali conseguenze può avere sull'applicazione?

### In quali circostanze una scrittura confermata può essere soggetta a rollback?

### Cos'è un arbiter e quali limiti presenta rispetto a un membro che conserva i dati?

### Qual è la differenza tra replica e backup?

### Come distribuiresti i membri di un replica set per tollerare il guasto di un server o di una zona?

## 15. CONSISTENZA, READ CONCERN E WRITE CONCERN

### Qual è la differenza tra read preference, read concern e write concern?

### Come sceglieresti tra le read preference `primary`, `primaryPreferred`, `secondary`, `secondaryPreferred` e `nearest`?

### Quali garanzie offrono i write concern `w: 1` e `w: "majority"`?

### Qual è il ruolo del journaling e dell'opzione `j` nella durabilità delle scritture?

### Un timeout del write concern dimostra che la scrittura non è stata applicata?

### Quali differenze ci sono tra i read concern `local`, `majority` e `linearizable`?

### Leggere dal primary è sufficiente per ottenere tutte le garanzie di consistenza richieste da un'applicazione?

### Cos'è la causal consistency e come si collega alle sessioni e alla garanzia read-your-writes?

### Come progetteresti una lettura che debba osservare una scrittura appena effettuata?

### Come applicheresti il teorema CAP a MongoDB considerando partizioni di rete e configurazione delle operazioni?

## 16. SHARDING E SCALABILITÀ

### Cos'è lo sharding e in cosa differisce dalla replica?

### Quali ruoli svolgono shard, config server e `mongos` in un cluster sharded?

### Cos'è una shard key e quali criteri useresti per sceglierla?

### Qual è la differenza tra sharding basato su intervalli e sharding hashed?

### Come influiscono cardinalità, frequenza dei valori e crescita monotona della shard key sulla distribuzione dei dati?

### Cos'è una query targeted e in cosa differisce da una query scatter-gather?

### Cos'è un hot shard e come ne individueresti la causa?

### Quali ruoli svolgono il balancer e la migrazione degli intervalli di dati?

### Quali vincoli devono rispettare gli indici unique su una collection sharded?

### Quando valuteresti il resharding e quali effetti considereresti per query e applicazioni?

## 17. CHANGE STREAMS E INTEGRAZIONE A EVENTI

### Cos'è un change stream e quali topologie di deployment lo supportano?

### Quali cambiamenti puoi osservare a livello di collection, database o deployment?

### Cos'è un resume token e quando lo salveresti durante l'elaborazione?

### Cosa accade se un consumer tenta di riprendere da un punto non più disponibile nella cronologia dell'oplog?

### Quali differenze ci sono tra `resumeAfter`, `startAfter` e `startAtOperationTime`?

### Qual è la differenza tra `updateDescription`, `fullDocument` e le pre-image o post-image di un documento?

### Con `fullDocument: "updateLookup"`, il documento restituito coincide necessariamente con lo stato immediatamente successivo all'evento?

### Quali garanzie di ordinamento offre un change stream e come le conserveresti con consumer paralleli?

### Come gestiresti riavvii, duplicati e checkpoint di un consumer di change stream?

### Come progetteresti un transactional outbox in MongoDB per pubblicare eventi verso Kafka?

## 18. DRIVER JAVA E GESTIONE DELLE CONNESSIONI

### Quali differenze ci sono tra l'accesso tramite MongoDB Java Driver e tramite Spring Data MongoDB?

### Come gestiresti il ciclo di vita di `MongoClient` in un'applicazione server?

### Come funziona il connection pool del driver e come ne dimensioneresti i limiti?

### Quali differenze ci sono tra timeout di connessione, selezione del server, attesa nel pool ed esecuzione dell'operazione?

### Come configureresti read preference, read concern e write concern nel driver Java?

### Quali vantaggi e svantaggi presentano `Document`, `BsonDocument` e POJO tipizzati?

### Qual è il ruolo dei codec e del `CodecRegistry` nella conversione dei dati?

### Come verificheresti il mapping di `BigDecimal`, `Instant`, `LocalDateTime`, UUID ed enum verso BSON?

### Come gestiresti cursori e sessioni per evitare perdite di risorse?

### Come distingueresti errori di rete, timeout, violazioni di unicità ed errori transitori per decidere se ripetere un'operazione?

## 19. SPRING BOOT E SPRING DATA MONGODB

### Quali componenti servono per integrare MongoDB in un'applicazione Spring Boot?

### Qual è la differenza tra `MongoRepository` e `MongoTemplate`?

### Quali ruoli svolgono le annotazioni `@Document`, `@Id`, `@MongoId` e `@Field`?

### Come funzionano le query derivate dai nomi dei metodi e quando useresti `@Query`?

### Quali differenze ci sono tra riferimenti manuali, `@DBRef` e `@DocumentReference`?

### Come funziona `@Version` e quali operazioni verificano effettivamente la versione attesa?

### Quali rischi presenta `save()` rispetto a un aggiornamento mirato in presenza di campi non caricati o scritture concorrenti?

### Come useresti `MongoTemplate`, `Query`, `Criteria` e `Update` per implementare un aggiornamento condizionale?

### Quali prerequisiti servono perché `@Transactional` utilizzi correttamente `MongoTransactionManager`?

### Come gestiresti creazione ed evoluzione degli indici dichiarati con `@Indexed` e `@CompoundIndex` nei diversi ambienti?

## 20. SICUREZZA, TEST E GESTIONE IN PRODUZIONE

### Come applicheresti autenticazione, autorizzazione e principio del minimo privilegio?

### Come proteggeresti credenziali, connessioni e dati sensibili mediante gestione dei segreti e cifratura?

### Cos'è una NoSQL injection e come la preverresti nella costruzione delle query?

### Quali metriche controlleresti per rilevare query lente, saturazione del pool, pressione sulla cache e ritardi di replica?

### Come useresti profiler e slow query log valutandone costi e trattamento dei dati sensibili?

### Come pianificheresti backup, ripristino e verifica periodica del recupero dei dati?

### Come testeresti con un'istanza MongoDB reale la correttezza di mapping, query e indici?

### Perché i test di transazioni e change stream devono riprodurre una topologia compatibile?

### Come testeresti aggiornamenti concorrenti, eventi duplicati, eventi fuori ordine e interruzioni durante il commit?

### Come valuteresti la compatibilità tra versioni di MongoDB, driver Java e Spring Data prima di un aggiornamento?
