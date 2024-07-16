## LLENGUATGE DE CONSULTA SQL

Una consulta serveix per extreure informació d'una base de dades. També permet manipular dades com: afegir, eliminar i canviar. Pel que podem definir que una consulta és aquella sol·licitud que es dona a una base de dades per extreure o manipular dades.
No obstant això, no només s'ha d'escriure una "sol·licitud" aleatòria, hem d'escriure una consulta basant-nos en un conjunt de codis predefinits, de manera que la base de dades pugui entendre la instrucció. Per dur-ho a terme utilitzarem un llenguatge de consulta, el llenguatge SQL (Structured Query Language). [Llenguatge SQL](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/wiki/Tema-04.-Bases-de-dades-relacionals-(Postgresql)-i-llenguatge-SQL#llenguatge-sql)    

## CONSULTES SENZILLES   

La sol·licitud d'informació a una base de dades es realitza a través d'una sentència anomenada **SELECT**, que permet seleccionar les columnes que es mostraran i en l'ordre en què es farà. Simplement, és la comanda que la base de dades interpreta com que sol·licitarem informació. 
Aquesta comanda només obté informació, i tot i que la sortida es pot formatar de diferents formes, es poden utilitzar funcions, expressions, etc. **en cap cas es modifica la informació de la base de dades**.    

<img src="https://github.com/user-attachments/assets/cbac033a-cc3c-4bca-8b78-d89489e3c1bc" width="500">    

L'estructura d'una sentència SELECT bàsica és la següent:    

<img src="https://github.com/user-attachments/assets/ac0c33cc-4a18-4707-938b-bd868783a4fb" width="500">    

A les "paraules reservades" del llenguatge que ens permeten estructura les sentències SQL les anomenem **clàusules**.        
 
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













