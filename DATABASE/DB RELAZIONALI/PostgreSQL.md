# POSTGRESQL — DOMANDE DA COLLOQUIO

## 1. FONDAMENTI E ARCHITETTURA DI POSTGRESQL

### Cos'è PostgreSQL e quali caratteristiche lo distinguono dagli altri database relazionali?

PostgreSQL è un ORDBMS (Object-Relational Database Management System) open source che utilizza SQL come linguaggio principale per la definizione, manipolazione e interrogazione dei dati.

Viene definito **object-relational** perché estende il modello relazionale tradizionale permettendo tra le altre cose di definire **tipi di dato personalizzati, operatori e funzioni**.

Le sue caratteristiche principali sono le seguenti:

1. Supporto delle transazioni che rispettano le proprietà ACID

2. Multi-Version Concurrency Control

3. Supporto avanzato ai tipi di dato(JSON, JSONB, UUID, ARRAY, ENUM, Tipi di dato personalizzati, Tipi geometrici)

4. Diversi tipi di indice

5. Permette di aggiungere funzionalità, attraverso ESTENSIONI come PostGIS per la gestione di dati geografici.

### Quali sono le principali differenze tra PostgreSQL e MongoDB nella modellazione e nell'accesso ai dati?

PostgreSQL utilizza principalmente un modello relazionale, mentre MongoDB utilizza un modello documentale.

Esempio pratico, immaginiamo di modellare un e-commerce in cui ogni ordine contiene più articoli:

**1.** Con PostgreSQL potremmo utilizzare due tabelle(ordini e righe_ordine) e per recuperare l'ordine con gli articoli usiamo una JOIN:

```sql
SELECT o.id, o.stato, r.prodotto_id,
       r.quantita, r.prezzo
FROM ordini o
JOIN righe_ordine r ON r.ordine_id = o.id
WHERE o.id = 42;
```

**2.** Con MongoDB se ogni ordine contiene al massimo una trentina di articoli, potremmo utilizzare l'embedding e per recuperare l'ordine con gli articoli basterebbe

```javascript
db.ordini.findOne({ _id: 42 })
```

PostgreSQL può memorizzare documenti attraverso JSONB, e possiamo interrogare direttamente il contenuto JSON. 

MongoDB supporta anche JOIN tramite $lookup, validazione dello schema e transazioni multidocumento. 

**PostgreSQL supporta anche dati documentali**. 

La scelta dipende soprattutto dal modello dei dati, dai vincoli e dalle modalità di accesso.

### Come sono organizzati cluster PostgreSQL, database, schema, tabelle e righe?

**Un cluster PostgreSQL** è l'insieme dei database gestiti da una singola istanza del server PostgreSQL.

**Un database** è il contenitore logico isolato dagli altri database del cluster.

**Uno schema** è uno spazio dei nomi all'interno di un database.

```sql
CREATE SCHEMA vendite;
CREATE SCHEMA magazzino;
```

**Una tabella** definisce la struttura dei dati attraversoo colonne, tipi e vincoli.

```sql
CREATE TABLE vendite.ordini (
    id BIGINT PRIMARY KEY,
    stato VARCHAR(30)
);
```

**Una riga** è una singola occorrenza dei dati contenuti della tabella. 

```sql
INSERT INTO vendite.ordini
VALUES (42, 'CREATO');
```

### Quali ruoli svolgono il processo principale del server, i processi backend e i processi di background?
PostgreSQL utilizza un'**architettura multiprocesso**.

A differenza di un'architettura basata principalmente su thread, 

PostgreSQL assegna un processo server dedicato a ogni connessione fisica client.

**Processo principale - Postmaster**, si occupa di

1)Mettersi in ascolto delle connessioni

2)Accettare nuove richieste di connessione 

3)Avviare i processi backend

4)Supervisionare i processi del server

5)Gestire l'avvio e l'arresto dell'istanza

**Processi backend**

Ogni processo backend gestisce una sessione client e si occupa di:

1)Ricevere le query SQL e analizzarne la sintassi

2)Verificare i permessi

3)Pianificare l'esecuzione delle query

4)Eseguire le operazioni

5)Gestire transazioni e lock

