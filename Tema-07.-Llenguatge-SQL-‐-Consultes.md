## LLENGUATGE DE CONSULTA SQL

Una consulta serveix per extreure informació d'una base de dades. També permet manipular dades com: afegir, eliminar i canviar. Pel que podem definir que una consulta és aquella sol·licitud que es dona a una base de dades per extreure o manipular dades.
No obstant això, no només s'ha d'escriure una "sol·licitud" aleatòria, hem d'escriure una consulta basant-nos en un conjunt de codis predefinits, de manera que la base de dades pugui entendre la instrucció. Per dur-ho a terme utilitzarem un llenguatge de consulta, el llenguatge SQL (Structured Query Language). [Llenguatge SQL](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/wiki/Tema-04.-Bases-de-dades-relacionals-(Postgresql)-i-llenguatge-SQL#llenguatge-sql)    

## CONSULTES SENZILLES   

La sol·licitud d'informació a una base de dades es realitza a través d'una sentència anomenada **SELECT**, que permet seleccionar les columnes que es mostraran i en l'ordre en què es farà. Simplement, és la comanda que la base de dades interpreta com que sol·licitarem informació. 
Aquesta comanda només obté informació, i tot i que la sortida es pot formatar de diferents formes, es poden utilitzar funcions, expressions, etc. **en cap cas es modifica la informació de la base de dades**.    

<img src="https://github.com/user-attachments/assets/cbac033a-cc3c-4bca-8b78-d89489e3c1bc" width="500">    

L'estructura d'una sentència SELECT bàsica és la següent:    

<img src="https://github.com/user-attachments/assets/ac0c33cc-4a18-4707-938b-bd868783a4fb" width="500">    

A les "paraules reservades" del llenguatge que ens permeten construir les sentències SQL les anomenem **clàusules** o **paraules clau**.        
 
Clàusules bàsiques:   

+ **SELECT**: Identifica quines columnes.    
+ **FROM**: Identifica quines taules. 
> [!Note]    
> En alguns SGBD com Postgresql la clàusula FROM no és obligatòria.     
> Llavors la sentència SQL no fa referència a cap taula.    
   
> Exemple:
> Selecciona totes les files de la taula *departments*     
> ```sql    
>  SELECT * 
>  FROM departments
> ```    
> <img src="https://github.com/user-attachments/assets/1e996a9e-a5b5-4684-839d-5a918d00f587" width="300">   

> Exemple:    
> Selecciona determinades columnes de la taula *departments*    
> ```sql   
>   SELECT DEPARTMENT_ID, LOCATION_ID
>   FROM DEPARTMENTS; 
> ```    
> <img src="https://github.com/user-attachments/assets/1b5092f4-7c08-4607-bcc4-a5776c091b6e" width="200">   

### SINTAXI SENTÈNCIES SQL    

+ Depèn de l'entorn són sensibles a majúscules/minúscules. Es recomana utilitzar les paraules clau SQL en majúscula.     
+ Poden ocupar una o diverses línies.     
+ Les paraules clau no poden ser abreujades ni dividides.      
+ Les clàusules solen estar col·locades en línies separades.         
+ S’utilitzen sagnies per millorar la lectura.    

> Exemple:    
> ```sql   
> SELECT employee_id, first_name, salary
>   FROM employees
>   WHERE employee_id = 100;
> ```    

### EXPRESSIONS ARITMÈTIQUES    

Podem crear expressions amb dades numèriques i dates mitjançant operadors aritmètics. No es poden utilitzar en la clàusula FROM.    

<img src="https://github.com/user-attachments/assets/db2163de-c7f0-4f71-906d-fb421cf7a77a" width="300">   

> Exemple:   
> ```sql    
> SELECT first_name, salary, salary + 100
>  FROM employees;
> ```   
> <img src="https://github.com/user-attachments/assets/b4b56585-5b0c-4fd3-b217-a429484d94e7" width="250">   

Prioritat dels operadors:    
+ La multiplicació i la divisió tenen prioritat sobre la suma i la resta.    
+ Els operadors de la mateixa prioritat s'avaluen d'esquerra a dreta.     
+ Els parèntesis poden ser usats per canviar la prioritat d'avaluació i per clarificar sentències.     

> Exemples:     
> SELECT first_name, salary, 12*salary+100    
>   FROM employees;    
>    
> <img src="https://github.com/user-attachments/assets/1fd0ce82-55b4-4b47-9916-77fef15ba164" width="250">       
>     
> SELECT first_name, salary, 12*(salary+100)    
>   FROM employees;     
>   
> <img src="https://github.com/user-attachments/assets/1dd728ca-a9a1-40ca-a05f-f4f55edf476a" width="250">     

### EL VALOR NUL    

+ Valor **nul** és no disponible, no assignat, desconegut o no aplicable.    
+ Valor nul no és el mateix que zero ni que un espai en blanc.     

> Exemple:     
> ```sql    
> SELECT first_name, salary, commision
>   FROM employees;
> ```    
> <img src="https://github.com/user-attachments/assets/146c4021-3eef-4762-8489-9b0b6fc2bdcf" width="250">    

+ Depenent de l'editor (psql, pgAdmin...) el valor nul es representarà en blanc o bé amb l'anotació (null) o [null].      

+ Qualsevol expressió aritmètica que contingui valors nuls s'avaluarà com a nul·la.    

> Exemple: Operació aritmètica sobre la columna 'commision' que té valors nul.   
> ```sql   
> SELECT first_name, 12*salary+commision
>   FROM employees;
> ```     
> <img src="https://github.com/user-attachments/assets/48caca10-d593-4fe4-bba8-83dc4a457aef" width="250">   

### DEFINICIÓ D'ÀLIES DE COLUMNA    

+ Com hem vist en els exemples anteriors quan utilitzem expressions el nom de la columna quan se'ns presenta en el resultat és "?column?". Un àlies de columna canvia el nom d'una capçalera de columna.    
+ És útil especialment en càlculs.   
+ Se situa darrere del nom de la columna. (la paraula **AS** és opcional i s'utilitza entre la columna i l'àlies).    
+ Requereix tancar-lo entre cometes dobles si conté caràcters especials (espais, guions, accents...)

> Exemple: Us d'àlies en diferents columnes, utilitzant diferent sintaxi.
>    
> ```sql      
> SELECT first_name name, salary AS sal, 12*salary AS "Anual Salary" 
>   FROM employees;
> ```    
>     
> <img src="https://github.com/user-attachments/assets/8d6ec01f-22c6-4ca5-bd1f-042d4607839c" width="250" >   

### OPERADOR DE CONCATENACIÓ    

+ Concatena columnes o cadenes de caràcters a altres columnes.    
+ Està representat per dues barres verticals ||    
+ Crea una columna resultat que és una expressió de caràcters.    

> Exemple: Consulta que concatena els valors dels camps first_name i last_name afegint un espai en blanc.
> ```sql    
> SELECT first_name || ' ' || last_name
>   FROM employees;
>```    
> <img src="https://github.com/user-attachments/assets/334c1635-a9ed-4024-9568-b436f19c5c3c" width="150">    

### CADENES DE CARÀCTERS LITERALS.     

+ Un literal és un caràcter, número o data inclòs a la SELECT    
+ Els valors literals de tipus data i caràcter han d’escriure's entre de cometes simples.
+ Cada cadena de caràcters té una sortida per a cada fila retornada.    

> [!IMPORTANT]    
> A diferència de la majoria de llenguatges de programació que representen les cadenes de caràcters o string amb cometes dobles " en el llenguatge SQL utilitzem cometes simples **'**     

