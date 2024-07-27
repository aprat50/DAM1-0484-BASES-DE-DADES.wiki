## LLENGUATGE SQL - LLENGUATGE DE MANIPULACIÓ DE DADES (DML - DATA MANIPULATION LANGUAGE)

**DML (Data Manipulation Language)** és el llenguatge SQL que conté totes les sentències per a la manipulació de les dades d'una taula.    

Una sentència DML s'executa quan:    
+ Afegeix nous registres a una taula.    
+ Modifica registres existents.    
+ Elimina registres existents.    

Una **transacció** consisteix en una col·lecció de sentències DML que formen una unitat lògica de treball.    

### AFEGIR NOVES FILES EN UNA TAULA     

<img src="https://github.com/user-attachments/assets/7e550eac-4b8f-4687-ad96-17fd289c9f15" width="500">     

+ Afegim noves files a una taula, mitjançant la sentència **INSERT**    

<img src="https://github.com/user-attachments/assets/9c1f5850-fb93-41f2-ab0a-bfdff97bbe85" width="500">  

Aspectes a tenir en compte en la inserció d'una nova fila:       

+ Inserir una nova fila contenint els valors per a cada columna. Opcionalment, es poden llistar les columnes a la clàusula INSERT    

+ Col·locar els valors en l'ordre que les columnes tenen a la taula per defecte (segons com es va crear amb CREATE TABLE).     

+ Escriure els valors de dades de tipus caràcter i data entre cometes simples.     

> Exemple: Inserir un nou departament.    
> ```sql    
> INSERT INTO departments (department_id, department_name, location_id)
> VALUES (50, 'Development', 8);
> ```     

#### INSERCIÓ DE VALORS NULL     

Tenim dues formes d'inserir files amb columnes amb valor Null:    

+ Mètode implícit: Ometre la columna a la llista.    

> Exemple: Inserim un nou departament deixant amb valor Null la columna location_id 
> ```sql    
> INSERT INTO departments (department_id, department_name)
> VALUES (60, 'Operations'); 
> ```     

+ Mètode explícit: Especifiquem el valor clau NULL per a la columna.    

> Exemple: Inserim un nou departament deixant amb valor Null la columna location_id 
> ```sql    
> INSERT INTO departments (department_id, department_name, location_id)
> VALUES (60, 'Operations', NULL); 
> ```     

Podem utilitzar qualsevol funció de fila única en la sentència INSERT.

> Exemple: Inserim un nou empleat amb la data del sistema com a data de contractació.  
> ```sql    
> INSERT INTO employees (employee_id, first_name, last_name, hire_date, department_id, job_id)
> VALUES (150, 'James', 'Green', CURRENT_DATE, 1, 8);
> ```    

#### INSERCIÓ DE FILES AMB COLUMNES SERIAL (AUTONUMÈRIQUES)     

En funció del SGBD tindrem diverses maneres d'inserir files amb columnes autoincrementals, habitualment ometrem la columna i el SGBD s'encarregarà d'assignar-li el valor numèric corresponent. 
En el cas de Postgresql, però, les columnes tipus SERIAL admeten valors introduïts per l'usuari, indicant el valor de forma explícita (si són claus primàries haurem de vigilar amb no violar cap regla d'integritat).
Si volem que sigui el SGBD Postgresql qui assigni de forma automàtica el valor de la columna SERIAL haurem d'utilitzar la clàusula **DEFAULT**.    

> Exemple: Donem d'alta un nou departament, deixant que sigui el SGBD qui assigni el valor del camp department_id
> ```sql    
> INSERT INTO departments (department_id, department_name, location_id)
> VALUES (DEFAULT, 'IT', 10);
> ```     

#### INSERCIÓ DE FILES MÚLTIPLES     

Postgresql permet inserir diverses files en una mateixa sentència INSERT.    

<img src="https://github.com/user-attachments/assets/79f1ec87-6985-4cc7-936d-2a2af5b4443f" width="500">     

