# The Sound of Data

Progetto per l’esame di **Principi e modelli della percezione**.

## Obiettivo

Il progetto analizza come i brani musicali possano essere raggruppati sulla base delle loro caratteristiche audio.

La domanda di ricerca è:

> **È possibile individuare gruppi di brani musicalmente simili usando le caratteristiche audio, senza fornire in anticipo il genere musicale?**

Per rispondere, analizziamo le caratteristiche audio dei brani, raggruppiamo i generi in famiglie sulla base dei loro profili e applichiamo K-Means ai singoli brani. Confrontiamo poi i cluster ottenuti con le etichette originali presenti nel dataset.

L’analisi misura le somiglianze nello spazio delle feature selezionate. Non misura direttamente i giudizi degli ascoltatori e non permette, da sola, di trarre conclusioni sui processi cognitivi o percettivi umani.

## Dataset

Abbiamo utilizzato lo [Spotify Tracks Dataset disponibile su Kaggle](https://www.kaggle.com/datasets/saichaitanyareddyai/spotify-tracks-dataset-audio-features). Il notebook scarica il dataset con `kagglehub` e carica il file `spotify-tracks-dataset-detailed.csv`.

Dopo la rimozione dei duplicati esatti, il dataset analizzato comprende 113.550 righe, 89.741 brani distinti e 114 generi. Alcuni brani sono associati a più generi.

## Risultati in breve

Per il clustering dei generi abbiamo usato profili audio mediani e clustering gerarchico. Abbiamo scelto K=10 per esplorare una suddivisione dettagliata, pur rilevando che la silhouette e l’indice Davies-Bouldin favoriscono K=3.

Per il clustering dei singoli brani abbiamo usato nove caratteristiche audio standardizzate. K=7 è stato scelto per l’interpretazione esplorativa; K=2 ottiene la silhouette più alta tra i valori analizzati (0,2628 contro 0,1947 per K=7). Questo suggerisce che i cluster non sono nettamente separati.

Sui brani associati a un solo genere, K=7 ottiene AMI 0,1865, rispetto a 0,0824 per K=2. Il confronto con le etichette originali mostra affinità parziali, non una corrispondenza completa tra cluster e generi.

## Struttura del repository

```text
.
├── README.md
├── The_Sound_of_Data_notebook.ipynb
├── data/
│   └── README.md
├── figures/
│   └── grafici/
│       └── README.md
└── presentation/
    └── README.md
```

- `The_Sound_of_Data_notebook.ipynb`: notebook con preparazione dei dati, analisi esplorativa, clustering e interpretazione dei risultati.
- `data/README.md`: documentazione dettagliata del dataset e delle analisi.
- `figures/grafici/`: cartella destinata ai grafici esportati dal notebook.
- `presentation/`: cartella destinata alla presentazione finale.

Il dataset viene scaricato dal notebook da Kaggle; non è incluso nel repository.

## Notebook

[Apri il notebook su GitHub](The_Sound_of_Data_notebook.ipynb) · [Aprilo in Google Colab](https://colab.research.google.com/drive/1ppyqCIAO624wdfCBgbNIaciwvWrFF93q).

## Limiti

I risultati dipendono dalle nove feature audio selezionate, dalla standardizzazione e dalla scelta del numero di cluster. K-Means utilizza distanze euclidee e i punteggi silhouette indicano una separazione limitata, soprattutto per K=7.

Le etichette di genere possono essere multiple; per questo alcune percentuali descrivono associazioni brano-genere, non brani esclusivi per categoria. Le prime due componenti PCA spiegano il 47,99% della varianza e mostrano solo una proiezione dei dati. Il dataset non contiene valutazioni dirette di somiglianza fornite da ascoltatori.
