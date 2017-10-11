L'utente utilizzatore controlla l'elenco delle sale a disposizione:

```
curl --request GET \
  --url http://demo.prenotazioni.opencontent.it/api/booking/v1/sala_pubblica/locations \
  --header 'accept: application/json' \
  --header 'authorization: Basic ZGVtb191dGlsaXp6YXRvcmVAb3BlbmNvbnRlbnQuaXQ6ZGVtbw=='
```

Decide di prenotare la Sala della Torre Romana (id 6719) e controlla la disponibilità per il 15 ottobre dalle 10 alle 12:

```
curl --request GET \
  --url http://demo.prenotazioni.opencontent.it/api/booking/v1/sala_pubblica/locations/6719/availability/2017-10-15/10:00/12:00 \
  --header 'accept: application/json' \
  --header 'authorization: Basic ZGVtb191dGlsaXp6YXRvcmVAb3BlbmNvbnRlbnQuaXQ6ZGVtbw==' 
```

La risposta è `location_available: true`, procede perciò con la prenotazione:

```
curl --request POST \
  --url http://demo.prenotazioni.opencontent.it/api/booking/v1/sala_pubblica/booking \
  --header 'authorization: Basic ZGVtb191dGlsaXp6YXRvcmVAb3BlbmNvbnRlbnQuaXQ6ZGVtbw==' \
  --header 'content-type: application/json' \
  --data '{
	"locationId": 6719,
	"purposeDescription": "Riunione di condominio",
	"userType": "Fascia C",
	"dates": [
		{
			"start": 1508054400,
			"end": 1508061600
		}
	]
}'
```

Ricava dal SuccessMessage l'id di prenotazione: 6874
Aggiunge un commento alla prenotazione:

```
curl --request POST \
  --url http://demo.prenotazioni.opencontent.it/api/booking/v1/sala_pubblica/booking/6874/comment \
  --header 'authorization: Basic ZGVtb191dGlsaXp6YXRvcmVAb3BlbmNvbnRlbnQuaXQ6ZGVtbw==' \
  --header 'content-type: application/json' \
  --data '{
	"message": "Ecco qui un commento"
}'
```

Decide poi di annullare la prenotazione:
```
curl --request POST \
  --url http://demo.prenotazioni.opencontent.it/api/booking/v1/sala_pubblica/booking/6874/expire \
  --header 'authorization: Basic ZGVtb191dGlsaXp6YXRvcmVAb3BlbmNvbnRlbnQuaXQ6ZGVtbw==' \
  --header 'content-type: application/json' \
  --cookie eZSESSID=4t8vb9gsrdljjdj3gjnbbefhk6 \
  --data '{
	"message": "Ecco qui un commento"
}'
```

Url prenotazione: http://demo.prenotazioni.opencontent.it/openpa_booking/view/sala_pubblica/6874
