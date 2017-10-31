# Indice
* [Risorse disponibili](#risorse)
  * [Elenco delle sale e delle attrezzature](#elenco-sale)
  * [Inserimento di una sala o di una attrezzatura](#inserimento-nuova-sala)
  * [Dettaglio sala o attrezzatura](#informazioni-sulla-sala)
  * [Elenco disponibilità sale](#elenco-sale-disponibili-per-giorno-dalle-ore-alle-ore)
  * [Elenco disponibilità sala](#disponibilit%C3%A0-della-singola-sala-per-giorno-dalle-ore-alle-ore)
  * [Calendario prenotazioni](#slot-occupati-per-sala-per-periodo)
  * [Inserimento prenotazione](#inserimento-prenotazione)
  * [Lista prenotazioni](#lista-prenotazioni)
  * [Dettaglio prenotazione](#dettaglio-prenotazione)
  * [Inserimento di un commento a una prenotazione](#inserimento-di-un-commento-alla-prenotazione)
  * [Conferma prenotazione](#conferma-della-disponibilit%C3%A0-ed-eventuale-gestione-del-costo)
  * [Rifiuto prenotazione](#diniego-della-disponibili%C3%A0)
  * [Approvazione prenotazione](#approvazione-prenotazione)
  * [Annullamento prenotazione](#annullamento-prenotazione)
  * [Conclusione positiva prenotazione](#conclusione-positiva-prenotazione-restituzione-caparra)
  * [Conclusione negativa prenotazione](#conclusione-negativa-prenotazione-diniego-caparra)
* [Tipologie di oggetti](#tipologie-di-oggetti)
* [Stati della prenotazione](#stati-prenotazione)
* [Esempio di utilizzo](/OpencontentCoop/openpa_booking/wiki/Esempio-utilizzo-API)
# Risorse
Tutte le risorse utilizzano il **JSON** come formato di richiesta e di risposta e richiedono autenticazione **Basic Auth**

Per effettuare richieste a nome di altri utenti vedi [il paragrafo dedicato](/OpencontentCoop/openpa_booking/wiki/API-per-la-gestione-di-utenti#richieste-alle-api-a-nome-di-un-altro-utente)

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

## Elenco sale disponibili per giorno (dalle ore alle ore)
Restituisce le sale e le attrezzature che nel periodo indicato non hanno prenotazioni in stato `booking.confermato`
#### `GET /api/booking/v1/sala_pubblica/locations/availability/$Day/$From/$To[?LocationId=6719&Destination=dibattiti&NumberOfPlaces=2]`
| Parametro | Descrizione |
|---|---|
| `$Day` | Giorno in formato `Y-n-j` (_esempio: 2017-10-11_) |
| `$From` | Ora in formato `H:i` (_esempio: 16:30_) |
| `$Day` | Ora in formato `H:i` (_esempio: 18:30_) |
| `?LocationId` | integer Location Id (_esempio: 6719_) |
| `?Destination` | string Testo da cercare in destinazione d'uso (_esempio: dibattiti_) |
| `?NumberOfPlaces` | integer Valore range numero posti: 1 = da 0 a 100, 2 = da 100 a 300, 3 = da 300 a 400, 4 = da 400 in su (_esempio: 1_) |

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

La risorsa Data espone il contenuto informativo del Content per ciascuna traduzione disponibile. Ad ogni identificatore di lingua corrisponde da un oggetto chiave-valore dove ciascuna chiave è l'identificatore dell'attributo e ciascun valore è rappresentato da un tipo di dato primitivo o strutturato. Si può accedere alla definizione di ciascun tipo di contenuto da  http://dominio-dell-ente/openpa/classes

## LocationCreate

| Identificatore| Tipo di dato  | Descrizione                                 |
|:------------- |:---------------|:--------------------------------------------|
| metadata.classIdentifier     | string        | Tipo di contenuto (sala_pubblica o attrezzatura_sala) |
| metadata.remoteId          | string (max 100)        | Id univoco remoto     |
| data.`<language>`.*          | mixed        | Contenuto di ciascun attributo del contenuto     |

Esempio in cURL:

```
curl --request POST \
  --url http://<domain>/api/booking/v1/sala_pubblica/locations \
  --header 'authorization: Basic YWRtaW46Z2FicmljZWNlaw==' \
  --header 'content-type: application/json' \
  --data '{
	"metadata": {
		"classIdentifier": "sala_pubblica",
		"remoteId": "uniqueremoteid"
	},
	"data": {
		"ita-IT": {
			"titolo": "Aula Magna Pro Loco",
			"indirizzo": "Via Mario Rossi n. 2",
			"localita": "Trento",
			"cap": "38122",
			"referente": "Ufficio Servizi al Cittadino",
			"telefono": "0464.123456",
			"fax": "0464.123456",
			"email": "proloco@example.com",
			"destinazione_uso": "sala pubblica",
			"descrizione": "<p>Il Comune concede l’utilizzo delle sale pubbliche comunali per attività di interesse pubblico e collettivo.<\/p><p><strong>L’aula magna potrà essere concessa a terzi richiedenti solo al di fuori dell’orario dell’attività scolastica.<\/strong><\/p><p><strong>Per l’utilizzo della struttura, l’Amministrazione Comunale, prima di rilasciare autorizzazione, dovrà ottenere parere favorevole da parte dell’Istituto.<\/strong><\/p><p>Possono ottenere la concessione della suddetta struttura i singoli Enti, Associazioni, Organismi e persone fisiche che perseguono le finalità sopraesposte.<\/p><p>Il Comune rilascia la concessione all’uso comunicando l’importo del rimborso, secondo le tariffe vigenti al momento della richiesta.<\/p><p>Come previsto dal Regolamento, la tariffa ridotta sarà applicata per attività di promozione culturale, sportiva e ricreativa.<\/p><p>La tariffa intera sarà applicata per attività promosse con scopo di lucro, propagandistico e partitico, nonché ad associazioni di categoria.<\/p><p>Nell’utilizzo delle strutture concesse dovranno essere osservate le seguenti disposizioni:<\/p><ul><li>uso corretto delle strutture e conservazione dell’ordine esistente;<\/li>\n\n<li>segnalazione immediata al responsabile della struttura di eventuali danni riscontrati o provocati;<\/li><li>limitazione stretta all’occupazione degli spazi concessi;<\/li><li>rispetto delle norme di convivenza civile ed in particolare della Legge 11.11.1975, n. 584.<\/li></ul>\n<p>Nel calendario on-line verranno evidenziati gli orari degli utilizzi già prenotati.<\/p>",
			"numero_posti": "300",
			"modalita_richiesta": "On line o cartacea presso l'\''Ufficio Servizi al Cittadino",
			"costi": "<p>Si applicano le tariffe previste dalladelibera di Giunta Comunale <\/p><p><strong>periodo estivo<\/strong> (dal 15\/04 al 15\/10) tariffa intera € 40,00, tariffa ridotta € 20,00<\/p><p><strong>periodo invernale<\/strong> (dal 16\/10 al 14\/04) tariffa intera € 45,00, tariffa ridotta € 25,00<\/p>",
			"gps": {
				"latitude": 45.759113,
				"longitude": 10.996377,
				"address": "Trentino-Alto Adige, 38061, Italia"
			},
			"price": {
				"value": 0,
				"vat_id": 1,
				"is_vat_included": 1
			},
			"manual_price": 0,
			"opening_hours": [
				{
					"0": "",
					"1": "07:00-22:00",
					"2": "07:00-22:00",
					"3": "07:00-22:00",
					"4": "07:00-22:00",
					"5": "14:00-22:00",
					"6": "07:00-22:00"
				}
			],
			"closing_days": [
				{
					"day": "25-12-2017"
				}
			],
			"price_range": [
				{
					"identifier": "associazione",
					"description": "Prezzo per le associzioni",
					"price": "10"
				},
				{
					"identifier": "privato",
					"description": "Prezzo per il provato",
					"price": "50"
				}
			]
		}
	}
}'
```


## SuccessMessage
| Identificatore| Tipo di dato  | Descrizione                                 |
|:------------- |:---------------|:--------------------------------------------|
| result.message     | string        | Messaggio (success) |
| result.method         | string       | Metodo applicato (create, update)     |
| result.content          | mixed        | Contenuto generato  |

Esempio response:
```
{
    "result": {
        "message": "success",
        "method": "update",
        "content": { ... }
    }
}
```

## ErrorMessage
| Identificatore| Tipo di dato  | Descrizione                                 |
|:------------- |:---------------|:--------------------------------------------|
| error_type     | string        | Tipologia dell'errore |
| error_message         | string       | Descrizione dell'errore    |

Esempio request errata:
```
curl --request POST \
  --url http://<domain>/api/booking/v1/sala_pubblica/locations \
  --header 'authorization: Basic YWRtaW46Z2FicmljZWNlaw==' \
  --header 'content-type: application/json' \
  --data '{
	"metadata": {
		"classIdentifier": "sala_pubbbblica"
	}
}'
```
Response:
```
{
    "error_type": "InvalidArgumentException",
    "error_message": "Content 'sala_pubbbblica' not allowed"
}
```
## AvailabilityResult
| Identificatore| Tipo di dato  | Descrizione                                 |
|:------------- |:---------------|:--------------------------------------------|
| result.request     | object        | Informazioni sulla richiesta |
| result.geojson          | [AvailabilityGeoJson](#availabilitygeojson)        | GeoJson FeatureCollection     |
| result.locations         | array di [AvailabilityLocation](#availabilitylocation)      | Locations trovate  |

#### AvailabilityGeoJson
L'oggetto utilizza [GeoJSON](https://tools.ietf.org/html/rfc7946) popolando in `properties.location` l'oggetto [AvailabilityLocation](#availabilitylocation)

#### AvailabilityLocation
L'oggetto estende [Location](#location) aggiungendo i valori:

| Identificatore| Tipo di dato  | Valore e descrizione                                 |
|:------------- |:---------------|:--------------------------------------------|
| is_availability_request     | boolean        | true |
| location_available     | boolean        | true |
| location_self_booked     | int        | |
| location_bookings     | int        | |
| location_busy_level     | int        | |
| ~~stuff_available~~     | boolean        | al momento non utilizzato |
| ~~stuff_bookings~~     | int        | al momento non utilizzato |
| ~~stuff_busy_level~~     | int        | al momento non utilizzato |
| ~~stuff_global_busy_level~~     | int        | al momento non utilizzato |


## SlotBusy
| Identificatore| Tipo di dato  | Valore e descrizione                                 |
|:------------- |:---------------|:--------------------------------------------|
| id     | int        | Id della risorsa Booking |
| url     | string        | Link alla risorsa Booking |
| type     | string        | 'booking' |
| is_current_user_booking     | boolean        | Identifica se la risorsa appartiene all'utente corrente |
| title     | string        | Nome dello stato |
| status     | string        | Identificativo dello stato |
| start     | Date ISO 8601     | Inizio prenotazione |
| end     | Date ISO 8601     | Fine prenotazione |

## SlotAvailable
| Identificatore| Tipo di dato  | Valore e descrizione                                 |
|:------------- |:---------------|:--------------------------------------------|
| type     | string        | 'availability' |
| start     | Date ISO 8601     | Inizio periodo prenotabile |
| end     | Date ISO 8601     | Fine periodo prenotabile |


## Booking

| Identificatore| Tipo di dato  | Descrizione                                 |
|:------------- |:---------------|:-----------------------------------------|
| metadata.id            | integer       | Id univoco del contenuto nel server API     |
| metadata.remoteId      | string        | Id univoco del contenuto nel server API impostato dal redattore o dal processo di importazione automatica: per design la sua lunghezza non può superare i 100 caratteri     |
| metadata.mainNodeId            | integer       | Id univoco del contenuto nell'alberatura del sito    |
| metadata.ownerId            | integer       | Id univoco del creatore della risorsa    |
| metadata.ownerName            | hash       | Array associativo del nome del creatore della risorsa per ciascuna traduzione disponibile   |
| metadata.classIdentifier  | string       | Identificatore della classe di contenuto utilizzata dalla risorsa esposta     |
| metadata.published            | Date ISO 8601   | Data di pubblicazione del contenuto     |
| metadata.modified            | Date ISO 8601   | Data di ultima modifica del contenuto     |
| metadata.languages            | array   | Array degli identificatori di lingua delle traduzioni disponibili della risorsa esposta     |
| metadata.name | hash | Array associativo del nome della risorsa per ciascuna traduzione disponibile |
| data.<language>.purposeDescription            | string  | Descrizione dello scopo della prenotazione     |
| data.<language>.userType            | string  |  Identificativo della tipologia di utilizzatore secondo l'attributo `price_range` della location |
| data.<language>.association            | array  |  Array di metadata di classe Associazione    |
| data.<language>.start            | Date ISO 8601  |   Inizio periodo prenotato   |
| data.<language>.end            | Date ISO 8601  |   Fine periodo prenotato   |
| data.<language>.recipientsDescription            | string  |  Descrizione dei destinatari    |
| data.<language>.location            |  object |  metadata Location    |
| data.<language>.price            | object  |  Costo della sala    |
| data.<language>.patronageRequired            | boolean  |   Richiesta di patrocinio   |
| data.<language>.communicationServicesRequired            | boolean  |   Richiesta di servizi di comunicazione   |
| data.<language>.isSubRequest            | boolean  |  True se la richiesta è stata inserita contestualmente ad un'altra richiesta   |
| data.<language>.subRequests            |  array |  Se la richiesta è la richiesta principale sono qui esposti gli id delle risorse Booking inserite contestualmente |
| data.<language>.parentRequest            | int  | Se la richiesta è stata inserita contestualmente ad un'altra richiesta, è qui esposto l'id della risorsa Booking principale     |

## BookingCreate

| Identificatore| Tipo di dato  | Descrizione                                 |
|:------------- |:---------------|:-----------------------------------------|
| locationId            | integer       | Id univoco della risorsa Location  (obbligatorio)   |
| dates            | array       | array di [DateTime](#date)   (obbligatorio)  |
| purposeDescription            | string       | Descrizione dello scopo della prenotazione (obbligatorio)    |
| userType            | string       | Identificativo della tipologia di utilizzatore secondo l'attributo `price_range` della location (obbligatorio se la Location utilizza la strategia di prezzo per tipologia di utilizzatore     |
| associationId            | int       | Id del contenuto di tipo Associazione (facoltativo)    |
| recipientsDescription          | string       | Descrizione dei destinatari (facoltativo)    |
| patronageRequired          | boolean       | Richiesta di patrocinio (facoltativo)    |
| communicationServicesRequired          | boolean       | Richiesta di servizi di comunicazione (facoltativo)    |

#### DateTime
| Identificatore| Tipo di dato  | Descrizione                                 |
|:------------- |:---------------|:-----------------------------------------|
| start            | integer       | Unix timestamp    |
| end            | integer       | Unix timestamp    |

Esempio di richiesta:
```
curl --request POST \
  --url http://<domain>/api/booking/v1/sala_pubblica/booking \
  --header 'authorization: Basic bHVjYUBvcGVuY29udGVudC5pdDp0ZXN0' \
  --header 'content-type: application/json' \
  --cookie eZSESSID=cc19dd0ee58408eff309453edb061daf \
  --data '{
	"locationId": 19051,
	"purposeDescription": "Riunione di condominio",
	"userType": "associazione",
	"dates": [
		{
			"start": 1507970000,
			"end": 1507975000
		},
		{
			"start": 1507970000,
			"end": 1507975000
		},
		{
			"start": 1507970000,
			"end": 1507975000
		}
	]
}'
```
## Message
| Identificatore| Tipo di dato  | Descrizione                                 |
|:------------- |:---------------|:-----------------------------------------|
| author            | string       | Nome dell'autore |
| created            |  Date ISO 8601       | Data di creazione |
| message            | string       | Testo del commento |

## MessageCreate
| Identificatore| Tipo di dato  | Descrizione                                 |
|:------------- |:---------------|:-----------------------------------------|
| message            | string       | Testo del commento (obbligatorio) |

## Price
| Identificatore| Tipo di dato  | Descrizione                                 |
|:------------- |:---------------|:-----------------------------------------|
| price            | float       | Costo della prenotazione  (obbligatorio se Location utilizza la strategia di prezzo manuale) |


# Stati prenotazione

| Identificatore| Descrizione  |
|:------------- |:---------------|
| booking.in_attesa_di_approvazione            |    Prenotazione inserita dall'utente    |
| booking.in_attesa_di_pagamento            |    Prenotazione accettata da operatore e in attesa del pagamento dell'utente    |
| booking.in_attesa_di_verifica_pagamento            |  Pagamento effettuato dall'utente in attesa di essere validato da operatore      |
| booking.confermato            |    Prenotazione effettuata, pagata e approvata    |
| booking.rifiutato            |    Prenotazione rifiutata da operatore    |
| booking.scaduto            |   Prenotazione annullata da utente o da operatore    |
| booking.restituzione_ok            |   A utilizzo concluso della Location, viene restituita la caparra    |
| booking.restituzione_ko            |   A utilizzo concluso della Location, non viene restituita la caparra     |