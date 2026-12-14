# POSTGRESQL — DOMANDE DA COLLOQUIO

## 1. FONDAMENTI E ARCHITETTURA DI POSTGRESQL

### Cos'è PostgreSQL e quali caratteristiche lo distinguono dagli altri database relazionali?

PostgreSQL è un ORDBMS (Object-Relational Database Management System) open source che utilizza

SQL come linguaggio principale per la definizione, manipolazione e interrogazione dei dati.

Viene definito **object-relational** perchè estende il modello relazionale tradizionale permettendo

tra le altre cose di definire **tipi di dato personalizzati, operatori e funzioni**.

Le sue caratteristiche principali sono le seguenti:

1)Supporto delle transazioni che rispettano le proprietà ACID

2)Multi-Version Concurrency Control

3)Supporto avanzato ai tipi di dato(JSON, JSONB, UUID, ARRAY, ENUM, Tipi di dato personalizzati, Tipi geometrici)

4)Diversi tipi di indice

5)Permette di aggiungere funzionalità, attraverso ESTENSIONI come PostGIS per la gestione di dati geografici.

### Quali sono le principali differenze tra PostgreSQL e MongoDB nella modellazione e nell'accesso ai dati?

PostgreSQL utilizza principalmente un modello relazionale, 

mentre MongoDB utilizza un modello documentale.

Esempio pratico, immaginiamo di modellare un e-commerce in cui ogni ordine contiene più articoli:

1)Con POSTGRES potremmo utilizzare due tabelle(ordini e righe_ordine)

e per recuperare l'ordine con gli articoli usiamo una JOIN:

SELECT o.id, o.stato, r.prodotto_id,
       r.quantita, r.prezzo
FROM ordini o
JOIN righe_ordine r ON r.ordine_id = o.id
WHERE o.id = 42;

2)Con MongoDB se ogni ordine contiene al massimo una trentina di articoli, 

potremmo utilizzare l'embedding e per recuperare l'ordine con gli articoli basterebbe

db.ordini.findOne({ _id: 42 })

### Quali criteri useresti per scegliere PostgreSQL per una nuova applicazione?

### Come sono organizzati cluster PostgreSQL, database, schema, tabelle e righe?

### Qual è la differenza tra un database e uno schema in PostgreSQL?

### Quali ruoli svolgono il processo principale del server, i processi backend e i processi di background?

### Come funziona il modello di connessione client-server di PostgreSQL?

### Qual è la differenza tra una tabella ordinaria, una vista e una vista materializzata?

### Quali sono i ruoli di heap, pagine e tuple nella memorizzazione fisica delle righe?

### Quali strumenti useresti per collegarti, interrogare e amministrare un'istanza PostgreSQL?

## 2. TIPI DI DATI, NULL, DATE E JSONB

### Quali differenze ci sono tra `smallint`, `integer`, `bigint`, `numeric` e i tipi a virgola mobile?

### Perché useresti `numeric` anziché `real` o `double precision` per importi monetari?

### Qual è la differenza tra `varchar(n)`, `varchar` senza limite e `text` in PostgreSQL?

### Come funziona il valore `NULL` e perché le espressioni SQL seguono una logica a tre valori?

### Quali differenze ci sono tra `= NULL`, `IS NULL`, `IS DISTINCT FROM` e `COALESCE()`?

### Qual è la differenza tra `timestamp` e `timestamptz` e come gestiresti i fusi orari in un backend Java?

### Quando sceglieresti una chiave primaria di tipo `bigint`, `UUID` o un identificatore di dominio?

### Quali differenze ci sono tra `serial`, `bigserial` e colonne `GENERATED ... AS IDENTITY`?

### Qual è la differenza tra `json` e `jsonb` e quando preferiresti una colonna JSONB a una tabella relazionale?

### Come useresti operatori JSONB come `->`, `->>`, `@>` e gli operatori di esistenza delle chiavi?

## 3. MODELLAZIONE RELAZIONALE, SCHEMI E VINCOLI

### Come progetteresti uno schema relazionale partendo dai requisiti e dalle query dell'applicazione?

### Come modelleresti le relazioni uno a uno, uno a molti e molti a molti?

### Cosa sono la normalizzazione e le forme normali e quando valuteresti una denormalizzazione?

