# The Sound of Data

## Analisi delle caratteristiche audio e dei generi musicali

Il progetto analizza come i brani possano essere raggruppati sulla base delle loro caratteristiche audio.

La domanda di ricerca è:

> **È possibile individuare gruppi di brani musicalmente simili utilizzando esclusivamente le loro caratteristiche audio, senza conoscere in anticipo il genere musicale?**

Per rispondere, esploriamo le caratteristiche audio del dataset, raggruppiamo i generi in famiglie sulla base dei loro profili e applichiamo K-Means ai singoli brani. Confrontiamo poi i risultati con le etichette di genere originali.

Le feature audio sono descrittori calcolati da Spotify. L’analisi confronta i gruppi costruiti con queste variabili e le etichette presenti nel dataset; non misura direttamente i processi percettivi o cognitivi degli ascoltatori.

---

# 2. Caricamento del dataset

## 2.1 Fonte e acquisizione dei dati

Abbiamo utilizzato lo [Spotify Tracks Dataset disponibile su Kaggle](https://www.kaggle.com/datasets/saichaitanyareddyai/spotify-tracks-dataset-audio-features).

Il dataset è stato scaricato nell’ambiente Google Colab tramite la libreria `kagglehub`. Il file analizzato è `spotify-tracks-dataset-detailed.csv`, caricato con Pandas.

## 2.2 Dimensioni e pulizia iniziale

Il dataset iniziale contiene **114.000 righe e 20 colonne**. Abbiamo verificato la presenza di record completamente identici e rimosso le 450 copie duplicate. Il dataset risultante contiene **113.550 righe**.

È importante distinguere i duplicati esatti dai brani associati a generi diversi: uno stesso `track_id` può comparire più volte perché ha più etichette musicali. Queste associazioni sono state conservate.

Dopo la pulizia abbiamo individuato:

- **89.741 brani distinti**;
- **73.442 brani associati a un solo genere**;
- **16.299 brani associati a più generi**;
- **114 generi musicali**.

Circa il 18,2% dei brani distinti risulta associato a più di un genere.

### Cosa abbiamo capito

Il genere non costituisce sempre un’etichetta univoca: uno stesso brano può appartenere a più categorie. Per questo motivo, nelle analisi dei singoli brani consideriamo una sola osservazione per `track_id`, mentre nelle analisi delle etichette conserviamo le associazioni brano-genere distinte.

---

# 3. Panoramica e preparazione dei dati

## 3.1 Caratteristiche utilizzate

Per descrivere i brani abbiamo selezionato nove caratteristiche audio:

| Variabile | Descrizione |
|---|---|
| `danceability` | Stima quanto il brano sia adatto al ballo |
| `energy` | Misura il livello di intensità percepita |
| `valence` | Rappresenta la positività emotiva percepita |
| `acousticness` | Stima quanto il brano abbia caratteristiche acustiche |
| `instrumentalness` | Stima la probabilità che il brano sia strumentale |
| `speechiness` | Stima la presenza di contenuti vocali parlati |
| `tempo` | Velocità del brano, in BPM |
| `loudness` | Intensità sonora complessiva, in decibel |
| `liveness` | Stima la probabilità che la registrazione sia dal vivo |

Identificativi, artisti, album, popolarità e genere non sono stati usati come input del clustering. Tonalità, modo e metrica richiederebbero una codifica specifica; non sono inclusi nelle nove variabili selezionate.

## 3.2 Pulizia, aggregazione e standardizzazione

Le caratteristiche audio sono state convertite in formato numerico; eventuali valori infiniti sono stati trattati come mancanti e i brani privi di feature utilizzabili sono stati esclusi.

Per ogni `track_id` è stata calcolata la mediana delle caratteristiche audio disponibili. Il controllo dei dati non ha rilevato brani con valori audio discordanti tra le righe associate allo stesso identificativo.

La matrice destinata al clustering comprende **89.741 brani e nove caratteristiche**. Le feature sono state standardizzate con lo Z-score, così che le variabili espresse in scale differenti possano contribuire al calcolo delle distanze.

### Cosa abbiamo capito

La standardizzazione è necessaria perché K-Means usa distanze euclidee. Senza di essa, le variabili con valori numericamente più ampi, come tempo e loudness, potrebbero influenzare maggiormente il risultato rispetto alle feature comprese tra 0 e 1.

---

# 4. Analisi esplorativa

## 4.1 Distribuzione delle caratteristiche e correlazioni

Le distribuzioni delle nove feature mostrano andamenti diversi. Per esempio, molti brani hanno valori bassi di `instrumentalness` e `speechiness`, mentre `tempo` e `valence` sono distribuiti su intervalli più ampi.

La matrice di correlazione evidenzia alcune relazioni:

- `energy` e `loudness`: **+0,76**;
- `energy` e `acousticness`: **−0,73**;
- `acousticness` e `loudness`: **−0,58**;
- `danceability` e `valence`: **+0,49**.

I box plot di alcune caratteristiche mostrano mediane diverse tra generi, ma anche sovrapposizioni tra molte distribuzioni.

### Cosa abbiamo capito

Alcune caratteristiche audio variano insieme e non descrivono sempre aspetti indipendenti. Inoltre, una singola feature non basta a distinguere in modo netto molti generi: per questo le analisi successive considerano più variabili contemporaneamente.

---

# 5. Raggruppamento dei generi in famiglie

In questa analisi l’unità osservata è il **genere**, non il singolo brano. Per ciascuno dei 114 generi abbiamo calcolato il profilo mediano delle nove caratteristiche audio e poi standardizzato i profili.

Abbiamo applicato un clustering gerarchico agglomerativo con metodo Ward e distanza euclidea. Per la scelta del numero di famiglie, gli indicatori hanno suggerito soluzioni diverse:

| Indicatore | Soluzione migliore | Valore |
|---|---:|---:|
| Silhouette Score | K = 3 | 0,5382 |
| Calinski-Harabasz | K = 20 | 45,0601 |
| Davies-Bouldin | K = 3 | 0,4140 |

Abbiamo scelto **K = 10** per esaminare una suddivisione più dettagliata. È una scelta esplorativa: non coincide con la soluzione migliore secondo tutti gli indicatori.

Tra le famiglie osservate, una riunisce generi come `sleep`, `ambient`, `piano`, `new-age` e `classical`; un’altra comprende `pagode`, `samba` e `sertanejo`. Il genere `comedy` forma una famiglia autonoma. Un gruppo più ampio contiene 42 generi.

### Cosa abbiamo capito

Generi diversi possono avere profili audio simili ed essere raggruppati insieme. Le famiglie ottenute descrivono somiglianze nelle feature selezionate; non sono nuove classificazioni ufficiali dei generi musicali.

---

# 6. Clustering non supervisionato dei brani

Per il clustering dei singoli brani abbiamo usato K-Means con le nove feature standardizzate, senza includere `track_genre` tra gli input. Abbiamo confrontato i valori di K da 2 a 10 usando l’Elbow Method e il Silhouette Score.

L’Elbow Method suggerisce un possibile gomito intorno a K = 7. Il Silhouette Score più alto si ottiene invece con K = 2:

| K | Silhouette Score |
|---:|---:|
| 2 | 0,2628 |
| 3 | 0,1631 |
| 4 | 0,1704 |
| 5 | 0,1773 |
| 6 | 0,1887 |
| 7 | 0,1947 |
| 8 | 0,1744 |
| 9 | 0,1800 |
| 10 | 0,1671 |

Abbiamo mantenuto **K = 7** per poter descrivere gruppi più granulari, pur riconoscendo che K = 2 ottiene un punteggio silhouette superiore. Per il calcolo della silhouette è stato usato un campione di 10.000 brani con seme casuale fisso.

### Dimensione dei cluster con K = 7

| Cluster | Numero di brani | Percentuale |
|---:|---:|---:|
| 0 | 18.119 | 20,19% |
| 1 | 20.204 | 22,51% |
| 2 | 27.507 | 30,65% |
| 3 | 6.206 | 6,92% |
| 4 | 6.551 | 7,30% |
| 5 | 1.045 | 1,16% |
| 6 | 10.109 | 11,26% |

Il cluster 2 è il più numeroso; il cluster 5 è il più piccolo.

### Cosa abbiamo capito

K = 7 permette di distinguere profili più specifici, ma la silhouette relativamente contenuta indica che i gruppi non sono nettamente separati nello spazio delle feature. La scelta di K = 7 va quindi interpretata come un compromesso esplorativo tra dettaglio e separazione statistica.

---

# 7. Interpretazione dei risultati

## 7.1 Visualizzazione tramite PCA

Abbiamo usato la PCA per rappresentare in due dimensioni i brani e i cluster. Le prime due componenti spiegano complessivamente il **47,99% della varianza**: il 32,1% la prima componente e il 15,9% la seconda.

Nel grafico alcuni gruppi appaiono più riconoscibili, mentre altri si sovrappongono.

### Cosa abbiamo capito

La PCA consente di visualizzare la struttura generale dei dati, ma mostra soltanto una parte della loro variabilità. Le sovrapposizioni nel grafico non dimostrano da sole che i cluster siano indistinguibili nello spazio originale.

## 7.2 Profili audio dei cluster

I profili medi standardizzati mostrano combinazioni diverse delle feature:

- Il **cluster 1** presenta valori relativamente elevati di `energy`, `tempo` e `loudness`.
- Il **cluster 2** si distingue per valori elevati di `danceability` e `valence`.
- Il **cluster 3** presenta valori elevati di `liveness`.
- Il **cluster 4** ha valori bassi di `danceability`, `energy` e `valence`, e valori elevati di `acousticness` e `instrumentalness`.
- Il **cluster 5** si distingue per `speechiness` elevata ed è il più piccolo.
- Il **cluster 6** presenta valori elevati di `instrumentalness`.

I numeri dei cluster sono identificativi arbitrari, non nomi di categorie musicali.

### Cosa abbiamo capito

I cluster sono descrivibili attraverso combinazioni di caratteristiche audio, ma queste descrizioni non equivalgono a generi musicali. Anche le dimensioni dei gruppi variano: il cluster 5 rappresenta solo l’1,16% dei brani, mentre il cluster 2 ne contiene il 30,65%.

## 7.3 Confronto tra cluster e generi originali

Il confronto usa le associazioni originali tra `track_id` e `track_genre`. Alcuni esempi tra le associazioni più frequenti nei cluster sono:

- Nel **cluster 1**, `metalcore` rappresenta il 3,18%.
- Nel **cluster 2**, `reggaeton` rappresenta il 2,41%.
- Nel **cluster 3**, `pagode` rappresenta il 6,57%.
- Nel **cluster 4**, `new-age` rappresenta il 10,76%.
- Nel **cluster 5**, `comedy` rappresenta il 75,16%.
- Nel **cluster 6**, `minimal-techno` rappresenta il 7,46%.

Le percentuali sono quote di associazioni brano-genere nel cluster. Poiché alcuni brani hanno più etichette, non corrispondono alla percentuale di brani che appartiene esclusivamente a un genere.

### Cosa abbiamo capito

Alcuni cluster presentano concentrazioni di generi affini, mentre altri raccolgono etichette diverse. I cluster non riproducono quindi una corrispondenza uno-a-uno con i generi originali.

## 7.4 Verifiche aggiuntive

### Distribuzione dei generi tra i cluster

La distribuzione varia sensibilmente tra generi. Per esempio, `reggaeton` ha l’88,00% delle proprie associazioni nel cluster 2; `minimal-techno` ha l’86,37% nel cluster 6 e `comedy` l’80,52% nel cluster 5. Altri generi sono più distribuiti: la quota massima di `british` in un solo cluster è il 32,40% e quella di `anime` è il 34,73%.

L’entropia normalizzata riassume questa differenza: i valori più bassi indicano maggiore concentrazione in pochi cluster; quelli più alti indicano una distribuzione più uniforme.

### Accordo quantitativo con le etichette originali

Le metriche sono state calcolate sui **73.442 brani con un solo genere**, pari all’**81,84%** dei brani clusterizzati. In questo sottoinsieme sono presenti 112 generi.

Per K = 7 abbiamo ottenuto:

| Metrica | Valore |
|---|---:|
| Adjusted Mutual Information (AMI) | 0,1865 |
| Omogeneità | 0,1288 |
| Completezza | 0,3460 |

L’AMI osservata è 0,1865; il 95° percentile delle AMI ottenute permutando casualmente le etichette è 0,0001. Il p-value empirico è 0,005, il minimo distinguibile con 199 permutazioni.

### Sensibilità alla scelta di K

| K | Silhouette | AMI | Omogeneità | Completezza | Cluster più piccolo | Cluster più grande |
|---:|---:|---:|---:|---:|---:|---:|
| 2 | 0,2628 | 0,0824 | 0,0464 | 0,3744 | 24,83% | 75,17% |
| 7 | 0,1947 | 0,1865 | 0,1288 | 0,3460 | 1,16% | 30,65% |

K = 2 ottiene una silhouette più alta e ha due cluster di dimensioni molto diverse. K = 7 ottiene valori più alti di AMI e omogeneità, ma una completezza leggermente inferiore e include un cluster molto piccolo.

### Cosa abbiamo capito

L’accordo tra cluster K = 7 e generi originali è superiore al riferimento casuale, ma rimane parziale: i valori di AMI e omogeneità sono contenuti. La scelta di K cambia il livello di dettaglio e il tipo di compromesso. K = 2 è meglio separato secondo la silhouette; K = 7 descrive gruppi più granulari e mostra un maggiore accordo con le etichette nel sottoinsieme a genere singolo.

Il confronto tra famiglie e cluster dei brani offre un’ulteriore vista descrittiva delle affinità, ma non costituisce una validazione indipendente: entrambi i raggruppamenti sono costruiti usando le stesse caratteristiche audio.

---

# 8. Conclusioni e limiti

## 8.1 Risultati principali

Il progetto ha individuato raggruppamenti di brani costruiti esclusivamente sulle nove caratteristiche audio. I profili dei cluster e le distribuzioni dei generi mostrano alcune affinità, ma non una corrispondenza completa tra gruppi acustici ed etichette originali.

K = 7 è stato mantenuto come configurazione esplorativa per descrivere gruppi più granulari. K = 2 ottiene una silhouette più alta; K = 7 ottiene un AMI maggiore rispetto alle etichette originali nel sottoinsieme a genere singolo, con un accordo comunque parziale.

## 8.2 Risposta alla domanda di ricerca

È possibile assegnare i brani a gruppi utilizzando esclusivamente le caratteristiche audio. Nei dati analizzati, però, la separazione statistica dei cluster è limitata e le etichette originali non coincidono perfettamente con i raggruppamenti.

Le caratteristiche audio permettono quindi di costruire gruppi descrittivi e di osservare affinità tra brani anche al di là del genere. I risultati non sostituiscono le categorie originali e non dimostrano come gli ascoltatori percepiscono o categorizzano la musica.

## 8.3 Limiti dell’analisi

- Il dataset è un campione e le sue frequenze non descrivono necessariamente la distribuzione della musica su Spotify.
- Le nove feature audio rappresentano soltanto alcuni aspetti del suono e non includono valutazioni dirette degli ascoltatori.
- Alcuni brani hanno più etichette: le percentuali delle heatmap contano associazioni brano-genere, mentre le metriche quantitative riguardano il sottoinsieme a genere singolo.
- Le famiglie musicali sono costruite sui profili mediani dei generi, dando lo stesso peso a ciascun genere anche quando il numero di brani associati è diverso.
- K-Means usa distanze euclidee; le sue partizioni dipendono dalle feature, dalla standardizzazione e dalla scelta di K.
- Feature correlate, come `energy` e `loudness`, possono attribuire peso ripetuto a dimensioni audio affini.
- Le prime due componenti PCA spiegano il 47,99% della varianza e non rappresentano tutta la struttura dei dati.
- Non sono disponibili giudizi di somiglianza forniti da ascoltatori; non possiamo trarre conclusioni dirette sui processi cognitivi o percettivi umani.
