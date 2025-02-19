## BASES DE DADES DOCUMENTALS      

Una base de dades documental està constituïda per un conjunt de programes que emmagatzemen, recuperen i gestionen dades de documents o dades d'alguna manera estructurats.      

Aquest tipus de bases de dades constitueixen una de les principals subcategories dins de les anomenades bases de dades no relacionals o NoSQL. Els sistemes NoSQL proveeixen un sistema d'emmagatzematge molt més flexible i concurrent, permeten manipular grans quantitats d'informació de manera molt més  ràpida que les bases de dades relacionals.    

En el següent quadre podem veure una comparativa de diferents característiques dels Sistemes Gestors de Bases de Dades entre una base de dades documental i una base de dades relacional:    

<img src="https://github.com/user-attachments/assets/8ae807a0-a6ab-4a5b-ba9f-bc5171caeb27" width="500">    
 
<sub>[Differences Between SQL & NoSQL Databases – MySQL & MongoDB Comparison](https://www.edureka.co/blog/sql-vs-nosql-db/)</sub>    

## MONGODB    

MongoDB (de l'anglès Humongous, "enorme") és un sistema de base de dades multiplataforma, NoSQL, orientat a documents i de codi obert.    

Cada entrada o registre pot tenir un esquema de dades diferent, amb atributs o "columnes" que no tenen per què repetir-se d'un registre a un altre.    

MongoDB destaca per la seva velocitat i el seu ric però senzill sistema de consulta dels continguts de la base de dades. Disposa d’un balanç perfecte entre rendiment i funcionalitat.   

Cada registre o conjunt de dades s'anomena **document**. Cada document conté un conjunt d'**atributs** o camps formats per parells clau, valor.    

Els documents es poden agrupar en **col·leccions**, les quals es podria dir que són l'equivalent a les taules en una base de dades relacional (només que les col·leccions poden emmagatzemar documents amb molt diferents formats, en lloc d'estar sotmesos a un esquema fix).     

Es poden crear índexs per a alguns atributs dels documents, de manera que MongoDB mantindrà una estructura interna eficient per a l'accés a la informació pels continguts d'aquests atributs.      

Els diferents documents s'emmagatzemen en format BSON, o Binary JSON, que és una versió modificada de JSON que permet cerques ràpides de dades.    

<img src="https://github.com/user-attachments/assets/d339c815-9676-496a-b1fc-0194068df4e0" width="300">    
<img src="https://github.com/user-attachments/assets/1602e658-eeca-49ac-b80a-c928b70aa3fb" width="300">   

### INSTAL·LACIÓ DE MONGODB       

MongoDB ens ofereix diferents opcions per treballar amb la seva base de dades:        

+ Instal·lació On-Premise de MongoDB Community o Enterprise Edition, en un servidor Linux, Windows, MacOS o en contenidors Docker.    
  + [Instal·lació MongoDB en Linux](https://www.mongodb.com/docs/manual/administration/install-on-linux/)    
  + [Instal·lació MongoDB en Windows](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-windows/)     

+ Creació d’un cluster en l’anomenada plataforma multi-cloud MongoDB Atlas.     
  + [Registre MongoDB Atlas](https://www.mongodb.com/cloud/atlas/register)      

En una instal·lació On-premise en un servidor Linux es crearà un servei anomenat **mongod** que és qui gestiona l’accés a la base de dades, i que inicialment s’haurà d’habilitar i engegar.    

<img src="https://github.com/user-attachments/assets/4053f77b-9f07-4757-83b9-399a7171d1f5" width="700">   

A més del servei mongod trobarem un fitxer de configuració a /etc anomenat **mongod.conf**. En ell podem trobar informació com la ruta on es desen 
els fitxers de la base de dades, els fitxers de Log, el port i la IP per on escolta el servei mongod o la configuració regional.    

<img src="https://github.com/user-attachments/assets/f1159ac0-fc2c-4bca-ac18-34f724f4612d" width="600">   
  
<sub>[Opcions de configuració](https://www.mongodb.com/docs/manual/reference/configuration-options/)</sub>    

### EINES DE TREBALL AMB MONGODB    

Tant si hem instal·lat MongoDB en el nostre servidor com si hem creat un cluster en el cloud [MongoDB Atlas](https://www.mongodb.com/products/platform/atlas-database), tenim principalment dues eines per connectar i treballar directament amb la base de dades:

+ **mongosh**: Entorn CLI que ens permet gestionar la base de dades mitjançant comandes.    

+ **MongoDBCompass**: Entorn gràfic que permet gestionar la base de dades mitjançant eines gràfiques i/o comandes. [MongoDBCompass](https://www.mongodb.com/products/tools/compass)     

### PRIMERES COMANDES AMB MONGODB    

En aquest tema ens centrarem en les comandes de l'entorn CLI Mongodb Shell.    

Executem mongosh des del servidor i accedim al SGBD MongoDB. El primer que veurem és la cadena de connexió (en verd). Aquesta servirà per connectar amb la base de dades des de la línia d'ordres, o bé, des d’una aplicació externa.      

<img src="https://github.com/user-attachments/assets/cfc4122c-d804-4b0a-bdae-dee41635bde5" width="700">    

Algunes comandes interessants:    

**help**: La comanda help ens ofereix una llista de les comandes més comunes amb la seva descripció.    
> [!Important]
> L'entorn mongosh és 'case sensitive', per tant diferencia entre majúscules i minúscules.   

**show**: Comanda per visualitzar diferents objectes: bases de dades, col·leccions, usuaris, rols.    
> Exemple: Visualitzar quines bases de dades tenim instal·lades.    
>
> <img src="https://github.com/user-attachments/assets/42481a6c-2635-46b1-b45c-5d1ba6d3bedb" width="300">     

**use**: Per connectar a una base de dades i treballar amb ella, o fins i tot crear una nova base de dades.    

> Exemple: Connectar i treballar amb la base de dades 'admin'.    
>
> <img src="https://github.com/user-attachments/assets/08136d36-12ff-4781-ac06-f8841cb5e0a4" width="250">     

### TREBALL AMB BASES DE DADES     

**db**: Mostra el nom de la base de dades en ús. Per defecte test.    
**db.stats()**: Mostra la informació d’estat de la base de dades en ús.    

> Exemple: Mostrar informació de la base de dades 'admin'.     
>
> <img src="https://github.com/user-attachments/assets/bbf0e440-15ab-4cdf-a162-4fd5d6092532" width="400">    

**use <database_name>**: Crea una nova base de dades o connecta amb la base de dades si ja existeix. Amb la comanda *show dbs* o *show databases* no veurem la base de dades perquè només mostra les bases de dades no buides.     

> Exemple: Creem la base de dades 'angel' i mostrem les bases de dades.
> 
> <img src="https://github.com/user-attachments/assets/bc49c41a-2197-410a-a5d5-4d3885705ac2" width="350">    

**db.dropDatabase()**: Elimina la base de dades en ús.     

> Exemple: Eliminem la base de dades anomenada 'angel'.
> 
> <img src="https://github.com/user-attachments/assets/b2d00b44-bfb2-4ea0-9c9f-fa1f5fb056ef" width="350">    

### TREBALL AMB COL·LECCIONS     

**db.createCollection(<collection_name>)**: Crea una nova colecció a la base de dades en ús anomenada <collection_name>.     

> Exemple: Creem una col·lecció anomenada 'test' en la base de dades 'biblioteca'.
> 
> <img src="https://github.com/user-attachments/assets/dccb0e3f-7f7d-4666-a9c3-a42038341f24" width="350">    

**db.<collection_name>.drop()**: Elimina la col·lecció anomenada <collection_name>.      

> Exemple: Eliminem la col·lecció anomenada 'test' de la base de dades 'biblioteca'
>
> <img src="https://github.com/user-attachments/assets/fabba215-c9f6-4084-88cc-7124466c1fa8" width="350">    

### COMANDES CRUD     

**db.<collection_name>.insertOne**: Insereix un document a la col·lecció <collection_name>      

> Exemple: Inserim un autor a la col·lecció 'autors' de la base de dades 'biblioteca'      
> 
> <img src="https://github.com/user-attachments/assets/fb013560-87fb-4b07-8704-cdb54a5d5775" width="700">    

**db.<collection_name>.insertMany**: Insereix diversos documents a la col·lecció <collections_name>      

> Exemple: Inserim diversos autors a la col·lecció 'autors' de la base de dades 'biblioteca'      
> 
> <img src="https://github.com/user-attachments/assets/791ac0a9-3f21-4816-bbd0-49b03818fdde" width="600">   

**db.<collection_name>.find()**: Cerca tots els documents de la col·lecció <collection_name>     

> Exemple: Obtenir tots els documents de la col·lecció 'autors' de la base de dades 'biblioteca'    
> 
> <img src="https://github.com/user-attachments/assets/7e7c1608-1d1f-4e70-a2e4-02a5c3552439" width="400">    

**db.<collection_name>.find(<condition>)**: En la funció find podem utilitzar condicions de cerca.     

> Exemple 1: Cercar l'autor amb identificador 3.   
> 
> <img src="https://github.com/user-attachments/assets/5f7f4e67-166a-434b-a97f-a54828f07e8b" width="400">    
>
> Exemple 2: Cercar els autors amb nom 'victor'.     
> 
> <img src="https://github.com/user-attachments/assets/ea6829a7-df66-4d64-9e41-893e6eeb8a71" width="400">    
> 
> Exemple 3: Cercar els autors amb identificador menor o igual que 3.   
> 
> <img src="https://github.com/user-attachments/assets/4e4f133f-0243-4701-a7cc-aecf470adeab" width="400">     

**db.<collection_name>.find().projection(\<fields\>)**: Amb la funció find també podem utilitzar *projeccions*, és a dir no mostrar el valor de totes les propietats d’un document.      
Sintaxi: ***projection({propietat1: [0|1], propietat2: [0|1], … , propietatN: [0|1]})***     
  + 0: No mostrar la propietat.    
  + 1: Mostrar la propietat.    

> Exemple 1: Quan utilitzem la comanda find per mostrar dades dels documents d'una col·lecció per defecte sempre ens mostra l'id intern que MongoDB assigna a tots els documents, el camp anomenat _id. En aquest exemple volem veure els documents de la col·lecció 'places' de la base de dades 'parking' però no volem que ens mostri l'id intern.    
>
> <img width="400" src="https://github.com/user-attachments/assets/21fb89ee-b503-4059-af45-84da08cf5bac">    
>
> Exemple 2: En aquest exemple volem veure els documents de la col·lecció 'places' de la base de dades 'parking' però només volem que ens mostri els camps id i ocupada.    
> 
> <img src="https://github.com/user-attachments/assets/fce28ef1-11ac-4fb7-8825-3254f72fb222" width="400">    

**db.<collection_name>.find().sort(\<fields\>)**: Amb la funció find també podem *ordenar* la sortida segons alguna propietat.   
Sintaxi: **(sort(propietat: [1|-1])**    
+  1: Ordre ascendent.     
+ -1: Ordre descendent.    

> Exemple: Wolem veure els documents de la col·lecció 'places' de la base de dades 'parking' però només volem que ens mostri els camps id, ocupada i planta, a més que la sortida estigui ordenada per planta en ordre descendent.   
>
> <img width="500" src="https://github.com/user-attachments/assets/3460b574-913b-4220-9708-bbfed9f9b2ec">     

**db.<collection_name>.distinct(\<field\>)**: Mostra tots els documents amb diferent valor en la propietat <field> de la col·lecció <collection_name>. Podem utilitzar més d’una propietat separant per el caràcter coma.    

> Exemple: Volem veure els noms diferents que existeixen a la col·lecció 'autors' de la base de dades 'biblioteca'.
>
> <img src="https://github.com/user-attachments/assets/9cb8554e-22e9-4cbd-8972-70303c4e32b2" width="500">    

**db.<collection_name>.countDocuments()**: Conta el nombre de documents que conté la colecció <collection_name>.     

> Exemple: Volem saber quants documents té la col·lecció 'places' de la base de dades 'parking'.    
> 
> <img src="https://github.com/user-attachments/assets/8f253866-b3e6-4944-92c6-dd224256a472" width="500">     

Podem afegir una condició, llavors contará quants documents compleixen la condició.     

> Exemple: Volem saber quants documents on el camp 'grandaria' tingui el valor 'gran' que té la col·lecció 'places' de la base de dades 'parking'.    
> 
> <img src="https://github.com/user-attachments/assets/eef4fd64-de08-4a0d-b4fc-d1f0f164776e" width="500">   

**db.<collection_name>.updateOne(\<condition\>, \<set statement\>)**: Actualitza un document de la col·lecció <collection_name> segons la condició <condition>. Si la condició retorna més d’un document només actualitza el primer.   

> Exemple: Volem actualitzar el nom de l'autor amb id 4 de la col·lecció 'autors' de la base de dades 'biblioteca'  
> 
> <img src="https://github.com/user-attachments/assets/8c299379-7bfa-4b57-bdc7-422adac75733" width="500">

**db.<collection_name>.updateMany(\<condition\>, \<set statement\>)**: Actualitza diversos documents de la colecció <collection_name> segons la condició <condition>. Per actualitzar tots els documents de la colecció deixem la condició en blanc amb {}      

> Exemple: Consultem tots els autors de la col·lecció 'autors' de la base de dades 'biblioteca'
> 
> <img src="https://github.com/user-attachments/assets/bf182522-2c69-4578-8dec-58c8c47dbbf5" width="500">    
> 
> A continuació, actualitzem el nom de tots els autors amb id igual o superior a 2
>
> <img src="https://github.com/user-attachments/assets/9a8b90eb-81d9-4236-95e0-5c4a58cbec16" width="500">    

**db.<collection_name>.deleteOne(<condition>)**: Elimina un document de la col·lecció <collection_name>. Si la condició <condition> retorna més d’un document només elimina el primer.         

> Exemple: Eliminem l'autor amb nom 'Josep' de la col·lecció 'autors' de la base de dades 'biblioteca'
> 
> <img src="https://github.com/user-attachments/assets/2e3219cf-2a7e-45f5-b8e1-8f6d0b2c7e4b" width="500">   

**db.<collection_name>.deleteMany(<condition>)**: Elimina tots els documents de la col·lecció <collection_name> que compleixin la condició <condition>. Per eliminar tots els documents de la colecció deixem la condició en blanc amb {}     

> Exemple: Eliminem tots els documents de la col·lecció 'autors' de la base de dades 'biblioteca'
> 
> <img src="https://github.com/user-attachments/assets/f4c73163-302c-49bc-9235-391e3b027c28" width="500">   
