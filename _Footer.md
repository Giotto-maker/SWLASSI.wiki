# smARTwanderig – DOCUMENTAZIONE

## Link a repository GitHub:
	https://github.com/Giotto-maker/SWLASSI

## Descrizione suddivisione attività tra componenti del gruppo di lavoro:
La struttura dell'applicazione è stata realizzata integrando le idee di tutti i membri del gruppo.
I tre componenti hanno partecipato alla pianificazione e alla stesura delle UserStories. 
Uno dei componenti si è occupato della gestione degli utenti. Si è quindi dedicato a realizzare il meccanismo di registrazione, autenticazione (login, login con Facebook, login con Google), modifica profilo e modifica password. Il lavoro è stato eseguito grazie l’utilizzo delle gemme devise ed omniauth. Lo stesso componente si è occupato di realizzare i Mockups e sulla base di questi si è dedicato a curare il front-end dell'applicazione. Ha poi posto la sua attenzione nella realizzazione di parte dei test realizzati con Cucumber e Capybara. Infine si è dedicato alla stesura della documentazione. 
…..

## User Sories
## Mockups
## Schema DB (modello ER)
Le entità presenti all’interno della nostra applicazione sono User e Artwork.
L’entità User è di base caratterizzata dai campi nome, cognome, categoria (necessaria per suggerimenti personalizzati di opere), username, email (chiave primaria), password e campo admin (booleano necessario per poter distinguere gli utenti in amministratori e non). A questi campi si aggiungono poi tutti quelli necessari per l’implementazione di funzionalità come remember me, reset password, session, utilizzo di omiauth. 

| Name | Surname | Category | Username | Email | Password | Admin |

Per quanto riguarda la risorsa Artwork, questa è cosi strutturata: 

| Voto | Valutazioni | Periodo | Nome | Indirizzo | Foto1 | Foto2 | Foto3 | Foto4 | Foto5 | Autore | Dimensioni | Categoria | Latitudine | 	Longitudine | 
														

## Struttura controllo degli accessi
## Piano dei test