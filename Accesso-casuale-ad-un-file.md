## Accesso casuale ad un file
L'oggetto File è dotato di un metodo che permette di accedere in modo casuale al file stesso. La sintassi è:

`file.seek(<offset>,[<pdinizio>])`
dove:
* offset è un intero che indica dove posizionarsi;
* pdinizio può assumere tre valori (0,1,2) che indicano da dove contare l'offset (inizio file, posizione corrente, fine file) [facoltativo].