6)Restituire i risultati al client

Se abbiamo 100 connessioni fisiche dirette aperte verso PostgreSQL, avremo 

normalmente 100 processi backend client, oltre agli altri processi del server.

**Processi di background**

Svolgono attività necessarie al funzionamento e alla manutenzione del database.


### Qual è la differenza tra una tabella ordinaria, una vista e una vista materializzata?

Una **tabella ordinaria** memorizza fisicamente i dati ed è normalmente modificabile

attraverso operazioni di INSERT, UPDATE e DELETE.

Una **vista(view) è una query SQL** memorizzata nel database:

```sql
CREATE VIEW ordini_pagati AS
SELECT id, cliente_id, totale
FROM ordini
WHERE stato = 'PAGATO';
```

Possiamo interrogarla come una tabella:

```sql
SELECT * FROM ordini_pagati;
```

Utile per semplificare query complesse e riutilizzare logiche SQL.

Una vista ordinaria non memorizza fisicamente il risultato della query.

### Quali sono i ruoli di heap, pagine e tuple nella memorizzazione fisica delle righe?

**Heap** è la struttura di memorizzazione predefinita utilizzata da PostgreSQL.

Le righe non sono mantenute automaticamente in ordine di chiave primaria.

La primary key crea normalmente un indice B-tree univoco separate dall'heap.

**Pagine - pages** 

PostgreSQL organizza fisicamente tabelle e indici in blocchi di dimensione fissa

chiamati pagine.La dimensione predefinita è 8 KiB.

Una pagina contiene generalmente:

- Un'intestazione con informazioni di controllo.

- Puntatori alle tuple.

- Spazio libero.

- Le tuple vere e proprie.

**Tuple**

<img width="517" height="221" alt="tuple" src="https://github.com/user-attachments/assets/473089a3-70c2-4b7b-8f2f-391bde5db21f" />

Una tupla nell'heap rappresenta una **versione fisica di una riga**. 

Contiene sia i dati applicativi sia alcuni metadati utilizzati da POSTGRESQL

per la gestione della concorrenza. 

Attraverso MVCC (Multi-Version Concurrency Control), 

un UPDATE genera una nuova versione della riga mantenendo temporaneamente quella

precedente, per garantire la corretta visibilità dei dati alle transazioni concorrenti.

Le versioni obsolete vengono successivamente reuperate attraverso meccanismi come **VACUUM**.

## 2. TIPI DI DATI, NULL, DATE E JSONB

### Quali differenze ci sono tra `smallint`, `integer`, `bigint`, `numeric` e i tipi a virgola mobile?

I **tipi interi** si differenziato per dimensione e intervallo di rappresentazione.

**Numeric** permette di rappresentare valori decimali esatti con precisione e scala configurabili, 

mentre **real e double precision** utilizzano una rappresentazione approssimata, generalmente più 

efficiente nelle operazioni computazionali. 

Per gli **importi monetari** userei numeric lato PostgreSQL e BigDecimal lato Java.

### Come funziona il valore `NULL` e perché le espressioni SQL seguono una logica a tre valori?

In PostgreSQL (e in SQL in generale), NULL non è un valore vero e proprio, ma un marcatore che indica 

un'informazione mancante, sconosciuta o non applicabile. Proprio perché non sai cosa c'è dietro quel 

NULL, un confronto o un'espressione che lo coinvolge spesso non può essere giudicata semplicemente

come TRUE o FALSE, dando origine alla logica a tre valori (3VL): **TRUE, FALSE e UNKNOWN**

### Qual è la differenza tra `timestamp` e `timestamptz` e come gestiresti i fusi orari in un backend Java?

**timestamptz** salva un istante assoluto nel tempo (normalizzato in UTC), mentre **timestamp** salva 

una data/ora locale senza alcun fuso orario.

Lato Java uso **Instant (o OffsetDateTime)** mappato su timestamptz per il dominio e la persistenza; 

riservo **LocalDateTime** solo per i casi senza fuso orario.

### Quando sceglieresti una chiave primaria di tipo `bigint`, `UUID` o un identificatore di dominio?



