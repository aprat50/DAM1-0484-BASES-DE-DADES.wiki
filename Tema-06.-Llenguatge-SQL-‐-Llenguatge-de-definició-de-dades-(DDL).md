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

+ El privilegi *CREATE* per a l'esquema on es vol crear la taula.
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
### COLUMNES AUTO-INCREMENTALS

+ Utilitzarem el tipus de dada **SERIAL** per definir columnes auto-incrementals. El tipus de dada serà enter.      
+ Es generarà un objecte **SEQUENCE** associat a la columna auto-incremental.    
+ Hi ha 3 tipus de dada SERIAL:   
  + SMALLSERIAL (2 bytes d'1 a 32767)    
  + SERIAL (4 bytes d'1 a 2.147.483.647)   
  + BIGSERIAL (8 bytes d'1 a 9.223.372.036.854.775.807) 
+ Les columnes tipus SERIAL generen un valor automàtic, però podem assignar-li un valor explícitament.

>Veure: [Postgresql Sequences](https://www.postgresqltutorial.com/postgresql-tutorial/postgresql-sequences/)   

+ A partir de la versió 10 s'introdueix la clàusula **GENERATED AS IDENTITY** que permet generar valors auto-incrementals sobre qualsevol columna de tipus SMALLINT, INT o BIGINT. (Aquesta opció s'explicarà amb més detall en el tema 9 Llenguatge DML quan veiem les sentències d'inserció de files en una taula).   

> Veure: [Postgresql Identity Column](https://www.postgresqltutorial.com/postgresql-tutorial/postgresql-identity-column/)    

> Exemple: 
```sql
  CREATE TABLE fruits(
     id SERIAL PRIMARY KEY,
     name VARCHAR NOT NULL);
```   

> Per inserir un element indicarem que li doni el valor per defecte perquè generi l'autoincremental.
```sql
  INSERT INTO fruits(id,name)
  VALUES(DEFAULT,'Apple');
```   
### LA SENTÈNCIA ALTER TABLE   

Utilitzarem la sentència **ALTER TABLE** per:    

+ Afegir una nova columna.    
+ Modificar una columna existent.   
+ Definir un valor per defecte a una columna.   
+ Esborrar una columna.   
+ Canviar el nom d'una columna.    

<img src="https://github.com/user-attachments/assets/842f26f3-20ec-4e57-9ddb-f72b0a307001" width="600">   

Addició d'una columna:   

<img src="https://github.com/user-attachments/assets/d1eecb8c-2a96-44c8-b448-53da9057410c" width="500">    

> Exemple:      
```sql
 ALTER TABLE dept30
 ADD COLUMN job VARCHAR(9);
```    
La nova columna passa a ser l'última.   

Podem canviar el tipus de dada, mida i valor per defecte d'una columna. Si canvia el valor per defecte, afecta només posteriors insercions a la taula.
> Exemple:    
```sql
  ALTER TABLE dept30
  ALTER COLUMN ename TYPE VARCHAR(15);
```   

Podem eliminar columnes.
> Exemple:    
```sql
  ALTER TABLE dept80
  DROP COLUMN job_id;
```   

### ELIMINACIÓ D'UNA TAULA    

S'esborren totes les dades i l'estructura de la taula. Tots els índexs de la taula s'esborren.   

<img src="https://github.com/user-attachments/assets/0e7889e2-1662-48b6-9d4c-150bb29f376d" width="600">   

Si existeixen altres objectes relacionats amb la taula (vistes, triggers, funcions...) mitjançant les clàusules **CASCADE** i **RESTRICT** inidicarem com s'ha de comportar la sentència, amb CASCADE forcem l'eliminació de la taula i de totes les seves dependències, en canvi, amb l'opció per defecte RESTRICT no s'eliminarà la taula si existeixen dependències.

> Exemple:    
```sql   
  DROP TABLE IF EXISTS author;
```   
La clàusula IF EXISTS força al sistema a verificar si la taula existeix, en cas afirmatiu executa la sentència, en cas negatiu no fa res. Sense aquesta clàusula si la taula no existeix el sistema ens tornaria un error.    

### CANVIAR EL NOM D'UNA TAULA    

Per canviar el nom d'una taula, vista, seqüència o sinònim, executarem la instrucció ALTER [objecte] ... RENAME.
Per poder canviar el nom d'un objecte s'ha de ser el propietari de l'objecte.    

<img src="https://github.com/user-attachments/assets/a6ca9435-4d01-4f7c-820b-773eaee8cffd" width="600">    

### ADDICIÓ DE COMENTARIS EN UNA TAULA    

Podem afegir comentaris a una taula o columna amb la comanda COMMENT ON.

> Exemples:    
```sql   
  COMMENT ON TABLE emp 
  IS 'Employee Information'; 

  COMMENT ON COLUMN emp.id
  IS 'Column id Information';
```   
## RESTRICCIONS (CONSTRAINTS)    

Les **restriccions** o *constraints* forcen regles en l'àmbit de taula. Les *constraints* prevenen l'esborrament d'una taula si hi ha dependències.
Són vàlids els tipus de restriccions següents:   
 
+ NOT NULL     
+ UNIQUE   
+ PRIMARY KEY   
+ FOREIGN KEY    
+ CHECK    
+ DEFAULT    

Podem assignar un nom a la restricció, en cas contrari el servidor en generarà un usant el format *table-name_pkey*. Es pot crear una restricció en el moment de **crear la taula**, o bé, **després que la taula ja ha estat creada**. Es pot definir una restricció, en **l'àmbit de columna** o en **l'àmbit de taula**. Podrem consultar les *constraints* mitjançant el diccionari de dades.     

<img src="https://github.com/user-attachments/assets/fd9812d5-6c09-414a-b40f-419e2e9c477d" width="500">    

> Exemple:    
```sql   
  CREATE TABLE emp(
         empno NUMERIC(4),
         empname VARCHAR(10),
         deptno NUMERIC(7,2) NOT NULL,
  CONSTRAINT emp_empno_pk PRIMARY KEY (empno));
```   
Les *constraint* es poden definir en l'àmbit de columna:   

<img src="https://github.com/user-attachments/assets/f43f9a8d-118d-42fa-898f-e05e7b3f7fec" width="500">   

O bé, es poden definir en l'àmbit de taula:    

<img src="https://github.com/user-attachments/assets/cd15a71b-bf34-44ce-b4f2-560e1a17f8ab" width="500">    

### CONSTRAINT NOT NULL    

Assegura que els valors NULL no seran permesos per a la columna. La constraint NOT NULL es defineix sempre en l'àmbit de columna.     

<img src="https://github.com/user-attachments/assets/ac925994-d9a0-49f1-8d8d-238f4e21ca25" width="450">    

> Exemple    
```sql   
  CREATE TABLE emp( 
     empno NUMERIC(4),
     ename VARCHAR(10) NOT NULL,
     job VARCHAR(9),
     mgr NUMERIC(4),
     hiredate DATE,
     sal NUMERIC(7,2),
     comm NUMERIC(7,2),
     deptno NUMERIC(7,2) NOT NULL);
```    

### CONSTRAINT UNIQUE KEY   

Assegura que els valors d'una columna, o la combinació de valors de diverses columnes, no es puguin repetir, és a dir, que siguin únics.   

<img src="https://github.com/user-attachments/assets/e9acd58c-6bc6-44e3-a140-2e468a023df0" width="450">   

Aquesta *constraint* es pot definir, bé en l'àmbit de taula o bé, en l'àmbit de columna:     

> Exemples:    
```sql    
 CREATE TABLE dept(
   deptno NUMERIC(2),
   dname VARCHAR (14),
   loc VARCHAR (13),
   CONSTRAINT dept_dname_uk UNIQUE(dname));
```   
```sql   
 CREATE TABLE dept(
   deptno NUMERIC(2),
   dname VARCHAR(14) UNIQUE,
   loc VARCHAR(13));
```    
Podem definir múltiples columnes, en aquest cas el que no es pot repetir és qualsevol combinació de valors de les múltiples columnes.
```sql    
 CREATE TABLE dept(
   deptno NUMERIC(2),
   dname  VARCHAR(14),
   loc	  VARCHAR(13),
   CONSTRAINT dept_dname_uk UNIQUE(dname,loc));
```    

### CONSTRAINT PRIMARY KEY   

Estableix quina columna o conjunt de columnes seran la clau primària de la taula. Recordem que els valors de la clau primària han de ser únics i no pot tenir valors NULL.    

<img src="https://github.com/user-attachments/assets/e02cfec7-2df3-4998-8e61-02577ca77ca2" width="500">    

Aquesta *constraint* es pot definir, bé en l'àmbit de taula o bé, en l'àmbit de columna:     

> Exemples:    
```sql   
CREATE TABLE dept(
 deptno NUMERIC(2),
 dname	VARCHAR(14),
 loc	VARCHAR(13),
 CONSTRAINT dept_deptno_pk PRIMARY KEY(deptno));
```   
```sql   
CREATE TABLE dept(
 deptno NUMERIC(2) CONSTRAINT dept_deptno_pk PRIMARY KEY,
 dname	VARCHAR(14),
 loc	VARCHAR(13));
```   

Quan tenim una clau primària múltiple la única opció és definir-la en l'àmbit de taula.    

> Exemple:    
```sql    
CREATE TABLE pelicula_actor(
 IdPeli   NUMERIC(4),
 IdActor  NUMERIC(5),
 fecha	  DATE,
 PRIMARY KEY(IdPeli, IdActor));
```    
### CONSTRAINT FOREIGN KEY   

Estableix quina columna o conjunt de columnes seran una clau forana. Recordem que els valors de la clau forana han d'existir en la columna que referencien o bé ser NULL.    

<img src="https://github.com/user-attachments/assets/baec4e2f-f9b9-4735-bfc1-b6f8baf2fbd8" width="700">    

Aquesta *constraint* es pot definir, bé en l'àmbit de taula o bé, en l'àmbit de columna:   

> Exemples:    
```sql     
  CREATE TABLE emp(
  	empno 	NUMERIC(4) PRIMARY KEY,
  	ename	VARCHAR(10) NOT NULL,
  	deptno	NUMERIC(7,2) NOT NULL,
  	sal	NUMERIC(7,2),
  	CONSTRAINT emp_deptno_fk FOREIGN KEY (deptno)
 		REFERENCES dept (deptno));
```   
```sql    
  CREATE TABLE emp(
    empno NUMERIC(4) PRIMARY KEY,
    ename VARCHAR(10) NOT NULL,
    deptno NUMERIC(7,2) NOT NULL CONSTRAINT emp_deptno_fk REFERENCES dept(deptno),
    sal NUMERIC(7,2),
    comm NUMERIC(7,2));  
```    

Paraules reservades:    

+ FOREIGN KEY: Defineix la columna a la taula filla a nivell de constraint de taula.    
+ REFERENCES : Identifica la taula i columna a la taula.    
+ ON DELETE CASCADE : Permet esborrar a la taula pare i esborrar registres dependents de la taula filla.    
+ ON DELETE SET NULL|SET DEFAULT : Converteix els valors de clau aliena dependents en valors nuls, en el seu valor per defecte.    
+ ON DELETE RESTRICT|NO ACTION : No permet esborrar a la taula pare si existeixen valors dependents de la taula filla.    

> Una altre exemple:    
```sql    
  CREATE TABLE emp(				
  	empno 	NUMERIC(4) PRIMARY KEY,
  	ename	VARCHAR(10) NOT NULL,
  	job	VARCHAR(9),
  	mgr	NUMERIC(4),
  	hiredate DATE,
  	sal	NUMERIC(7,2),
   	comm	NUMERIC(7,2),
  	deptno	NUMERIC(7,2) NOT NULL,
 	CONSTRAINT emp_deptno_fk FOREIGN KEY (deptno)
 	REFERENCES dept (deptno)
        ON DELETE CASCADE);
```   

### CONSTRAINT CHECK     
Defineix una condició que ha de satisfer cada fila. Aquesta *constraint* es pot definir, bé en l'àmbit de taula o bé, en l'àmbit de columna:

> Exemple:   
```sql   
  CREATE TABLE dept(
     deptno NUMERIC(2) PRIMARY KEY ,
     dname VARCHAR(14),
     loc VARCHAR(13),
     CONSTRAINT check_deptno_ok  
     CHECK (deptno BETWEEN 10 AND 99),
     CONSTRAINT check_dname_ok
     CHECK (dname = UPPER(dname)));  
```    
```sql    
  CREATE TABLE emp (
    empno    NUMERIC(4) PRIMARY KEY,
    empname  VARCHAR(20),
    es_jefe  CHAR(1) CHECK (es_jefe IN('S','N')));
```    

La sintaxi és igual que la que utilitzem en una clàusula WHERE d'una consulta:   
> Veure: [Clàusula Where](https://www.postgresqltutorial.com/postgresql-tutorial/postgresql-where/)   


### CONSTRAINT DEFAULT

Aquesta clàusula defineix un valor per defecte quan no s’informa el valor de la columna de forma explícita. Aquesta clàusula sempre es defineix a nivell de columna.

> Exemple:   
```sql   
   CREATE TABLE products (
      product_no integer,
      name text,
      price numeric DEFAULT 9.99);
```   

### AFEGIR/ELIMNAR I ACTIVAR/DESACTIVAR CONSTRAINTS

Mitjançant la comanda ALTER TABLE podem afegir *constraints* a la nostra taula, eliminar-les o bé, activar-les i/o desactivar-les.    

<img src="https://github.com/user-attachments/assets/dff491b3-281e-4af4-9853-b43561ce771e" width="500">   

<img src="https://github.com/user-attachments/assets/c8470239-c17b-4a73-ac0a-6eaca32f9862" width="500">    


> Exemple:    
```sql    
   ALTER TABLE emp
   ADD CONSTRAINT emp_mgr_fk
   FOREIGN KEY (mgr) REFERENCES emp(empno);
```    
> Exemple, eliminar una *constraint*:    
```sql    
   ALTER TABLE emp
   DROP CONSTRAINT emp_mgr_fk; 
```   

Normalment haurem de saber el nom associat a la *constraint*, ja sigui un valor conegut o el que li ha assignat el sistema per defecte, ho podem saber consultant el diccionari de dades.       
```sql
   SELECT *
      FROM pg_catalog.pg_constraint; 
```   
  
> Algunes constraint, com la clau primària es poden eliminar sense necessitat de referenciar-les pel seu nom.
```sql    
   ALTER TABLE dept
   DROP PRIMARY KEY;    
```    
Finalment, ens pot ser útil en algun moment determinat desactivar alguna constraint (per exemple una check constraint), i en qualsevol moment tornar-la a habilitar o activar.
> Exemple:    
```sql    
   ALTER TABLE emp
   DISABLE CONSTRAINT emp_empno_p k;
```   
```sql   
   ALTER TABLE emp
   ENABLE CONSTRAINT emp_empno_p k;
```    

























 




  

