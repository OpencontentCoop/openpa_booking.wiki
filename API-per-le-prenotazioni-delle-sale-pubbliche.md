# Elenco sale
Restituisce l'elenco delle sale pubbliche e delle attrezzature presenti nel sistema su cui è possibile effettuare una prenotazione
#### Resource URL 
`GET /api/booking/v1/sala_pubblica/locations`
#### Resource Info
| Response format | JSON |
|---|---|
| Requires authentication? | Yes (Basic Auth)  |

# Inserimento sala
Inserisce una sala pubblica o un'attrezzatura nel sistema
#### Resource URL 
`POST /api/booking/v1/sala_pubblica/locations`
#### Resource Info
| Response format | JSON |
|---|---|
| Requires authentication? | Yes (Basic Auth)  |

# Informazioni sulla sala
Restituisce le informazioni su una sala pubblica o un'attrezzatura presente nel sistema 
#### Resource URL 
`GET /api/booking/v1/sala_pubblica/locations/$Id`

#### Resource Info
| Response format | JSON |
|---|---|
| Requires authentication? | Yes (Basic Auth)  |

# Sale disponibili per giorno (dalle ore alle ore)
#### Resource URL 
`GET /api/booking/v1/sala_pubblica/locations/availability/$Day/$From/$To`

#### Resource Info
| Response format | JSON |
|---|---|
| Requires authentication? | Yes (Basic Auth)  |

# Disponibilità della sala per giorno (dalle ore alle ore)
#### Resource URL 
`GET /api/booking/v1/sala_pubblica/locations/$Id/availability/$Day/$From/$To`

#### Resource Info
| Response format | JSON |
|---|---|
| Requires authentication? | Yes (Basic Auth)  |

# Slot occupati per sala per periodo
#### Resource URL 
`GET /api/booking/v1/sala_pubblica/locations/$Id/busy/$From/$To[?showAvailableSlots=true]`

#### Resource Info
| Response format | JSON |
|---|---|
| Requires authentication? | Yes (Basic Auth)  |

# Inserimento prenotazione
#### Resource URL 
`POST /api/booking/v1/sala_pubblica/booking`

#### Resource Info
| Response format | JSON |
|---|---|
| Requires authentication? | Yes (Basic Auth)  |

# Lista prenotazioni
#### Resource URL 
`GET /api/booking/v1/sala_pubblica/booking[?status=<status-identifier>]`

#### Resource Info
| Response format | JSON |
|---|---|
| Requires authentication? | Yes (Basic Auth)  |

# Dettaglio prenotazione
#### Resource URL 
`GET /api/booking/v1/sala_pubblica/booking/$Id`

#### Resource Info
| Response format | JSON |
|---|---|
| Requires authentication? | Yes (Basic Auth)  |

# Inserimento di un commento alla prenotazione
#### Resource URL 
`POST /api/booking/v1/sala_pubblica/booking/$Id/comment`

#### Resource Info
| Response format | JSON |
|---|---|
| Requires authentication? | Yes (Basic Auth)  |

# Conferma della disponibilità ed eventuale gestione del costo
#### Resource URL 
`POST /api/booking/v1/sala_pubblica/booking/$Id/available`

#### Resource Info
| Response format | JSON |
|---|---|
| Requires authentication? | Yes (Basic Auth)  |

# Diniego della disponibilià
#### Resource URL 
`POST /api/booking/v1/sala_pubblica/booking/$Id/deny`

#### Resource Info
| Response format | JSON |
|---|---|
| Requires authentication? | Yes (Basic Auth)  |

# Approvazione prenotazione
#### Resource URL 
`POST /api/booking/v1/sala_pubblica/booking/$Id/approve`

#### Resource Info
| Response format | JSON |
|---|---|
| Requires authentication? | Yes (Basic Auth)  |

# Annullamento prenotazione
#### Resource URL 
`POST /api/booking/v1/sala_pubblica/booking/$Id/expire`

#### Resource Info
| Response format | JSON |
|---|---|
| Requires authentication? | Yes (Basic Auth)  |

# Conclusione positiva prenotazione (restituzione caparra)
#### Resource URL 
`POST /api/booking/v1/sala_pubblica/booking/$Id/success`

#### Resource Info
| Response format | JSON |
|---|---|
| Requires authentication? | Yes (Basic Auth)  |

# Conclusione negativa prenotazione (diniego caparra)
#### Resource URL 
`POST /api/booking/v1/sala_pubblica/booking/$Id/fail`

#### Resource Info
| Response format | JSON |
|---|---|
| Requires authentication? | Yes (Basic Auth)  |