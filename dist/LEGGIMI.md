# APK pronte all'uso

## Tenerla aggiornata con Obtainium

Obtainium guarda le **release** di GitHub, non i file di questa cartella.
Nel repository ci sono due app diverse - il launcher del tablet e l'app dei
genitori - quindi ognuna ha le sue release, con il tag che dice quale:
`genitori-1.0.7` e `launcher-1.0.12`. Una release sola per tutte e due
avrebbe un numero di versione solo, e sarebbe sbagliato per una delle due.

In Obtainium, "Aggiungi app":

| campo | valore |
|---|---|
| URL | `https://github.com/tonym961/StarKid` |
| Filtro per nome dell'APK (regex) | `StarKid-Genitori-.*\.apk` |
| Filtro per titolo della release (regex) | `^StarKid Genitori` |

I due filtri servono tutti e due: senza il primo, Obtainium scaricherebbe
l'APK del launcher, che e un'altra app; senza il secondo, prenderebbe come
"ultima versione" una release del launcher e crederebbe di essere indietro.

Il repository e pubblico, quindi non serve nessun token in Obtainium.

**Come si pubblica una release**, dalla radice del progetto:

    GITHUB_TOKEN=... ./strumenti/pubblica-release.sh genitori 1.0.7

Il token serve a GitHub per creare la release e si passa nell'ambiente: non
sta nello script e non va scritto in nessun file del repository. Lo script
rifiuta di sovrascrivere una release che esiste gia - chi l'ha scaricata ha
quella, e non si cambia sotto i piedi a nessuno.

L'aggiornamento dentro l'app (dalla 1.0.3) guarda sia le release sia questa
cartella, quindi funziona in tutti e due i casi. Obtainium, che sta fuori,
vede solo le release: se ne pubblichi una, aggiornala anche qui.


Qui stanno le build firmate che si installano senza compilare niente. Ci sono
perche l'app dei genitori non passa dal Play Store: la si scarica da qui, la si
mette sul telefono e si apre.

## StarKid-1.0.12.apk - il launcher del tablet

Attenzione: questa **non** e l'app dei genitori. E il launcher che sta sul
tablet del bambino. Prima non stava qui perche si installa col cavo; c'e
adesso perche un tablet lontano si aggiorna a mano, e per averlo a portata
quando il cavo non c'e.

Nuova la riga **Riprendi** in cima alla schermata del bambino: le ultime
quattro app permesse che ha aperto oggi, un tocco per tornarci. Serve perche
dentro il kiosk le app recenti Android non le sa dare da sole: o le da
insieme alla barra di sistema - che ha dentro il tasto che apre *tutte* le
app del tablet - o niente. Questa riga ha dentro solo le app che il genitore
ha permesso, e la barra resta spenta. Non c'e finche non c'e niente da
riprendere, cioe ogni mattina prima della prima app aperta.

| | |
|---|---|
| pacchetto | `it.iotatec.starkid` |
| versione | 1.0.12 (versionCode 12) |
| Android minimo | 8.0 (API 26) |
| firma | `CN=StarKid, O=iotatec, C=IT` |
| SHA-256 del certificato | `89c9079434625bbbd4d70327807d9184d7e122210291de298462c6917781f9d5` |
| SHA-256 del file | `a144c17896811d3e7a1a9adc342cfa0fd843170119d00e4740410f48992c594a` |

**Come si installa.** Col cavo, se il tablet si raggiunge:

    adb install -r dist/StarKid-1.0.12.apk

Oppure a mano dal tablet, aprendo il file: la firma e la stessa, quindi
Android la installa sopra quella che c'e e non si perde niente -
configurazione, PIN, ruolo di Device Owner e kiosk restano. Durante
l'aggiornamento il kiosk si apre per un attimo, perche Android ferma l'app:
si richiude da solo in pochi secondi, appena il launcher riparte.

Il launcher **non si aggiorna da solo**, a differenza dell'app dei genitori:
un aggiornamento scaricato da se stesso vorrebbe dire che l'app che tiene
chiuso il tablet si ferma da sola, e quel momento non lo deve decidere lei.

## StarKid-Genitori-1.0.7.apk

C'e una schermata **Impostazioni**, dal tasto in alto nell'elenco, con dentro
il **controllo aggiornamenti a mano**. Serviva perche il controllo automatico
parte una volta per avvio: con l'app rimasta aperta, una versione pubblicata
nel frattempo non la vedeva nessuno, e da fuori sembrava che
l'aggiornamento automatico non funzionasse. Da li si chiede adesso, e
soprattutto si legge la risposta - compresa "questa e gia l'ultima versione",
che prima non la diceva nessuno. Se GitHub non risponde lo dice, invece di
far credere che non ci sia niente di nuovo.

Le **app permesse si spuntano da un elenco**, con nome e icona vera, invece
di scrivere `com.esempio.app` a mano. L'elenco lo dichiara il tablet: ci sono
anche le app di sistema, perche sono proprio quelle che un genitore vuole
poter decidere di non permettere. Il campo per scriverne una a mano resta,
chiuso, per un'app non ancora installata.

E i testi hanno **gli accenti**: "Questo tablet e aperto" si leggeva come una
frase a meta.