### Quali differenze ci sono tra `PRIMARY KEY`, `UNIQUE` e `FOREIGN KEY`?

### Come si comporta un vincolo `UNIQUE` in presenza di valori `NULL` e a cosa serve `NULLS NOT DISTINCT`?

### Quali comportamenti puoi configurare con `ON DELETE` e `ON UPDATE` su una chiave esterna?

### Una `FOREIGN KEY` crea automaticamente un indice sulle colonne della tabella che la referenzia?

### Quando useresti vincoli `NOT NULL`, `CHECK`, `DEFAULT` e colonne generate?

### Cosa significa che un vincolo è `DEFERRABLE` e quando può essere utile?

### Come progetteresti ordini e righe d'ordine per conservare i prezzi validi al momento dell'acquisto?

## 4. QUERY SQL, JOIN E AGGREGAZIONI

### Qual è l'ordine logico di elaborazione delle principali clausole di una query `SELECT`?

### Qual è la differenza tra `WHERE` e `HAVING`?

### Quali differenze ci sono tra `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN` e `FULL OUTER JOIN`?

### Qual è la differenza tra un `CROSS JOIN` e un join con condizione?

### Quando useresti `EXISTS` o `NOT EXISTS` invece di `IN` o di un join?

### Qual è la differenza tra `UNION`, `UNION ALL`, `INTERSECT` ed `EXCEPT`?

### Come funzionano `GROUP BY`, `COUNT`, `SUM`, `AVG`, `MIN` e `MAX` con valori `NULL`?

### Come individueresti i clienti senza ordini evitando i problemi dovuti ai valori `NULL`?

### Qual è la differenza tra `DISTINCT` e `DISTINCT ON` e quando useresti quest'ultimo?

### Come eviteresti che un join uno-a-molti moltiplichi le righe e alteri il risultato di un'aggregazione?

## 5. QUERY AVANZATE, CTE, WINDOW FUNCTION E PAGINAZIONE

### Cos'è una Common Table Expression e come si usa `WITH` per organizzare query complesse?

### Quando useresti una CTE ricorsiva con `WITH RECURSIVE`?

### In quali condizioni una CTE può essere materializzata e quale effetto può avere sull'ottimizzazione?

### Qual è la differenza tra una subquery correlata e una subquery non correlata?

### Cosa sono le window function e in cosa differiscono da `GROUP BY`?

### Come useresti `ROW_NUMBER()`, `RANK()` e `DENSE_RANK()` per classificare risultati?

### Come useresti `LAG()`, `LEAD()` e `PARTITION BY` per confrontare eventi successivi?

### Quali limiti presenta la paginazione con `LIMIT` e `OFFSET` su tabelle molto grandi?

### Come realizzeresti una paginazione keyset con ordinamento stabile su `created_at` e `id`?

### Come recupereresti l'ultima riga per ciascun gruppo confrontando `DISTINCT ON`, window function e join?

## 6. INSERT, UPDATE, DELETE E UPSERT

### Quali differenze ci sono tra `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE` e `MERGE`?

### Come utilizzeresti `RETURNING` per ottenere i dati modificati da una scrittura?

### Cos'è un upsert e come funziona `INSERT ... ON CONFLICT DO NOTHING`?

### Come funziona `INSERT ... ON CONFLICT DO UPDATE` e quale ruolo svolge la pseudo-tabella `EXCLUDED`?

### Quali vincoli o indici servono per individuare in modo affidabile un conflitto durante un upsert?

### Come eseguiresti un `UPDATE` condizionale e verificheresti quante righe sono state effettivamente modificate?

### Come aggiorneresti o cancelleresti righe usando altre tabelle con `UPDATE ... FROM` e `DELETE ... USING`?

### Qual è la differenza tra salvare molte righe singolarmente, con batch JDBC e con `COPY`?

### Perché una sequenza usata per generare identificatori può presentare buchi anche dopo un rollback?

### Come gestiresti l'importazione di grandi volumi di dati limitando lock, transazioni troppo lunghe ed errori parziali?

## 7. INDICI: PRINCIPI E TIPOLOGIE

### Cos'è un indice in PostgreSQL e come funziona a livello logico?

### Quali vantaggi e costi comportano gli indici in termini di letture, scritture e spazio occupato?

