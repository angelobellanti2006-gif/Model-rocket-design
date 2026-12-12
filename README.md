# Analisi di Volo, CFD e Verifica Strutturale di un Razzo — OpenRocket & Ansys

Studio preliminare delle prestazioni di volo di un razzo mediante **OpenRocket** e modellazione CAD della scocca esterna (*airframe*), sviluppata come banco di prova per impostare simulazioni aerodinamiche (**CFD**) e verifiche strutturali a pressione (**Static Structural**) in ambiente **Ansys**.

---

## Obiettivo del Progetto

Il lavoro nasce con l'obiettivo di collegare il pre-dimensionamento di missione all'analisi numerica:

1. **Simulazione OpenRocket:** Verifica del margine statico di stabilità ($CG$ vs $CP$) e stima dei parametri di volo (apogeo, velocità massima e pressione dinamica.
2. **Modellazione CAD della scocca:** realizzazione dell'assieme esterno (ogiva, corpo cilindrico e impennaggi) concepito come geometria di riferimento su cui apprendere il flusso di lavoro in Ansys.
3. **Analisi Aerodinamica (CFD) e Verifica a Pressione in Ansys:**
   * Studio del campo di moto esterno, della distribuzione di pressione sull'ogiva e della resistenza aerodinamica ($C_D$).
   * Analisi strutturale (*Static Structural*) per verificare la tenuta meccanica della scocca sotto l'azione dei carichi di pressione agenti in volo.

---

## Analisi Critica dei Risultati e Sviluppi Futuri

Dall'analisi strutturale preliminare in Ansys è emerso un **fattore di sicurezza (FS) eccessivamente elevato** in risposta ai carichi di pressione applicati. Piuttosto che considerare la struttura validata, questo valore è stato interpretato come un **risultato numerico sospetto**, riconducibile a possibili semplificazioni nella prima iterazione del modello (condizioni al contorno e vincoli troppo rigidi, mappatura ideale delle pressioni, definizione preliminare del materiale o spessori della scocca sovradimensionati).

### Prossimi Passi (Redesign)
Trattandosi di un ambito di forte interesse personale e formativo, **tengo particolarmente a riprendere in mano e rivedere completamente questo progetto**, trasformando questa prima esperienza esplorativa in uno studio ingegneristico più solido e fedele alla realtà fisica:

* **Riprogettazione strutturale della scocca:** ottimizzazione degli spessori, delle giunzioni e della geometria interna per migliorare l'efficienza strutturale e ridurre la massa a vuoto del vettore.
* **Affinamento del setup in Ansys:** verifica critica delle condizioni di vincolo, aggiornamento delle proprietà meccaniche dei materiali e accoppiamento più accurato dei carichi aerodinamici al fine di ottenere fattori di sicurezza fisicamente realistici.

---

