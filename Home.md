# Richiesta del CLIENTE (ipotetico)
siamo una piccola scuola (1 classe sola), e vorremmo trasformare il registro da cartaceo a elettronico.
Il registro viene usato per il tracciamento e memorizzazione dei voti di ogni singolo studente.
Vorremmo che ci fossero due tipologie distinte di utenti (studenti e professori).
I professori hanno la possibilita' di consultare le votazioni di tutta la classe per studente e per materia, mentre gli studenti solamente i propri voti per materia. Per entrambi i professori e studenti, per ogni materia, viene visualizzato la media della votazione di tutta la classe. Per entrambi professori e studenti, viene calcolata la media di tutti i voti di tutte le materie per ogni studente e viene indicato la stato: PROMOSSO o  A RISCHIO DI BOCCIATURA (naturalmente nel caso l'utente sia uno studente, verrebbero visualizzati solo i dati che lo riguardano).
Sara' necessario che i professori possano inserire le votazioni della loro materia. 
Ogni utente per poter accedere al registro dovra' inserire User Name e PASSWORD.
Sarebbe bello, ma non necessario, anche una interfaccia grafica, ma solo se non costasse troppo, perche' andrebbe benissimo un interfaccia a linea di comando (da terminale).

## Versione 1 avra' interfaccia utente da linea di comando
## Versione 2 avra' autenticazione con PASSWORD dell'utente
## Versione 3 (Opzionale)  offrira' una interfaccia grafica.

### Esempio di domande ulteriori da chiedere al cliente:
* quanti utenti possono accedere al registro contemporaneamente?
Risposta Cliente: nella classe c'e' solo un computer da cui accedere al registro, quindi un utente alla volta potra' accedere al registro.

# Specifiche ESTERNE per Versione 1
E.1 Registro Elettronico deve memorizzare in maniera non volatile le votazioni di ogni studente per ogni materia

# Specifiche INTERNE
I.1 il Registro Elettronico verra' realizzato usando JAVA come linguaggio di programmazione

# Architettura

## Macro Blocchi
* interfaccia utente
* struttura dati

## scomposizione in componenti piu' semplici
Data la semplicita' del progetto i Macro Blocchi corrispondono ai componenti piu' semplici

