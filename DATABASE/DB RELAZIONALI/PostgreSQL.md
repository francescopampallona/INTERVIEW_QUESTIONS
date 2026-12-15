# POSTGRESQL — DOMANDE DA COLLOQUIO

**Guida allo studio · 120 domande con risposta · 18 capitoli**

Questa guida segue un ordine di un negozio online, dalla lettura del catalogo all'invio di un evento Kafka. Il filo conduttore è l'ordine **42**. Anna compra due tazze da 10 euro e due libri da 15 euro. Il prezzo pagato è 50 euro. Il totale cambierebbe se il prodotto diventasse più caro? Come si evita di sottrarre due volte la stessa merce? Perché una query può restituire 100 euro per quell'ordine? Le risposte collegano i concetti del database a decisioni concrete nel backend.

**Come studiare**

1. Leggi la domanda e prova a rispondere a voce. Se ti manca il significato di un termine, parti dal [lessico essenziale](#lessico).
2. Leggi la spiegazione, poi copri il risultato di una query e prova a prevederlo. Verifica sui dati del [laboratorio](#laboratorio). Per le prove su più connessioni segui la [variante condivisa](#condiviso).
3. Alla fine di un capitolo prova la domanda di ripasso senza guardare gli appunti. In un colloquio, parti dalla definizione, racconta l'esempio e spiega quale errore eviteresti.

**Ambiente di riferimento.** Gli esempi SQL fanno riferimento a PostgreSQL 17. Le funzionalità di versioni successive sono indicate esplicitamente. Per Java il riferimento è Java 21 con JDBC e, dove indicato, Spring Boot 3.5 e Hibernate 6. Gli esempi dei capitoli sono indipendenti, alcuni usano solo frammenti di un programma. Per riprodurre le prove che modificano i dati, riparti dai valori iniziali indicati. Usa un database separato per gli esercizi. Soltanto il laboratorio in fondo è pensato per essere eseguito dall'inizio alla fine nella stessa sessione.

<a id="indice"></a>

## Indice

| Capitolo | Domande | Obiettivo di studio |
| --- | ---: | --- |
| [1. Fondamenti e architettura](#cap-1) | 6 | Seguire una richiesta dal client alla riga su disco. |
| [2. Tipi, NULL, date e JSONB](#cap-2) | 6 | Scegliere tipi coerenti con il significato dei dati. |
| [3. Relazioni e vincoli](#cap-3) | 8 | Impedire al database di accettare dati incoerenti. |
| [4. Query, JOIN e aggregazioni](#cap-4) | 6 | Contare e sommare al livello corretto. |
| [5. CTE, finestre e paginazione](#cap-5) | 6 | Confrontare righe senza perdere il dettaglio. |
| [6. Scritture e upsert](#cap-6) | 5 | Controllare l'esito di una modifica. |
| [7. Tipi di indice](#cap-7) | 7 | Scegliere una struttura adatta al confronto. |
| [8. Indici composti](#cap-8) | 7 | Abbinare colonne, filtri e ordinamento. |
| [9. EXPLAIN e ottimizzazione](#cap-9) | 8 | Leggere le stime e confrontarle con i dati misurati. |
| [10. Transazioni e MVCC](#cap-10) | 7 | Prevedere cosa vede una seconda sessione. |
| [11. Lock e concorrenza](#cap-11) | 8 | Proteggere scorte e coordinare gli scheduler. |
| [12. Idempotenza, Inbox e Outbox](#cap-12) | 8 | Affrontare duplicati e interruzioni tra database e Kafka. |
| [13. VACUUM e manutenzione](#cap-13) | 4 | Capire quando lo spazio diventa riutilizzabile. |
| [14. WAL, backup e replica](#cap-14) | 5 | Distinguere recupero dei dati e disponibilità del servizio. |
| [15. Partizionamento e migrazioni](#cap-15) | 7 | Valutare costi e rischi dei cambi di schema. |
| [16. Funzioni, trigger e notifiche](#cap-16) | 3 | Decidere dove eseguire una regola. |
| [17. Permessi e osservabilità](#cap-17) | 7 | Limitare gli accessi e diagnosticare attese. |
| [18. Java, JDBC e Spring Data](#cap-18) | 12 | Collegare il comportamento di PostgreSQL al codice Java. |

[Laboratorio SQL e cinque esercizi con soluzioni](#laboratorio) · [Prove con due sessioni](#condiviso)

<a id="lessico"></a>

## Lessico essenziale

| Termine | Significato pratico |
| --- | --- |
| Client, server e sessione | Il client invia richieste, per esempio da Java. Il server le esegue. La sessione conserva il contesto di una connessione aperta. |
| Query | Richiesta inviata al database. Una `SELECT` restituisce un insieme di righe, che può anche essere vuoto. |
| Tipo e vincolo | Il tipo stabilisce quali valori si possono rappresentare. Un vincolo aggiunge una regola, per esempio che la quantità sia positiva. |
| Chiave e riferimento | Un ID distingue una riga. Un riferimento collega quella riga a un'altra, come `ordini.cliente_id` che punta a `clienti.id`. |
| Indice | Struttura aggiuntiva che aiuta a trovare dati. Per mantenerla aggiornata si spende lavoro a ogni scrittura che la interessa. |
| Transazione | Insieme di modifiche da confermare con `COMMIT` oppure annullare con `ROLLBACK`. Con l'autocommit attivo una singola istruzione riuscita viene confermata automaticamente, salvo che si apra una transazione esplicita con `BEGIN`. |
| Concorrenza e lock | Più operazioni si sovrappongono nel tempo. Un lock è una prenotazione temporanea che può fare attendere un'operazione incompatibile. |
| Snapshot | Una fotografia logica. Nel database descrive quali versioni sono visibili a una lettura. In un messaggio può indicare lo stato completo di un oggetto. |
| Commit del database e degli offset Kafka | Il primo conferma una transazione sui dati. Il secondo registra da quale posizione un lettore riprenderà i messaggi. Sono operazioni distinte. |

**Come leggere il codice.** In SQL gli apici singoli delimitano testo, ad esempio `'PAGATO'`. Un punto separa il nome di una tabella o il suo alias da quello di una colonna, come in `o.id`. I commenti iniziano con `--` e il punto e virgola conclude un'istruzione. Nei frammenti applicativi i simboli `?`, `:nome` o `$1` rappresentano parametri da valorizzare con lo strumento corrispondente.

---

<a id="cap-1"></a>

## 1. FONDAMENTI E ARCHITETTURA DI POSTGRESQL

### Cos'è PostgreSQL e quali caratteristiche lo distinguono dagli altri database relazionali?

PostgreSQL è un **ORDBMS** (*Object-Relational Database Management System*) open source. È il programma che conserva i dati, riceve le richieste delle applicazioni e fa rispettare le regole definite sulle tabelle. **SQL** (*Structured Query Language*) è il linguaggio con cui scriviamo queste richieste.

Immagina di gestire un negozio. In una tabella ogni riga rappresenta un prodotto. Le colonne specificano quali informazioni conservare, per esempio nome, prezzo e disponibilità. Puoi chiedere «quali prodotti costano meno di 12 euro?» senza dire al server quali pagine leggere dal disco.

```sql
SELECT nome, prezzo
FROM prodotti
WHERE prezzo < 12;
```

`SELECT` sceglie le colonne da mostrare, `FROM` indica la tabella e `WHERE` stabilisce quali righe conservare. Con i dati del laboratorio ottieni la tazza da 10 euro.

PostgreSQL viene definito **object-relational** perché estende il modello relazionale permettendo, tra le altre cose, di definire tipi di dato personalizzati, operatori e funzioni. Tra le caratteristiche principali troviamo anche le seguenti.

- **Transazioni ACID.** Una transazione raggruppa operazioni che devono riuscire insieme. Le quattro garanzie di atomicità, coerenza, isolamento e durabilità sono spiegate con un acquisto nel capitolo 10.
- **MVCC**, controllo della concorrenza tramite più versioni. Un cliente può continuare a leggere l'ultimo prezzo confermato mentre un altro utente sta modificando quel prezzo.
- **Tipi di dato** come JSON, JSONB, UUID, array, enumerazioni e tipi geometrici. Un array contiene più valori dello stesso tipo, un'enumerazione limita la scelta a un insieme definito di valori.
- **Indici** di diverse tipologie. Sono strutture aggiuntive che permettono di trovare dati senza dover sempre scorrere tutte le righe.
- **Estensioni** come PostGIS per la gestione di informazioni geografiche, ad esempio per individuare punti vendita vicini a un indirizzo.

> **Risposta da colloquio**
>
> PostgreSQL è un sistema open source che gestisce dati relazionali tramite SQL. Posso collegare tabelle con chiavi esterne e raggruppare più scritture in un’unica transazione. Tra i suoi punti di forza ci sono la gestione della concorrenza con più versioni delle righe, i tipi come `jsonb` e la possibilità di aggiungere funzioni, tipi ed estensioni.

### Quali sono le principali differenze tra PostgreSQL e MongoDB nella modellazione e nell'accesso ai dati?

PostgreSQL utilizza principalmente un modello relazionale, mentre MongoDB utilizza un modello documentale.

Immaginiamo di modellare un e-commerce in cui ogni ordine contiene più articoli. L'ordine 42 comprende due tazze e due libri. Sono quattro pezzi, distribuiti su due righe d'ordine.

**1. Con PostgreSQL** potremmo utilizzare due tabelle, `ordini` e `righe_ordine`. Per recuperare l'ordine con gli articoli usiamo una `JOIN`, cioè un'operazione che abbina le righe delle due tabelle secondo una condizione.

```sql
SELECT o.id, o.stato, r.prodotto_id,
       r.quantita, r.prezzo
FROM ordini o
JOIN righe_ordine r ON r.ordine_id = o.id
WHERE o.id = 42;
```

`o` e `r` sono nomi brevi, detti *alias*. La condizione dopo `ON` collega ciascuna riga al proprio ordine. La query restituisce due righe. L'identificativo 42 e lo stato dell'ordine si ripetono per ciascun articolo, anche se nella tabella `ordini` compare un solo ordine 42.

**2. Con MongoDB** potremmo usare l'*embedding*, cioè includere l'elenco degli articoli nel documento dell'ordine. È una possibilità ragionevole se gli articoli sono pochi, per esempio una trentina al massimo, e li leggiamo quasi sempre insieme. Per recuperare il documento basta una ricerca per identificativo.

```javascript
db.ordini.findOne({ _id: 42 })
```

PostgreSQL può memorizzare documenti attraverso `jsonb` e possiamo interrogare direttamente il contenuto JSON. MongoDB supporta anche collegamenti tra raccolte tramite `$lookup`, validazione dello schema e transazioni multidocumento.

**Criterio di scelta.** Chiediti se le informazioni hanno vita autonoma. Il prezzo attuale di una tazza appartiene al catalogo. Il prezzo pagato da Anna deve restare nell'ordine anche se la tazza aumenta di prezzo. Questa distinzione vale in entrambi i modelli.

> **Risposta da colloquio**
>
> In PostgreSQL posso distribuire i dati fra tabelle collegate da chiavi esterne e combinarli con una `JOIN`. In MongoDB posso incorporare i dati nello stesso documento oppure usare riferimenti. Per un ordine con poche righe lette insieme valuterei l’incorporamento. Se le righe richiedono vincoli e interrogazioni indipendenti, preferirei tabelle separate.

### Come sono organizzati cluster PostgreSQL, database, schema, tabelle e righe?

| Livello | Che cosa rappresenta | Esempio |
| --- | --- | --- |
| Cluster | Insieme di database gestiti da una singola istanza del server PostgreSQL | Un'installazione di sviluppo anche su un solo computer |
| Database | Contenitore logico a cui si collega una sessione | `ecommerce` |
| Schema | Spazio dei nomi che raggruppa oggetti in un database | `vendite`, `magazzino` |
| Tabella | Struttura dei dati definita attraverso colonne, tipi e vincoli | `vendite.ordini` |
| Riga | Singola occorrenza dei dati contenuti nella tabella | L'ordine 42 |

Uno spazio dei nomi serve a distinguere oggetti con lo stesso nome. `vendite.ordini` e `acquisti.ordini` possono coesistere. Una connessione lavora direttamente con un database alla volta. Se ha i permessi, può leggere più schemi di quel database nella stessa query.

**Esempio autonomo.** Una volta collegati a un database di prova, possiamo creare gli schemi, definire una tabella e inserire una riga.

```sql
CREATE SCHEMA vendite;
CREATE SCHEMA magazzino;
```

```sql
CREATE TABLE vendite.ordini (
    id BIGINT PRIMARY KEY,
    stato VARCHAR(30)
);
```

```sql
INSERT INTO vendite.ordini
VALUES (42, 'CREATO');
```

`CREATE` definisce un oggetto, `INSERT` aggiunge una riga e `PRIMARY KEY` identifica ciascuna riga in modo univoco. Un secondo inserimento con lo stesso ID genera un errore. Se omettiamo `vendite.`, PostgreSQL cerca la tabella negli schemi indicati dal parametro `search_path`, nell'ordine configurato.

> **Risposta da colloquio**
>
> Un cluster PostgreSQL è l’insieme dei database gestiti da una singola istanza, anche su una sola macchina. Ogni connessione accede direttamente a un database. Al suo interno gli schemi organizzano oggetti come le tabelle. Ogni tabella definisce colonne e vincoli, e ogni riga rappresenta un singolo elemento, per esempio un ordine.

### Quali ruoli svolgono il processo principale del server, i processi backend e i processi di background?

PostgreSQL utilizza un'**architettura multiprocesso**. Un processo è un programma in esecuzione a cui il sistema operativo assegna risorse. Una sessione è il dialogo tra un client e il database, dall'apertura della connessione alla sua chiusura.

1. **Processo principale, o postmaster.** Rimane in ascolto, accetta le richieste di connessione, avvia i processi backend e supervisiona il server, compresi avvio e arresto.
2. **Processi backend.** Ogni connessione fisica diretta ha un processo dedicato. Riceve le istruzioni SQL, analizza sintassi e permessi, sceglie come recuperare i dati, esegue le operazioni, gestisce transazioni e blocchi e restituisce i risultati.
3. **Processi di background.** Svolgono le attività di manutenzione e scrittura che servono al database mentre le applicazioni continuano a lavorare.

| Processo | Che cosa fa |
| --- | --- |
| Background writer | Scrive progressivamente nei file dati le pagine modificate in memoria. |
| WAL writer | Scrive periodicamente il registro delle modifiche, chiamato *Write-Ahead Log* o WAL. Aiuta a recuperare il lavoro confermato dopo un arresto improvviso. |
| Checkpointer | Coordina salvataggi periodici che limitano il lavoro necessario al riavvio. |
| Autovacuum | Avvia interventi per rendere riutilizzabile lo spazio delle vecchie versioni e per aggiornare le informazioni che guidano la scelta dei piani di esecuzione. |

**Collegamento con Spring Boot.** Cento connessioni fisiche dirette aperte corrispondono normalmente a cento processi backend client, oltre ai processi di sistema. Se cento richieste HTTP condividono un insieme di dieci connessioni riutilizzabili, il server può servire quelle richieste usando dieci connessioni. Le richieste che non trovano una connessione libera aspettano. Il capitolo 18 spiega come funziona questo insieme, detto *connection pool*.

> **Risposta da colloquio**
>
> Il processo principale accetta le connessioni e supervisiona gli altri processi. Ogni connessione fisica diretta ha un backend che esegue le query e gestisce le transazioni. I processi di background si occupano, tra le altre cose, di scrivere i dati su disco, registrare le modifiche e recuperare lo spazio delle vecchie versioni.

### Qual è la differenza tra una tabella ordinaria, una vista e una vista materializzata?

Una **tabella ordinaria** memorizza fisicamente i dati. Le istruzioni `INSERT`, `UPDATE` e `DELETE` servono rispettivamente per aggiungere, modificare ed eliminare righe.

Una **vista** (*view*) è una query SQL memorizzata nel database. Possiamo usarla per semplificare e riutilizzare query complesse.

```sql
CREATE VIEW ordini_pagati AS
SELECT id, cliente_id, totale
FROM ordini
WHERE stato = 'PAGATO';
```

Possiamo interrogarla come una tabella.

```sql
SELECT * FROM ordini_pagati;
```

La vista ordinaria conserva la definizione della query. Quando la usiamo, PostgreSQL ricava i risultati dai dati visibili alla nostra transazione. Nel laboratorio gli ordini pagati sono 41 e 42.

Una **vista materializzata** conserva anche il risultato calcolato. Immagina di dover sommare milioni di ordini per una dashboard aggiornata ogni notte. Possiamo calcolare la somma una volta e leggerla più volte.

```sql
CREATE MATERIALIZED VIEW riepilogo_pagamenti AS
SELECT cliente_id, sum(totale) AS incasso
FROM ordini
WHERE stato = 'PAGATO'
GROUP BY cliente_id;

SELECT * FROM riepilogo_pagamenti;
REFRESH MATERIALIZED VIEW riepilogo_pagamenti;
```

Se Luca paga l'ordine 43 e il pagamento viene confermato, una nuova lettura della vista ordinaria in `READ COMMITTED` lo include. Il riepilogo materializzato resta fermo al risultato precedente finché non viene aggiornato con `REFRESH`. In cambio di letture potenzialmente più veloci si pagano spazio su disco, tempo di aggiornamento e un possibile ritardo dei dati.

> L'esempio della vista materializzata richiede tabelle permanenti in un database di prova. Per riusare i dati del laboratorio in quel caso, segui la variante per più sessioni indicata in appendice.

> **Risposta da colloquio**
>
> Una tabella conserva i dati. Una vista ordinaria conserva una query e ricava il risultato dai dati visibili quando la interrogo. Una vista materializzata conserva anche il risultato calcolato. La userei per un report costoso consultato spesso, se posso accettare che i dati restino fermi fino al successivo `REFRESH`.

### Quali sono i ruoli di heap, pagine e tuple nella memorizzazione fisica delle righe?

L'**heap** è la struttura predefinita con cui PostgreSQL conserva le righe di una tabella ordinaria. Le righe non sono mantenute automaticamente in ordine di chiave primaria. La chiave primaria crea normalmente un indice B-tree univoco separato dall'heap. Per ottenere un ordine garantito devi specificare `ORDER BY`.

**Pagine.** PostgreSQL organizza fisicamente tabelle e indici in blocchi di dimensione fissa chiamati pagine. La dimensione predefinita è 8 KiB, cioè 8.192 byte. Una pagina della tabella contiene un'intestazione di controllo, un elenco di posizioni che permettono di trovare le tuple, spazio libero e le tuple stesse.

**Tuple.** Una tupla nell'heap rappresenta una **versione fisica di una riga**. Contiene i dati applicativi e informazioni che PostgreSQL usa per gestire la concorrenza.

<img width="517" height="221" alt="tuple" src="https://github.com/user-attachments/assets/473089a3-70c2-4b7b-8f2f-391bde5db21f" />

Supponi che la tazza da 10 euro passi a 12 euro. L'ID del prodotto rimane 7. Attraverso MVCC, un `UPDATE` genera una nuova versione della riga mantenendo temporaneamente la precedente. Chi sta ancora leggendo una fotografia dei dati precedente alla modifica può vedere 10 euro, mentre una nuova lettura dopo la conferma può vedere 12.

```sql
SELECT id, prezzo, ctid, xmin
FROM prodotti
WHERE id = 7;
```

`ctid` indica in quale pagina e posizione si trova la versione corrente per questa lettura. `xmin` identifica la transazione che l'ha creata. Il primo può cambiare dopo un aggiornamento. Per riconoscere il prodotto nel tempo usa quindi la chiave `id`. Quando nessuno ha più bisogno della vecchia versione, meccanismi come `VACUUM` ne rendono lo spazio riutilizzabile.

> **Risposta da colloquio**
>
> L’heap è la struttura predefinita che contiene i dati di una tabella. È diviso in pagine, normalmente da 8 KiB. Ogni pagina può contenere più tuple, cioè versioni fisiche delle righe. Quando eseguo un `UPDATE`, PostgreSQL crea una nuova versione e conserva la precedente finché può servire alle altre transazioni.

**Per approfondire** · [Architettura](https://www.postgresql.org/docs/17/tutorial-arch.html) · [Schemi](https://www.postgresql.org/docs/17/ddl-schemas.html) · [Viste materializzate](https://www.postgresql.org/docs/17/rules-materializedviews.html) · [Pagine e tuple](https://www.postgresql.org/docs/17/storage-page-layout.html) · [Modellazione MongoDB](https://www.mongodb.com/docs/manual/data-modeling/)

<details>
<summary><strong>Ripasso · </strong>Se cento richieste usano un pool da dieci connessioni, quanti backend possono impegnare tramite quel pool?</summary>

Al massimo dieci backend client diretti. Una richiesta può aspettare una connessione libera.

</details>

[↑ Indice](#indice) · [Laboratorio SQL](#laboratorio)

---

<a id="cap-2"></a>

## 2. TIPI DI DATI, NULL, DATE E JSONB

### Quali differenze ci sono tra `smallint`, `integer`, `bigint`, `numeric` e i tipi a virgola mobile?

I **tipi interi** si differenziano per dimensione e intervallo di rappresentazione. Prima di scegliere, chiediti se i dati ammettono frazioni e quale valore massimo prevedi nell'intera vita dell'applicazione.

| Tipo | Spazio | Valori o precisione | Tipo Java tipico |
| --- | --- | --- | --- |
| `smallint` | 2 byte | Da −32.768 a 32.767 | `Short` |
| `integer` | 4 byte | Da −2.147.483.648 a 2.147.483.647 | `Integer` |
| `bigint` | 8 byte | Da −2⁶³ a 2⁶³ − 1 | `Long` |
| `numeric(p,s)` | Variabile | Decimale esatto con precisione e scala configurabili | `BigDecimal` |
| `real` | 4 byte | Circa 6 cifre significative | `Float` |
| `double precision` | 8 byte | Circa 15 cifre significative | `Double` |

Per gli **importi monetari** userei `numeric` lato PostgreSQL e `BigDecimal` lato Java. In `numeric(10,2)` la precisione 10 è il numero massimo di cifre complessive e la scala 2 indica quante cifre conservare dopo la virgola. Rimangono otto cifre per la parte intera. PostgreSQL arrotonda alla scala dichiarata e poi verifica se il risultato rientra nell'intervallo.

```sql
SELECT 19.995::numeric(10,2) AS prezzo,    -- 20.00
       5 / 2 AS divisione_intera,          -- 2
       5::numeric / 2 AS divisione_esatta; -- 2.5
```

`::` chiede di convertire un valore nel tipo indicato, operazione detta *cast*. Nel secondo calcolo entrambi gli operandi sono interi, perciò la divisione scarta la parte frazionaria. Nel terzo convertiamo il 5 prima della divisione.

**Real e double precision** utilizzano una rappresentazione binaria approssimata, generalmente più efficiente nelle operazioni computazionali. Sono utili per misure come la temperatura. Con i decimali monetari anche una differenza molto piccola può cambiare l'arrotondamento finale. Il capitolo 18 riprende il problema nel codice Java.

> **Risposta da colloquio**
>
> `smallint`, `integer` e `bigint` occupano rispettivamente 2, 4 e 8 byte e rappresentano intervalli crescenti di numeri interi. Per gli importi userei `numeric`, che permette calcoli decimali esatti, insieme a `BigDecimal` in Java. Per misure che ammettono una piccola approssimazione sceglierei `real` o `double precision`.

### Come funziona il valore `NULL` e perché le espressioni SQL seguono una logica a tre valori?

In PostgreSQL e in SQL in generale, `NULL` è un marcatore che indica un'informazione mancante, sconosciuta o non applicabile. Uno sconto pari a zero è un importo conosciuto. Uno sconto ancora da calcolare può essere `NULL`.

Proprio perché il valore è sconosciuto, un confronto che lo coinvolge spesso non può essere giudicato semplicemente vero o falso. Da qui deriva la logica a tre valori, detta anche *three-valued logic* o 3VL. I risultati sono **TRUE, FALSE e UNKNOWN**. SQL rappresenta quest'ultimo risultato con un valore booleano nullo.

| Espressione | Risultato | Motivo |
| --- | --- | --- |
| `NULL = NULL` | UNKNOWN | Due valori sconosciuti potrebbero essere diversi. |
| `NULL IS NULL` | TRUE | Si sta verificando l'assenza del valore. |
| `TRUE AND NULL` | UNKNOWN | L'altra condizione potrebbe cambiare l'esito. |
| `FALSE AND NULL` | FALSE | Per un AND basta una condizione falsa. |
| `TRUE OR NULL` | TRUE | Per un OR basta una condizione vera. |

**Una clausola `WHERE` conserva solo le righe per cui la condizione è vera.** Nel negozio di prova l'ordine 44 è stato effettuato da un ospite, quindi il suo `cliente_id` è nullo.

```sql
SELECT id FROM ordini WHERE cliente_id <> 1 ORDER BY id;
-- 43

SELECT id FROM ordini WHERE cliente_id IS DISTINCT FROM 1 ORDER BY id;
-- 43 e 44

SELECT id FROM ordini WHERE cliente_id IS NULL;
-- 44
```

`<>` significa «diverso da». `IS DISTINCT FROM` consente di confrontare anche valori mancanti, trattando due valori nulli come uguali. Per capire perché `NOT IN` può restituire zero righe in presenza di un solo `NULL`, vedi l'esempio sui clienti senza ordini nel capitolo 4.

> **Risposta da colloquio**
>
> `NULL` indica un dato mancante o sconosciuto. Se confronto due valori sconosciuti, non posso stabilire se siano uguali. Per questo SQL ammette un terzo risultato logico, `UNKNOWN`, oltre a vero e falso. Poiché `WHERE` conserva solo le righe per cui la condizione è vera, per cercare un dato mancante uso `IS NULL`.

### Qual è la differenza tra `timestamp` e `timestamptz` e come gestiresti i fusi orari in un backend Java?

**`timestamptz` salva un istante assoluto nel tempo** normalizzato in UTC, il tempo universale coordinato. **`timestamp` salva una data e un'ora locali** senza alcun fuso orario.

Supponi che un pagamento avvenga alle 15:00 in Italia in un giorno con ora legale. L'offset `+02:00` indica che l'orologio è due ore avanti rispetto a UTC. Le 15:00 italiane e le 13:00 UTC identificano quindi lo stesso istante.

```sql
SELECT TIMESTAMPTZ '2026-07-10 15:00+02'
     = TIMESTAMPTZ '2026-07-10 13:00+00' AS stesso_istante;
-- true
```

PostgreSQL presenta quel momento nel fuso della sessione. Se inserisci un valore `timestamptz` senza offset o zona, il server assume il fuso impostato in `TimeZone`. L'offset originale e il nome della zona non si recuperano dall'istante memorizzato. In un letterale dichiarato `TIMESTAMP`, invece, un eventuale offset scritto nella stringa viene ignorato.

**Il caso dell'ora legale.** Quando in autunno l'orologio torna dalle 03:00 alle 02:00, in Italia le 02:30 ricorrono due volte. Un pagamento alle 02:30 con offset +02 precede di un'ora un pagamento alle 02:30 con offset +01. Salvando soltanto data e ora locali si perde la distinzione.

Lato Java uso `Instant` per gli istanti nel dominio. Con il driver JDBC di PostgreSQL, che collega il programma Java al database, leggo un `timestamptz` come `OffsetDateTime` e posso convertirlo.

```java
Instant istante = rs.getObject("created_at", OffsetDateTime.class).toInstant();
ZonedDateTime inItalia = istante.atZone(ZoneId.of("Europe/Rome"));
```

`rs` è il risultato della query, posizionato sulla riga corrente. Riservo `LocalDateTime` ai valori locali. Per una procedura che parte **ogni giorno alle 09:00 italiane**, conservo l'ora e il nome `Europe/Rome`. La zona contiene le regole del cambio d'ora. Un offset fisso o un intervallo esatto di 24 ore potrebbero spostare l'esecuzione di un'ora.

> **Risposta da colloquio**
>
> `timestamp` rappresenta una data e un’ora locali. `timestamptz` identifica un istante preciso e lo mostra nel fuso della sessione, senza conservare il fuso originale. In Java userei `Instant` per un pagamento e `LocalDateTime` per un orario locale. Se conta anche la zona geografica, salverei separatamente un identificativo come `Europe/Rome`.

### Quando sceglieresti una chiave primaria di tipo `bigint`, `UUID` o un identificatore di dominio?

La **chiave primaria** è il valore, o la combinazione di valori, che distingue una riga da tutte le altre. Se due clienti si chiamano Anna, il nome da solo non basta. Un identificatore tecnico è creato apposta per riconoscere la riga. Una chiave naturale usa invece un codice che esiste già nel dominio.

| Scelta | Quando è utile | Compromesso |
| --- | --- | --- |
| `bigint` con sequenza | Un database assegna gli ID e molte tabelle li usano come riferimenti. | Occupa 8 byte. Due sistemi che partono entrambi da 1 possono generare lo stesso numero. |
| `uuid` | Più applicazioni devono creare identificatori indipendentemente, anche prima di salvare. | Occupa 16 byte. A parità di righe e struttura, i riferimenti e gli indici richiedono in genere più spazio. |
| Identificatore di dominio | Esiste un codice breve, unico, obbligatorio e stabile, ad esempio un codice valuta. | Se la regola cambia, bisogna considerare anche tutte le tabelle che lo usano come riferimento. |

La distinzione tra chiave tecnica e naturale riguarda il **significato**. Anche un codice di dominio può avere tipo `bigint`. Un UUID (*Universally Unique Identifier*) è un identificatore a 128 bit progettato per rendere estremamente improbabili le collisioni se generato correttamente.

Per un prodotto userei una chiave tecnica e un vincolo separato sul codice commerciale, chiamato SKU (*Stock Keeping Unit*). Ecco una definizione indipendente e ridotta.

```sql
CREATE TABLE catalogo_demo (
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    sku text NOT NULL UNIQUE,
    nome text NOT NULL
);
```

Se il codice commerciale viene corretto, le righe d'ordine continuano a riferirsi allo stesso ID. Per un evento Kafka generato dal servizio userei invece un UUID assegnato una sola volta e riutilizzato nei tentativi successivi.

PostgreSQL 17 offre `gen_random_uuid()` per gli UUID casuali di versione 4. Dal 18 è disponibile anche `uuidv7()`, che include una componente temporale. Questa può avvicinare i nuovi inserimenti nell'indice. Per stabilire l'ordine delle modifiche a uno specifico ordine userei comunque una versione progressiva, come vedremo nel capitolo 12.

> **Risposta da colloquio**
>
> Sceglierei un `bigint` con sequenza quando un unico database assegna gli identificativi e voglio chiavi compatte. Userei un UUID quando più servizi devono generare ID indipendentemente. Un codice di dominio è un buon candidato solo se è univoco, obbligatorio e stabile. Se può cambiare, preferisco una chiave tecnica e un vincolo `UNIQUE` sul codice.

### Quali differenze ci sono tra `serial`, `bigserial` e colonne `GENERATED ... AS IDENTITY`?

Una **sequenza** è un oggetto del database che distribuisce numeri a chi ne fa richiesta. Se due sessioni chiedono il prossimo numero alla stessa sequenza crescente appena creata, una può ricevere 1 e l'altra 2 senza dover prima leggere l'ultimo ID in tabella.

`serial` e `bigserial` sono abbreviazioni di PostgreSQL. Il server crea una colonna intera obbligatoria e una sequenza associata. Se ometti l'ID, il valore predefinito usa `nextval(...)` per richiedere il prossimo numero. `IDENTITY` esprime la generazione mediante la sintassi dello standard SQL.

| Dichiarazione | Tipo effettivo | Se l'applicazione invia un ID esplicito |
| --- | --- | --- |
| `serial` | `integer` | Accettato |
| `bigserial` | `bigint` | Accettato |
| `bigint GENERATED BY DEFAULT AS IDENTITY` | `bigint` | Ha precedenza sul valore automatico |
| `bigint GENERATED ALWAYS AS IDENTITY` | `bigint` | Rifiutato, salvo uso esplicito di `OVERRIDING SYSTEM VALUE` nell'inserimento |

Per una nuova tabella sceglierei di solito `ALWAYS` con `PRIMARY KEY`. La generazione automatica rende la colonna obbligatoria. È la chiave primaria a garantire l'unicità. Sceglierei `BY DEFAULT` se dovessi importare vecchi ID, controllando poi che la sequenza non generi numeri già occupati.

**Prova nella stessa sessione, senza altre transazioni aperte.** `BEGIN` apre una transazione, `RETURNING` mostra il valore assegnato e `ROLLBACK` annulla le modifiche della transazione.

```sql
CREATE TEMP TABLE prova_id (
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY
);

BEGIN;
INSERT INTO prova_id DEFAULT VALUES RETURNING id;  -- 1
ROLLBACK;
INSERT INTO prova_id DEFAULT VALUES RETURNING id;  -- 2
SELECT * FROM prova_id;                           -- una riga con id 2
```

La sequenza è avanzata anche se il primo inserimento è stato annullato. Un salto non dimostra che qualcuno abbia cancellato una riga. Anche l'ordine di conferma può differire dall'ordine degli ID. Se A riceve 10 e si ferma, B può ricevere 11 e confermare per prima.

> **Risposta da colloquio**
>
> `serial` e `bigserial` sono abbreviazioni di PostgreSQL che associano una sequenza a una colonna `integer` o `bigint`. Preferisco `IDENTITY`, che segue lo standard SQL. Con `ALWAYS` impedisco inserimenti accidentali di ID espliciti, mentre con `BY DEFAULT` li consento. Per garantire l’unicità aggiungo comunque una chiave primaria o un vincolo `UNIQUE`.

### Qual è la differenza tra `json` e `jsonb` e quando preferiresti una colonna JSONB a una tabella relazionale?

JSON (*JavaScript Object Notation*) è un formato in cui possiamo rappresentare oggetti composti da coppie chiave-valore, come `{"colore":"nero"}`. PostgreSQL verifica che il documento sia sintatticamente valido per entrambi i tipi.

- **`json`** conserva il testo originale, compresi spazi, ordine delle chiavi e ripetizioni. È utile se vuoi rileggere il testo così come è arrivato.
- **`jsonb`** trasforma il documento all'ingresso in una struttura binaria già analizzata. Richiede lavoro iniziale, ma facilita interrogazioni ripetute e supporta indici sul contenuto. L'ordine delle chiavi degli oggetti e gli spazi non sono conservati. Se la stessa chiave compare più volte rimane l'ultimo valore.

```sql
SELECT '{"x": 1, "x": 2}'::json,    -- entrambe le occorrenze
       '{"x": 1, "x": 2}'::jsonb;   -- {"x": 2}
```

Nel negozio di prova il prezzo è obbligatorio per ogni prodotto. La capacità in millilitri ha senso per una tazza, il numero di pagine per un libro. Terrei prezzo e codice in colonne tipizzate, con le rispettive regole. Userei `caratteristiche jsonb` per i dettagli variabili.

```sql
SELECT nome, caratteristiche ->> 'colore' AS colore
FROM prodotti
WHERE caratteristiche @> '{"capacita_ml":300}'::jsonb;
-- Tazza, nero
```

`@>` verifica che il documento contenga i dati indicati. `->` estrae un valore mantenendo il formato JSON, mentre `->>` restituisce testo. Per confrontare numericamente un valore estratto come testo lo converto prima in numero.

```sql
SELECT nome FROM prodotti
WHERE (caratteristiche ->> 'pagine')::integer >= 100;
-- Libro
```

Una chiave assente produce `NULL` in estrazione, quindi la tazza viene esclusa. Una stringa come `"molte"` causerebbe un errore nella conversione a intero. Se quel campo diventasse essenziale per confronti, vincoli e aggiornamenti, valuterei una colonna dedicata.

**Quando serve una tabella distinta?** Per le righe di un ordine voglio controllare che ogni prodotto esista, contare i pezzi venduti e aggiornare le righe separatamente. Una tabella con riferimenti ai prodotti semplifica questi compiti. Inserire tutti gli articoli in un documento farebbe concorrere le modifiche allo stesso ordine sulla stessa riga.

> **Risposta da colloquio**
>
> `json` conserva il testo originale, mentre `jsonb` elabora il documento all’inserimento e permette di indicizzarne il contenuto. Userei `jsonb` per attributi variabili letti insieme, come le caratteristiche di un prodotto. Sceglierei invece una tabella separata per elementi che richiedono chiavi esterne, vincoli specifici o aggiornamenti indipendenti.

**Per approfondire** · [Numeri](https://www.postgresql.org/docs/17/datatype-numeric.html) · [Logica a tre valori](https://www.postgresql.org/docs/17/functions-logical.html) · [Date e orari](https://www.postgresql.org/docs/17/datatype-datetime.html) · [pgJDBC](https://jdbc.postgresql.org/documentation/query/) · [UUIDv7 in PostgreSQL 18](https://www.postgresql.org/docs/18/release-18.html) · [Identity](https://www.postgresql.org/docs/17/ddl-identity-columns.html) · [Sequenze](https://www.postgresql.org/docs/17/functions-sequence.html) · [JSON](https://www.postgresql.org/docs/17/datatype-json.html)

<details>
<summary><strong>Ripasso · </strong>Perché due pagamenti italiani alle 02:30 possono avvenire a un'ora di distanza?</summary>

Al ritorno dall'ora legale l'ora locale si ripete. Gli offset distinguono due istanti diversi.

</details>

[↑ Indice](#indice) · [Laboratorio SQL](#laboratorio)

---

<a id="cap-3"></a>

## 3. MODELLAZIONE RELAZIONALE, SCHEMI E VINCOLI

### Come modelleresti le relazioni uno a uno, uno a molti e molti a molti?

Per ogni coppia di oggetti mi chiedo **quanti elementi di un tipo possono essere collegati a un singolo elemento dell'altro tipo**, in entrambe le direzioni. Questa proprietà si chiama *cardinalità*. Poi verifico se il collegamento è obbligatorio.

| Relazione | Esempio | Come la rappresento |
| --- | --- | --- |
| Uno a uno (1:1) | Un cliente può avere al massimo un profilo fedeltà. Ogni profilo appartiene a un cliente. | Uso `cliente_id` come chiave primaria del profilo e come riferimento a `clienti(id)`. |
| Uno a molti (1:N) | Anna può fare più ordini. Ogni ordine ha al massimo un cliente registrato. | Metto `cliente_id` in `ordini`. Lo stesso valore può comparire più volte. |
| Molti a molti (N:M) | Un ordine contiene più prodotti. Lo stesso prodotto può comparire in più ordini. | Creo una tabella intermedia, `righe_ordine`, che collega ordini e prodotti. |

Ecco la prima relazione nella [variante condivisa](#condiviso), in cui `clienti` è una tabella ordinaria. Se nel laboratorio hai scelto le tabelle temporanee, cambia anche qui `CREATE TABLE` in `CREATE TEMP TABLE`. Una chiave esterna non può collegare una tabella temporanea a una permanente.

```sql
CREATE TABLE profili_fedelta (
    cliente_id BIGINT PRIMARY KEY REFERENCES clienti(id),
    punti INTEGER NOT NULL DEFAULT 0
);
```

Il database rifiuta un secondo profilo di Anna e un profilo di un cliente inesistente. Anna può comunque esistere senza profilo. Allo stesso modo, nel laboratorio un ordine può avere `cliente_id` nullo se il cliente acquista come ospite. Per richiedere sempre la registrazione aggiungerei `NOT NULL`.

> **Risposta da colloquio**
>
> In una relazione uno a uno uso una chiave esterna con vincolo `UNIQUE`, così ogni cliente può avere al massimo un profilo. Nell'uno a molti metto la chiave esterna sul lato dei molti, per esempio negli ordini del cliente. Nel molti a molti creo una tabella intermedia che collega le due entità.

### Cosa sono la normalizzazione e le forme normali e quando valuteresti una denormalizzazione?

Immagina di copiare l'email corrente di Anna in cento righe d'ordine. Se cambia, devi aggiornare cento righe. Basta dimenticarne una per ritrovarti con due indirizzi diversi per la stessa persona. **Normalizzare** significa organizzare i dati per ridurre queste ripetizioni e le incoerenze che possono causare.

Le forme normali sono criteri progressivi. Per capirle, diciamo che un dato *dipende* da una chiave quando la chiave ne determina il valore.

1. **Prima forma normale (1NF).** Ogni campo contiene un singolo valore per il dominio scelto. Per gestire prodotti con quantità proprie, creo una riga per ciascun articolo invece di scrivere `"7,12,25"` in un campo.
2. **Seconda forma normale (2NF).** Gli attributi estranei alle chiavi devono dipendere dall'intera chiave candidata, cioè da un insieme minimo di colonne che identifica la riga. Se la chiave è `(ordine_id, numero)`, la data dell'ordine dipende dal solo `ordine_id`. La sposto in `ordini`.
3. **Terza forma normale (3NF).** Nel caso comune, evito che un attributo estraneo alle chiavi dipenda da un altro attributo estraneo alle chiavi. In `ordini` il `cliente_id` determina l'email corrente. Tengo l'email in `clienti`.

**Denormalizzare** significa introdurre una ridondanza consapevole. Se misuro che sommare le righe a ogni lettura è costoso, posso conservare `ordini.totale` e aggiornarlo nella stessa transazione delle righe. Devo anche poter verificare che totale e dettagli concordino.

> **Risposta da colloquio**
>
> Normalizzare significa organizzare i dati per ridurre duplicazioni e incoerenze. Nelle prime tre forme normali cerco di avere un valore per campo e di far dipendere i dati descrittivi dall’intera chiave, senza dipendenze indirette. Denormalizzerei se le misure mostrassero un vantaggio nelle letture e avessi un modo affidabile per mantenere coerenti le copie.

### Quali differenze ci sono tra `PRIMARY KEY`, `UNIQUE` e `FOREIGN KEY`?

Un **vincolo** è una regola che PostgreSQL controlla a ogni scrittura pertinente, qualunque sia l'applicazione che la esegue.

| Vincolo | Domanda a cui risponde | Esempio |
| --- | --- | --- |
| `PRIMARY KEY`, chiave primaria | Come identifico una riga senza ambiguità? | `prodotti.id` è univoco e obbligatorio. |
| `UNIQUE`, vincolo di unicità | Quali altri valori o combinazioni devono essere unici? | Due prodotti con lo stesso codice commerciale `sku` non sono ammessi. |
| `FOREIGN KEY`, chiave esterna | Il riferimento punta a una riga esistente? | Ogni `righe_ordine.prodotto_id` valorizzato deve indicare un prodotto esistente. |

Una tabella può avere una sola chiave primaria, anche composta da più colonne, e diversi vincoli di unicità e chiavi esterne. Per esempio, con `PRIMARY KEY (ordine_id, numero)`, la riga 1 può comparire sia nell'ordine 41 sia nel 42. Una seconda riga 1 dello stesso ordine viene rifiutata.

Una chiave esterna può puntare anche a una chiave univoca idonea. Consente valori ripetuti sul lato che fa riferimento. Altrimenti un prodotto potrebbe essere acquistato una sola volta. Per rendere un riferimento semplice obbligatorio aggiungo `NOT NULL`.

> **Risposta da colloquio**
>
> La `PRIMARY KEY` identifica ogni riga in modo univoco e non ammette valori nulli. Una tabella può averne una sola, anche composta, e avere più vincoli `UNIQUE` per impedire altri duplicati. La `FOREIGN KEY` garantisce che un riferimento valorizzato punti a una riga esistente, per esempio che il prodotto indicato in un ordine esista.

### Come si comporta un vincolo `UNIQUE` in presenza di valori `NULL` e a cosa serve `NULLS NOT DISTINCT`?

Per impostazione predefinita PostgreSQL ammette più valori `NULL` in una colonna `UNIQUE`. È utile per un codice fedeltà facoltativo. Molti clienti possono ancora esserne privi, ma due clienti non possono condividere il codice `A123`.

A partire da PostgreSQL 15 si può cambiare questa regola con `NULLS NOT DISTINCT`. Immagina un listino in cui ogni prodotto ha un prezzo per paese e una sola tariffa generale, rappresentata dal paese mancante. Questo esempio è indipendente dalle tabelle del laboratorio.

```sql
CREATE TEMP TABLE listino (
    prodotto_id BIGINT NOT NULL,
    paese TEXT,
    prezzo NUMERIC(10,2) NOT NULL,
    UNIQUE NULLS NOT DISTINCT (prodotto_id, paese)
);
```

| Coppia inserita, in sequenza | Esito |
| --- | --- |
| `(7, 'IT')` | Accettata |
| `(7, NULL)` | Accettata come tariffa generale del prodotto 7 |
| `(7, NULL)` | Rifiutata perché esiste già quella tariffa |
| `(8, NULL)` | Accettata perché il prodotto è diverso |

Il confronto riguarda l'intera combinazione. La clausola cambia il controllo di unicità, mentre l'espressione SQL `NULL = NULL` continua a dare un risultato sconosciuto.

> **Risposta da colloquio**
>
> Per impostazione predefinita, una colonna `UNIQUE` può contenere più valori `NULL`. Da PostgreSQL 15 posso usare `NULLS NOT DISTINCT` per considerarli uguali nel controllo di unicità. Per esempio, se il vincolo riguarda prodotto e paese, posso ammettere una sola tariffa senza paese per ciascun prodotto.

### Quali comportamenti puoi configurare con `ON DELETE` e `ON UPDATE` su una chiave esterna?

Chiamiamo *padre* la riga a cui si fa riferimento e *figlia* quella che contiene la chiave esterna. Se l'ordine 42 contiene due righe, cosa deve succedere alle due righe quando elimino l'ordine? La regola `ON DELETE` risponde a questa domanda. `ON UPDATE` riguarda invece una modifica della chiave referenziata, per esempio dell'ID dell'ordine. Cambiare soltanto lo stato non la attiva.

| Azione | Effetto sulle righe figlie |
| --- | --- |
| `NO ACTION` | Regola predefinita. Il controllo fallisce se restano riferimenti invalidi quando viene eseguito. |
| `RESTRICT` | Impedisce l'operazione incompatibile con i riferimenti esistenti. Il controllo non è rinviabile. |
| `CASCADE` | Elimina le figlie alla cancellazione del padre oppure propaga il nuovo valore della chiave. |
| `SET NULL` | Azzera il riferimento impostandolo a `NULL`, se consentito. |
| `SET DEFAULT` | Assegna il valore predefinito. Il risultato deve comunque rispettare la chiave esterna. |

Con `NO ACTION`, se il vincolo è dichiarato `DEFERRABLE` e il controllo viene rinviato, posso sistemare i riferimenti nella stessa transazione prima del `COMMIT`. Con `RESTRICT` questo rinvio è escluso.

Nel laboratorio la cancellazione dell’ordine 41 eliminerebbe anche la sua riga. L'ordine 42 ha però due eventi che lo referenziano. La chiave esterna di `eventi` impedisce di eliminarlo senza prima gestire quegli eventi. Tutti i vincoli devono essere rispettati nella stessa operazione.

Valuterei `CASCADE` tra una bozza d'ordine eliminabile e le sue righe. Tra prodotto e righe di vendite già concluse impedirei l'eliminazione e marcherei il prodotto come fuori catalogo.

> **Risposta da colloquio**
>
> `ON DELETE` regola cosa succede quando elimino la riga referenziata, `ON UPDATE` quando ne modifico la chiave. Con `CASCADE` propago l'operazione alle righe collegate, con `SET NULL` o `SET DEFAULT` sostituisco il riferimento. `NO ACTION` e `RESTRICT` impediscono riferimenti invalidi, ma solo con `NO ACTION` posso rinviare il controllo se il vincolo lo consente.

### Una `FOREIGN KEY` crea automaticamente un indice sulle colonne della tabella che la referenzia?

**No.** Quando dichiaro `ordini.cliente_id REFERENCES clienti(id)`, devo distinguere i due lati del collegamento.

- Sul lato **referenziato**, `clienti.id` è già coperto da un indice univoco perché è la chiave primaria. PostgreSQL lo può usare per verificare se il cliente esiste quando inserisco un ordine.
- Sul lato **che fa riferimento**, la sola chiave esterna non crea un indice su `ordini.cliente_id`. Quando elimino un cliente, il database deve cercare gli ordini collegati per applicare la regola di cancellazione. Senza un indice adatto potrebbe dover esaminare tutta la tabella degli ordini.

Se cerco spesso gli ordini di un cliente, considererei questo indice.

```sql
CREATE INDEX idx_ordini_cliente ON ordini (cliente_id);
```

Prima controllerei se esiste già un indice che inizia con `cliente_id`, per esempio `(cliente_id, created_at)`. Potrebbe coprire lo stesso filtro. Ogni indice occupa spazio e comporta lavoro aggiuntivo sulle scritture. Su quattro righe, come nel laboratorio, leggere tutta la tabella può comunque essere più economico.

> **Risposta da colloquio**
>
> No, la `FOREIGN KEY` da sola non crea un indice sulle colonne che contengono il riferimento. Per esempio, la chiave primaria di `clienti` è già indicizzata, mentre valuterei un indice su `ordini.cliente_id` per cercare rapidamente gli ordini di un cliente, anche quando il database deve verificare se posso eliminarlo.

### Quando useresti vincoli `NOT NULL`, `CHECK`, `DEFAULT` e colonne generate?

Distinguerei le **regole che rifiutano dati errati** dai meccanismi che forniscono o calcolano valori. Ecco un esempio autonomo con una tabella temporanea, visibile solo nella sessione che la crea.

```sql
CREATE TEMP TABLE prova_riga (
    quantita INTEGER NOT NULL DEFAULT 1 CHECK (quantita > 0),
    prezzo NUMERIC(10,2) NOT NULL CHECK (prezzo >= 0),
    subtotale NUMERIC GENERATED ALWAYS AS (quantita * prezzo) STORED
);

INSERT INTO prova_riga (prezzo) VALUES (12.50)
RETURNING quantita, prezzo, subtotale;
```

Il risultato è `1, 12.50, 12.50`.

- `NOT NULL` richiede un valore. Inserire esplicitamente `NULL` come quantità genera un errore.
- `CHECK` impedisce, per esempio, la quantità zero. Da solo ammetterebbe un risultato sconosciuto.
- `DEFAULT` fornisce 1 se ometto la quantità o uso la parola `DEFAULT`. Non sostituisce un `NULL` inviato esplicitamente.
- `GENERATED ALWAYS AS (...) STORED` calcola il subtotale e lo memorizza. Se porto la quantità a 3, PostgreSQL lo aggiorna a 37,50.

In PostgreSQL 17 l'espressione generata deve usare operazioni immutabili, cioè con lo stesso risultato a parità di input, e può leggere le colonne ordinarie della stessa riga. Per sommare tutte le righe dell'ordine serve invece un'aggregazione.

> **Risposta da colloquio**
>
> Userei `NOT NULL` per rendere obbligatoria la quantità e `CHECK` per verificare che sia positiva. Con `DEFAULT` posso assegnarle il valore uno quando la ometto nell'inserimento. Se invece voglio che il subtotale segua ogni variazione di prezzo o quantità, userei una colonna generata che moltiplica i due valori della stessa riga.

### Come progetteresti ordini e righe d'ordine per conservare i prezzi validi al momento dell'acquisto?

Nell'ordine 42 Anna compra due unità del prodotto 7 a 10 euro l'una e due del prodotto 8 a 15 euro l'una. Se domani il primo articolo sale a 12 euro, la ricevuta di Anna deve ancora indicare **50 euro**. Perciò distinguerei il prezzo corrente dal prezzo effettivamente applicato.

| Dato | Significato |
| --- | --- |
| `prodotti.prezzo` | Prezzo attualmente in catalogo |
| `ordini` | Testata dell'acquisto, con cliente, data e stato |
| `righe_ordine.prezzo` | Prezzo unitario concordato per quella vendita, già comprensivo degli eventuali sconti previsti dall'esempio |
| `righe_ordine.quantita` | Numero di unità acquistate |

Alla conferma dell'ordine salvo testata e dettagli in una sola transazione. Il backend verifica il prezzo concordato prima di copiarlo nella riga. Il riferimento al prodotto resta utile per identificarlo. Al momento di ricostruire il totale uso solo i valori storici.

```sql
SELECT ordine_id, SUM(quantita * prezzo) AS totale_articoli
FROM righe_ordine
WHERE ordine_id = 42
GROUP BY ordine_id;
```

Il risultato è `2 × 10 + 2 × 15 = 50`. Ricalcolando con il nuovo listino otterrei erroneamente 54 euro. Il prezzo storico è un fatto della vendita e conserva il suo significato anche quando il listino cambia. Se conservo anche il totale nella testata, definisco come mantenerlo coerente con righe, spedizione e sconti complessivi.

> **Risposta da colloquio**
>
> Salverei nell'ordine il cliente, la data e lo stato. In ogni riga registrerei il prodotto, la quantità e il prezzo unitario effettivamente applicato all'acquisto, tenendo conto degli sconti. Salverei tutto nella stessa transazione e ricostruirei il totale dai prezzi delle righe, così un cambio di listino lascerebbe invariati gli acquisti passati.

**Per approfondire** · [Vincoli e chiavi esterne](https://www.postgresql.org/docs/17/ddl-constraints.html) · [Valori predefiniti](https://www.postgresql.org/docs/17/ddl-default.html) · [Colonne generate](https://www.postgresql.org/docs/17/ddl-generated-columns.html) · [Forme normali](https://learn.microsoft.com/en-us/office/troubleshoot/access/database-normalization-description)

<details>
<summary><strong>Ripasso · </strong>Se il prezzo della tazza sale a 12 €, quanto vale l'ordine 42?</summary>

Rimane 50 €. Ogni riga conserva il prezzo unitario applicato all'acquisto.

</details>

[↑ Indice](#indice) · [Laboratorio SQL](#laboratorio)

---

<a id="cap-4"></a>

## 4. QUERY SQL, JOIN E AGGREGAZIONI

### Qual è l'ordine logico di elaborazione delle principali clausole di una query `SELECT`?

Il primo termine che scrivo è `SELECT`, ma per capire il risultato conviene iniziare dalle tabelle. Prendiamo una domanda concreta. Quali clienti hanno speso almeno 60 euro in ordini pagati?

```sql
SELECT cliente_id, SUM(totale) AS spesa
FROM ordini
WHERE stato = 'PAGATO'
GROUP BY cliente_id
HAVING SUM(totale) >= 60
ORDER BY spesa DESC, cliente_id
LIMIT 10;
```

| Passaggio logico | Effetto nell'esempio |
| --- | --- |
| 1. `FROM` ed eventuali `JOIN` | Parto dalle quattro righe di `ordini`. |
| 2. `WHERE` | Tengo le righe 41 e 42, entrambe pagate. |
| 3. `GROUP BY` e aggregazioni | Formo un gruppo per cliente. Per Anna sommo 20 e 50. |
| 4. `HAVING` | Tengo i gruppi che raggiungono 60 euro. Anna supera la soglia. |
| 5. `SELECT` | Restituisco `cliente_id = 1` e `spesa = 70`. `AS` assegna un nome al risultato della somma. |
| 6. Eventuale `DISTINCT` | Eliminerebbe righe di risultato identiche. Qui manca. |
| 7. `ORDER BY` | Ordino per spesa decrescente e, in caso di parità, per cliente. |
| 8. `OFFSET` e `LIMIT` | Posso saltare alcune righe e limitarne il numero. Qui tengo al massimo dieci clienti. |

**`WHERE` filtra le singole righe, `HAVING` filtra i gruppi.** Scrivere `WHERE SUM(totale) >= 60` darebbe errore perché in quella fase i gruppi non sono ancora disponibili. L'ordine logico spiega il risultato. Il pianificatore può scegliere un diverso ordine fisico di esecuzione se conserva lo stesso significato.

> **Risposta da colloquio**
>
> Parto da `FROM` e dai `JOIN`, poi `WHERE` filtra le singole righe. `GROUP BY` forma i gruppi, calcolo le aggregazioni e `HAVING` filtra i gruppi. `SELECT` definisce le colonne del risultato e `DISTINCT` elimina gli eventuali duplicati. Infine `ORDER BY` ordina le righe, `OFFSET` ne salta alcune e `LIMIT` limita quante ne restituisco.

### Quali differenze ci sono tra `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN` e `FULL OUTER JOIN`?

Un `JOIN` accoppia righe di due tabelle in base alla condizione scritta dopo `ON`. In questa query la tabella di sinistra è `clienti`, abbreviata in `c`, e quella di destra è `ordini`, abbreviata in `o`.

```sql
SELECT c.nome, o.id AS ordine
FROM clienti c
LEFT JOIN ordini o ON o.cliente_id = c.id
ORDER BY c.id, o.id;
```

Anna ha gli ordini 41 e 42, Luca ha il 43 e Sara non ha ordini. L'ordine 44 è un acquisto come ospite. Cambiando solo il tipo di join si ottengono questi risultati.

| Tipo | Quali righe conserva | Righe restituite |
| --- | --- | --- |
| `INNER JOIN` | Solo gli abbinamenti trovati | 3, due per Anna e uno per Luca |
| `LEFT JOIN` | Anche i clienti senza ordini | 4, inclusa Sara con ordine `NULL` |
| `RIGHT JOIN` | Anche gli ordini senza cliente | 4, incluso il 44 con nome `NULL` |
| `FULL OUTER JOIN` | Anche le righe prive di abbinamento da entrambi i lati | 5, inclusi Sara e l'ordine 44 |

**Dove metto il filtro sullo stato?** Per mostrare tutti i clienti con gli eventuali ordini pagati, aggiungo `AND o.stato = 'PAGATO'` dentro `ON` del `LEFT JOIN`. Luca e Sara rimangono con ordine mancante. Se sposto la condizione in `WHERE`, entrambi spariscono perché nessuna loro riga soddisfa il filtro.

> **Risposta da colloquio**
>
> Con `INNER JOIN` ottengo solo le coppie di righe che soddisfano la condizione di collegamento. `LEFT JOIN` conserva anche le righe senza corrispondenza della tabella di sinistra, `RIGHT JOIN` quelle della tabella di destra e `FULL OUTER JOIN` quelle di entrambe. Dove manca una corrispondenza, le colonne dell'altro lato contengono `NULL`.

### Quando useresti `EXISTS` o `NOT EXISTS` invece di `IN` o di un join?

Sceglierei in base alla forma del risultato desiderato. Se devo elencare i clienti che hanno fatto almeno un acquisto, la presenza di un secondo ordine dello stesso cliente non deve creare una seconda riga.

```sql
SELECT c.id, c.nome
FROM clienti c
WHERE EXISTS (
    SELECT 1
    FROM ordini o
    WHERE o.cliente_id = c.id
)
ORDER BY c.id;
```

Per ogni cliente la domanda è «esiste almeno un ordine con il suo identificativo?». `SELECT 1` è una convenzione. A `EXISTS` interessa soltanto che la query interna produca una riga. Ottengo Anna e Luca una volta ciascuno.

| Esigenza | Scelta |
| --- | --- |
| Almeno una corrispondenza | `EXISTS` |
| Nessuna corrispondenza | `NOT EXISTS` |
| Appartenenza a un insieme | `stato IN ('CREATO', 'PAGATO')` |
| Mostrare anche ID e importo di ciascun ordine | `JOIN` |

Anche `c.id IN (SELECT cliente_id FROM ordini)` funziona per questa ricerca positiva. Il problema dei valori mancanti si manifesta soprattutto con `NOT IN`. Per le prestazioni confronterei i piani di esecuzione, perché PostgreSQL può ottimizzare forme diverse in modo simile.

> **Risposta da colloquio**
>
> Userei `EXISTS` per verificare se un cliente ha almeno un ordine, evitando di ripetere il cliente per ogni acquisto. `NOT EXISTS` trova chi non ne ha e, a differenza di `NOT IN`, non viene falsato da un ID cliente nullo nella sottoquery. Userei `IN` per verificare l’appartenenza a un insieme e una `JOIN` per mostrare anche i dettagli.

### Come funzionano `GROUP BY`, `COUNT`, `SUM`, `AVG`, `MIN` e `MAX` con valori `NULL`?

`GROUP BY` riunisce in un solo gruppo le righe che condividono la stessa combinazione di valori. Una funzione di aggregazione ricava un risultato dall'insieme delle righe di ciascun gruppo. Prova questo esempio autonomo. `VALUES` costruisce tre righe al volo e `AS dati(importo)` dà un nome alla tabella e alla colonna.

```sql
SELECT COUNT(*) AS righe,
       COUNT(importo) AS noti,
       SUM(importo) AS somma,
       AVG(importo) AS media,
       MIN(importo) AS minimo,
       MAX(importo) AS massimo
FROM (VALUES (20), (50), (NULL)) AS dati(importo);
```

| Righe | Importi noti | Somma | Media | Minimo | Massimo |
| --- | --- | --- | --- | --- | --- |
| 3 | 2 | 70 | 35 | 20 | 50 |

`COUNT(*)` conta tutte le righe. Le altre funzioni mostrate ignorano gli importi mancanti. La media è quindi `70 / 2`. Con `AVG(COALESCE(importo, 0))` introdurrei un terzo importo pari a zero e otterrei circa 23,33.

- Se raggruppo per `cliente_id`, tutti i valori `NULL` finiscono nello stesso gruppo. Potrebbero rappresentare ospiti diversi.
- Senza `GROUP BY`, se il filtro elimina tutte le righe, i due conteggi restituiscono 0 e le altre quattro funzioni restituiscono `NULL`. Con `GROUP BY`, se mancano tutte le righe, non si forma alcun gruppo.

> **Risposta da colloquio**
>
> Se raggruppo per una colonna con `GROUP BY`, i valori `NULL` finiscono nello stesso gruppo. `COUNT(*)` conta tutte le righe, mentre `COUNT(colonna)` conta solo i valori presenti. Anche `SUM`, `AVG`, `MIN` e `MAX` ignorano i valori nulli e restituiscono `NULL` se tutti i valori del gruppo sono nulli.

### Come individueresti i clienti senza ordini evitando i problemi dovuti ai valori `NULL`?

Partiamo da un tentativo che sembra ragionevole.

```sql
SELECT id, nome
FROM clienti
WHERE id NOT IN (SELECT cliente_id FROM ordini);
```

Nel laboratorio la sottoquery restituisce `1, 1, 2, NULL`. Il valore mancante proviene dall'ordine 44. Per Sara, che ha ID 3, il database deve verificare anche `3 <> NULL`. Quel confronto restituisce `UNKNOWN` e `WHERE` scarta la riga. Risultato inatteso, **nessun cliente**.

Con `NOT EXISTS` pongo invece una domanda per ogni cliente.

```sql
SELECT c.id, c.nome
FROM clienti c
WHERE NOT EXISTS (
    SELECT 1 FROM ordini o WHERE o.cliente_id = c.id
);
```

Nessun ordine ha `cliente_id = 3`, quindi ottengo Sara. L'ordine dell'ospite non corrisponde a nessun cliente registrato.

Una seconda soluzione usa un join esterno.

```sql
SELECT c.id, c.nome
FROM clienti c
LEFT JOIN ordini o ON o.cliente_id = c.id
WHERE o.id IS NULL;
```

Verifico `o.id` perché è la chiave primaria dell'ordine. In una riga reale è sempre valorizzata. Se la trovo nulla dopo il join, so che manca l'abbinamento. Con una colonna facoltativa potrei scambiare un valore mancante di un ordine reale per l'assenza dell'ordine stesso.

> **Risposta da colloquio**
>
> Partirei dai clienti e userei `NOT EXISTS` per tenere solo quelli per cui non trovo un ordine con lo stesso identificativo cliente. Così un ordine senza cliente registrato non altera il risultato. Con `NOT IN` basterebbe un solo `NULL` nella sottoquery per escludere anche i clienti senza ordini.

### Come eviteresti che un join uno-a-molti moltiplichi le righe e alteri il risultato di un'aggregazione?

Prima di fare una somma, verifico **cosa rappresenta ciascuna riga dopo il join**. Anna ha due ordini, il 41 da 20 euro e il 42 da 50. Il primo ha una riga di dettaglio, il secondo ne ha due.

```sql
SELECT o.id, o.totale, r.numero
FROM ordini o
JOIN righe_ordine r ON r.ordine_id = o.id
WHERE o.cliente_id = 1
ORDER BY o.id, r.numero;
```

| Ordine | Totale dell'ordine | Numero della riga |
| --- | --- | --- |
| 41 | 20 | 1 |
| 42 | 50 | 1 |
| 42 | 50 | 2 |

`SUM(o.totale)` su queste righe darebbe **120 euro anziché 70**. Per conoscere la sola spesa basta sommare `ordini.totale` senza join. Se mi serve anche il numero di pezzi comprati, prima raggruppo i dettagli per ordine.

```sql
SELECT o.cliente_id,
       SUM(o.totale) AS spesa,
       SUM(d.pezzi) AS pezzi
FROM ordini o
JOIN (
    SELECT ordine_id, SUM(quantita) AS pezzi
    FROM righe_ordine
    GROUP BY ordine_id
) d ON d.ordine_id = o.id
WHERE o.cliente_id = 1
GROUP BY o.cliente_id;
```

Ottengo 70 euro e 6 pezzi. Il risultato intermedio `d` contiene una sola riga per ordine. Se devo includere anche ordini privi di dettagli, uso un `LEFT JOIN` e decido come rappresentare i pezzi mancanti.

`SUM(DISTINCT o.totale)` è una correzione pericolosa. Due ordini diversi da 50 euro verrebbero conteggiati una sola volta.

> **Risposta da colloquio**
>
> Se un ordine ha tre righe, dopo il `JOIN` il suo totale compare tre volte. Per sommare la spesa userei direttamente la tabella degli ordini. Se mi servissero anche le quantità, prima raggrupperei i dettagli per ordine, poi farei il `JOIN`. Eviterei `SUM(DISTINCT totale)` perché ordini diversi possono avere lo stesso importo.

**Per approfondire** · [Ordine logico di SELECT](https://www.postgresql.org/docs/17/sql-select.html) · [Join e raggruppamenti](https://www.postgresql.org/docs/17/queries-table-expressions.html) · [Sottoquery ed esistenza](https://www.postgresql.org/docs/17/functions-subquery.html) · [Funzioni di aggregazione](https://www.postgresql.org/docs/17/functions-aggregate.html)

<details>
<summary><strong>Ripasso · </strong>Perché COUNT(*) può indicare un ordine per Sara?</summary>

Il LEFT JOIN mantiene una riga anche senza ordine. COUNT(o.id) ignora l'ID nullo.

</details>

[↑ Indice](#indice) · [Laboratorio SQL](#laboratorio)

---

<a id="cap-5"></a>

## 5. QUERY AVANZATE, CTE, WINDOW FUNCTION E PAGINAZIONE

### In quali condizioni una CTE può essere materializzata e quale effetto può avere sull'ottimizzazione?

Una **CTE** (*Common Table Expression*) è una query a cui do un nome con `WITH` per riutilizzarla all'interno di una singola istruzione. Qui chiamo `pagati` l'insieme degli ordini pagati.

```sql
WITH pagati AS (
    SELECT id, cliente_id, totale
    FROM ordini
    WHERE stato = 'PAGATO'
)
SELECT id, totale
FROM pagati
WHERE cliente_id = 1;
```

Il risultato contiene gli ordini 41 e 42. PostgreSQL può produrlo in due modi.

- **Integrare** la CTE nella query esterna. Il pianificatore può considerare insieme i filtri su stato e cliente, sfruttando eventualmente un indice adatto.
- **Materializzare** la CTE. Il database produce separatamente un risultato intermedio che può essere letto più volte durante l'istruzione. Nell'esempio rischierebbe di elaborare gli ordini pagati di tutti i clienti prima di selezionare quelli di Anna.

In PostgreSQL 17 una CTE `SELECT` non ricorsiva, cioè che non richiama sé stessa, e senza funzioni volatili come `random()` viene normalmente integrata se usata una sola volta e materializzata se usata più volte.

Con `AS MATERIALIZED (...)` impongo il calcolo separato. Con `AS NOT MATERIALIZED (...)` richiedo l'integrazione dove consentita. Quest'ultima scelta può ripetere calcoli costosi. Confronterei i piani con `EXPLAIN`. Il risultato intermedio della CTE termina con l'istruzione, mentre una vista materializzata rimane nel database.

> **Risposta da colloquio**
>
> Materializzare una CTE significa calcolarne separatamente il risultato e conservarlo temporaneamente durante l'esecuzione dell'istruzione SQL. Questo permette di riutilizzare il risultato evitando di ripetere calcoli costosi. Lo svantaggio è che può impedire al query planner di applicare direttamente i filtri della query esterna all'interno della CTE, causando l'elaborazione di un numero maggiore di righe. Per valutare quale soluzione sia più efficiente utilizzerei `EXPLAIN ANALYZE`.

### Qual è la differenza tra una subquery correlata e una subquery non correlata?

Una *subquery* o sottoquery è un'interrogazione scritta all'interno di un'altra. Per riconoscere una correlazione, prova a leggere la parte interna da sola. Se deve conoscere un valore della riga esterna, è correlata.

**Esempio indipendente.** Quali ordini superano la media di tutti gli ordini?

```sql
SELECT id, totale
FROM ordini
WHERE totale > (SELECT AVG(totale) FROM ordini);
```

La media è `(20 + 50 + 15 + 10) / 4 = 23,75`. Soltanto l'ordine 42 supera la soglia.

**Esempio correlato.** Quali ordini superano la media degli acquisti dello stesso cliente registrato?

```sql
SELECT o.id, o.totale
FROM ordini o
WHERE o.cliente_id IS NOT NULL
  AND o.totale > (
      SELECT AVG(x.totale)
      FROM ordini x
      WHERE x.cliente_id = o.cliente_id
  );
```

`o.cliente_id` proviene dall'esterno. Per Anna la soglia è 35, per Luca è 15. Anche qui esce il 42, ma il criterio è diverso. Se Luca spendesse 60 euro nel suo unico ordine, supererebbe la media generale e resterebbe esattamente sulla propria.

La dipendenza è logica. Per sapere quante volte il motore esegue davvero la parte interna, controllo il piano con `EXPLAIN ANALYZE`.

> **Risposta da colloquio**
>
> Una sottoquery non correlata può essere eseguita da sola, per esempio per calcolare il valore medio di tutti gli ordini. Una sottoquery correlata usa un dato della riga esterna. La userei per confrontare ogni ordine con la media degli acquisti dello stesso cliente, usando il suo identificativo nella condizione interna.

### Cosa sono le window function e in cosa differiscono da `GROUP BY`?

Una **funzione finestra** esegue un calcolo su più righe conservando il dettaglio di ciascuna. Se voglio una riga per cliente con la sua spesa complessiva uso `GROUP BY cliente_id`. Se voglio vedere ogni singolo ordine accanto alla spesa del cliente, uso `OVER`.

```sql
SELECT id, cliente_id, totale,
       SUM(totale) OVER (PARTITION BY cliente_id) AS spesa_cliente
FROM ordini
WHERE cliente_id IS NOT NULL
ORDER BY cliente_id, id;
```

| Ordine | Cliente | Totale ordine | Spesa cliente |
| --- | --- | --- | --- |
| 41 | 1 | 20 | 70 |
| 42 | 1 | 50 | 70 |
| 43 | 2 | 15 | 15 |

`PARTITION BY cliente_id` divide le righe in gruppi di calcolo. Ogni ordine vede la somma del proprio cliente. Sommare di nuovo la colonna `spesa_cliente` conterebbe due volte i 70 euro di Anna.

Per vedere invece la spesa progressiva, ordino le righe nella finestra e sommo soltanto quelle dall’inizio fino alla riga corrente.

```sql
SELECT id, cliente_id, totale,
       SUM(totale) OVER (
           PARTITION BY cliente_id
           ORDER BY created_at, id
           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS spesa_progressiva
FROM ordini
WHERE cliente_id IS NOT NULL
ORDER BY cliente_id, created_at, id;
```

`ROWS BETWEEN ...` indica di sommare dalla prima riga del cliente fino a quella corrente. Per Anna leggo prima 20, poi 70. L'ordinamento dentro `OVER` governa il calcolo. Per garantire l'ordine di visualizzazione serve ancora l'`ORDER BY` esterno.

> **Risposta da colloquio**
>
> Le funzioni finestra eseguono calcoli su più righe mantenendo il dettaglio di ciascuna. Con `GROUP BY cliente_id` ottengo una sola riga per cliente con la sua spesa complessiva. Con `SUM(totale) OVER (PARTITION BY cliente_id)` posso affiancare quella stessa spesa a ogni singolo ordine del cliente.

### Come useresti `LAG()`, `LEAD()` e `PARTITION BY` per confrontare eventi successivi?

Supponiamo che un ordine attraversi più stati. Per stampare lo stato precedente accanto a ogni evento uso `LAG`. Per vedere quello successivo uso `LEAD`. Se ometto la distanza, entrambe le funzioni si spostano di una posizione.

```sql
SELECT ordine_id, versione,
       LAG(stato)  OVER sequenza AS precedente,
       stato,
       LEAD(stato) OVER sequenza AS successivo
FROM eventi
WHERE ordine_id = 42
WINDOW sequenza AS (
    PARTITION BY ordine_id
    ORDER BY versione, id
)
ORDER BY ordine_id, versione, id;
```

`WINDOW` assegna un nome alle regole comuni, così le due funzioni leggono esattamente la stessa sequenza. Con i due eventi dell'ordine 42 ottengo questo risultato.

| Versione | Precedente | Stato | Successivo |
| --- | --- | --- | --- |
| 1 | `NULL` | CREATO | PAGATO |
| 2 | CREATO | PAGATO | `NULL` |

Se tolgo il filtro sull'ordine, `PARTITION BY` fa ripartire il confronto per ogni ordine. In questo modo il primo evento del 43 non viene confrontato con l'ultimo del 42.

**Attenzione ai salti di versione.** Se sono presenti le versioni 1 e 3, `LAG` sulla 3 vede la 1. Per rilevare il buco confronto `versione` con `LAG(versione) OVER sequenza`. Una differenza maggiore di uno indica un salto, se il produttore assegna versioni consecutive.

> **Risposta da colloquio**
>
> Userei `PARTITION BY ordine_id` per confrontare solo gli eventi dello stesso ordine e `ORDER BY versione, id` per stabilirne la sequenza. Con `LAG(stato)` leggo lo stato precedente e con `LEAD(stato)` quello successivo. Per accorgermi di un evento mancante confronterei anche la versione corrente con quella precedente, se la numerazione è consecutiva.

### Come realizzeresti una paginazione keyset con ordinamento stabile su `created_at` e `id`?

La paginazione *keyset* riprende dalla chiave dell'ultima riga già mostrata. Con `OFFSET 100000` il database deve comunque individuare e scartare centomila righe. Con un indice adatto, un confronto sulla chiave consente di cercare direttamente il punto da cui ripartire.

**Prima pagina.** Ordino dal più recente e uso `id` per distinguere ordini con lo stesso istante.

```sql
SELECT id, created_at, totale
FROM ordini
ORDER BY created_at DESC, id DESC
LIMIT 2;
```

Ottengo prima il 44 e poi il 43. Il backend conserva nel *cursore*, cioè il dato da passare alla richiesta successiva, sia l'istante del 43 sia il suo identificativo.

**Seconda pagina.** Uso gli stessi filtri e lo stesso ordinamento, aggiungendo il confronto stretto con il cursore.

```sql
SELECT id, created_at, totale
FROM ordini
WHERE (created_at, id) < (TIMESTAMPTZ '2026-06-02 10:00:00+00', 43)
ORDER BY created_at DESC, id DESC
LIMIT 2;
```

Ottengo il 42 e poi il 41. PostgreSQL confronta prima le date e, in caso di parità, gli identificativi. Filtrando solo sulla data perderei il 42, che ha lo stesso istante del 43.

Userei colonne obbligatorie e stabili, un indice su `(created_at DESC, id DESC)` e un cursore che preservi tutta la precisione della data. L'ordinamento è deterministico, ma due richieste distinte possono vedere dati diversi se nel frattempo avvengono modifiche. Questa tecnica è adatta a scorrere in sequenza. Saltare direttamente a pagina 500 richiede un riferimento da cui partire.

> **Risposta da colloquio**
>
> Ordinerei per `created_at` e `id` entrambi decrescenti, usando l'identificativo univoco per risolvere le parità di data. Nel cursore salverei entrambi i valori dell'ultima riga mostrata. Per la pagina successiva chiederei le righe con data precedente oppure, a parità di data, con identificativo minore, mantenendo lo stesso ordinamento e lo stesso `LIMIT`.

### Come recupereresti l'ultima riga per ciascun gruppo confrontando `DISTINCT ON`, window function e join?

Cerchiamo l'ultimo ordine di ciascun cliente registrato che ha effettuato acquisti. Definisco prima cosa significa *ultimo*. Vince il `created_at` più recente e, a parità di istante, l'`id` maggiore. In tutti e tre i casi mi aspetto il 42 per Anna e il 43 per Luca.

**1. `DISTINCT ON`.** PostgreSQL conserva la prima riga di ogni gruppo nell'ordine indicato. Le espressioni di `DISTINCT ON` devono occupare la parte iniziale di `ORDER BY`.

```sql
SELECT DISTINCT ON (cliente_id) cliente_id, id, created_at
FROM ordini
WHERE cliente_id IS NOT NULL
ORDER BY cliente_id, created_at DESC, id DESC;
```

**2. `ROW_NUMBER()`.** Numero le righe di ogni cliente partendo da 1. Filtro nel livello esterno, perché la funzione finestra viene calcolata dopo `WHERE`. Se volessi gli ultimi tre ordini mi basterebbe usare `posizione <= 3`.

```sql
SELECT cliente_id, id, created_at
FROM (
    SELECT cliente_id, id, created_at,
           ROW_NUMBER() OVER (
               PARTITION BY cliente_id
               ORDER BY created_at DESC, id DESC
           ) AS posizione
    FROM ordini
    WHERE cliente_id IS NOT NULL
) classificati
WHERE posizione = 1
ORDER BY cliente_id;
```

**3. Join della tabella con sé stessa.** Per ogni ordine `o` cerco un altro ordine `s` dello stesso cliente che lo superi. Se non lo trovo, `o` è l'ultimo.

```sql
SELECT o.cliente_id, o.id, o.created_at
FROM ordini o
LEFT JOIN ordini s
  ON s.cliente_id = o.cliente_id
 AND (s.created_at, s.id) > (o.created_at, o.id)
WHERE o.cliente_id IS NOT NULL
  AND s.id IS NULL
ORDER BY o.cliente_id;
```

Userei `DISTINCT ON` per brevità in PostgreSQL e `ROW_NUMBER()` per classifiche più flessibili. Il join esplicita il confronto, ma può richiedere più lavoro in gruppi numerosi. Un join sul solo `MAX(created_at)` restituirebbe più vincitori in caso di parità. Per misurare le alternative confronterei i piani con un indice su `(cliente_id, created_at DESC, id DESC)`.

> **Risposta da colloquio**
>
> Per ogni cliente ordinerei gli ordini dal più recente, usando l’ID per risolvere le parità di data. In PostgreSQL `DISTINCT ON` tiene la prima riga del gruppo. Con `ROW_NUMBER()` posso numerare le righe e scegliere la prima o le prime tre. Con una `LEFT JOIN` della tabella su sé stessa cerco l’ordine che non ha successori.

**Per approfondire** · [CTE e materializzazione](https://www.postgresql.org/docs/17/queries-with.html) · [Funzioni finestra](https://www.postgresql.org/docs/17/tutorial-window.html) · [LAG e LEAD](https://www.postgresql.org/docs/17/functions-window.html) · [Confronti tra righe](https://www.postgresql.org/docs/17/functions-comparisons.html) · [LIMIT e OFFSET](https://www.postgresql.org/docs/17/queries-limit.html) · [DISTINCT ON](https://www.postgresql.org/docs/17/sql-select.html)

<details>
<summary><strong>Ripasso · </strong>Che cosa perderebbe la seconda pagina se il cursore contenesse solo la data dell'ordine 43?</summary>

L'ordine 42, perché ha lo stesso istante. Aggiungi un ID univoco a cursore e ordinamento.

</details>

[↑ Indice](#indice) · [Laboratorio SQL](#laboratorio)

---

<a id="cap-6"></a>

## 6. INSERT, UPDATE, DELETE E UPSERT

### Come utilizzeresti `RETURNING` per ottenere i dati modificati da una scrittura?

Con `RETURNING` chiedo a PostgreSQL di restituire, nella stessa istruzione, una riga di risultato per ogni riga effettivamente modificata. Dopo un `INSERT` posso leggere l'identificativo generato dal database, dopo un `UPDATE` i valori aggiornati e dopo un `DELETE` i dati appena eliminati.

Supponiamo che un cliente voglia acquistare due pezzi del prodotto 7. Il magazzino ne ha cinque. Posso verificare la disponibilità, sottrarre i pezzi e ottenere la quantità rimasta in una sola operazione.

```sql
BEGIN;

UPDATE prodotti
SET disponibilita = disponibilita - 2, version = version + 1
WHERE id = 7 AND disponibilita >= 2
RETURNING id, disponibilita;

ROLLBACK;
```

Il risultato è una riga con `id = 7` e `disponibilita = 3`. Se fosse rimasto un solo pezzo, il filtro avrebbe escluso la riga. L'applicazione riceverebbe **zero righe**, lo stesso risultato che otterrebbe se il prodotto non esistesse.

`BEGIN` apre una transazione. Qui `ROLLBACK` annulla la modifica e ripristina i cinque pezzi per ripetere la prova. Il valore letto con `RETURNING` descrive l'esito dell'istruzione. Per confermare la transazione servirebbe `COMMIT`.

> **Risposta da colloquio**
>
> Con `RETURNING` posso ottenere i dati delle righe modificate senza eseguire una seconda query. Lo userei dopo un `INSERT` per recuperare l’ID generato, dopo un `UPDATE` per conoscere la disponibilità residua e dopo un `DELETE` per sapere quali dati ho eliminato. Se il filtro non trova righe, anche il risultato è vuoto.

### Come funziona `INSERT ... ON CONFLICT DO UPDATE` e quale ruolo svolge la pseudo-tabella `EXCLUDED`?

Un **upsert** combina inserimento e aggiornamento. Se la chiave è nuova si inserisce una riga. Se è già presente, `ON CONFLICT` stabilisce come risolvere il conflitto. Questo evita la gara tra due richieste che controllano entrambe l'assenza del prodotto e poi tentano di inserirlo.

Prova autonoma con una tabella temporanea che dura solo nella sessione corrente. Il codice `sku` identifica l'articolo a magazzino.

```sql
CREATE TEMP TABLE giacenze (
    sku text PRIMARY KEY,
    pezzi integer NOT NULL
);

INSERT INTO giacenze VALUES ('TAZ-01', 5);

INSERT INTO giacenze AS g (sku, pezzi)
VALUES ('TAZ-01', 3)
ON CONFLICT (sku) DO UPDATE
SET pezzi = g.pezzi + EXCLUDED.pezzi
RETURNING sku, pezzi;
```

`g` è il nome breve assegnato alla tabella. `g.pezzi` vale 5, la quantità esistente. `EXCLUDED` è il nome speciale con cui si accede alla riga proposta per l'inserimento. Quindi `EXCLUDED.pezzi` vale 3. Il risultato è **8**. Per un nuovo codice si inserirebbero direttamente 3 pezzi.

**Cosa succede ripetendo l'ultima istruzione?** Il totale sale a 11. L'operazione è atomica, ma ripeterla cambia ancora il risultato. Se quei tre pezzi sono la stessa consegna già registrata, serve anche un identificativo univoco della consegna.

> **Risposta da colloquio**
>
> Con `INSERT ... ON CONFLICT DO UPDATE` PostgreSQL prova a inserire la riga e, se incontra il conflitto di unicità indicato, aggiorna quella esistente. La scelta avviene in modo atomico anche con richieste concorrenti. `EXCLUDED` rappresenta la riga proposta per l’inserimento. Se ho cinque pezzi e ne arrivano tre, posso sommare `EXCLUDED.pezzi` alla giacenza attuale e ottenere otto.

### Quali vincoli o indici servono per individuare in modo affidabile un conflitto durante un upsert?

Parto dalla regola che definisce un duplicato. Se due negozi possono vendere lo stesso articolo, esiste una giacenza per ogni coppia negozio e prodotto. Imporre l'unicità del solo prodotto impedirebbe al secondo negozio di registrarlo.

```sql
CREATE TEMP TABLE scorte_negozi (
    negozio_id bigint NOT NULL,
    prodotto_id bigint NOT NULL,
    pezzi integer NOT NULL,
    UNIQUE (negozio_id, prodotto_id)
);

INSERT INTO scorte_negozi (negozio_id, prodotto_id, pezzi)
VALUES (1, 7, 12)
ON CONFLICT (negozio_id, prodotto_id) DO UPDATE
SET pezzi = EXCLUDED.pezzi;
```

Qui 12 indica la nuova quantità totale. Ripetendo il comando rimangono 12 pezzi. Con `ON CONFLICT (prodotto_id)` PostgreSQL segnalerebbe un errore, perché manca una regola di unicità sul solo prodotto.

Per `DO UPDATE` occorre una chiave primaria, un vincolo `UNIQUE` oppure un indice univoco compatibile con il conflitto indicato. L'unicità deve essere verificabile subito, quindi i vincoli differibili sono esclusi. Un indice ordinario accelera la ricerca, ma permette duplicati. Ho usato `NOT NULL` perché, con il comportamento predefinito di `UNIQUE`, più righe contenenti `NULL` potrebbero sfuggire al controllo.

> **Risposta da colloquio**
>
> Per un upsert con `DO UPDATE` devo definire cosa rende due righe duplicate. Serve una chiave primaria, un vincolo `UNIQUE` o un indice univoco che corrisponda alla chiave indicata in `ON CONFLICT`. Il controllo di unicità deve essere immediato. Per le scorte di più negozi renderei univoca la coppia negozio e prodotto, con entrambi i campi obbligatori.

### Qual è la differenza tra salvare molte righe singolarmente, con batch JDBC e con `COPY`?

Immagina di caricare 100.000 prodotti da un file. Il tempo dipende anche da quante volte il programma deve inviare comandi e aspettare le risposte del database.

| Metodo | Che cosa fa il programma | Quando lo sceglierei |
| --- | --- | --- |
| Singole scritture | Esegue un `INSERT` alla volta. Se la conferma automatica è attiva, ogni istruzione ha la propria transazione. | Poche righe che richiedono un risultato immediato |
| Batch JDBC | Accumula gruppi di parametri e chiede al driver Java di eseguirli in blocco. | Molti inserimenti o aggiornamenti simili da un servizio Java |
| `COPY FROM STDIN` | Apre un flusso di dati dal client verso PostgreSQL con un solo comando di caricamento. | File e volumi elevati, spesso attraverso una tabella di appoggio |

**JDBC** significa *Java Database Connectivity*, l'interfaccia standard con cui Java comunica con i database relazionali. In questo frammento `ps` è un `PreparedStatement` preparato per `INSERT INTO giacenze (sku, pezzi) VALUES (?, ?)` nella sessione dell'esempio precedente.

```java
ps.setString(1, "T-02");
ps.setInt(2, 6);
ps.addBatch();

ps.setString(1, "T-03");
ps.setInt(2, 4);
ps.addBatch();

ps.executeBatch();
```

`addBatch()` memorizza i parametri correnti. `executeBatch()` invia il lavoro accumulato. **La dimensione del batch e i confini della transazione sono due scelte distinte.** Più batch possono appartenere alla stessa transazione. Per annullarli insieme in caso di errore, serve una transazione esplicita con gestione del rollback.

> **Risposta da colloquio**
>
> Con gli inserimenti singoli il programma invia un comando alla volta e attende ogni risposta. Con un batch JDBC raggruppo le operazioni in Java e riduco gli scambi con il database. Per caricare un file molto grande userei `COPY`, che trasferisce le righe in un unico flusso. La scelta di quando confermare la transazione resta separata dalla dimensione del batch.

### Come gestiresti l'importazione di grandi volumi di dati limitando lock, transazioni troppo lunghe ed errori parziali?

Dividerei il file in **chunk transazionali**. Un *chunk* è un blocco di righe, per esempio 500. Il termine *transazionale* significa che ogni blocco ha una propria transazione. Se tutte le scritture del blocco riescono, eseguo il `COMMIT`. Se una fallisce, eseguo il `ROLLBACK` del blocco corrente. I blocchi già confermati restano salvati.

**Che cosa succede se l'importazione si interrompe?**

Immagina di importare 100.000 prezzi. Con 500 righe per blocco, in assenza di errori eseguo 200 transazioni. Supponiamo che l'inserimento della riga 1.237 fallisca e che io annulli il terzo blocco.

| Chunk | Righe del file | Esito | Righe confermate in totale |
| --- | --- | --- | ---: |
| 1 | 1–500 | `COMMIT` | 500 |
| 2 | 501–1.000 | `COMMIT` | 1.000 |
| 3 | 1.001–1.500 | `ROLLBACK` alla riga 1.237 | 1.000 |
| 3, dopo la correzione | 1.001–1.500 | `COMMIT` | 1.500 |

**Riparto dalla riga 1.001.** Il rollback ha annullato anche le righe dalla 1.001 alla 1.236, benché fossero valide. Ripartendo dalla sola riga errata le salterei.

Alla fine di ciascuna transazione PostgreSQL rilascia i lock acquisiti sulle righe modificate. Così un altro processo che deve aggiornare un prezzo del primo blocco può procedere appena quel blocco viene confermato, senza attendere la fine dell'intero file. Proverei inizialmente con 500 righe e misurerei durata delle transazioni, attese e righe elaborate al secondo. Blocchi più piccoli richiedono più commit, blocchi più grandi aumentano il lavoro da ripetere in caso di errore.

**Come gestisco la ripartenza e gli scarti?**

1. **Registro i progressi.** Se elaboro il file in ordine, salvo l'identificativo dell'importazione e l'ultima riga completata nella stessa transazione dei dati. Se il programma si arresta subito dopo il secondo commit, al riavvio trovo 1.000 come ultima riga elaborata.
2. **Evito duplicati.** Uso un identificativo stabile per lo stesso caricamento e un vincolo `UNIQUE (importazione_id, numero_riga)` nella tabella di appoggio. Così posso riconoscere una riga già ricevuta anche se il client ha perso la risposta al commit.
3. **Distinguo gli errori.** Per un problema temporaneo, come un deadlock in cui due transazioni si aspettano a vicenda, riprovo il blocco in una nuova transazione con un limite di tentativi. Per un prezzo non valido registro la riga e il motivo dello scarto. Se il listino deve essere completo, ne sospendo la pubblicazione finché il dato non viene corretto.

**Qual è la differenza tra un batch JDBC e un chunk transazionale?** Il batch raggruppa i comandi da inviare al database. Il chunk stabilisce quali righe confermare o annullare insieme. Se racchiudo tutto il ciclo in un'unica transazione, chiamare `executeBatch()` ogni 500 righe lascia aperta quella transazione fino alla fine. In Java posso usare [Spring Batch](https://docs.spring.io/spring-batch/reference/step/chunk-oriented-processing.html) per gestire una transazione per chunk.

**E se nessuno deve vedere un listino aggiornato a metà?**

Separerei il caricamento dalla pubblicazione. Mentre i clienti consultano il listino 1, preparo il listino 2 in blocchi da 500 righe. Posso usare `COPY` per caricare i blocchi in una tabella di appoggio (*staging*), dove controllo prezzi, codici duplicati e prodotti mancanti. Se devo caricare un milione di prezzi e il blocco 1.500 fallisce, ho già salvato 749.500 prezzi del nuovo listino. I clienti vedono ancora il listino 1.

Dopo aver verificato che il listino 2 sia completo, cambio in un'unica breve transazione il riferimento al listino attivo. Tutte le query che mostrano i prezzi devono usare quel riferimento. In questo modo **ogni chunk è indipendente durante il caricamento e l'intero listino diventa visibile con un solo commit**.

In PostgreSQL 17 l'opzione `ON_ERROR ignore` di `COPY FROM` può scartare righe con errori di conversione nei formati testo e CSV. Una violazione di chiave esterna può comunque interrompere il comando. Per questo verificherei sempre il numero di righe attese, caricate e scartate.

> **Risposta da colloquio**
>
> Dividerei il file in chunk da 500 righe, ciascuno in una transazione indipendente. Così limito la durata dei lock e, in caso di errore, ripeto solo il blocco fallito. Salverei i progressi nella stessa transazione dei dati. Se il listino deve diventare visibile tutto insieme, caricherei una nuova versione e la attiverei con un unico commit dopo averla validata.

**Per approfondire** · [RETURNING](https://www.postgresql.org/docs/17/dml-returning.html) · [INSERT e ON CONFLICT](https://www.postgresql.org/docs/17/sql-insert.html) · [Caricamenti massivi](https://www.postgresql.org/docs/17/populate.html) · [COPY](https://www.postgresql.org/docs/17/sql-copy.html) · [PreparedStatement](https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/PreparedStatement.html).

<details>
<summary><strong>Ripasso · </strong>Un UPDATE senza errori ha sicuramente riservato la merce?</summary>

Può aver trovato zero righe. Verifica RETURNING o il conteggio restituito dal driver.

</details>

[↑ Indice](#indice) · [Laboratorio SQL](#laboratorio)

---

<a id="cap-7"></a>

## 7. INDICI: PRINCIPI E TIPOLOGIE

### Quali vantaggi e costi comportano gli indici in termini di letture, scritture e spazio occupato?

Un **indice** è una struttura separata dai dati della tabella. Offre a PostgreSQL un percorso per trovare le righe che potrebbero soddisfare una condizione. Pensa alla pagina «I miei ordini» di un negozio con un milione di ordini. Se Anna ne ha solo due, conviene poterli localizzare senza esaminare tutti gli altri.

```sql
CREATE INDEX IF NOT EXISTS idx_ordini_cliente ON ordini (cliente_id);

SELECT id, totale
FROM ordini
WHERE cliente_id = 1;
```

Il database può cercare la chiave 1 nell'indice e usare i riferimenti trovati per raggiungere gli ordini 41 e 42. A seconda della query, un indice può anche fornire le righe già ordinate.

Il costo si paga in tre momenti.

- **Creazione.** PostgreSQL legge la tabella e costruisce la struttura.
- **Scrittura.** Un inserimento aggiunge voci agli indici pertinenti. Cambiare `cliente_id` richiede di indicizzare il nuovo valore. Le voci obsolete dovranno essere ripulite.
- **Conservazione.** Gli indici occupano spazio su disco e le pagine usate competono con i dati per la memoria disponibile.

Con i soli quattro ordini del laboratorio, leggere tutta la tabella può costare meno. Gli esempi di indici di questi capitoli sono alternative da valutare su carichi reali.

> **Risposta da colloquio**
>
> Un indice permette di trovare le righe senza dover esaminare tutta la tabella e può fornire i risultati già ordinati. Occupa spazio su disco e richiede lavoro aggiuntivo per mantenere le voci aggiornate quando i dati cambiano. Prima di crearlo valuterei quanto tempo risparmio sulle letture più frequenti e quanto rallento le scritture.

### Come funziona un indice B-tree e per quali operatori è generalmente adatto?

Un **B-tree** è un albero bilanciato che mantiene ordinate le chiavi. È il tipo creato da `CREATE INDEX` quando non specifichi un metodo. «Bilanciato» significa che tutte le pagine finali, chiamate *foglie*, si trovano alla stessa profondità.

Immagina un indice su `prezzo` e una ricerca fra 10 e 12 euro.

1. Dalla pagina iniziale, la *radice*, PostgreSQL confronta 10 con i valori che separano gli intervalli.
2. Segue i riferimenti alle pagine interne fino alla foglia in cui può iniziare l'intervallo.
3. Scorre le chiavi ordinate, passando alle foglie successive se necessario. Appena supera 12 può fermarsi. Le voci delle foglie contengono riferimenti alle righe della tabella.

```sql
CREATE INDEX idx_prodotti_prezzo ON prodotti (prezzo);

SELECT id, prezzo
FROM prodotti
WHERE prezzo BETWEEN 10 AND 12
ORDER BY prezzo;
```

L'ordinamento rende il B-tree adatto a `=`, `<`, `<=`, `>`, `>=` e a intervalli come `BETWEEN`, che include entrambi gli estremi. Può aiutare anche con `IN`, `IS NULL` e `ORDER BY`. Se il filtro restituisce quasi tutta la tabella, il vantaggio della ricerca iniziale si riduce.

> **Risposta da colloquio**
>
> Un B-tree è un albero bilanciato che mantiene le chiavi ordinate. PostgreSQL parte dalla radice e segue i riferimenti fino alle pagine finali, chiamate foglie. Per cercare prezzi tra 10 e 12 euro, individua il primo valore utile e scorre le chiavi fino a superare 12. È adatto a uguaglianze, confronti, intervalli con `BETWEEN` e ordinamenti con `ORDER BY`.

### Quali differenze ci sono tra indici B-tree, Hash, GIN, GiST, SP-GiST e BRIN?

Scelgo l'indice a partire dalla domanda che dovrà risolvere. Cercare una data precisa, verificare se un documento contiene una proprietà e trovare intervalli sovrapposti richiedono operazioni diverse.

| Metodo | Come organizza le informazioni | Esempio di ricerca |
| --- | --- | --- |
| B-tree | Mantiene le chiavi ordinate | Ordini di giugno, dal più recente |
| Hash | Calcola un codice a partire dal valore. Supporta l'uguaglianza | Trovare le righe con un dato codice esterno |
| GIN (*Generalized Inverted Index*) | Associa a ogni elemento interno i riferimenti ai documenti che lo contengono | Prodotti il cui elenco di etichette contiene «fragile» |
| GiST (*Generalized Search Tree*) | Organizza gruppi di valori mediante proprietà riassuntive, per esempio limiti spaziali | Prenotazioni il cui intervallo si sovrappone a un altro |
| SP-GiST (*Space-Partitioned GiST*) | Suddivide progressivamente lo spazio di ricerca in regioni | Punti geometrici dentro una determinata area |
| BRIN (*Block Range Index*) | Riassume gruppi di pagine fisicamente vicine | Eventi di un giorno in un archivio scritto in ordine temporale |

GiST e SP-GiST sono famiglie di strategie. Per sapere quali ricerche accelerano bisogna controllare che il tipo della colonna e l'operatore SQL siano supportati. Anche per una semplice uguaglianza partirei dal B-tree, che rimane utile per intervalli e ordinamenti.

> **Risposta da colloquio**
>
> Il B-tree supporta uguaglianze, intervalli e ordinamenti, mentre Hash serve solo per l’uguaglianza. GIN cerca elementi dentro documenti o array. GiST permette, per esempio, di cercare intervalli sovrapposti, mentre SP-GiST suddivide lo spazio di ricerca in regioni ed è utile per dati come i punti geometrici. BRIN riassume gruppi di pagine e conviene quando valori simili sono fisicamente vicini.

### Quando useresti un indice GIN su una colonna `jsonb` o su un array?

Userei GIN per cercare **un elemento all'interno di un valore composto**. In un indice invertito si parte dall'elemento cercato per risalire alle righe che lo contengono. Se dieci prodotti hanno l'etichetta «fragile», l'indice può recuperare i riferimenti a quei prodotti partendo dall'etichetta.

```sql
CREATE INDEX idx_prodotti_caratteristiche
ON prodotti USING gin (caratteristiche);

SELECT id, nome
FROM prodotti
WHERE caratteristiche @> '{"colore": "nero"}'::jsonb;
```

`@>` significa «contiene». Il prodotto può avere altre proprietà oltre al colore. Con la configurazione GIN predefinita per `jsonb` è possibile anche cercare una chiave al primo livello con `caratteristiche ? 'colore'`.

Se avessi una colonna `etichette text[]`, cioè un elenco di testi, potrei indicizzarla con GIN e cercare `etichette @> ARRAY['fragile']`.

E se mi servissero i prodotti con almeno 8 GB di memoria? `(caratteristiche ->> 'ram_gb')::integer >= 8` estrae del testo, lo converte e confronta numeri. Per quella ricerca valuterei un B-tree sull'espressione, assicurandomi che i dati siano convertibili. Più elementi contiene ogni documento, più lavoro può richiedere mantenere il GIN durante le scritture.

> **Risposta da colloquio**
>
> Userei GIN per cercare i prodotti che contengono una certa coppia chiave e valore in un documento `jsonb` oppure una specifica etichetta in un array. È un indice invertito, cioè permette di risalire dagli elementi alle righe che li contengono. Per confrontare un numero estratto dal documento con una soglia valuterei invece un B-tree sull’espressione numerica.

### Quando un indice BRIN può essere più conveniente di un B-tree?

Un **BRIN** è interessante quando la tabella è molto grande e valori simili si trovano in pagine vicine. Un esempio è un registro di eventi a cui aggiungiamo continuamente righe in ordine di arrivo.

```sql
CREATE INDEX idx_eventi_tempo_brin
ON eventi USING brin (created_at);
```

Per una data, la strategia predefinita registra minimo e massimo per gruppi di pagine. Ecco un esempio semplificato di archivio.

| Gruppo di pagine | Data minima | Data massima | Ricerca del 4 giugno |
| --- | --- | --- | --- |
| Primo | 1 giugno | 2 giugno | Escluso |
| Secondo | 3 giugno | 5 giugno | Da controllare |
| Terzo | 6 giugno | 8 giugno | Escluso |

Nel secondo gruppo potrebbero esserci soltanto eventi del 3 e del 5. PostgreSQL deve quindi ricontrollare le righe candidate. Il risultato finale resta esatto.

Il vantaggio è lo spazio ridotto, perché un riepilogo copre molte pagine. Se arrivano continuamente eventi storici in ordine casuale, gli intervalli tendono a sovrapporsi e si esclude poco. Per localizzare con precisione poche righe o produrre risultati già ordinati valuterei un B-tree.

> **Risposta da colloquio**
>
> Sceglierei BRIN per una tabella molto grande in cui l’ordine fisico delle righe rispecchia quello dei valori, per esempio un archivio di eventi inseriti in ordine temporale. Registrando le date minime e massime per gruppi di pagine, BRIN occupa meno spazio di un B-tree. PostgreSQL scarta i gruppi incompatibili con l’intervallo cercato e ricontrolla le righe nei gruppi rimasti.

### Qual è la differenza tra un indice parziale e un indice su espressione?

L'indice **parziale** sceglie *quali righe* indicizzare. Quello **su espressione** sceglie *quale valore* calcolare e conservare per ciascuna riga.

Supponiamo che quasi tutti gli ordini siano già conclusi. Un processo cerca continuamente i più vecchi ancora nello stato `CREATO`.

```sql
CREATE INDEX idx_ordini_da_gestire
ON ordini (created_at, id)
WHERE stato = 'CREATO';

SELECT id FROM ordini
WHERE stato = 'CREATO'
ORDER BY created_at, id
LIMIT 10;
```

L'indice contiene solo gli ordini da gestire. PostgreSQL deve poter dedurre, quando pianifica la query, che tutte le righe richieste rispettano la condizione dell'indice. Un piano generico con `stato = $1`, dove `$1` è un parametro ancora sconosciuto, potrebbe non poterlo fare.

Se invece cerco un cliente ignorando maiuscole e minuscole, posso indicizzare il risultato di `lower`, la funzione che converte il testo in minuscolo.

```sql
CREATE INDEX idx_clienti_email_minuscola
ON clienti (lower(email));

SELECT id FROM clienti
WHERE lower(email) = lower('ANNA@example.com');
```

Il calcolo avviene quando si crea o si aggiorna la voce d'indice. Le due tecniche si possono combinare aggiungendo un filtro a un indice su espressione.

> **Risposta da colloquio**
>
> Un indice parziale contiene soltanto le righe che rispettano una condizione, per esempio gli ordini ancora da elaborare. Un indice su espressione conserva il risultato di un calcolo, come `lower(email)` per cercare un indirizzo ignorando maiuscole e minuscole. Posso combinare le due tecniche, per esempio indicizzando l’email in minuscolo dei soli utenti attivi.

### Quando sceglieresti `CREATE INDEX CONCURRENTLY` e quali compromessi comporta?

Per osservare la differenza usa una [tabella ordinaria di prova](#condiviso). Sulle tabelle temporanee la costruzione avviene sempre in modalità ordinaria.

Durante una normale `CREATE INDEX`, le letture della tabella possono continuare, mentre le scritture devono aspettare. Se il negozio riceve ordini anche durante la manutenzione, un'attesa di diversi minuti potrebbe far scadere le richieste dei clienti.

```sql
CREATE INDEX CONCURRENTLY idx_ordini_data
ON ordini (created_at);
```

`CONCURRENTLY` consente a inserimenti, aggiornamenti e cancellazioni di proseguire durante la costruzione. PostgreSQL esegue due scansioni della tabella e deve aspettare alcune transazioni già in corso. L'operazione può quindi durare di più e aumentare il carico sul disco. Altre modifiche alla struttura della tabella possono comunque dover attendere.

Due precauzioni operative sono fondamentali.

1. Eseguo il comando **fuori da un blocco di transazione**. Se lo strumento di migrazione apre automaticamente una transazione, preparo un passaggio separato configurato per questo comando.
2. Se la costruzione fallisce, controllo che non sia rimasto un indice invalido. PostgreSQL può continuare a mantenerlo durante le scritture senza poterlo usare per le letture.

```sql
SELECT indexrelid::regclass AS indice, indisvalid AS valido
FROM pg_index
WHERE indrelid = 'ordini'::regclass;
```

`pg_index` è il catalogo degli indici. La conversione `::regclass` permette di passare dal nome di un oggetto al suo identificativo interno e di mostrarne il nome nei risultati.

> **Risposta da colloquio**
>
> Userei `CREATE INDEX CONCURRENTLY` su una tabella in produzione quando inserimenti, aggiornamenti e cancellazioni devono poter continuare durante la costruzione dell’indice. Servono due scansioni della tabella e può essere necessario attendere transazioni in corso, quindi l’operazione può durare di più. La eseguirei fuori da un blocco di transazione e, in caso di errore, controllerei se è rimasto un indice invalido.

**Per approfondire** · [Tipi di indice](https://www.postgresql.org/docs/17/indexes-types.html) · [B-tree](https://www.postgresql.org/docs/17/btree.html) · [GIN](https://www.postgresql.org/docs/17/gin.html) · [BRIN](https://www.postgresql.org/docs/17/brin.html) · [Indici su espressione](https://www.postgresql.org/docs/17/indexes-expressional.html) · [Indici parziali](https://www.postgresql.org/docs/17/indexes-partial.html) · [CREATE INDEX](https://www.postgresql.org/docs/17/sql-createindex.html).

<details>
<summary><strong>Ripasso · </strong>Perché un indice GIN su un documento può non aiutare il filtro sul prezzo numerico estratto?</summary>

Il contenimento JSON e un intervallo su un'espressione numerica usano operatori diversi. Per il secondo valuta un B-tree sull'espressione.

</details>

[↑ Indice](#indice) · [Laboratorio SQL](#laboratorio)

---

<a id="cap-8"></a>

## 8. INDICI COMPOSTI E PROGETTAZIONE DEGLI INDICI

### Perché l'ordine delle colonne in un indice B-tree composto è importante?

Un **indice composto** usa più colonne come chiave. Funziona come un elenco ordinato prima per cognome e, a parità di cognome, per nome. Chi cerca tutti i Rossi trova un unico gruppo. Chi cerca tutte le persone di nome Marco può dover controllare tanti gruppi diversi.

Con `(cliente_id, created_at)` PostgreSQL raggruppa le voci per cliente e, dentro ciascun gruppo, le ordina per data.

| Posizione nell'indice | Cliente | Data UTC | Ordine |
| --- | --- | --- | --- |
| 1 | 1 | 1 giugno | 41 |
| 2 | 1 | 2 giugno | 42 |
| 3 | 2 | 2 giugno | 43 |
| 4 | `NULL` | 3 giugno | 44 |

Una condizione di uguaglianza sulla prima colonna individua un gruppo. Un intervallo sulla seconda restringe la porzione da leggere dentro quel gruppo. Se filtro soltanto per data, le date ripartono per ogni cliente. Su PostgreSQL 17 può essere necessario scandire l'intero indice.

Dalla versione 18 l'ottimizzazione *skip scan* può effettuare più ricerche mirate, ad esempio quando esistono pochi valori distinti della prima colonna. Il vantaggio dipende dai dati. Se la ricerca principale riguarda le date di tutti i clienti, valuterei un indice che inizi per data.

> **Risposta da colloquio**
>
> Un B-tree composto ordina le voci per la prima colonna e, a parità di valore, per la seconda e così via. Un indice su `(cliente_id, created_at)` raggruppa gli ordini di ogni cliente per data. È efficace quando cerco gli ordini di un cliente in un intervallo, mentre filtrando solo per data potrei dover esaminare molti gruppi.

### Come progetteresti un indice per una query con uguaglianze, un intervallo temporale e un `ORDER BY`?

Parto dalla schermata da alimentare. Vogliamo i venti ordini pagati più recenti di Anna nel mese di giugno, usando i confini del mese in tempo universale coordinato (UTC).

```sql
SELECT id, created_at, totale
FROM ordini
WHERE cliente_id = 1
  AND stato = 'PAGATO'
  AND created_at >= TIMESTAMPTZ '2026-06-01 00:00:00+00'
  AND created_at <  TIMESTAMPTZ '2026-07-01 00:00:00+00'
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

Il limite superiore escluso comprende l'ultimo istante di giugno anche in presenza di frazioni di secondo. Nel laboratorio otteniamo prima il 42 e poi il 41.

```sql
CREATE INDEX idx_ordini_cliente_stato_data
ON ordini (cliente_id, stato, created_at DESC, id DESC);
```

I primi due campi individuano il gruppo del cliente e dello stato richiesti. La data restringe l'intervallo e fornisce già l'ordine desiderato. A parità di data, `id` rende stabile il risultato. Con un piano adatto il database può fermarsi dopo venti corrispondenze.

Se omettessi spesso lo stato, le date rimarrebbero raggruppate per stato. Per quella variante valuterei `(cliente_id, created_at DESC, id DESC)`. La scelta dipende anche dalle altre query che dovranno usare l'indice.

> **Risposta da colloquio**
>
> Per cercare gli ultimi ordini pagati di un cliente in un mese, metterei prima le colonne filtrate per uguaglianza, poi la data in ordine decrescente e infine l’ID per distinguere gli ordini con la stessa data. Così PostgreSQL può restringere la ricerca all’intervallo richiesto e, con `LIMIT`, fermarsi appena trova abbastanza righe. Verificherei il piano con `EXPLAIN ANALYZE`.

### Quando un indice può soddisfare l'ordinamento evitando un nodo `Sort`?

Un nodo `Sort` è il passaggio in cui PostgreSQL prende le righe prodotte da un'altra operazione e le riordina. Può evitarlo se il percorso di lettura restituisce già le righe nella sequenza richiesta.

Considera un B-tree su `(cliente_id, created_at, id)` con ordinamento crescente predefinito. Con `WHERE cliente_id = 1` la prima colonna ha un solo valore. Restano da ordinare data e identificativo.

| Ordinamento richiesto | Come si comporta l'indice |
| --- | --- |
| `created_at ASC, id ASC` | Lettura in avanti |
| `created_at DESC, id DESC` | Lettura all'indietro |
| `created_at DESC, id ASC` | Invertire la lettura cambia entrambe le direzioni. Occorre riordinare almeno i pari data oppure usare un indice con direzioni miste. |

Conta anche la posizione dei valori mancanti. Una colonna con ordinamento predefinito viene letta come `ASC NULLS LAST` in avanti e `DESC NULLS FIRST` all'indietro.

L'indice è particolarmente utile con `LIMIT`. Se serve quasi tutta la tabella, PostgreSQL può preferire leggerla in sequenza e ordinarla dopo. Mantengo sempre `ORDER BY` nella query quando l'ordine è un requisito.

> **Risposta da colloquio**
>
> PostgreSQL può evitare il nodo `Sort` se, tenuto conto delle colonne fissate per uguaglianza, la scansione del B-tree rispetta la clausola `ORDER BY`, compresa la posizione dei `NULL`. Può leggere l’indice anche all’indietro, ma così inverte tutte le direzioni. Per ordinare una data in senso decrescente e un ID in senso crescente, valuterei un indice con direzioni miste.

### Cos'è un covering index realizzato con `INCLUDE` e quando può favorire un index-only scan?

Un indice **copre una query** quando contiene tutti i valori di cui la query ha bisogno. Immagina di voler mostrare, per ciascun ordine di un cliente, data, identificativo e totale. Il totale serve solo per visualizzare il risultato.

```sql
CREATE INDEX idx_ordini_riepilogo
ON ordini (cliente_id, created_at DESC, id DESC)
INCLUDE (totale);

SELECT id, created_at, totale
FROM ordini
WHERE cliente_id = 1
ORDER BY created_at DESC, id DESC
LIMIT 10;
```

Le tre colonne prima di `INCLUDE` guidano la ricerca e l'ordinamento. `totale` viene conservato nelle foglie come dato aggiuntivo. Non determina l'ordine delle chiavi e, in un indice univoco, non partecipa al controllo di unicità.

PostgreSQL può quindi scegliere un **Index Only Scan**, un'operazione che ricava dall'indice tutti i valori richiesti. Rimane da verificare se la transazione può vedere ciascuna versione della riga, come spiegato nella prossima risposta.

Il vantaggio ha un costo. L'indice cresce e ogni modifica del totale richiede manutenzione. Aggiungerei colonne piccole e consultate spesso, evitando di copiare indiscriminatamente interi documenti JSONB.

> **Risposta da colloquio**
>
> Un indice copre una query quando contiene tutti i dati che le servono. Con `INCLUDE` posso aggiungere, per esempio, il totale da mostrare senza usarlo come chiave di ricerca o di ordinamento. Questo può favorire un `Index Only Scan`, soprattutto se PostgreSQL riesce a verificare la visibilità delle righe senza consultare le pagine della tabella.

### Quali condizioni legate alla visibility map possono richiedere accessi alla heap anche durante un index-only scan?

L'**heap** contiene le versioni fisiche delle righe. Anche se l'indice contiene le colonne richieste, PostgreSQL deve escludere le versioni che la transazione non può vedere, per esempio una modifica di un'altra sessione ancora in corso.

La **visibility map** è una piccola struttura associata alla tabella. Per ogni pagina dell'heap contiene un indicatore chiamato `all-visible`.

- **Indicatore attivo.** PostgreSQL sa che le versioni sulla pagina sono visibili a tutte le transazioni e può evitare di visitarla.
- **Indicatore spento.** Manca questa garanzia. Anche le righe rimaste invariate sulla stessa pagina possono richiedere un controllo nell'heap.

Una scrittura può spegnere l'indicatore. `VACUUM` può riattivarlo quando verifica che la pagina soddisfa di nuovo la condizione.

Ecco un possibile estratto illustrativo di `EXPLAIN ANALYZE`, il comando che esegue la query e mostra le operazioni effettive.

```text
Index Only Scan using idx_ordini_riepilogo on ordini
  Heap Fetches: 37
```

Sono state necessarie 37 verifiche nell'heap. Non significa che siano avvenute 37 letture fisiche dal disco. Più verifiche possono coinvolgere la stessa pagina, magari già in memoria.

> **Risposta da colloquio**
>
> La visibility map indica per quali pagine della tabella PostgreSQL ha la certezza che tutte le righe siano visibili a ogni transazione. Una modifica recente può togliere questa garanzia. Anche con un `Index Only Scan`, PostgreSQL deve allora verificare la visibilità delle righe interessate nella tabella. In `EXPLAIN ANALYZE` guarderei il contatore `Heap Fetches` per quantificare questi accessi.

### Come influiscono cardinalità, selettività e distribuzione dei valori sulla convenienza di un indice?

Quando si parla di una colonna, per **cardinalità** si intende spesso il numero di valori distinti. Nel piano di una query il termine può invece riferirsi al numero di righe prodotte da un'operazione. La **selettività** di un filtro si misura come frazione di righe che lo superano. Più la frazione è piccola, più il filtro è selettivo.

Immagina un milione di ordini con due soli stati.

| Filtro | Righe restituite | Frazione della tabella |
| --- | ---: | ---: |
| `stato = 'PAGATO'` | 999.000 | 99,9% |
| `stato = 'CREATO'` | 1.000 | 0,1% |

La cardinalità della colonna è due in entrambi i casi. La distribuzione è però molto sbilanciata. Per trovare i mille ordini ancora da gestire può bastare un piccolo indice parziale. Per tutti gli ordini pagati può convenire leggere direttamente la tabella.

```sql
ANALYZE ordini;
SELECT n_distinct, most_common_vals, most_common_freqs
FROM pg_stats
WHERE schemaname = (
    SELECT n.nspname
    FROM pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
    WHERE c.oid = 'ordini'::regclass
)
  AND tablename = 'ordini'
  AND attname = 'stato';
```

La sottoquery ricava lo schema effettivo della tabella `ordini` da due cataloghi di sistema, anche se la tabella è temporanea. `pg_stats` espone stime raccolte da `ANALYZE`. Gli ultimi due campi elencano valori frequenti e rispettive frequenze. Se `n_distinct` è negativo, il suo valore assoluto è la frazione stimata di valori distinti rispetto al numero di righe.

> **Risposta da colloquio**
>
> La cardinalità di una colonna indica quanti valori distinti contiene. Più è piccola la frazione di righe che soddisfano un filtro, più quel filtro è selettivo. Conta anche la distribuzione. Con due soli stati, un indice può essere molto utile per trovare lo 0,1% di ordini ancora da gestire e poco utile per recuperare tutti gli altri.

### Come individueresti indici ridondanti, poco usati o costosi da mantenere prima di eliminarli?

Partirei dalle statistiche degli indici della tabella. Mi interessa confrontare la frequenza d'uso con lo spazio occupato e la funzione di ciascun indice.

```sql
SELECT s.indexrelname AS indice,
       s.idx_scan, s.last_idx_scan,
       pg_size_pretty(pg_relation_size(s.indexrelid)) AS spazio,
       pg_get_indexdef(s.indexrelid) AS definizione
FROM pg_stat_user_indexes AS s
WHERE s.relid = 'ordini'::regclass
ORDER BY pg_relation_size(s.indexrelid) DESC;
```

`idx_scan` conta le scansioni avviate sull'indice. `last_idx_scan` indica l'ultimo utilizzo registrato. `pg_relation_size` misura i byte della struttura principale e `pg_size_pretty` li rende leggibili.

**Uno zero è un indizio.** Verificherei da quando osservo le statistiche, se sono state azzerate, se esistono letture sulle repliche e se il periodo comprende elaborazioni rare, per esempio la chiusura del mese. Controllerei anche eventuali vincoli di unicità e chiavi primarie.

Un indice su `(cliente_id, created_at)` può servire anche ricerche per solo cliente, ma quello su `(cliente_id)` è più piccolo. Prima di eliminarlo confronterei in un ambiente di prova i piani delle letture più importanti, i tempi di scrittura e lo spazio occupato, mantenendo la definizione per poterlo ricreare.

> **Risposta da colloquio**
>
> Controllerei frequenza e data dell’ultimo utilizzo in `pg_stat_user_indexes`, dimensioni e definizioni degli indici. Prima di considerare un indice superfluo verificherei se protegge un vincolo, serve a elaborazioni periodiche o sembra inutilizzato perché le statistiche sono state azzerate. Per indici simili confronterei in un ambiente di prova i piani delle letture e i tempi di scrittura con e senza l’indice.

**Per approfondire** · [Indici multicolonna](https://www.postgresql.org/docs/17/indexes-multicolumn.html) · [Skip scan in PostgreSQL 18](https://www.postgresql.org/docs/18/indexes-multicolumn.html) · [Ordinamento](https://www.postgresql.org/docs/17/indexes-ordering.html) · [Index-only scan](https://www.postgresql.org/docs/17/indexes-index-only-scans.html) · [Visibility map](https://www.postgresql.org/docs/17/storage-vm.html) · [Statistiche delle colonne](https://www.postgresql.org/docs/17/view-pg-stats.html) · [Utilizzo degli indici](https://www.postgresql.org/docs/17/monitoring-stats.html).

<details>
<summary><strong>Ripasso · </strong>Un indice che include il totale evita per forza tutti gli accessi alla tabella?</summary>

No. Se la visibilità di una pagina non è garantita, il database deve verificare le tuple nell'heap.

</details>

[↑ Indice](#indice) · [Laboratorio SQL](#laboratorio)

---

<a id="cap-9"></a>

## 9. EXPLAIN, QUERY PLANNER E OTTIMIZZAZIONE

### Qual è la differenza tra `EXPLAIN`, `EXPLAIN ANALYZE` ed `EXPLAIN (ANALYZE, BUFFERS)`?

Quando invii una query, il **planner** di PostgreSQL valuta diversi modi di ottenere il risultato e sceglie quello che stima meno costoso tra i candidati esaminati. Il **piano di esecuzione** descrive le operazioni scelte. Ogni operazione è un *nodo*. Per capire da dove arrivano i dati parti dai nodi più rientrati e risali a quelli che ne usano il risultato.

| Comando | Esegue la query? | Che cosa puoi scoprire |
| --- | --- | --- |
| `EXPLAIN` | No | Come il server prevede di leggere, unire o ordinare le righe. |
| `EXPLAIN ANALYZE` | Sì | Quanto impiega ogni operazione e quante righe restituisce davvero. |
| `EXPLAIN (ANALYZE, BUFFERS)` | Sì | Anche quante volte il server accede alle pagine di dati e agli eventuali file temporanei. |

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, totale
FROM ordini
WHERE cliente_id = 1;
```

Il piano ti mostra il lavoro fatto per trovare gli ordini 41 e 42. Per vedere gli ordini esegui la sola `SELECT`. Sulle tabelle temporanee del laboratorio vedrai accessi `local`. Su una tabella ordinaria i buffer condivisi sono indicati con `shared`.

**Attenzione alle scritture.** Con `EXPLAIN ANALYZE DELETE ...` le righe vengono davvero cancellate. Studia le scritture su dati di prova. Un `ROLLBACK` può annullare le modifiche alle tabelle, ma un valore già ottenuto da una sequenza rimane consumato.

> **Risposta da colloquio**
>
> Con `EXPLAIN` vedo il piano scelto da PostgreSQL e i costi stimati senza eseguire la query. Con `EXPLAIN ANALYZE` la eseguo davvero e confronto le stime con i tempi e le righe effettive. Con `EXPLAIN (ANALYZE, BUFFERS)` vedo anche gli accessi alle pagine in memoria, le letture e l’uso di file temporanei.

### Come interpreteresti `cost`, `rows`, `width` e i tempi effettivi di un piano?

Un **costo stimato** serve a confrontare piani alternativi per la stessa query. Il **tempo effettivo** è ciò che hai misurato in una specifica esecuzione. Ecco un possibile estratto didattico per la query precedente. I numeri possono cambiare tra installazioni.

```text
Seq Scan on ordini  (cost=0.00..1.05 rows=2 width=14)
                    (actual time=0.010..0.013 rows=2 loops=1)
  Filter: (cliente_id = 1)
  Rows Removed by Filter: 2
```

- `cost=0.00..1.05` indica il costo stimato per iniziare a restituire righe e quello per completare il nodo. Le unità sono convenzionali, diverse dai millisecondi.
- `rows=2` nella prima riga indica quante righe dovrebbero **uscire** dal nodo. `width=14` stima i byte medi di ciascuna riga restituita.
- `actual time` riporta i millisecondi fino alla prima riga e fino alla fine. Il secondo `rows=2` conferma la stima. Il filtro ha scartato altre due righe.

Se `loops=100`, tempi e righe effettivi sono medie per esecuzione. Una media di 2 righe significa circa 200 righe restituite complessivamente. Evita di sommare i tempi di tutti i nodi perché il tempo del padre include già quello dei figli. Per la durata complessiva sul server cerca `Execution Time`.

> **Risposta da colloquio**
>
> `cost` indica il costo stimato di avvio e quello totale in unità convenzionali. `rows` stima quante righe usciranno dal nodo e `width` quanti byte occuperà in media ciascuna. In `actual time` leggo i millisecondi fino alla prima riga e fino alla fine. Se il nodo viene eseguito più volte, i tempi e le righe effettive sono medie per esecuzione.

### Quali differenze ci sono tra `Seq Scan`, `Index Scan`, `Index Only Scan` e `Bitmap Heap Scan`?

Immagina di cercare gli ordini di Anna. Le righe della tabella si trovano nell'**heap**, l'insieme delle pagine che contengono i dati. Un indice può indicare dove cercare. Le strategie cambiano in base al numero di risultati attesi e a quanto sono dispersi.

| Nodo | Come recupera le righe | Quando può convenire |
| --- | --- | --- |
| `Seq Scan` | Percorre le pagine della tabella e applica il filtro. | Tabella piccola o gran parte delle righe necessaria. |
| `Index Scan` | Cerca nell'indice e segue i riferimenti alle righe nell'heap. | Poche righe o risultati già nell'ordine richiesto. |
| `Index Only Scan` | Ricava i valori dall'indice e controlla la visibilità delle righe. | L'indice contiene i dati necessari e molte pagine sono visibili a tutti. |
| `Bitmap Heap Scan` | Legge le pagine candidate raggruppando gli accessi per pagina. | Molti risultati sparsi che porterebbero a visitare più volte le stesse pagine. |

Nel quarto caso un `Bitmap Index Scan` costruisce prima una mappa delle posizioni candidate. Più mappe possono essere combinate.

In un `Index Only Scan` controlla `Heap Fetches`. Se vale 30, il server ha dovuto consultare l'heap 30 volte per verificare la visibilità. La *visibility map*, che segnala le pagine visibili a tutti, non bastava per quei controlli.

> **Risposta da colloquio**
>
> Con `Seq Scan` PostgreSQL percorre la tabella, mentre con `Index Scan` trova nell’indice i riferimenti alle righe da leggere. Con `Index Only Scan` ricava i dati dall’indice, ma può dover consultare la tabella per verificare la visibilità delle righe. Con `Bitmap Heap Scan` usa una mappa delle posizioni candidate per raggruppare le letture per pagina.

### Come funzionano i join `Nested Loop`, `Hash Join` e `Merge Join`?

Una `JOIN` stabilisce quali righe abbinare. L'algoritmo scelto dal planner stabilisce come trovare gli abbinamenti. Considera questa query.

```sql
SELECT o.id, c.nome
FROM ordini o
JOIN clienti c ON c.id = o.cliente_id
WHERE o.stato = 'PAGATO';
```

Nei dati di esempio trovi 41 e 42, entrambi di Anna. Ecco tre modi di ottenere quel risultato.

1. **Nested Loop**, o ciclo annidato. Per ciascun ordine pagato cerca il cliente corrispondente. Con due ordini e un indice su `clienti.id` bastano poche ricerche. Se gli ordini fossero milioni, controllerei quante volte viene eseguito il nodo interno.
2. **Hash Join**. Costruisce una tabella di ricerca in memoria su uno degli insiemi, per esempio associando ogni ID al relativo cliente. Per ogni ordine cerca l'ID nella struttura. È utile per confronti di uguaglianza su molti dati. Se la struttura è troppo grande, possono servire più passaggi e file temporanei.
3. **Merge Join**. Percorre due insiemi ordinati per la chiave di unione. Avanza sul lato con la chiave minore e abbina quelle uguali. È interessante se due indici forniscono già l'ordine necessario.

La stessa query può cambiare algoritmo al crescere dei dati.

> **Risposta da colloquio**
>
> Con un `Nested Loop` PostgreSQL cerca le corrispondenze per ogni riga del primo insieme. È efficace con poche righe e un indice adatto sul secondo insieme. Un `Hash Join` costruisce una tabella di ricerca su un lato e la consulta per l’altro. Un `Merge Join` scorre entrambi gli insiemi ordinati per la chiave comune e abbina i valori uguali.

### Quali informazioni ricaveresti dai nodi `Sort`, `Aggregate`, `HashAggregate` e `Materialize`?

Una volta recuperate le righe, PostgreSQL può doverle riordinare, riassumere o riutilizzare. Prova a individuare quali operazioni servono per questo report.

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT cliente_id, SUM(totale) AS spesa
FROM ordini
WHERE cliente_id IS NOT NULL
GROUP BY cliente_id
ORDER BY spesa DESC;
```

Prima si calcola una somma per cliente. Poi si ordinano le somme. Il report restituisce 70 per Anna e 15 per Luca, considerando qui tutti gli stati degli ordini.

- **Sort** ordina le righe. Guarda `Sort Key` per la chiave e `Sort Method` per il metodo. `external merge` insieme a `Disk` indica che sono stati usati file temporanei.
- **Aggregate** nella sua forma semplice calcola un risultato complessivo, per esempio `SELECT SUM(totale) FROM ordini`.
- **HashAggregate** mantiene un risultato parziale per ciascun gruppo in una tabella di ricerca. Controlla memoria e numero di lotti, indicati da `Batches`. In alternativa `GroupAggregate` sfrutta righe già ordinate per gruppo.
- **Materialize** conserva temporaneamente le righe prodotte da un nodo per poterle rileggere, per esempio in un ciclo annidato. La struttura dura per l'esecuzione della query.

Il piano reale può includere solo alcuni di questi nodi.

> **Risposta da colloquio**
>
> In `Sort` controllo per quali colonne vengono ordinate le righe e se l’ordinamento ha richiesto file su disco. `Aggregate` può calcolare un totale complessivo, mentre `HashAggregate` usa una tabella di ricerca per mantenere un risultato per gruppo. In quel caso verifico memoria e numero di lotti. `Materialize` conserva temporaneamente le righe per rileggerle senza ripetere il calcolo.

### Perché PostgreSQL può scegliere una scansione sequenziale anche se esiste un indice?

L'indice ha un costo di consultazione. Dopo averlo letto, PostgreSQL può dover raggiungere molte pagine diverse della tabella. Se finirà per leggerle quasi tutte, percorrerle una volta in sequenza può richiedere meno lavoro.

Immagina una tabella con un milione di ordini. Se 950.000 sono pagati e 50 sono contestati, un indice su `stato` può essere prezioso per i contestati e poco utile per i pagati. Il risultato dipende anche dalle colonne richieste, dalla disposizione dei dati e dalle pagine già in memoria.

```sql
EXPLAIN SELECT * FROM ordini WHERE stato = 'PAGATO';
EXPLAIN SELECT * FROM ordini WHERE stato = 'CONTESTATO';
```

Con i quattro ordini dell'esercizio potresti osservare due `Seq Scan` anche dopo aver creato l'indice. Basta pochissimo lavoro per leggere tutta la tabella.

**Come distinguere una scelta ragionevole da una stima sbagliata?** Confronta `rows` stimato ed effettivo. Se il planner prevedeva 950.000 risultati e ne trovi 50, controlla prima le statistiche. Se le stime sono corrette, verifica anche se il filtro usa operatori ed espressioni compatibili con l'indice disponibile.

> **Risposta da colloquio**
>
> PostgreSQL confronta i costi stimati delle alternative. Su una tabella piccola o quando il filtro seleziona quasi tutte le righe, leggere direttamente le pagine in sequenza può costare meno che consultare l’indice e poi raggiungere le righe sparse nella tabella. Se la scelta mi sorprende, verifico con `EXPLAIN ANALYZE` quanto le righe stimate si avvicinino a quelle effettive.

### Come influiscono le statistiche raccolte da `ANALYZE` e le extended statistics sulla scelta dei piani?

Per scegliere il piano, il server deve prevedere quante righe supereranno un filtro. Il comando autonomo `ANALYZE ordini` aggiorna le informazioni usate per fare queste stime. L'opzione `ANALYZE` dentro `EXPLAIN` ha un altro scopo, quello di misurare un'esecuzione.

Tra le statistiche di una colonna trovi la frazione di valori nulli, il numero stimato di valori diversi, i valori più frequenti e un **istogramma**, cioè una suddivisione dei valori in intervalli che aiuta a stimare filtri come `totale > 100`.

Con due filtri, le sole statistiche individuali possono ingannare. Supponi che il cliente 1 abbia il 10% degli ordini e che il 20% di tutti gli ordini sia pagato. Trattando i due eventi come indipendenti, il planner potrebbe stimare il 2% per la combinazione. Se il cliente 1 ha pagato tutti gli ordini, la percentuale vera è il 10%.

```sql
CREATE STATISTICS stat_cliente_stato (mcv, dependencies, ndistinct)
ON cliente_id, stato FROM ordini;

ANALYZE ordini;
```

Le **statistiche estese** descrivono combinazioni frequenti (*most common values*, `mcv`), dipendenze fra colonne e numero di combinazioni distinte. `CREATE STATISTICS` specifica cosa osservare. `ANALYZE` raccoglie i dati. Verifica poi se la stima è migliorata.

> **Risposta da colloquio**
>
> `ANALYZE` raccoglie informazioni sulla distribuzione dei valori che PostgreSQL usa per stimare quante righe soddisferanno un filtro e scegliere come leggerle o unirle. Se due colonne sono correlate, trattarle come indipendenti può falsare le stime. Con `CREATE STATISTICS` indico quali colonne studiare insieme, poi eseguo `ANALYZE` per raccogliere le statistiche estese.

### Come analizzeresti una query lenta distinguendo problemi di indici, I/O, ordinamenti, memoria e lock?

Per prima cosa distinguerei il tempo dell'intera richiesta Java da quello trascorso sul database. Una richiesta di cinque secondi potrebbe impiegarne quattro in attesa di una connessione. Riprodurrei il problema con gli stessi parametri e volumi simili.

1. **Attese.** Mentre la query è lenta, controllo `pg_stat_activity`. Se `wait_event_type` vale `Lock`, verifico chi la sta bloccando. Rilanciarla quando il blocco è sparito potrebbe nascondere la causa.
2. **Piano.** Su una lettura riproducibile uso `EXPLAIN (ANALYZE, BUFFERS)`. Cerco la prima grande differenza tra righe attese e ottenute, filtri che scartano molte righe, nodi costosi ripetuti migliaia di volte e possibili indici adatti.
3. **I/O**, cioè letture e scritture. `shared hit` indica accessi soddisfatti dalla memoria condivisa, `shared read` blocchi caricati al suo interno, anche dalla cache del sistema operativo. Per stimare il tempo di lettura servono misure ulteriori, per esempio `track_io_timing`.
4. **Memoria.** Guardo `temp read/written`, ordinamenti su disco e lotti degli hash. Prima di aumentare `work_mem` considero quante operazioni e sessioni possono consumare memoria insieme.

Infine cambio una cosa alla volta, ripeto la misura e controllo che il risultato rimanga corretto.

> **Risposta da colloquio**
>
> Partirei da `pg_stat_activity` per capire se la query sta aspettando un lock. Con `EXPLAIN (ANALYZE, BUFFERS)` confronterei righe stimate ed effettive, pagine lette e uso di file temporanei. Una scansione che scarta molte righe può suggerire un indice. Un ordinamento che usa il disco mi porterebbe a verificare la memoria disponibile per quella operazione.

**Per approfondire** · [Leggere un piano](https://www.postgresql.org/docs/17/using-explain.html) · [EXPLAIN](https://www.postgresql.org/docs/17/sql-explain.html) · [Algoritmi di join](https://www.postgresql.org/docs/17/planner-optimizer.html) · [Statistiche](https://www.postgresql.org/docs/17/planner-stats.html) · [Memoria per operazione](https://www.postgresql.org/docs/17/runtime-config-resource.html) · [Index-only scan](https://www.postgresql.org/docs/17/indexes-index-only-scans.html)

<details>
<summary><strong>Ripasso · </strong>Un nodo riporta 5 righe effettive e 100 cicli. Quante righe ha prodotto in tutto, approssimativamente?</summary>

Circa 500. Il numero di righe effettive è una media per ciclo e può essere arrotondato.

</details>

[↑ Indice](#indice) · [Laboratorio SQL](#laboratorio)

---

<a id="cap-10"></a>

## 10. TRANSAZIONI, ACID, MVCC E ISOLAMENTO

> Per le prove tra due connessioni usa la [variante condivisa del laboratorio](#condiviso). Ogni esempio sulle scorte parte da 5 pezzi del prodotto 7 e versione 0, salvo diversa indicazione.

### Cos'è una transazione e cosa significano le proprietà ACID?

Una **transazione** è un insieme di operazioni sul database che l'applicazione vuole confermare o annullare come un'unica unità. Immagina di aver digitato la disponibilità sbagliata per un prodotto. Puoi provare l'effetto senza conservare la modifica.

```sql
BEGIN;
UPDATE prodotti SET disponibilita = 4 WHERE id = 7;
SELECT disponibilita FROM prodotti WHERE id = 7;  -- 4
ROLLBACK;
SELECT disponibilita FROM prodotti WHERE id = 7;  -- di nuovo 5
```

`BEGIN` apre la transazione. `ROLLBACK` annulla le modifiche, mentre `COMMIT` le confermerebbe. Con l'autocommit attivo e senza un blocco esplicito, ogni istruzione riuscita viene confermata separatamente.

Le iniziali **ACID** riassumono quattro proprietà.

- **Atomicità.** Se la prenotazione della merce e la creazione dell'ordine appartengono alla stessa transazione, un rollback annulla entrambe.
- **Consistenza.** I dati devono rispettare le regole definite. Se vuoi impedire scorte negative devi esprimere il vincolo, per esempio con `CHECK (disponibilita >= 0)` e `NOT NULL`.
- **Isolamento.** Regola ciò che le transazioni concorrenti possono vedere e come possono interferire.
- **Durabilità.** Con le normali impostazioni di persistenza, le modifiche confermate sopravvivono a un arresto improvviso del server.

Il rollback del database non annulla un pagamento già effettuato tramite un servizio esterno.

> **Risposta da colloquio**
>
> Una transazione raggruppa operazioni da confermare o annullare insieme, come creare un ordine e prenotare la merce. Questa è l’atomicità. La consistenza richiede che i dati rispettino i vincoli definiti, mentre l’isolamento regola quali modifiche possono vedere le transazioni concorrenti. La durabilità garantisce che le modifiche confermate sopravvivano a un arresto improvviso del server.

### Cos'è MVCC e perché PostgreSQL conserva versioni diverse di una riga?

**MVCC** significa *Multi-Version Concurrency Control*, cioè controllo della concorrenza attraverso più versioni dei dati. PostgreSQL separa la riga logica, per esempio il prodotto 7, dalle sue versioni fisiche, che possono riportare quantità diverse.

Supponi che siano disponibili cinque pezzi e che una transazione A esegua questa modifica.

```sql
BEGIN;
UPDATE prodotti
SET disponibilita = disponibilita - 1
WHERE id = 7;
-- Lascia aperta la transazione per la prova.
```

A ha creato una versione con quattro pezzi e può già leggerla. In una seconda connessione B esegui una lettura ordinaria.

```sql
SELECT disponibilita FROM prodotti WHERE id = 7;
```

B vede ancora cinque pezzi senza dover aspettare A. Se A esegue `ROLLBACK`, la modifica viene annullata. Se esegue `COMMIT`, B vedrà quattro pezzi alla lettura successiva con il livello predefinito. Scegli `ROLLBACK` in A per lasciare invariati i dati dell'esercizio.

Conservare la versione precedente consente ai lettori di ottenere dati coerenti mentre altri modificano la tabella. **Due scritture sulla stessa riga possono comunque bloccarsi a vicenda.**

> **Risposta da colloquio**
>
> MVCC è il meccanismo con cui PostgreSQL gestisce la concorrenza mantenendo più versioni della stessa riga. Quando una transazione aggiorna un prodotto, crea una nuova versione. Un’altra transazione può continuare a leggere la precedente se è quella visibile per lei, senza aspettare che la scrittura termini. Due aggiornamenti sulla stessa riga possono comunque bloccarsi a vicenda.

### Come determina PostgreSQL quali versioni delle righe sono visibili a una transazione?

Una **snapshot** è una fotografia logica della visibilità dei dati. Per crearla PostgreSQL registra informazioni sulle transazioni in corso e sui loro identificativi. Non deve copiare la tabella.

Ogni versione della riga contiene metadati che puoi osservare.

```sql
SELECT id, disponibilita, xmin, xmax
FROM prodotti
WHERE id = 7;
```

- `xmin` identifica la transazione che ha creato questa versione.
- `xmax` può contenere informazioni sulla transazione che l'ha eliminata o sostituita, oppure su blocchi della riga. Un valore diverso da zero, da solo, non dimostra che la riga sia stata eliminata.

Per una normale lettura, semplificando, PostgreSQL verifica che la creazione sia visibile alla snapshot e che non sia visibile una successiva eliminazione o sostituzione. Considera anche le operazioni precedenti della propria transazione e l'esito delle altre, comprese quelle annullate.

Se A stava ancora modificando la disponibilità quando B ha acquisito la snapshot, il successivo commit di A non cambia quella fotografia. Il momento in cui B acquisisce una nuova fotografia dipende dal livello di isolamento. Per questo confrontare soltanto i numeri degli identificativi non basta.

> **Risposta da colloquio**
>
> PostgreSQL confronta i dati di ogni versione della riga con lo snapshot, cioè la fotografia delle transazioni visibili alla lettura. Usa `xmin` per risalire a chi ha creato la versione e controlla `xmax` per capire se è stata eliminata o sostituita. Se la modifica di un’altra transazione è ancora in corso, una lettura ordinaria vede la versione precedente già confermata.

### Qual è la differenza tra `READ COMMITTED`, `REPEATABLE READ` e `SERIALIZABLE` in PostgreSQL?

Il **livello di isolamento** stabilisce quali effetti delle operazioni concorrenti possono comparire nella tua transazione. In PostgreSQL il livello predefinito è `READ COMMITTED`.

| Livello | Per una normale SELECT | Conseguenza |
| --- | --- | --- |
| `READ COMMITTED` | Nuova snapshot all'inizio di ogni istruzione. | Due letture nella stessa transazione possono dare risultati diversi. |
| `REPEATABLE READ` | Snapshot stabile dalla prima istruzione che richiede una fotografia dei dati. | Le letture restano coerenti, ma transazioni che aggiornano righe diverse possono violare insieme una regola. |
| `SERIALIZABLE` | Snapshot stabile e controlli aggiuntivi sulle interazioni. | Le transazioni serializzabili confermate devono produrre un effetto equivalente a un possibile ordine di esecuzione una alla volta. |

**Prova con due connessioni.** Parti dal prodotto 7 con cinque pezzi. Esegui le righe in ordine dall'alto verso il basso.

| Passo | Connessione A | Connessione B |
| --- | --- | --- |
| 1 | `BEGIN ISOLATION LEVEL REPEATABLE READ;` | |
| 2 | `SELECT disponibilita FROM prodotti WHERE id = 7;` → 5 | |
| 3 | | `BEGIN;` |
| 4 | | `UPDATE prodotti SET disponibilita = 4 WHERE id = 7;` |
| 5 | | `COMMIT;` |
| 6 | `SELECT disponibilita FROM prodotti WHERE id = 7;` → 5 | |
| 7 | `COMMIT;` | |

Ora una nuova lettura vede 4. Ripristina la disponibilità a 5 nel database di prova e ripeti con `READ COMMITTED`. Al passo 6 otterrai 4. In PostgreSQL il livello `READ UNCOMMITTED` si comporta come `READ COMMITTED`.

> **Risposta da colloquio**
>
> Con `READ COMMITTED`, il livello predefinito, ogni `SELECT` ordinaria vede i dati confermati all’inizio dell’istruzione. Con `REPEATABLE READ` le letture della transazione condividono la stessa fotografia, oltre alle proprie modifiche. `SERIALIZABLE` aggiunge controlli e può interrompere una transazione per garantire che l’effetto complessivo equivalga a eseguire le transazioni una alla volta in qualche ordine.

### Che cosa sono dirty read, non-repeatable read, phantom read e serialization anomaly?

Un'**anomalia** è un effetto che puoi osservare quando più transazioni si sovrappongono. Per distinguerle chiediti che cosa è cambiato.

- **Dirty read**, lettura sporca. B legge i quattro pezzi scritti da A prima che A confermi. A annulla la modifica e B ha preso una decisione su un dato mai confermato.
- **Non-repeatable read**, lettura non ripetibile. B legge due volte il prodotto 7 e trova prima cinque pezzi e poi quattro, perché nel frattempo A ha confermato l'aggiornamento.
- **Phantom read**, lettura fantasma. B ripete la ricerca degli ordini pagati e trova un ordine in più perché A ne ha inserito uno che soddisfa il filtro.
- **Serialization anomaly**, anomalia di serializzazione. L'effetto complessivo delle transazioni confermate non sarebbe possibile eseguendole una alla volta in alcun ordine. Un esempio è la cancellazione simultanea di due turni di reperibilità descritta sotto.

| Anomalia possibile in PostgreSQL | Read committed | Repeatable read | Serializable |
| --- | --- | --- | --- |
| Lettura sporca | No | No | No |
| Lettura non ripetibile | Sì | No | No |
| Lettura fantasma | Sì | No | No |
| Anomalia di serializzazione | Sì | Sì | No |

Un dettaglio importante per il colloquio è che PostgreSQL impedisce le letture fantasma già con `REPEATABLE READ`, offrendo una garanzia più forte del minimo richiesto dallo standard SQL.

> **Risposta da colloquio**
>
> Una dirty read è la lettura di modifiche altrui ancora da confermare, che PostgreSQL impedisce sempre. Nella non-repeatable read rileggo la stessa riga e trovo valori diversi, mentre nella phantom read cambia l’insieme delle righe che soddisfano un filtro. Una serialization anomaly si verifica quando nessun ordine di esecuzione sequenziale delle transazioni confermate potrebbe produrre il risultato osservato.

### Quali anomalie può prevenire `SERIALIZABLE` e come gestiresti un errore `serialization_failure`?

Immagina che Anna e Luca siano entrambi reperibili e che debba rimanere **almeno una persona in servizio**. Ogni operazione di uscita controlla prima che i reperibili siano almeno due.

1. Anna e Luca leggono contemporaneamente il conteggio e trovano 2.
2. Anna disattiva il proprio turno. Luca fa lo stesso sul suo.
3. Con `REPEATABLE READ` entrambi possono confermare perché scrivono su righe diverse. Rimangono zero reperibili.

Questa anomalia si chiama *write skew*. In qualunque esecuzione sequenziale, la seconda persona avrebbe contato un solo reperibile e sarebbe rimasta. Se entrambe le transazioni eseguono il controllo e usano `SERIALIZABLE`, PostgreSQL può interromperne una per evitare il risultato incoerente.

L'applicazione riceve il codice di errore standard **SQLSTATE `40001`**. Anche `REPEATABLE READ` può restituirlo in caso di aggiornamenti concorrenti.

In Java ripartirei con una **nuova transazione** che ripete lettura, decisione, aggiornamento e commit. Ripetere solo l'ultimo `UPDATE` ignorerebbe il nuovo conteggio. Limiterei i tentativi e introdurrei una breve attesa variabile. Il ciclo deve includere il commit, dove l'errore può emergere, ed evitare di ripetere effetti esterni come l'invio di un messaggio.

> **Risposta da colloquio**
>
> `SERIALIZABLE` impedisce anche anomalie come il write skew, in cui due transazioni leggono gli stessi dati e modificano righe diverse violando insieme una regola. Se ricevo `serialization_failure`, codice `40001`, riprovo l’intera operazione in una nuova transazione, comprese le letture e le decisioni. Limito i tentativi e faccio attenzione a non ripetere effetti esterni come un addebito.

### Perché una transazione lunga può interferire con il recupero delle versioni obsolete delle righe?

Se una transazione conserva una vecchia snapshot, alcune versioni superate per le nuove letture restano indispensabili per quella fotografia. `VACUUM` può lavorare, ma deve rinviare la pulizia delle versioni ancora necessarie.

Immagina un report in `REPEATABLE READ` aperto da un'ora. Mentre il report legge i dati, migliaia di ordini cambiano stato. Alcune vecchie versioni devono restare disponibili. La tabella può crescere, richiedere più letture e occupare spazio che sarebbe altrimenti riutilizzabile.

```sql
SELECT pid, state, xact_start, backend_xmin,
       clock_timestamp() - xact_start AS durata, query
FROM pg_stat_activity
WHERE datname = current_database()
  AND xact_start IS NOT NULL
  AND pid <> pg_backend_pid()
ORDER BY xact_start;
```

`pid` identifica il processo. `xact_start` indica quando è iniziata la transazione. `backend_xmin` aiuta a capire se la sessione mantiene un limite di visibilità vecchio. La sola durata non prova che stia trattenendo versioni.

Controllerei soprattutto le sessioni `idle in transaction`, in attesa dell'applicazione con una transazione aperta. Eviterei di lasciare una transazione aperta mentre si attende una risposta HTTP, un input dell'utente o l'elaborazione di un file.

> **Risposta da colloquio**
>
> Una transazione lunga può mantenere una fotografia dei dati che richiede ancora vecchie versioni delle righe. Finché quelle versioni possono servirle, `VACUUM` deve rinviarne la rimozione. Lo spazio rimane occupato e la tabella può crescere. Cercherei in `pg_stat_activity` le transazioni aperte da molto tempo, soprattutto quelle ferme in attesa dell’applicazione.

**Per approfondire** · [Transazioni](https://www.postgresql.org/docs/17/tutorial-transactions.html) · [MVCC](https://www.postgresql.org/docs/17/mvcc-intro.html) · [Colonne di sistema](https://www.postgresql.org/docs/17/ddl-system-columns.html) · [Isolamento](https://www.postgresql.org/docs/17/transaction-iso.html) · [Gestione degli errori 40001](https://www.postgresql.org/docs/17/mvcc-serialization-failure-handling.html) · [VACUUM](https://www.postgresql.org/docs/17/routine-vacuuming.html)

<details>
<summary><strong>Ripasso · </strong>Quando può cambiare il risultato fra due SELECT ordinarie nella stessa transazione?</summary>

In READ COMMITTED ogni istruzione vede una nuova fotografia. Un'altra sessione può avere confermato una modifica nel frattempo.

</details>

[↑ Indice](#indice) · [Laboratorio SQL](#laboratorio)

---

<a id="cap-11"></a>

## 11. LOCK, CONCORRENZA E OPTIMISTIC LOCKING

> Per le prove tra due connessioni usa la [variante condivisa del laboratorio](#condiviso). Ogni esempio sulle scorte parte da 5 pezzi del prodotto 7 e versione 0, salvo diversa indicazione.

### Qual è la differenza tra lock a livello di tabella, di riga e advisory lock?

Un **lock** è una protezione che regola l'accesso concorrente a una risorsa. Una seconda operazione può procedere se il lock che richiede è compatibile con quelli già concessi. Altrimenti, di norma, attende.

| Risorsa protetta | Esempio | Effetto |
| --- | --- | --- |
| Tabella | Una normale `SELECT` prende un lock `ACCESS SHARE`. | Le letture restano compatibili con le normali scritture. Un `ALTER TABLE` che richiede `ACCESS EXCLUSIVE` deve aspettare. |
| Riga | `SELECT ... FOR UPDATE` sul prodotto 7. | Un altro aggiornamento della stessa riga attende. Una normale lettura può vedere la versione già confermata. |
| Chiave scelta dall'applicazione | Due istanze di uno scheduler concordano che 501 identifichi il lavoro di chiusura giornaliera. | Solo chi rispetta la convenzione è coordinato da questo *advisory lock*. |

```sql
BEGIN;
SELECT pg_try_advisory_xact_lock(501);
-- Se restituisce true, esegui il lavoro qui.
-- Se restituisce false, un'altra sessione detiene il blocco.
COMMIT;
```

`try` chiede di avere una risposta immediata. `xact` indica che il blocco viene rilasciato alla fine della transazione. Un advisory lock di sessione, invece, può sopravvivere al commit e restare sulla connessione fisica anche quando l'applicazione la restituisce al pool.

> **Risposta da colloquio**
>
> Un lock di tabella regola quali operazioni possono svolgersi contemporaneamente sull’intera tabella. Un lock di riga protegge singole righe, per esempio da aggiornamenti concorrenti, lasciando possibili le letture ordinarie. Un advisory lock riguarda invece una chiave scelta dall’applicazione. Lo userei per coordinare due istanze di uno scheduler, purché entrambe rispettino la stessa convenzione.

### Quali differenze ci sono tra `FOR UPDATE`, `FOR NO KEY UPDATE`, `FOR SHARE` e `FOR KEY SHARE`?

Queste clausole permettono di leggere una riga e contemporaneamente richiedere un lock su di essa. Servono quando devi mantenere una protezione tra la lettura e una decisione successiva. Nella tabella, “incompatibile” significa che un'altra transazione deve attendere prima di ottenere quel tipo di lock sulla stessa riga.

| Lock già acquisito | Altri lock di riga incompatibili |
| --- | --- |
| `FOR UPDATE` | Tutti e quattro. |
| `FOR NO KEY UPDATE` | `FOR UPDATE`, `FOR NO KEY UPDATE`, `FOR SHARE`. |
| `FOR SHARE` | `FOR UPDATE`, `FOR NO KEY UPDATE`. |
| `FOR KEY SHARE` | Solo `FOR UPDATE`. |

Supponi di voler leggere la disponibilità e poi modificarla senza cambiare la chiave del prodotto.

```sql
BEGIN;
SELECT disponibilita FROM prodotti WHERE id = 7 FOR NO KEY UPDATE;
-- Qui la stessa transazione decide che modifica effettuare.
ROLLBACK;  -- termina la prova e libera il blocco
```

Un altro aggiornamento della disponibilità deve aspettare. Un controllo della chiave esterna con `FOR KEY SHARE` può procedere. Quest'ultimo protegge dall'eliminazione e dalle modifiche alle chiavi rilevanti per i riferimenti. Con `FOR SHARE` si impediscono anche aggiornamenti ordinari, pur consentendo altre letture condivise.

Una `SELECT` semplice rimane possibile in tutti e quattro i casi. Con l'autocommit attivo, senza `BEGIN` perderesti la protezione al termine della lettura.

> **Risposta da colloquio**
>
> `FOR UPDATE` è il blocco di riga più restrittivo ed è incompatibile con tutti gli altri lock di riga. `FOR NO KEY UPDATE` consente ancora `FOR KEY SHARE`, che protegge da cancellazioni e modifiche alle chiavi usate dai riferimenti. `FOR SHARE` impedisce anche gli aggiornamenti ordinari. In tutti e quattro i casi le normali `SELECT` possono proseguire.

### Come funzionano `NOWAIT` e `SKIP LOCKED` e quando useresti quest'ultimo in una coda di lavoro?

Se il prodotto 7 è già bloccato da un'altra transazione con `FOR UPDATE`, hai tre possibilità.

- `FOR UPDATE` aspetta finché il lock diventa disponibile.
- `FOR UPDATE NOWAIT` restituisce subito l'errore `55P03` se non può bloccare la riga. È utile se l'utente deve ricevere subito una risposta.
- `FOR UPDATE SKIP LOCKED` salta le righe già bloccate e cerca altre righe disponibili. Le due opzioni riguardano i lock di riga. Un lock sulla tabella può ancora causare attesa.

**Esempio autonomo.** Due processi devono protocollare delle pratiche senza prendere lo stesso lavoro. Crea questa tabella una volta in un database di prova.

```sql
CREATE TABLE pratiche (
    id bigint PRIMARY KEY,
    stato text NOT NULL,
    presa_il timestamptz
);

INSERT INTO pratiche (id, stato)
VALUES (1, 'PRONTA'), (2, 'PRONTA');
```

Ogni processo esegue la stessa operazione di assegnazione.

```sql
BEGIN;
WITH candidata AS (
    SELECT id FROM pratiche
    WHERE stato = 'PRONTA'
    ORDER BY id
    LIMIT 1
    FOR UPDATE SKIP LOCKED
)
UPDATE pratiche p
SET stato = 'IN_LAVORAZIONE', presa_il = clock_timestamp()
FROM candidata c
WHERE p.id = c.id
RETURNING p.id;
COMMIT;
```

Se il primo processo ha preso la pratica 1 e non ha ancora confermato, il secondo passa alla 2. Dopo il commit lo stato impedisce di selezionare di nuovo la stessa pratica. Nessuna riga restituita può anche significare che tutti i lavori sono momentaneamente occupati.

Eseguirei la chiamata esterna dopo il commit. Per gestire un arresto del processo servono un criterio di recupero delle pratiche scadute e una chiave stabile per evitare di protocollare due volte la stessa pratica.

> **Risposta da colloquio**
>
> Con `NOWAIT` ricevo subito un errore se non posso bloccare una riga. Con `SKIP LOCKED` PostgreSQL salta le righe occupate e cerca le successive. Lo userei quando più processi prelevano lavori indipendenti dalla stessa coda. Selezionerei la pratica con `FOR UPDATE SKIP LOCKED` e la segnerei in lavorazione nella stessa transazione, così dopo il commit risulta già assegnata.

### Cos'è un deadlock, come lo riconosce PostgreSQL e come lo eviteresti?

Un **deadlock** è un'attesa circolare. Ciascuna transazione aspetta una risorsa che l'altra non può liberare finché non termina. Una semplice attesa, in cui B aspetta A ma A può proseguire, è un caso diverso.

Ecco come nasce il ciclo con due prodotti. Entrambe le connessioni hanno già eseguito `BEGIN`.

| Passo | Connessione A | Connessione B |
| --- | --- | --- |
| 1 | Blocca il prodotto 7 con `FOR UPDATE`. | |
| 2 | | Blocca il prodotto 8 con `FOR UPDATE`. |
| 3 | Chiede il prodotto 8 e resta in attesa di B. | |
| 4 | | Chiede il prodotto 7 e resta in attesa di A. |

PostgreSQL controlla le dipendenze tra le attese, rileva il ciclo e interrompe una delle transazioni con il codice `40P01`, lasciando proseguire l'altra. L'applicazione non può scegliere quale verrà interrotta.

Per prevenire questo caso, tutti i percorsi applicativi devono bloccare le righe nello stesso ordine.

```sql
BEGIN;
SELECT id FROM prodotti
WHERE id IN (7, 8)
ORDER BY id
FOR UPDATE;
-- Esegui qui le modifiche a entrambi i prodotti.
COMMIT;
```

Terrei brevi le transazioni. Dopo un deadlock, eseguirei il rollback e valuterei un nuovo tentativo dell'intera operazione con un limite ai tentativi.

> **Risposta da colloquio**
>
> Un deadlock è un’attesa circolare, per esempio quando due transazioni hanno bloccato ciascuna un prodotto e aspettano quello dell’altra. PostgreSQL esamina le dipendenze tra le attese, rileva il ciclo e interrompe una transazione con il codice `40P01`. Per ridurre il rischio, terrei brevi le transazioni e bloccherei i prodotti sempre in ordine crescente di ID.

### Perché una sequenza `SELECT` seguito da `UPDATE` può causare un lost update?

Un **lost update** è un aggiornamento perso. Due richieste leggono lo stesso valore, calcolano separatamente una modifica e poi scrivono un risultato assoluto. L'ultima scrittura può cancellare l'effetto della prima.

Supponi che il prodotto 7 abbia cinque pezzi e che due clienti ne comprino uno a testa. A e B usano `READ COMMITTED`.

| Passo | Richiesta A | Richiesta B | Scorta confermata |
| --- | --- | --- | --- |
| 1 | Legge 5. | Legge 5. | 5 |
| 2 | Calcola 5 − 1 = 4. | Calcola 5 − 1 = 4. | 5 |
| 3 | Scrive 4 e conferma. | | 4 |
| 4 | | Scrive 4 e conferma. | 4 |

La scorta corretta sarebbe **3**. Il problema è l'istruzione che entrambe inviano al database dopo aver fatto il calcolo in Java.

```sql
UPDATE prodotti SET disponibilita = 4 WHERE id = 7;
```

PostgreSQL coordina le due scritture, ma non può sapere che quel 4 deriva da un calcolo ormai superato. Anche racchiudere lettura e scrittura in `@Transactional` con il livello predefinito lascia possibile il problema. Puoi calcolare il decremento direttamente in SQL, verificare una versione oppure bloccare la riga prima di leggerla.

> **Risposta da colloquio**
>
> Con `READ COMMITTED`, due richieste possono leggere entrambe cinque pezzi con una `SELECT`, sottrarne uno in Java e scrivere entrambe quattro con un `UPDATE`. La seconda scrittura usa un dato superato e si perde un decremento. Per evitarlo, calcolerei la sottrazione direttamente nell’`UPDATE` oppure controllerei che la versione letta sia ancora quella corrente.

### Come implementeresti l'optimistic locking con una colonna `version`?

Con l'**optimistic locking** leggi senza riservare la riga. Al salvataggio chiedi al database di modificare i dati solo se nessun altro li ha già cambiati. È una buona scelta quando i conflitti sono occasionali e non vuoi mantenere un lock durante l'attesa dell'utente.

La colonna `version` deve essere obbligatoria e inizializzata, per esempio con `version bigint NOT NULL DEFAULT 0`.

```sql
SELECT prezzo, version FROM prodotti WHERE id = 7;
-- Due utenti leggono prezzo 10 e versione 0.

UPDATE prodotti
SET prezzo = 12.00,
    version = version + 1
WHERE id = 7 AND version = 0
RETURNING prezzo, version;
```

Il primo aggiornamento riuscito restituisce prezzo 12 e versione 1. Se il secondo utente prova a salvare prezzo 14 con la versione 0, l'istruzione non restituisce righe. Il dato potrebbe anche essere stato eliminato. Il confronto e la modifica avvengono insieme, senza un intervallo in cui un'altra scrittura possa inserirsi.

In Java controllerei quante righe sono state aggiornate. Per una modifica manuale mostrerei i dati attuali e chiederei di risolvere il conflitto. Tutti i percorsi di scrittura, incluse le query SQL dirette, devono mantenere coerente la versione.

> **Risposta da colloquio**
>
> Leggerei la riga insieme alla colonna `version`. Nell’`UPDATE` filtrerei per identificativo e versione letta, incrementando la versione nella stessa istruzione. Se nessuna riga viene aggiornata, il dato potrebbe essere cambiato o essere stato eliminato. Rileggerei lo stato attuale per decidere se riprovare o segnalare il conflitto all’utente.

### Come decrementeresti la disponibilità di un prodotto evitando quantità negative sotto concorrenza?

Per prenotare due pezzi userei un unico `UPDATE` condizionale. La condizione verifica la quantità disponibile e il calcolo usa il valore della riga che PostgreSQL sta effettivamente aggiornando.

```sql
UPDATE prodotti
SET disponibilita = disponibilita - 2,
    version = version + 1
WHERE id = 7 AND disponibilita >= 2
RETURNING disponibilita, version;
```

Con cinque pezzi, due richieste concorrenti da due pezzi ciascuna possono entrambe riuscire. La prima lascia 3. In `READ COMMITTED`, se la seconda trova la riga occupata, aspetta. Quando la prima conferma, PostgreSQL ricontrolla `disponibilita >= 2` sul valore 3 e sottrae 2. Rimane 1. Una terza richiesta da due pezzi non trova alcuna riga idonea.

**Cosa deve fare il servizio?** Accettare soltanto quantità positive e usare lo stesso parametro nel controllo e nella sottrazione. Controllare che sia stata aggiornata una riga, perché zero può indicare scorte insufficienti o un prodotto assente. Un vincolo `NOT NULL CHECK (disponibilita >= 0)` offre ulteriore protezione.

Se l'ordine include più prodotti, eseguirei le prenotazioni in ordine di ID nella stessa transazione. Se una fallisce, annullerei anche le precedenti.

> **Risposta da colloquio**
>
> Verificherei che la quantità richiesta sia positiva, poi userei un unico `UPDATE` che la sottrae solo se la disponibilità è sufficiente. In `READ COMMITTED`, se un’altra transazione modifica la stessa riga e conferma, PostgreSQL ricontrolla la condizione sul valore aggiornato. Considererei riuscita la prenotazione solo se è stata modificata una riga e aggiungerei un vincolo `CHECK` contro le scorte negative.

### Come diagnosticheresti una richiesta bloccata usando `pg_locks` e `pg_stat_activity`?

Partirei dalle connessioni che stanno aspettando un lock. `pg_stat_activity` mostra lo stato e la query di ogni processo. `pg_locks` mostra i blocchi concessi o richiesti. La funzione `pg_blocking_pids` restituisce gli identificativi dei processi che impediscono a una richiesta di avanzare.

```sql
SELECT a.pid AS in_attesa,
       pg_blocking_pids(a.pid) AS bloccanti,
       l.locktype, l.mode, l.waitstart, a.query
FROM pg_stat_activity a
JOIN pg_locks l ON l.pid = a.pid
WHERE a.datname = current_database()
  AND a.wait_event_type = 'Lock'
  AND NOT l.granted;
```

`granted = false` significa che il lock è stato richiesto e ancora non concesso. Per una riga contesa è normale vedere un'attesa di tipo `transactionid`. Il processo deve sapere come finirà la transazione che la sta modificando.

Se il processo 580 attende il 420, indago sul secondo usando il suo identificativo effettivo al posto di 420.

```sql
SELECT pid, application_name, state, xact_start, query,
       pg_blocking_pids(pid) AS bloccanti
FROM pg_stat_activity
WHERE pid = 420;
```

Se anche il 420 è in attesa, seguo la catena. Se è `idle in transaction`, l'applicazione potrebbe aver lasciato una transazione aperta. In questo stato `query` mostra l'ultima istruzione, che potrebbe essere diversa da quella che ha acquisito il lock. Verificherei i log applicativi e il percorso di commit o rollback prima di intervenire.

> **Risposta da colloquio**
>
> In `pg_stat_activity` cercherei la richiesta in attesa di un lock. Tramite l’identificativo del processo la collegherei a `pg_locks` per vedere quale blocco aspetta, cercando `granted = false`. Con `pg_blocking_pids` risalirei alle sessioni che la bloccano. Controllerei da quanto sono aperte le loro transazioni e se una è rimasta inattiva senza commit o rollback.

**Per approfondire** · [Lock e deadlock](https://www.postgresql.org/docs/17/explicit-locking.html) · [SELECT e clausole di blocco](https://www.postgresql.org/docs/17/sql-select.html) · [Scritture concorrenti](https://www.postgresql.org/docs/17/transaction-iso.html) · [pg_locks](https://www.postgresql.org/docs/17/view-pg-locks.html) · [pg_blocking_pids](https://www.postgresql.org/docs/17/functions-info.html) · [Codici di errore](https://www.postgresql.org/docs/17/errcodes-appendix.html)

<details>
<summary><strong>Ripasso · </strong>Quando conviene saltare una riga bloccata?</summary>

Quando altre attività indipendenti sono lavorabili, come in una coda. SKIP LOCKED darebbe un risultato incompleto in un report.

</details>

[↑ Indice](#indice) · [Laboratorio SQL](#laboratorio)

---

<a id="cap-12"></a>

## 12. IDEMPOTENZA, EVENTI DUPLICATI E SCRITTURE FUORI ORDINE

> Gli esempi si riferiscono a un database di prova condiviso. La tabella `inbox` deve essere vuota all'inizio. Leggi l'intera procedura prima di confermare l'inserimento, perché deve far parte della stessa transazione della modifica delle scorte.

### Come progetteresti una chiave di idempotenza e un vincolo `UNIQUE` per impedire elaborazioni duplicate?

Un'operazione è **idempotente** se eseguirla più volte con la stessa richiesta produce lo stesso effetto che eseguirla una sola volta. Se il magazzino riceve due volte il messaggio «riserva due tazze per l'ordine 42», la disponibilità deve passare da 5 a 3 e restare a 3.

Il mittente assegna a ogni operazione un identificatore stabile, per esempio un UUID, e lo riutilizza a ogni nuovo tentativo (*retry*). L'identificatore dell'ordine da solo sarebbe troppo generico. Lo stesso ordine potrebbe richiedere prima una prenotazione e poi un annullamento.

Una tabella **Inbox** registra i messaggi elaborati in ingresso. Creala una volta per gli esempi di questo capitolo.

```sql
CREATE TABLE inbox (
    destinatario text NOT NULL,
    evento_id uuid NOT NULL,
    contenuto jsonb NOT NULL,
    registrato_il timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT uq_inbox_evento UNIQUE (destinatario, evento_id)
);
```

Il destinatario è il **servizio logico**, per esempio `magazzino`. Tutte le sue istanze condividono la stessa chiave, mentre `fatturazione` può elaborare lo stesso evento indipendentemente. Il vincolo impedisce due registrazioni uguali anche se arrivano simultaneamente. Per proteggere le scorte, registrazione e modifica devono anche condividere la transazione.

Conserverei le chiavi almeno per tutto il periodo in cui un evento può essere riconsegnato. Eliminare una chiave rende di nuovo elaborabile il messaggio.

> **Risposta da colloquio**
>
> Assegnerei a ogni operazione un identificatore che rimane uguale a ogni tentativo. Nella tabella dei messaggi ricevuti imporrei un vincolo `UNIQUE` sulla coppia servizio destinatario e identificatore dell’evento, con entrambi i campi obbligatori. Solo chi riesce a inserire la coppia applica la modifica nella stessa transazione, anche se due istanze ricevono il messaggio contemporaneamente.

### Come distingueresti un conflitto di unicità atteso da un errore applicativo inatteso?

Un duplicato atteso è una seconda consegna della stessa operazione. Se invece un prodotto nuovo usa per sbaglio il codice commerciale di un altro, ignorare l'errore nasconderebbe un difetto. Per questo specifico **quale vincolo** può essere gestito senza eccezione.

```sql
-- Prova isolata per leggere la risposta senza registrare l’evento.
BEGIN;
INSERT INTO inbox (destinatario, evento_id, contenuto)
VALUES ('magazzino', '12345678-1234-4234-8234-123456789abc',
        '{"prodotto_id":7,"quantita":2}')
ON CONFLICT ON CONSTRAINT uq_inbox_evento DO NOTHING
RETURNING evento_id;
ROLLBACK;
```

- **Una riga restituita.** Il servizio ha registrato l'evento e può applicarlo.
- **Nessuna riga.** Quella chiave è già stata usata. In `READ COMMITTED` leggo con una nuova query il contenuto registrato. Se coincide, posso confermare il duplicato. Se lo stesso ID indica ora tre pezzi, segnalo un'incoerenza e sospendo l'elaborazione di quel messaggio.

In Java, se ricevo un'eccezione, il codice SQLSTATE `23505` identifica una violazione di unicità. Controllo anche il nome del vincolo riportato dal driver. Dopo un errore SQL che ha invalidato la transazione devo annullarla, oppure tornare a un punto di salvataggio predisposto prima dell'errore. Con il conflitto mirato dell'esempio il duplicato previsto non provoca tale errore.

> **Risposta da colloquio**
>
> Gestirei con `ON CONFLICT` soltanto il vincolo previsto per i duplicati. Se la chiave esiste già, confronterei il contenuto ricevuto con quello registrato. A parità di contenuto è una riconsegna, altrimenti segnalerei un’anomalia. Se ricevo un’eccezione, il codice `23505` indica una violazione di unicità e il nome del vincolo mi dice quale regola è stata violata.

### Come applicheresti un evento solo se la sua versione è più recente di quella memorizzata?

Immagina che il servizio ordini invii a un secondo servizio una copia aggiornata dello stato di ciascun ordine. Chi produce i cambiamenti assegna **una versione crescente per ordine**. Il destinatario mantiene soltanto lo stato più recente in una propria tabella. Supponiamo che l'evento 9 contenga tutto ciò che serve a ricostruire questa copia.

```sql
CREATE TABLE stato_ordini (
    ordine_id bigint PRIMARY KEY,
    stato text NOT NULL,
    versione bigint NOT NULL
);

INSERT INTO stato_ordini AS attuale (ordine_id, stato, versione)
VALUES (42, 'SPEDITO', 9)
ON CONFLICT (ordine_id) DO UPDATE
SET stato = EXCLUDED.stato,
    versione = EXCLUDED.versione
WHERE EXCLUDED.versione > attuale.versione
RETURNING ordine_id, stato, versione;
```

`EXCLUDED` rappresenta la riga in arrivo. `attuale` indica quella già salvata. Se la riga manca, viene inserita. Se esiste alla versione 7, avanza a 9. Se poi arriva la 8, il confronto fallisce e `RETURNING` non produce righe. Anche una seconda consegna della 9 lascia invariato il risultato.

Il confronto e la scrittura avvengono in un'unica istruzione. Separarli permetterebbe a due richieste concorrenti di leggere entrambe la versione 7 e decidere entrambe di sovrascriverla. Una stessa versione con contenuti diversi va segnalata come anomalia del produttore.

> **Risposta da colloquio**
>
> Se l’evento contiene lo stato completo, userei `INSERT ... ON CONFLICT DO UPDATE` con una condizione `WHERE` che confronta la versione in arrivo con quella salvata. Se la riga manca la inserisco, altrimenti la aggiorno solo se la versione è maggiore. Confronto e scrittura avvengono insieme, quindi un evento tardivo non può sovrascrivere uno stato più recente.

### Quali differenze ci sono tra usare un timestamp e un numero di sequenza per gestire eventi fuori ordine?

Un **timestamp** indica quando è stato osservato un fatto. Una **versione** stabilisce quale modifica viene prima o dopo nella storia di una specifica entità.

| Evento dell'ordine 42 | Orario riportato | Versione |
| --- | --- | --- |
| Pagamento registrato | 10:00:02 | 8 |
| Spedizione confermata | 10:00:01 | 9 |

Se l'orologio del secondo server è indietro, ordinare per orario inverte la storia. Anche con orologi sincronizzati due eventi possono avere lo stesso orario. In PostgreSQL `now()` restituisce l'istante di inizio della transazione, quindi rimane invariato anche durante operazioni successive della stessa transazione.

Per generare la versione faccio avanzare un contatore sulla riga dell'ordine nella stessa transazione della modifica, con una versione iniziale definita.

```sql
BEGIN;
UPDATE ordini
SET stato = 'SPEDITO', version = version + 1
WHERE id = 42 AND stato = 'PAGATO'
RETURNING id, version;
ROLLBACK;  -- soltanto per lasciare intatti i dati della prova Outbox
```

Sul campione l'ordine passa dalla versione 2 alla 3 prima dell'annullamento. I numeri 8 e 9 in tabella illustrano uno scenario successivo. Nel servizio uso il valore restituito nell'evento. Due scritture sulla stessa riga devono coordinarsi. Una sequenza globale `nextval()` assegna invece numeri che possono presentare salti e non attestano l'ordine di commit. Conservo anche l'orario per ricostruire i tempi e misurare i ritardi.

> **Risposta da colloquio**
>
> Il timestamp indica quando è stato registrato un evento, ma due server possono avere orologi disallineati e due eventi possono avere lo stesso orario. Per ricostruire la successione delle modifiche incrementerei una versione per ciascun ordine nella stessa transazione che lo modifica. Una sequenza globale può avere salti e non garantisce l’ordine dei commit.

### Come gestiresti snapshot completi rispetto ad aggiornamenti incrementali ricevuti in ordine errato?

La domanda decisiva è **«Posso ricostruire il risultato corretto usando solo l'ultimo messaggio?»**. Partiamo da un magazzino con 10 pezzi alla versione 1. Riceviamo la versione 3 prima della 2.

| Tipo di messaggio | Versione 2 | Versione 3 | Come procedo |
| --- | --- | --- | --- |
| Copia completa (*snapshot*) | Restano 8 pezzi | Restano 5 pezzi | Salvo 5 alla versione 3 e ignoro la 2 tardiva. |
| Variazione (*delta*) | Togli 2 | Togli 3 | Conservo la 3 in attesa, poi applico 10 − 2 − 3 = 5. |

Applicare subito «togli 3» e scartare poi la 2 perché vecchia lascerebbe 7 pezzi. Il controllo `versione > ultima_versione` farebbe quindi perdere una modifica.

Se il produttore garantisce numeri consecutivi per questa entità, per i delta verifico `versione = ultima_versione + 1`. Registro le versioni future in una tabella persistente con chiave univoca per entità e versione. Al recupero della versione mancante elaboro in ordine quelle disponibili. Se il buco persiste, richiedo una nuova copia completa o il reinvio degli eventi. Uno snapshot basta solo se non devo anche eseguire un'azione per ogni passaggio intermedio.

> **Risposta da colloquio**
>
> Se devo ricostruire soltanto lo stato corrente, posso applicare lo snapshot completo più recente e ignorare quelli precedenti. Con aggiornamenti incrementali rischierei di perdere una modifica. Se le versioni sono consecutive e ricevo la terza prima della seconda, salvo la terza in attesa, recupero la seconda e applico entrambe in ordine, una sola volta.

### Come renderesti atomiche la registrazione di un evento in una tabella Inbox e la modifica dei dati di business?

**Atomiche** significa che il database conferma entrambe le operazioni insieme oppure annulla entrambe. Il rischio è salvare il messaggio nell'Inbox e poi fallire prima di aggiornare le scorte. Al tentativo successivo l'evento sembrerebbe già gestito.

Kafka conserva i messaggi in sequenze ordinate dette *partizioni*. Ogni messaggio ha una posizione (*offset*) nella propria partizione. Un gruppo di lettori registra da quale posizione riprendere in caso di riavvio.

Nel servizio che riceve i messaggi, detto *consumer*, eseguirei questi passaggi sulla stessa connessione PostgreSQL.

1. Apro la transazione con `BEGIN` ed eseguo l'`INSERT` con `ON CONFLICT` dell'esempio precedente, copiando soltanto da `INSERT` a `RETURNING evento_id;`. Qui decido se confermare o annullare in base al risultato. Se è un duplicato verificato, concludo senza toccare il prodotto.
2. Solo per una nuova registrazione provo a riservare due pezzi.

```sql
UPDATE prodotti
SET disponibilita = disponibilita - 2, version = version + 1
WHERE id = 7 AND disponibilita >= 2
RETURNING disponibilita;
```

3. Se ottengo una riga, eseguo `COMMIT`. Partendo da 5 pezzi ottengo 3. Se la query non modifica righe, PostgreSQL non solleva automaticamente un errore. Nell'esempio eseguo `ROLLBACK` e verifico se il prodotto manca o la scorta è insufficiente. Un rifiuto definitivo richiede un esito esplicito, evitando tentativi infiniti.
4. Dopo il commit confermo a Kafka da dove riprendere. Se il processo si arresta prima della conferma, il messaggio può tornare. La registrazione già presente impedisce un secondo decremento.

Una chiamata a un servizio esterno rimane fuori dalla transazione locale.

> **Risposta da colloquio**
>
> Aprirei una transazione PostgreSQL e inserirei l’identificativo dell’evento nell’Inbox con un vincolo di unicità. Aggiornerei le scorte solo se l’inserimento è riuscito. In caso di errore annullerei entrambe le operazioni. Confermerei l’offset a Kafka dopo il commit del database, così un’eventuale riconsegna troverebbe l’evento già registrato e non ridurrebbe di nuovo le scorte.

### Come implementeresti il pattern Transactional Outbox utilizzando PostgreSQL e un publisher Kafka?

Un ordine diventa `SPEDITO` e il servizio deve avvisare Kafka. Se l'applicazione si arresta dopo il commit dell'ordine e prima dell'invio, gli altri servizi non lo sapranno. Invertendo le operazioni si rischia di annunciare una spedizione che il database finirà per annullare.

La **Outbox** è la tabella dei messaggi da inviare. Nella stessa transazione salvo il cambiamento e l'evento. L'esempio riparte dall'ordine 42 in stato `PAGATO`.

```sql
CREATE TABLE outbox (
    evento_id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    ordine_id bigint NOT NULL,
    versione bigint NOT NULL,
    contenuto jsonb NOT NULL,
    pubblicato_il timestamptz
);

WITH modificato AS (
    UPDATE ordini
    SET stato = 'SPEDITO', version = version + 1
    WHERE id = 42 AND stato = 'PAGATO'
    RETURNING id, version, stato
)
INSERT INTO outbox (ordine_id, versione, contenuto)
SELECT id, version, jsonb_build_object('stato', stato)
FROM modificato
RETURNING evento_id;
```

La seconda istruzione è atomica. Se l'ordine non cambia, manca la riga da inserire. Se l'inserimento fallisce, viene annullata anche la spedizione.

Un processo dedicato, il *publisher*, cerca le righe con `pubblicato_il IS NULL`. Invia identificatore, versione e contenuto usando `ordine_id` come chiave Kafka e registra la data soltanto dopo la conferma del server Kafka (*broker*). Se uso più processi, assegno a uno solo per volta gli eventi di ciascun ordine e li invio in sequenza di versione.

Un arresto dopo l'invio e prima della marcatura può causare duplicati. Riutilizzo lo stesso `evento_id` e proteggo il destinatario con l'Inbox. L'idempotenza del produttore Kafka da sola non rende atomiche le due scritture.

> **Risposta da colloquio**
>
> In una sola transazione PostgreSQL aggiornerei l’ordine e inserirei nella tabella Outbox il messaggio da inviare. Un processo separato lo pubblicherebbe su Kafka e lo segnerebbe come inviato solo dopo la conferma. Se si arrestasse fra questi due passaggi, potrebbe inviarlo due volte. Per questo manterrei lo stesso identificativo e gestirei i duplicati nel consumer.

### Come testeresti retry, messaggi duplicati, race condition e crash tra commit PostgreSQL e commit degli offset Kafka?

Userei PostgreSQL e Kafka reali in ambienti di prova isolati, per esempio avviati con Testcontainers, una libreria che gestisce servizi temporanei nei test. A ogni prova riparto con **5 pezzi**, Inbox vuota e un evento che ne riserva 2.

| Prova | Come la riproduco | Che cosa verifico |
| --- | --- | --- |
| Doppia consegna | Invio due volte lo stesso identificatore | 3 pezzi, una sola registrazione |
| Concorrenza (*race condition*) | Due connessioni tentano l'inserimento della stessa chiave, la prima resta aperta | Dopo il primo commit la seconda riconosce il duplicato |
| Errore prima del commit | Interrompo la transazione dopo l'inserimento in Inbox | 5 pezzi e Inbox vuota, poi 3 pezzi al nuovo tentativo |
| Arresto dopo il commit | Fermo il consumer prima di confermare l'offset e lo riavvio nello stesso gruppo | Riconsegna osservata, scorta ancora a 3, offset infine avanzato |

Per rendere ripetibile la prova disabilito la conferma automatica degli offset e fermo l'esecuzione nei punti scelti con segnali di sincronizzazione tra i thread. Verifico gli effetti da una connessione indipendente. Per ogni partizione Kafka confermo la posizione successiva all'ultimo messaggio completato senza saltare eventuali messaggi precedenti ancora in lavorazione.

> **Risposta da colloquio**
>
> Userei PostgreSQL e Kafka reali in un ambiente di test. Invierei lo stesso evento due volte, anche in parallelo, e simulerei sia un errore prima del commit PostgreSQL sia un arresto subito dopo, prima della conferma dell’offset Kafka. Al riavvio verificherei la riconsegna, una sola registrazione nell’Inbox, un unico decremento delle scorte e l’avanzamento dell’offset.

**Per approfondire** · [INSERT e conflitti](https://www.postgresql.org/docs/17/sql-insert.html) · [Isolamento](https://www.postgresql.org/docs/17/transaction-iso.html) · [Codici SQLSTATE](https://www.postgresql.org/docs/17/errcodes-appendix.html) · [Kafka e garanzie di consegna](https://kafka.apache.org/40/design/design/) · [Consumer idempotente](https://microservices.io/patterns/communication-style/idempotent-consumer.html) · [Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html)

<details>
<summary><strong>Ripasso · </strong>Cosa accade se il servizio si arresta dopo il commit delle scorte e prima della conferma a Kafka?</summary>

L'evento può tornare. La chiave già confermata in Inbox insieme alla modifica evita il secondo decremento.

</details>

[↑ Indice](#indice) · [Laboratorio SQL](#laboratorio)

---

<a id="cap-13"></a>

## 13. VACUUM, AUTOVACUUM, STATISTICHE E MANUTENZIONE

> L'autovacuum lavora sulle tabelle ordinarie. Per osservarlo usa la [variante condivisa del laboratorio](#condiviso). Sulle tabelle temporanee devi eseguire manualmente `ANALYZE` o `VACUUM` se necessari.

### Qual è la differenza tra `VACUUM`, `VACUUM FULL` e `ANALYZE`?

Immagina che un'importazione cambi il prezzo di 100.000 prodotti. Poiché PostgreSQL conserva più versioni della stessa riga, alcune transazioni possono ancora avere bisogno dei prezzi precedenti. Quando quelle versioni non sono più visibili a nessuno, il loro spazio diventa recuperabile.

| Comando | Che cosa fa | Quando mi serve |
| --- | --- | --- |
| `VACUUM` | Recupera spazio riutilizzabile nella tabella e negli indici. Di solito le normali letture e scritture proseguono. | Manutenzione ordinaria dopo modifiche e cancellazioni. |
| `VACUUM FULL` | Riscrive la tabella in forma compatta e ricostruisce gli indici. Richiede spazio temporaneo e blocca anche le letture. | Ho eliminato gran parte dei dati in modo definitivo e devo restituire spazio al sistema operativo. |
| `ANALYZE` | Raccoglie statistiche, di solito da un campione di righe, per stimare quante corrispondono ai filtri di una query. | La distribuzione dei dati è cambiata e il pianificatore sta facendo stime errate. |

```sql
-- Da eseguire fuori da un blocco BEGIN ... COMMIT.
VACUUM (ANALYZE) prodotti;
```

Il comando combina pulizia ordinaria e aggiornamento delle statistiche. Se dopo il `VACUUM` il file occupa ancora 2 GB, lo spazio interno può già essere disponibile per nuovi prodotti. Prima di pianificare una riscrittura valuterei quanta parte verrà riutilizzata.

> **Risposta da colloquio**
>
> `VACUUM` rende riutilizzabile lo spazio delle vecchie versioni delle righe quando nessuna transazione ne ha più bisogno. `VACUUM FULL` riscrive la tabella per restituire spazio al sistema operativo, ma richiede spazio aggiuntivo e blocca anche le letture. `ANALYZE` aggiorna le statistiche che PostgreSQL usa per stimare quante righe soddisfano i filtri e scegliere il piano di esecuzione.

### Cos'è autovacuum e quali problemi può causare una sua configurazione inadeguata?

**Autovacuum** è il sistema con cui PostgreSQL controlla periodicamente quali tabelle richiedono manutenzione. Avvia processi che eseguono `VACUUM` ordinario e `ANALYZE` in base a soglie distinte. Svolge anche il *freeze*. Marca come sicuramente visibili le versioni sufficientemente vecchie e confermate, evitando ambiguità quando i numeri delle transazioni vengono riutilizzati.

In PostgreSQL 17 una delle soglie per il `VACUUM` dipende dalle vecchie versioni prodotte da modifiche e cancellazioni. Con i valori predefiniti e una tabella stimata in un milione di righe, il calcolo è `50 + 0,20 × 1.000.000 = 200.050`. Superata la soglia la tabella diventa candidata alla pulizia. Esistono criteri separati per gli inserimenti e per prevenire il riutilizzo ambiguo degli identificatori.

```sql
SELECT relname, n_live_tup, n_dead_tup,
       last_autovacuum, last_autoanalyze
FROM pg_stat_user_tables
WHERE relid = 'prodotti'::regclass;
```

Osservo nel tempo le stime delle righe vive e obsolete e le date degli ultimi interventi automatici. Se la pulizia è tardiva, aumentano lo spazio occupato e le pagine da leggere. Se è troppo aggressiva, può competere con l'applicazione per il disco. Prima di cambiare le soglie controllo anche se una vecchia transazione conserva una vista dei dati che impedisce la pulizia.

> **Risposta da colloquio**
>
> Autovacuum è il sistema con cui PostgreSQL avvia automaticamente `VACUUM` e `ANALYZE` sulle tabelle che richiedono manutenzione. Se interviene troppo tardi, si accumulano versioni obsolete e le statistiche possono diventare poco attendibili. Se lavora troppo intensamente, può rallentare le query che usano lo stesso disco. Controllerei le soglie e la frequenza degli interventi per ciascuna tabella.

### Cos'è il table bloat e come valuteresti se una tabella o un indice necessita di manutenzione?

Si parla di **table bloat** quando una tabella occupa molto più spazio di quello utile alle righe vive e al normale riutilizzo. Per esempio, un milione di righe distribuite in moltissime pagine quasi vuote può richiedere più letture di un milione di righe ben distribuite. Anche un indice può avere pagine poco popolate.

```sql
SELECT pg_size_pretty(pg_table_size('prodotti')) AS tabella,
       pg_size_pretty(pg_indexes_size('prodotti')) AS indici,
       pg_size_pretty(pg_total_relation_size('prodotti')) AS totale;
```

`pg_size_pretty` esprime i byte in unità leggibili. Confronto queste misure in più momenti con il numero di righe vive, la dimensione dei campi e il costo delle query. Un aumento dovuto a documenti JSON più ricchi è crescita dei dati. Anche `n_dead_tup` è solo un indizio. Dopo la pulizia può scendere quasi a zero mentre il file rimane grande.

Per approfondire, se disponibile, uso l'estensione `pgstattuple`. La funzione `pgstattuple_approx` stima lo spazio libero nella tabella e `pgstatindex` aiuta a valutare la densità delle pagine foglia di un B-tree. Questi controlli possono generare letture costose. Se è gonfio un singolo indice valuto una sua ricostruzione mirata. Se la tabella riutilizzerà presto lo spazio, posso evitare un intervento invasivo.

> **Risposta da colloquio**
>
> Il bloat è lo spazio in eccesso che una tabella o un indice continua a occupare dopo molte modifiche. Confronterei la crescita in byte con il numero e le dimensioni delle righe vive. Prima di intervenire verificherei quanto spazio è riutilizzabile e se le query leggono più pagine del necessario.

### Cos'è un HOT update e quali condizioni ne permettono l'utilizzo?

**HOT** significa *Heap-Only Tuple*. L'heap è lo spazio dove PostgreSQL conserva le righe. Di norma un aggiornamento crea una nuova versione della riga e può richiedere nuovi riferimenti negli indici. Con HOT PostgreSQL collega la vecchia e la nuova versione nella stessa pagina. Un indice può così continuare a puntare all'inizio della catena, che PostgreSQL segue per trovare la versione visibile.

```sql
UPDATE prodotti
SET disponibilita = disponibilita - 1
WHERE id = 7 AND disponibilita > 0;
```

Con indici soltanto su `id` e `sku`, questa modifica **può** essere HOT se nella stessa pagina c'è spazio per la nuova versione. Un B-tree che include `disponibilita` impedisce l'ottimizzazione, anche se il campo compare solo in `INCLUDE`. Contano pure le colonne usate nelle espressioni o nei filtri degli indici. In PostgreSQL 17 fanno eccezione gli indici riassuntivi come BRIN, che possono comunque richiedere aggiornamenti dei riepiloghi.

```sql
SELECT n_tup_upd AS aggiornamenti, n_tup_hot_upd AS aggiornamenti_hot
FROM pg_stat_user_tables
WHERE relid = 'prodotti'::regclass;
```

Confronto gli incrementi dei contatori nello stesso intervallo. Un `fillfactor` della tabella inferiore a 100 lascia spazio per futuri aggiornamenti durante il riempimento delle pagine, al costo di una tabella potenzialmente più grande.

> **Risposta da colloquio**
>
> Con un aggiornamento HOT PostgreSQL collega due versioni della stessa riga nella stessa pagina senza creare nuove voci negli indici ordinari. Serve spazio sufficiente nella pagina e devono rimanere invariate le colonne usate da questi indici. Fanno eccezione gli indici riassuntivi come BRIN, che possono comunque richiedere l’aggiornamento dei riepiloghi.

**Per approfondire** · [Manutenzione ordinaria](https://www.postgresql.org/docs/17/routine-vacuuming.html) · [Parametri di autovacuum](https://www.postgresql.org/docs/17/runtime-config-autovacuum.html) · [Statistiche delle tabelle](https://www.postgresql.org/docs/17/monitoring-stats.html) · [pgstattuple](https://www.postgresql.org/docs/17/pgstattuple.html) · [Aggiornamenti HOT](https://www.postgresql.org/docs/17/storage-hot.html)

<details>
<summary><strong>Ripasso · </strong>Il file resta grande dopo VACUUM. È una prova di fallimento?</summary>

No. Lo spazio può essere riutilizzabile all'interno del file anche se il sistema operativo vede la stessa dimensione.

</details>

[↑ Indice](#indice) · [Laboratorio SQL](#laboratorio)

---

<a id="cap-14"></a>

## 14. WAL, DURABILITÀ, BACKUP E REPLICA

### Qual è la relazione tra WAL, checkpoint e recupero dopo un crash?

Il **WAL** (*Write-Ahead Log*) è un registro sequenziale che contiene le informazioni necessarie per ricostruire le modifiche. Supponiamo di confermare il pagamento dell'ordine 42 e che subito dopo si interrompa l'alimentazione del server. Perché il pagamento può essere recuperato anche se la pagina della tabella su disco mostra ancora `CREATO`?

1. PostgreSQL modifica una copia della pagina in memoria e produce i record WAL. Prima di scrivere la pagina modificata sul disco, deve rendere persistenti i record WAL che descrivono quella modifica.
2. Con le normali impostazioni di durabilità, il `COMMIT` attende la persistenza locale del WAL fino al record di commit. La pagina della tabella può essere scritta più tardi.
3. Il **checkpoint** coordina la scrittura delle pagine necessarie a stabilire un punto di ripartenza sicuro. Riduce la quantità di registro da rileggere.
4. Al riavvio PostgreSQL ricava dall'ultimo checkpoint completato la posizione da cui riprodurre le modifiche necessarie, operazione detta *redo*. L'ordine confermato torna visibile come `PAGATO`. Le modifiche di transazioni rimaste senza commit non sono visibili.

Questo meccanismo presuppone che i file necessari siano leggibili. Per recuperare anche dopo la perdita del disco servono copie indipendenti.

> **Risposta da colloquio**
>
> Il WAL è il registro in cui PostgreSQL rende persistenti le modifiche prima di scrivere su disco le pagine dei dati corrispondenti. Il checkpoint stabilisce un punto sicuro da cui ripartire. Dopo un arresto improvviso, PostgreSQL usa l’ultimo checkpoint completato per individuare da dove rileggere il WAL e ricostruire le modifiche necessarie.

### Quali differenze ci sono tra backup logico con `pg_dump` e backup fisico con `pg_basebackup`?

Il **backup logico** descrive gli oggetti e i dati con cui ricreare un database. Il **backup fisico** conserva i file del cluster, cioè dell'insieme dei database gestiti dalla stessa istanza.

| Obiettivo | Strumento e motivo |
| --- | --- |
| Trasferire un database o ripristinare una tabella | `pg_dump` permette di selezionare gli oggetti. Per ruoli e altri oggetti globali serve anche `pg_dumpall --globals-only`. |
| Ripristinare un intero cluster o inizializzare una replica fisica | `pg_basebackup` produce una copia fisica che richiede un ambiente compatibile, normalmente la stessa versione principale di PostgreSQL. |

Esempio da terminale. Si assume che esista il database `ecommerce` e che l'utente abbia i permessi necessari.

```bash
pg_dump -Fc -d ecommerce -f ecommerce.dump
createdb ecommerce_prova
pg_restore --exit-on-error -d ecommerce_prova ecommerce.dump
```

`-Fc` seleziona un archivio leggibile da `pg_restore`. Verifico il ripristino su una destinazione vuota con controlli sui dati e una prova applicativa.

Per tornare alle 14:29, appena prima di una cancellazione delle 14:30, userei un backup fisico completato prima delle 14:29 e una sequenza continua di WAL archiviati fino all'istante desiderato. Questa procedura si chiama **PITR** (*Point-in-Time Recovery*). Una replica può ricevere anche la cancellazione errata.

> **Risposta da colloquio**
>
> Con `pg_dump` esporto la struttura e i dati di un database e posso selezionare singole tabelle. Con `pg_basebackup` copio i file dell’intero cluster PostgreSQL. Sceglierei il backup fisico per inizializzare una replica o, insieme ai registri WAL archiviati, per ripristinare il cluster a un istante preciso, per esempio subito prima di una cancellazione accidentale.

### Qual è la differenza tra replica fisica e replica logica?

Una **replica** è un secondo sistema che riceve le modifiche dal sistema di origine. La differenza fra le due modalità riguarda che cosa viene riprodotto.

**Replica fisica.** Un server secondario, detto *standby*, parte da una copia fisica dell'intero cluster. Riceve il WAL del primario e lo applica ai propri file. Se abilitato alle letture, può servire query. Se il primario si guasta, un sistema di gestione può promuoverlo a nuovo primario. Userei questa soluzione per mantenere una copia pronta a subentrare.

**Replica logica.** Il server sorgente pubblica le modifiche di tabelle selezionate in una *publication*. Il destinatario crea una *subscription*, cioè una sottoscrizione. Dopo la copia iniziale riceve operazioni sulle righe, come l'inserimento dell'ordine 42. È utile per alimentare un database di reportistica o trasferire dati tra versioni principali compatibili.

Per aggiornare o cancellare una riga, il destinatario deve poterla identificare. Normalmente si usa la chiave primaria. In PostgreSQL 17 la replica logica integrata richiede di gestire separatamente le modifiche allo schema e lo stato delle sequenze. Copiare l'ID 42 nella tabella di arrivo non fa avanzare automaticamente il suo generatore di ID.

> **Risposta da colloquio**
>
> La replica fisica applica il registro WAL a una copia dell’intero cluster. La userei per avere un server pronto a subentrare al primario. La replica logica trasferisce le modifiche alle righe di tabelle selezionate, per esempio verso un database di reportistica. In PostgreSQL 17 gestirei separatamente le modifiche allo schema e lo stato delle sequenze.

### Quali differenze ci sono tra replica asincrona e replica sincrona?

Qui la domanda è **«Che cosa deve essere successo sulla replica prima di confermare il commit al client?»**. Consideriamo una replica fisica e un ordine appena pagato.

**Replica asincrona.** Il primario può rispondere dopo aver reso persistente il WAL locale, anche se la replica è indietro. Le scritture risentono meno della latenza di rete. Se però il primario viene perso definitivamente e promuovo una replica arretrata, alcune transazioni già confermate possono mancare.

**Replica sincrona.** Configuro con `synchronous_standby_names` quali repliche possono confermare e quante conferme servono. Il parametro `synchronous_commit` definisce fino a quale fase aspettare.

| Impostazione | Che cosa attende il primario dalle repliche sincrone richieste |
| --- | --- |
| `remote_write` | Il sistema operativo remoto ha ricevuto la scrittura. La persistenza su disco potrebbe ancora mancare. |
| `on` | Il WAL è persistente anche sulla replica. Il pagamento potrebbe non essere ancora visibile alle letture. |
| `remote_apply` | Il WAL è stato anche applicato. Le nuove letture su quelle repliche possono vedere il pagamento. |

Più attese possono aumentare la durata del commit. Se mancano le conferme necessarie, il commit può rimanere in attesa. Lasciare `synchronous_commit = on` senza configurare repliche sincrone garantisce soltanto l'attesa locale.

> **Risposta da colloquio**
>
> Con la replica asincrona il primario può confermare il commit senza attendere la replica. Questo riduce la latenza, ma se subentra una replica arretrata possono mancare scritture già confermate. Con la replica sincrona il primario attende le conferme previste, aumentando i tempi di risposta. Con `remote_apply` aspetta anche che le repliche richieste abbiano applicato la modifica.

### Cos'è il replication lag e quali conseguenze può avere su un'applicazione che legge da una replica?

Il **replication lag** è il ritardo con cui una replica raggiunge il primario. Una modifica può essere ancora in viaggio, già ricevuta ma in attesa di scrittura oppure già persistente ma in attesa di applicazione.

Immagina che il cliente paghi l'ordine 42. Il servizio conferma il pagamento sul primario, poi il browser ricarica la pagina. La lettura va a una replica che mostra ancora `CREATO`. Il cliente potrebbe tentare di pagare di nuovo, benché il primo pagamento sia riuscito.

Per una replica fisica interrogo il primario.

```sql
SELECT application_name, state, sync_state,
       pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS byte_indietro,
       replay_lag
FROM pg_stat_replication;
```

Un **LSN** (*Log Sequence Number*) indica una posizione nel WAL. La differenza in byte stima la quantità di WAL già scritta sul primario che la replica deve ancora applicare, in base alla sua ultima comunicazione. `replay_lag` misura il ritardo osservato sulle modifiche recenti. Può diventare `NULL` nei periodi inattivi e non predice quanto tempo occorrerà per recuperare.

Per la conferma di pagamento leggo dal primario o mostro direttamente il risultato della scrittura. Per un report che tollera dati leggermente arretrati posso leggere dalla replica.

> **Risposta da colloquio**
>
> Il replication lag è il ritardo con cui una replica applica le modifiche del primario. Un cliente potrebbe vedere un ordine ancora da pagare subito dopo averlo pagato. Quando serve vedere subito l’esito di una scrittura, leggerei dal primario o restituirei direttamente il risultato della scrittura. Userei la replica per letture che tollerano quel ritardo.

**Per approfondire** · [WAL e checkpoint](https://www.postgresql.org/docs/17/wal-configuration.html) · [pg_dump](https://www.postgresql.org/docs/17/app-pgdump.html) · [pg_basebackup](https://www.postgresql.org/docs/17/app-pgbasebackup.html) · [Recupero a un istante preciso](https://www.postgresql.org/docs/17/continuous-archiving.html) · [Replica fisica](https://www.postgresql.org/docs/17/warm-standby.html) · [Limiti della replica logica](https://www.postgresql.org/docs/17/logical-replication-restrictions.html) · [Attese al commit](https://www.postgresql.org/docs/17/runtime-config-wal.html) · [Monitoraggio delle repliche](https://www.postgresql.org/docs/17/monitoring-stats.html#MONITORING-PG-STAT-REPLICATION-VIEW)

<details>
<summary><strong>Ripasso · </strong>Perché una replica non sostituisce un backup?</summary>

Anche una cancellazione accidentale può essere replicata. Serve una copia indipendente e una procedura di ripristino provata.

</details>

[↑ Indice](#indice) · [Laboratorio SQL](#laboratorio)

---

<a id="cap-15"></a>

## 15. PARTIZIONAMENTO, SCALABILITÀ E MIGRAZIONI

### Quali differenze ci sono tra partizionamento `RANGE`, `LIST` e `HASH`?

Con il **partizionamento dichiarativo** l'applicazione scrive su una tabella padre. PostgreSQL legge il valore della chiave di partizionamento e indirizza la riga alla tabella figlia corretta. Sono le figlie, dette *partizioni*, a contenere i dati.

- **`RANGE`** divide per intervalli. Il limite inferiore è incluso, quello superiore escluso. È adatto a uno storico mensile.
- **`LIST`** assegna valori espliciti a ciascuna partizione. Per esempio, una partizione può raccogliere i canali `WEB` e `APP`, un'altra il canale `NEGOZIO`.
- **`HASH`** calcola un valore numerico dalla chiave e usa il resto di una divisione per scegliere la partizione. A parità di cliente, tutti i suoi ordini finiscono insieme. Un cliente molto attivo può quindi sbilanciare la distribuzione.

Creiamo uno storico indipendente dalle tabelle degli esercizi.

```sql
CREATE TABLE storico_ordini (
    id bigint NOT NULL,
    giorno date NOT NULL,
    totale numeric NOT NULL,
    PRIMARY KEY (id, giorno)
) PARTITION BY RANGE (giorno);

CREATE TABLE storico_gennaio PARTITION OF storico_ordini
    FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');

CREATE TABLE storico_febbraio PARTITION OF storico_ordini
    FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');

INSERT INTO storico_ordini VALUES (42, DATE '2026-02-01', 25);
SELECT tableoid::regclass AS partizione, id FROM storico_ordini;
```

La colonna di sistema `tableoid`, convertita in `regclass`, mostra il nome della tabella fisica. Per l'ordine 42 vedrai `storico_febbraio`. Una data di marzo produrrebbe un errore, perché manca sia la partizione di marzo sia una partizione di riserva `DEFAULT`.

> **Risposta da colloquio**
>
> Con `RANGE` divido le righe per intervalli, per esempio un mese di ordini per partizione. Con `LIST` specifico quali valori assegnare a ogni partizione, come i canali di vendita. Con `HASH` PostgreSQL calcola un numero a partire dalla chiave e lo usa per distribuire le righe, mantenendo insieme quelle con la stessa chiave.

### Cos'è il partition pruning e quali condizioni ne favoriscono l'utilizzo?

Il **partition pruning** è l'esclusione delle partizioni che, in base ai loro limiti, non possono contenere righe utili alla query. Immagina di chiedere il fatturato di febbraio. PostgreSQL conosce l'intervallo coperto da gennaio e può scartare l'intera partizione prima di leggerne le righe.

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT sum(totale)
FROM storico_ordini
WHERE giorno >= DATE '2026-02-01'
  AND giorno <  DATE '2026-03-01';
```

Con i dati dell'esempio, la somma è 25. `EXPLAIN ANALYZE` esegue la query e mostra il piano al posto del risultato. Cerca la scansione di `storico_febbraio`. Anche una scansione sequenziale di questa sola partizione dimostra che l'esclusione ha funzionato.

Conviene confrontare direttamente la chiave con valori di tipo compatibile. Applicare una funzione come `to_char(giorno, 'YYYY-MM')` alla colonna può impedire al pianificatore di riconoscere l'intervallo. Verifica anche che `enable_partition_pruning` sia attivo.

L'esclusione può avvenire durante la pianificazione oppure durante l'esecuzione, quando diventano disponibili i parametri. `Subplans Removed` indica le esclusioni all'avvio dell'esecuzione. Gli indici servono invece a trovare le righe nelle partizioni rimaste.

> **Risposta da colloquio**
>
> Il partition pruning permette a PostgreSQL di escludere le partizioni che non possono contenere righe utili. Se partiziono gli ordini per data, per cercare quelli di febbraio filtro direttamente la data dal primo febbraio incluso al primo marzo escluso. Con `EXPLAIN ANALYZE` verifico quali partizioni vengono effettivamente lette.

### Quali vincoli esistono per le chiavi `PRIMARY KEY` e `UNIQUE` nelle tabelle partizionate?

In PostgreSQL 17 una chiave primaria o un vincolo di unicità dichiarato sul padre deve includere **tutte le colonne della chiave di partizionamento**. Questa chiave non può contenere espressioni o chiamate a funzione se si vuole definire quel vincolo sul padre.

Il motivo è fisico. Ogni partizione ha il proprio indice. Se due righe hanno lo stesso valore di tutte le colonne vincolate, devono finire nella stessa partizione affinché un unico indice possa rilevare il duplicato.

Con la chiave primaria `(id, giorno)` dello storico, esaminiamo due inserimenti dopo quello di febbraio.

```sql
INSERT INTO storico_ordini VALUES (42, DATE '2026-01-15', 40);

INSERT INTO storico_ordini VALUES (42, DATE '2026-02-01', 80)
ON CONFLICT (id, giorno) DO NOTHING
RETURNING id;
```

Il primo inserimento riesce perché la data cambia. Il secondo restituisce zero righe perché la coppia esiste già. **Il solo `id` può quindi ripetersi**. Se il requisito è identificare un ordine con il solo numero, si può mantenere una tabella `ordini` con chiave primaria `id` e partizionare soltanto la cronologia degli eventi.

> **Risposta da colloquio**
>
> In PostgreSQL 17 un vincolo `PRIMARY KEY` o `UNIQUE` sulla tabella padre deve includere tutte le colonne della chiave di partizionamento, che deve essere priva di espressioni. Ogni partizione ha il proprio indice, quindi i potenziali duplicati devono finire nella stessa partizione. Se la chiave primaria è `(id, giorno)`, lo stesso `id` può ripetersi in giorni diversi.

### Quando il partizionamento migliora davvero le prestazioni e quando aggiunge soltanto complessità?

Partirei dalle interrogazioni più frequenti e da come si eliminano i dati vecchi. Immagina sessanta mesi di eventi, circa dieci milioni di righe al mese. Un report sull'ultimo mese completo può escludere cinquantanove partizioni. Per eliminare i dati scaduti si può scollegare la partizione più vecchia, archiviarla e poi rimuoverla. Si evita così di cancellare dieci milioni di righe singolarmente. Anche lo scollegamento richiede di pianificare i lock.

La stessa organizzazione può penalizzare una ricerca per numero d'ordine priva di filtro temporale. Se l'ordine può trovarsi ovunque, PostgreSQL potrebbe consultare gli indici di tutte e sessanta le partizioni. Inoltre servono procedure per creare i mesi futuri e monitorare ogni partizione.

Confronterei la soluzione con una tabella ordinaria ben indicizzata, a parità di dati e carico. Con `EXPLAIN (ANALYZE, BUFFERS)` misurerei tempo di pianificazione, tempo di esecuzione e pagine lette. Valuterei separatamente il tempo necessario per archiviare un mese. **La dimensione della tabella da sola non basta per decidere.**

> **Risposta da colloquio**
>
> Il partizionamento conviene quando le query più frequenti possono escludere gran parte dei dati o quando devo archiviare interi periodi. Se partiziono per mese ma cerco quasi sempre per numero d’ordine, rischio di consultare tutte le partizioni. Prima di decidere confronterei tempi di pianificazione, esecuzione e pagine lette con quelli di una tabella ordinaria ben indicizzata.

### Quali differenze ci sono tra connection pooling, replica di lettura, partizionamento e sharding?

La scelta dipende dalla risorsa che limita il sistema. In un negozio online le stesse attese percepite dagli utenti possono avere cause molto diverse.

| Tecnica | Che cosa cambia | Esempio e limite |
|---|---|---|
| Connection pooling | L'applicazione prende in prestito e restituisce connessioni già aperte. | Un gruppo di 20 connessioni serve molte richieste successive. Se sono tutte occupate, la richiesta successiva attende. |
| Replica di lettura | Un secondo server mantiene una copia dei dati e serve parte delle letture. | Può eseguire i report. Se è in ritardo, potrebbe mostrare come ancora da pagare un ordine appena pagato. |
| Partizionamento | Una tabella logica è divisa in più tabelle fisiche, di norma sulla stessa istanza. | Il report mensile legge solo il mese necessario. La capacità di calcolo del server resta la stessa. |
| Sharding | Gruppi diversi di righe risiedono su nodi distinti. Una regola indirizza le richieste al nodo corretto. | Distribuire per cliente può ripartire anche le scritture. Un report globale richiede di combinare dati di più nodi. |

Le tecniche si possono combinare. Prima di distribuire i dati fra server, controllerei se il problema nasce da connessioni trattenute troppo a lungo o da una query che legge milioni di righe inutili.

> **Risposta da colloquio**
>
> Il connection pooling riutilizza connessioni già aperte e limita quante richieste possono accedere contemporaneamente al database. Una replica di lettura serve parte delle query da una copia dei dati, che può essere in ritardo. Il partizionamento divide una tabella in parti fisiche, di solito sulla stessa istanza. Lo sharding distribuisce righe diverse su più server e può ripartire anche le scritture.

### Come introdurresti una nuova colonna obbligatoria senza bloccare a lungo una tabella molto grande?

Se tutti gli ordini, anche quelli storici, hanno lo stesso valore iniziale corretto, PostgreSQL 17 può aggiungere una colonna `NOT NULL DEFAULT 'WEB'` senza riscrivere ogni riga. L'operazione richiede comunque un lock esclusivo.

Se il valore dipende dalla riga, separerei la modifica dello schema dal popolamento dei dati. Supponiamo di voler conservare la data dell'ordine secondo il calendario italiano.

1. Aggiungo la colonna facoltativa e confermo subito la modifica. Aggiorno tutti i programmi che scrivono ordini affinché valorizzino il nuovo campo.

   ```sql
   ALTER TABLE ordini ADD COLUMN giorno_locale date;
   ```

2. Aggiorno lo storico per intervalli di identificativi, confermando ogni lotto separatamente. La condizione `IS NULL` protegge i valori già compilati. Ripeto cambiando i limiti fino a coprire lo storico.

   ```sql
   UPDATE ordini
   SET giorno_locale = (created_at AT TIME ZONE 'Europe/Rome')::date
   WHERE id >= 1 AND id < 10001
     AND giorno_locale IS NULL;
   ```

3. Eseguo le istruzioni seguenti **in transazioni separate**, per rilasciare il lock iniziale prima della scansione lunga.

   ```sql
   ALTER TABLE ordini ADD CONSTRAINT giorno_presente
       CHECK (giorno_locale IS NOT NULL) NOT VALID;

   ALTER TABLE ordini VALIDATE CONSTRAINT giorno_presente;

   ALTER TABLE ordini ALTER COLUMN giorno_locale SET NOT NULL;

   ALTER TABLE ordini DROP CONSTRAINT giorno_presente;
   ```

`NOT VALID` controlla subito le nuove scritture e rinvia l'esame dello storico. La validazione consente le normali letture e scritture. Se trova valori mancanti, li correggo e la ripeto. Il controllo validato permette a `SET NOT NULL` di evitare una seconda scansione.

> **Risposta da colloquio**
>
> Con un valore iniziale costante, PostgreSQL 17 può aggiungere una colonna `NOT NULL` con `DEFAULT` senza riscrivere la tabella. Se il valore varia per riga, aggiungo la colonna facoltativa, adeguo le scritture e aggiorno lo storico a lotti. Poi introduco un `CHECK` con `NOT VALID`, lo convalido separatamente e imposto `NOT NULL`. Pianifico comunque i brevi lock esclusivi.

### Quali rischi comporta un `ALTER TABLE` in produzione e come valuteresti durata, lock e possibilità di rollback?

Distinguerei **il tempo per ottenere il lock** dal **tempo per completare la modifica**. Molte varianti di `ALTER TABLE` richiedono `ACCESS EXCLUSIVE`, che entra in conflitto anche con le normali letture. Una query lunga può far attendere la migrazione e le richieste successive possono accodarsi dietro di essa.

Su una copia rappresentativa proverei il comando esatto. Aggiungere una colonna facoltativa senza valore predefinito modifica principalmente i metadati. Alcuni cambi di tipo riscrivono invece la tabella e ricostruiscono gli indici. Misurerei durata, spazio temporaneamente necessario e ritardo accumulato dalle repliche.

Ecco una prova indipendente con limiti illustrativi.

```sql
BEGIN;
SET LOCAL lock_timeout = '2s';
SET LOCAL statement_timeout = '30s';
ALTER TABLE ordini ADD COLUMN nota_interna text;
ROLLBACK;
```

Il primo limite vale per ogni attesa di un lock, il secondo per l'intera istruzione. `ROLLBACK` annulla la modifica nella transazione di prova. Dopo un `COMMIT` serve una nuova migrazione correttiva. Se si elimina una colonna, ricrearne il nome non recupera i valori perduti. Prima di una modifica distruttiva verificherei quindi anche il ripristino dei dati.

> **Risposta da colloquio**
>
> Un `ALTER TABLE` può richiedere un lock esclusivo che blocca anche le letture e, in alcuni casi, riscrivere l’intera tabella. Proverei il comando su una copia realistica, distinguendo l’attesa del lock dalla durata della modifica, e imposterei `lock_timeout`. Prima del commit posso usare `ROLLBACK`. Dopo serve una migrazione correttiva e, se ho eliminato dati, potrei doverli ripristinare.

**Per approfondire** · [Partizionamento e pruning](https://www.postgresql.org/docs/17/ddl-partitioning.html) · [Modifiche alle tabelle](https://www.postgresql.org/docs/17/ddl-alter.html) · [ALTER TABLE e validazione dei vincoli](https://www.postgresql.org/docs/17/sql-altertable.html) · [Conflitti fra lock](https://www.postgresql.org/docs/17/explicit-locking.html) · [Limiti di attesa](https://www.postgresql.org/docs/17/runtime-config-client.html)

<details>
<summary><strong>Ripasso · </strong>Perché una modifica allo schema molto veloce può creare una lunga attesa?</summary>

Può rimanere in coda per ottenere un lock esclusivo. Occorre distinguere il tempo di attesa da quello necessario per la modifica.

</details>

[↑ Indice](#indice) · [Laboratorio SQL](#laboratorio)

---

<a id="cap-16"></a>

## 16. FUNZIONI, TRIGGER, VISTE ED ESTENSIONI

### Come utilizzeresti una funzione memorizzata e quando preferiresti implementare la logica nel backend?

Una **funzione memorizzata** è un programma definito nel database che accetta parametri e può restituire un valore o un insieme di righe. Immagina che il gestionale e il sito debbano calcolare lo stesso subtotale di un ordine. Una funzione permette a entrambi di applicare la stessa formula, usando il prezzo registrato all'acquisto.

```sql
-- Usa la variante del laboratorio con tabelle ordinarie.
CREATE FUNCTION subtotale_righe(p_ordine_id bigint)
RETURNS numeric
LANGUAGE sql STABLE
AS $$
    SELECT sum(r.quantita * r.prezzo)
    FROM righe_ordine AS r
    WHERE r.ordine_id = p_ordine_id;
$$;

SELECT subtotale_righe(42);
```

`RETURNS` indica il tipo del risultato. I delimitatori `$$` racchiudono il corpo. `STABLE` promette che la funzione non modifica il database e, a parità di argomenti, restituisce lo stesso risultato durante la singola istruzione. Il risultato può cambiare fra istruzioni successive. Per l'ordine 42, due tazze da 10 euro e due libri da 15 danno **50 euro**. Senza righe, `sum` restituisce `NULL`, anche se l'ordine non esiste. Per distinguere i due casi bisogna verificare anche la tabella `ordini`.

Terrei nel servizio Java la gestione dei pagamenti esterni e i tentativi dopo un errore. Un eventuale rollback del database non annulla un addebito già eseguito dal fornitore.

> **Risposta da colloquio**
>
> Userei una funzione memorizzata per un calcolo che più applicazioni devono eseguire nello stesso modo. Per esempio, dato l’identificativo dell’ordine, la funzione moltiplica la quantità per il prezzo di ogni riga e somma gli importi. Terrei nel backend le chiamate ai servizi di pagamento e la gestione dei tentativi, perché il rollback del database non annulla un addebito esterno.

### Quali problemi possono causare trigger nascosti o concatenati sulla leggibilità e sulle prestazioni?

Un **trigger** fa eseguire automaticamente una funzione quando avviene un evento sulla tabella. Un trigger `BEFORE` interviene prima della modifica. Un trigger `AFTER` può registrare il risultato finale nella stessa transazione. Se la funzione fallisce, può far fallire anche l'istruzione originale.

Supponi che un solo `UPDATE` modifichi 10.000 ordini. Un trigger `FOR EACH ROW` viene eseguito 10.000 volte. Se ogni chiamata inserisce una riga di cronologia e ogni inserimento attiva un secondo trigger, si arriva a 20.000 chiamate. Una scrittura che torna sulla tabella iniziale può perfino causare ricorsione. Dal codice Java si vede soltanto il primo `UPDATE`.

Per individuare i trigger definiti dall'utente sulla tabella, interrogherei il catalogo di sistema.

```sql
SELECT tgname, pg_get_triggerdef(oid)
FROM pg_trigger
WHERE tgrelid = 'ordini'::regclass
  AND NOT tgisinternal;
```

Il risultato contiene nome e definizione di ogni trigger. Per registrare i soli cambi di stato userei la condizione `WHEN (OLD.stato IS DISTINCT FROM NEW.stato)`, che confronta valore precedente e nuovo anche in presenza di `NULL`. Se basta una chiamata per intera istruzione, valuterei `FOR EACH STATEMENT`.

> **Risposta da colloquio**
>
> Un trigger esegue automaticamente una funzione, quindi dal codice applicativo può essere difficile capire quali altre tabelle verranno modificate. Se un `UPDATE` coinvolge diecimila righe, un trigger `FOR EACH ROW` scatta diecimila volte. Se ogni scrittura attiva altri trigger, il lavoro si moltiplica e può crearsi una ricorsione. Limiterei le esecuzioni ai cambiamenti effettivamente rilevanti.

### A cosa serve l'istruzione `LISTEN/NOTIFY` e quali limiti presenta rispetto a un broker di messaggi?

`LISTEN` registra una sessione su un canale. `NOTIFY` invia un breve avviso a **tutte le sessioni in ascolto** sullo stesso canale nello stesso database. Prova con due connessioni distinte, tenendo aperta la prima.

```sql
-- Sessione A
BEGIN;
LISTEN ordini_modificati;
COMMIT;

-- Sessione B
BEGIN;
NOTIFY ordini_modificati, '42';
NOTIFY ordini_modificati, '42';
COMMIT;
```

La registrazione di A diventa effettiva al primo `COMMIT`. Dopo il commit di B, A riceve **un solo avviso** perché i due messaggi sono identici nella stessa transazione. Con un rollback di B non riceverebbe nulla. Se usi `psql`, esegui `SELECT 1;` in A per far visualizzare eventuali notifiche in attesa.

Un *broker* è un servizio che gestisce lo scambio di messaggi fra programmi. Con PostgreSQL una sessione disconnessa perde gli avvisi inviati durante l'assenza. Non può rileggerli da una posizione salvata come in Kafka.

Per un lavoro importante salverei l'evento in una tabella Outbox nella transazione dell'ordine. Userei l'avviso per anticiparne la lettura, controllando comunque la tabella dopo la registrazione e a intervalli regolari.

> **Risposta da colloquio**
>
> Con `LISTEN` una sessione si mette in ascolto su un canale e con `NOTIFY` un’altra invia un avviso che viene consegnato dopo il commit. Chi è disconnesso perde l’avviso, mentre con Kafka può rileggere i messaggi ancora conservati. Salverei quindi gli eventi importanti in una tabella e userei la notifica per avvisare il servizio che deve elaborarli.

**Per approfondire** · [Funzioni SQL](https://www.postgresql.org/docs/17/xfunc-sql.html) · [CREATE FUNCTION](https://www.postgresql.org/docs/17/sql-createfunction.html) · [Comportamento dei trigger](https://www.postgresql.org/docs/17/trigger-definition.html) · [Catalogo dei trigger](https://www.postgresql.org/docs/17/catalog-pg-trigger.html) · [LISTEN](https://www.postgresql.org/docs/17/sql-listen.html) · [NOTIFY](https://www.postgresql.org/docs/17/sql-notify.html)

<details>
<summary><strong>Ripasso · </strong>Come recuperi una notifica persa mentre il servizio era spento?</summary>

Conserva il lavoro in una tabella persistente. Al riavvio controlla le righe pendenti. NOTIFY serve a svegliare il lettore.

</details>

[↑ Indice](#indice) · [Laboratorio SQL](#laboratorio)

---

<a id="cap-17"></a>

## 17. SICUREZZA, CONFIGURAZIONE E OSSERVABILITÀ

### Come funzionano `GRANT`, `REVOKE` e i privilegi sugli schema e sulle tabelle?

Un **ruolo** è un'identità a cui PostgreSQL assegna permessi. Può rappresentare un utente che si collega oppure un gruppo di privilegi da assegnare ad altri ruoli. `GRANT` accorda un permesso e `REVOKE` ritira una concessione.

Usa la [variante condivisa](#condiviso) con una tabella ordinaria `public.ordini`. I ruoli sono condivisi dal cluster, perciò l'esempio include un `ROLLBACK` che annulla la configurazione di prova. In un ambiente di prova, con un account autorizzato a creare ruoli e concedere questi privilegi, prepariamo un gruppo per chi consulta gli ordini.

```sql
BEGIN;
CREATE ROLE lettori_ordini NOLOGIN;
GRANT USAGE ON SCHEMA public TO lettori_ordini;
GRANT SELECT, UPDATE ON TABLE public.ordini TO lettori_ordini;
REVOKE UPDATE ON TABLE public.ordini FROM lettori_ordini;

SELECT has_table_privilege('lettori_ordini', 'public.ordini', 'SELECT')
       AS puo_leggere,
       has_table_privilege('lettori_ordini', 'public.ordini', 'UPDATE')
       AS puo_modificare;
ROLLBACK;
```

`NOLOGIN` impedisce al gruppo di collegarsi direttamente. `USAGE` permette di individuare gli oggetti nello schema. Per leggerne i dati serve anche `SELECT` sulla tabella. In assenza di altre concessioni, la verifica restituisce vero e falso.

Se il secondo risultato fosse vero, controllerei gli altri ruoli ereditati e i permessi di `PUBLIC`, il gruppo implicito di tutti i ruoli. Revocare una concessione lascia intatte le altre. Per le tabelle future si possono configurare privilegi predefiniti con `ALTER DEFAULT PRIVILEGES` per il ruolo che le creerà.

> **Risposta da colloquio**
>
> Con `GRANT` assegno un privilegio a un ruolo e con `REVOKE` ritiro quella concessione. Per leggere gli ordini servono `USAGE` sullo schema, che permette di individuarne gli oggetti, e `SELECT` sulla tabella. Dopo una revoca controllerei i permessi effettivi, perché lo stesso privilegio può derivare da altri ruoli o da una concessione a `PUBLIC`, che comprende tutti gli utenti.

### Cos'è la Row-Level Security e come può limitare l'accesso ai dati di tenant differenti?

Un *tenant* è un'organizzazione cliente che condivide l'applicazione con altre organizzazioni. La **Row-Level Security** (RLS) aggiunge ai permessi sulla tabella regole che stabiliscono quali righe ciascun ruolo può leggere o modificare.

In questo esempio autonomo due negozi condividono una tabella. Esegui la prova con un amministratore autorizzato a creare ruoli e assumerne l'identità. Il `ROLLBACK` finale annulla la configurazione di prova.

```sql
BEGIN;
CREATE ROLE negozio_a NOLOGIN;
CREATE ROLE negozio_b NOLOGIN;
CREATE TABLE public.note_negozi (negozio text NOT NULL, nota text);
INSERT INTO public.note_negozi VALUES
    ('negozio_a', 'Spedire oggi'), ('negozio_b', 'Ritiro domani');

GRANT USAGE ON SCHEMA public TO negozio_a, negozio_b;
GRANT SELECT, INSERT, UPDATE ON public.note_negozi
    TO negozio_a, negozio_b;

ALTER TABLE public.note_negozi ENABLE ROW LEVEL SECURITY;
CREATE POLICY separazione ON public.note_negozi
    TO negozio_a, negozio_b
    USING (negozio = current_user)
    WITH CHECK (negozio = current_user);

SET LOCAL ROLE negozio_a;
SELECT * FROM public.note_negozi;
ROLLBACK;
```

`current_user` è il ruolo effettivo. `USING` filtra le righe esistenti, quindi anche senza `WHERE` il negozio A vede solo «Spedire oggi». `WITH CHECK` respinge una scrittura che assegni una nuova riga al negozio B.

Questo modello richiede ruoli distinti. Se tutte le connessioni usano lo stesso ruolo, `current_user` da solo non distingue i clienti. Un superutente o un ruolo `BYPASSRLS` scavalca le regole, come avviene normalmente anche per il proprietario. Prova sempre con l'identità applicativa effettiva.

> **Risposta da colloquio**
>
> La Row-Level Security permette di stabilire quali righe un ruolo può leggere o modificare. Se ogni azienda ha un ruolo distinto, posso confrontare il proprietario di ogni riga con `current_user`. Con `USING` filtro le righe esistenti e con `WITH CHECK` impedisco di inserire o aggiornare righe assegnandole a un’altra azienda, anche se l’applicazione sbaglia il filtro.

### Come proteggeresti le connessioni PostgreSQL con TLS e la gestione delle credenziali?

**TLS** (*Transport Layer Security*) cifra il traffico fra applicazione e database. Per evitare che l'applicazione invii dati a un server che si spaccia per quello corretto, deve anche verificarne l'identità.

1. **Sul server** configurerei certificato e chiave privata, abilitando `ssl = on`. Nel file `pg_hba.conf`, che stabilisce le regole di autenticazione, userei `hostssl` per le connessioni dell'applicazione. Controllerei anche che nessun'altra regola accetti lo stesso accesso in chiaro. PostgreSQL usa la prima regola corrispondente.
2. **Nel client Java** configurerei il driver PostgreSQL con `sslmode=verify-full` e il certificato dell'autorità attendibile tramite `sslrootcert`. Il driver verifica sia la catena dei certificati sia il nome del server.
3. **Per le credenziali** userei un ruolo con i soli permessi necessari e `scram-sha-256`, un metodo che verifica la conoscenza della password tramite una sfida e una risposta. Conserverei il segreto fuori dal codice e dai log, pianificandone la rotazione e il rinnovo delle connessioni.

```sql
SELECT ssl, version, cipher
FROM pg_stat_ssl
WHERE pid = pg_backend_pid();
```

`ssl = true` conferma che la sessione corrente è cifrata. La verifica del nome del server va controllata separatamente nella configurazione del client.

> **Risposta da colloquio**
>
> Sul server abiliterei TLS e configurerei `pg_hba.conf` per accettare soltanto connessioni cifrate dall’applicazione. Nel driver Java imposterei `sslmode=verify-full` per verificare sia il certificato sia il nome del server. Per l’autenticazione userei `scram-sha-256` e un ruolo con i soli privilegi necessari. Conserverei le credenziali in un gestore di segreti, fuori dal codice e dai log, e le rinnoverei periodicamente.

### Quali informazioni ricaveresti da `pg_stat_activity`, `pg_stat_database` e `pg_stat_user_tables`?

Le tre viste permettono di passare dal quadro generale all'oggetto da indagare. La prima fotografa i processi, le altre due riportano soprattutto contatori e stime.

| Vista | Che cosa osservo | Come lo interpreto |
|---|---|---|
| `pg_stat_activity` | Stato, inizio della transazione, attesa e testo della query per processo. | `idle in transaction` indica una sessione che aspetta il client lasciando aperta una transazione. La query visibile in questo stato è l'ultima eseguita. |
| `pg_stat_database` | Connessioni attuali, commit, rollback, deadlock e byte scritti in file temporanei per database. | Una crescita rapida di `temp_bytes` mi porta a cercare le query che scrivono risultati intermedi su disco. |
| `pg_stat_user_tables` | Scansioni, scritture, stime delle righe vive e obsolete, date di manutenzione delle tabelle utente. | Se aumentano le versioni obsolete verifico il lavoro di autovacuum e l'eventuale presenza di transazioni lunghe. |

```sql
SELECT schemaname, relname, n_live_tup, n_dead_tup,
       last_autovacuum, last_autoanalyze
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC
LIMIT 5;
```

Le prime cinque righe sono un punto di partenza. Centomila versioni obsolete hanno un peso diverso su duecentomila o su cento milioni di righe vive. Per i contatori cumulativi confronto due rilevazioni a distanza nota e verifico che nel frattempo le statistiche non siano state azzerate.

> **Risposta da colloquio**
>
> Con `pg_stat_activity` vedo cosa stanno facendo le sessioni, quali sono in attesa e da quanto tempo hanno transazioni aperte. Con `pg_stat_database` controllo per ciascun database le connessioni, i rollback, i deadlock e i dati scritti nei file temporanei. Con `pg_stat_user_tables` individuo le tabelle più lette o modificate, le versioni obsolete delle righe e le ultime operazioni di manutenzione.

### Come useresti `pg_stat_statements` per identificare le query più costose?

`pg_stat_statements` è un'**estensione**, un modulo che aggiunge funzionalità a PostgreSQL. Raggruppa interrogazioni di struttura equivalente, distinguendo anche database e utente. Per esempio, le ricerche degli ordini 42 e 43 possono comparire come una sola voce con un parametro al posto del numero.

L'amministratore aggiunge il modulo a `shared_preload_libraries` e riavvia il server se non era già precaricato. Per generare gli identificativi delle query si può lasciare `compute_query_id` su `auto`. Nel database in cui si vogliono consultare i dati, con i permessi necessari, si esegue quindi la prima istruzione.

```sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

SELECT queryid, calls, total_exec_time, mean_exec_time,
       temp_blks_written, stats_since, left(query, 120) AS testo
FROM pg_stat_statements
WHERE dbid = (SELECT oid FROM pg_database
              WHERE datname = current_database())
ORDER BY total_exec_time DESC
LIMIT 10;
```

I tempi sono in millisecondi. Una query da 5 millisecondi ripetuta 100.000 volte totalizza 500 secondi. Una da 2 secondi ripetuta 10 volte ne totalizza 20. La prima pesa di più sul tempo cumulativo, la seconda fa attendere di più il singolo utente.

Controllerei da quando decorrono i dati con `stats_since`. Per studiare un rallentamento recente confronterei due rilevazioni e analizzerei il piano delle query più rilevanti con parametri rappresentativi.

> **Risposta da colloquio**
>
> `pg_stat_statements` raggruppa le query di struttura equivalente e ne raccoglie i tempi di esecuzione. Ordinerei per `total_exec_time` e confronterei il numero di chiamate con `mean_exec_time`, il tempo medio. Così distinguo una query lenta a ogni esecuzione da una veloce ma eseguita migliaia di volte. Per capire dove intervenire esaminerei il piano con `EXPLAIN ANALYZE` e parametri rappresentativi.

### Quali effetti possono avere `work_mem`, `shared_buffers` e un numero eccessivo di connessioni?

**`shared_buffers`** è la memoria condivisa in cui PostgreSQL conserva pagine di tabelle e indici per riutilizzarle. Se è troppo piccola, le pagine utili vengono sostituite di frequente. Se è troppo grande, rimane meno memoria per il sistema operativo e per il lavoro delle singole query.

**`work_mem`** stabilisce un budget di base **per operazione** di ordinamento o elaborazione tramite hash. Se un ordinamento supera lo spazio disponibile, può usare file temporanei. Per gli hash il limite di riferimento è `work_mem × hash_mem_multiplier`.

Supponiamo che 30 query eseguano contemporaneamente due ordinamenti ciascuna e che `work_mem` valga 16 mebibyte. Se tutti gli ordinamenti utilizzano l'intero budget nello stesso momento, si arriva a `30 × 2 × 16 = 960` mebibyte per questi soli passaggi. La memoria non viene prenotata integralmente all'apertura della connessione.

Molte connessioni attive aumentano anche la contesa per il processore. Prima di aumentare i limiti globali misurerei la concorrenza reale, i file temporanei e il tempo di attesa nel pool. Per un report isolato proverei `SET LOCAL work_mem = '32MB'` nella sua transazione.

> **Risposta da colloquio**
>
> `shared_buffers` determina quanta memoria PostgreSQL dedica alle pagine di dati e indici condivise fra le sessioni. `work_mem` stabilisce la memoria di base per ogni ordinamento o elaborazione tramite hash. Se è troppo bassa, possono servire file temporanei. Se è troppo alta, molte connessioni attive con più operazioni simultanee possono esaurire la memoria e aumentare la contesa per il processore.

### Come distingueresti problemi di CPU, memoria, I/O, connessioni e lock durante un rallentamento?

Misurerei separatamente il tempo impiegato dall'applicazione per ottenere una connessione e quello trascorso a eseguire le query. Durante il rallentamento raccoglierei più campioni, confrontandoli con le metriche del server nello stesso intervallo.

```sql
SELECT pid, state, wait_event_type, wait_event,
       pg_blocking_pids(pid) AS bloccanti,
       clock_timestamp() - xact_start AS durata_transazione
FROM pg_stat_activity
WHERE datname = current_database()
  AND backend_type = 'client backend'
  AND pid <> pg_backend_pid();
```

`pid` identifica il processo. La durata riportata riguarda l'intera transazione. Se manca una transazione aperta, il valore è `NULL`.

| Possibile causa | Riscontro da cercare |
|---|---|
| CPU, il processore | Uso elevato del processore e molte query attive senza attese rilevate. Un singolo campione senza attese è insufficiente. |
| Memoria | Memoria disponibile in calo, trasferimenti di memoria su disco e ordinamenti che usano file temporanei. Questi ultimi possono dipendere anche da un budget per operazione basso. |
| I/O, letture e scritture | Attese di tipo `IO` insieme a tempi di risposta elevati dei dischi. Verifico quali query leggono o scrivono più blocchi. |
| Connessioni | Richieste in coda nel pool, connessioni trattenute a lungo o server vicino a `max_connections`. |
| Lock | Attese `Lock` e identificativi nella colonna `bloccanti`. Seguo la catena fino alla transazione iniziale. |

Se numerose sessioni aspettano un unico blocco, aumentare il pool può soltanto allungare la coda. Indagherei prima sulla transazione che lo trattiene.

> **Risposta da colloquio**
>
> Separerei il tempo di attesa di una connessione dal tempo di esecuzione della query. In `pg_stat_activity` cercherei attese di tipo `Lock` o `IO`, identificando le sessioni bloccanti con `pg_blocking_pids` e confrontando le attese di lettura e scrittura con la latenza dei dischi. Controllerei anche se la CPU è satura o se il sistema sta spostando memoria su disco.

**Per approfondire** · [Privilegi](https://www.postgresql.org/docs/17/ddl-priv.html) · [Sicurezza per riga](https://www.postgresql.org/docs/17/ddl-rowsecurity.html) · [Regole di accesso](https://www.postgresql.org/docs/17/auth-pg-hba-conf.html) · [Autenticazione](https://www.postgresql.org/docs/17/auth-password.html) · [TLS con il driver Java](https://jdbc.postgresql.org/documentation/ssl/) · [Viste statistiche](https://www.postgresql.org/docs/17/monitoring-stats.html) · [pg_stat_statements](https://www.postgresql.org/docs/17/pgstatstatements.html) · [Memoria](https://www.postgresql.org/docs/17/runtime-config-resource.html)

<details>
<summary><strong>Ripasso · </strong>Una richiesta dura dieci secondi. È sufficiente per concludere che manca un indice?</summary>

No. Verifica se aspetta una connessione, un lock o letture dal disco prima di modificare il piano.

</details>

[↑ Indice](#indice) · [Laboratorio SQL](#laboratorio)

---

<a id="cap-18"></a>

## 18. POSTGRESQL CON JAVA, JDBC E SPRING DATA

> Se prepari i dati da un editor SQL e poi ti colleghi da Java, usa la [variante condivisa](#condiviso). Una nuova connessione JDBC non vede le tabelle temporanee create in un'altra sessione. Gli esempi Java sono frammenti da inserire nelle rispettive classi.

### Come mapperesti correttamente `numeric`, `UUID`, `timestamptz` e `jsonb` in un'applicazione Java?

**JDBC** (*Java Database Connectivity*) è l'interfaccia di Java per dialogare con un database. Il driver pgJDBC traduce queste operazioni nel protocollo di PostgreSQL. Hibernate implementa JPA (*Jakarta Persistence*, in origine *Java Persistence API*), lo standard che associa oggetti Java alle tabelle. Ogni oggetto di una classe così mappata, detta *entità*, rappresenta tipicamente una riga. Partiamo dalle conversioni disponibili con il solo driver.

| Tipo PostgreSQL | Tipo Java e lettura con pgJDBC | Motivo della scelta |
|---|---|---|
| `numeric` | `rs.getBigDecimal("totale")` | `BigDecimal` conserva le cifre decimali dell'importo. |
| `uuid` | `rs.getObject("id_esterno", UUID.class)` | `java.util.UUID` rappresenta un identificatore universale di 128 bit. Qui `id_esterno` è un esempio di colonna aggiuntiva. |
| `timestamptz` | `rs.getObject("created_at", OffsetDateTime.class)` | Il driver restituisce l'istante con scostamento zero rispetto al tempo universale coordinato (UTC). |
| `jsonb` | `rs.getString("caratteristiche")` | Il testo JSON (*JavaScript Object Notation*) si può deserializzare con Jackson, una libreria che converte tra JSON e oggetti Java. |

`rs` è il `ResultSet`, il risultato della query, posizionato su una riga. Per trattare in Java la data di creazione dell'ordine come un istante preciso, posso convertire il valore letto e poi visualizzarlo nel fuso dell'utente.

```java
Instant creato = rs.getObject("created_at", OffsetDateTime.class)
                   .toInstant();
ZonedDateTime locale = creato.atZone(ZoneId.of("Europe/Rome"));
```

L'ordine 42, creato alle 10:00 UTC del 2 giugno, viene mostrato alle 12:00 italiane. In scrittura con pgJDBC uso `ps.setObject(1, creato.atOffset(ZoneOffset.UTC))`, dove `ps` è un comando parametrizzato. Se devo ricordare il fuso originale, lo salvo a parte. Per le caratteristiche del prodotto, con Hibernate 6, il dialetto PostgreSQL e Jackson disponibile, posso dichiarare direttamente il campo dell'entità.

```java
@JdbcTypeCode(SqlTypes.JSON)
private JsonNode caratteristiche;
```

`JsonNode` rappresenta la struttura del documento. Posso così distinguere un numero dal testo che contiene le stesse cifre.

> **Risposta da colloquio**
>
> Per `numeric` userei `BigDecimal` per conservare la precisione decimale e per `uuid` il tipo `java.util.UUID`. Con il driver JDBC di PostgreSQL leggerei `timestamptz` come `OffsetDateTime` in UTC, salvando a parte il fuso originale se serve. Con Hibernate 6 e Jackson mapperei `jsonb` su un `JsonNode` tramite `@JdbcTypeCode(SqlTypes.JSON)`.

### Quali differenze ci sono tra `BigDecimal`, `double` e `long` nella gestione di importi monetari?

Un prezzo di 10,10 € può essere rappresentato in modi diversi. La scelta dipende soprattutto dai calcoli che devo eseguire.

- **`BigDecimal`** rappresenta un decimale con un numero intero e una scala. Posso esprimere esattamente `10.10` e decidere quando arrotondare. In PostgreSQL uso `numeric`.
- **`double`** rappresenta numeri in virgola mobile binaria. Molte frazioni decimali richiedono un'approssimazione. In Java `0.1 + 0.2` produce `0.30000000000000004`. L'errore può incidere sui confronti e sugli arrotondamenti.
- **`long`** memorizza un intero. Se l'unità dichiarata è il centesimo, `1010L` rappresenta 10,10 €. Devo conoscere valuta e unità, controllare eventuali superamenti del limite e stabilire come distribuire i resti.

Come divido 10 € tra tre persone?

```java
BigDecimal totale = new BigDecimal("10.00");
BigDecimal quota = totale.divide(
    BigDecimal.valueOf(3), 2, RoundingMode.DOWN
);
BigDecimal ultima = totale.subtract(quota.multiply(BigDecimal.valueOf(2)));
```

Le prime due quote valgono 3,33 € e l'ultima 3,34 €. Ho scelto di attribuire il centesimo residuo all'ultima persona. Arrotondare le tre quote separatamente a 3,33 € farebbe perdere un centesimo.

Preferisco `new BigDecimal("0.1")` a `new BigDecimal(0.1)` perché il secondo costruttore riceve un valore binario già approssimato. Per confrontare numericamente `10.0` e `10.00` uso `compareTo`, che restituisce zero. `equals` considera anche la scala.

> **Risposta da colloquio**
>
> Per gli importi preferisco `BigDecimal` perché rappresenta esattamente i valori decimali e mi permette di scegliere come arrotondare. Evito `double` perché in virgola mobile binaria anche un decimo è approssimato. Userei `long` per memorizzare importi in centesimi, specificando la valuta e stabilendo come gestire eventuali resti nelle divisioni.

### Come funzionano le query parametrizzate con JDBC e perché sono preferibili alla concatenazione di SQL?

Una query parametrizzata separa la struttura dell'istruzione SQL (*Structured Query Language*) dai valori ricevuti dall'applicazione. Con JDBC preparo un `PreparedStatement`, metto un punto interrogativo dove serve un valore e associo a ogni posizione un dato del tipo corretto. La numerazione parte da 1.

Supponiamo che `conn` sia una connessione JDBC aperta e che il metodo gestisca o dichiari `SQLException`.

```java
String sql = """
    SELECT id, stato
    FROM ordini
    WHERE cliente_id = ? AND stato = ?
    ORDER BY id
    """;

try (PreparedStatement ps = conn.prepareStatement(sql)) {
    ps.setLong(1, 1L);
    ps.setString(2, "PAGATO");
    try (ResultSet rs = ps.executeQuery()) {
        while (rs.next()) {
            System.out.println(rs.getLong("id"));
        }
    }
}
```

Con i dati del laboratorio vengono stampati 41 e 42, in questo ordine. `next()` sposta il cursore sulla riga successiva. I blocchi `try` chiudono automaticamente risultato e istruzione anche in caso di eccezione.

Se un testo contiene un apostrofo, il driver lo tratta come parte del valore. Questo evita errori di sintassi e previene l'iniezione di codice SQL attraverso quel parametro. Non devo aggiungere apici attorno a `?`.

**I parametri rappresentano valori.** Per consentire all'utente di scegliere l'ordinamento, traduco le opzioni ammesse in frammenti fissi come `ORDER BY totale` oppure `ORDER BY created_at`. Scrivere `ORDER BY ?` non seleziona dinamicamente una colonna.

> **Risposta da colloquio**
>
> Con JDBC preparo un `PreparedStatement` con un segnaposto `?` per ogni valore e assegno i parametri con metodi come `setLong` o `setString`. Il driver tratta i valori come dati, quindi anche un testo contenente apici non può alterare la struttura della query. Per scegliere dinamicamente una colonna uso un elenco di nomi ammessi.

### Come funziona un connection pool come HikariCP e quali problemi può creare una sua configurazione errata?

Un **pool di connessioni** tiene aperto un insieme di connessioni fisiche al database e le presta alle richieste. HikariCP è il pool incluso dagli starter JDBC e Spring Data JPA di Spring Boot 3.5. Quando il codice chiude la connessione ricevuta dal pool, normalmente la restituisce per il riutilizzo. In una transazione gestita da Spring è il gestore transazionale a occuparsi del rilascio.

Prendiamo questa configurazione puramente illustrativa.

```properties
spring.datasource.hikari.maximum-pool-size=10
spring.datasource.hikari.connection-timeout=2000
```

Se tutte le dieci connessioni sono occupate, l'undicesima richiesta attende fino a circa due secondi, poi riceve un errore se nessuna torna disponibile. Questo limite riguarda **l'attesa di una connessione**. Una query già partita può durare più di due secondi.

Con cinque istanze dell'applicazione, ciascuna con il proprio pool, posso raggiungere 50 connessioni. Devo lasciare spazio anche agli altri servizi, alle migrazioni e agli amministratori.

Un pool piccolo può creare code. Uno troppo grande può aumentare la contesa su memoria, processore e lock del database. Prima di aumentarlo misuro connessioni occupate, richieste in attesa e durata dei prestiti. Se un metodo trattiene una connessione mentre aspetta una risposta di rete, posso spesso accorciare la transazione.

> **Risposta da colloquio**
>
> HikariCP mantiene aperte più connessioni al database e le riutilizza tra richieste successive. Se il pool è troppo piccolo, le richieste rischiano di superare il tempo massimo di attesa. Se è troppo grande, può sovraccaricare PostgreSQL. Per dimensionarlo considero tutte le istanze dell’applicazione e misuro quanto a lungo ciascuna richiesta occupa una connessione.

### Quali effetti hanno propagation e isolation di `@Transactional` sulle transazioni PostgreSQL?

`@Transactional` chiede a Spring di gestire la transazione intorno al metodo. **Propagation** stabilisce quale transazione usare quando un metodo ne chiama un altro. **Isolation** stabilisce quali effetti delle transazioni concorrenti può osservare il lavoro in corso.

Immaginiamo che un servizio crei un ordine e chiami un secondo servizio per registrare un tentativo in un diario applicativo.

- Con `REQUIRED`, il valore predefinito, il secondo metodo partecipa alla transazione esistente oppure ne apre una se manca. Un rollback dell'ordine annulla anche la registrazione.
- Con `REQUIRES_NEW` Spring sospende la transazione esterna e ne apre una indipendente. Una registrazione confermata può sopravvivere al rollback dell'ordine. Servono risorse aggiuntive, di solito una seconda connessione. Il diario deve poter essere scritto anche se l'ordine non è ancora visibile.

```java
@Transactional(isolation = Isolation.REPEATABLE_READ)
public void preparaReport() {
    // Le letture condividono la stessa fotografia dei dati.
}
```

Con `DEFAULT` vale l'isolamento della connessione, normalmente `READ COMMITTED` in PostgreSQL. Due letture successive possono vedere dati diversi se nel frattempo un'altra transazione ha confermato una modifica. Con `REPEATABLE READ` vedono la stessa fotografia, oltre alle modifiche proprie.

L'impostazione di isolamento si applica quando Spring **apre** la transazione. Un metodo `REQUIRED` che entra in una transazione già attiva ne eredita normalmente l'isolamento, anche se ne dichiara uno diverso.

> **Risposta da colloquio**
>
> Con `@Transactional` la propagazione stabilisce quale transazione usare. `REQUIRED` partecipa a quella esistente o ne apre una, mentre `REQUIRES_NEW` sospende quella eventualmente attiva e ne apre una indipendente. L’isolamento regola la visibilità delle modifiche concorrenti. In PostgreSQL due letture successive possono vedere dati diversi con `READ COMMITTED`, mentre con `REPEATABLE READ` condividono la stessa fotografia.

### Perché una chiamata interna alla stessa classe può impedire l'applicazione di `@Transactional` con i proxy Spring?

Un **proxy** è un oggetto che Spring interpone tra il chiamante e il servizio. Quando una chiamata passa dal proxy, Spring legge `@Transactional`, decide se aprire o sospendere una transazione, esegue il metodo e gestisce commit o rollback.

Consideriamo questo frammento di servizio. `audit` è il metodo che dovrebbe registrare un tentativo indipendentemente dall'esito dell'ordine.

```java
@Service
public class OrdiniService {

    @Transactional
    public void creaOrdine() {
        this.audit();
        throw new IllegalStateException("Ordine annullato");
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void audit() {
        // Inserimento nel diario applicativo
    }
}
```

Un altro componente chiama `creaOrdine()` attraverso il proxy. Spring apre la transazione esterna. Una volta dentro l'oggetto, `this.audit()` è una chiamata Java diretta. Il proxy non la intercetta, quindi la scrittura partecipa alla transazione già attiva. L'eccezione non controllata esce dal metodo e, con le regole predefinite, provoca il rollback anche del diario.

**Togliere `this.` lascia invariato il comportamento.** Sposterei `audit()` in un componente Spring separato, `AuditService`, e lo riceverei tramite il costruttore. Chiamando `auditService.audit()` attraverso il suo proxy, `REQUIRES_NEW` può entrare in vigore. Un test dovrebbe poi verificare che rimanga la registrazione e che l'ordine sia stato annullato.

> **Risposta da colloquio**
>
> Spring applica `@Transactional` tramite un proxy, un oggetto che intercetta le chiamate al servizio. Quando un metodo ne richiama direttamente un altro sullo stesso oggetto, la chiamata salta il proxy. Di conseguenza, anche con `REQUIRES_NEW` il metodo interno rimane nell’eventuale transazione esterna. Per aprirne una indipendente sposterei il metodo in un altro componente Spring.

### Come implementeresti un optimistic locking con `@Version` e come gestiresti un conflitto?

Il **controllo ottimistico della concorrenza** permette a due richieste di leggere lo stesso prodotto e scopre al momento della scrittura se una di loro sta lavorando su dati superati. È utile quando i conflitti sono occasionali e non voglio mantenere un blocco durante il tempo di decisione dell'utente.

Nel mapping dell'entità `Prodotto` aggiungo un campo annotato con `@Version`. Per la colonna `version` di tipo `bigint` uso questa dichiarazione.

```java
@Version
private Long version;
```

Due transazioni leggono il prodotto 7 con cinque pezzi e versione zero. La prima ne prenota due. Quando Hibernate sincronizza l'entità con PostgreSQL, l'effetto è equivalente alla seguente istruzione semplificata.

```sql
UPDATE prodotti
SET disponibilita = 3, version = 1
WHERE id = 7 AND version = 0;
```

La prima transazione conferma. La seconda, che aveva letto la stessa versione, tenta di prenotare quattro pezzi. Con `READ COMMITTED` il suo aggiornamento trova **zero righe** con versione zero. Hibernate segnala il conflitto, spesso durante il `flush` o il commit, tramite `OptimisticLockException`, che Spring può tradurre in un'eccezione di accesso ai dati.

Gestisco l'errore fuori dalla transazione fallita. In una nuova transazione rileggo la disponibilità e rivaluto la richiesta. Restano tre pezzi, quindi rifiuto la prenotazione di quattro. Riprovare a salvare l'oggetto vecchio perderebbe il significato del controllo.

> **Risposta da colloquio**
>
> Annoterei un campo numerico con `@Version`. Quando esegue l’`UPDATE`, Hibernate verifica che la versione coincida con quella letta e la incrementa. Se un’altra transazione ha già modificato la riga, il controllo fallisce e viene segnalato un conflitto di optimistic locking. Dopo il rollback rileggerei i dati in una nuova transazione e riproverei solo se l’operazione è ancora valida.

### Qual è la differenza tra dirty checking JPA e aggiornamenti eseguiti con query SQL esplicite?

Il **contesto di persistenza** è l'insieme delle entità che un `EntityManager`, il componente JPA che gestisce gli oggetti persistenti, sta seguendo. Il *dirty checking* è il controllo con cui Hibernate rileva le modifiche a queste entità.

```java
@Transactional
public void aggiornaPrezzo() {
    Prodotto p = entityManager.find(Prodotto.class, 7L);
    p.setPrezzo(new BigDecimal("12.00"));
}
```

Se il prodotto esiste ed è gestito, Hibernate rileva il passaggio da 10 a 12 € e invia l'aggiornamento al `flush`, anche senza una chiamata a `save`. Il `flush` sincronizza le modifiche con il database. Il commit le conferma. Un rollback intervenuto fra i due può ancora annullarle.

Un'istruzione SQL esplicita agisce invece direttamente sulle righe. Supponiamo di avere già caricato il prodotto al prezzo iniziale di 10 € e di eseguire, come alternativa al metodo precedente, questa query nella stessa transazione.

```sql
UPDATE prodotti
SET prezzo = 12.00, version = version + 1
WHERE id = 7 AND version = 0;
```

Se aggiorno una riga, l'oggetto Java già caricato può ancora mostrare 10 €. Sincronizzo prima le eventuali modifiche pendenti, controllo quante righe ho aggiornato e poi ricarico l'oggetto con `refresh` oppure svuoto il contesto con `clear` e rileggo. Con SQL diretto devo gestire esplicitamente anche la versione.

> **Risposta da colloquio**
>
> Con il dirty checking Hibernate rileva le modifiche alle entità gestite e le invia al database durante il `flush`, anche senza chiamare `save`. Un `UPDATE` SQL esplicito modifica direttamente le righe e può lasciare in memoria oggetti con dati superati. In quel caso gestisco io il controllo della versione e ricarico le entità interessate.

### Come riconosceresti e risolveresti un problema N+1 in Hibernate?

Il problema **N+1** si presenta quando una query recupera N oggetti e poi il codice esegue un'altra query per ciascuno di essi. Il costo può derivare da decine di viaggi tra applicazione e database anche quando ogni singola query è rapida.

Supponiamo che l'entità `Ordine` abbia una collezione `righe` caricata su richiesta (`LAZY`). All'interno di una transazione eseguo questo ciclo.

```java
List<Ordine> ordini = repository.findAll();
for (Ordine ordine : ordini) {
    System.out.println(ordine.getRighe().size());
}
```

Con 20 ordini, collezioni ancora da caricare e nessun caricamento in gruppi, posso osservare una query sugli ordini e 20 sulle rispettive righe. Nei log cerco istruzioni ripetute con lo stesso `WHERE ordine_id = ?` e parametri diversi. In un test con contesto di persistenza pulito conto le istruzioni eseguite.

Se mi servono le righe per pochi ordini, uso il linguaggio di interrogazione delle entità JPA, chiamato JPQL (*Jakarta Persistence Query Language*).

```jpql
SELECT o FROM Ordine o
LEFT JOIN FETCH o.righe
WHERE o.id IN :ids
```

`FETCH` carica anche la collezione. `LEFT` conserva gli ordini senza righe. Se mi interessa solo il conteggio, preferisco una query con `COUNT` e `GROUP BY`. Imporre il caricamento immediato (`EAGER`) per tutte le letture può ancora produrre interrogazioni separate e caricare dati inutili.

> **Risposta da colloquio**
>
> Se nei log vedo una query che carica venti ordini e altre venti che recuperano le righe di ciascun ordine, ho un problema N+1. Per caricare insieme gli ordini e i loro dettagli userei `LEFT JOIN FETCH`. Se serve solo il numero di righe per ordine, userei `COUNT` e `GROUP BY`.

### Quali problemi possono nascere combinando paginazione e `JOIN FETCH` su collezioni?

Una pagina di due ordini dovrebbe contenere due **ordini completi**. Una JOIN tra ordini e righe può però produrre più righe SQL per ogni ordine. Se il primo ordine ha tre articoli e il secondo ne ha uno, il risultato relazionale contiene quattro righe. Un `LIMIT 2` applicato dopo la JOIN prenderebbe solo due righe del primo ordine.

Con Hibernate 6, paginare una query che usa `JOIN FETCH` su una collezione può portare al caricamento di tutti i risultati e alla paginazione in memoria. Sulle tabelle grandi aumentano i dati trasferiti e la memoria impiegata dall'applicazione.

Procedo in due passaggi. Prima applico la paginazione ai soli identificativi, con un ordinamento stabile. La chiave primaria risolve le parità di data.

```sql
SELECT id
FROM ordini
ORDER BY created_at DESC, id DESC
LIMIT 2 OFFSET 0;
```

Con i dati del laboratorio ottengo 44 e 43. Passo questi identificativi alla query JPQL con `LEFT JOIN FETCH` della risposta precedente, senza applicare una seconda paginazione. **`IN` non garantisce l'ordine della lista.** Riordino gli oggetti in Java secondo la sequenza degli identificativi.

Se una modifica concorrente tra i due passaggi renderebbe il risultato inaccettabile, eseguo le letture nella stessa transazione `REPEATABLE READ`. In sviluppo posso chiedere a Hibernate di segnalare l'errore anziché paginare in memoria.

```properties
spring.jpa.properties.hibernate.query.fail_on_pagination_over_collection_fetch=true
```

> **Risposta da colloquio**
>
> Con `JOIN FETCH` su una collezione, uno stesso ordine può occupare più righe del risultato SQL. Applicare `LIMIT` a quelle righe rischia di troncare la collezione, perciò Hibernate 6 può caricare tutti i risultati e paginarli in memoria. Selezionerei prima gli identificativi della pagina in ordine stabile, poi caricherei gli ordini completi con una seconda query e ripristinerei l’ordine iniziale.

### Come gestiresti migrazioni dello schema con Flyway o Liquibase durante un rolling deployment?

Una **migrazione** è una modifica riproducibile dello schema o dei dati. Flyway registra gli script versionati applicati. Liquibase tiene traccia dei *changeset*, unità di modifica identificate da autore, identificativo e percorso. Entrambi conservano un'impronta del contenuto per rilevare modifiche inattese. Per correggere una migrazione versionata già distribuita aggiungo una nuova migrazione.

Durante un **rolling deployment** sostituisco gradualmente le istanze dell'applicazione. Per un certo periodo due versioni del codice usano lo stesso database. Immaginiamo di voler rinominare `prodotti.nome` in `titolo`. Una rinomina immediata interromperebbe le query della versione precedente.

1. **Estendo lo schema** con `ALTER TABLE prodotti ADD COLUMN titolo text`. Le vecchie istanze continuano a funzionare.
2. **Distribuisco una versione intermedia** che legge ancora `nome` e scrive entrambe le colonne nella stessa transazione.
3. **Allineo i dati** dopo aver sostituito tutte le istanze che scrivevano soltanto `nome`. Copio a lotti i valori dove `titolo IS DISTINCT FROM nome` e controllo che le differenze siano zero.
4. **Sposto le letture su `titolo`** mantenendo temporaneamente la doppia scrittura per consentire il ritorno alla versione intermedia.
5. **Rimuovo la dipendenza da `nome`** quando termina il periodo di compatibilità. Prima di interrompere la doppia scrittura tolgo il vincolo `NOT NULL` dalla vecchia colonna. La elimino solo quando nessuna istanza la usa più.

Provo la sequenza anche con le due versioni attive insieme, misurando la durata dei lock.

> **Risposta da colloquio**
>
> Durante un rilascio graduale, la vecchia e la nuova versione dell’applicazione condividono il database. Con Flyway o Liquibase suddividerei le modifiche in migrazioni successive. Per rinominare una colonna aggiungerei quella nuova, scriverei su entrambe e allineerei i dati esistenti prima di spostare le letture. Eliminerei la vecchia colonna solo quando nessuna versione in uso ne dipende più.

### Come progetteresti test di integrazione che riproducano davvero isolamento, locking, rollback e concorrenza di PostgreSQL?

Con **Testcontainers** avvio PostgreSQL 17 in un contenitore temporaneo. Applico le migrazioni e uso **tabelle ordinarie condivise**. Le tabelle temporanee del laboratorio sono visibili solo nella sessione che le ha create. Preparo il prodotto 7 con cinque pezzi e versione zero e confermo i dati prima della prova. Apro due connessioni JDBC, A e B, con `setAutoCommit(false)`. Controllo con `SELECT pg_backend_pid()` che le sessioni siano distinte.

| Prova | Sequenza controllata | Risultato atteso |
|---|---|---|
| Isolamento | A legge 5. B aggiorna a 3 e conferma. A ripete la lettura. | A vede 3 con `READ COMMITTED` e ancora 5 con `REPEATABLE READ`. |
| Lock | A esegue `SELECT id FROM prodotti WHERE id = 7 FOR UPDATE`. B tenta la stessa query con `NOWAIT`. | B riceve il codice di errore SQL `55P03`. Dopo il rollback di B e il rilascio del lock da A, B riprova con successo. |
| Rollback | A cambia la disponibilità, rilegge la modifica nella stessa sessione e poi annulla. | Una nuova transazione legge di nuovo 5. |
| Concorrenza | A e B leggono la versione zero. Entrambe tentano di aggiornare con `WHERE id = 7 AND version = 0`, incrementando la versione. | Con `READ COMMITTED`, se entrambe confermano, un aggiornamento modifica una riga e l'altro zero. |

Ripristino i dati prima di ogni prova. Per l'ultimo test uso due thread e una barriera che li faccia proseguire solo dopo entrambe le letture. Ogni thread conferma appena termina il proprio aggiornamento. Imposto tempi massimi di attesa ed evito pause arbitrarie. Il rollback automatico di un test Spring riguarda la transazione del thread di test. Le scritture confermate dagli altri thread richiedono una pulizia esplicita.

> **Risposta da colloquio**
>
> Avvierei PostgreSQL con Testcontainers e userei due connessioni distinte sulla stessa tabella. Per verificare l’isolamento ripeterei una lettura prima e dopo il commit dell’altra sessione. Proverei i blocchi con `FOR UPDATE` e `NOWAIT` e dopo un rollback controllerei che il dato sia rimasto invariato. Infine sincronizzerei due aggiornamenti concorrenti sulla stessa versione e verificherei che solo uno modifichi la riga.

**Per approfondire** · [pgJDBC e date](https://jdbc.postgresql.org/documentation/query/) · [BigDecimal](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/math/BigDecimal.html) · [PreparedStatement](https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/PreparedStatement.html) · [HikariCP](https://github.com/brettwooldridge/HikariCP) · [Propagazione Spring](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html) · [Proxy e transazioni](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html) · [Hibernate 6.6](https://docs.hibernate.org/orm/6.6/userguide/html_single/) · [Fetch e paginazione](https://docs.hibernate.org/orm/6.6/querylanguage/html_single/) · [Flyway](https://documentation.red-gate.com/fd/versioned-migrations-273973333.html) · [Liquibase](https://docs.liquibase.com/concepts/basic/changeset.html) · [Testcontainers e Spring Boot](https://docs.spring.io/spring-boot/3.5/reference/testing/testcontainers.html) · [Isolamento PostgreSQL](https://www.postgresql.org/docs/17/transaction-iso.html).

<details>
<summary><strong>Ripasso · </strong>Come dimostri che due utenti hanno davvero tentato di vendere l'ultimo pezzo?</summary>

Usa due connessioni distinte, sincronizza i tentativi e verifica esiti e scorta finale da una nuova transazione.

</details>

[↑ Indice](#indice) · [Laboratorio SQL](#laboratorio)

---

<a id="laboratorio"></a>

## Laboratorio guidato · Il negozio di Anna, Luca e Sara

Il negozio ha due prodotti e quattro ordini. I dati sono piccoli di proposito, così puoi verificare ogni risultato anche a mano.

| Ordine | Cliente | Stato | Dettaglio | Totale |
| --- | --- | --- | --- | ---: |
| 41 | Anna | PAGATO | 2 tazze da 10 € | 20 € |
| 42 | Anna | PAGATO | 2 tazze da 10 € e 2 libri da 15 € | 50 € |
| 43 | Luca | CREATO | 1 libro da 15 € | 15 € |
| 44 | Ospite | CREATO | 1 tazza da 10 € | 10 € |

Sara è registrata e non ha ordinato nulla. L'ordine 44 appartiene invece a un ospite senza account. Questa distinzione permette di provare sia le unioni esterne sia i confronti con `NULL`.

#### Preparazione per una sola connessione

1. Apri un database di prova vuoto con pgAdmin, DBeaver o `psql`. In pgAdmin seleziona il database e apri *Query Tool*. In DBeaver usa un editor SQL associato a quella connessione.
2. Esegui il blocco seguente una volta sola. Lascia aperta la sessione. In alternativa esegui il file SQL allegato, che comprende anche le cinque soluzioni. Non caricare due volte gli stessi dati nella medesima sessione.
3. Prova a risolvere ciascun esercizio prima di espandere la soluzione. Se vuoi ricominciare con tabelle temporanee, chiudi la connessione, aprine una nuova e ripeti la preparazione.

Le cinque tabelle sono **temporanee**. Anche dopo il `COMMIT` sono visibili solo alla sessione che le ha create e scompaiono alla sua chiusura. I numeri automatici iniziano da 100 per lasciare liberi gli identificativi espliciti del campione. Il totale di ogni ordine è già calcolato. Gli esempi non includono un automatismo per ricalcolarlo ogni volta che cambi il dettaglio.

```sql
-- PostgreSQL 17 · Negozio di prova
-- Apri una nuova connessione a un database di prova e usa sempre la stessa sessione.
-- Le tabelle temporanee spariscono alla chiusura della connessione.
BEGIN;
SET TIME ZONE 'UTC';

CREATE TEMP TABLE clienti (
    id bigint GENERATED BY DEFAULT AS IDENTITY (START WITH 100) PRIMARY KEY,
    nome text NOT NULL,
    email text UNIQUE
);

CREATE TEMP TABLE prodotti (
    id bigint GENERATED BY DEFAULT AS IDENTITY (START WITH 100) PRIMARY KEY,
    sku text UNIQUE NOT NULL,
    nome text NOT NULL,
    prezzo numeric(10,2) NOT NULL CHECK (prezzo >= 0),
    disponibilita integer NOT NULL DEFAULT 0 CHECK (disponibilita >= 0),
    version bigint NOT NULL DEFAULT 0,
    caratteristiche jsonb NOT NULL DEFAULT '{}'::jsonb
);

CREATE TEMP TABLE ordini (
    id bigint GENERATED BY DEFAULT AS IDENTITY (START WITH 100) PRIMARY KEY,
    cliente_id bigint REFERENCES clienti(id),
    stato text NOT NULL,
    created_at timestamptz NOT NULL DEFAULT now(),
    totale numeric(10,2) NOT NULL CHECK (totale >= 0),
    version bigint NOT NULL DEFAULT 0
);

CREATE TEMP TABLE righe_ordine (
    ordine_id bigint REFERENCES ordini(id) ON DELETE CASCADE,
    numero integer CHECK (numero > 0),
    prodotto_id bigint NOT NULL REFERENCES prodotti(id),
    quantita integer NOT NULL CHECK (quantita > 0),
    prezzo numeric(10,2) NOT NULL CHECK (prezzo >= 0),
    PRIMARY KEY (ordine_id, numero)
);

CREATE TEMP TABLE eventi (
    id bigint GENERATED BY DEFAULT AS IDENTITY (START WITH 100) PRIMARY KEY,
    ordine_id bigint NOT NULL REFERENCES ordini(id),
    versione bigint NOT NULL,
    stato text NOT NULL,
    created_at timestamptz NOT NULL,
    UNIQUE (ordine_id, versione)
);

INSERT INTO clienti (id, nome, email) VALUES
    (1, 'Anna', 'anna@example.com'), (2, 'Luca', NULL), (3, 'Sara', NULL);

INSERT INTO prodotti (id, sku, nome, prezzo, disponibilita, caratteristiche) VALUES
    (7, 'TAZ-01', 'Tazza', 10, 5, '{"colore":"nero","capacita_ml":300}'),
    (8, 'LIB-02', 'Libro', 15, 3, '{"lingua":"it","pagine":240}');

INSERT INTO ordini (id, cliente_id, stato, created_at, totale, version) VALUES
    (41, 1,    'PAGATO', '2026-06-01 10:00+00', 20, 2),
    (42, 1,    'PAGATO', '2026-06-02 10:00+00', 50, 2),
    (43, 2,    'CREATO', '2026-06-02 10:00+00', 15, 1),
    (44, NULL, 'CREATO', '2026-06-03 10:00+00', 10, 1);

INSERT INTO righe_ordine (ordine_id, numero, prodotto_id, quantita, prezzo) VALUES
    (41, 1, 7, 2, 10), (42, 1, 7, 2, 10), (42, 2, 8, 2, 15),
    (43, 1, 8, 1, 15), (44, 1, 7, 1, 10);

INSERT INTO eventi (id, ordine_id, versione, stato, created_at) VALUES
    (1, 42, 1, 'CREATO', '2026-06-02 10:00+00'),
    (2, 42, 2, 'PAGATO', '2026-06-02 10:03+00');
COMMIT;
```

<a id="condiviso"></a>

#### Variante per più sessioni, Java e oggetti permanenti

Per studiare un blocco fra due transazioni occorre che entrambe raggiungano **la stessa riga della stessa tabella**. Due copie temporanee indipendenti falserebbero il risultato. Questa variante serve anche per provare le viste materializzate, i ruoli, gli indici concorrenti e l'autovacuum.

1. In un **database di esercitazione separato e vuoto**, usa una connessione nuova. Verifica database e schema con `SELECT current_database(), current_schema();`. Per l'esempio sui permessi del capitolo 17 si assume lo schema `public`.
2. Nella preparazione qui sopra sostituisci le cinque occorrenze di `CREATE TEMP TABLE` con `CREATE TABLE`. Esegui la preparazione **una sola volta**, fino a `COMMIT`. Queste tabelle restano nel database dopo la disconnessione.
3. Apri due connessioni A e B allo stesso database. In ciascuna esegui `SELECT pg_backend_pid(), count(*) FROM ordini;`. Devi vedere processi diversi e quattro ordini da entrambe le parti. Due schede dell'editor potrebbero usare la stessa connessione.
4. Segui i passaggi del capitolo 10 o 11 alternando A e B. Prima di iniziare un'altra prova chiudi le transazioni rimaste aperte con `ROLLBACK`. Questo annulla solo il lavoro ancora da confermare. Se hai confermato una modifica, ripristina i dati iniziali in un ambiente nuovo o riporta esplicitamente le righe ai valori di partenza.

Il campione è adatto a verificare la **correttezza** delle query. Quattro ordini entrano facilmente in una pagina. Per confrontare i tempi di due indici servono dati realistici in quantità e distribuzione, statistiche aggiornate e più misure.

#### 1. Chi ha speso zero?

Per ogni cliente restituisci il numero di ordini e l’importo complessivo, inclusi gli ordini ancora da pagare. Mantieni i clienti senza ordini. Prima di eseguire la query, prevedi cosa comparirà accanto a Sara.

<details>
<summary>Mostra la query e il risultato ragionato</summary>

```sql
SELECT c.nome, count(o.id) AS numero_ordini,
       coalesce(sum(o.totale), 0) AS importo
FROM clienti c LEFT JOIN ordini o ON o.cliente_id = c.id
GROUP BY c.id, c.nome
ORDER BY c.id;
```

**Anna ha 2 ordini per 70 €, Luca 1 per 15 €, Sara 0 per 0 €.** Il `LEFT JOIN` conserva Sara. Per lei produce una riga di risultato in cui `o.id` è nullo. `count(o.id)` la ignora, mentre `count(*)` darebbe 1. `coalesce` sostituisce la somma mancante con zero. L'ordine dell'ospite non appartiene a un cliente registrato.

</details>

#### 2. Da dove arrivano 50 € di troppo?

Abbina gli ordini di Anna alle loro righe. Confronta la somma dei totali d'ordine con quella degli importi di riga. Quale delle due è affidabile dopo questa unione?

<details>
<summary>Mostra la query e il risultato ragionato</summary>

```sql
SELECT sum(o.totale) AS somma_duplicata,
       sum(r.quantita * r.prezzo) AS somma_corretta
FROM ordini o
JOIN righe_ordine r ON r.ordine_id = o.id
WHERE o.cliente_id = 1;
```

**120 € contro 70 €.** L'ordine 41 appare una volta, il 42 due volte. La prima somma vale 20 + 50 + 50. La seconda vale 2 × 10 + 2 × 10 + 2 × 15. Il totale dell'ordine appartiene alla testata. Dopo l'unione bisogna sommare importi alla corretta granularità, cioè al livello delle singole righe. Il capitolo 4 mostra anche come aggregare prima di unire.

</details>

#### 3. Qual è la seconda pagina?

Ordina dal più recente, a parità di data considera più recente l'ID maggiore. La prima pagina contiene 44 e 43. Trova i successivi due ordini senza usare `OFFSET`.

<details>
<summary>Mostra la query e il risultato ragionato</summary>

```sql
SELECT id, created_at
FROM ordini
WHERE (created_at, id) < (TIMESTAMPTZ '2026-06-02 10:00:00+00', 43)
ORDER BY created_at DESC, id DESC
LIMIT 2;
```

**42, poi 41.** L'ordine 42 ha lo stesso istante del 43, ma un ID più basso. Se usassi soltanto `created_at < ultimo_istante` lo perderesti. La coppia data e ID elimina il pareggio. Impiega gli stessi criteri nel filtro e nell'ordinamento.

</details>

#### 4. Come eviti una scorta negativa?

Ci sono cinque tazze. Prova a riservarne quattro e poi altre quattro. Controlla il risultato di ogni scrittura e infine annulla la transazione.

<details>
<summary>Mostra la query e il risultato ragionato</summary>

```sql
BEGIN;
UPDATE prodotti
SET disponibilita = disponibilita - 4, version = version + 1
WHERE id = 7 AND disponibilita >= 4
RETURNING disponibilita, version;

UPDATE prodotti
SET disponibilita = disponibilita - 4, version = version + 1
WHERE id = 7 AND disponibilita >= 4
RETURNING disponibilita, version;

ROLLBACK;
SELECT disponibilita, version FROM prodotti WHERE id = 7;
```

La prima modifica restituisce **disponibilità 1 e versione 1**. La seconda non restituisce righe, perché una sola tazza non basta. Il servizio Java deve controllare quante righe ha modificato. `ROLLBACK` ripristina disponibilità 5 e versione 0. Questa prova esegue due richieste in sequenza. Per simulare richieste simultanee usa due sessioni come nel capitolo 11.

</details>

#### 5. Quanto tempo passa fra due eventi?

Per ogni evento dell'ordine 42 misura il tempo trascorso dal precedente. Perché la prima durata dovrebbe essere assente?

<details>
<summary>Mostra la query e il risultato ragionato</summary>

```sql
SELECT id, stato,
       created_at - lag(created_at) OVER (
           PARTITION BY ordine_id ORDER BY versione
       ) AS trascorso
FROM eventi
WHERE ordine_id = 42
ORDER BY versione;
```

**CREATO → NULL, PAGATO → 00:03:00.** `lag` recupera l'istante della riga precedente per lo stesso ordine. Il primo evento non ha un predecessore. Una durata pari a zero indicherebbe invece che i due eventi hanno lo stesso istante.

</details>

[↑ Torna all'indice](#indice)
