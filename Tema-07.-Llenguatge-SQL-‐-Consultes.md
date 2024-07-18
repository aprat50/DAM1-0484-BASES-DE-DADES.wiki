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


