### CREACIÓ DE TAULES AMB DADES A PARTIR D'UNA CONSULTA     

En el [Tema 3](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/wiki/Tema-03.-Model-relacional-i-normalitzaci%C3%B3) vàrem veure com crear noves taules amb la sentència CREATE TABLE. Aquestes taules es creen des de 'zero' i sense dades, és a dir, només creem l'estructura de la taula, a partir d'aquí inserirem dades amb la sentència INSERT.   

Tenim l'opció però, de crear taules a partir d'una consulta, i per tant amb les dades resultants d'aquesta.   

#### CREACIÓ DE TAULES AMB SELECT .. INTO    

Crea una nova taula i insereix les files retornades per la sentència SELECT.    

<img src="https://github.com/user-attachments/assets/18c424f1-b5cc-4801-982c-77cce3540b0f" width="500">     

La taula resultant tindrà el nombre de columnes, tipus de dada i nom que les columnes especificades a la consulta.    

> Exemple: Creació de la taula emp_40 amb les dades dels empleats del departament 40. L'ordenació afectarà a la l'ordre en que s'inseriran les files.
> ```sql    
> SELECT employee_id, first_name, last_name, hire_date, salary, department_id, job_id, manager_id
> INTO emp_40
> FROM employees
> WHERE department_id = 40
> ORDER BY departemnt_id;  
> ```    

#### CREACIÓ DE TAULES A PARTIR D'UNA SUBCONSULTA     

Consisteix a crear una taula i inserir files combinant CREATE TABLE amb la clàusula **AS** subquery.    

<img src="https://github.com/user-attachments/assets/2032b63e-14ed-4969-bbac-a6f444516ea6" width="500">    

Han de coincidir el nombre de columnes especificades amb les de la subconsulta. Haurem de definir columnes amb noms de columna i valors per defecte.     

> Exemple1: Creació de la taula emp_40 amb les dades dels empleats del departament 40. L'ordenació afectarà a la l'ordre en que s'inseriran les files.
> ```sql    
> CREATE TABLE emp_40 AS 
> SELECT employee_id, first_name, last_name, hire_date, salary, department_id, job_id, manager_id
> FROM employees
> WHERE department_id = 40
> ORDER BY departemnt_id;  
> ```    
>      
> Exemple2: Creació de la taula dept30 amb els camps id i name que corresponen amb identificador i nom dels empleats del departament 30.   
> ```sql    
> CREATE TABLE dept30 (id, name) AS
> SELECT employee_id, first_name
> FROM employees 
> WHERE department_id = 30;
> ```    

### COPIA DE FILES DES D'UNA ALTRA TAULA    

Mitjançant la sentència **INSERT INTO** podem inserir les files retornades per una consulta a una taula existent.    

+ Escriure la comanda INSERT amb una subconsulta (subquery)     
+ No hem d'utilitzar la clàusula VALUES    
+ Observar que coincideixi el nombre de columnes en la clàusula INSERT amb les de la subconsulta.    

> Exemple: Imaginem que hem creat una taula anomenada 'managers' amb l'identificador d'empleat, nom, salari i data de contractació. Inserim tots els empleats que tinguin com a feina 'MANAGER'. 
> ```sql      
> INSERT INTO maanagers (id, name, salary, hire_date)
> SELECT employee_id, first_name, salary, hire_date
> FROM employees
> WHERE job_id = 1;
> ```     

### CANVI DE LES DADES D'UNA TAULA    

<img src="https://github.com/user-attachments/assets/f935d7ff-22ab-4db2-8610-9f0cf307dced" width="500">    

+ Modifiquem registres existents amb la sentència **UPDATE**     
+ La modificació pot afectar més d'una fila alhora.     

<img src="https://github.com/user-attachments/assets/fdb15e44-87fe-48be-bb37-da7a77e8ab41" width="500">     

+ Les files a modificar s'indiquen mitjançant la clàusula WHERE.     
> Exemple: Canviem el codi de departament de l'empleat amb id = 104.  
> ```sql       
> UPDATE employees
> SET department_id = 20  
> WHERE employee_id = 104;
> ```     

