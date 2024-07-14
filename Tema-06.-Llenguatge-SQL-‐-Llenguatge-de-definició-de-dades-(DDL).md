## EL LLENGUTAGE DDL (DATA DEFINITION LANGUAGE)

El Llenguatge de Definició de Dades és un subllenguatge SQL que descriu la part de SQL que crea, altera i suprimeix objectes de la base de dades. Aquests objectes de base de dades inclouen esquemes, taules, vistes, seqüències, índex, variables, sinònims... 
Recordem que un esquema és una agrupació lògica d'objectes SQL.

### Objectes de la base de dades

<img src="https://github.com/user-attachments/assets/fbfa40a8-5a5b-4489-b71b-7cd3ec060c37" width="500">   
  
## GESTIÓ DE TAULES EN LA BASE DE DADES

### NOMS DELS OBJECTES DE LA BASE DE DADES

Noms de taules i columnes:

+ Han de començar per una lletra.    
+ Només han de contenir A Z, a z, 0 9, _, $, i #.    
+ No es pot duplicar el nom d'un altre objecte que sigui propietat del mateix usuari.    
+ No ha de ser una paraula reservada del Servidor Postgresql.   

### LA SENTÈNCIA CREATE TABLE    

Per executar aquesta sentència l'usuari ha de tenir:   

+ El privilegi CREATE per a l'esquema on es vol crear la taula.
+ Una àrea d'emmagatzematge.

La sentència especifica:   

+ Nom de taula    
+ Per a les columnes: nom, tipus de dada i mida. Addicionalment, pot especificar certes restriccions (aquest tema es tractarà més endavant).

<img src="https://github.com/user-attachments/assets/54254270-6055-4919-9ccf-8076edaf202c" width="500">   

> Exemple:
```sql
 CREATE TABLE accounts (
        user_id serial PRIMARY KEY,
        username VARCHAR (50) UNIQUE NOT NULL,
        password VARCHAR 50 NOT NULL,
        email VARCHAR 255 UNIQUE NOT NULL,
        created_on TIMESTAMP NOT NULL,
        last_login TIMESTAMP);    
```   

Podem realitzar una consulta sobre el diccionari de dades per a verificar que la taula s'ha creat correctament:
```sql
  SELECT table_name, column_name, data_type
  FROM information_schema.columns
  WHERE table_name ='accounts';
```   

### ALGUNS TIPUS DE DADES   

<img src="https://github.com/user-attachments/assets/909549ee-b43a-4694-9884-703165c31a3c" width="500">   

### TAULES DE LA BASE DE DADES

Taules d'usuari:

+ Recopilació de taules creades i mantingudes per l'usuari.   
+ Contenen informació d’usuari.   

Diccionari de dades:   

+ Recopilació de taules creades i mantingudes pel servidor de PostgreSQL.   
+ Contenen informació de la base de dades.   

> Exemple, consulta en el diccionari de dades de la informació de les taules propietat d'un usuari.
```sql
  SELECT *
  FROM pg_catalog.pg_tables
  WHERE schemaname != 'pg_catalog' AND
        schemaname != 'information_schema';
```    



 




  

