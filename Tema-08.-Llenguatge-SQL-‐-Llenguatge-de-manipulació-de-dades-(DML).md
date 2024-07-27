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







