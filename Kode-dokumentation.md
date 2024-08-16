#### load event(Listener)
   Når siden er loaded, kald hentData

#### hentDada
     hent app data i lokal lager
     kald dataRecieved med data

#### dataRecieved kræver data
     kald errorHandling
     kald variabel Hdata
     Kald variabel Ldata
     kald buildHeader med Hdata
     kald buildList med Ldata
     check dataformat
     hvis ok: 
     sorter data til Ldata og Hdata
     ellers:
     send besked om error til errorHandling 



 
