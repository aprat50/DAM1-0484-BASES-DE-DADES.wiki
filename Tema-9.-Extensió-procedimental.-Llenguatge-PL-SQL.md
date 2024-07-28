## EXTENSIÓ PROCEDIMENTAL. EL LLENGUATGE PL/PGSQL    

### SQL HOSTATJAT     

+ Treballar en la base de dades de forma interactiva no és la millor manera.     
+ El millor és programar les sentències SQL mitjançant un llenguatge de programació.     
+ Les sentències SQL que treballen de forma hostatjada utilitzen aquestes sentències en un programa escrit en un llenguatge de programació.     

### LLENGUATGE PL/PGSQL    

+ El llenguatge PL/pgSQL (Procedural Language Extension) és un llenguatge procedimental dissenyat per treballar amb bases de dades, propi del SGBD PostgreSql.
+ Té totes les característiques pròpies dels llenguatges de tercera generació: variables, estructura modular (procediments i funcions), estructures de control (alternatives, iteratives, etc.), control d’excepcions, etc.    
+ Els programes creats amb PL/pgSQL es poden emmagatzemar a la base de dades com qualsevol altre objecte.     

+ PL/pgSQL suporta les sentències DDL (llenguatge de definició de dades) i DML (llenguatge de manipulació de dades), aportant al llenguatge SQL
elements propis dels llenguatges procedimentals de tercera generació (estructures de control, ...)     
+ Avantatges del llenguatge PL/pgSQL: 
  + Facilitar la distribució del treball.     
  + La instal·lació i manteniment del programa.
  + Reducció del cost de treball.     

### BLOCS PL/PGSQL     

Quan es treballa amb PL/pgSQL, es fa amb blocs PL/pgSQL, que són un conjunt de declaracions, instruccions i mecanismes per gestionar errors i
excepcions.     

Tipus de blocs:
  + Anònim
  + Procediment
  + Funció

### BLOCS PL/PGSQL ANÒNIMS     

Un bloc anònim no s'emmagatzema al servidor. És com un script, podem desar-lo en un arxiu i recuperar-lo i executar-lo quan ens convingui.    

Estructura bàsica d'un bloc anònim:    

<img src="https://github.com/user-attachments/assets/e71990e8-40fd-4225-bbe1-2cf0599911bf" width="500">     

+ **DECLARE**: Indica la zona de declaracions, és a dir, on es declaren els objectes locals necessaris (variables, constants, etc). És opcional.        
+ **BEGIN/END**: Zona on hi ha el conjunt d’instruccions que s’han d’executar.    
+ **<\<label>\>**: Opcionalment podem assignar una etiqueta al bloc.    

> Exemple: 
> ```    
> do $$
> <<primer_bloc>>         
> Begin
> raise notice ‘Hola mon’;
> raise notice ‘Aquest és el meu primer bloc’;
> End primer_bloc $$     
> ```     

+ **do**: Aquesta instrucció no forma part del bloc anònim, sinó que s’utilitza per executar-lo.
+ **$$**: Els blocs anònims s’escriuen entre cometes simples igual que qualsevol literal en SQL, el problema és que dins hi pot haver molts caràcters com ' o que requereixen l’ús de caràcters d’escapament. PostgreSQL mitjançant l’opció $$ permet escriure qualsevol literal sense utilitzar caràcters d’escapament.    

Execució d'un bloc anònim en el pgAdmin4:    

<img src="https://github.com/user-attachments/assets/3dee36d3-3309-4b5c-b91a-3fe1bd0fee64" width="500">     

1. Escrivim el codi en l'editor. No oblidar-se de començar per do $$ i acabar amb $$.    
2. Cliquem el botó Play per executar el codi.    
3. Si tot ha anat bé podem veure el resultat en la pestanya 'Messages'.     






