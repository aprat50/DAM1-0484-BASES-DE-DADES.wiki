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

## EL LLENGUATGE DCL (DATA CONTROL LANGUAGE)   

El Llenguatge de Control de Dades es el sublenguatge SQL responsable de les tasques administratives de control de la pròpia base de dades, especialment la gestió d'usuaris i/o rols i la concesió i revocació de permisos de base de dades per als usuaris.   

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

