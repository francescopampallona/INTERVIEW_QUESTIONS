# Kafka — Domande per imparare e prepararsi a un colloquio

**250 domande · 25 sezioni · Solo domande, senza risposte**

**Enfasi:** ordine dei messaggi, consegna **at least once**, idempotenza e gestione degli errori.

**Contesto applicativo:** backend Java 17/21, Spring Boot 4, Spring Kafka e integrazione con MongoDB.

**Data del documento:** 5 dicembre 2026.

## Come usare il percorso

- Procedi dalle basi agli scenari di progettazione: le sezioni indicano il livello di approfondimento.
- Dedica più tempo ai 15 capitoli contrassegnati con **Priorità alta**: contengono 150 domande su affidabilità, ordine, idempotenza, errori, test e scenari.
- Per ogni domanda prepara una risposta da colloquio, un esempio concreto e, quando pertinente, un caso di guasto.
- Usa i numeri delle domande, per esempio **12.7** o **25.3**, per chiedere spiegazioni o organizzare simulazioni.

**Ambito:** il percorso è impostato su Apache Kafka 4.x e KRaft. Le domande sui gruppi e sugli offset si riferiscono ai consumer group ordinari basati su `KafkaConsumer`, salvo indicazione esplicita sulle share group. Per API, configurazioni e valori predefiniti fai riferimento alle versioni effettivamente utilizzate di broker, client e Spring.

## Indice