> Exemple:    
> ```sql    
> SELECT first_name || ' works in ' || department_name "Name and department"
>   FROM employees e JOIN departments d
>        ON e.department_id = d.department_id;
> ```    
> <img width="220" src="https://github.com/user-attachments/assets/df3496bc-6741-463b-b8a8-fac1da79241f">    

### FILES DUPLICADES    

Les consultes per defecte mostren totes les files, incloent-hi files duplicades.    
 
> Exemple:    
> ```sql    
> SELECT department_id 
>   FROM employees;
> ```    
> <img width="120" alt="image" src="https://github.com/user-attachments/assets/e25780c3-f2d0-4b0d-b9fb-5c050846f8b8">    

Les files duplicades es poden suprimir de la sortida utilitzant la clàusula **DISTINCT**. 
> [!IMPORTANT]    
> Dues files estan duplicades quan el valor de cada una de les columnes és el mateix.     

> Exemple:    
> ```sql    
> SELECT DISTINCT department_id
>   FROM employees;
>```    
> <img width="110" src="https://github.com/user-attachments/assets/6b4ae0ee-4ab1-4751-9cca-c4173dab0a73">    

## RESTRICCIÓ I ORDENACIÓ DE DADES    

Les consultes que hem vist fins ara recuperaven totes les files d'una taula, això no és pas el que ens interessa habitualment, sinó que ens interessa més limitar el nombre de files retornades.    

<img width="500" src="https://github.com/user-attachments/assets/a96a2773-d024-41b8-a1e9-f2348616d055">    

Per limitar les files seleccionades mitjançant una o diverses condicions utilitzarem la clàusula **WHERE**.     

<img width="500" src="https://github.com/user-attachments/assets/7ae774ac-10f8-4902-a1b2-5fc2d2efcd6f">    

La clàusula WHERE s'escriu després de la clàusula FROM.    

> Exemple: Seleccionem el nom, numero de departament i salari de tots els empleats que cobren més de 6000.  
> ```sql    
> SELECT first_name, department_id, salary
>  FROM employees
>  WHERE salary > 6000;
> ```    
> <img width="250" src="https://github.com/user-attachments/assets/61cb65b4-4034-492d-a5c6-736fc60ae31d">     

