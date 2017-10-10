# Elenco sale
Restituisce l'elenco delle sale pubbliche e delle attrezzature presenti nel sistema su cui è possibile effettuare una prenotazione
#### Resource URL 
`GET /api/booking/v1/sala_pubblica/locations`


# Inserimento sala
Inserisce una sala pubblica o un'attrezzatura nel sistema
#### Resource URL 
`POST /api/booking/v1/sala_pubblica/locations`


# Informazioni sulla sala
Restituisce le informazioni su una sala pubblica o un'attrezzatura presente nel sistema 
#### Resource URL 
`GET /api/booking/v1/sala_pubblica/locations/$Id`


# Sale disponibili per giorno (dalle ore alle ore)
#### Resource URL 
`GET /api/booking/v1/sala_pubblica/locations/availability/$Day/$From/$To`


# Disponibilità della sala per giorno (dalle ore alle ore)
#### Resource URL 
`GET /api/booking/v1/sala_pubblica/locations/$Id/availability/$Day/$From/$To`


# Slot occupati per sala per periodo
#### Resource URL 
`GET /api/booking/v1/sala_pubblica/locations/$Id/busy/$From/$To[?showAvailableSlots=true]`


# Inserimento prenotazione
#### Resource URL 
`POST /api/booking/v1/sala_pubblica/booking`


# Lista prenotazioni
#### Resource URL 
`GET /api/booking/v1/sala_pubblica/booking[?status=<status-identifier>]`


# Dettaglio prenotazione
#### Resource URL 
`GET /api/booking/v1/sala_pubblica/booking/$Id`


# Inserimento di un commento alla prenotazione
#### Resource URL 
`POST /api/booking/v1/sala_pubblica/booking/$Id/comment`

# Conferma della disponibilità ed eventuale gestione del costo
#### Resource URL 
`POST /api/booking/v1/sala_pubblica/booking/$Id/available`

# Diniego della disponibilià
#### Resource URL 
`POST /api/booking/v1/sala_pubblica/booking/$Id/deny`


# Approvazione prenotazione
#### Resource URL 
`POST /api/booking/v1/sala_pubblica/booking/$Id/approve`

# Annullamento prenotazione
#### Resource URL 
`POST /api/booking/v1/sala_pubblica/booking/$Id/expire`


# Conclusione positiva prenotazione (restituzione caparra)
#### Resource URL 
`POST /api/booking/v1/sala_pubblica/booking/$Id/success`


# Conclusione negativa prenotazione (diniego caparra)
#### Resource URL 
`POST /api/booking/v1/sala_pubblica/booking/$Id/fail`