### Quali differenze ci sono tra `serial`, `bigserial` e colonne `GENERATED ... AS IDENTITY`?

### Qual è la differenza tra `json` e `jsonb` e quando preferiresti una colonna JSONB a una tabella relazionale?

## 3. MODELLAZIONE RELAZIONALE, SCHEMI E VINCOLI

### Come modelleresti le relazioni uno a uno, uno a molti e molti a molti?

### Cosa sono la normalizzazione e le forme normali e quando valuteresti una denormalizzazione?

### Quali differenze ci sono tra `PRIMARY KEY`, `UNIQUE` e `FOREIGN KEY`?

### Come si comporta un vincolo `UNIQUE` in presenza di valori `NULL` e a cosa serve `NULLS NOT DISTINCT`?

### Quali comportamenti puoi configurare con `ON DELETE` e `ON UPDATE` su una chiave esterna?

### Una `FOREIGN KEY` crea automaticamente un indice sulle colonne della tabella che la referenzia?

### Quando useresti vincoli `NOT NULL`, `CHECK`, `DEFAULT` e colonne generate?

### Come progetteresti ordini e righe d'ordine per conservare i prezzi validi al momento dell'acquisto?

## 4. QUERY SQL, JOIN E AGGREGAZIONI

### Qual è l'ordine logico di elaborazione delle principali clausole di una query `SELECT`?

### Quali differenze ci sono tra `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN` e `FULL OUTER JOIN`?

### Quando useresti `EXISTS` o `NOT EXISTS` invece di `IN` o di un join?

### Come funzionano `GROUP BY`, `COUNT`, `SUM`, `AVG`, `MIN` e `MAX` con valori `NULL`?

### Come individueresti i clienti senza ordini evitando i problemi dovuti ai valori `NULL`?

### Come eviteresti che un join uno-a-molti moltiplichi le righe e alteri il risultato di un'aggregazione?

## 5. QUERY AVANZATE, CTE, WINDOW FUNCTION E PAGINAZIONE

### In quali condizioni una CTE può essere materializzata e quale effetto può avere sull'ottimizzazione?

### Qual è la differenza tra una subquery correlata e una subquery non correlata?

### Cosa sono le window function e in cosa differiscono da `GROUP BY`?

### Come useresti `LAG()`, `LEAD()` e `PARTITION BY` per confrontare eventi successivi?

### Come realizzeresti una paginazione keyset con ordinamento stabile su `created_at` e `id`?

### Come recupereresti l'ultima riga per ciascun gruppo confrontando `DISTINCT ON`, window function e join?

## 6. INSERT, UPDATE, DELETE E UPSERT

### Come utilizzeresti `RETURNING` per ottenere i dati modificati da una scrittura?

### Come funziona `INSERT ... ON CONFLICT DO UPDATE` e quale ruolo svolge la pseudo-tabella `EXCLUDED`?

### Quali vincoli o indici servono per individuare in modo affidabile un conflitto durante un upsert?

### Qual è la differenza tra salvare molte righe singolarmente, con batch JDBC e con `COPY`?

### Come gestiresti l'importazione di grandi volumi di dati limitando lock, transazioni troppo lunghe ed errori parziali?

## 7. INDICI: PRINCIPI E TIPOLOGIE

### Quali vantaggi e costi comportano gli indici in termini di letture, scritture e spazio occupato?

### Come funziona un indice B-tree e per quali operatori è generalmente adatto?

### Quali differenze ci sono tra indici B-tree, Hash, GIN, GiST, SP-GiST e BRIN?

### Quando useresti un indice GIN su una colonna `jsonb` o su un array?

### Quando un indice BRIN può essere più conveniente di un B-tree?

### Qual è la differenza tra un indice parziale e un indice su espressione?

### Quando sceglieresti `CREATE INDEX CONCURRENTLY` e quali compromessi comporta?

## 8. INDICI COMPOSTI E PROGETTAZIONE DEGLI INDICI

### Perché l'ordine delle colonne in un indice B-tree composto è importante?

### Come progetteresti un indice per una query con uguaglianze, un intervallo temporale e un `ORDER BY`?

### Quando un indice può soddisfare l'ordinamento evitando un nodo `Sort`?