+ Les cadenes de caràcters o les dates es tanquen entre cometes simples.    
+ Les expressions de tipus caràcter són sensibles a majúscules/minúscules i els valors de tipus data i número són sensibles al format.    
+ El format data per defecte és 'yyyy-mm-dd' (on yyyy són els 4 dígits de l'any, mm són els 2 dígits del mes i dd són els 2 dígits del dia del mes).    
+ Els nombres s'escriuen sense '' i en el seu format el separador de decimals és el '.'    

> El seguent exemple no retorna cap fila (tot i que hi ha un treballador amb cognom Chen):     
> ```sql    
> SELECT *
> FROM employees
> WHERE last_name = 'chen';    
> ```     
> Això és perquè en la base de dades la informació del camp last_name de la taula employees està desada amb el primer caràcter en majúsucules.    

Els operadors de comparació utilitzats en el llenguatge SQL són:    

<img width="350" src="https://github.com/user-attachments/assets/e7944aef-16b1-4cb6-8215-db2bea2aed6b">    

> Exemple: Seleccionem els empleats, salaris i comissions dels empleats on el salari sigui inferior o igual a 10000   
> ```sql     
> SELECT first_name, salary, commision
>  FROM employees
>  WHERE salary <= 10000;
> ```     
> 
<img width="250" src="https://github.com/user-attachments/assets/7d0350e0-e2d7-4264-ae9a-e751ec4e58c1">    

### ALTRES OPERADORS DE COMPARACIÓ    

<img width="500" src="https://github.com/user-attachments/assets/7f999330-7203-4db0-a44e-ed9076a40ad0">     

#### OPERADOR IN

Utilitzem la condició **IN** de pertinença per comprovar si hi ha valors en una llista . Si els valors de la llista son alfanumèrics hauran d’anar entre cometes.    

> Exemple: Seleccionem tots els empleats que tenen com a caps (manager) algun dels seguents identificadors: 100, 102, 103    
> ```sql    
> SELECT employee_id, first_name, salary, manager_id 
>  FROM employees 
>  WHERE manager_id IN (100, 102, 103);
> ```    
<img width="350" src="https://github.com/user-attachments/assets/6bfedfaa-fa76-4920-812b-dbb0e058c3b7">     

#### OPERADOR BETWEEN     

Utilitzem la condició **BETWEEN** per visualitzar registres basats en un rang de valors. Els límits inferior i superior estan inclosos.    

> Exemple: Seleccionem tots els empleats que tenen un salari entre 10000 i 15000.     
> ```sql    
> SELECT  employee_id, first_name, salary
>  FROM employees 
>  WHERE salary BETWEEN 10000 AND 15000;
> ```    
<img width="300" src="https://github.com/user-attachments/assets/a769aff4-9987-48a4-9d08-25d46b6877d5">     

#### OPERADOR LIKE     

Utilitzarem l'operador **LIKE** per executar recerques en cadenes de caràcters que incloguin comodins.     
Les condicions de recerca poden contenir caràcters o nombres. 
+ "%" denota zero a diversos caràcters a partir de la posició indicada.    
+ "_" denota 1 sol caràcter en la posició indicada.  

> Exemple: Seleccionem tots els treballadors que el seu nom comença per la lletra S.
> ```sql    
> SELECT employee_id, first_name, salary
> FROM employees 
> WHERE first_name LIKE 'S%'; 
> ```     
> <img width="300" src="https://github.com/user-attachments/assets/fc1fa6e4-0ad2-42be-bf94-85a07c496488">     

Es poden combinar patrons de caràcters. Es pot fer servir l'identificador ESCAPE "\" per cercar "%" i "_"

> Exemple: Cercar tots els treballadors el nom dels quals comença per qualsevol lletra i a continuació conté la lletra o.
> ```sql    
> SELECT employee_id, first_name, salary
> FROM employees 
> WHERE first_name LIKE '_o%'; 
> ```      
> <img width="300" src="https://github.com/user-attachments/assets/e79b6f99-868f-429c-89ee-b6da87cd0801">     

#### OPERADOR IS NULL     

Quan necessitem verificar la presència del valor nul utilitzem l'operador **IS NULL**     

> Exemple: Seleccionem les dades dels treballadors que no tenen un cap (manager) assignat.    
> ```sql     
> SELECT employee_id, first_name, manager_id
> FROM employees
> WHERE manager_id IS NULL;
> ```     
> <img width="300" src="https://github.com/user-attachments/assets/f650982a-eb5c-4d81-a61b-4ba7122c06ac">      

> [!IMPORTANT]   
> Quan es comença a aprendre SQL un dels principals errors és utilitzar el NULL amb l’operador '=' com per exemple “WHERE mgr = NULL”. Això es un error
important, per què NULL no és un valor i per tant no es pot igualar a res.

### OPERADORS LÒGICS     

Quan necessitem establir més d'una condició en la clàusula WHERE haurem d'enllaçar-les mitjançant operadors lògics.    

<img width="500" src="https://github.com/user-attachments/assets/7ae63449-9319-49a1-9d97-57f7eb4cb400">    

+ **AND** requereix que totes dues condicions siguin certes (TRUE).

> Exemple: Seleccionem tots aquells treballadors que tenen un salari superior a 7000 i la seva feina és "Accountant" (job_id = 6)
> ```sql     
> SELECT employee_id, first_name, job_id, salary
>  FROM employees
>  WHERE salary > 7000
>  AND job_id = 6; 
> ```    
> <img width="350" src="https://github.com/user-attachments/assets/1f6e3543-d9af-4b33-9be4-a251a36af138">      

+ **OR** requereix que alguna de les condicions sigui certa (TRUE).    

> Exemple: Seleccionem tots aquells treballadors que tenen un salari superior a 7000, o bé, que la seva feina sigui "Accountant" (job_id = 6)    
> ```sql    
> SELECT employee_id, first_name, job_id, salary
>  FROM employees
>  WHERE salary > 7000
>  OR job_id = 6; 
> ```   
> <img width="350" src="https://github.com/user-attachments/assets/e7ca3745-ceea-44d4-95e9-852de9e1b0fa">      

+ **NOT** nega una condició.   
 
> Exemple: Seleccionem tots aquells treballadors que no tenen com a feina ni "President", ni "Accounting manager", ni "Accountant".    
> ```sql     
> SELECT employee_id, first_name, job_id, salary
>  FROM employees
>  WHERE NOT job_id IN (2, 4, 6); 
> ```   
> <img width="350" src="https://github.com/user-attachments/assets/b01589b5-5118-477f-b4a5-bc9f7806638c">      

### REGLES DE PRIORITAT DELS OPERADORS 

Alhora d'escriure sentències SQL és important saber com actua l'analitzador SQL alhora d'avaluar els diferents operadors ja que segueix un determinat ordre de prioritats. Recordem que sempre podem establir l'ordre utilitzant parèntesis.

<img width="450" src="https://github.com/user-attachments/assets/c2f39736-3857-407b-89d9-f0b07fe457ff">      

> Exemple 1: 
> ```sql     
> SELECT employee_id, first_name, job_id
> FROM employees 
> WHERE job_id = 9 
> OR job_id = 6
> AND salary > 8000; 
> ```     
>  <img width="350" src="https://github.com/user-attachments/assets/ea2f2c8e-eeac-4246-ab40-c8a8dd6a0d19">     
>    
> Per l'ordre que hem vist abans primer s'avaluarà AND i seguidament OR. Per tant obtindrem tots els treballadors que treballen com a "Accountant" i a més guanyen més de 8000, i també, tots els treballadors que treballen com a "Programmer".  

> Exemple 2: 
> ```sql     
> SELECT employee_id, first_name, job_id
> FROM employees 
> WHERE (job_id = 9 
> OR job_id = 6)
> AND salary > 8000; 
> ```     
>  <img width="350" src="https://github.com/user-attachments/assets/3faba72d-541c-493a-96f2-1861a0020a50">    
>    
> En aquest cas hem forçat que s'avalui primer OR ja que està entre parèntesi i a continuació AND. Per tant obtindrem tots els treballadors que treballen com a "Accountant", o bé, com a "Programmer", i que guanyen més de 8000.  

### ORDENAR EL RESULTAT. CLÀUSULA ORDER BY    

Per definició en el model relacional, els registres no es guarden ordenats. Si volem obtenir resultats ordenats els hem d’ordenar explícitament.     

<img width="500" src="https://github.com/user-attachments/assets/ea0bc2ef-4471-406b-bcd3-01a8da88f02d">     

La clàusula ORDER BY sempre va al final de la sentència SELECT.   

+ **ASC** indica que l'ordre ha de ser ascendent. (És el valor per defecte).  
  + Nombres. Ordenarà de menor a major.     
  + Dates. Ordenarà de més antic a més nou.   
  + Caràcters. Ordenarà en ordre ascendent segons l'ordre alfabètic A - Z     

+ **DESC** indica que l'ordre ha de ser descendent. 
  + Nombres. Ordenarà de major a menor.     
  + Dates. Ordenarà de més nou a més antic.   
  + Caràcters. Ordenarà en ordre descendent segons l'ordre alfabètic Z - A

En la clàusula ORDER BY podem indicar el nom del camp, una expressió, l'àlies de columna, i fins i tot, un nombre que representa la posició de la columna en la clàusula SELECT. 

> Exemple: 
> ```sql    
> SELECT employee_id, first_name, 12*salary AS "Anual salari", department_id 
> FROM employees 
> ORDER BY department_id DESC, "Anual salari";
> ```     
> <img width="450" src="https://github.com/user-attachments/assets/1d8934d1-aa88-48ea-9438-9b53d836d3d1">     

### CLAUSULES FETCH I LIMIT    

D'avegades ens pot interessar limitar el nombre de files retornades per una consulta.

<img width="500" src="https://github.com/user-attachments/assets/e47b637f-d8c4-4158-8830-ea4186950340">     

+ **LIMIT** no és estàndard, **FETCH** compleix amb l'estàndard SQL 2008.
+ La clàusula LIMIT/FETCH va després d'ORDER BY i s'utilitza per obtenir les primeres/últimes N files retornades per una consulta.    

> Exemple: Seleccionem les dades de tots els empleats ordenades per data de contractació, però només volem les dues primeres files, que serien els dos treballadors més "antics".     
> ```sql    
> SELECT employee_id, first_name, hire_date 
> FROM employees 
> ORDER BY hire_date 
> LIMIT 2;   
> ```     
> <img width="300" src="https://github.com/user-attachments/assets/3c747cca-00a9-4b4b-b11d-169c4f56728c">      

La clàusula FETCH té una sintaxi més complexe:   

+ FETCH { FIRST|NEXT } [row_count] { ROW|ROWS } ONLY     

> Exemple: Seleccionem les mateixes dades de l'exemple anterior utilitzant FETCH    
> ```sql    
> SELECT employee_id, first_name, hire_date 
> FROM employees 
> ORDER BY hire_date 
> FETCH FIRST 2 ROW ONLY;   
> ```     

## FUNCIONS DE FILA ÚNICA     

Una funció és una porció de codi independent que realitza una tasca específica, que pot ser executada en qualsevol part del codi principal (mitjançant una crida) i que pot rebre valors d'entrada (arguments) i normalment retornarà un valor de sortida.       

<img width="500" src="https://github.com/user-attachments/assets/b28fd5fe-d12c-4b2f-b87f-f5fd89341ce5">     

En el llenguatge SQL tenim dos tipus de funcions, les anomenades funcions d'una sola fila (reben com entrada un valor d'una fila i retornen un valor en una única fila), i les anomenades funcions de diverses files (reben com entrada els valors de diverses files i retornen un valor en una única fila).       

<img width="500" src="https://github.com/user-attachments/assets/8abd123a-f00f-4084-8302-60e6a14fb418">     

### CARACTERÍSTIQUES DE LES FUNCIONS D'UNA SOLA FILA    
     
<img width="500" src="https://github.com/user-attachments/assets/642e58fa-f047-43c0-b1e2-af9a7d2f3c94">    

+ Manipulen ítems de dades.    
+ Accepten arguments i retornen un valor.    
+ Actuen sobre cada fila retornada.         
+ Retornen un resultat per fila.  
+ Poden modificar el tipus de dada.    
+ Es poden aniuar.    
+ Accepten arguments columna o expressió.   
+ Es poden utilitzar en totes les clàusules, excepte en el FROM.  
     
<img width="500" src="https://github.com/user-attachments/assets/a3c178cd-2b2e-42fe-aed8-b012f11bfd0a">     
  
     
> [!important]     
> Les funcions són pròpies del SGBD, no són estàndard, per tant poden ser diferents en funció del SGBD utilitzat. En aquest tema ens referim a les funcions PostgreSql.    
   
### FUNCIONS DE CARÀCTERS    

+ Accepten com entrada una cadena de caràcters.     
+ Retornen com a sortida una cadena de caràcters o un nombre.    

