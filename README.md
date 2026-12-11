# T2: The Timer

Timer a conto alla rovescia in un unico file HTML, utilizzabile su computer, iPhone e Android come web app.

**Funzioni:** preset rapidi da 1 a 60 minuti, anche cumulabili; impostazione manuale di ore e minuti; avvio, pausa e reset; barra di avanzamento; allarme con cinque suoni e vibrazione; tempo trascorso dopo la scadenza; italiano e inglese; tema chiaro e scuro; schermo intero e sempre acceso.

**Architettura:** applicazione solo client, senza backend né build. HTML, JavaScript puro e CSS Tailwind precompilato stanno in `index.html`. Il tempo deriva dall'orologio di sistema, l'audio dalla Web Audio API, lo schermo acceso dalla Wake Lock API. Layout adattivo.
