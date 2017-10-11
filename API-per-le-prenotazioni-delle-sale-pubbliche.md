# Risorse
Tutte le risorse utilizzano il **JSON** come formato di richiesta e di risposta e richiedono autenticazione **Basic Auth**

## Elenco sale
Restituisce l'elenco delle sale pubbliche e delle attrezzature presenti nel sistema su cui è possibile effettuare una prenotazione
#### `GET /api/booking/v1/sala_pubblica/locations`
Restituisce un array di [Location](#location)

## Inserimento nuova sala
Inserisce una sala pubblica o un'attrezzatura nel sistema
#### `POST /api/booking/v1/sala_pubblica/locations`
Si aspetta un payload di tipo [LocationCreate](#locationcreate) e restituisce un [SuccessMessage](#successmessage) o un [ErrorMessage](#errormessage)

## Informazioni sulla sala
Restituisce le informazioni su una sala pubblica o un'attrezzatura presente nel sistema 
#### `GET /api/booking/v1/sala_pubblica/locations/$Id`
| Parametro | Descrizione |
|---|---|
| `$Id` | Id dell'oggetto Location  |

Restituisce un oggetto [Location](#location) o un [ErrorMessage](#errormessage)

## Sale disponibili per giorno (dalle ore alle ore)
Restituisce le sale e le attrezzature che nel periodo indicato non hanno prenotazioni in stato `booking.confermato`
#### `GET /api/booking/v1/sala_pubblica/locations/availability/$Day/$From/$To`
| Parametro | Descrizione |
|---|---|
| `$Day` | Giorno in formato `Y-n-j` (_esempio: 2017-10-11_) |
| `$From` | Ora in formato `H:i` (_esempio: 16:30_) |
| `$Day` | Ora in formato `H:i` (_esempio: 18:30_) |

Restituisce un oggetto [AvailabilityResult](#availabilityresult) o un [ErrorMessage](#errormessage)

## Disponibilità della singola sala per giorno (dalle ore alle ore)
#### `GET /api/booking/v1/sala_pubblica/locations/$Id/availability/$Day/$From/$To`
| Parametro | Descrizione |
|---|---|
| `$Id` | Id dell'oggetto Location  |
| `$Day` | Giorno in formato `Y-n-j` (_esempio: 2017-10-11_) |
| `$From` | Ora in formato `H:i` (_esempio: 16:30_) |
| `$Day` | Ora in formato `H:i` (_esempio: 18:30_) |

Restituisce un oggetto [AvailabilityResult](#availabilityresult) o un [ErrorMessage](#errormessage)

## Slot occupati per sala per periodo
#### `GET /api/booking/v1/sala_pubblica/locations/$Id/busy/$From/$To[?showAvailableSlots=true]`
| Parametro | Descrizione |
|---|---|
| `$Id` | Id dell'oggetto Location  |
| `$From` | Giorno in formato `Y-n-j` (_esempio: 2017-10-11_) |
| `$To` | Giorno in formato `Y-n-j` (_esempio: 2017-10-11_) |
| ?`showAvailableSlots` | Booleano true|false |

Restituisce un array di oggetti [SlotBusy](#slotbusy)
Se presente il parametro `showAvailableSlots` vengono restituiti anche oggetti [SlotAvailable](#slotavailable)

## Inserimento prenotazione
Inserisce una prenotazione nel sistema per l'utente corrente
#### `POST /api/booking/v1/sala_pubblica/booking`
Si aspetta un payload tipo [BookingCreate](#bookingcreate) e restituisce un [SuccessMessage](#successmessage) o un [ErrorMessage](#errormessage)

## Lista prenotazioni
Restituisce le prenotazioni per l'utente corrente
#### `GET /api/booking/v1/sala_pubblica/booking[?status=<status-identifier>]`
| Parametro | Descrizione |
|---|---|
| ?`status` | Stringa per filtrare secondo lo stato |

Restituisce un array di oggetti [Booking](#booking)

## Dettaglio prenotazione
#### `GET /api/booking/v1/sala_pubblica/booking/$Id`
| Parametro | Descrizione |
|---|---|
| `$Id` | Id dell'oggetto Booking  |

Restituisce un oggetto [Booking](#booking) o un [ErrorMessage](#errormessage)

## Inserimento di un commento alla prenotazione
Inserisce un commento alla prenotazione indicata dal parametro a nome dell'utente corrente
#### `POST /api/booking/v1/sala_pubblica/booking/$Id/comment`
Si aspetta un payload di tipo [MessageCreate](#messagecreate)
| Parametro | Descrizione |
|---|---|
| `$Id` | Id dell'oggetto Booking  |

Restituisce un [SuccessMessage](#successmessage) o un [ErrorMessage](#errormessage)

## Conferma della disponibilità ed eventuale gestione del costo
Cambia lo stato della prenotazione in `booking.confermato`

#### `POST /api/booking/v1/sala_pubblica/booking/$Id/available`
| Parametro | Descrizione |
|---|---|
| `$Id` | Id dell'oggetto Booking  |

Qualora la prenotazione richieda l'inserimento manuale del costo si aspetta un payload di tipo [Price](#price)
Restituisce un [SuccessMessage](#successmessage) o un [ErrorMessage](#errormessage)

## Diniego della disponibilià
Cambia lo stato della prenotazione in `booking.rifiutato`
#### `POST /api/booking/v1/sala_pubblica/booking/$Id/deny`
| Parametro | Descrizione |
|---|---|
| `$Id` | Id dell'oggetto Booking  |

Restituisce un [SuccessMessage](#successmessage) o un [ErrorMessage](#errormessage)

## Approvazione prenotazione
Cambia lo stato della prenotazione in `booking.confermato`
#### `POST /api/booking/v1/sala_pubblica/booking/$Id/approve`
| Parametro | Descrizione |
|---|---|
| `$Id` | Id dell'oggetto Booking  |

Restituisce un [SuccessMessage](#successmessage) o un [ErrorMessage](#errormessage)

## Annullamento prenotazione
Cambia lo stato della prenotazione in `booking.scaduto`
#### `POST /api/booking/v1/sala_pubblica/booking/$Id/expire`
| Parametro | Descrizione |
|---|---|
| `$Id` | Id dell'oggetto Booking  |

Restituisce un [SuccessMessage](#successmessage) o un [ErrorMessage](#errormessage)


## Conclusione positiva prenotazione (restituzione caparra)
Cambia lo stato della prenotazione in `booking.restituzione_ok`
#### `POST /api/booking/v1/sala_pubblica/booking/$Id/success`
| Parametro | Descrizione |
|---|---|
| `$Id` | Id dell'oggetto Booking  |

Restituisce un [SuccessMessage](#successmessage) o un [ErrorMessage](#errormessage)

## Conclusione negativa prenotazione (diniego caparra)
Cambia lo stato della prenotazione in `booking.restituzione_ko`
#### `POST /api/booking/v1/sala_pubblica/booking/$Id/fail`
| Parametro | Descrizione |
|---|---|
| `$Id` | Id dell'oggetto Booking  |

Restituisce un [SuccessMessage](#successmessage) o un [ErrorMessage](#errormessage)

# Tipologie di oggetti

## Location

| Identificatore| Tipo di dato  | Descrizione                                 |
|:------------- |:---------------|:--------------------------------------------|
| [metadata](#metadata)      | object        | Rappresentazione dei metadati del contenuto |
| [data](#data)          | object        | Rappresentazione dei dati del contenuto     |

#### Metadata

I metadati sono informazioni non riferibili al contentuto vero e proprio dell'oggetto ma al suo contesto. Attraverso i metadati è possibile raggiungere informazioni utiliu per la ricerca quali l'identificativo unico della risorsa, la classe di contenuto utilizzata, le date di pubblicazione e di modifica...

| Identificatore| Tipo di dato  | Descrizione                                 |
|:------------- |:---------------|:-----------------------------------------|
| id            | integer       | Id univoco del contenuto nel server API     |
| remoteId      | string        | Id univoco del contenuto nel server API impostato dal redattore o dal processo di importazione automatica: per design la sua lunghezza non può superare i 100 caratteri     |
| mainNodeId            | integer       | Id univoco del contenuto nell'alberatura del sito    |
| classIdentifier  | string       | Identificatore della classe di contenuto utilizzata dalla risorsa esposta     |
| published            | Date ISO 8601   | Data di pubblicazione del contenuto     |
| modified            | Date ISO 8601   | Data di ultima modifica del contenuto     |
| languages            | array   | Array degli identificatori di lingua delle traduzioni disponibili della risorsa esposta     |
| name | hash | Array associativo del nome della risorsa per ciascuna traduzione disponibile |

#### Data

| Identificatore| Tipo di dato  | Descrizione                                 |
|:------------- |:---------------|:--------------------------------------------|
| (Identificatore di lingua)      | object        | Rappresentazione degli attributi del contenuto |

La risorsa Data espone il contenuto informativo del Content per ciascuna traduzione disponibile. Ad ogni identificatore di lingua corrisponde da un oggetto chiave-valore dove ciascuna chiave è l'identificatore dell'attributo e ciascun valore è rappresentato da un tipo di dato primitivo o strutturato. Si può accedere alla definizione di ciascun tipo di contenuto da  http://<dominio-dell-ente>/openpa/classes

## LocationCreate

## SuccessMessage

## ErrorMessage

## AvailabilityResult

## SlotBusy

## SlotAvailable

## Booking

## BookingCreate

## Message

## MessageCreate

## Price