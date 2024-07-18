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

  

