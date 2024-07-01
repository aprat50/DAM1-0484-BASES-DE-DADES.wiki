## ETAPES EN EL DISSENY D'UNA BASE DE DADES

![Etapes disseny d'una base de dades](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/Etapes%20disseny%20BDD.PNG)

### DISSENY CONCEPTUAL

Primer haurem de recopilar tota la informació necessària de la part del món real que ens proposem modelitzar amb una base de dades.
Per això necessitarem:

+ Fer entrevistes amb els futurs usuaris de la base de dades que s’està dissenyant.  
+ Examinar la documentació proporcionada per aquests mateixos usuaris.  
+ Fer una observació directa dels processos a informatitzar.  

Finalment, haurem de triar un model de dades d’alt nivell i traduir els requisits anteriors a un esquema conceptual de la futura base de dades.   
Un dels	models de dades d’alt nivell més utilitzats és el **model entitat/relació**.  

### DISSENY LÒGIC

Es treballa amb el model abstracte de dades obtingut al final de l’etapa de disseny conceptual, per tal de traduir-lo al model de dades utilitzat pel  sistema gestor de bases de dades (SGBD)	amb el qual es vol implementar i mantenir la base de dades.

Quan el model del SGBD sigui relacional, caldrà traduir el nostre model Entitat/relació a un model de dades relacional.

### DISSENY FÍSIC

El disseny físic consisteix a fer certs tipus de modificacions sobre l’esquema lògic obtingut en la fase anterior de disseny lògic, per tal d’incrementar l’eficiència.

Algunes accions per a incrementar l'eficiència de l’esquema:

+ Afegir algun atribut calculable en alguna relació.  
+ Dividir una relació en altres dues o en més.   
+ Incloure en la base de dades una relació que sigui el producte de combinar dues o més relacions.

Finalment, es fa la implementació física de la base de dades.

+ Definició d’índexs.
+ Assignació de l’espai inicial per a les taules, i previsió del seu creixement ulterior.
+ Selecció de la mida de les memòries intermèdies.
+ Parametrització del SGBD segons les opcions que aquest ofereixi.
