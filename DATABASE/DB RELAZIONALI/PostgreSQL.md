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

![][img-base64]

[img-base64]: data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAgUAAADdCAYAAAArbgFmAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAAEnQAABJ0Ad5mH3gAACl+SURBVHhe7d15cBzXYSbwr4+ZnhMDYHCQAEFQpCiJlETqsnU7ji1vJDs+1pt1NluOk01l4+xW7NiJYqeSyJEdK7EdbeI4hyxLsqhbkUzrPkxKoiRSpHifAEkQB3HfwNwzfe8fwIBAkwBJYAYYYL5fFauk95ozw3nT3V+/fv2eYNu2DSIiIip6orOAiIiIihNDAREREQEMBURERJTFUEBEREQAQwERERFlMRQQERERwFBAREREWQwFREREBDAUEBERURZDAREREQEMBURERJTFUEBEREQAQwERERFlMRQQERERwFBAREREWQwFREREBDAUEBERURZDAREREQEMBURERJTFUEBEREQAQwERERFlMRQQERERwFBAREREWQwFREREBDAUEBERURZDAREREQEMBURERJTFUEBEREQAAMG2bdtZWOhs24ZlWc5iKhCiKEIQBGcxEREVuEUTCmzbRiSWRFI1YUCEDRGiyBNPobEsGwIsyLDgVySUlvgZEIiIFolFEQrSmQwGoioExQ9Zlp3VVKAMw4CtJlEVUuD1eJzVRERUYAo+FMSTKQynbLi9fmcVLRJaOomwT0DQ73NWERFRASnogYaapmE4aTIQLHJurx/DSROapjmriIiogBR0KBiKpuH2BZ3FtAi5fUEMRdPOYiIiKiAFGwo0TYMuuJ3FtIjpgpu9BUREBaxgQ0EspUJWODhtKZEVD2Ip1VlMREQFomBDgW5YfJRtiREEAbrB+SWIiApVwYYCq6CfiaDZYrsSERWugg0FRERENL8YCoiIiAhgKCAiIqIshoI5iKc1GObZA+fiaQ2qbiKaVDGb+SKne92spKpD1czzbpcLumHl/T2IiKgwFEUoGIik8I2fvYukqk/577n60fP70Ngx4izGj57fh13He/G3T+1CSjv3+2Q0AwdbBs55wp3udbMee6sR7zd0nXc7p1M9EfSNJJ3FZ5n82V7d04r9zQPOTYiIaAkqilAwncOtg7jvmd1o6h5FRjOwaWsDfvjcXgxEUugciuOJtxvxb68cwpv7T0+54t/T1If7N+9D3+jYCXYknsGPXzyA1/a2wXQMrzdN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

Una tupla nell'heap rappresenta una **versione fisica di una riga**. 

Contiene sia i dati applicativi sia alcuni metadati utilizzati da POSTGRESQL

per la gestione della concorrenza. 

Attraverso MVCC (Multi-Version Concurrency Control), 

un UPDATE genera una nuova versione della riga mantenendo temporaneamente quella

precedente, per garantire la corretta visibilità dei dati alle transazioni concorrenti.

Le versioni obsolete vengono successivamente reuperate attraverso meccanismi come **VACUUM**.

## 2. TIPI DI DATI, NULL, DATE E JSONB

### Quali differenze ci sono tra `smallint`, `integer`, `bigint`, `numeric` e i tipi a virgola mobile?

### Come funziona il valore `NULL` e perché le espressioni SQL seguono una logica a tre valori?

### Qual è la differenza tra `timestamp` e `timestamptz` e come gestiresti i fusi orari in un backend Java?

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
