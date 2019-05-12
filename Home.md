### AutoML
AutoML Vision ti consente di addestrare modelli di machine learning per classificare le immagini in base alle etichette definite.
L' API Vision classifica le immagini in migliaia di categorie predefinite, rileva i singoli oggetti e facce all' interno delle immagini, trova e legge le parole stampate contenute all' interno delle immagini. 
AutoML Vision è ottimizzato per le fotografie di oggetti nel mondo reale. È improbabile che funzioni bene per i raggi X, i disegni a mano, i documenti scansionati, le ricevute, ecc. I dati di addestramento dovrebbero essere il più vicino possibile ai dati su cui devono essere fatte le previsioni. In generale, dovresti anche considerare di fornire più angolazioni, risoluzioni e sfondi per le tue immagini di allenamento.

### Come procedere

1. Preparare i dati, ricordarsi che:
    - l' 80% dei dati viene usato per il training;
    - il 10%, per la regolazione iperparametrica e / o per decidere quando interrompere l'allenamento;
    - restante 10% per valutare il modello.

     NB: Ricordarci di tenere altri dati in parte per la predizione.

2. Collegarsi a questo [link](https://cloud.google.com/automl/ui/vision/datasets/list?project=awais-205614), in cui vi troverete all' elenco di tutti i datasets.
 ![datasets elenco](https://mauer.smeup.com/Home/datasets-elenco.PNG)

3. Creare un nuovo datasets, dalla voce 'New Dataset' e vi ritroverete nella seguente schermata:
 ![new datasets](https://mauer.smeup.com/AutoML-Vision/new-datasets.PNG)
Inserire il nome del datasets, usando lettere, numeri e trattini.
Selezionate come volete caricare i dati e il tipo di classificazione, ce ne sono 2:
    - Single Label:  si assegna un singola label a ogni elemento da classificare.
    - Multi label: si assegnano più label.
    
Infine 'create datasets'.

4. Ora vi troverete in questa schermata, in cui con 'Add label', aggiunte le etichette e con 'add images' aggiungete le immagini e le assegnate a ogni label.
![images](https://mauer.smeup.com/Home/images.PNG)

5. Cliccate sul tab 'train', che inizia il trainig e aspettate comodi che riceverete una mail a fine training. 

6. Finito il trainig, riceverete il risultato.
![finish train](https://mauer.smeup.com/Home/finish-train.PNG)

7. Nel tab 'Evaluate', potete vedere le predizione e la valutazione.
![evaluate](https://mauer.smeup.com/Home/evaluate.PNG)

8. Infine nel tab 'Predict' potete fare le predizioni con i dati che il modello non ha mai visto.
![predict](https://mauer.smeup.com/Home/predict.PNG)

### Modello

Esempi

##### Auto

Questo modello ha come obbiettivo di riconoscere se un'auto sta entrando o uscendo dal cancello.

Datasets delle auto
![auto](https://mauer.smeup.com/Home/datasetsauto.PNG)

Training delle auto
![auto](https://mauer.smeup.com/Home/trainingauto.PNG)

Evaluate delle auto
![auto](https://mauer.smeup.com/Home/evauto.PNG)

Predict delle auto
![auto](https://mauer.smeup.com/Home/prautono.jpg)


##### Sport

Questo modello ha come obbiettivo di riconoscere gli sport, alcuni sono molti simili tra loro.

Datasets 
![sport](https://mauer.smeup.com/Home/dtsport.PNG) 

Training 
![sport](https://mauer.smeup.com/Home/trsport.PNG) 

Evaluate 
![sport](https://mauer.smeup.com/Home/evsport.PNG) 

Predict 
![sport](https://mauer.smeup.com/Home/prsport1.JPG) 
![sport](https://mauer.smeup.com/Home/prsport2.JPG)  


##### Mobili

Questo modello ha come obbiettivo di riconoscere le diverse sedie che si trovano in azienda.

Datasets 
![sedie](https://mauer.smeup.com/Home/dtsedie.JPG)  

Training 
![sedie](https://mauer.smeup.com/Home/trsedie.JPG) 

Evaluate 
![sedie](https://mauer.smeup.com/Home/evsedie.JPG)  

Predict 
![sedie](https://mauer.smeup.com/Home/prsedie1.JPG)  


##### Vasi

Questo modello ha come obbiettivo di riconoscere se il vaso è vicnio o lontano dalla colonna.

Datasets 
![sedie](https://mauer.smeup.com/Home/dtvasi.JPG)  

Training 
![sedie](https://mauer.smeup.com/Home/trvasi.JPG)  

Evaluate 
![sedie](https://mauer.smeup.com/Home/evvasi.JPG)   

Predict 
![sedie](https://mauer.smeup.com/Home/prvasi.JPG)   


##### Scontrini e nota spese

Questo modello ha come obbiettivo di riconoscere se il documento è uno scontrino o nota spesa.

Datasets 
![sedie](https://mauer.smeup.com/Home/dtsns.JPG)   

Training 
![sedie](https://mauer.smeup.com/Home/trsns.JPG)  

Evaluate 
![sedie](https://mauer.smeup.com/Home/evsns.JPG)   

Predict 
![sedie](https://mauer.smeup.com/Home/prsns.JPG)    


##### Immagine astratte

Questo modello ha come obbiettivo di riconoscere se le forme disegnate.

Datasets 
![sedie](https://mauer.smeup.com/Home/dt.JPG)    

Training 
![sedie](https://mauer.smeup.com/Home/tr.JPG)   

Evaluate 
![sedie](https://mauer.smeup.com/Home/ev.JPG)   

Predict 
![sedie](https://mauer.smeup.com/Home/pr.JPG)   


##### Cavi

Questo modello ha come obbiettivo di riconoscere lo stato dei cavi

Datasets 
![sedie](https://mauer.smeup.com/Home/dtcavo.JPG)    

Training 
![sedie](https://mauer.smeup.com/Home/trcavo.JPG)   

Evaluate 
![sedie](https://mauer.smeup.com/Home/evcavo.JPG)   

Predict 
![sedie](https://mauer.smeup.com/Home/prcavo.jpg)    
![sedie](https://mauer.smeup.com/Home/prcavo2.jpg)  

##### Piatti

Questo modello ha come obbiettivo di riconoscere i piatti presenti nel vassoi

Datasets 
![sedie](https://mauer.smeup.com/Home/dtpiatti.JPG)    

Training 
![sedie](https://mauer.smeup.com/Home/trpiatti.JPG)   

Evaluate 
![sedie](https://mauer.smeup.com/Home/evpiatti.JPG)   

Predict 
![sedie](https://mauer.smeup.com/Home/prpiatti1.png) 


##### Nota spese

Questo modello ha come obbiettivo di riconoscere la nota spesa

Datasets 
![sedie](https://mauer.smeup.com/Home/dtns.JPG)    

Training 
![sedie](https://mauer.smeup.com/Home/trns.JPG)   

Evaluate 
![sedie](https://mauer.smeup.com/Home/evns.JPG)   

Predict 
![sedie](https://mauer.smeup.com/Home/prns1.JPG) 
![sedie](https://mauer.smeup.com/Home/prns2.JPG) 

