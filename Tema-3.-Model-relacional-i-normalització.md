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
>   
> ![Representació tabular](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA2%20Model%20relacionsl%20i%20llenguatges%20DDL%20i%20DCL/Recursos/Representacio%20relacional%20empleat%20dept.png)  

## OPERACIONS AMB LES RELACIONS

Les operacions habituals que realitzarem amb les relacions, i per tant amb les dades de la base de dades són les que identifiquem amb l'acrònim **CRUD** (de l'anglès Create, Read, Update i Delete).   

### CONSULTA (READ) 

Obtenció parametritzada de dades **sense que es vegin alterades** les emmagatzemades en la base de dades.

### ACTUALITZACIÓ  

Les operacions d'actualització realitzen canvis en les tuples que queden reflectits en les relacions de la base de dades.

+ **INSERCIÓ (CREATE)**: Afegeix una o més tuples a una relació determinada.    
+ **MODIFICACIÓ (UPDATE)**: Modifica el valor d’un o més atributs d’una o més tuples d’una relació determinada.    
+ **ESBORRAT (DELETE)**: Elimina una o més tuples d’una relació determinada.   

## REGLES D'INTEGRITAT

Anomenem **integritat** la propietat de les dades que permet representar correctament les situacions del món real que modelitzen.   
Per tal que les dades siguin íntegres, cal garantir que siguin correctes, i també que estiguin senceres.   

**Integritat de domini**: especifica que el valor de cada atribut A ha de ser un valor simple i del domini (A).     
**Unicitat de clau primària**: No hi pot haver dues o més tuples amb la mateixa combinació de valors en els atributs que formen la clau primària d’una relació.    
**Entitat de la	clau primària**: Cap atribut que formi part de la clau primària pot contenir valors nuls<sup>*</sup>.  

> [!Important]   
> **Integritat referencial**: la clau forana ha de coincidir amb la clau primària a la que referencia, o bé ser nul·la.   

![Integritat referencial](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA2%20Model%20relacionsl%20i%20llenguatges%20DDL%20i%20DCL/Recursos/Representacio%20relacional%20empleat%20dept%20FK.png)   

EL SGBD vetllarà en tot moment per mantenir la integritat referencial, especialment en els casos següents:   

+ Operacions sobre claus foranes:   
  + Insercions de noves tuples -> Verificar la integritat.    
  + Actualitzacions sobre atributs que formin part d’alguna clau forana -> Verificar la integritat.    

+ Operacions sobre claus primàries referenciades:   
  + Esborrat de tuples -> Restricció, actualització en cascada o anul·lació.   
  + Actualitzacions sobre atributs que formin part d’alguna clau primària referenciada -> Restricció, actualització en cascada o anul·lació.   

<sup>* Els SGBD proporcionen mecanismes per indicar que un cert atribut pot contenir un  valor especial anomenat NUL. Significa que l’atribut no té un valor específic. Per exemple l’atribut NOTA d’un alumne en un mòdul ha de poder contenir un valor NUL, ja que al principi de curs no sabem quina nota tindrà aquell alumne. El valor NUL en  aquest cas significaria: “Aquest alumne encara no té nota assignada.”</sup> 

## NORMALITZACIÓ

El disseny d’una base de dades pot ser una tasca molt complexa. Hi ha diferents metodologies que permeten abordar el problema de trobar l’esquema relacional que representi millor la realitat que es vol modelitzar.   

Coneixem el model ER i el procés de traducció a un model relacional. Si es segueix aquesta metodologia el model final serà el correcte. Però no sempre serà així ja que a vegades hi ha dissenyadors que no voldran perdre el temps en un model ER o perquè s’ha hagut de modificar la base de dades per noves funcionalitats.   

Situacions derivades de mals dissenys:   

+ Repetició de la informació.    
+ Impossibilitat de representar certa informació.   

Situacions derivades de bons dissenys:

+ Emmagatzemar tota la informació necessària amb el mínim d’informació redundant.   
+ Millorar la consultabilitat de les dades.   
+ Minimitzar els problemes d’actualització.   

La teoria de la **normalització** és un mètode que permet assegurar si un disseny relacional (tant si prové de la traducció d’un diagrama ER com si
s’ha efectuat directament en el model relacional) és més o menys correcte.  

