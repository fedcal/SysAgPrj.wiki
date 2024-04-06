[Sidebar](_Sidebar.md)
# Home 🏠 

Benvenuti nella wiki del progetto di Sistemi ad Agenti! 🎊 

Il progetto è nato da un esame universitario di Sistemi ad Agenti, crato da me ([Federico Calò](https://www.federicocalo.dev), matricola 678191), dopo aver sostenuto l'esame mi sono reso conto che il progetto poteva essere migliorato con nuove funzionalità e quindi vorrei implementarle nel corso del tempo.

Vi sono principalmente 4 microservizi:

- BFF (Backend for frontend): microservizio creato per costituire un layer tra il frontend e gli altri microservizi di beckend. 🕸️ 
- Ms Medico: microservizio per la gestione delle operazioni mediche 👨🏻‍⚕️ 
- Ms Infermiere: microservizio per la gestione delle operazioni degli infermieri 👩🏻‍⚕️ 
- Ms Paziente: micoservizio per la gestione dei pazienti 🧑🏻‍🤝‍🧑🏻
- Ms Info: microservizio per la gestione delle informazioni generali relative all'ospedale o alla struttura sanitaria ℹ️ 
- Ms Enciclopedia: microservizio per la gestione delle informaizoni relative a malattie, sintomi e medicinali ⚕️

## Tecnologie utilizzate

Il progetto è stato sviluppato in Java, attraverso il framework [Spring Boot](https://spring.io/projects/spring-boot). In particolare sono state utilizzate come dipendenze rilevanti:

- (springdoc)[https://springdoc.org/]: per la documentazione delle api e la generazione di una piccola interfaccia grafica, messa a disposizione da questa libreria, per rendere fruibile i vari endpoint
- (MapStruct)[https://mapstruct.org/]: per mappare le entity e i relativi dto.


## Futuri sviluppi

I futuri sviluppi consistono nella creazione di un frontend in ReactJs per rendere più fruibile l'utilizzo dell'applicativo, la creazione di un microservizio per la gestione degli specializzandi e ampliare il database relativo all'enciclopedia.

Durante gli sviluppi si effettueranno operazioni di refactoring del codice e l'ampliamento dei test Junit.