- [1. Fondamenti di Kafka e casi d’uso](#sezione-01)
- [2. Architettura, broker e KRaft](#sezione-02)
- [3. Topic, record, retention e compaction](#sezione-03)
- [4. Producer Java e pubblicazione dei messaggi](#sezione-04)
- [5. Replica, durabilità e conferme di scrittura](#sezione-05) — **Priorità alta**
- [6. Ordine dei messaggi: garanzie e scelta della chiave](#sezione-06) — **Priorità alta**
- [7. Consumer Java, consumer group e ciclo di poll](#sezione-07)
- [8. Offset, commit e ripartenza del consumer](#sezione-08) — **Priorità alta**
- [9. Rebalance, parallelismo e ordine degli effetti](#sezione-09) — **Priorità alta**
- [10. Semantiche di consegna e at least once](#sezione-10) — **Priorità alta**
- [11. Idempotenza del producer e retry di pubblicazione](#sezione-11) — **Priorità alta**
- [12. Idempotenza del consumer e deduplicazione applicativa](#sezione-12) — **Priorità alta**
- [13. Eventi fuori ordine, versioni, snapshot e delta](#sezione-13) — **Priorità alta**
- [14. Transazioni Kafka ed exactly once](#sezione-14) — **Priorità alta**
- [15. Kafka e database: MongoDB, inbox e outbox](#sezione-15) — **Priorità alta**
- [16. Classificazione degli errori e strategie di retry](#sezione-16) — **Priorità alta**
- [17. Retry topic, DLT e recupero dei messaggi](#sezione-17) — **Priorità alta**
- [18. Spring Kafka: listener, concurrency e acknowledgment](#sezione-18)
- [19. Spring Kafka: error handler, retry e transazioni](#sezione-19) — **Priorità alta**
- [20. Serializzazione, contratti ed evoluzione degli eventi](#sezione-20)
- [21. Prestazioni, lag e osservabilità](#sezione-21)
- [22. Sicurezza, operatività e compatibilità delle versioni](#sezione-22)
- [23. Kafka Connect, CDC e Kafka Streams](#sezione-23)
- [24. Test di concorrenza, duplicati, ordine e guasti](#sezione-24) — **Priorità alta**
- [25. Scenari di progettazione e diagnosi da colloquio](#sezione-25) — **Priorità alta**
- [Riferimenti ufficiali](#riferimenti-ufficiali)

---

<a id="sezione-01"></a>

## 1. FONDAMENTI DI KAFKA E CASI D’USO

**Livello:** Fondamenti.

### 1.1. Cos’è Apache Kafka e quali problemi cerca di risolvere?

### 1.2. Che cosa si intende per event streaming e come si distingue dalla semplice messaggistica asincrona?

### 1.3. Qual è la differenza tra un evento, un comando e un messaggio?

### 1.4. Quali sono i ruoli di producer, broker e consumer?

### 1.5. Cos’è un log append-only e perché questo modello è importante in Kafka?

### 1.6. Come si confrontano Kafka, una coda di messaggi tradizionale e un sistema publish/subscribe?

### 1.7. Quali vantaggi e costi introduce Kafka rispetto a una chiamata HTTP sincrona tra servizi?

### 1.8. Che cosa significa poter rileggere gli eventi e quali casi d’uso rende possibili?

### 1.9. Per quali applicazioni sceglieresti Kafka e in quali casi preferiresti una soluzione più semplice?

### 1.10. Come descriveresti il percorso di un evento dalla sua produzione al completamento dell’effetto di business?

---

<a id="sezione-02"></a>

## 2. ARCHITETTURA, BROKER E KRAFT

**Livello:** Fondamenti.

### 2.1. Come è organizzato un cluster Kafka e quali responsabilità ha un broker?

### 2.2. Qual è il ruolo dei controller e in cosa differisce da quello dei broker che gestiscono i dati?

### 2.3. Cos’è KRaft e quale funzione svolge il quorum dei metadati?

### 2.4. Quali differenze architetturali ci sono tra KRaft e le precedenti installazioni basate su ZooKeeper?

### 2.5. Che cosa sono il leader e le repliche follower di una partizione?

### 2.6. Un broker può ospitare contemporaneamente leader e follower di partizioni differenti?

### 2.7. Qual è la differenza tra numero di partizioni e replication factor?

### 2.8. A cosa serve `bootstrap.servers` e come scopre il client gli altri broker del cluster?

### 2.9. Perché una configurazione errata di `advertised.listeners` può impedire il collegamento anche quando il bootstrap server è raggiungibile?

### 2.10. Come distingueresti il guasto del leader di una partizione dalla perdita del quorum dei controller?

---

<a id="sezione-03"></a>

## 3. TOPIC, RECORD, RETENTION E COMPACTION

**Livello:** Fondamenti.

### 3.1. Cos’è un topic e quale funzione svolgono le sue partizioni?

### 3.2. Da quali elementi è composto un record Kafka e quali ruoli svolgono chiave, valore, header e timestamp?

### 3.3. Cos’è un offset e qual è il suo ambito di validità?

### 3.4. Come decideresti se usare un topic per tipo di evento, per dominio applicativo o per un altro criterio?

### 3.5. Quali informazioni raccoglieresti per scegliere il numero iniziale di partizioni?

### 3.6. Come funzionano la retention temporale e quella basata sullo spazio occupato?

### 3.7. Qual è la relazione tra la conservazione dei record e il commit degli offset dei consumer?

### 3.8. Qual è la differenza tra le politiche di pulizia `delete` e `compact`, e quando le combineresti?

### 3.9. Cos’è un tombstone in un topic compattato e come deve essere interpretato da un consumer?

### 3.10. Quali limiti di retention e compaction considereresti prima di promettere la ricostruzione completa di uno stato tramite replay?

---

<a id="sezione-04"></a>

## 4. PRODUCER JAVA E PUBBLICAZIONE DEI MESSAGGI

**Livello:** Fondamenti e applicazione.

### 4.1. Come costruiresti un `ProducerRecord` e quali informazioni imposteresti esplicitamente?

### 4.2. Qual è il ruolo dei serializer della chiave e del valore?

### 4.3. Qual è la differenza tra invocare `send()` e ricevere la conferma del suo completamento?

### 4.4. Quali informazioni restituisce `RecordMetadata` e come le useresti per la diagnosi?

### 4.5. Come gestiresti callback, errori asincroni e completamento delle pubblicazioni senza bloccare inutilmente il thread applicativo?

### 4.6. Come interagiscono `delivery.timeout.ms`, `request.timeout.ms` e `max.block.ms`?

### 4.7. Quale effetto hanno `batch.size`, `linger.ms` e la compressione su latenza e throughput?

### 4.8. Come gestiresti l’accumulo dei messaggi nel buffer del producer quando Kafka rallenta o diventa indisponibile?

### 4.9. Quali aspetti del ciclo di vita e della concorrenza considereresti prima di creare un producer per ogni richiesta?

### 4.10. Come useresti `flush()` e `close()` durante lo spegnimento del servizio, gestendo gli invii ancora in corso?

---

<a id="sezione-05"></a>

## 5. REPLICA, DURABILITÀ E CONFERME DI SCRITTURA

**Livello:** Applicazione. **Priorità alta.**

### 5.1. Che cosa confermano rispettivamente `acks=0`, `acks=1` e `acks=all`?

### 5.2. Che cosa sono le in-sync replicas e in quali circostanze una replica può uscire dall’ISR?

### 5.3. Come interagiscono replication factor, `min.insync.replicas` e `acks=all`?

### 5.4. Con replication factor 3 e `min.insync.replicas=2`, quando un producer con `acks=all` può continuare a scrivere?

### 5.5. Qual è la differenza tra attendere le repliche in sync e attendere tutte le repliche configurate?

### 5.6. Quale ruolo svolge l’high watermark nella visibilità e nella replica dei record?

### 5.7. Quali rischi di perdita di dati valuteresti nelle politiche di elezione di un nuovo leader?

### 5.8. Come cambia il compromesso tra disponibilità e durabilità quando imponi requisiti di replica più severi?

### 5.9. Perché la replica all’interno di un cluster non sostituisce automaticamente una strategia di ripristino dai disastri?

### 5.10. Perché la conferma del broker non dimostra che il consumer abbia completato l’effetto di business?

---

<a id="sezione-06"></a>

## 6. ORDINE DEI MESSAGGI: GARANZIE E SCELTA DELLA CHIAVE

**Livello:** Applicazione. **Priorità alta.**

### 6.1. Quale garanzia di ordinamento offre Kafka all’interno di una partizione e che cosa cambia tra partizioni diverse?

### 6.2. Come distingueresti ordine di creazione, ordine nel log, ordine di lettura e ordine di completamento dell’elaborazione?

### 6.3. Come sceglieresti la chiave per preservare l’ordine degli eventi relativi allo stesso ordine, conto o prodotto?

### 6.4. Quali assunzioni devono restare valide affinché la stessa chiave continui a raggiungere la stessa partizione?

### 6.5. Che cosa può succedere all’ordine per chiave quando aumenti il numero di partizioni di un topic?

### 6.6. Se due producer pubblicano contemporaneamente eventi della stessa entità, come collegheresti l’ordine osservato da Kafka all’ordine di business?

### 6.7. Un timestamp nel payload induce Kafka a riordinare i record secondo l’istante in cui gli eventi sono avvenuti?

### 6.8. Come gestiresti una chiave molto frequente senza perdere l’ordine richiesto dalle operazioni di business?

### 6.9. Quali garanzie di ordine puoi ottenere tra eventi distribuiti su topic differenti?

### 6.10. Quando richiederesti un ordine globale e quali costi accetteresti rispetto a un ordine per entità?

---

<a id="sezione-07"></a>

## 7. CONSUMER JAVA, CONSUMER GROUP E CICLO DI POLL

**Livello:** Fondamenti e applicazione.

### 7.1. Cos’è un consumer group e quale funzione svolge `group.id`?

### 7.2. Come vengono distribuite le partizioni tra consumer dello stesso gruppo e tra gruppi differenti?

### 7.3. Che cosa succede se un gruppo ordinario ha più consumer che partizioni disponibili?

### 7.4. Qual è la differenza tra `group.id` e `client.id`?

### 7.5. Come funziona il ciclo basato su `poll()` e quali responsabilità restano all’applicazione?

### 7.6. Qual è la differenza tra `subscribe()` e `assign()`?

### 7.7. Quali vincoli di thread safety considereresti usando `KafkaConsumer`, anche con executor o virtual thread?

### 7.8. Come distingueresti il numero di record restituiti da `poll()` dai limiti in byte del recupero dei dati?

### 7.9. Come arresteresti un consumer in modo controllato, gestendo polling, lavoro in corso e commit finale?

### 7.10. Come confronteresti i consumer group ordinari con le share group, verificando le diverse garanzie e il supporto della versione utilizzata?

---

<a id="sezione-08"></a>

## 8. OFFSET, COMMIT E RIPARTENZA DEL CONSUMER

**Livello:** Applicazione. **Priorità alta.**

### 8.1. Qual è la differenza tra la posizione corrente del consumer e la posizione confermata tramite commit?

### 8.2. Che cosa rappresenta l’offset confermato e quale valore salveresti dopo avere elaborato un record?

### 8.3. Perché un record restituito da `poll()` non può essere considerato automaticamente elaborato con successo?

### 8.4. Quali differenze ci sono tra `commitSync()` e `commitAsync()` nella gestione dell’esito e degli errori?

### 8.5. Quali rischi comporta ritentare manualmente un commit asincrono fallito dopo aver richiesto un commit più recente?

### 8.6. Come valuteresti `enable.auto.commit` quando l’elaborazione continua su thread diversi da quello del polling?

### 8.7. Quando viene utilizzato `auto.offset.reset` e come si distingue dalla posizione già salvata per un gruppo?

### 8.8. Perché gli offset osservati dal consumer possono avere intervalli e come ne terresti conto nel calcolo del progresso?

### 8.9. Se un batch contiene record di più partizioni e soltanto alcuni sono completati, quali offset puoi confermare in sicurezza?

### 8.10. Come eseguiresti un reset degli offset per un replay, evitando interferenze con i consumer attivi?

---

<a id="sezione-09"></a>

## 9. REBALANCE, PARALLELISMO E ORDINE DEGLI EFFETTI

**Livello:** Applicazione e approfondimento. **Priorità alta.**

### 9.1. Quali eventi possono provocare un rebalance e quali conseguenze può avere sul lavoro ancora in corso?

### 9.2. Come gestiresti le partizioni revocate mentre alcuni record sono ancora in elaborazione?

### 9.3. Qual è il ruolo di `max.poll.interval.ms` e come si distingue dai timeout di rilevamento della perdita di un consumer?

### 9.4. Come cambiano configurazione degli heartbeat e responsabilità di assegnazione tra i protocolli di gruppo `classic` e `consumer`?

### 9.5. Quali differenze valuteresti tra assegnazione eager, cooperative e membership statica?

### 9.6. Come parallelizzeresti l’elaborazione mantenendo l’ordine per partizione o per chiave?

### 9.7. Se il record con offset 102 termina prima del record 101 della stessa partizione, quale progresso puoi confermare?

### 9.8. Come useresti `pause()` e `resume()` per limitare il lavoro in corso continuando a gestire correttamente il consumer?

### 9.9. Come impediresti che un worker continui a produrre effetti dopo che la sua partizione è stata assegnata a un’altra istanza?

### 9.10. Quali compromessi introdurresti tra velocità di elaborazione, ordine e dimensione del lavoro da ripetere dopo un guasto?

---

<a id="sezione-10"></a>

## 10. SEMANTICHE DI CONSEGNA E AT LEAST ONCE

**Livello:** Applicazione. **Priorità alta.**

### 10.1. Qual è la differenza tra semantiche di consegna at most once, at least once ed exactly once?

### 10.2. A quale confine applicheresti una garanzia di consegna: pubblicazione, lettura, elaborazione o effetto di business?

### 10.3. Quale rischio introduci confermando l’offset prima di avere completato l’effetto di business?

### 10.4. Che cosa succede se completi l’effetto di business e il processo si interrompe prima del commit dell’offset?

### 10.5. Se si perde la risposta al commit dell’offset, quali stati sono possibili e come rendi sicura la ripartenza?

### 10.6. Quali cause di duplicazione distingueresti tra producer, broker, consumer e ripubblicazioni applicative?

### 10.7. Perché una consegna at least once richiede che gli effetti applicativi tollerino l’elaborazione ripetuta dello stesso evento?

### 10.8. Quali condizioni di retention, disponibilità e gestione degli errori devono essere soddisfatte per sostenere una garanzia at least once?

### 10.9. Se un’applicazione registra un errore nei log e conferma comunque l’offset, quale garanzia mantiene sull’effetto richiesto?

### 10.10. Come formuleresti un contratto di affidabilità misurabile che distingua eventi applicati, duplicati, scartati e ancora da recuperare?

---

<a id="sezione-11"></a>

## 11. IDEMPOTENZA DEL PRODUCER E RETRY DI PUBBLICAZIONE

**Livello:** Applicazione e approfondimento. **Priorità alta.**

### 11.1. Che cosa significa abilitare l’idempotenza del producer e quale problema risolve?

### 11.2. Quale ruolo svolgono l’identità del producer e i numeri di sequenza utilizzati dal protocollo?

### 11.3. Come interagiscono `enable.idempotence`, `retries`, `acks` e `max.in.flight.requests.per.connection`?

### 11.4. In quali condizioni i retry del producer possono modificare l’ordine dei record destinati alla stessa partizione?

### 11.5. È sempre necessario impostare `max.in.flight.requests.per.connection=1` per preservare l’ordine?

### 11.6. Qual è la differenza tra un retry interno del producer e una nuova chiamata applicativa a `send()`?

### 11.7. Quali duplicati restano possibili quando lo stesso evento logico viene pubblicato da istanze differenti?

### 11.8. Quali garanzie verificheresti dopo il riavvio del producer, distinguendo producer idempotente e producer transazionale?

### 11.9. Che cosa puoi dedurre da un timeout di pubblicazione e come decideresti se effettuare un nuovo invio applicativo?

### 11.10. Come verificheresti la configurazione effettiva di idempotenza senza affidarti ai valori predefiniti di una versione diversa?

---

<a id="sezione-12"></a>

## 12. IDEMPOTENZA DEL CONSUMER E DEDUPLICAZIONE APPLICATIVA

**Livello:** Applicazione e approfondimento. **Priorità alta.**

### 12.1. Che cosa significa rendere idempotente l’elaborazione di un evento e come si distingue dall’idempotenza del producer?

### 12.2. Perché una scrittura atomica, come un `$inc` MongoDB, può produrre effetti duplicati se lo stesso evento viene elaborato più volte?

### 12.3. Quando useresti un `eventId` di dominio e quando la combinazione topic, partizione e offset per identificare un’elaborazione?

### 12.4. Come definiresti l’ambito della chiave di idempotenza in un sistema con più tenant, sorgenti e consumer?

### 12.5. Come manterresti stabile la chiave di idempotenza durante retry, ripubblicazioni e riconsegne?

### 12.6. Come gestiresti due eventi con la stessa chiave di idempotenza ma contenuti differenti?

### 12.7. Come renderesti atomici il controllo dei duplicati, la registrazione dell’evento e l’effetto di business?

### 12.8. Per quanto tempo conserveresti le registrazioni di deduplicazione e quali conseguenze avrebbe eliminarle prima di un replay?

### 12.9. Perché una cache di identificatori mantenuta soltanto nella memoria del consumer non è sufficiente con riavvii e più istanze?

### 12.10. Come gestiresti richieste duplicate ancora in elaborazione e quali esiti restituiresti quando l’operazione originale è completata o ha un risultato incerto?

---

<a id="sezione-13"></a>

## 13. EVENTI FUORI ORDINE, VERSIONI, SNAPSHOT E DELTA

**Livello:** Approfondimento. **Priorità alta.**

### 13.1. Come riconosceresti un evento arrivato in ritardo rispetto allo stato già applicato?

### 13.2. Quando useresti un timestamp e quando una sequenza per entità per stabilire quale aggiornamento è più recente?

### 13.3. Qual è la differenza tra `eventId`, sequenza dell’evento, versione per optimistic locking e versione dello schema?

### 13.4. Come applicheresti uno snapshot completo soltanto se la sua revisione è successiva a quella già memorizzata?

### 13.5. Perché scartare un evento incrementale arrivato tardi può produrre uno stato errato anche se la revisione salvata è la più alta?

### 13.6. Come gestiresti una dipendenza mancante tra eventi, distinguendo sequenze monotone, sequenze contigue e predecessori espliciti?

### 13.7. Quando potresti applicare delta fuori ordine e quali vincoli di business renderebbero insufficiente la loro commutatività?

### 13.8. Come gestiresti la stessa revisione con payload differenti e il riavvio di una sorgente che azzera la propria sequenza?

### 13.9. Quale problema può causare un aggiornamento MongoDB con filtro sulla revisione e `upsert: true` quando esiste già una revisione maggiore?

### 13.10. Come impediresti a un evento vecchio di ricreare un’entità cancellata o di sovrascrivere una proiezione ricostruita?

---

<a id="sezione-14"></a>

## 14. TRANSAZIONI KAFKA ED EXACTLY ONCE

**Livello:** Approfondimento. **Priorità alta.**

### 14.1. Quali scritture e offset possono essere inclusi nella stessa transazione Kafka?

### 14.2. In quali condizioni un flusso di lettura, elaborazione e scrittura tra topic può offrire semantica exactly once?

### 14.3. Perché il codice di elaborazione può essere eseguito più volte anche quando il flusso utilizza le transazioni Kafka?

### 14.4. Qual è la differenza tra `read_committed` e `read_uncommitted` per un consumer che legge record transazionali?

### 14.5. Come possono influire transazioni aperte o abortite sui record osservabili e sull’avanzamento della lettura?

### 14.6. Quali ruoli distinti svolgono `transactional.id`, identificatore del producer e `group.id`?

### 14.7. Cos’è il producer fencing e quale problema risolve quando una vecchia istanza continua a funzionare?

### 14.8. A cosa serve `sendOffsetsToTransaction()` e come lo inseriresti nel ciclo di elaborazione?

### 14.9. Le transazioni Kafka comprendono automaticamente una scrittura MongoDB, un pagamento HTTP o l’invio di un’email?

### 14.10. Quando sceglieresti una pipeline Kafka transazionale e quando una consegna at least once con consumer idempotente?

---

<a id="sezione-15"></a>

## 15. KAFKA E DATABASE: MONGODB, INBOX E OUTBOX

**Livello:** Approfondimento. **Priorità alta.**

### 15.1. Quali stati incoerenti possono verificarsi aggiornando un database e pubblicando un evento Kafka con due operazioni separate?

### 15.2. Come modelleresti una collection inbox con un indice unique per riconoscere gli eventi già elaborati?

### 15.3. Come renderesti atomiche la registrazione nell’inbox e la modifica dello stato di business in MongoDB?

### 15.4. Come gestiresti una riconsegna dopo il commit MongoDB ma prima del commit dell’offset Kafka?

### 15.5. Come modelleresti una transactional outbox e quali informazioni conserveresti insieme al messaggio da pubblicare?

### 15.6. Che cosa può accadere se il publisher dell’outbox invia un evento a Kafka e si interrompe prima di registrare l’avvenuta pubblicazione?

### 15.7. Quali vantaggi e compromessi valuteresti tra polling dell’outbox e pubblicazione tramite CDC o change stream?

### 15.8. Come manterresti l’ordine degli eventi della stessa entità quando più worker pubblicano dalla stessa outbox?

### 15.9. La sincronizzazione tra un transaction manager del database e `KafkaTransactionManager` elimina tutte le possibilità di commit parziale?

### 15.10. Come gestiresti un servizio esterno quando la richiesta potrebbe essere riuscita, ma la risposta è andata persa?

---

<a id="sezione-16"></a>

## 16. CLASSIFICAZIONE DEGLI ERRORI E STRATEGIE DI RETRY

**Livello:** Applicazione. **Priorità alta.**

### 16.1. Come distingueresti un errore transitorio, un errore permanente e un rifiuto previsto dalle regole di business?

### 16.2. Quali differenze ci sono tra errori di serializzazione, deserializzazione ed elaborazione applicativa?

### 16.3. Cos’è un poison pill e quali conseguenze può avere sul consumo dei messaggi?

### 16.4. Quando ritenteresti un’operazione fallita e quando la considereresti definitivamente non elaborabile?

### 16.5. Come classificheresti le eccezioni ritentabili, considerando cause annidate ed errori dei servizi esterni?

### 16.6. Quando useresti un intervallo fisso, un backoff esponenziale e un ritardo con jitter?

### 16.7. Come definiresti un limite complessivo di tentativi e tempo per evitare retry infiniti?

### 16.8. Quali problemi possono nascere sovrapponendo retry HTTP, retry del producer, retry del listener e retry del database?

### 16.9. Come eviteresti che un retry lungo comprometta il rispetto di `max.poll.interval.ms`?

### 16.10. Come useresti backpressure, circuit breaker e sospensione del consumo durante un’indisponibilità prolungata di una dipendenza?

---

<a id="sezione-17"></a>

## 17. RETRY TOPIC, DLT E RECUPERO DEI MESSAGGI

**Livello:** Applicazione e approfondimento. **Priorità alta.**

### 17.1. Qual è la differenza tra un retry bloccante sul flusso originale e un retry che inoltra il messaggio a un topic separato?

### 17.2. Se un evento passa a un retry topic mentre il successivo viene elaborato dal topic originale, quali conseguenze possono esserci sull’ordine di business?

### 17.3. Come progetteresti il recupero degli errori preservando l’ordine per un’entità e consentendo alle altre di progredire?

### 17.4. A cosa serve una dead letter topic e in cosa differisce da un normale retry topic?

### 17.5. Quali dati e header conserveresti nella DLT per diagnosticare l’errore e riprocessare il messaggio?

### 17.6. Quali vincoli considereresti per conservare in DLT la stessa partizione del record originale?

### 17.7. Che cosa dovrebbe accadere se la pubblicazione in DLT fallisse, e quando sarebbe sicuro avanzare l’offset originale?

### 17.8. Come gestiresti il fallimento del consumer della DLT senza creare un ciclo infinito di ripubblicazioni?

### 17.9. Come riprocesseresti una DLT preservando gli identificatori di evento e gestendo duplicati e possibili inversioni nell’ordine?

### 17.10. Quali metriche, allarmi, tempi di conservazione e responsabilità operative assegneresti a una DLT?

---

<a id="sezione-18"></a>

## 18. SPRING KAFKA: LISTENER, CONCURRENCY E ACKNOWLEDGMENT

**Livello:** Applicazione Java e Spring.

### 18.1. Quali responsabilità hanno `KafkaTemplate`, `@KafkaListener`, la container factory e il listener container?

### 18.2. Come gestiresti gli errori asincroni restituiti da `KafkaTemplate.send()`?

### 18.3. Come configureresti topic, chiave del messaggio e `group.id` in un’applicazione Spring Boot?

### 18.4. Quali differenze considereresti tra un record listener e un batch listener?

### 18.5. Come interagiscono `concurrency`, numero di istanze applicative e numero di partizioni?

### 18.6. Come funzionano gli `AckMode` `RECORD`, `BATCH`, `MANUAL` e `MANUAL_IMMEDIATE`?

### 18.7. Qual è la relazione tra `enable.auto.commit` del client Kafka e la gestione degli offset effettuata dal container Spring?

### 18.8. In quali condizioni `acknowledge()` coincide con il commit effettivo dell’offset, considerando thread di esecuzione e transazioni?

### 18.9. Quali conseguenze può avere `asyncAcks` sull’ordine degli acknowledgment, sulla pausa del consumo e sulle riconsegne?

### 18.10. Come organizzeresti un listener che delega lavoro asincrono senza perdere il controllo degli offset, degli errori e dell’ordine?

---

<a id="sezione-19"></a>

## 19. SPRING KAFKA: ERROR HANDLER, RETRY E TRANSAZIONI

**Livello:** Applicazione e approfondimento. **Priorità alta.**

### 19.1. Qual è la differenza tra un `KafkaListenerErrorHandler` e un `CommonErrorHandler` del container?

### 19.2. Come configureresti `DefaultErrorHandler` e `BackOff`, distinguendo il primo tentativo dai successivi retry?

### 19.3. Come collegheresti `DeadLetterPublishingRecoverer` alla strategia di recupero, verificando il risultato della pubblicazione?

### 19.4. A cosa serve `ErrorHandlingDeserializer` e come distingueresti una deserializzazione fallita da un normale valore `null`?

### 19.5. Come useresti `BatchListenerFailedException` e come cambierebbe il recupero quando non è identificabile il record fallito?

### 19.6. Quali topic e listener vengono creati o configurati con `@RetryableTopic`?

### 19.7. Quali limitazioni dei retry non bloccanti verificheresti prima di combinarli con batch listener o transazioni del container?

### 19.8. Quale ruolo svolge `DefaultAfterRollbackProcessor` e che cosa succede se un error handler assorbe un’eccezione che dovrebbe provocare rollback?

### 19.9. Come configureresti `KafkaTransactionManager`, `transactionIdPrefix` e pubblicazioni del listener in un’applicazione con più istanze?

### 19.10. Come progetteresti il recupero transazionale che pubblica un record in DLT e registra il relativo offset, gestendo gli errori di commit?

---

<a id="sezione-20"></a>

## 20. SERIALIZZAZIONE, CONTRATTI ED EVOLUZIONE DEGLI EVENTI

**Livello:** Applicazione.

### 20.1. Quali criteri useresti per scegliere tra JSON, Avro e Protobuf?

### 20.2. Quali campi inseriresti nell’envelope di un evento per identità, versione, sorgente, tempo e tracciamento?

### 20.3. Qual è il ruolo di uno schema registry e come si distingue dalla memorizzazione dei dati nel topic?

### 20.4. Che cosa significano compatibilità backward, forward e full degli schemi?

### 20.5. Come aggiungeresti un campo obbligatorio mantenendo compatibili producer e consumer durante un rolling deployment?

### 20.6. Come gestiresti campi assenti, valori `null`, valori di default e nuovi valori di un’enumerazione?

### 20.7. Quali problemi può causare modificare la rappresentazione serializzata della chiave di partizionamento?

### 20.8. Perché valuteresti con cautela la pubblicazione diretta delle entity Java usate dalla persistenza?

### 20.9. Come distingueresti una modifica del formato dell’evento da una modifica del suo significato di business?

### 20.10. Come verificheresti che un consumer aggiornato possa ancora elaborare eventi storici durante un replay?

---

<a id="sezione-21"></a>

## 21. PRESTAZIONI, LAG E OSSERVABILITÀ

**Livello:** Applicazione e approfondimento.

### 21.1. Cos’è il consumer lag e come si distingue dalla latenza con cui un evento produce il proprio effetto di business?

### 21.2. Quali metriche raccoglieresti separatamente su producer, broker, consumer e servizi dipendenti?

### 21.3. Come distingueresti un aumento del lag causato da pochi consumer da uno causato da una singola partizione molto trafficata?

### 21.4. Come valuteresti se aumentare il numero di partizioni, la concurrency o il numero di istanze?

### 21.5. Come individueresti un collo di bottiglia tra CPU, serializzazione, rete, disco e database?

### 21.6. Quali rischi introduce aumentare `max.poll.records` quando l’elaborazione dei record è lenta o variabile?

### 21.7. Come misureresti separatamente throughput, latenza media e latenze elevate come p95 e p99?

### 21.8. Quali indicatori useresti per individuare una tempesta di retry, rebalance frequenti o crescita anomala delle DLT?

### 21.9. Come correleresti log e tracce di una richiesta HTTP con gli eventi Kafka e le scritture MongoDB che ne derivano?

### 21.10. Come distingueresti metriche di record ricevuti, tentativi di elaborazione ed effetti di business realmente applicati?

---

<a id="sezione-22"></a>

## 22. SICUREZZA, OPERATIVITÀ E COMPATIBILITÀ DELLE VERSIONI

**Livello:** Approfondimento.

### 22.1. Come distingueresti cifratura TLS, autenticazione SASL e autorizzazione tramite ACL?

### 22.2. Quali permessi minimi assegneresti a producer, consumer, publisher dell’outbox e strumenti di riprocessamento?

### 22.3. Come proteggeresti credenziali e informazioni sensibili presenti nei messaggi, negli header e nelle DLT?

### 22.4. Come useresti quote e limiti per contenere l’impatto di un client che produce troppo traffico?

### 22.5. Quali controlli eseguiresti prima di modificare retention, partizioni o configurazioni di un topic in produzione?

### 22.6. Come progetteresti un arresto o un rolling deployment evitando perdite di lavoro e riconsegne non gestite?

### 22.7. Come valuteresti la compatibilità tra broker Kafka, `kafka-clients`, Spring Kafka, Spring Boot e JDK?

### 22.8. Come controlleresti le versioni realmente risolte dal build e gli override delle dipendenze gestite da Spring Boot?

### 22.9. Quali procedure di ripristino e limiti di perdita dei dati e tempi di recupero definiresti per il servizio?

### 22.10. Come verificheresti che le impostazioni di un ambiente locale rappresentino le garanzie richieste in produzione?

---

<a id="sezione-23"></a>

## 23. KAFKA CONNECT, CDC E KAFKA STREAMS

**Livello:** Estensione del percorso.

### 23.1. Cos’è Kafka Connect e quando lo useresti al posto di un producer o consumer scritto su misura?

### 23.2. Qual è la differenza tra source connector e sink connector?

### 23.3. Quali ruoli svolgono connector, task e worker nella distribuzione del lavoro?

### 23.4. Come valuteresti le garanzie di consegna di un connector rispetto a quelle del sistema sorgente o di destinazione?

### 23.5. Cos’è il change data capture e come lo useresti per pubblicare un’outbox?

### 23.6. Come gestiresti il passaggio da uno snapshot iniziale del database al flusso delle modifiche successive?

### 23.7. Cos’è Kafka Streams e quando lo preferiresti a un semplice consumer che aggiorna un database?

### 23.8. Qual è la differenza tra `KStream` e `KTable`?

### 23.9. Come vengono mantenuti e ricostruiti gli state store e quale ruolo svolgono i changelog topic?

### 23.10. Come influenzano event time, processing time, finestre e grace period il trattamento degli eventi arrivati in ritardo?

---

<a id="sezione-24"></a>

## 24. TEST DI CONCORRENZA, DUPLICATI, ORDINE E GUASTI

**Livello:** Applicazione e approfondimento. **Priorità alta.**

### 24.1. Quali aspetti testeresti con test unitari e quali con un broker reale tramite Embedded Kafka o Testcontainers?

### 24.2. Come dimostreresti che cento elaborazioni concorrenti dello stesso evento producono un solo effetto di business?

### 24.3. Come simuleresti un arresto dopo il commit del database e prima del commit dell’offset?

### 24.4. Come testeresti la perdita della risposta di un invio già accettato dal broker, distinguendola da un invio mai ricevuto?

### 24.5. Quali asserzioni useresti consegnando snapshot nelle revisioni 12, 10 e 11, e come cambierebbe il test per delta dipendenti?

### 24.6. Come testeresti un rebalance durante un’elaborazione lenta, verificando lavoro in corso, offset e riconsegne?

### 24.7. Come testeresti il numero di tentativi, i backoff e gli errori di deserializzazione senza basarti soltanto su `Thread.sleep()`?

### 24.8. Come simuleresti il fallimento dell’invio in DLT per verificare che l’offset originale non venga avanzato prematuramente?

### 24.9. Come distingueresti nei test un errore transitorio di transazione MongoDB da un esito incerto del commit, includendo il successivo replay?

### 24.10. Quali scenari puoi verificare con un solo broker e un replica set MongoDB a nodo singolo, e quali richiedono più nodi per provare realmente il failover?

---

<a id="sezione-25"></a>

## 25. SCENARI DI PROGETTAZIONE E DIAGNOSI DA COLLOQUIO

**Livello:** Scenari da colloquio. **Priorità alta.**

### 25.1. Devi gestire ordini e disponibilità di magazzino con eventi duplicati e concorrenti: quali chiavi, partizioni e controlli useresti per evitare decrementi doppi e disponibilità negative?

### 25.2. Un sistema di pagamenti riceve due volte lo stesso evento e il servizio di pagamento può rispondere con timeout: come progetteresti idempotenza e riconciliazione dell’esito?

### 25.3. Un ordine riceve gli eventi Creato, Pagato e Spedito, ma il pagamento viene inoltrato a un retry topic: come impediresti una transizione di business non valida?

### 25.4. Dopo aver aumentato le partizioni, gli aggiornamenti di alcuni clienti sembrano fuori ordine: quali ipotesi e dati controlleresti?

### 25.5. Un consumer delega a un executor, il record 102 termina prima del 101 e il processo si arresta: come analizzeresti gli offset e gli effetti potenzialmente persi o duplicati?

### 25.6. Una dipendenza esterna resta indisponibile per un’ora e la DLT cresce: come sceglieresti tra sospensione, retry, quarantena e recupero successivo?

### 25.7. Devi ricostruire una proiezione da trenta giorni di eventi senza inviare nuovamente email o pagamenti: come organizzeresti replay, deduplicazione e isolamento degli effetti?

### 25.8. Il TTL ha eliminato vecchie registrazioni di deduplicazione e un operatore ripubblica eventi storici: come valuteresti il rischio e recupereresti la coerenza?

### 25.9. Un team afferma che `enable.idempotence=true` e `@Transactional` garantiscono exactly once anche su MongoDB: quali domande e verifiche useresti per valutare l’affermazione?

### 25.10. Come progetteresti e presenteresti un flusso completo HTTP → database e outbox → Kafka → consumer e inbox, indicando ordine, commit, guasti, retry e metriche?

---

<a id="riferimenti-ufficiali"></a>

## Riferimenti ufficiali

Documentazione per studiare gli argomenti e verificare le risposte. I collegamenti Apache Kafka puntano alla documentazione 4.4; quelli Spring puntano al manuale corrente. Per un progetto specifico seleziona la release effettivamente in uso.

- [Apache Kafka — Progettazione, replica e semantiche di consegna](https://kafka.apache.org/44/design/design/)
- [Apache Kafka — Configurazione del producer](https://kafka.apache.org/44/configuration/producer-configs/)
- [Apache Kafka — Configurazione dei consumer](https://kafka.apache.org/44/configuration/consumer-configs/)
- [Apache Kafka — Configurazione dei topic](https://kafka.apache.org/44/configuration/topic-configs/)
- [Apache Kafka — API Java di KafkaConsumer](https://kafka.apache.org/44/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)
- [Apache Kafka — KRaft](https://kafka.apache.org/44/operations/kraft/)
- [Apache Kafka Connect — Connector, task e integrazione con altri sistemi](https://kafka.apache.org/44/kafka-connect/connector-development-guide/)
- [Apache Kafka Streams — Concetti fondamentali, tempo e stato](https://kafka.apache.org/44/streams/core-concepts/)
- [Spring Kafka — Listener container, concurrency e acknowledgment](https://docs.spring.io/spring-kafka/reference/kafka/receiving-messages/message-listener-container.html)
- [Spring Kafka — Gestione delle eccezioni](https://docs.spring.io/spring-kafka/reference/kafka/annotation-error-handling.html)
- [Spring Kafka — Retry non bloccanti](https://docs.spring.io/spring-kafka/reference/retrytopic.html)
- [Spring Kafka — Funzionamento dei retry topic](https://docs.spring.io/spring-kafka/reference/retrytopic/how-the-pattern-works.html)
- [Spring Kafka — Strategie DLT](https://docs.spring.io/spring-kafka/reference/retrytopic/dlt-strategies.html)
- [Spring Kafka — Transazioni](https://docs.spring.io/spring-kafka/reference/kafka/transactions.html)
- [Spring Kafka — Exactly Once Semantics](https://docs.spring.io/spring-kafka/reference/kafka/exactly-once.html)
- [Spring Kafka — Serializzazione e deserializzazione](https://docs.spring.io/spring-kafka/reference/kafka/serdes.html)
- [Spring Kafka — Test delle applicazioni](https://docs.spring.io/spring-kafka/reference/testing.html)
- [MongoDB 7.0 — Atomicità e transazioni](https://www.mongodb.com/docs/v7.0/core/write-operations-atomicity/)
- [MongoDB 7.0 — Gestione applicativa delle transazioni](https://www.mongodb.com/docs/v7.0/core/transactions-in-applications/)
- [MongoDB 7.0 — Indici TTL](https://www.mongodb.com/docs/v7.0/core/index-ttl/)
- [AWS — Transactional outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)