### Cos'è un covering index realizzato con `INCLUDE` e quando può favorire un index-only scan?

### Quali condizioni legate alla visibility map possono richiedere accessi alla heap anche durante un index-only scan?

### Come influiscono cardinalità, selettività e distribuzione dei valori sulla convenienza di un indice?

### Come individueresti indici ridondanti, poco usati o costosi da mantenere prima di eliminarli?

## 9. EXPLAIN, QUERY PLANNER E OTTIMIZZAZIONE

### Qual è la differenza tra `EXPLAIN`, `EXPLAIN ANALYZE` ed `EXPLAIN (ANALYZE, BUFFERS)`?

### Come interpreteresti `cost`, `rows`, `width` e i tempi effettivi di un piano?

### Quali differenze ci sono tra `Seq Scan`, `Index Scan`, `Index Only Scan` e `Bitmap Heap Scan`?

### Come funzionano i join `Nested Loop`, `Hash Join` e `Merge Join`?

### Quali informazioni ricaveresti dai nodi `Sort`, `Aggregate`, `HashAggregate` e `Materialize`?

### Perché PostgreSQL può scegliere una scansione sequenziale anche se esiste un indice?

### Come influiscono le statistiche raccolte da `ANALYZE` e le extended statistics sulla scelta dei piani?

### Come analizzeresti una query lenta distinguendo problemi di indici, I/O, ordinamenti, memoria e lock?

## 10. TRANSAZIONI, ACID, MVCC E ISOLAMENTO

### Cos'è una transazione e cosa significano le proprietà ACID?

### Cos'è MVCC e perché PostgreSQL conserva versioni diverse di una riga?

### Come determina PostgreSQL quali versioni delle righe sono visibili a una transazione?

### Qual è la differenza tra `READ COMMITTED`, `REPEATABLE READ` e `SERIALIZABLE` in PostgreSQL?

### Che cosa sono dirty read, non-repeatable read, phantom read e serialization anomaly?

### Quali anomalie può prevenire `SERIALIZABLE` e come gestiresti un errore `serialization_failure`?

### Perché una transazione lunga può interferire con il recupero delle versioni obsolete delle righe?

## 11. LOCK, CONCORRENZA E OPTIMISTIC LOCKING

### Qual è la differenza tra lock a livello di tabella, di riga e advisory lock?

### Quali differenze ci sono tra `FOR UPDATE`, `FOR NO KEY UPDATE`, `FOR SHARE` e `FOR KEY SHARE`?

### Come funzionano `NOWAIT` e `SKIP LOCKED` e quando useresti quest'ultimo in una coda di lavoro?

### Cos'è un deadlock, come lo riconosce PostgreSQL e come lo eviteresti?

### Perché una sequenza `SELECT` seguito da `UPDATE` può causare un lost update?

### Come implementeresti l'optimistic locking con una colonna `version`?

### Come decrementeresti la disponibilità di un prodotto evitando quantità negative sotto concorrenza?

### Come diagnosticheresti una richiesta bloccata usando `pg_locks` e `pg_stat_activity`?

## 12. IDEMPOTENZA, EVENTI DUPLICATI E SCRITTURE FUORI ORDINE

### Come progetteresti una chiave di idempotenza e un vincolo `UNIQUE` per impedire elaborazioni duplicate?

### Come distingueresti un conflitto di unicità atteso da un errore applicativo inatteso?

### Come applicheresti un evento solo se la sua versione è più recente di quella memorizzata?

### Quali differenze ci sono tra usare un timestamp e un numero di sequenza per gestire eventi fuori ordine?

### Come gestiresti snapshot completi rispetto ad aggiornamenti incrementali ricevuti in ordine errato?

### Come renderesti atomiche la registrazione di un evento in una tabella Inbox e la modifica dei dati di business?

### Come implementeresti il pattern Transactional Outbox utilizzando PostgreSQL e un publisher Kafka?

### Come testeresti retry, messaggi duplicati, race condition e crash tra commit PostgreSQL e commit degli offset Kafka?

## 13. VACUUM, AUTOVACUUM, STATISTICHE E MANUTENZIONE

