Tutte le risorse utilizzano il **JSON** come formato di risposta e richiedono autenticazione **Basic Auth**

## Elenco sale
Restituisce l'elenco delle sale pubbliche e delle attrezzature presenti nel sistema su cui è possibile effettuare una prenotazione
#### `GET /api/booking/v1/sala_pubblica/locations`

Restituisce un array di oggetti JSON di tipo [Location](#Location)

# Inserimento sala
Inserisce una sala pubblica o un'attrezzatura nel sistema
#### `POST /api/booking/v1/sala_pubblica/locations`


# Informazioni sulla sala
Restituisce le informazioni su una sala pubblica o un'attrezzatura presente nel sistema 
#### `GET /api/booking/v1/sala_pubblica/locations/$Id`


# Sale disponibili per giorno (dalle ore alle ore)
#### `GET /api/booking/v1/sala_pubblica/locations/availability/$Day/$From/$To`


# Disponibilità della sala per giorno (dalle ore alle ore)
#### `GET /api/booking/v1/sala_pubblica/locations/$Id/availability/$Day/$From/$To`


# Slot occupati per sala per periodo
#### `GET /api/booking/v1/sala_pubblica/locations/$Id/busy/$From/$To[?showAvailableSlots=true]`


# Inserimento prenotazione
#### `POST /api/booking/v1/sala_pubblica/booking`


# Lista prenotazioni
#### `GET /api/booking/v1/sala_pubblica/booking[?status=<status-identifier>]`


# Dettaglio prenotazione
#### `GET /api/booking/v1/sala_pubblica/booking/$Id`


# Inserimento di un commento alla prenotazione
#### `POST /api/booking/v1/sala_pubblica/booking/$Id/comment`

# Conferma della disponibilità ed eventuale gestione del costo
#### `POST /api/booking/v1/sala_pubblica/booking/$Id/available`

# Diniego della disponibilià
#### `POST /api/booking/v1/sala_pubblica/booking/$Id/deny`


# Approvazione prenotazione
#### `POST /api/booking/v1/sala_pubblica/booking/$Id/approve`

# Annullamento prenotazione
#### `POST /api/booking/v1/sala_pubblica/booking/$Id/expire`


# Conclusione positiva prenotazione (restituzione caparra)
#### `POST /api/booking/v1/sala_pubblica/booking/$Id/success`


# Conclusione negativa prenotazione (diniego caparra)
#### `POST /api/booking/v1/sala_pubblica/booking/$Id/fail`

# Tipologie di oggetti

#### Location