La teoria de la normalització defineix les formes normals com a indicadors per avaluar el grau de normalitat de les relacions, i es diu que una relació està en una forma normal determinada quan satisfà un conjunt determinat de condicions.   

### GRAUS DE NORMALITZACIÓ

Hi ha diferents graus de normalitat i, per tant, de formes normals, les quals compleixen la relació d’inclusió, a mesura que augmenta el nivell de
la forma normal, la relació ha de complir un conjunt de condicions més restrictiu i, per tant, continua verificant les condicions de les formes normals de nivell inferior.

![Diagrama formes normals](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/Diagrama%20Formes%20Normals.png) 

En aquest curs veurem fins a la 3<sup>a</sup> forma normal.

### 1FN - PRIMERA FORMA NORMAL   

Una relació està en primera forma normal (1FN) **si tots els atributs són atòmics**. 
> [!Note]
> Un atribut és atòmic si els elements del domini son simples e indivisibles. 

> [!Important]  
> El procés que s’ha de seguir per assolir una 1FN és afegir tantes files com sigui necessari per a cadascun dels diferents valors del camp o camps que
tinguin valors no atòmics.  

> Exemple:  
> Relació amb atributs multivalor, no està en 1FN.  
> ![Exemple 1FNa](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/1FN%20Exemple%201.PNG)   
> 
> Relació actualitzada a 1FN   
> ![Exempel 1FNb](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/1FN%20Exemple%202.PNG)   

### 2FN - SEGONA FORMA NORMAL   

Una relació està en segona forma normal (2FN) **si està en 1FN i tot atribut que no pertany a la clau té dependència funcional total de la clau**. És a dir, tots els atributs que no son clau principal han de dependre únicament de la clau principal.   

>[!Note]   
> Una dependencia funcional 𝑥→𝑦 és completament funcional si en eliminar els atributs A de X significa que la dependencia no es mantinguda, això és que:   
![image](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/assets/113371303/791efc2a-cd14-4ceb-8ded-81e5967980a2)  

> [!Important]  
> El procés que s’ha de seguir per assolir una 2FN és dividir la relació (conservant la informació i les dependències) en tantes relacions com sigui
necessari de manera que cada relació verifiqui que els seus atributs no-clau tenen dependència funcional total de la clau.

> Exemple:  
> Relació anterior en 1FN:  
> ![Exemple 1FNb](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/1FN%20Exemple%202.PNG)   
> Relacions obtingudes en el procés de normalitzar a 2FN:
> ![Exemple 2FNa](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/2FN%20Exemple%201.PNG)  
>   
> ![Exemple 2FNb](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/2FN%20Exemple%202.PNG)  
>  
> ![Exemple 2FNc](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/2FN%20Exemple%203.PNG)   

### 3FN - TERCERA FORMA NORMAL

Una relació està en tercera forma normal (3FN) **si està en 2FN i cap atribut que no pertany a la clau depèn transitivament de la clau**. 

> [!Note]
> Una dependencia funcional X → Y en un esquema de relació R és una dependencia transitiva si existeix un conjunt d'atributs Z que no és un subconjunt d'alguna clau de R, on es manté X → Z i Z → Y.

> [!Important]
> El procés que s’ha de seguir per assolir una 3FN és dividir la relació (conservant la informació i les dependències) en noves relacions més simples, de manera que cada relació verifiqui que cap dels seus atributs no clau depèn transitivament de la clau.

> Exemple:   
> Analitzem la relació Comanda de l'exemple anterior, està en 2FN però conté el país del proveïdor PaisProv, aquest atribut depèn transitivament de Num a través de NomProv, per tant no està en 3FN.   
> Així doncs per passar a 3FN dividirem la relació creant noves relacions de manera que en cada una d'elles cap atribut no clau depengui transitivament de la clau.    
> Aquestes serien les relacions obtingudes en 3FN:   
> ![Exemple 3FN](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/3FN%20Exemple.PNG) 

## DESNORMALITZACIÓ

La desnormalització és pot definir com la introducció de redundàncies de forma controlada en una bases de dades, per tal de fer més eficients alguns
processos que, altrament, farien que globalment el rendiment del sistema resultés poc òptim.