### Qual è la differenza tra `VACUUM`, `VACUUM FULL` e `ANALYZE`?

### Cos'è autovacuum e quali problemi può causare una sua configurazione inadeguata?

### Cos'è il table bloat e come valuteresti se una tabella o un indice necessita di manutenzione?

### Cos'è un HOT update e quali condizioni ne permettono l'utilizzo?

## 14. WAL, DURABILITÀ, BACKUP E REPLICA

### Qual è la relazione tra WAL, checkpoint e recupero dopo un crash?

### Quali differenze ci sono tra backup logico con `pg_dump` e backup fisico con `pg_basebackup`?

### Qual è la differenza tra replica fisica e replica logica?

### Quali differenze ci sono tra replica asincrona e replica sincrona?

### Cos'è il replication lag e quali conseguenze può avere su un'applicazione che legge da una replica?

## 15. PARTIZIONAMENTO, SCALABILITÀ E MIGRAZIONI

### Quali differenze ci sono tra partizionamento `RANGE`, `LIST` e `HASH`?

### Cos'è il partition pruning e quali condizioni ne favoriscono l'utilizzo?

### Quali vincoli esistono per le chiavi `PRIMARY KEY` e `UNIQUE` nelle tabelle partizionate?

### Quando il partizionamento migliora davvero le prestazioni e quando aggiunge soltanto complessità?

### Quali differenze ci sono tra connection pooling, replica di lettura, partizionamento e sharding?

### Come introdurresti una nuova colonna obbligatoria senza bloccare a lungo una tabella molto grande?

### Quali rischi comporta un `ALTER TABLE` in produzione e come valuteresti durata, lock e possibilità di rollback?

## 16. FUNZIONI, TRIGGER, VISTE ED ESTENSIONI

### Come utilizzeresti una funzione memorizzata e quando preferiresti implementare la logica nel backend?

### Quali problemi possono causare trigger nascosti o concatenati sulla leggibilità e sulle prestazioni?

### A cosa serve l'istruzione `LISTEN/NOTIFY` e quali limiti presenta rispetto a un broker di messaggi?

## 17. SICUREZZA, CONFIGURAZIONE E OSSERVABILITÀ

### Come funzionano `GRANT`, `REVOKE` e i privilegi sugli schema e sulle tabelle?

### Cos'è la Row-Level Security e come può limitare l'accesso ai dati di tenant differenti?

### Come proteggeresti le connessioni PostgreSQL con TLS e la gestione delle credenziali?

### Quali informazioni ricaveresti da `pg_stat_activity`, `pg_stat_database` e `pg_stat_user_tables`?

### Come useresti `pg_stat_statements` per identificare le query più costose?

### Quali effetti possono avere `work_mem`, `shared_buffers` e un numero eccessivo di connessioni?

### Come distingueresti problemi di CPU, memoria, I/O, connessioni e lock durante un rallentamento?

## 18. POSTGRESQL CON JAVA, JDBC E SPRING DATA

### Come mapperesti correttamente `numeric`, `UUID`, `timestamptz` e `jsonb` in un'applicazione Java?

### Quali differenze ci sono tra `BigDecimal`, `double` e `long` nella gestione di importi monetari?

### Come funzionano le query parametrizzate con JDBC e perché sono preferibili alla concatenazione di SQL?

### Come funziona un connection pool come HikariCP e quali problemi può creare una sua configurazione errata?

### Quali effetti hanno propagation e isolation di `@Transactional` sulle transazioni PostgreSQL?

### Perché una chiamata interna alla stessa classe può impedire l'applicazione di `@Transactional` con i proxy Spring?

### Come implementeresti un optimistic locking con `@Version` e come gestiresti un conflitto?

### Qual è la differenza tra dirty checking JPA e aggiornamenti eseguiti con query SQL esplicite?

### Come riconosceresti e risolveresti un problema N+1 in Hibernate?

### Quali problemi possono nascere combinando paginazione e `JOIN FETCH` su collezioni?

### Come gestiresti migrazioni dello schema con Flyway o Liquibase durante un rolling deployment?

### Come progetteresti test di integrazione che riproducano davvero isolamento, locking, rollback e concorrenza di PostgreSQL?