[Postgresql String Functions](https://www.postgresqltutorial.com/postgresql-string-functions/)     

#### MANIPULACIÓ DE MAJÚSCULES/MINÚSCULES    

<img width="500" src="https://github.com/user-attachments/assets/6dbb4f5f-44ed-42f3-8e46-4eb3614bb968">     

> Exemples:    
> ```sql     
> SELECT first_name, last_name, salary
> FROM employees 
> WHERE last_name = 'chen'; 
> ```     
> No retorna cap fila.
> ```sql    
> SELECT first_name, last_name, salary
> FROM employees 
> WHERE LOWER(last_name) = 'chen'; 
> ```    
> <img width="350" src="https://github.com/user-attachments/assets/4e379cfd-3f5e-436b-9e3a-e8dcb9457f5a">   
>             
> Mateix exemple, però ara a més visualitzem el nom i cognom de l'empleat amb majúscules.        
> ```sql     
> SELECT UPPER(first_name) Nom, UPPER(last_name) Cognom, salary 
> FROM employees  
> WHERE LOWER(last_name) = 'chen';  
> ```     
> <img width="250" src="https://github.com/user-attachments/assets/7cd66452-69a5-43cc-9067-5c693bb5c929">      

#### MANIUPULACIÓ DE CARÀCTERS    

Aquestes són les funcions més habituals per a la manipulació de cadenes de caràcters.    

<img width="500" src="https://github.com/user-attachments/assets/baed4211-a686-4e1d-a9ba-17eeffa39c2b">  
   
> Exemple: Seleccionem el nom, el nom i cognom concatenats, la mida del nom i la posició que ocupa la primera aparició de la lletra A en el nom de tots els empleats que el seu nom comença per Alex    
> ```sql    
> SELECT first_name, CONCAT(first_name, job), LENGTH(first_name),
> POSITION('A' in ename)
> FROM employees
> WHERE SUBSTR(first_name,1,4) ='Alex';
> ```     
> <img width="350" src="https://github.com/user-attachments/assets/1dee387b-1163-4976-ba84-533b35e177af">     

### FUNCIONS NUMÈRIQUES    

+ Accepten com entrada un valor numèric.     
+ Retornen com a sortida un valor numèric.   

[Postgresql Math Functions](https://www.postgresqltutorial.com/postgresql-math-functions/)     

#### FUNCIÓ ROUND    
Obtenim un valor numèric arrodonit a n decimals. Si no indiquem l'argument numero de decimals arrodoneix a 0 decimals.    

> Exemple:    
> ```sql    
> SELECT ROUND(45.923,2), ROUND(45.923,0), ROUND(45.923,-1);   
> ```     
> <img width="200" src="https://github.com/user-attachments/assets/c2c2deae-2122-450d-8a8e-30d62b723e00">   

#### FUNCIÓ TRUNC    

Obtenim un valor numèric truncat a partir del decimal n, si s'omet el nombre de decimals trunca a 0 decimals.    

> Exemple:    
> ```sql    
> SELECT TRUNC(45.923,2), TRUNC(45.923,0), TRUNC(45.923,-1);   
> ```       
> <img width="200" src="https://github.com/user-attachments/assets/31aec6d4-72c9-4e6e-bea4-9917820424b6">     

#### FUNCIÓ MOD    

Obtenim el residu de dividir el nombre argument 1 per el nombre argument 2.     

> Exemple:    
> ```sql    
> SELECT employee_id, first_name, salary, MOD(salary, 1000) 
> FROM employees;
> ```   
> <img width="350" src="https://github.com/user-attachments/assets/a265a105-676f-4179-bf63-9668701bcfe4">    

### TREBALL AMB DATES     

PostgreSql utilitza diferents tipus per emmagatzemar dates.    

+ **DATE**: Emmagatzema només dates (sense temps) usant 4 bytes (des de 4713 A.C. fins a 5874897 D.C.). Per defecte en el format yyyy-mm-dd.
+ **TIMESTAMP**: Emmagatzema dates i temps usant 8 bytes. Per defecte en el format yyyy-mm-dd hh:nn:ss.ds-e7     

El format de data per defecte depèn de l' aplicació client que utilitzem.    

Es pot modificar amb la comanda:    
```sql  
  SET TIMEZONE = '<descripció zona>'    
```   
Podem veure la nostra zona amb la comanda: 
```sql    
  SHOW TIMEZONE
```     

#### FUNCIÓ NOW()

La función **NOW()** retorna la data i hora del servidor on tenim instal·lat el SGBD. Amb la funció **NOW()::DATE** obtindrem només la data, sense la hora. Per saber la data i hora també podem fer servir els paràmetres interns CURRENT_DATE i CURRENT_TIME.   

> Exemple:     
> ```sql    
> SELECT NOW(), NOW()::DATE, CURRENT_DATE, CURRENT_TIME;
> ```    
> <img width="500" src="https://github.com/user-attachments/assets/fbea8524-0971-4abc-84a5-abe77efcfe77">      

Podem sumar o restar dues dates per trobar el nombre de dies entre elles, per exemple Now () – '1 year' resta un any a la data actual.
També podem sumar un interval de dies, mesos, anys a una data.

> Exemple: Amb aquesta consulta podem saber quants dies/setmanes porten els treballadors a l’empresa
> ```sql    
> SELECT first_name, (now()::date - hire_date) / 7 weeks
> FROM employees;
> ```     
> <img width="200" src="https://github.com/user-attachments/assets/97b53d2b-fb4d-4a25-85a6-20333f7af43e">     

### FUNCIONS AMB DATES 

+ Accepten com entrada un valor data.     
+ Retornen com a sortida un valor data, un interval o una nombre.  

[Postgresql Date Functions](https://www.postgresqltutorial.com/postgresql-date-functions/)      

<img width="500" src="https://github.com/user-attachments/assets/a3a953e4-4aff-449c-9486-1a3c9e1707eb">          

Alguns exemples:     

<img width="400" alt="image" src="https://github.com/user-attachments/assets/8e0094ed-9d39-4cf0-9741-bcebda0d24c4">     

### CONVERSIÓ DE DADES    

En algunes ocasions serà necessàri fer conversions de dades ja sigui perquè una funció necessita un argument alfanumèric i li hem de passar un nombre, o perquè volem convertir un valor alfanumèric que sabem que és un nombre per poder realitzar alguna operació aritmètica, etc.    

Els SGBD permeten realitzar dos tipus de conversions de dades: implícites i explícites.    

+ Conversió implícita:    
És aquella que duu a terme automàticament el SGBD per a realitzar una assignació o avaluació d'una expressió.    

+ Per assignació:    

<img width="400" src="https://github.com/user-attachments/assets/166d92da-a206-432b-aa57-28d6d151b414">    

+ Per avaluació:    

<img width="400" src="https://github.com/user-attachments/assets/f940c9a0-ecd0-4729-b715-5002fcf19ef7">    

+ Conversió explícita:    

És aquella que forcem explícitament mitjançant funcions del SGBD. Bàsicament utilitzarem les funcions: TO_NUMBER, TO_CHAR i TO_DATE.  

<img width="400" alt="image" src="https://github.com/user-attachments/assets/8733c951-68e3-48a2-ae26-f6e0aae3456c">     

#### FUNCIÓ TO_CHAR    

Aquesta és una funció molt 'versàtil' que ens permet convertir valors numèrics i dates en cadenes de caràcters.    

+ Amb dates:    

<img width="500" src="https://github.com/user-attachments/assets/3b4b8939-6726-4536-bcb8-f6fd0dc1f232">    

Format:
+ S'ha de tancar entre cometes simples i és sensible a majúscules/minúscules.    
+ Inclou un element de format de data vàlid.    
+ Té un element fm (fill mode) per eliminar espais en blanc de farciment o suprimir zeros a l'esquerra.    
+ Està separat de la data per una coma.   

<img width="400" src="https://github.com/user-attachments/assets/82a98cb8-bac6-4f32-a2e5-fd2b45f3d9d9">      

[Postgresql TO_CHAR function](https://www.postgresqltutorial.com/postgresql-string-functions/postgresql-to_char/)     

> Exemple:     
> ```sql     
> SELECT first_name, TO_CHAR(hire_date, 'DD MONTH YYYY') "Data contracte"
> FROM employees;    
> ```    
> <img width="300" src="https://github.com/user-attachments/assets/2ee0568f-455d-4db5-9b28-2c2c0c97ae0f">     

+ Amb nombres:    

<img width="500" src="https://github.com/user-attachments/assets/0863f1d5-e309-42ca-a773-140c478280a1">     

Utilitzem aquests formats per mostrar un nombre en format alfanumèric:  

<img width="400" alt="image" src="https://github.com/user-attachments/assets/ec35c308-b250-4e82-9240-3b6ad33432b4">     

> Exemple:    
> ```sql    
> SELECT TO_CHAR(salary,'99,999') SALARY
>   FROM employees
>   WHERE last_name = 'Chen';
> ```    
> <img width="100" src="https://github.com/user-attachments/assets/0b678f11-fe36-4e38-aa05-79f0e75c9e86">     

#### FUNCIONS TO_NUMBER I TO_DATE    

Convertirem una cadena de caràcters a un format numèric utilitzant la funció TO_NUMBER. 

<img width="450" src="https://github.com/user-attachments/assets/031ac106-030b-4b66-b77c-a56fcdf2cf7c">     

Convertirem una cadena de caràcters a un format data utilitzant la funció TO_DATE.    

<img width="450" src="https://github.com/user-attachments/assets/89e2b8d9-d795-48a9-b6d0-85929c76faa1">    

En aquestes funcions "Format model" indica el format que té la cadena de caràcters i que s'ha de donar perquè la conversió sigui possible.    

### FUNCIONS GENERALS    

Funcions que treballen amb qualsevol tipus de dada i estan relacionades amb l'ús de valors nuls.    

#### FUNCIÓ COALESCE   

Si la primera expressió no és nul·la, retorna aquesta expressió; en cas contrari, fa el mateix amb les expressions restants.  

> Exemple:    
> ```sql    
> SELECT FIRST_NAME, COMMISION, SALARY, COALESCE(COMMISION, SALARY, 10) COMM
> FROM EMPLOYEES;  
> ```     
> <img width="350" src="https://github.com/user-attachments/assets/dc85eb91-119b-4625-85d2-50bd8763894f">     

### EXPRESSIONS CONDICIONALS. L'EXPRESSIÓ CASE   

Facilita les consultes condicionals realitzant el treball d'una sentència IF-THEN-ELSE.    

<img width="500" alt="image" src="https://github.com/user-attachments/assets/1c9400b6-73a1-460f-9e82-57de5f8d5300">     

> Exemple: Sintaxi 1. Avaluem el valor d'una expressió o columna.   
> ```sql    
> SELECT first_name, salary,  
> CASE salary
> WHEN 5000 THEN 'Ets mileurista'
> WHEN 15000 THEN 'Guanyes 15000'
> ELSE 'Misteri'
> END
> FROM employees;    
> ```  
> <img width="300" src="https://github.com/user-attachments/assets/43f17d0c-851d-417d-bc7c-71817d9d06b1">     

> Exemple: Sintaxi 2. Avaluem expressions condicionals.    
> ```sql    
> SELECT first_name, salary,  
> CASE 
> WHEN salary = 5000 THEN 'Ets mileurista'
> WHEN salary > 5000 THEN 'Guanyes més de 5000'
> ELSE 'Guanyes menys de 5000, ets becari'
> END
> FROM employees;    
> ```  
<img width="450" alt="image" src="https://github.com/user-attachments/assets/f3508a03-4b8f-4b0f-8cb2-8a6c5d24fcdc">     

## CONSULTES AVANÇADES - CONSULTES SOBRE VÀRIES TAULES

Fins ara totes les consultes que hem vist obtenien la informació d'una sola taula. En el model relacional les taules (relacions) es relacionen entre elles mitjançant les claus foranes, que referencien una clau primària d'una altra taula amb les que tenen relació. Amb aquest model de dades el més habitual és tenir que obtenir dades de diferents taules que estan relacionades entre elles, per exemple, les dades de la capçalera d'una factura, que incloguin dades concretes del client, formes de pagament, etc. dades que estarien en altres taules.

Tornant a la base de dades HR que estem utilitzant en els exemples, si ens fixem amb les taules employees i departments, aquestes estan relacionades mitjançant la clau forana department_id de la taula employees que referencia a la clau primària department_id de la taula departments. Aquesta relació expressa el departament que té assignat cada treballador.    

<img src="https://github.com/user-attachments/assets/1e3a04d0-35fd-40f1-a828-2ceb7584c675" width="500">    

### UNIÓ DE TAULES

La clàusula JOIN .. ON ens permet realitzar la unió de dues o més taules per a obtenir informació. En el llenguatge SQL tenim diverses variants d'unió 'JOIN' que veurem a continuació.

>[!Important]
> El llenguatge SQL ens proporciona diverses formes d'unir dues o més taules per a obtenir informació. Cada SGBD té la seva pròpia forma però a partir de la revisió SQL-92 s'estandaritza mitjançant la clàusula **JOIN .. ON**.    

<img src="https://github.com/user-attachments/assets/15594b09-5887-4c4a-bd23-6cca342b9c24" width="500">    

Per especificar condicions arbitràries o especificar columnes per unir, s'utiliza la clàusula ON. La condició d'unión es separa d'altres condicions de cerca. La clàusula ON facilita la comprensió del codi.    

> [!Important]
> Per facilitar la comprensió del codi en la clàusula ON només posarem les condicions d'unió entre taules, no hi posarem cap altre condició, per a la resta farem servir la clàusula WHERE.     

### PRODUCTE CARTESIÀ     

El producte cartesià és una operació no desitjable quan realitzem consultes sobre vàries taules. El producte cartesià uneix totes les files de la primera taula amb totes les files de la segona. El producte cartesià es forma quan:     

+ Una condició de join s'omet.     
+ Una condició de join no és vàlida.    

Per evitar un producte cartesià, s'ha d'incloure una condició de join vàlida en la clàusula ON.     

> Exemple: La seguent sentència produeix un producte cartesià.
> ```sql
> SELECT employee_id, first_name, department_name
> FROM employees, departments;
> ```     
> La taula employees té 16 registres, la taula departments té 15 registres, la consulta generarà 16x15 = 240 files.    

### UNIÓ D'IGUALTAT 

Aquest és el tipus d'unió més habitual, consisteix en enllaçar les taules mitjançant la igualtat dels valors de les columnes clau forana de la primera taula i clau primària de la segona.    

Utilitzant la teoria de conjunts sobre els conjunts A (valors clau forana taula A) i B (valors clau primària taula B), podriem representar una unió d'igualtat mitjançant la **intersecció**, és a dir, aquells valors que són coincidents en ambdòs conjunts:    

<img src="https://github.com/user-attachments/assets/35a37791-7e4c-40a0-9174-55cef1ec783d" width="350">    

Podem recuperar registres amb les següents unions d'igualtat:     
 
+ NATURAL JOIN
+ Clàusula USING
+ INNER JOIN (o simplement JOIN)

#### NATURAL JOIN     

Natural Join s'utilitza quan els camps que enllacen les dues taules tenen el mateix nom.   

> Exemple:   
> ```sql   
> SELECT employee_id, first_name, salary, department_name
> FROM employees
> NATURAL JOIN departments;
> ```     
> <img src="https://github.com/user-attachments/assets/f3c8e0d4-c086-417e-8e65-14627116dd2a" width="400">     

#### CLÀUSULA USING    

Using també s'utilitza quan el nom dels camps que enllacen les dues taules tenen el mateix nom, però en aquest cas hem d'especificar quin és el camp que actua de clau forana i clau primària a cada taula.    

> Exemple:    
> ```sql    
> SELECT employee_id, first_name, salary, department_id, department_name
> FROM employees
> INNER JOIN departments USING(department_id);
> ```     
> <img src="https://github.com/user-attachments/assets/c3235c4d-04c0-45f4-be21-0cf6e96e52d5" width="500">    

La diferència amb INNER JOIN que veurem a continuació és que només es mostra una de les dues columnes department_id i no tenim el problema de clau ambigua que veurem a continuació.

#### INNER JOIN     

La clàusula INNER JOIN estableix quines taules unim i mitjançant la clàusula ON establim la condició d'igualtat amb els camps que enllacen ambdues taules, que no tenen perquè dir-se igual. La clàusula INNER és opcional, no cal posar-la.     

> Exemple:    
> ```sql    
> SELECT employee_id, first_name, salary, department_name
> FROM employees e
> INNER JOIN departments d ON e.department_id = d.department_id;
> ```     
> <img src="https://github.com/user-attachments/assets/88f10897-b230-481b-a82c-30ba403bf2a1" width="400">    

+ Condicions addicionals: Qualsevol condició addicional de la consulta s'escriurà en la clàusula WHERE. 

+ Qualificació de noms de camps ambiguus: Haurem d'utilitzar prefixos de taula per a qualificar noms de columnes que estiguin en ambdues taules, en cas contrari el SGBD no sap a quin camp ens referim i ens donarà un error. Els prefixos de taula també ens ajuden a millorar el rendiment. Podem distingir columnes d'idèntic nom però que pertanyen a diferents taules utilitzant àlies de columna. 

També podem utilitzar **àlies de taula** per a simplificar la sintaxi de la sentència. 

> Exemple: Utilitzant prefixos de taula
> ```sql     
> SELECT employees.employee_id, employees.first_name, employees.salary,departments.department_id, departments.department_name
> FROM employees 
> INNER JOIN departments ON employees.department_id = departments.department_id;
> ```  

> Exemple: Utilitzant àlies de taula    
> ```sql     
> SELECT emp.employee_id, emp.first_name, emp.salary,dep.department_id, dep.department_name
> FROM employees emp
> INNER JOIN departments dep ON emp.department_id = dep.department_id;
> ```  

### UNIÓ DE DIVERSES TAULES     

<img src="https://github.com/user-attachments/assets/24b7079d-fd9a-4102-b9d8-1cead4aeba66" width="500">     

> Exemple:         
> ```sql     
> SELECT employee_id, city, department_name
> FROM employees e JOIN departments d
> ON (e.department_id = d.department_id)
> JOIN locations l
> ON d.location_id = l.location_id;
> ```  
> <img src="https://github.com/user-attachments/assets/87ee2eb5-6df7-47f3-b532-23cbcfc5acec" width="350">    

### UNIONS DE NO IGUALTAT    

<img src="https://github.com/user-attachments/assets/a916886b-e3a7-4175-b771-1b7c62612c74" width="500">    

> Exemple:   
> ```sql     
> SELECT e.first_name, e.salary, j.job_title
> FROM employees e
> JOIN jobs j ON e.salary BETWEEN j.min_salary AND j.max_salary
> WHERE j.job_id = 1;
> ```   
> <img src="https://github.com/user-attachments/assets/05002bed-9125-464e-9b60-53c8b0a2290c" width="400">    

### UNIONS EXTERNES     

Les claus foranes referencien una clau primària o són nul·les, en aquest cas els registres que no tenen un valor assignat a la seva clau primària no es recuperaran mai mitjançant una unió d'igualtat. En aquests casos utilitzarem unions externes anomenades també **OUTER JOIN**.  

<img src="https://github.com/user-attachments/assets/b56682f9-0987-4b0f-af13-62ddaca2e1b7" width="450">    

+ La unió que retorna només files coincidents és una unió interna.     
+ La unió que retorna files coincidents, així com les files no coincidents de la tabla esquerra o dreta, es una unió externa esquerra o dreta.     
+ La unió que retorna files d'una unió interna i d'una unió esquerra i dreta és una unió externa complerta.    

#### LEFT JOIN

Retorna els valors coincidents d'ambdues taules, així com els no coincidents de la taula que està a l'esquerra de la clàusula join.   

Utilitzant la teoria de conjunts sobre els conjunts A (valors clau forana taula A) i B (valors clau primària taula B), podriem representar el LEFT JOIN amb aquells valors que pertanyen a A (coincidents i no coincidents):    

<img src="https://github.com/user-attachments/assets/df258e4d-5a2e-4738-8918-1e9de9c82742" width="300">    

> Exemple: Volem les dades de TOTS els empleats amb el nom del seu departament.
> ```sql     
> SELECT e.last_name, e.department_id, d.department_name
> FROM employees e
> LEFT JOIN departments d
> ON (e.department_id = d.department_id);
> ```   
> <img src="https://github.com/user-attachments/assets/89a05fcc-3d4c-4d05-b613-8bffd8f92475" width="300">    

Els valors dels camps de la taula dreta quan no hi ha correspondència seran NUL.  

#### RIGHT JOIN

Retorna els valors coincidents d'ambdues taules, així com els no coincidents de la taula que està a la dreta de la clàusula join.   

Utilitzant la teoria de conjunts sobre els conjunts A (valors clau forana taula A) i B (valors clau primària taula B), podriem representar el RIGHT JOIN amb aquells valors que pertanyen a B (coincidents i no coincidents):    

<img src="https://github.com/user-attachments/assets/020aa64a-ed8f-4de4-9a3a-6d40b1b94c3e" width="300">     
   

> Exemple: Volem les dades de TOTS els departaments amb algunes dades dels empleats que hi treballen.
> ```sql     
> SELECT e.last_name, e.department_id, d.department_name
> FROM employees e
> RIGHT JOIN departments d
> ON (e.department_id = d.department_id);
> ```   
> <img src="https://github.com/user-attachments/assets/27b0856b-185c-4cd9-8123-0e4756b15e9c" width="300">     

#### FULL JOIN

Retorna els valors coincidents d'ambdues taules, així com els no coincidents de les taules que estan a dreta i esquerra de la clàusula join.     

Utilitzant la teoria de conjunts sobre els conjunts A (valors clau forana taula A) i B (valors clau primària taula B), podriem representar el FULL JOIN mitjançant la operació UNIÓ:    

<img src="https://github.com/user-attachments/assets/67bcc556-bb30-436c-8dd3-2c0c134189ab" width="300">     

> Exemple: Volem les dades de TOTS els departaments amb algunes dades dels empleats que hi treballen.
> ```sql     
> SELECT e.last_name, e.department_id, d.department_name
> FROM employees e
> FULL JOIN departments d
> ON (e.department_id = d.department_id);
> ```   
> <img src="https://github.com/user-attachments/assets/bd6b76b8-5de1-47a5-bd8e-798973616197" width="350">    

Amb les clàusules LEFT o RIGHT JOIN podem descartar també els elements coincidents (de la intersecció), per tant, que només ens retorni els elements no coincidents de la taula esquerra o dreta del join. Per fer això afegirem una condició de Nul mitjançant una clàusula Where.

Utilitzant la representació de la teoria de conjunts estariem davant d'una operació de diferència: A - B i B - A: 

<img src="https://github.com/user-attachments/assets/9880ab4b-a31e-4ab8-8df9-85c5679baf18" width="300">    

<img src="https://github.com/user-attachments/assets/a36fe4bf-e8b0-46fb-a8e7-6b5898bdb48e" width="300">     

> Exemple 1: Volem obtenir les dades de tots els empleats que no estan assignats a cap departament.     
> ```sql         
> SELECT e.last_name, e.department_id, d.department_name
> FROM employees e
> LEFT JOIN departments d
> ON (e.department_id = d.department_id)
> WHERE d.department_id IS NULL;
> ```   
> <img src="https://github.com/user-attachments/assets/dd9df6b0-de87-4cb2-a1d6-257a77d33043" width="300">     
>      
> Exemple 2: Volem obtenir les dades de tots els departaments que no tenen assignats cap treballador.     
> ```sql         
> SELECT e.last_name, e.department_id, d.department_name
> FROM employees e
> RIGHT JOIN departments d
> ON (e.department_id = d.department_id)
> WHERE e.employee_id IS NULL;
> ```   
> <img src="https://github.com/user-attachments/assets/0b33b842-f798-435d-a707-5b1de3fea1e3" width="300">     

Amb la clàusula FULL JOIN podem descartar també els elements coincidents (de la intersecció), per tant, que només ens retorni els elements no coincidents de la taula esquerra i dreta del join. Per fer això afegirem una condició de Nul mitjançant una clàusula Where.

Utilitzant la representació de la teoria de conjunts estariem davant d'una operació de diferència simètrica entre A i B:    

<img src="https://github.com/user-attachments/assets/50578a96-03dc-4e0a-84e1-a9a4d0386edc" width="300">     

> Exemple 2: Volem obtenir les dades de tots els departaments que no tenen assignats cap treballador i dels treballadors que no tenen assignat cap departament.    
> ```sql         
> SELECT e.last_name, e.department_id, d.department_name
> FROM employees e
> FULL JOIN departments d
> ON (e.department_id = d.department_id)
> WHERE e.employee_id IS NULL OR d.department_id IS NULL;
> ```   
> <img src="https://github.com/user-attachments/assets/dceaba1c-e4ec-4804-ad37-35815de41b45" width="300">     

## FUNCIONS D'AGREGAT DE DADES     

Quan vàrem tractar les funcions vàrem veure que teniem funcions de fila única i funcions de files múltiples, aquestes són les funcions d'agregat de dades, és a dir, reben les dades de diverses files (agrupen la informació) i retornen un valor sobre una sola fila.    

<img src="https://github.com/user-attachments/assets/7ee68558-9375-4be3-bf15-0f271955a304" width="450">     

### FUNCIONS AVG I SUM     

Podem utilitzar les funcions **AVG** i **SUM** per obtenir la mitjana o la suma de dades numèriques.    

> Exemple: Obtenim la mitjana i la suma total dels salaris dels treballadors del departament 8   
> ```sql     
> SELECT AVG(salary), SUM(salary)
> FROM	employees
> WHERE	department_id = 8;
> ```     
> <img src="https://github.com/user-attachments/assets/2de1d584-8492-4687-8696-9a0feada362c" width="300">     

### FUNCIONS MIN I MAX     

Posem utilitzar les funcions **MIN** i **MAX** per obtenir els valors mínim i màxim amb qualsevol tipus de dades (text, numèriques o dates).    
> Exemple: Obtenim la data de contractació dels treballadors més antic i més nou del departament 8  
> ```sql     
> SELECT MIN(hire_date), MAX(hire_date)
> FROM	employees
> WHERE	department_id = 8;
> ```     
> <img src="https://github.com/user-attachments/assets/adc147b4-144f-4427-8800-588f554aca61" width="250">     

### FUNCIÓ COUNT     

La funció **COUNT** ens serveix per contar registres.    
La funció COUNT(*) ens serveix per contar el nombre de registres que té una taula.    

> Exemple: Obtenim el nombre de treballadors assignats al departament 8  
> ```sql     
> SELECT COUNT(*)
> FROM	employees
> WHERE	department_id = 8;
> ```    
> <img src="https://github.com/user-attachments/assets/84bf8c61-e901-477a-a5bf-3c8c9373c345" width="100">    

La funció COUNT(expressió) retorna el nombre de files 'no nul·les' de expressió.

> Exemple: Obtenim el nombre de treballadors que tenen assignada comissió 
> ```sql     
> SELECT COUNT(comission)
> FROM	employees;
> ```    
> <img src="https://github.com/user-attachments/assets/6bc08556-7d6d-4288-8579-c291293f2804" width="100">     

La funció COUNT(DISTINCT expressió) retorna el nombre de valors **diferents** no nuls de expressió.     

> Exemple: Obtenim el nombre de comissions diferents de la taula empleats 
> ```sql     
> SELECT COUNT(DISTINCT comission)
> FROM	employees;
> ```    
> <img src="https://github.com/user-attachments/assets/f426dc97-a904-4422-a898-19d6eb4c399d" width="100">    

Les funcions de grup ignoren els valors nuls de les columnes.    

> Exemple: Obtenim la mitjana de les comissions
> ```sql     
> SELECT AVG(comission)
> FROM	employees;
> ```    
> <img src="https://github.com/user-attachments/assets/1823c66f-71c4-4723-9192-1d0dc2090008" width="200">    

Mitjançant la funció COALESCE podem forçar un valor perquè les funcions de grup puguin incloure els valors nul.   

> Exemple: Obtenim la mitjana de les comissions, en cas que la comissió sigui nul la substituïm per 0.
> ```sql     
> SELECT AVG(COALESCE(comission,0))
> FROM	employees;
> ```   
> <img src="https://github.com/user-attachments/assets/48937bc9-4603-4f92-9a91-92768daaaa56" width="200">    

### AGRUPACIÓ DE DADES      

Moltes vegades no ens interessa aplicar una funció de grup sobre totes les files retornades per la consulta, sinó que ens interessa agrupar els resultats segons algun camp o expressió, creant subgrups de dades.     

<img src="https://github.com/user-attachments/assets/dc5bcf0d-4940-45d4-b813-1b60d0b58bd2" width="500">     

Per agrupar dades utilitzarem la clàusula **GROUP BY**:     

<img src="https://github.com/user-attachments/assets/f33944c7-6e55-4627-a474-242291b355c1" width="500">     

> [!important]
> Totes les columnes esmentades a la SELECT que no són funcions de grup, han d' estar a la clàusula GROUP BY.    

> Exemple: Obtenim la mitjana de salaris de cada departament.
> ```sql     
> SELECT department_id, ROUND(AVG(salary),2) Mitjana
> FROM   employees
> GROUP BY department_id
> ORDER BY department_id;
> ```   
> <img src="https://github.com/user-attachments/assets/d9d325bd-0129-4169-890a-b827e90a8a23" width="250">    

La columna referència per GROUP BY no és obligatori que estigui a la clàusula SELECT. 

> Exemple: Consulta d'agrupació utilitzant més d'una columna
> ```sql
> SELECT department_id, job_id, ROUND(AVG(salary),2) Mitjana
> FROM   employees
> GROUP BY department_id, job_id
> ORDER BY department_id;
> ```   
> <img src="https://github.com/user-attachments/assets/123c7cc0-36e5-479c-8fda-49cb08ff3a22" width="300">     

Qualsevol columna o expressió en la SELECT que no sigui una funció agregada, ha de ser especificada en la clàusula GROUP BY.    

<img src="https://github.com/user-attachments/assets/7852aaeb-2a09-4173-8355-3bee0ef59dc4" width="500">     

No podem fer servir una clàusula WHERE per restringir grups. En aquest cas hem d'utilitzar la clàusula HAVING per restringir grups.    

<img src="https://github.com/user-attachments/assets/c1e3b09b-cb48-4d32-bd0c-c49064731b1e" width="500">     

Utilitzem la clàusula **HAVING** per restringir grups:
+ Els registres són agrupats.
+ S'aplica la funció de grup.
+ Els grups que es corresponen amb la clàusula HAVING es visualitzen

<img src="https://github.com/user-attachments/assets/5902d0ba-4c04-41f2-9f52-f897f5a0c856" width="500">    

> Exemple: Consulta que retorna el valor del salari màxim de cada departament, però només aquells departaments que el seu salari màxim sigui superior a 10000    
> ```sql    
> SELECT department_id, MAX(salary)
> FROM   employees
> GROUP BY department_id
> HAVING MAX(salary) > 10000;    
> ```     
> <img src="https://github.com/user-attachments/assets/0e562f51-511a-42ae-9841-bfe2f5200d18" width="300">     

## SUBCONSULTES

Utilitzarem subconsultes quan volem aplicar un filtre sobre dades que no coneixem d'entrada, però que podem obtenir mitjançant una consulta.     

+ Davant del següent problema:    

  Qui té un salari superior al de l'empleat amb cognom 'Jones'?    

  <img src="https://github.com/user-attachments/assets/47af273f-2a05-4240-be2c-df8c2717a532" width="500">   

+ La subconsulta s'executa una vegada i abans de la consulta principal.     
+ El resultat de la subconsulta és usat per la consulta principal externa.    

<img src="https://github.com/user-attachments/assets/1361c9a0-d56c-40f5-b4f3-582af565457a" width="500">   

<img src="https://github.com/user-attachments/assets/0d0b574f-fca5-4178-b3df-893d33a90421" width="500">    

### INSTRUCCIONS PER LES SUBCONSULTES

+ Escriu les subconsultes entre parèntesis.    
+ Una subconsulta ha d'aparèixer a la dreta de l'operador.    
+ No afegeixis ORDER BY a una subconsulta.    
+ Utilitza operadors a nivell de fila per subconsultes que retornin només una fila.    
+ Utilitza operadors que actuen sobre diversos registres per subconsultes que retornin més d'una fila.    

### TIPUS DE SUBCONSULTES    

+ Subconsultes d'una sola fila:    

  <img src="https://github.com/user-attachments/assets/8b1d9159-b7c7-4685-b378-9dc10eb608b1" width="400">    

+ Subconsultes de diverses files:    

  <img src="https://github.com/user-attachments/assets/abfb4f7a-82c7-4c42-92e3-57b083aebd07" width="400">   

### SUBCONSULTES D'UNA SOLA FILA    

+ Retornen una sola fila.
+ Utilitzem comparadors d'una sola fila. 

  <img src="https://github.com/user-attachments/assets/96442dc3-fe95-4b9f-811e-8a811360fa41" width="350">   

> Exemple: Volem algunes dades dels empleats que treballen en la mateixa feina que l'empleat amb id = 102 i que cobren un 
>          salari superior al de l'empleat amb id = 110.    
> ```sql    
> SELECT first_name, last_name, job_id 
> FROM employees
> WHERE job_id = ( SELECT job_id 
>                  FROM employees
>                  WHERE employee_id = 102 )
> AND salary > ( SELECT salary
>                FROM employees
>                WHERE employee_id = 110 )
> ```     

+ Una subconsulta pot ser de qualsevol tipus, per tant, podem utilitzar funcions d'agregat de dades.       

> Exemple: Volem obtenir les dades de tots els empleats que cobren el salari més baix.    
> ```sql     
> SELECT first_name, last_name, job_id, salary
> FROM employees
> WHERE salary = ( SELECT min(salary)
>                  FROM employees )
> ```    

+ Quan la consulta principal conté funcións d'agregat de dades, de la mateixa manera que utilitzem la clàusula WHERE podem utilitzar la clàusula HAVING amb una subconsulta.    

> Exemple: Volem obtenir el salari del treballador que cobra menys de cada departament, però només d'aquells departaments on el treballador que 
>          cobra menys cobri més que el salari menor del departament 20.   
> ```sql     
> SELECT department_id, MIN(salary)
> FROM employees
> GROUP BY department_id
> HAVING MIN(salary) > ( SELECT MIN(salary)
>                        FROM employees
>                        WHERE department_id = 20 )
> ```    

> [!Important]    
> La següent subconsulta no funcionaria: (Proveu-la)
> ```sql    
> SELECT employee_id, first_name
> FROM employees
> WHERE salary = (SELECT MIN(salary)
>                 FROM employees
>                 GROUP BY department_id) 
> ```    
> Hem d'anar molt amb compte amb el fet que les subconsultes retornin una sola fila quan utilitzem els operadors =, >, <, >=, <= i <> o !=     

### SUBCONSULTES DE DIVERSES FILES     

+ Retornen diverses files.
+ Utilitzem comparadors de diverses files.    

<img src="https://github.com/user-attachments/assets/40b475d4-f984-4d31-8844-9ac5e9d4d2c0" width="350">    

+ Utilitzant l'operador ANY, la condició s'ha de donar per a qualsevol valor retornat per la subconsulta.    
<img src="https://github.com/user-attachments/assets/55b6ae37-2ecd-416d-a57c-add5fdd37e7b" width="500">    

+ Utilitzant l'operador ALL, la condició s'ha de donar per a tots els valors retornats per la subconsulta.    
<img src="https://github.com/user-attachments/assets/010974bf-64e6-4123-a07a-d73e8231f584" width="500">    

+ Utilitzant l'operador IN, la condició s'ha de donar si la dada a comparar pertany a la llista de valors retornats per la subconsulta.
> Exemple: Volem obtenir el nom i cognom de tots els empleats que no son caps (manager).   
> ```sql     
> SELECT emp.first_name, emp.last_name 
> FROM employees emp
> WHERE emp.mployee_id NOT IN (SELECT mgr.manager_id
>                           FROM employees mgr)
> ```    

+ Si ens fixem bé: NOT IN és equivalent a <> ALL, i IN és equivalent a = ANY     

### SUBCONSULTES MULTI-COLUMNA

En tots els exemples que hem vist fins ara sempre comparem el valor d'una dada amb el valor o valors retornats per la subconsulta. En certes ocasions ens pot interessar comparar el conjunt de valors que formen les dades de diverses columnes amb els retornats per la subconsulta.    

> Exemple: Visualitzar el nom, número de departament, salari i comissió de qualsevol empleat el salari i la comissió del qual es corresponguin (ambdós) 
           amb la comissió i salari de qualsevol empleat del departament 30.
> ```sql    
> SELECT first_name, department_id, salary, COALESCE(commision)
> FROM employees
> WHERE (salary, COALESCE(commision))  IN (SELECT salary, COALESCE(commision)
>                                          FROM employees
>                                          WHERE department_id = 30);
> ```     

### SUBCONSULTES EN LA CLÀUSULA FROM    

Fins ara hem vist l'us més habitual de les subconsultes, que és en la clàusula WHERE per a resoldre els problemes que platejavem en l'inici d'aquest apartat. Una altre us, potser no tant habitual, és el d'executar una subconsulta en la clàusula FROM de manera que actui com una vista. En aquest cas s'executa la subconsulta i el resultat de la mateixa és una taula temporal o vista que podem utilitzar per combinar amb d'altres taules de la base de dades. Forçosament haurem d'utilitzar un àlies de taula per a la subconsulta.

> Exemple: Volem obtenir el nom, salari, departament i salari mitjà del departament on treballa cada treballador, però només dels empleats el salari dels quals sigui superior a la mitjana del departament. D'entrada no tenim cap taula on registrem la mitjana del salari de cada departament, per això utilitzarem una subconsulta, que ens proporcionarà aquesta informació.    
> ```sql    
> SELECT a.first_name, a.salary, a.department_id, b.mitjana
> FROM employees a JOIN (SELECT department_id, AVG(salary) mitjana
>                        FROM employees
>                        GROUP BY department_id) b
> ON a.department_id = b.department_id
> WHERE a.salary > b.mitjana;
> ```     
