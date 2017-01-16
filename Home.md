Richiesta del cliente 
Siamo una piccola scuola (1 classe sola), e vorremmo trasformare il registro da cartaceo a elettronico. Il registro viene usato per il tracciamento e memorizzazione dei voti di ogni singolo studente. Vorremmo che ci fossero due tipologie distinte di utenti (studenti e professori). I professori hanno la possibilità di consultare le votazioni di tutta la classe per studente e per materia, mentre gli studenti solamente i propri voti per materia. Per entrambi i professori e studenti, per ogni materia, viene visualizzato la media della votazione di tutta la classe. Per entrambi professori e studenti, viene calcolata la media di tutti i voti di tutte le materie per ogni studente e viene indicato la stato: PROMOSSO o A RISCHIO DI BOCCIATURA (naturalmente nel caso l'utente sia uno studente, verrebbero visualizzati solo i dati che lo riguardano). Sarà necessario che i professori possano inserire le votazioni della loro materia. Ogni utente per poter accedere al registro dovrà inserire User Name e PASSWORD. Sarebbe bello, ma non necessario, anche una interfaccia grafica, ma solo se non costasse troppo, perché andrebbe benissimo un interfaccia a linea di comando (da terminale).

Versione 1 avrà interfaccia utente da linea di comando
Versione 2 avrà autenticazione con PASSWORD dell'utente
Versione 3 (Opzionale) offrirà una interfaccia grafica.

##<b>Domande ulteriori per il cliente</b>
<p>D1. Quanti utenti possono accedere al registro contemporaneamente? 
Nella classe c'e' solo un computer da cui accedere al registro, quindi un utente alla volta potrà accedere al registro.</p>

##<b>Specifiche ESTERNE</b>
<p>E1. Registro Elettronico deve memorizzare in maniera non volatile le votazioni di ogni studente per ogni materia.</p>
<p>E2. La prima volta che si accede si deve fare la registrazione.</p>
<p>E3. Ci sono due categorie di utenti: studenti e professori.</p>
<p>E4. Non si può accedere da più computer contemporaneamente.</p>
<p>E5. Gli studenti per ogni materia hanno una casella che se cliccata mostra tutti i voti di quella materia. in fondo viene mostrata la media dei voti in rosso se è a rischio bocciatura mentre in verde se supera il 6.</p>
<p>E6. I professori possono vedere i voti di tutti gli studenti. In rosso verranno mostrati i voti negativi. Possono aggiungere o togliere i voti.</p>


##<b>Specifiche INTERNE</b>
<p>I1. Il Registro Elettronico verrà realizzato usando JAVA come linguaggio di programmazione.</p>
<p>I2. Tutti i dati verranno salvati nei file.</p>
<p>I3. La prima volta bisogna registrarsi inserendo una email e una password.</p>

##<b>Architettura</b>
