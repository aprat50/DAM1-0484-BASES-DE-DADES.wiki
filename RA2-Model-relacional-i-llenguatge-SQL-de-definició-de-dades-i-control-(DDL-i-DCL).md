## MODEL RELACIONAL

El model relacional és un model de **representació de dades** basat en dues disciplines matemàtiques: [la lògica de predicats](https://es.wikipedia.org/wiki/L%C3%B3gica_de_primer_orden) i [la teoria de conjunts](https://es.wikipedia.org/wiki/Teor%C3%ADa_de_conjuntos).   
El model relacional va ser proposat originàriament per **Edgar Frank Codd** en el seu treball *A Relational Model of Data for Large Shared Data Banks*  l’any 1970.   
Aquest és possiblement el model més utilitzat per als SGBD actuals. Els sistemes gestors de bases de dades anomenats relacionals com Oracle, MySql, PostgreSQL, DB2, SqlServer... l'utilitzen.   
El model relacional representa la base de dades com un conjunt de relacions que s'organitzen en taules.

> [!Important]
> En aquest model quan parlem de relacions no estem parlant de les relacions del model Entitat/Relació. NO CONFONDRE-HO!  

## CONCEPTES BÀSICS DEL MODEL RELACIONAL

Les relacions poden ser concebudes com una representació tabular de les dades. Una relació representa un conjunt d’entitats.
> Exemple de la relació Alumne:   
>   
> <img width="683" alt="image" src="https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/assets/113371303/57b77c65-5576-4acd-8405-ca0955a3bd33">   

On:  
Anomenem **files**, **tuples** o **registres** a les entitats del model ER.
Anomenem **columnes**, **atributs** o **camps** als atributs del model ER.

### ALTRES CONCEPTES

+ **Domini d'un atribut**: conjunt finit de valors d’un atribut.
> Exemple: Domini de l'atribut DNI, qualsevol combinació de 8 dítigs numèrics + 1 lletra.

+ **Esquema d’una relació**: nom que la identifica i conjunt d’atributs que la formen.
> Exemple: ALUMNE( DNI, Nom, Cognom, Telefon )

+ **Grau d’una relació**: El nombre d’atributs que la formen.
> Exemple: GRAU(ALUMNE) = 4  

+ **Extensió d’una relació**: valor de totes les tuples emmagatzemades en la relació.
> Exemple: 
> <img width="551" alt="image" src="https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/assets/113371303/28fdb85a-da08-493f-a4d1-70f3c150539d">

+ Cardinalitat d’una relació: nombre de tuples que conté l’extensió de la relació.
> Exemple: CARDINALITAT(ALUMNE) = 3  

### CARACTERÍSTIQUES DE LES RELACIONS

+ L’esquema de la relació no acostuma a canviar, mentre que l’extensió si.  
+ Les tuples de la relació no tenen cap ordre establert.  
+ El valor d’un atribut és un valor simple (no es permeten atributs multivaluats).   
+ Els esquemes d’una relació corresponen a **Entitats** o **Relacions** del model ER.   
+ L’esquema de relació tindrà sempre una **clau primària** formada per un o més atributs.   

## TIPUS DE CLAU

Per tal de resultar útil, l’emmagatzematge de la informació ha de permetre la identificació de les dades. En l’àmbit de les bases de dades relacionals, les tuples de les relacions s’identifiquen mitjançant les anomenades **superclaus**.

> [!Important]
> Per definició, el model relacional no permet tuples repetides.

**Superclau**: qualsevol subconjunt d’atributs que fan que no hi hagi tuples repetides.

> Exemple: Donada la Relació ALUMNE( Codi, NIF, NSS, Nom, Cognoms, Telefon )
> Superclaus posibles: {Codi, NIF, NSS, Nom, Cognoms, Telefon}, {Codi, NIF, NSS, Nom, Cognoms}, {Codi, NIF, NSS, Nom }, {Codi, NIF, NSS}, {Codi, NIF}, {Codi }, {NIF}, {NSS, Nom}...   

El problema de les superclaus és que podem tenir atributs que no són necessaris per tal d’identificar una tupla de manera única.

**Claus candidates**: totes les superclaus mínimes d’una relació que permet identificar les tuples de manera única.

> Exemple:   
> Claus candidates de la relació ALUMNE(Codi, NSS, NIF, Nom, Cognom } -> {Codi}, {NSS}, {NIF}   

> [!Important]
**Clau primària**: és la clau candidata escollida pel dissenyador de la base de dades per identificar de manera única una tupla.   

**Claus alternatives**: la resta de claus candidates descartades pel dissenyador.   

> [!Important]
**Claus foranes**: Una clau forana està constituïda per un atribut, o per un conjunt d’atributs, de l’esquema d’una relació, que serveix per relacionar les seves tuples amb les tuples d’una altra relació de la base de dades (o amb les tuples d’ella  mateixa, en alguns casos).

+ Tota clau forana sempre fa referència a una clau primària i ha de tenir el mateix nombre d’atributs que la clau primària a la qual referencia.

+ Els dominis dels atributs de la clau forana han de coincidir amb el domini dels atributs de la clau primària referenciada.

+ Entre els atributs de l’esquema d’una clau forana i els de la clau primària respectiva s’ha de poder establir una correspondència (concretament, una [bijecció](https://es.wikipedia.org/wiki/Biyecci%C3%B3n,_inyecci%C3%B3n_y_sobreyecci%C3%B3n)). Això vol dir que una clau forana sempre farà referència a una clau primària existent.  

> Exemple:  
> Diagrama ER:  
>     
> ![Model er empleat dept](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/assets/113371303/d56ed7df-40cf-4000-ba7e-0a6e405310e7)   
> Model relacional:         
>   
>    EMPLEAT(CodiEmpl, Nom, Cognom, CodiDept) ON {CodiDept} REFERENCIA DEPARTAMENT    
>    DEPARTAMENT (CodiDept, Nom)   









