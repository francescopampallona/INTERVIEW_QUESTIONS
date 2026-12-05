# Kafka — Domande essenziali da colloquio

## 1. Fondamenti di Kafka

1. Cos'è Apache Kafka, come funziona l'event streaming e quando lo useresti al posto di una chiamata HTTP o di una coda tradizionale?

2. Come è organizzato un cluster Kafka in architettura KRaft e quali ruoli svolgono producer, consumer, broker e controller?

3. Cosa sono topic, partizioni, record, chiavi e offset, e come si collegano al modello di log append-only?

4. Come funzionano leader, follower, replication factor e ISR, e in che modo `acks` e `min.insync.replicas` influenzano durabilità e disponibilità?

5. Cos'è un consumer group, come vengono assegnate le partizioni ai suoi consumer, quale limite pongono al parallelismo e cosa succede durante un rebalance?

6. Come funzionano retention, log compaction e tombstone, e quale relazione c'è tra conservazione dei record, commit degli offset e possibilità di rileggere gli eventi?

## 2. Ordine dei messaggi

7. Quali garanzie di ordine offre Kafka, come sceglieresti la chiave per gli eventi della stessa entità e cosa può cambiare aumentando il numero di partizioni?

8. Come interagiscono retry del producer, `enable.idempotence` e `max.in.flight.requests.per.connection` rispetto a ordine e duplicati, e quali duplicati applicativi rimangono possibili?

9. Come gestiresti più consumer e thread di elaborazione preservando l'ordine degli effetti di business, anche durante un rebalance?

10. Come gestiresti eventi fuori ordine usando timestamp o numeri di sequenza, e cosa cambia tra eventi con snapshot completi ed eventi con modifiche incrementali?

## 3. Consegna at least once e commit degli offset

11. Qual è la differenza tra at most once, at least once ed exactly once, e quali conseguenze hanno su perdita e duplicazione degli effetti di business?

12. Qual è la differenza tra posizione del consumer dopo `poll()` e offset confermato, come funzionano commit automatico e manuale e quando interviene `auto.offset.reset`?

13. In quale ordine eseguiresti la modifica del database e il commit dell'offset per ottenere at least once, e cosa succede se il consumer si arresta tra le due operazioni?

14. Se i record con offset 100 e 102 della stessa partizione sono stati elaborati, ma il 101 è ancora in corso, quale offset puoi confermare in sicurezza e perché?

15. Che cosa rendono atomico le transazioni Kafka, a cosa serve `read_committed` e quali garanzie aggiuntive servono quando il consumer modifica MongoDB?

## 4. Idempotenza e coerenza con il database

16. Cosa significa rendere idempotente un consumer e come useresti un `eventId` stabile e un vincolo unique per riconoscere gli eventi già elaborati?

17. Come renderesti atomiche la registrazione di un evento elaborato e la modifica dello stato di business in MongoDB tramite il pattern Inbox, e per quanto tempo conserveresti le informazioni di deduplicazione?

18. Come risolveresti il problema di aggiornare MongoDB e pubblicare un evento su Kafka con il pattern Transactional Outbox, e come gestiresti eventuali pubblicazioni duplicate?

19. Come progetteresti un consumer che decrementa la disponibilità di magazzino senza applicare due volte lo stesso evento e senza permettere quantità negative in presenza di concorrenza?

## 5. Gestione degli errori

20. Come distingueresti errori transitori, permanenti, di deserializzazione e rifiuti di business, e come gestiresti un messaggio che fallisce a ogni tentativo?

21. Come sceglieresti tra retry bloccanti e retry topic, definendo tentativi e backoff e valutando le conseguenze sull'ordine dei messaggi e su `max.poll.interval.ms`?

22. Quando useresti una Dead Letter Topic (DLT), cosa faresti se la pubblicazione in DLT fallisse e come riprocesseresti i messaggi evitando duplicati ed effetti fuori ordine?

23. Come realizzeresti con `KafkaTemplate` e `@KafkaListener` un producer e un consumer Spring Kafka, configurando gestione degli errori di invio, acknowledgment, retry e DLT?

24. Come testeresti e monitoreresti duplicati, eventi fuori ordine, crash prima del commit, rebalance e fallimenti della DLT, e quali informazioni ricaveresti dal consumer lag?