### Qual è la differenza tra una scansione sequenziale e una ricerca tramite indice?

### Come funziona un indice B-tree e per quali operatori è generalmente adatto?

### Quali differenze ci sono tra indici B-tree, Hash, GIN, GiST, SP-GiST e BRIN?

### Quando useresti un indice GIN su una colonna `jsonb` o su un array?

### Quando un indice BRIN può essere più conveniente di un B-tree?

### Cos'è un indice `UNIQUE` e come viene utilizzato per garantire l'unicità?

### Qual è la differenza tra un indice parziale e un indice su espressione?

### Quando sceglieresti `CREATE INDEX CONCURRENTLY` e quali compromessi comporta?

## 8. INDICI COMPOSTI E PROGETTAZIONE DEGLI INDICI

### Perché l'ordine delle colonne in un indice B-tree composto è importante?

### Quali query possono sfruttare il prefisso sinistro di un indice composto?

### Come progetteresti un indice per una query con uguaglianze, un intervallo temporale e un `ORDER BY`?

### Quando un indice può soddisfare l'ordinamento evitando un nodo `Sort`?

### Cos'è un covering index realizzato con `INCLUDE` e quando può favorire un index-only scan?

### Quali condizioni legate alla visibility map possono richiedere accessi alla heap anche durante un index-only scan?

### Come influiscono cardinalità, selettività e distribuzione dei valori sulla convenienza di un indice?

### Qual è l'impatto di una condizione come `LOWER(email) = ...` sull'uso di un indice ordinario?

### Come progetteresti un indice per query frequenti su una porzione limitata di righe, ad esempio `status = 'PENDING'`?

### Come individueresti indici ridondanti, poco usati o costosi da mantenere prima di eliminarli?

## 9. EXPLAIN, QUERY PLANNER E OTTIMIZZAZIONE

### Cos'è il query planner e a cosa serve `EXPLAIN`?

### Qual è la differenza tra `EXPLAIN`, `EXPLAIN ANALYZE` ed `EXPLAIN (ANALYZE, BUFFERS)`?

### Come interpreteresti `cost`, `rows`, `width` e i tempi effettivi di un piano?

### Quali differenze ci sono tra `Seq Scan`, `Index Scan`, `Index Only Scan` e `Bitmap Heap Scan`?

### Come funzionano i join `Nested Loop`, `Hash Join` e `Merge Join`?

### Quali informazioni ricaveresti dai nodi `Sort`, `Aggregate`, `HashAggregate` e `Materialize`?

### Come riconosceresti una stima errata della cardinalità confrontando righe previste e righe effettive?

### Perché PostgreSQL può scegliere una scansione sequenziale anche se esiste un indice?

### Come influiscono le statistiche raccolte da `ANALYZE` e le extended statistics sulla scelta dei piani?

### Come analizzeresti una query lenta distinguendo problemi di indici, I/O, ordinamenti, memoria e lock?

## 10. TRANSAZIONI, ACID, MVCC E ISOLAMENTO

### Cos'è una transazione e cosa significano le proprietà ACID?

### Come si usano `BEGIN`, `COMMIT`, `ROLLBACK` e `SAVEPOINT`?

### Cos'è MVCC e perché PostgreSQL conserva versioni diverse di una riga?

### Come determina PostgreSQL quali versioni delle righe sono visibili a una transazione?

### Qual è il livello di isolamento predefinito e come funziona `READ COMMITTED`?

### Qual è la differenza tra `READ COMMITTED`, `REPEATABLE READ` e `SERIALIZABLE` in PostgreSQL?

### Come viene trattato `READ UNCOMMITTED` in PostgreSQL?

### Che cosa sono dirty read, non-repeatable read, phantom read e serialization anomaly?

### Quali anomalie può prevenire `SERIALIZABLE` e come gestiresti un errore `serialization_failure`?

### Perché una transazione lunga può interferire con il recupero delle versioni obsolete delle righe?

## 11. LOCK, CONCORRENZA E OPTIMISTIC LOCKING

### Qual è la differenza tra lock a livello di tabella, di riga e advisory lock?

### Quando useresti `SELECT ... FOR UPDATE` e quando `FOR SHARE`?

