# The Sound of Data
## Analisi del dataset Spotify

Il progetto analizza le caratteristiche musicali dei brani presenti nello Spotify Tracks Dataset, con l'obiettivo di comprendere come le tracce possano essere organizzate sulla base delle loro proprietà sonore.

La domanda principale è:

**È possibile individuare gruppi di brani musicalmente simili utilizzando esclusivamente le loro caratteristiche audio, senza conoscere in anticipo il genere musicale?**

Per rispondere, analizziamo le caratteristiche audio dei brani, osserviamo le relazioni tra le variabili e applichiamo tecniche di clustering. I gruppi ottenuti vengono successivamente confrontati con le etichette di genere originali, per verificare eventuali corrispondenze o differenze tra la somiglianza acustica e la classificazione musicale.

---

# 2. Caricamento del dataset

## 2.1 Fonte e acquisizione dei dati

Per il progetto abbiamo utilizzato lo **Spotify Tracks Dataset**, disponibile sulla piattaforma Kaggle.

Fonte: [Spotify Tracks Dataset – Kaggle](https://www.kaggle.com/datasets/saichaitanyareddyai/spotify-tracks-dataset-audio-features).

Per acquisire i dati abbiamo utilizzato la libreria `kagglehub`, che permette di scaricare automaticamente il dataset nell'ambiente Google Colab. Successivamente abbiamo individuato il file CSV e lo abbiamo caricato utilizzando Pandas.

Il file utilizzato è `spotify-tracks-dataset-detailed.csv`.

Abbiamo scelto questo metodo perché rende il caricamento ripetibile e permette di lavorare direttamente sui dati senza dover caricare manualmente il file a ogni esecuzione del notebook.

## 2.2 Dimensioni e struttura iniziale

Dopo il caricamento abbiamo verificato le dimensioni del dataset, visualizzato le prime righe e controllato le colonne e i relativi tipi di dato.

Il dataset iniziale contiene:

- **114.000 righe**
- **20 colonne**

Ogni riga contiene informazioni relative a un brano musicale e alla sua associazione con un genere.

Le colonne comprendono informazioni identificative, dati generali sul brano, caratteristiche audio e l'etichetta del genere musicale.

La visualizzazione delle prime righe ci ha permesso di verificare che il caricamento fosse avvenuto correttamente e di comprendere come sono organizzate le informazioni.

## 2.3 Verifica ed eliminazione dei duplicati

Prima di procedere con le analisi abbiamo verificato la presenza di record completamente identici.

Per farlo abbiamo confrontato tutte le colonne del dataset, distinguendo il numero di record che presentavano duplicati dal numero complessivo di copie duplicate.

La verifica ha individuato:

- **444 record distinti** che comparivano più di una volta;
- **450 copie duplicate** complessive.

Abbiamo quindi utilizzato `drop_duplicates()` per eliminare esclusivamente le righe completamente identiche.

Dopo questa operazione il dataset è passato da 114.000 a **113.550 righe**.

È importante distinguere tra duplicati esatti e brani associati a generi differenti. Uno stesso `track_id` può infatti comparire in più righe perché il brano è associato a più etichette musicali. Queste associazioni non devono essere eliminate, poiché rappresentano informazioni differenti.

### Cosa abbiamo capito

Il controllo dei duplicati è necessario per evitare che osservazioni ripetute influenzino le analisi successive.

Abbiamo inoltre compreso che non tutte le righe riferite allo stesso brano rappresentano necessariamente duplicati: la presenza di generi differenti può essere una caratteristica legittima del dataset.

Per questo motivo abbiamo rimosso soltanto i record identici, mantenendo le associazioni distinte tra brani e generi.

---

# 3. Panoramica e qualità dei dati

Dopo il caricamento abbiamo analizzato la struttura del dataset e il significato delle principali variabili.

Questa fase è importante perché permette di distinguere le informazioni che identificano e descrivono i brani da quelle che verranno utilizzate per analizzare le somiglianze musicali.

In particolare, abbiamo suddiviso le variabili in tre categorie: dati identificativi, informazioni generali e caratteristiche audio.

## 3.1 Dati identificativi

Le variabili identificative permettono di riconoscere e descrivere i singoli brani:

- **`track_id`**: codice alfanumerico utilizzato per identificare una specifica traccia. Non rappresenta una caratteristica musicale.
- **`artists`**: nome dell'artista o degli artisti che interpretano il brano. Nel caso di collaborazioni possono essere presenti più nomi.
- **`album_name`**: nome dell'album, EP, singolo o altra pubblicazione.
- **`track_name`**: titolo del brano così come registrato nel catalogo Spotify.

Queste variabili sono utili per identificare le tracce e collegare le informazioni, ma non descrivono direttamente le proprietà sonore dei brani.

## 3.2 Informazioni generali

Il dataset contiene anche informazioni che descrivono alcuni aspetti generali delle tracce:

- **`popularity`**: punteggio di popolarità compreso tra 0 e 100, determinato da un algoritmo proprietario di Spotify. Il valore dipende principalmente dagli ascolti complessivi e dalla loro recenza.
- **`duration_ms`**: durata complessiva del brano espressa in millisecondi.
- **`explicit`**: variabile booleana che indica se il brano è contrassegnato come contenente contenuti espliciti.
- **`track_genre`**: etichetta testuale che identifica il genere musicale associato alla traccia.

La variabile `track_genre` è particolarmente importante per il progetto, perché rappresenta la classificazione originale che utilizzeremo successivamente per confrontare i risultati del clustering.

Non viene utilizzata come caratteristica di ingresso nell'analisi non supervisionata: vogliamo infatti verificare se i gruppi possono emergere autonomamente dalle proprietà audio, senza conoscere in anticipo il genere.

## 3.3 Caratteristiche audio

Per descrivere il contenuto musicale abbiamo individuato nove caratteristiche audio:

| Variabile | Significato |
|---|---|
| `danceability` | Indica quanto il brano sia adatto al ballo, considerando elementi ritmici e musicali |
| `energy` | Misura il livello di intensità ed energia percepita |
| `loudness` | Rappresenta il livello di intensità sonora complessiva, espresso in decibel |
| `speechiness` | Stima la presenza di contenuti vocali parlati |
| `acousticness` | Indica il grado di confidenza con cui il brano viene identificato come acustico |
| `instrumentalness` | Stima la probabilità che il brano non contenga parti vocali |
| `liveness` | Stima la probabilità che il brano sia stato registrato durante un'esibizione dal vivo |
| `valence` | Rappresenta la positività emotiva trasmessa musicalmente dal brano |
| `tempo` | Indica la velocità del brano, espressa in BPM |

Queste caratteristiche descrivono aspetti differenti del suono e permettono di confrontare i brani attraverso proprietà misurabili.

### Perché abbiamo scelto queste variabili?

L'obiettivo del progetto non è raggruppare i brani in base all'artista, all'album o alla popolarità, ma individuare somiglianze attraverso caratteristiche che descrivono il contenuto musicale.

Le nove variabili costituiscono quindi la base delle successive analisi esplorative e delle procedure di clustering.

## 3.4 Preparazione delle variabili per l'analisi

Per le analisi basate sulle caratteristiche audio abbiamo selezionato una sola osservazione per ciascun `track_id`, in modo da ottenere un profilo audio unico per ogni brano.

Abbiamo quindi creato un insieme di dati contenente esclusivamente le nove caratteristiche musicali.

Questa scelta permette di evitare che un brano associato a più generi venga considerato più volte nel clustering dei singoli brani.

La distinzione è importante:

- Nelle analisi basate sulle associazioni brano-genere conserviamo le associazioni distinte.
- Nelle analisi basate sui singoli brani utilizziamo una sola osservazione per ogni `track_id`.

### Cosa abbiamo capito

Il dataset contiene variabili con funzioni differenti. Alcune identificano i brani, altre descrivono informazioni generali e altre ancora rappresentano le proprietà sonore.

Per il nostro obiettivo sono soprattutto le caratteristiche audio a essere rilevanti.

Abbiamo inoltre compreso che la gestione dei brani associati a più generi deve dipendere dall'unità di analisi: quando analizziamo i singoli brani utilizziamo una sola osservazione per traccia, mentre quando confrontiamo i generi manteniamo le associazioni originali.

---

# 4. Analisi esplorativa e visualizzazione dei dati

L'analisi esplorativa ci permette di conoscere meglio il dataset, individuare relazioni tra le variabili e osservare le differenze tra i generi musicali.

Abbiamo scelto diverse visualizzazioni perché ciascuna permette di analizzare un aspetto specifico dei dati.

I grafici sono distinti in principali e facoltativi: quelli principali contribuiscono direttamente alla domanda di ricerca, mentre quelli facoltativi permettono di approfondire alcuni aspetti dell'analisi.

# 4.1 Conoscere e analizzare il dataset

## 4.1.1 Numero di brani per genere

In questa fase abbiamo analizzato la distribuzione dei brani tra i generi musicali.

Abbiamo utilizzato un **Bar Chart orizzontale**, considerando le variabili `track_id` e `track_genre`.

Il conteggio è stato effettuato considerando i brani distinti all'interno di ciascun genere, evitando di conteggiare più volte lo stesso brano nella stessa categoria.

Dopo la rimozione dei duplicati esatti, il dataset contiene 113.550 righe e abbiamo individuato:

- **89.741 brani distinti**;
- **73.442 brani associati a un solo genere**;
- **16.299 brani associati a più generi**;
- **114 generi musicali complessivi**.

Circa il 18,2% dei brani distinti risulta associato a più generi.

### Perché abbiamo scelto un Bar Chart orizzontale?

Il grafico a barre orizzontali permette di confrontare facilmente il numero di brani associati alle diverse categorie.

L'orientamento orizzontale facilita inoltre la lettura dei nomi dei generi musicali, che possono essere piuttosto lunghi.

Questa visualizzazione permette di individuare i generi più e meno rappresentati e di comprendere come sono distribuite le etichette nel dataset.

### Cosa abbiamo capito

La classificazione musicale non è sempre rigida: uno stesso brano può essere associato a più generi.

Questo aspetto è importante per il progetto, perché evidenzia che le categorie musicali possono sovrapporsi e che il genere originale non rappresenta necessariamente una descrizione univoca del contenuto sonoro.

## 4.1.2 Distribuzione delle caratteristiche musicali

Per comprendere meglio le variabili utilizzate nel progetto abbiamo analizzato la distribuzione delle nove caratteristiche audio attraverso **nove istogrammi**, organizzati in una visualizzazione a Small Multiples.

Ogni istogramma rappresenta la distribuzione di una singola caratteristica considerando i 89.741 brani distinti.

Le variabili analizzate sono:

- `danceability`
- `energy`
- `valence`
- `acousticness`
- `instrumentalness`
- `speechiness`
- `tempo`
- `loudness`
- `liveness`

### Perché abbiamo scelto gli istogrammi?

L'istogramma è adatto a rappresentare la distribuzione di una variabile numerica.

Permette di osservare:

- Gli intervalli di valori più frequenti.
- La concentrazione delle osservazioni.
- Eventuali distribuzioni asimmetriche.
- La presenza di valori estremi.
- Eventuali distribuzioni con più concentrazioni di valori.

L'utilizzo degli Small Multiples permette di confrontare le nove caratteristiche mantenendo ogni distribuzione separata e facilmente leggibile.

### Cosa abbiamo osservato

Dalle distribuzioni emergono alcuni comportamenti differenti:

- **Danceability:** molti brani presentano valori medio-alti, soprattutto tra 0,5 e 0,75.
- **Energy:** la distribuzione tende a concentrarsi maggiormente sui valori medio-alti e alti.
- **Valence:** i valori sono distribuiti su un intervallo abbastanza ampio.
- **Acousticness:** molti brani hanno valori vicini a zero, ma sono presenti anche valori più elevati.
- **Instrumentalness:** la maggior parte dei brani presenta valori vicini a zero, mentre un gruppo più piccolo presenta valori elevati.
- **Speechiness:** la maggior parte dei brani ha valori bassi.
- **Tempo:** molti brani si concentrano approssimativamente tra 80 e 150 BPM, con un picco intorno a 120 BPM.
- **Loudness:** la maggior parte dei valori si concentra approssimativamente tra -15 e -5 dB.
- **Liveness:** molti brani presentano valori bassi, soprattutto intorno a 0,1-0,2.

### Cosa abbiamo capito

Le caratteristiche audio non presentano tutte la stessa distribuzione.

Alcune variabili mostrano una forte concentrazione in determinati intervalli, mentre altre sono distribuite in maniera più ampia.

Questa analisi ci permette di comprendere meglio i dati prima di applicare il clustering e di individuare eventuali caratteristiche che potrebbero influenzare la formazione dei gruppi.

## 4.1.3 Correlazione tra le caratteristiche musicali

Dopo aver analizzato singolarmente le caratteristiche audio, abbiamo studiato le relazioni tra di esse attraverso una **Correlation Heatmap**.

Abbiamo utilizzato le nove caratteristiche musicali e calcolato le correlazioni tra tutte le coppie di variabili.

### Perché abbiamo scelto una Correlation Heatmap?

La Heatmap utilizza una scala cromatica per rappresentare contemporaneamente l'intensità e la direzione delle correlazioni.

Permette di individuare rapidamente:

- Correlazioni positive, quando due caratteristiche tendono ad aumentare insieme.
- Correlazioni negative, quando all'aumentare di una caratteristica l'altra tende a diminuire.
- Relazioni più deboli, quando non emerge una relazione lineare particolarmente evidente.

Questa visualizzazione è utile quando si devono confrontare numerose variabili contemporaneamente.

### Risultati principali

Dalla matrice di correlazione emergono alcune relazioni particolarmente evidenti:

- **Energy ↔ Loudness: +0,76**

  Correlazione positiva: i brani con maggiore energia tendono ad avere anche valori di loudness più elevati.

- **Energy ↔ Acousticness: -0,73**

  Correlazione negativa: i brani più energici tendono ad avere valori di acousticness inferiori.

- **Acousticness ↔ Loudness: -0,58**

  I valori più elevati di acousticness tendono ad associarsi a valori di loudness più bassi.

- **Danceability ↔ Valence: +0,49**

  I brani più adatti al ballo tendono moderatamente ad avere anche valori di valence più elevati.

### Cosa abbiamo capito

Alcune caratteristiche musicali tendono a variare insieme, mentre altre presentano relazioni più deboli.

Questo significa che le variabili non descrivono sempre aspetti completamente indipendenti del contenuto musicale.

La correlazione ci aiuta quindi a comprendere meglio la struttura dei dati prima del clustering. È comunque importante ricordare che una correlazione non dimostra un rapporto di causa-effetto.

## 4.1.4 Differenze delle caratteristiche musicali tra generi (facoltativo)

In questa sezione abbiamo approfondito il confronto tra le caratteristiche audio dei diversi generi musicali attraverso i **Box Plot**.

Abbiamo considerato la variabile `track_genre` e un sottoinsieme delle nove caratteristiche musicali.

### Perché abbiamo scelto i Box Plot?

Il Box Plot permette di rappresentare la distribuzione di una variabile numerica attraverso:

- Mediana.
- Primo e terzo quartile.
- Dispersione dei valori.
- Eventuali valori anomali.

Questo tipo di grafico è particolarmente utile per confrontare la distribuzione di una caratteristica tra diverse categorie.

### Cosa abbiamo osservato

Il confronto permette di osservare che alcuni generi presentano mediane differenti per determinate caratteristiche audio.

Allo stesso tempo, le distribuzioni di molti generi si sovrappongono.

Questo significa che una singola caratteristica non è necessariamente sufficiente per distinguere in modo netto un genere da un altro.

### Cosa abbiamo capito

I generi musicali possono presentare differenze nelle proprietà acustiche, ma queste differenze non sono sempre nette.

La sovrapposizione delle distribuzioni suggerisce che per descrivere e confrontare i generi sia necessario considerare più caratteristiche contemporaneamente, anziché basarsi su una sola variabile.

Questa analisi costituisce un approfondimento facoltativo e prepara il confronto più articolato tra i profili audio dei generi nella sezione successiva.

## 4.1.5 Raggruppamento dei generi musicali in famiglie

Dopo aver analizzato le singole caratteristiche e le differenze tra generi, abbiamo approfondito le somiglianze tra le categorie musicali attraverso un **clustering gerarchico agglomerativo**.

L'obiettivo è ridurre il numero delle etichette originali individuando un insieme più contenuto di famiglie musicali, costruite sulla base dei profili audio.

A differenza delle analisi precedenti, in questa fase l'unità di analisi non è il singolo brano, ma il genere musicale.

### 4.1.5.1 Preparazione dei dati e controllo delle variabili

Per questa analisi abbiamo utilizzato:

- `track_id`
- `track_genre`
- Le nove caratteristiche audio.

Abbiamo considerato tutti i generi originali che disponevano di almeno un brano con caratteristiche audio utilizzabili, senza applicare un filtro preliminare basato sulla popolarità o sul numero minimo di brani.

Le caratteristiche audio sono state convertite in formato numerico e le osservazioni prive di identificativo, genere o di tutte le caratteristiche audio utilizzabili sono state escluse da questa specifica analisi.

### 4.1.5.2 Costruzione della tabella brano-genere

Abbiamo costruito una tabella contenente le associazioni tra brani e generi musicali.

La deduplicazione è stata effettuata sulla coppia `track_id`–`track_genre`.

Questo significa che, se un brano è associato a due generi differenti, entrambe le associazioni vengono mantenute. Vengono invece eliminate eventuali ripetizioni della stessa associazione.

Questa scelta permette di conservare tutte le informazioni utili per costruire i profili dei generi.

### 4.1.5.3 Costruzione dei profili audio dei generi

Per ciascun genere abbiamo calcolato la mediana delle nove caratteristiche audio dei brani associati.

La mediana permette di ottenere un profilo sintetico e rappresentativo della categoria, limitando l'influenza di eventuali valori estremi.

Abbiamo inoltre registrato il numero di brani distinti che contribuiscono al profilo di ciascun genere.

Questo dato è importante perché permette di riconoscere i generi rappresentati da molti brani e quelli basati su un numero più limitato di osservazioni.

Un genere con pochi brani non viene escluso automaticamente, ma il suo profilo deve essere interpretato con maggiore cautela.

### 4.1.5.4 Standardizzazione dei profili audio

Le caratteristiche audio sono espresse attraverso scale e unità differenti.

Ad esempio:

- `tempo` è espresso in BPM.
- `loudness` è espresso in decibel.
- Molte altre caratteristiche assumono valori compresi tra 0 e 1.

Prima del clustering abbiamo quindi applicato la standardizzazione Z-score ai profili mediani dei generi.

La standardizzazione viene calcolata sulla matrice dei profili dei generi, perché in questa fase ogni genere rappresenta un'osservazione.

In questo modo le variabili possono contribuire al calcolo delle distanze senza essere influenzate eccessivamente dalla propria scala originale.

La Heatmap dei profili standardizzati permette di osservare quali caratteristiche risultano relativamente più alte o più basse rispetto alla media dei generi analizzati.

### 4.1.5.5 Clustering gerarchico

Dopo la standardizzazione abbiamo applicato un clustering gerarchico agglomerativo utilizzando:

- **Metodo Ward**
- **Distanza euclidea**

Inizialmente ogni genere costituisce un gruppo autonomo. A ogni passaggio vengono uniti i due gruppi la cui fusione comporta il minore incremento della variabilità interna.

Abbiamo utilizzato il dendrogramma per rappresentare la sequenza delle aggregazioni.

L'altezza alla quale due rami si uniscono rappresenta la distanza di fusione: salti più ampi possono suggerire la presenza di separazioni tra gruppi.

Per mantenere leggibile la visualizzazione, il dendrogramma mostrato è troncato e mette in evidenza le aggregazioni finali.

### 4.1.5.6 Confronto delle soluzioni da 2 a 20 famiglie

Per individuare un numero adeguato di famiglie abbiamo confrontato diverse configurazioni, considerando valori di K da 2 a 20.

Abbiamo utilizzato tre indicatori statistici complementari:

- **Silhouette Score:** varia da -1 a 1. Valori maggiori indicano, in generale, gruppi più compatti e separati.
- **Calinski-Harabasz Index:** valori maggiori indicano una maggiore separazione tra gruppi rispetto alla dispersione interna.
- **Davies-Bouldin Index:** valori minori indicano gruppi mediamente più distinti e compatti.

I risultati mostrano che gli indicatori non individuano necessariamente lo stesso numero ottimale di famiglie.

In particolare:

| Indicatore | Soluzione migliore | Valore |
|---|---:|---:|
| Silhouette Score | K = 3 | 0,5382 |
| Calinski-Harabasz | K = 20 | 45,0601 |
| Davies-Bouldin | K = 3 | 0,4140 |

K = 3 ottiene il risultato migliore secondo Silhouette Score e Davies-Bouldin, mentre K = 20 presenta il valore più elevato di Calinski-Harabasz.

Questo evidenzia che la scelta del numero di gruppi non può basarsi esclusivamente su un singolo indicatore.

### 4.1.5.7 Scelta del numero finale di famiglie

Dopo aver confrontato gli indicatori e osservato la struttura delle aggregazioni, nel notebook abbiamo impostato manualmente:

**K_FINALE = 10**

La soluzione produce quindi dieci famiglie musicali.

La scelta di K = 10 permette di ottenere una suddivisione più dettagliata rispetto a K = 3, pur non rappresentando il risultato migliore secondo tutti gli indicatori statistici.

È quindi importante distinguere tra il valore suggerito da una metrica e il numero di famiglie effettivamente scelto per l'interpretazione.

### 4.1.5.8 Esame della composizione delle famiglie

Dopo aver ottenuto le dieci famiglie abbiamo analizzato quali generi originali appartengono a ciascun gruppo.

Per ogni famiglia abbiamo individuato anche il **medoid**, cioè il genere che presenta la minore distanza media dagli altri generi appartenenti allo stesso gruppo nello spazio standardizzato.

Il medoid è un riferimento descrittivo utile per interpretare il gruppo, ma non rappresenta automaticamente il nome definitivo della famiglia.

La composizione dei gruppi mostra alcune aggregazioni interessanti:

- Una famiglia comprende generi come `sleep`, `ambient`, `piano`, `new-age` e `classical`, con `new-age` come medoid.
- Un'altra comprende `pagode`, `samba` e `sertanejo`, con `sertanejo` come medoid.
- Una famiglia è composta da `comedy`, che costituisce un gruppo autonomo.
- Un gruppo molto ampio comprende 42 generi differenti, con `anime` come medoid.
- Altri gruppi riuniscono generi come `techno`, `detroit-techno`, `minimal-techno` e `chicago-house`.

La composizione delle famiglie permette di verificare se i generi raggruppati presentano effettivamente profili audio simili oppure se il clustering ha unito categorie che normalmente consideriamo differenti.

### Cosa abbiamo capito

Il clustering gerarchico mostra che è possibile individuare somiglianze tra generi musicali differenti attraverso le loro caratteristiche audio.

Tuttavia, la scelta del numero di famiglie influenza il livello di dettaglio della classificazione.

K = 3 rappresenta la soluzione migliore secondo due indicatori, mentre K = 10 è la configurazione scelta nel notebook per analizzare un numero maggiore di gruppi.

Le famiglie ottenute non devono essere considerate nuove classificazioni ufficiali dei generi musicali: rappresentano raggruppamenti costruiti sulla base dei profili audio e delle distanze tra le categorie.

Questa analisi ci permette di osservare le somiglianze tra generi e costituisce un passaggio intermedio prima di applicare il clustering direttamente ai singoli brani.

---

# 4.2 Clustering: individuare gruppi senza utilizzare il genere

In questa fase abbiamo applicato K-Means ai singoli brani musicali per individuare gruppi sulla base delle loro caratteristiche audio, senza utilizzare le etichette di genere durante la formazione dei cluster.

A differenza della sezione 4.1.5, nella quale ogni osservazione rappresentava un genere musicale, in questa fase ogni osservazione rappresenta un singolo brano.

Abbiamo utilizzato le nove caratteristiche audio:

- `danceability`
- `energy`
- `valence`
- `acousticness`
- `instrumentalness`
- `speechiness`
- `tempo`
- `loudness`
- `liveness`

Prima di applicare K-Means abbiamo convertito le variabili in formato numerico, gestito eventuali valori infiniti e rimosso le osservazioni con valori mancanti.

Successivamente abbiamo applicato `StandardScaler` per standardizzare le caratteristiche.

Il dataset utilizzato per il clustering contiene **89.741 brani e nove caratteristiche audio**.

La standardizzazione è necessaria perché le variabili hanno scale differenti: senza questa operazione, caratteristiche come `tempo` e `loudness` potrebbero influenzare maggiormente il calcolo delle distanze rispetto alle variabili comprese tra 0 e 1.

L'obiettivo è individuare gruppi di brani simili dal punto di vista acustico e confrontarli successivamente con le categorie musicali originali.

## 4.2.1 Elbow Method

Per individuare un possibile numero di cluster abbiamo utilizzato l'**Elbow Method**.

Abbiamo applicato K-Means considerando diversi valori di K, da 2 a 10, e osservato l'andamento dell'inerzia, chiamata anche WCSS (Within-Cluster Sum of Squares).

La WCSS misura la somma delle distanze quadratiche tra i brani e i centroidi dei rispettivi cluster.

Quando aumenta il numero di gruppi, l'inerzia tende a diminuire perché i brani possono essere assegnati a centroidi più vicini.

### Perché abbiamo scelto questo metodo?

L'Elbow Method permette di osservare quanto migliora la compattezza dei gruppi aumentando K.

Il possibile punto di gomito rappresenta una zona nella quale l'aggiunta di ulteriori cluster produce una riduzione dell'inerzia progressivamente meno significativa.

Questo metodo fornisce un primo criterio per scegliere il numero di gruppi, evitando di stabilirlo in modo completamente arbitrario.

### Cosa abbiamo osservato

Dal grafico si osserva una diminuzione dell'inerzia particolarmente evidente nei primi valori di K, seguita da una riduzione progressivamente meno marcata.

L'andamento suggerisce un possibile punto di gomito intorno a K = 7.

Questo risultato rappresenta un'indicazione iniziale e deve essere confrontato con altri criteri di valutazione.

## 4.2.2 Silhouette Score

Per affiancare l'Elbow Method abbiamo calcolato il **Silhouette Score** per diversi valori di K, da 2 a 10.

A differenza dell'inerzia, questo indicatore considera sia la compattezza interna dei cluster sia la loro separazione dagli altri gruppi.

Il calcolo è stato effettuato utilizzando un campione massimo di 10.000 osservazioni, con `random_state=42`, per contenere il costo computazionale e rendere ripetibile il confronto.

### Come si interpreta?

Il Silhouette Score varia tra -1 e 1:

- Valori vicini a 1 indicano che i punti sono ben assegnati al proprio cluster e distanti dagli altri gruppi.
- Valori vicini a 0 indicano che alcuni punti si trovano in zone di sovrapposizione tra cluster.
- Valori negativi possono indicare assegnazioni poco coerenti.

### Risultati

| Numero di cluster | Silhouette Score |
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

Il valore più alto si ottiene con **K = 2**, con un punteggio pari a 0,2628.

Tra le configurazioni successive, K = 7 ottiene il valore più alto, pari a 0,1947.

### Cosa abbiamo capito

I due metodi non individuano necessariamente la stessa soluzione.

L'Elbow Method suggerisce un possibile gomito intorno a K = 7, mentre il Silhouette Score indica K = 2 come soluzione migliore tra quelle considerate.

Abbiamo quindi osservato che la scelta del numero di cluster deve tenere conto di più aspetti: qualità statistica, leggibilità dei gruppi e possibilità di interpretarli dal punto di vista musicale.

## 4.2.3 Visualizzazione dei cluster tramite PCA

Dopo aver applicato K-Means abbiamo utilizzato la **Principal Component Analysis (PCA)** per rappresentare i dati in uno spazio bidimensionale.

La PCA è una tecnica di riduzione della dimensionalità che trasforma le caratteristiche originali in nuove componenti principali, cercando di conservare la maggiore quantità possibile di variabilità nei primi assi.

Nel nostro caso abbiamo ridotto le nove caratteristiche audio a due componenti principali.

Per questa visualizzazione abbiamo utilizzato K = 7.

### Perché abbiamo scelto la PCA?

Le nove caratteristiche audio non possono essere rappresentate direttamente in un normale grafico bidimensionale.

La PCA permette di sintetizzare le informazioni in due nuove dimensioni, rendendo possibile la rappresentazione dei brani attraverso uno Scatter Plot.

Nel grafico:

- Ogni punto rappresenta un brano musicale.
- Il colore identifica il cluster assegnato da K-Means.
- L'asse orizzontale rappresenta la prima componente principale.
- L'asse verticale rappresenta la seconda componente principale.

### Risultati

Le prime due componenti principali spiegano complessivamente il **47,99% della varianza**:

- Prima componente: 32,1%.
- Seconda componente: 15,9%.

Osservando lo Scatter Plot notiamo che alcuni gruppi presentano distribuzioni riconoscibili, ma sono presenti anche sovrapposizioni tra diversi cluster.

### Cosa abbiamo capito

La visualizzazione permette di osservare come sono distribuiti i brani nello spazio delle prime due componenti principali.

La presenza di sovrapposizioni indica che i gruppi non risultano completamente separati in questa rappresentazione bidimensionale.

È però importante ricordare che la PCA mostra soltanto una proiezione dei dati originali: le prime due componenti spiegano il 47,99% della varianza e non conservano tutte le informazioni presenti nelle nove caratteristiche.

Di conseguenza, la sovrapposizione visiva non significa necessariamente che i cluster siano indistinguibili nello spazio originale.

## 4.2.4 Profilo musicale dei cluster

Dopo aver visualizzato i gruppi abbiamo analizzato le loro caratteristiche attraverso una **Heatmap dei profili musicali medi**.

Per ogni cluster abbiamo calcolato il valore medio delle nove caratteristiche audio standardizzate.

Questa scelta permette di confrontare i gruppi utilizzando contemporaneamente tutte le variabili e di individuare quelle che contribuiscono maggiormente a caratterizzarli.

### Perché abbiamo scelto una Heatmap?

La Heatmap rappresenta i valori medi delle caratteristiche attraverso una scala cromatica.

I valori positivi indicano caratteristiche mediamente superiori alla media complessiva standardizzata, mentre i valori negativi indicano caratteristiche inferiori.

In questo modo possiamo confrontare rapidamente i profili dei cluster e individuare le principali differenze.

### Interpretazione dei cluster

Dalla Heatmap emergono profili differenti:

- **Cluster 0:** si distingue per valori relativamente bassi di energy e valori positivi di acousticness.
- **Cluster 1:** presenta valori relativamente elevati di energy, tempo e loudness.
- **Cluster 2:** mostra valori elevati di danceability e valence.
- **Cluster 3:** si distingue soprattutto per valori elevati di liveness.
- **Cluster 4:** presenta valori bassi di danceability, energy e valence, insieme a valori elevati di acousticness e instrumentalness.
- **Cluster 5:** si distingue per valori molto elevati di speechiness e valori positivi di acousticness.
- **Cluster 6:** presenta valori elevati di instrumentalness.

Queste descrizioni rappresentano profili relativi ai valori medi standardizzati e non etichette ufficiali dei gruppi.

### Dimensione dei cluster

Abbiamo inoltre analizzato il numero di brani assegnati a ciascun gruppo.

| Cluster | Numero di brani | Percentuale |
|---:|---:|---:|
| 0 | 18.119 | 20,19% |
| 1 | 20.204 | 22,51% |
| 2 | 27.507 | 30,65% |
| 3 | 6.206 | 6,92% |
| 4 | 6.551 | 7,30% |
| 5 | 1.045 | 1,16% |
| 6 | 10.109 | 11,26% |

Il Cluster 2 è il più numeroso, con il 30,65% dei brani, mentre il Cluster 5 è il più piccolo, con l'1,16%.

### Cosa abbiamo capito

I sette cluster presentano combinazioni differenti delle caratteristiche audio.

La Heatmap permette di andare oltre la semplice visualizzazione dei punti e di interpretare i gruppi attraverso le proprietà sonore che li contraddistinguono.

Abbiamo inoltre osservato che i cluster non hanno tutti la stessa dimensione: alcuni raccolgono una parte consistente dei brani, mentre altri rappresentano gruppi più specifici.

## 4.2.5 Confronto tra cluster e generi musicali

Dopo aver individuato i gruppi esclusivamente attraverso le caratteristiche audio, abbiamo confrontato i risultati con le etichette di genere originali presenti nella variabile `track_genre`.

Questa fase è fondamentale per rispondere alla domanda di ricerca: vogliamo verificare se i gruppi costruiti automaticamente attraverso le proprietà sonore corrispondono ai generi musicali definiti nel dataset.

### Preparazione dei dati

Per ogni brano abbiamo recuperato il cluster assegnato da K-Means e successivamente abbiamo collegato questa informazione alle associazioni originali tra `track_id` e `track_genre`.

In questa fase abbiamo conservato le associazioni distinte brano-genere.

I risultati del collegamento sono:

- **89.741 brani distinti** con un cluster assegnato.
- **113.550 associazioni cluster-genere**.
- **114 generi musicali**.

La differenza tra il numero di brani e il numero di associazioni dipende dal fatto che alcuni brani sono associati a più generi.

Ogni brano possiede comunque un solo cluster, mentre può contribuire a più associazioni con le etichette originali.

### Conteggi e percentuali

Abbiamo costruito una matrice che incrocia i cluster ottenuti da K-Means con i generi originali.

Successivamente abbiamo calcolato le percentuali per riga, dividendo il numero di associazioni di ciascun genere per il totale delle associazioni presenti nel relativo cluster.

In questo modo ogni riga della matrice rappresenta il 100% delle associazioni cluster-genere appartenenti a quel gruppo.

Questa normalizzazione permette di confrontare la composizione dei cluster anche quando hanno dimensioni differenti.

### Perché abbiamo scelto una Heatmap?

La Heatmap permette di rappresentare contemporaneamente due variabili categoriali:

- Il cluster assegnato da K-Means.
- Il genere musicale originale.

L'intensità dei colori evidenzia le combinazioni più frequenti e permette di osservare quali generi sono maggiormente rappresentati all'interno di ciascun gruppo.

Poiché sono presenti 114 generi, abbiamo realizzato anche un approfondimento sui 25 generi più frequenti complessivamente, mantenendo le percentuali calcolate all'interno di ciascun cluster.

### Risultati principali

Dall'analisi dei 25 generi più frequenti emergono alcune concentrazioni interessanti:

- **Cluster 0:** il genere più rappresentato è `tango` (3,48%), seguito da `honky-tonk` (3,31%) e `jazz` (3,20%).
- **Cluster 1:** emerge `metalcore` (3,18%), seguito da `grunge` (2,72%) e `heavy-metal` (2,70%).
- **Cluster 2:** emergono `reggaeton` (2,41%), `latino` (2,36%) e `reggae` (2,34%).
- **Cluster 3:** sono maggiormente rappresentati `pagode` (6,57%), `sertanejo` (5,73%) e `samba` (5,53%).
- **Cluster 4:** emergono `new-age` (10,76%), `sleep` (10,55%) e `classical` (9,45%).
- **Cluster 5:** `comedy` rappresenta il 75,16% delle associazioni del gruppo.
- **Cluster 6:** emergono `minimal-techno` (7,46%), `detroit-techno` (6,57%) e `techno` (5,42%).

Questi risultati mostrano che alcuni cluster presentano una maggiore concentrazione di determinate categorie musicali, mentre altri contengono associazioni distribuite tra numerosi generi.

È importante ricordare che i valori percentuali descrivono la composizione delle associazioni all'interno del cluster, non la percentuale di brani distinti che appartengono esclusivamente a quel genere.

### Cosa abbiamo capito

Il confronto mostra che i gruppi individuati attraverso le caratteristiche audio non coincidono perfettamente con le categorie musicali originali.

Alcuni cluster presentano concentrazioni di generi tra loro affini, mentre altri comprendono generi differenti.

Questo suggerisce che la somiglianza acustica e la classificazione per genere rappresentano due prospettive diverse sulla musica.

Brani appartenenti a generi differenti possono condividere caratteristiche audio simili e finire nello stesso cluster. Allo stesso tempo, brani associati allo stesso genere possono presentare profili sonori differenti.

Il clustering permette quindi di osservare una possibile organizzazione dei brani basata sulle proprietà acustiche, indipendentemente dalle etichette assegnate nel dataset.

---

# Considerazioni complessive

Le analisi svolte ci hanno permesso di osservare il dataset da prospettive differenti.

Inizialmente abbiamo verificato la struttura dei dati, individuando i duplicati e distinguendo le informazioni identificative dalle caratteristiche audio.

Successivamente abbiamo analizzato la distribuzione delle variabili, le correlazioni e le differenze tra i generi musicali.

Il clustering gerarchico applicato ai profili dei generi ha evidenziato che categorie musicali differenti possono presentare caratteristiche audio simili e possono essere raggruppate in famiglie.

Infine, attraverso K-Means, abbiamo individuato sette gruppi di brani senza utilizzare le etichette di genere come variabili di ingresso.

I risultati mostrano che le caratteristiche acustiche permettono di individuare raggruppamenti che non coincidono necessariamente con le categorie musicali originali.

La nostra analisi evidenzia quindi che la somiglianza musicale può essere osservata anche da una prospettiva diversa dalla classificazione tradizionale per genere.

## Limiti dell'analisi

I risultati devono essere interpretati considerando alcuni limiti:

- Le nove caratteristiche audio descrivono soltanto alcuni aspetti del contenuto musicale e non rappresentano completamente l'esperienza di ascolto.
- La scelta del numero di cluster influenza la suddivisione dei brani.
- Gli indicatori statistici possono suggerire configurazioni differenti.
- La PCA rappresenta i dati in due dimensioni e non conserva necessariamente tutta la struttura dello spazio originale.
- Le etichette di genere possono essere sovrapposte e uno stesso brano può essere associato a più categorie.
- I cluster rappresentano gruppi costruiti sulla base delle caratteristiche audio selezionate e non nuove classificazioni ufficiali dei generi musicali.