El que hem vist de disseny de bases de dades és des d’un punt de vista acadèmic. Moltes vegades haurem de “renunciar” a un disseny normalitzat per millorar rendiments o per complir requisits legals. 





## BASES DE DADES RELACIONALS I LLENGUATGE SQL (STRUCTURED QUERY LANGUAGE)

## SISTEMES GESTORS DE BASES DE DADES RELACIONALS (RDBMS)

Els sistemes gestors de bases de dades relacionals (RDBMS de l'anglès Relational DataBase Management System), són els que es basen en el model relacional estudiat en el punt anterior.

Alguns sistemes gestors de bases de dades relacionals:

+ Professionals: Oracle, SqlServer, Db2, Postgresql, MySql, MariaDB, SQLite.
+ D'escriptori: MS-Access, LibreOffice Base, OpenOffice Base, Filemaker Pro.

Esquema d'un sistema gestor de bases de dades relacional:

![esquema RDBMS](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA2%20Model%20relacionsl%20i%20llenguatges%20DDL%20i%20DCL/Recursos/RDBMS%20Esquema.png)   

### PROPIETATS D'ACID I SISTEMA DE GESTIÓ DE BASES DE DADES RELACIONALS   

Són quatre les propietats fonamentals que defineixen les transaccions de les bases de dades relacionals: atomicitat, uniformitat, aïllament i durabilitat. Aquestes es coneixen amb l'acrònim ACID (de l'anglès Atomicity, Consistency, Isolation, Durability).   

L'atomicitat defineix tots els elements que conformen una transacció completa de la base de dades.   
La uniformitat defineix les regles per mantenir els punts de dades en un estat correcte després d'una transacció.   
L'aïllament impedeix que l'efecte d'una transacció sigui visible als altres fins que aquesta acaba i s'han acceptat els canvis.   
La durabilitat garanteix que els canvis en les dades es tornin permanents quan la transacció finalitza i s'han acceptat els canvis.   

## LLENGUATGE SQL