### Quali differenze ci sono tra `FOR UPDATE`, `FOR NO KEY UPDATE`, `FOR SHARE` e `FOR KEY SHARE`?

### Come funzionano `NOWAIT` e `SKIP LOCKED` e quando useresti quest'ultimo in una coda di lavoro?

### Cos'è un deadlock, come lo riconosce PostgreSQL e come lo eviteresti?

### Perché una sequenza `SELECT` seguito da `UPDATE` può causare un lost update?

### Come realizzeresti un compare-and-set direttamente con un `UPDATE` condizionale?

### Come implementeresti l'optimistic locking con una colonna `version`?

### Come decrementeresti la disponibilità di un prodotto evitando quantità negative sotto concorrenza?

### Come diagnosticheresti una richiesta bloccata usando `pg_locks` e `pg_stat_activity`?

## 12. IDEMPOTENZA, EVENTI DUPLICATI E SCRITTURE FUORI ORDINE

### Cos'è un'operazione idempotente e perché è importante in presenza di retry?

### Come progetteresti una chiave di idempotenza e un vincolo `UNIQUE` per impedire elaborazioni duplicate?

### Come gestiresti due richieste concorrenti che tentano di creare lo stesso ordine?

### Come distingueresti un conflitto di unicità atteso da un errore applicativo inatteso?

### Come applicheresti un evento solo se la sua versione è più recente di quella memorizzata?

### Quali differenze ci sono tra usare un timestamp e un numero di sequenza per gestire eventi fuori ordine?

### Come gestiresti snapshot completi rispetto ad aggiornamenti incrementali ricevuti in ordine errato?

### Come renderesti atomiche la registrazione di un evento in una tabella Inbox e la modifica dei dati di business?

### Come implementeresti il pattern Transactional Outbox utilizzando PostgreSQL e un publisher Kafka?

### Come testeresti retry, messaggi duplicati, race condition e crash tra commit PostgreSQL e commit degli offset Kafka?

## 13. VACUUM, AUTOVACUUM, STATISTICHE E MANUTENZIONE

### Perché gli `UPDATE` e i `DELETE` possono lasciare tuple morte in PostgreSQL?

### Qual è la differenza tra `VACUUM`, `VACUUM FULL` e `ANALYZE`?

### Cos'è autovacuum e quali problemi può causare una sua configurazione inadeguata?

### Cos'è il table bloat e come valuteresti se una tabella o un indice necessita di manutenzione?

### Che cosa sono `xmin`, `xmax` e i transaction ID e perché esiste il rischio di transaction ID wraparound?

### Cos'è un HOT update e quali condizioni ne permettono l'utilizzo?

### Come influisce il parametro `fillfactor` sulla gestione di aggiornamenti frequenti?

### Qual è la funzione della visibility map e quale relazione ha con `VACUUM` e gli index-only scan?

### Quali differenze ci sono tra `REINDEX` e `REINDEX CONCURRENTLY`?

### Come investigheresti la crescita inattesa dello spazio occupato da una tabella molto aggiornata?

## 14. WAL, DURABILITÀ, BACKUP E REPLICA

### Cos'è il Write-Ahead Log e quale ruolo svolge nel garantire la durabilità delle transazioni?

### Qual è la relazione tra WAL, checkpoint e recupero dopo un crash?

### Quali differenze ci sono tra backup logico con `pg_dump` e backup fisico con `pg_basebackup`?

### Cos'è il Point-in-Time Recovery (PITR) e quali prerequisiti richiede?

### Qual è la differenza tra replica fisica e replica logica?

### Quali differenze ci sono tra replica asincrona e replica sincrona?

### Cos'è il replication lag e quali conseguenze può avere su un'applicazione che legge da una replica?

### Quali ruoli svolgono publication, subscription e replication slot nella replica logica?

### Come gestiresti il failover e quali rischi valuteresti prima di promuovere una replica?

### Come verificheresti concretamente che una strategia di backup e ripristino è affidabile?

## 15. PARTIZIONAMENTO, SCALABILITÀ E MIGRAZIONI

### Cos'è il partizionamento dichiarativo e quando lo useresti?

### Quali differenze ci sono tra partizionamento `RANGE`, `LIST` e `HASH`?

### Cos'è il partition pruning e quali condizioni ne favoriscono l'utilizzo?

