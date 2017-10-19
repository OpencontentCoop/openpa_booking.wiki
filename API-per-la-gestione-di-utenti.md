# Indice
* [Risorse disponibili](#risorse)
  * [Elenco delle sale e delle attrezzature](#elenco-sale)
  * [Inserimento di una sala o di una attrezzatura](#inserimento-nuova-sala)
* [Tipologie di oggetti](#tipologie-di-oggetti)
* [Richieste a nome di altri utenti](#richieste-alle-api-a-nome-di-un-altro-utente)

# Risorse
Tutte le risorse utilizzano il **JSON** come formato di richiesta e di risposta e richiedono autenticazione **Basic Auth**

## Creazione utente
#### `POST /api/bookinguser/v1/create`
Si aspetta un payload di tipo [UserInfoCreate](#userinfocreate) e restituisce un oggetto [UserInfo](#userinfo) o un [ErrorMessage](/OpencontentCoop/openpa_booking/wiki/API-per-le-prenotazioni-delle-sale-pubbliche#errormessage)

## Informazioni sull'utente
#### `GET /api/bookinguser/v1/get/$Email`

| Parametro | Descrizione |
|---|---|
| `$Email` | Email dell'utente  |

Restituisce un oggetto [UserInfo](#userinfo) o un [ErrorMessage](/OpencontentCoop/openpa_booking/wiki/API-per-le-prenotazioni-delle-sale-pubbliche#errormessage)

# Tipologie di oggetti

## UserInfoCreate
| Identificatore| Tipo di dato  | Descrizione                                 |
|:------------- |:---------------|:-----------------------------------------|
| name            | string       | Nome dell'utente (obbligatorio) |
| email            |  string       | Email dell'utente (obbligatorio) |
| password            | string       | Password dell'utente (obbligatorio) |

## UserInfo
| Identificatore| Tipo di dato  | Descrizione                                 |
|:------------- |:---------------|:-----------------------------------------|
| id            | int       | Id dell'utente |
| name            | string       | Nome dell'utente |
| email            |  string       | Email dell'utente  |

# Richieste alle api a nome di un altro utente
Per effettuare una richiesta "a nome di un altro utente" è necessario passare l'header HTTP custom `X-Booking-User` con l'id dell'utente da impersonificare.

Se l'utente loggato con Basic Auth ha i permessi di 'api super user' e esiste l'utente dichiarato in X-Booking-User, la richiesta verrà effettuata a nome dell'utente X-Booking-User.

Ad esempio:

### 1) Autenticato come super user, richiedo le informazioni sull'utente `demo_utilizzatore@opencontent.it`:

#### Request
```
curl --request GET \
  --url http://demo.prenotazioni.opencontent.it/api/bookinguser/v1/get/demo_utilizzatore@opencontent.it \
  --header 'authorization: Basic XXxXxXXxxXXXXxXXXX=='
```

#### Response
```
{
	"id": 6778,
	"name": "Utilizzatore Demo ",
	"email": "demo_utilizzatore@opencontent.it"
}
```

### 2) Autenticato come super user, richiedo a nome di `demo_utilizzatore@opencontent.it` (di cui ho ricavato l'id nella richiesta precedente) la lista delle prenotazioni:

#### Request
```
curl --request GET \
  --url http://demo.prenotazioni.opencontent.it/api/booking/v1/sala_pubblica/booking \
  --header 'authorization: Basic XXxXxXXxxXXXXxXXXX==' \
  --header 'x-booking-user: 6778' 
```

#### Response
```
{
	"query": "subrequest = 0 and raw[extra_booking_users_lk] in [6778] classes [prenotazione_sala] sort [published=>desc]",
	"nextPageQuery": null,
	"totalCount": 14,
	"searchHits": [
		{
			"metadata": {
				"id": 6874,
				"remoteId": "4f9c2e18b84b7cc0bed6f45b7d00076a",
				"mainNodeId": 5965,
				"ownerId": 6778,
				"ownerName": {
					"ita-IT": "Utilizzatore Demo "
				},
				"classIdentifier": "prenotazione_sala",
				"published": "2017-10-11T12:24:06+02:00",
				"modified": "2017-10-11T12:27:17+02:00",
				"languages": [
					"ita-IT"
				],
				"name": {
					"ita-IT": "Prenotazione Domenica, 15 Ottobre 2017 10:00:00 Domenica, 15 Ottobre 2017 12:00:00"
				},
				"bookingState": "booking.scaduto"
			},
			"data": {
				"ita-IT": {
					"purposeDescription": "<p>Riunione di condominio<\/p>",
					"userType": "Fascia C",
					"association": [],
					"start": "2017-10-15T10:00:00+02:00",
					"end": "2017-10-15T12:00:00+02:00",
					"recipientsDescription": null,
					"location": [
						{
							"id": 6719,
							"remoteId": "5025a11a99752e29ce4e21e2cdb0cc60",
							"classIdentifier": "sala_pubblica",
							"class": "http:\/\/demo.prenotazioni.opencontent.it\/api\/booking\/v1\/booking\/sala_pubblica",
							"languages": [
								"ita-IT"
							],
							"name": {
								"ita-IT": "Sala della Torre Romana"
							},
							"link": "http:\/\/demo.prenotazioni.opencontent.it\/api\/booking\/v1\/booking\/read\/6719"
						}
					],
					"patronageRequired": 0,
					"communicationServicesRequired": 0,
					"isSubRequest": 0,
					"price": {
						"value": 40,
						"vat_id": 1,
						"is_vat_included": 1
					}
				}
			}
		},
		[...]
	],
	"facets": []
}
```