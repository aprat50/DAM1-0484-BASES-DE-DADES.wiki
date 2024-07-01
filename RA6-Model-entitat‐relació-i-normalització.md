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

## CONCEPTES BÀSICS DEL MODEL ENTITAT/RELACIÓ (O MODEL ER) - PART I  

+ **Entitat:** quelcom sobre el que el sistema ha de guardar informació i és diferenciable dels altres.  
>Ex: un alumne, un producte, una transacció bancària...  

+ **Atribut:** cadascuna de les propietats/característiques que  descriuen una entitat.  
>Ex: atributs entitat alumne: DNI, nom, cognoms, data naixement, telèfon...  

+ **Conjunt d’entitats:** Defineix un conjunt d’entitats amb els  mateixos atributs.   
>Ex: tots els alumnes del centre, tots els mòduls o assignatures...  

+ **Valor d’un atribut:** representa la informació que descriu  aquell atribut per aquella entitat.    
>Ex: el valor de l’atribut nom per una entitat Alumne és Pere, per un altre entitat Alumne serà Maria...  

+ **Domini d’un atribut:** representa el conjunt de valors admesos per aquest  atribut.  
>Ex: el domini de l’atribut data de naixement és una data lògica i el de l’atribut NIF consta de 8 dígits numèrics seguits d’una lletra.  

+ **Clau primària:** atribut o conjunt d’atributs tal que els seus	valors identifiquen  de manera unívoca a una entitat.  
>Ex: el número de matrícula dels alumnes, el DNI, el NIF, el nº de SS, el codi de mòdul...  

+ **Atributs multivaluats:** Atributs que poden	tenir diferents valors.  
>[!important] 
>NO ELS FAREM SERVIR, el model relacional no els permet. 

>Ex: Mòduls que cursa un alumne, telèfons de l’alumne...  

+ **Atributs compostos:** Atributs que es poden dividir.  
>Ex: nom complert d’una persona: nom + cognom 1 + cognom2, una adreça postal: nom de la via pública + número + escala + pis + porta...  

+ **Atributs derivats:** que es poden obtenir a partir d’un altre atribut. No es solen guardar.
>Ex: l’edat, es pot obtenir a partir de la data de naixement...   

## NOTACIÓ DELS DIAGRAMES ER - PART I

Per a representar gràficament un diagrama ER utilitzarem la següent notació:

![Notació model ER](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/Notaci%C3%B3%20ER.PNG)

## CONCEPTES BÀSICS DE MODEL ENTITAT/RELACIÓ (O MODEL ER) - PART II  

+ **Relació:** associació entre diverses entitats. Sempre tenen un nom.  
>Ex: Hi ha una relació (matricula) entre el conjunt d’entitats Alumne i el conjunt d’entitats Mòduls. Un alumne es pot matricular en diversos mòduls...   

+ **Grau d’una relació:** és el nombre de conjunts d’entitats que intervenen en una relació.  
>Ex: En la relació matricula intervenen el conjunt d’entitats Alumne i el conjunt d’entitats Mòduls, per tant parlem d’una relació binària o de grau 2.   

+ **Conjunt de relacions:** conjunt que conté totes les relacions del mateix tipus.  

+ **Atributs de les relacions:** una relació pot tenir atributs específics.

## NOTACIÓ DELS DIAGRAMES ER - PART II

![Notació relacions amb conjunts](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/Notaci%C3%B3%20conjunts.PNG)  
<sub>Representació en forma de conjunts</sub>

![Notació relacions ER](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/Notaci%C3%B3%20ER%20Relacions.PNG)   
<sub>Representació en el model ER</sub>

![Notació atributs relacions ER](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/Notaci%C3%B3%20ER%20Relacions%20Atribut.PNG)    
<sub>Representació d'atributs en les relacions en el model ER</sub>