**[SQL](https://es.wikipedia.org/wiki/SQL)** (Structured Query Language) és un llenguatge de bases de dades estructurat i formatat dissenyat per a la gestió de dades en sistemes gestors de bases de dades relacionals.

SQL és un llenguatge informàtic estandarditzat que va ser desenvolupat inicialment per IBM per a la consulta, alteració i definició de dades relacionals, utilitzant [sentències declaratives](https://www.ionos.es/digitalguide/paginas-web/desarrollo-web/programacion-declarativa/).   

SQL es pot dividir en diferents subllenguatges: DDL (de l'anglès Data Definition Language) o llenguatge de definició de dades; DML (de l'anglès Data Manipulation Language) o llenguatge de manipulació de dades; i DCL (de l'anglès Data Control Language) o llenguatge de control de dades.

Algunes sentències SQL:   

![Sentencies SQL](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA2%20Model%20relacionsl%20i%20llenguatges%20DDL%20i%20DCL/Recursos/sent%C3%A8ncies%20sql%202.PNG)   

Esquema bàsic de comunicació d'un SGBDR amb llenguatge SQL:   

![Esquema SQL](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA2%20Model%20relacionsl%20i%20llenguatges%20DDL%20i%20DCL/Recursos/Esquema%20set%C3%A8ncia%20sql.png)   

## SGBDR POSTGRESQL

<img src="https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/assets/113371303/3b0db82e-9463-48b8-8cd7-fbd78488b68d" height="150">    

**PostgreSQL** també anomenat Postgres és un sistema gestor de bases de dades relacional orientat a objectes i de codi obert. Està dissenyat per a gestionar una gran quantitat de càrregues de treball, des de màquines individuals fins a magatzems de dades o serveis web amb molts usuaris concurrents.   

La primera versió va ser llançada el 1995, des de llavors hi ha una versió mínima anual, la darrera versió és la 16 (setembre 2023).   

[Pàgina oficial Postgresql](https://www.postgresql.org/docs/16/index.html)    

Perquè PostgreSQL?

Ofereix una infraestructura (Bases de dades + programació) Opensource necessària per a desenvolupar i gestionar aplicacions que altres SGBD no disposen.
+ Escalable, robusta, fiable, disponible.
+ Ofereix un model de desenvolupament senzill.ç
+ Permet l'us d'SQL, PL/PgSQL, Perl i Python.
+ Ofereix una interfície gràfica de gestió: PgAdmin.
+ És molt similar al SBBD Oracle.
+ En altres mòduls més orientats a la programació es veu SqlServer i MySql.

[Instal·lació i primeres passes amb PostgreSQL](https://drive.google.com/file/d/1PgmUFAq2lVmWVNs8JQ-cxB9yMfDJjTAV/view)

## POSTGRESQL - CREACIÓ D'UNA BASES DE DADES

### LA SENTÈNCIA CREATE DATABASE

La primera sentència SQL que veurem serà la que ens permetrà crear una base de dades.

<img src="https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA2%20Model%20relacionsl%20i%20llenguatges%20DDL%20i%20DCL/Recursos/Create%20database%20sentencia.png" width="500">  

+ Serà necessari tenir privilegis per crear bases de dades (CREATEDB) o bé ser l’usuari administrador (postgres).     
+ El nom de la base de dades no pot existir en el mateix SGBD.   
+ Postgresql disposa d’una base de dades plantilla anomenada template1 si no s’especifica el contrari les bases de dades es crearan amb les mateixes
característiques de template1.  

<img src="https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/assets/113371303/e8540804-9bc4-4377-8da4-b1519ab53cbb)" width="700">

+ **OWNER**: Assigna el rol que serà el propietari de la base de dades. Si no s’especifica serà l’usuari de la connexió des d’on s’executi la sentencia
CREATE DATABASE.   
+ **TEMPLATE**: Especifica la base de dades 'model' a partir de la que es crearà la nova base de dades, per defecte template1.    
+ **ENCODING**: Determina la codificació alfanumèrica que utilitzarà la base de dades Normalment UTF 8 (Unicode 8 bits)    
+ **LC_COLLATE** i **LC_CTYPE**: Influeixen en l’ordenació de les dades en funció de la codificació alfanumèrica utilitzada i de la configuració regional. [Postgresql Collation](https://www.postgresql.org/docs/current/collation.html)   
+ **TABLESPACE**: Especifica el nom de l’espai de treball (tablespace) de la base de dades. Es refereix a l'espai físic de disc on s’emmagatzemen les dades. Per defecte PostgreSQL té dos tablespace:   
  + pg_default: on es guarden les dades d’usuari.   
  + pg_global: on es guarden les dades globals.   
+ **CONNECTION_LIMIT**: Especifica el número de connexions concurrents. Per defecte 1, sense límit.   
+ **ALLOW_CONNECTIONS**: Especifica si s’admeten connexions a la base de dades. Si el valor és *false* llavors no podem connectar a la base de dades.   
+ **IS_TEMPLATE**: Si el valor és *true* qualsevol usuari podrà utilitzar la base de dades com a plantilla per la creació d’una altra base de dades.   

> Exemple:    
```sql
CREATE DATABASE hr 
WITH ENCODING = 'UTF8'
OWNER hr
CONNECTION LIMIT 100;
```

### ALTRES COMANDES

ALTER DATABASE *database_name* SET *configuration_parameter* = *value*;   

ALTER DATABASE *database_name* WITH *option*;  
```sql 
ALTER DATABASE testhrdb WITH CONNECTION LIMIT 100;
```   

ALTER DATABASE *database_name* RENAME TO *new_database_name*;   
```sql 
ALTER DATABASE testdb2 RENAME TO testhrdb;
```   

ALTER DATABASE *database_name* OWNER TO *new_owner* | *current_user* | *session_user*;   
```sql 
ALTER DATABASE testhrdb OWNER TO hr;
```   

ALTER DATABASE *database_name* SET TABLESPACE *new_tablespace*;  
```sql 
ALTER DATABASE testhrdb SET TABLESPACE hr_default;
```   

DROP DATABASE [IF EXISTS] *database_name*; -- Elimina la base de dades.   
```sql
DROP DATABASE testdb1;
```   

No podem eliminar una base de dades si tenim alguna sessió oberta (usuaris que estan treballant amb la base de dades). Mitjançant sentències de consulta del diccionari de dades podem esbrinar si tenim connexions a la base de dades obertes i, fins hi tot, eliminar totes les sessions actives.   

```sql
SELECT FROM pg_stat_activity WHERE datname =='testdb1';
```    

```sql
SELECT pg_terminate_backend(pg_stat_activity.pid)
FROM pg_stat_activity
WHERE pg_stat_activity.datname =='testdb1';
```   

### ESQUEMES DE LA BASE DE DADES (SCHEMA)   

Un esquema és una col·lecció lògica d’objectes (taules, vistes, seqüències, indexs, etc.), per defecte cada usuari accedeix als objectes del seu
esquema i pot accedir als objectes d’un altre usuari si aquest li concedeix privilegis.   
     
<img src="https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/assets/113371303/5265583d-ffb7-49b4-8fd7-88cd89ffec7c" width="350">      

Sentència per a crear un nou esquema:      
<img src="https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/assets/113371303/a263add4-de8f-4071-80f4-5c72c9d70d98" width="500">  
    
AUTHORIZATION serà el propietari (OWNER) del nou esquema.   

Postgresql per defecte crea l’esquema *public*.
Per referir-nos a una taula d’un determinat schema haurem de posar lo com a prefix *<nom de l'esquema>.<nom de la taula>*: public.staff
Podem consultar en quin esquema estem treballant:   
```sql 
SELECT current_schema();
```   
Postgresql disposa del paràmetre *search_path* on indiquem els esquemes on ha de cercar els objectes de la base de dades. (Per defecte els esquemes public i els que són propietat de l'usuari que ha iniciat sessió a la base de dades).   
```sql 
SHOW search_path;
```  

## SEGURETAT EN LA BASE DE DADES

La seguretat en la base de dades es classifica en dues categories:
+ **Seguretat del sistema**: Controla l’accés i ús de la base de dades a nivell de sistema (accessos, crear, modificar objectes)   

+ **Seguretat de les dades**: Controla l’accés i ús de la base de dades a nivell d’objectes (permisos de consulta i modificació sobre taules, vistes, etc.)   

## GESTIÓ D'USUARIS - ROLS

A diferencia d’altres SGBD Postgresql no treballa amb el concepte d’usuari sinó amb el concepte de **rol**.

Alguns rols permeten realitzar un login a la base de dades, serien els equivalents al usuaris d’altres SGBD.

Els rols que poden contenir altres rols s’anomenen **rols de grup**, serien equivalents als rols d’altres SGBD. 

### LA SENTÈNCIA CREATE ROLE

<img src="https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/assets/113371303/6228edbf-2043-470c-91f3-9bd135edc3aa" width="500">

Podem consultar els rols de la base de dades mitjançant el diccionari de dades:   

```sql 
SELECT rolname FROM pg_roles;
```   

Exemples:    
```sql
CREATE ROLE john SUPERUSER LOGIN PASSWORD 'securePass1';
```   

```sql
CREATE ROLE dba CREATEDB LOGIN PASSWORD 'Abcd1234';
```   

Quan volguem crear un rol amb permís de d'autenticació a la base de dades (LOGIN) podem utilitzar la sentència CREATE USER (i no serà necessàri indicar la paraula reservada LOGIN).   
```sql
CREATE USER john SUPERUSER PASSWORD 'securePass1';
```    

### MODIFICAR I ELIMINAR ROLS

Modificar dades d'un usuari o rol:

<img src="https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/assets/113371303/2dffcf0b-9953-4a2e-b52b-f73d2dfee905" width="500">

```sql
ALTER ROLE calf SUPERUSER;
```    

```sql 
ALTER ROLE calf PASSWORD '1234';
```   

Eliminar un rol:

<img src="https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/assets/113371303/b9eba5d1-51a0-4789-9957-cb08705c9e83" width="500">   

```sql
DROP ROLE calf;
```   

## LA SENTÈNCIA GRANT

La sentència **GRANT** ens permetrà atorgar permisos (o privilegis) sobre la base de dades, esquemes i objectes de la mateixa.   

+ Privilegis de sistema: Permisos que s'atorguen sobre bases de dades i esquemes de la base de dades.

<img src="https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/assets/113371303/18c4fed5-3936-47a0-9b38-3447fb90c8b7" width="500">  

Exemples:
```sql
GRANT USAGE ON SCHEMA hr 
TO calf;
```   

```sql
GRANT CONNECT ON DATABASE hr 
TO hruser;
```  

```sql
GRANT CREATE, USAGE ON SCHEMA hr 
TO alice;
```  

```sql
GRANT ALL PRIVILEGES ON DATABASE hr 
TO dba 
WITH GRANT OPTION;
```  

Clàusula **WITH GRANT OPTION**: Indica que el rol que rep els privilegis podrà atorgar aquests privilegis a d'altres usuaris, sense aquesta clàusula un  rol que rep determinats permisos no pot donar-los a altres rols.  
 
+ Privilegis sobre les dades: Privilegis que s'atorguen sobre la manipulació i consulta de les dades d'una taula, vista, etc. Es poden donar sobre tot l'objecte (taula, vista, ...), o bé fins hi tot sobre determinats camps d'una taula o vista.     

<img src="https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/assets/113371303/a78cba1f-e06f-4f46-88f6-45d1bd460497" width="550">   

Exemples:

```sql
GRANT SELECT
ON candidates
TO joe; 
```   
```sql
GRANT INSERT, UPDATE, DELETE
ON candidates
TO joe;
```   
```sql
GRANT ALL 
ON ALL TABLES
IN SCHEMA "public"
TO joe;
```   
```sql
GRANT SELECT 
ON TABLE employees
TO PUBLIC; 
```   
```sql
GRANT SELECT(first_name),UPDATE(hire_date)
ON employees
TO alice;
```   
```sql
GRANT ALL PRIVILEGES
ON departments
TO manuel; 
```   
La clàusula **PUBLIC** indica que tothom (tots els rols de la base de dades) tindrà permisos, inclòs els rols que es puguin crear posteriorment.   
Per defecte en crear una base de dades s'atorguen permisos públics sobre l'esquema PUBLIC.  

## LA SENTÈNCIA REVOKE 

La sentència **REVOKE** ens permetrà treure permisos (o privilegis) sobre la base de dades, esquemes i objectes de la mateixa.  

+ Privilegis de sistema:   
<img src="https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/assets/113371303/ea8f33dd-dce2-44ba-bdfa-6c904999e50a" width="500">   

+ Privilegis sobre les dades:    
<img src="https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/assets/113371303/3e36c5ab-00cc-4029-b7a2-2ef07187757d" width="500">   

Les clàusules **CASCADE** o **RESTRICT** (per defecte) indiquen com s'han d'eliminar els possibles permisos que es revoquen a un usuari i que aquest pot haver donat a d'altres usuaris si té el privilegi WITH GRANT OPTION.   
+ CASCADE: Elimina els permisos en cascada a tots els usuaris a qui se'ls ha donat i als que ells puguin haver donat.      
+ RESTRICT: No elimina el permis si hi ha d'altres usuaris que l'han rebut de l'usuari al que se li vol treure.      

Exemples:   

```sql
REVOKE ALL PRIVILEGES
ON employees 
FROM manuel; 
```   
```sql
REVOKE INSERT
ON films 
FROM PUBLIC;
```   
```sql
REVOKE GRANT OPTION FOR CONNECT 
ON DATABASE hr
FROM hruser CASCADE;
```   

## ROLS DE GRUP

És habitual utilitzar rols per agrupar privilegis de diferents usuaris.   
Normalment crearem un rol que representarà a un grup al que afegirem altres membres (rols amb login (usuaris) i/o rols de grup)   
Per convenció un rol de grup serà aquell que no tindrà permís de Login.   

<img src="https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/assets/113371303/5a0465cb-2e75-48ab-8e8f-c92b9ba59fea" width="500">   

Exemple:   

<img src="https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/assets/113371303/aff5bbcd-ed52-466f-bb1a-4b37ddfb05fd" width="550">  

Un usuari pot tenir permisos sobre un objecte per si mateix o bé per estar en un rol de grup.    

Exemple:   

<img src="https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/assets/113371303/bba52e21-bcf4-43cd-8649-3f3f4c84c2ce" width="500">   


 




  










 


 



















