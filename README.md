<div allineare="centro">
  <!-- Azioni Github -->
  <a href="https://github.com/freenet/freenet-core/actions/workflows/ci.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/freenet/freenet-core/ci.yml?branch=main&eticatta=test&stile=piatto-quadrato" alt="stato di integrazione continua" />
  </a>
  <a href="https://crates.io/crates/freenet">
    <img src="https://img.shields.io/crates/v/freenet.svg?style=flat-square"
    alt="Versione Crates.io" />
  </a>
  <a href="https://matrix.to/#/#freenet-locutus:matrix.org">
    <img src="https://img.shields.io/matrix/freenet-locutus:matrix.org?label=matrix&logo=matrice&stile=piatto-quadrato" alt="matrice" />
  </a>
  <a href="https://docs.rs/freenet">
    <img src="https://img.shields.io/badge/docs-latest-blue.svg?style=flat-square&etichetta=api%20docs"
      alt="documenti docs.rs" />
  </a>
</div>

Questo è il repository freenet-core. Per sapere di più su Freenet visita il nostro sito web
presso [freenet.org](https://freenet.org/).

# Decentralizza tutto

Freenet è Internet come dovrebbe essere—completamente decentralizzato, progettato per rimetterti in controllo. Immagina una condivisione globale
computer in cui è possibile comunicare e collaborare liberamente, senza dover ricordare tutti i grandi aziende tecnologiche. Freenet ti permette di riconquistare il tuo
indipendenza digitale.

Freenet è una rete peer-to-peer che trasforma i computer degli utili’ in una piattaforma resiliente e distribuita su cui chiunque
può creare servizi decentralizzati. Ogni contributo a un collettivo tollerante agli errori, garantendo che i servizi siano sempre
disponibile e robusto.

Il web odierno è costo da una serie di servizi isolati, ma ogni sistema basato su Freenet è completamente interoperabile per imposta predefinita. Freenet
le app possono esse create con framework web popolare, a cui si accedono tramite qualiasi browser proprio come il web.

## Libro bianco

Per una panoramica architettonica — che copre il modello contrattuale (commutativo idempotente
monoidi sullo stato dell'applicazione), sincronizzazione sommaria/delta, adattatore piccolo mondo
routing e il modello delegato per lo stato privato — vedere il
[Libro bianco di Freenet](https://freenet.org/whitepaper/).
Fonte: [github.com/freenet/paper-1](https://github.com/freenet/paper-1).

## Istruzioni per la costruzione

Per installare il core Freenet:

```bash
$ cargo install --percorso casse/nucleo
```

Oppure per l'utilità fdev:

```bash
$ installazione carico --percorso casse/fdev
```

## Contribuendo

Accogliamo volontari i contributi, ma **funzione PR apertura senza previa approvazione
il problema verrà chiuso automaticamente** — l'attrazione dei revisori è la nostra risa più cicatrice.
Le correzioni di bug ei migliori delle prestazioni non successive sono accettati senza
discussione preliminare; tutto ciò che aggiorna o modifica il comportamento necessario di un problema e di un
prima l'approvazione del manutentore.


⚠️ Avviso / Disclaimer
Italiano — Questo progetto è realizzato esclusivamente a scopo educativo e di studio. Il software è fornito "così com'è", senza garanzie di alcun tipo. L'autore non si assume alcuna responsabilità per l'uso che ne viene fatto, né per i contenuti pubblicati dagli utenti sulla rete, né per eventuali danni diretti o indiretti. Chi lo usa se ne assume la piena responsabilità e deve rispettare le leggi del proprio paese.

English — This project is made for educational and study purposes only. The software is provided "as is", without warranty of any kind. The author takes no responsibility for how it is used, for content published by users on the network, or for any direct or indirect damage. Anyone who uses it does so at their own risk and must follow the laws of their own country.
Leggere [CONTRIBUTO.md](CONTRIBUTO.md) prima di aprile un PR.
