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

En el Tema 3 vàrem veure com crear noves taules amb la sentència CREATE TABLE. Aquestes taules es creen des de 'zero' i sense dades, és a dir, només creem l'estructura de la taula, a partir d'aquí inserirem dades amb la sentència INSERT.   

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







   










