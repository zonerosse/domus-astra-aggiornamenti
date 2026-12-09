# Domus Astra · aggiornamenti

Qui ci sono solo i file già pronti di Domus Astra per Windows, uno per ogni versione (sezione «Releases»).
Il programma guarda qui da solo e, se c'è una versione nuova, propone «Aggiorna adesso».

Il codice del programma non è qui.

## Come funziona

`ultima.json` dice qual è l'ultima versione, con i pezzi dello zip (`pezzi/<versione>/`, 45 MB l'uno, perché GitHub
non accetta file oltre i 100 MB) e l'impronta SHA-256 dello zip intero. Domus Astra lo legge, scarica i pezzi,
controlla l'impronta e si aggiorna. Le versioni vecchie si tolgono quando ne arriva una nuova.
