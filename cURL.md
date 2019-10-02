### cURL usage

* Start: `curl --request POST https://events.aws.barchart.com/reports -H "Authorization: 'Basic YWRtaW46c2VjcmV0'" -d '{"filter": {"customer": "TGAM", "product": "WATCHLIST", "start": 1570011173902}}'`
* Availability: `curl https://events.aws.barchart.com/reports/JOB-408591b8-4159-4916-9381-5f85dd1c85a8/availability`
* Get: `curl https://events.aws.barchart.com/reports/JOB-408591b8-4159-4916-9381-5f85dd1c85a8 -H "Authorization: 'Basic ...'" -H "Accept: 'application/json'"`