>[!Important]    
> **Si s'omet la clàusula WHERE es modifiquen totes les files de la taula.**     
> La següent consulta assigna a tots els empleats el departament 20.      
> UPDATE employees    
> SET department_id = 20;      

Podem utilitzar subconsultes en la sentència UPDATE per modificar registres d'una taula, basats en valors d'una altra taula.     

> Exemple: Update utilitzant subconsultes. Actualitzem el departament de tots els empleats que tenen la mateixa feina que l'empleat 102 amb el departament de l'empleat 101.    
> ```sql    
> UPDATE employees
> SET department_id = (SELECT department_id 
>                      FROM employees
>                      WHERE employee_id = 101)
> WHERE job_id = (SELECT job_id
>                 FROM employees
>                 WHERE employee_id = 102);
> ```    

Es poden utilitzar també la condició de 'JOIN' per actualitzar les dades d'una taula a partir de les dades d'una altra.     

> Exemple: Actualitzem el salari dels treballadors del departament 10 amb el salari mínim de la feina que tenen assignada incrementat en un 10%
> ```sql     
> UPDATE employees e
> SET e.salary = j.min_salary * 1.10
> FROM jobs j 
> WHERE e.job_id = j.job_id 
> AND e.department_id = 10;   
> ```     

### ELIMINACIÓ DE FILES EN UNA TAULA     

<img src="https://github.com/user-attachments/assets/915b558b-524f-4dc1-8ff8-eb4718d48633" width="500">     

+ Eliminem les files d'una taula mitjançant la sentència **DELETE**    

<img src="https://github.com/user-attachments/assets/da8cd5bd-5029-4b49-9aff-adccf0815c1f" width="500">     

+ Les files a eliminar s'indiquen mitjançant la clàusula WHERE.  
> Exemple: Eliminem el departament 80
> ```sql    
> DELETE FROM departments
> WHERE department_id = 80;   
> ```     

>[!Important]    
> **Si s'omet la clàusula WHERE s'eliminen totes les files de la taula.**     
> La següent consulta elimina tots els departaments.      
> DELETE FROM departments;    

Podem utilitzar subconsultes en la sentència DELETE per eliminar registres d'una taula, basats en valors d'una altra taula.     

> Exemple: Delete utilitzant subconsultes. Eliminem els treballadors del departament anomenat 'Operations'.    
> ```sql    
> DELETE employees
> WHERE department_id = (SELECT department_id
>                        FROM departments
>                        WHERE department_name = 'Operations');
> ```    

Es poden utilitzar també la condició de 'JOIN' per eliminar dades d'una taula a partir de les dades d'una altra.     

> Exemple: Eliminen les files d'una taula 'contacts' a partir de les files existents a la taula 'blacklist'.    
> ```sql     
> DELETE FROM contacts
> USING blacklist
> WHERE contacts.phone = blacklist.phone;
> ```       

### ELIMINACIÓ DE LES DADES D'UNA TAULA AMB TRUNCATE TABLE     

Mitjançant la sentència **TRUNCATE TABLE** considerada una sentència DDL, podem eliminar totes les files d'una taula, mantenint només l'estructura de la mateixa. Seria l'equivalent a fer un DELETE FROM sense especificar clàusula WHERE.    

> Exemple: Eliminem totes les files de la taula 'managers'   
> ```sql    
> TRUNCATE TABLE managers; 
> ```     

### TRANSACCIONS    

Les transaccions són **l'element fonamental** de les bases de dades relacionals que ens permeten complir amb les propietats [ACID](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/wiki/Tema-01.-Introducci%C3%B3-a-les-bases-de-dades-i-sistemes-gestors-de-bases-de-dades-(SGBD)#propietats-acid) explicades en el [Tema 1](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/wiki/Tema-01.-Introducci%C3%B3-a-les-bases-de-dades-i-sistemes-gestors-de-bases-de-dades-(SGBD)).  
 

 



















   










