Questo progetto è un’interfaccia HTML interattiva offline progettata per semplificare la gestione delle visite ambulatoriali reumatologiche, con particolare attenzione a:
	•	Referti ecografici strutturati
	•	Clinimetria completa
	•	Gestione delle infiltrazioni
	•	Conta articolare 66/68 tramite omino cliccabile
	•	Generazione automatica di referti discorsivi
	•	Esportazione dei dati in formato CSV per fini di ricerca

Il progetto nasce per velocizzare il lavoro quotidiano in ambulatorio e creare allo stesso tempo un database ordinato e analizzabile delle visite.

⸻

Funzionalità principali

🔎 1. Omino articolare cliccabile (Joint Count 66/68)
	•	Ogni articolazione è selezionabile con un clic.
	•	Le articolazioni selezionate vengono evidenziate.
	•	Ogni articolazione apre un pannello di compilazione con:
	•	GS (0–3)
	•	PD (0–3)
	•	Versamento
	•	Osteofiti
	•	Cartilagine
	•	Menischi
	•	CPPD ecografico (0–1)
	•	Note specifiche per articolazione (opzionale)
	•	Dati di infiltrazione (se presenti)

📋 2. Anagrafica intelligente
	•	È possibile incollare l’intera anagrafica dal gestionale (es. PDF SIO) in un unico campo.
	•	Il sistema estrae automaticamente: Nome, Cognome, CF, Data di nascita, Telefono, Accesso, ecc.
	•	È possibile modificare l’anagrafica in qualsiasi momento.

🩺 3. Clinimetria completa

Campi obbligatori per:
	•	VAS dolore
	•	Dolore notturno (sì/no)
	•	PGA
	•	PhGA
	•	Kellgren-Lawrence
	•	WOMAC (pain, stiffness, function)
	•	EUROQoL-5D
	•	Analgesici assunti
	•	Articolazione target
	•	Eventi avversi

💉 4. Infiltrazioni articolari

Per ogni articolazione:
	•	Tipo di acido ialuronico (basso/medio/alto PM, cross-linkato, altro)
	•	Corticosteroide associato (Triamcinolone acetonide/esacetonide, nessuno, altro)
	•	Volume iniettato
	•	Marca commerciale
	•	Dettagli integrati automaticamente sia nel referto sia nell’export CSV.

📝 5. Referto ecografico automatico
	•	Generazione dinamica di un referto discorsivo basato sui dati selezionati.
	•	Possibilità di modifica manuale in qualsiasi momento.
	•	Pulsante “Copia referto” per incollare direttamente nel gestionale.

📦 6. Esportazione Excel/CSV

Ogni visita genera una riga nel file ambulatorio.csv, che contiene:
	•	Anagrafica completa
	•	Tutti i parametri clinimetrici
	•	Dati ecografici per articolazione
	•	Dati sulle infiltrazioni
	•	Data della visita

È possibile:
	•	Esportare singola visita
	•	Esportare intero storico mensile
	•	Esportare intervalli di visite (funzione storico) senza creare doppioni

📚 7. Storico pazienti
	•	Visione delle visite precedenti per ogni paziente.
	•	Caricamento automatico della scheda precedente.
	•	Accesso a un archivio mensile delle visite.
	•	Esportazione massiva per ricerca.

⸻

Come utilizzare il sistema

1. Apri il file HTML

Apri semplicemente il file index.html nel browser (consigliato Chrome o Edge).

2. Incolla l’anagrafica del paziente

Nel campo dedicato incolla il blocco anagrafico copiato dal gestionale.

3. Seleziona le articolazioni sull’omino

Clicca sulle sedi da valutare → si aprirà un pannello per inserire i dati.

4. Compila la clinimetria

Tutti i campi principali sono obbligatori.

5. Aggiungi infiltrazioni (se presenti)

Compila il pannello relativo all’articolazione infiltrata.

6. Genera e copia il referto

Il referto si aggiorna in tempo reale. Premi “Copia referto”.

7. Salva ed esporta

Premi:
	•	Salva visita → aggiunge la riga al database, oltre che presente storage interno per recupero delle visite, fine clinico di follow-up e confronto visivo e veloce degli ultimi controlli
	•	Esporta CSV → genera il file ambulatorio.csv lo stesso ecxell viene aggioranto ad ogni nuova visitam utile pr estrazione di dati per ricerca