| | |
|---|---|
| pacchetto | `it.iotatec.starkid.genitore` |
| versione | 1.0.7 (versionCode 7) |
| Android minimo | 8.0 (API 26) |
| firma | `CN=StarKid, O=iotatec, C=IT` |
| SHA-256 | `95c8a42f74c545d1a9be7278ce37e1afac9cd3c76a01b84ff655c9b358320b2a` |

## StarKid-Genitori-1.0.5.apk

Il **blocco del tablet si fa dall'elenco**, senza aprire la scheda: un bottone
per tablet, che dice "Chiudi il tablet adesso" o "Riapri" e parte subito.
Nella scheda il blocco e salito in cima, sempre con un bottone che non
aspetta il salvataggio in fondo.

Fra le spie ce n'e una nuova, **"Kiosk in funzione adesso"**: dice se il
tablet e chiuso su StarKid in questo momento, che non e la stessa cosa di
"il kiosk risulta acceso". Finche non c'era, un tablet poteva risultare
chiuso da qui mentre era aperto in mano al bambino.

| | |
|---|---|
| pacchetto | `it.iotatec.starkid.genitore` |
| versione | 1.0.5 (versionCode 5) |
| Android minimo | 8.0 (API 26) |
| firma | `CN=StarKid, O=iotatec, C=IT` |
| SHA-256 | `0de89d5a19f1f582c85c4ceb14c6177de56d1256dfb1d8a2fe549a13b47d0ca6` |

Dalla 1.0.3 l'app si aggiorna da sola, quindi questa arriva senza che tu
debba scaricare niente - **a patto di avere gia la 1.0.3 o piu**. Chi ha la
1.0.2 o meno deve installarla a mano un'ultima volta.

## StarKid-Genitori-1.0.3.apk

Dalla 1.0.3 l'app **si aggiorna da sola**: guarda in questa cartella e nelle
release del repository, e quando trova una versione piu alta la propone. Non
installa niente di nascosto - apre l'installatore di Android, che chiede - e
prima controlla che l'APK sia firmato con la stessa chiave di quella in
esecuzione. Quindi questa e l'ultima volta che serve scaricarla a mano.

Nuovo anche il **blocco a distanza in cima alla scheda del tablet**, con un
bottone che agisce subito senza passare dal salvataggio in fondo.

| | |
|---|---|
| pacchetto | `it.iotatec.starkid.genitore` |
| versione | 1.0.3 (versionCode 3) |
| Android minimo | 8.0 (API 26) |
| firma | `CN=StarKid, O=iotatec, C=IT` |
| SHA-256 | `40adbd514ff619472294e11c9bde6ad368359f9c4e87edb3bdcbccf799155e3b` |

**Come si pubblica una versione nuova.** Basta mettere l'APK qui dentro col
nome `StarKid-Genitori-<versione>.apk` e fare push: l'ultimo numero della
versione e il versionCode, ed e quello che le app installate confrontano. In
alternativa si allega lo stesso file a una release, che l'app guarda
ugualmente. Il nome del file conta: fuori da quello schema non viene visto.

## StarKid-Genitori-1.0.2.apk

L'app di gestione per il telefono del genitore: la stessa cosa che fa la web UI,
ma a portata di tasca. Elenco dei tablet, configurazione, storico delle
revisioni, blocco e sblocco a distanza, QR di arruolamento.

Dalla 1.0.2 cambia il **PIN dell'area genitori** del tablet: le cifre si
battono qui e non escono dal telefono, al server va la loro impronta. Serve
quando il PIN si e dimenticato, cioe quando si ha in mano il telefono e non il
tablet.

| | |
|---|---|
| versione | 1.0.2 (versionCode 2) |
| SHA-256 | `33560a3ce09fadfaa2c64dba60ee4c279dd4dfeb6dac5bb920aa904f9590e149` |

## StarKid-Genitori-1.0.1.apk

La precedente, lasciata qui apposta: le vecchie non si cancellano. Non sa
cambiare il PIN.

| | |
|---|---|
| versione | 1.0.1 (versionCode 1) |
| SHA-256 (certificato) | `89c9079434625bbbd4d70327807d9184d7e122210291de298462c6917781f9d5` |

Prima di installarla, su Android serve dare il permesso "installa app sconosciute"
all'app da cui la si apre (di solito il browser o il gestore file). Chiede
l'indirizzo del server e le credenziali: le stesse della web UI.

**L'impronta della firma conta.** Se un aggiornamento futuro arriva con una SHA-256
diversa, Android rifiuta di installarlo sopra: vuol dire che non l'ha costruito
chi ha la keystore, e non va installato.

## Come si rifanno

Dalla radice del progetto, con `keystore.properties` e `starkid-release.jks` al
loro posto (nessuno dei due sta in git):

    ./gradlew :genitore:assembleRelease
    cp genitore/build/outputs/apk/release/genitore-release.apk dist/StarKid-Genitori-<versione>.apk

Il nome del file porta la versione: le vecchie non si cancellano, cosi un tablet
rimasto indietro trova ancora la sua.

Senza la keystore il build riesce lo stesso, ma l'APK esce **non firmata** e non
si installa: va bene per provare, non per questa cartella.
