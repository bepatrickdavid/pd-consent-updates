# PD Consent: aggiornamenti

`updates.json` è il file che i siti con PD Consent leggono una volta al giorno per sapere se sono cambiati i dati dei cookie, i testi delle informative o le norme. Contiene solo dati e testi, nessun codice e nessun dato dei clienti.

Il file si genera da PD Consent con `npm run build`: non si modifica a mano.

- `version`: cambia con i dati dei cookie e i testi.
- `rules.version`: cambia quando una norma richiede un intervento sul sito. I siti mostrano "contatta lo sviluppatore" a chi li amministra.

I testi sono modelli e non sostituiscono la verifica di un consulente privacy.