### Quali vincoli esistono per le chiavi `PRIMARY KEY` e `UNIQUE` nelle tabelle partizionate?

### Come gestiresti la creazione, l'archiviazione e la rimozione di partizioni temporali?

### Quando il partizionamento migliora davvero le prestazioni e quando aggiunge soltanto complessità?

### Quali differenze ci sono tra connection pooling, replica di lettura, partizionamento e sharding?

### Come eseguiresti una migrazione di schema compatibile con più versioni dell'applicazione in produzione?

### Come introdurresti una nuova colonna obbligatoria senza bloccare a lungo una tabella molto grande?

### Quali rischi comporta un `ALTER TABLE` in produzione e come valuteresti durata, lock e possibilità di rollback?

## 16. FUNZIONI, TRIGGER, VISTE ED ESTENSIONI

### Qual è la differenza tra funzione SQL, funzione PL/pgSQL e procedura?

### Come utilizzeresti una funzione memorizzata e quando preferiresti implementare la logica nel backend?

### Come funzionano i trigger `BEFORE`, `AFTER` e `INSTEAD OF`?

### Quali problemi possono causare trigger nascosti o concatenati sulla leggibilità e sulle prestazioni?

### Quando useresti una vista normale e quando una vista materializzata?

### Come aggiorneresti una vista materializzata e quali vincoli presenta `REFRESH MATERIALIZED VIEW CONCURRENTLY`?

### Quali differenze ci sono tra una tabella temporanea e una tabella ordinaria?

### A cosa serve l'istruzione `LISTEN/NOTIFY` e quali limiti presenta rispetto a un broker di messaggi?

### Quando useresti il full-text search con `tsvector`, `tsquery` e un indice GIN?

### Cosa sono le estensioni PostgreSQL e quali aspetti verificheresti prima di introdurne una in produzione?

## 17. SICUREZZA, CONFIGURAZIONE E OSSERVABILITÀ

### Qual è la differenza tra ruoli, utenti e privilegi in PostgreSQL?

### Come funzionano `GRANT`, `REVOKE` e i privilegi sugli schema e sulle tabelle?

### Cos'è la Row-Level Security e come può limitare l'accesso ai dati di tenant differenti?

### Qual è la funzione di `pg_hba.conf` e come configureresti accessi sicuri al database?

### Come proteggeresti le connessioni PostgreSQL con TLS e la gestione delle credenziali?

### Quali rischi presenta una query costruita tramite concatenazione di stringhe e come li elimineresti?

### Quali informazioni ricaveresti da `pg_stat_activity`, `pg_stat_database` e `pg_stat_user_tables`?

### Come useresti `pg_stat_statements` per identificare le query più costose?

### Quali effetti possono avere `work_mem`, `shared_buffers` e un numero eccessivo di connessioni?

### Come distingueresti problemi di CPU, memoria, I/O, connessioni e lock durante un rallentamento?

## 18. POSTGRESQL CON JAVA, JDBC E SPRING DATA

### Come mapperesti correttamente `numeric`, `UUID`, `timestamptz` e `jsonb` in un'applicazione Java?

### Quali differenze ci sono tra `BigDecimal`, `double` e `long` nella gestione di importi monetari?

### Come funzionano le query parametrizzate con JDBC e perché sono preferibili alla concatenazione di SQL?

### Come funziona un connection pool come HikariCP e quali problemi può creare una sua configurazione errata?

### Come gestiresti i confini transazionali con `@Transactional` in Spring Boot?

### Quali effetti hanno propagation e isolation di `@Transactional` sulle transazioni PostgreSQL?

### Perché una chiamata interna alla stessa classe può impedire l'applicazione di `@Transactional` con i proxy Spring?

### Come implementeresti un optimistic locking con `@Version` e come gestiresti un conflitto?

### Qual è la differenza tra dirty checking JPA e aggiornamenti eseguiti con query SQL esplicite?

### Come riconosceresti e risolveresti un problema N+1 in Hibernate?

### Quali problemi possono nascere combinando paginazione e `JOIN FETCH` su collezioni?

### Come gestiresti migrazioni dello schema con Flyway o Liquibase durante un rolling deployment?

### Come progetteresti test di integrazione che riproducano davvero isolamento, locking, rollback e concorrenza di PostgreSQL?
