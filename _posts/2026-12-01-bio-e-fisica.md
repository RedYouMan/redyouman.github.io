---
Title: "Ingegneria del suono- la sonificazione per biodata e fisica delle particelle"
Description: "La sonificazione per biodata e fisica delle particelle di Rosario Turco"
categories: blog
---

# Ingegneria del suono: la sonificazione per biodata e fisica delle particelle

di Rosario Turco

Quando introduciamo biodata e fisica delle particelle, inevitabilmente parliamo di cose che non si vedono, non si toccano, e spesso non si misurano direttamente. Si vedono solo come probabilità, come tracce, come accumuli di eventi. Lì la sonificazione non sostituisce la misura, ma ti aiuta a intuire una struttura che a tabella non vedi.

Qui la sonificazione smette di essere solo un gioco e diventa efficace.

Pensa al medico che ausculta il cuore o i polmoni, se sente il famoso "soffio", fa la misura con ECG per averne la conferma.
Nella fisica delle particelle, il bosone di Higgs non si vede e non si misura ma si deduce con la probabilità di altri eventi.

Tre esperimenti che si possono fare davvero, con gli strumenti che abbiamo già:

- _Biodata, il più concreto:_ battito, variabilità cardiaca, respiro, EEG se hai un sensore. Qui il suono ha senso perché il dato è un ritmo. Un cuore regolare suona regolare, una variabilità che cambia suona diversa. Lo senti prima di leggerlo.

- _DNA e proteine:_ una sequenza A, C, G, T diventa quattro note, o quattro timbri. Una ripetizione, una mutazione, una zona ripetitiva si sente come un ritornello. Non ti dice la base esatta meglio della tabella, ma ti fa sentire dove la sequenza cambia carattere.

- _Fisica delle particelle, dati aperti CERN:_ non sonifichi la particella, sonifichi gli eventi. Per l’Higgs non senti il bosone, senti l’accumulo: tanti eventi che, intorno a una massa, fanno un “picco” sonoro. È la famosa gobba a 125 GeV, ma in suono. Per il gravitone, che non esiste ancora come misura, potresti sonificare solo i modelli, le previsioni, non una rilevazione.

Perché qui funziona meglio? Perché il dato è probabilistico e in massa. Non hai due numeri, hai migliaia di eventi che fanno una forma. E l’orecchio è bravo a sentire una forma che emerge dal rumore.

## Vediamo la teoria

qui il suono ha senso perché non hai due numeri, hai un flusso o una distribuzione. Prima la teoria, poi il codice.

_Scenario 1: Biodata, il suono serve per il ritmo_

Il valore qui è temporale. L'occhio legge una tabella, l'orecchio sente subito se un ritmo è regolare, se si rompe, se torna.

- _Esempio 1.1: Battito e variabilità cardiaca:_ in un cuore sano gli intervalli RR non sono mai uguali, variano poco. Se mappi ogni battito a una nota, con intervallo lungo uguale nota più lunga e intervallo corto uguale nota più corta, senti la variabilità come un leggero swing. Se arriva un extrasistole, lo senti come una nota fuori posto, prima di cercarla nella tabella.
- _Esempio 1.2: Sequenza DNA:_ A, C, G, T diventano quattro altezze diverse. Una sequenza casuale suona casuale. Una ripetizione, per esempio CAG CAG CAG, suona come un ritornello. Qui il suono non ti dice la base meglio della stringa, ti fa sentire dove c'è struttura e dove c'è rumore. È utile per esplorazione, non per misura.

_Scenario 2: Fisica delle particelle, il suono serve per la forma che emerge_

Qui non senti la particella, senti l'accumulo di migliaia di eventi indiretti. Il valore è statistico.

- _Esempio 2.1: Picco Higgs:_ hai il fondo piatto più un picco gaussiano intorno a 125 GeV. Se scorri la massa nel tempo e mappi il numero di eventi all'altezza della nota, il fondo suona basso e piatto, il picco suona come una salita e una discesa. Senti la gobba. Non è una misura, è la percezione della distribuzione che in tabella è solo una colonna di numeri.
- _Esempio 2.2: Decadimenti e eventi rari:_ decadimenti radioattivi o muoni cosmici arrivano a intervalli poissoniani. Se ogni evento è una nota, senti raffiche e silenzi. Un cambio di rate si sente come cambio di densità. In tabella vedresti solo timestamp, in suono senti il processo stocastico.

In tutti e quattro i casi la regola resta quella di Galileo: la misura resta numerica e ripetibile, il suono serve per sentire ritmo, struttura, accumulo.

## Quattro esperimentida fare

Qua lo strumento quale deve essere per ogni scenario
_Marimba 13 per 1_1 HRV, 1_2 DNA, 2_2 Decadimenti: attacco netto, serve a separare gli eventi singoli_
_Organo 20 per 2_1 Higgs: suono sostenuto, serve a sentire l'accumulo e la forma del picco_

Ti fornisco uno script python da scaricare al link:
[Scarica zipscript](https://github.com/RedYouMan/redyouman.github.io/raw/main/_posts/tutorials/zipscript.7z)

## Cosa ti serve

L'applicativo musescore studio installato

Già cosìcon i file musicxml nello zip puoi fare gli esperimenti.

Prova tutti i file musicxml forniti:

- 1_1_HVRV.musicxml
- 1_2_DNA.musicxml
- 2_1_HIGGS.musicxml
- 2_2_decay.musicxml

Se, poi, vuoi cambiare lo strumento devi agire sullo script python e ora ti serve almeno installato python 3.13
Il lancio è col comando:
python sonifica-biodata-fisica.py

Da qui otterrai i nuovi file musicxml, che puoi ascoltare con musescore studio.

## Conclusione

La sonificazione quando le misure sono indirette o non possibili, fornisce l'andamento nel tempo della situazione: meglio che niente. E diventa un buon indicatore di eventuali cose da controllare.
Rimane, però, vera la efficace validità del suono in ambito ludico e realtà virtuale come 3D audio spaziale.
