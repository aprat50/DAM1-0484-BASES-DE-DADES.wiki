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
+ **RAISE NOTICE**: Ens permet escriure dades en la zona de missatges per a l'usuari.       

Execució d'un bloc anònim en el pgAdmin4:    

<img src="https://github.com/user-attachments/assets/3dee36d3-3309-4b5c-b91a-3fe1bd0fee64" width="500">     

1. Escrivim el codi en l'editor. No oblidar-se de començar per do $$ i acabar amb $$.    
2. Cliquem el botó Play per executar el codi.    
3. Si tot ha anat bé podem veure el resultat en la pestanya 'Messages'.     

### VARIABLES I CONSTANTS    

+ Variables: S’utilitzen entre altres coses per emmagatzemar temporalment una dada i manipular valors emmagatzemats anteriorment.         

Les variables PL/pgSQL s’han de declarar dins la secció corresponent i sempre abans de la seva utilització, és a dir, dins la secció DECLARE.    

<img src="https://github.com/user-attachments/assets/d361a1ea-a4d8-4c48-9ddc-21a90e2079db" width="500">     

+ variable_name: Identificador de la variable.    
+ data_type: Tipus de dada de la variable.    
+ NOT NULL: Per forçar que la variable tingui un valor. En aquest cas l’haurem d’inicialitzar amb l’operador d'assignació (:=)    

+ Constants: S’utilitzen per inicialitzar valors que es mantindran invariables en el nostre programa.   

<img src="https://github.com/user-attachments/assets/a10cb565-1fc0-485f-ab86-568a6cabdc0c" width="500">     

> Exemple:    
> ```    
> do $$
> declare   
>   vat constant numeric := 0.1;
>   net_price numeric 20.5;
> begin
>   raise notice 'Selling price is %', net_price * (1+vat);
> end $$  
> ```   

+ Clàusula **TYPE**: Permet declarar una variable del mateix tipus que una altra, o que una columna d’una taula.     

<img src="https://github.com/user-attachments/assets/46842d39-7f3b-4f07-bb26-e2d58fedc526" width="500">    

+ Clàusula **ROWTYPE**: Permet crear una variable de registre on els seus camps es corresponen amb les columnes d’una taula o vista de la base de dades.     

<img src="https://github.com/user-attachments/assets/af7a3030-108a-496e-b987-613a1d1d2702" width="500">     

> Exemple:    
> ```    
> do $$
> declare
>   selected_actor actor%rowtype;
> begin
>  -- select actor with id 10
> select *
> from actor
> into selected_actor
> where actor_id=10;
> -- show the name of actor
> raise notice 'The actor name is % %', selected_actor.first_name, selected_actor.last_name;
> end $$ 
> ```     

#### CLASSIFICACIÓ DE LES VARIABLES PL/PGSQL    

Dos tipus de variables:    

+ **Escalar**: Contenen un sol valor. Són els tipus més comuns que podem trobar amb PL/pgSQL, com ara VARCHAR, NUMERIC, DATE, CHAR, BOOL, etc.    
+ **Composta**: S’utilitzen per definir i manipular grups de camps dins de blocs PL/pgSQL. Són les taules PL/pgSQL i registres PL/pgSQL.    

Els blocs poden contenir altres blocs dins seu, per tant, s'estableix una jerarquia de bloc pare i bloc fill. Això afecta a la visibilitat de les variables. Les variables definides en el bloc pare són visibles en els blocs fills, per contra, les variables definides en els blocs fills es destrueixen en finalitzar aquest bloc i, per tant, no tenen visibilitat en els blocs pare.   

<img src="https://github.com/user-attachments/assets/b2aa92c9-eff6-4347-8f61-32ef99ca61c1" width="500">    

### OPERADORS    

Es poden utilitzar tots els operadors de SQL.    
+ Aritmètics:  +, -, *, /      
+ Condicionals: <, >, <>, !=, =, >=, <=, NOT, AND, OR       
+ Concatenació: ||     

### INSTRUCCIONS CONDICIONALS     

Una de les instruccions condicionals que ens ofereix PL/pgSQL com en la majoria de llenguatges de programació és la instrucció **IF**.     

<img src="https://github.com/user-attachments/assets/2072ebee-66d9-4529-a364-d1f32d6dcff7" width="500">    

'Condition' serà qualsevol expressió que retorni un valor booleà (cert o fals)     

> Exemple:   
> ```   
> do $$
> declare
>   v_film film%rowtype;
>   len_description varchar(100);
> begin  
> 
>   select * from film
>   into v_film
>   where film_id = 100;
>   
>   if not found then
>      raise notice 'Film not found';
>   else
>       if v_film.length >0 and v_film.length <= 50 then
> 		 len_description := 'Short';
> 	  elsif v_film.length > 50 and v_film.length < 120 then
> 		 len_description := 'Medium';
> 	  elsif v_film.length > 120 then
> 		 len_description := 'Long';
> 	  else 
> 		 len_description := 'N/A';
> 	  end if;
>     
>        raise notice 'The % film is %.', v_film.title, len_description;
>   end if;
> end $$  
> ```    

Una altra de les instruccions condicionals que ens ofereix PL/pgSQL és la instrucció **CASE**, que ja havíem utilitzat en el llenguatge SQL, en els dos formats que havíem vist.    

<img src="https://github.com/user-attachments/assets/8a390f1b-af1c-48e4-995e-468868c77df2" width="500">    

+ Search expression: Qualsevol expressió que volem avaluar amb Case.    
+ Expression_1, expression_2,... : Valors amb els que compararà utilitzant l’operador =    

> Exemple:    
> ```    
> do $$
> declare 
> 	rate   film.rental_rate%type;
> 	price_segment varchar(50);
> begin
>     -- get the rental rate
>     select rental_rate into rate 
>     from film 
>     where film_id = 100;
> 	
>     -- assign the price segment
>     if found then
>        case rate
>             when 0.99 then 
>                price_segment =  'Mass’;
>             when 2.99 then
>                price_segment = 'Mainstream’;
>             when 4.99 then
>                price_segment = 'High End’;
>             else
> 	 price_segment = 'Unspecified’;
>        end case;
>        raise notice '%', price_segment;  
>     end if;
> end; $$
> ```     

<img src="https://github.com/user-attachments/assets/940b2c12-cdee-4bd5-bd78-67c6f218003d" width="500">    

+ boolean expression : Qualsevol expressió retorni una condició booleana (cert o fals).    

> Exemple:    
> ```    
> do $$ 
> declare
>     total_payment numeric; 
>     service_level varchar(25) ;
> begin
>      select sum(amount) into total_payment
>      from Payment
>      where customer_id = 100; 
> 	 
>      if found then
>         case 
>            when total_payment > 200 then
>                service_level = 'Platinum' ;
>            when total_payment > 100 then
> 	 service_level = 'Gold' ;
>            else
>                service_level = 'Silver' ;
>         end case;
>         raise notice 'Service Level: %', service_level;
>      else
>         raise notice 'Customer not found’;
>      end if;
> end; $$ 
> ```     

### INSTRUCCIONS ITERATIVES    

Com en la majoria de llenguatges de programació, PL/pgSQL també ens ofereix diferents alternatives per a realitzar iteracions.    

**LOOP**: És una estructura iterativa infinita, podem sortir mitjançant la comanda **EXIT**.    

<img src="https://github.com/user-attachments/assets/f492b526-806f-4419-8b1c-b3faff39bb89" width="500">     

> Exemple: Sèrie de Fibbonacci
> ```    
> do $$
> declare
>    n integer:= 10;
>    fib integer := 0;
>    counter integer := 0 ; 
>    i integer := 0 ; 
>    j integer := 1 ;
> begin
>    if (n < 1) then
>       fib := 0;
>    end if; 
>    loop 
>      exit when counter = n ; 
>      counter := counter + 1 ; 
>      select j, i + j into i,	j ;
>    end loop; 
>    fib := i;
>    raise notice '%', fib; 
> end; $$
> ```     

**WHILE .. LOOP**: Instrucció iterativa que avalua una condició inicial que s'ha de complir per continuar iterant.    

<img src="https://github.com/user-attachments/assets/ad55e193-264d-4fab-bb7f-11ffcc2f9865" width="500">    

+ **condition**: S’avalua abans d’executar qualsevol instrucció.
+ Dins la instrucció while haurem de canviar algunes variables perquè canviï la condició a avaluar.     

> Exemple: Mostrar els 5 primers nombres enters a partir de 0
> ```     
> do $$
> declare 
>    counter integer := 0;
> begin
>    while counter < 5 loop
>       raise notice 'Counter %', counter;
>       counter := counter + 1;
>    end loop;
> end$$;
> ```    

**FOR .. LOOP**: La instrucció FOR .. LOOP ens permet iterar un nombre definit de vegades.    

<img src="https://github.com/user-attachments/assets/1b58b8d1-6d19-4986-a66d-adfc87e1eedc" width="500">     

+ **loop_counter**: Variable de tipus enter que es genera en la pròpia sentència Loop i que només té visibilitat dins la pròpia sentència. Serveix com a comptador i per defecte s’incrementa de 1 en 1.    
+ **Reverse**: En comptes de sumar, resta per tant servirà per fer recorreguts de més a menys.     
+ **From .. To**: Rang de valors sobre el que s’executarà la sentència.    
+ **By step**: Per incrementar/decrementar amb un valor diferent de 1.    

> Exemple 1: Mostrar els 5 primers nombres enters a partir de l'1
> ```    
> do $$
> begin
>    for counter in 1..5 loop
>      raise notice 'counter: %', counter;
>    end loop;
> end; $$
> ```         
> Exemple 2: Mostrar els 5 primers nombres enters en ordre invers a partir del 5
> ```   
> do $$
> begin
>    for counter in reverse 5..1 loop
>       raise notice 'counter: %', counter;
>    end loop;
> end; $$
> ```     
> Exemple 3: Mostrar els 3 primers nombres enters imparells a partir de l'1
> ```     
> do $$
> begin 
>   for counter in 1..6 by 2 loop
>     raise notice 'counter: %', counter;
>   end loop;
> end; $$
> ```     

### MISSATGES A L'USUARI - INSTRUCCIÓ RAISE     

Mitjançant la instrucció RAISE podem enviar missatges a l’usuari. Tenim diferents nivells de missatge i en funció de cada nivell (level) es reporten
d’una manera o altre.    

<img src="https://github.com/user-attachments/assets/efa2777d-21aa-4bab-ad89-3367fee803f3" width="500">    

+ **Level**: Disposem dels següents nivells: *debug*, *info*, *log*, *warning*, *notice* i *exception* (nivell per defecte)      
+ **Format**: Cadena de caràcters que representa el missatge a mostrar, utilitza el comodí % per substituir el valor dels paràmetres que li passarem, separats per ','. Hi ha d’haver el mateix nombre de % que paràmetres.      

> Exemple:    
> <img src="https://github.com/user-attachments/assets/d8faefbf-b7a0-4fdf-9a85-87854bbe1cad" width="500">      
>    
> Sortida:    
> <img src="https://github.com/user-attachments/assets/c3402ae6-0960-4f15-b56d-ee29a8bb58e4" width="500">     

#### INSTRUCCIÓ RAISE EXCEPTION     

+ Quan volem enviar un missatge d’error treballarem amb el nivell Exception (per defecte).    
+ A més podem afegir informació addicional amb la comanda *using*.    

<img src="https://github.com/user-attachments/assets/336bf7a7-b5e8-4398-a0e7-c3d8601b214b" width="500">     

+ **Option**:     
  + message : Missatge d’error mostrat a l'usuari.     
  + hint : Informació resumida per clarificar l’error.    
  + detail: Informació detallada de l'error.    
  + errcode : Informació d’identificació de l'error. Es pot expressar per nom de l’error o codi d’error (SQLSTATE)

> Exemple:     
> ```    
> do $$ 
> declare
>   email varchar(255) := 'info@postgresqltutorial.com';
> begin 
>   -- check email for duplicate
>   -- ...
>   -- report duplicate email
>   raise exception 'duplicate email: %', email 
>                    using hint = 'check the email again';
> end $$;
> ```      

[Missatges d'error predefinits de PostgreSql](https://www.postgresql.org/docs/current/errcodes-appendix.html)      

### CURSORS       

Els cursors representen un element molt important en el llenguatge PL/pgSQL. Els cursors representen consultes SELECT sql que retornen més d’una fila i
que permeten l’accés a cadascun dels registres. Això significa que el cursor sempre té un punter a una de les files del SELECT que representa el cursor.

Es processen amb quatre passes:  
   
1. Declarar el cursor     
2. Obrir el cursor. Després d’obrir el cursor, aquest apuntarà a la primera fila (si n’hi ha).      
3. Avançar el cursor. La instrucció FETCH permet recórrer el cursor registre a registre fins que el punter arribi al final.      
4. Tancar el cursor.       

<img src="https://github.com/user-attachments/assets/e05934c0-9ed8-4376-bce7-fcb07b58666d" width="500">      

#### PAS 1. DECLARAR EL CURSOR     

<img src="https://github.com/user-attachments/assets/628f11b9-1fbb-423a-871a-55e17bd600cd" width="500">    

> Exemple:    
> ```     
> declare
>     cur_films  cursor for 
> 		select * 
> 		from film;
>     cur_films2 cursor (year integer) for 
> 		select * 
> 		from film 
> 		where release_year = year;
> ```    

#### PAS 2. OBRIR EL CURSOR     

<img src="https://github.com/user-attachments/assets/0c12b4d2-9fc5-498b-9542-c2384edb4142" width="500">     

La seqüencia de passes que segueix en executar-se la comanda OPEN és la següent:     
1. Reservar memòria suficient pel cursor.     
2. Executar la sentència SELECT que defineix el cursor.      
3. Situar el punter a la primera fila.    

Si no hi ha registres per mostrar PostgreSQL no retorna cap error.    

#### PAS 3. AVANÇAR EL CURSOR     

<img src="https://github.com/user-attachments/assets/b8ae0261-a2ff-41fd-b35e-35ec9b54bb28" width="500">    

+ **Direction**: Indica la direcció d’avanç, pot ser: NEXT, LAST, PRIOR, FIRST, ABSOLUTE cont , RELATIVE cont , FORWARD, BACKWARD    

Quan avancem el cursor primer ens retornarà les dades del registre o fila actual i seguidament avançarà fins al següent registre.    

Podem moure el cursor però sense retornar les dades de la fila amb la sentència **MOVE** que admet els mateixos paràmetres que FETCH.     

> Exemple:     
>    
> <img src="https://github.com/user-attachments/assets/d87f4f3f-8fc1-4167-a5fb-8ff030dbe54f" width="350">    

#### PAS 4. TANCAR EL CURSOR.     

<img src="https://github.com/user-attachments/assets/1ce0b28e-4a3c-4907-83be-b3bafa34d692" width="500">    

Quan es tanca el cursor s’allibera la memòria que ocupa i s’impedeix que s’utilitzi.       

> Exemple:    
> ```    
> do $$
> Declare
>     titles text default ‘’;
>     rec_film   record;
>     cur_films cursor(p_year integer) 
>     for select title, release_year
>         from film
>         where release_year = p_year;
> begin
>    -- open the cursor
>    open cur_films(p_year:=2006);
> 	
>    loop
>     -- fetch row into the film
>       fetch cur_films into rec_film;
>     -- exit when no more row to fetch
>       exit when not found;
> 
>     -- build the output
>       if rec_film.title like ‘%FUL%' then 
>          titles := titles || ',' || rec_film.title || ':' || rec_film.release_year;
>       end if;
>    end loop;
>   
>    -- close the cursor
>    close cur_films;
> 
>    raise notice '%', titles;
> end $$;
> ```     

#### VARIABLES TIPUS RECORD     

+ Quan volem assignar un conjunt de dades d’una fila retornada per una consulta podem utilitzar el tipus record.     
+ Aquestes variables no tenen una estructura predeterminada sinó que vindrà donada per el resultat de la consulta on la utilitzem.     
+ Recordem que també tenim la possibilitat de declarar variables tipus %ROWTYPE.    

> Exemple: Us d'una variable tipus registre
> ```    
> do $$
> declare
> 	rec record;
> begin
> 	-- select the film 
> 	select film_id, title, length 
> 	into rec
> 	from film
> 	where film_id = 200;
> 	
> 	raise notice '% % %', rec.film_id, rec.title, rec.length;   	
> end; $$    
> ```      

#### RECORREGUT DE CURSORS AMB LA INSTRUCCIÓ FOR     

La instrucció FOR ens proporciona la forma més normal de recórrer totes les files d’un cursor. És un bucle FOR que s’encarrega de fer tres tasques:

+ Obre el cursor (fa l’OPEN abans de començar el bucle).     
+ Recorre totes les files del cursor (a cada iteració es genera un FETCH implícit) i emmagatzema el contingut de cada fila en una variable de registre (que no cal declarar a la zona DECLARE).     
+ Tanca el cursor (quan acaba el FOR).     

<img src="https://github.com/user-attachments/assets/ca973a82-ea89-4ce3-8697-e44a358c4467" width="500">    

> Exemple 1: Utilitzant una variable tipus cursor   
> ```    
> do $$
> declare  
>    cur_films cursor(p_year integer) 
>    for select title, release_year
>        from film
>        where release_year = p_year;
>    titles text := '';
> begin   
>    -- open and fetch cursor 
>    for rec_film in cur_films(p_year:=2006) loop
>     -- build the output
>       if rec_film.title like '%FUL%' then 
>          titles := titles || ',' || rec_film.title || ':' || rec_film.release_year;
>       end if;
>    end loop;
>   raise notice '%', titles;
> end $$;     
> ```     
> Exemple 2: Escrivint la comanda SELECt dins del propi bucle.  
> ```     
> do $$
> declare 
>    titles text := '';
>    rec_film record;
>    p_year int := 2006;
> begin  
>    -- open the cursor
>    for rec_film in (select title, release_year from film 
>                     where release_year = p_year)  loop
>     -- build the output
>       if rec_film.title like '%FUL%' then 
>          titles := titles || ',' || rec_film.title || ':' || rec_film.release_year;
>       end if;
>    end loop;
>    raise notice '%', titles;
> end $$;
> ```    

#### CURSORS PER ACTUALITZAR REGISTRES     

A vegades un cursor ens podrà fer servei per actualitzar els seus registres. Una vegada el cursor està obert podem actualitzar o eliminar el registre apuntat utilitzant la clàusula **CURRENT OF**.   

<img src="https://github.com/user-attachments/assets/127cf241-3836-4e4d-81f1-1882345d4f89" width="500">     

> Exemple:    
> ```    
> update film 
> set release_year = p_year 
> where current of cur_films;

### SUBPROGRAMES: STORED PROCEDURE I FUNCTION      

#### STORED PROCEDURES     

A diferència dels blocs anònims els stored procedure i function s’emmagatzemen al servidor i s’executen cada vegada que s’invoquen.    
Els stored procedures NO retornen un valor.   

<img src="https://github.com/user-attachments/assets/7eb770c1-1819-42cb-a7e5-05e6905472e8" width="500">     

La crida a un stored procedure es fa mitjançant la comanda **CALL**: *call stored_procedure_name(argument_list)*    

> Exemple:    
> ```    
> create or replace procedure transfer(sender int, receiver int, amount dec)
> language plpgsql
> as $$
> begin
> --subtracting the amount from the sender's account
> update accounts
> set balance = balance - amount
> where id = sender;
> --adding the amount to the receiver's account
> update accounts
> set balance = balance + amount
> where id = receiver;
> commit;
> end;$$   
> ```  

#### FUNCTIONS    

S’emmagatzema al servidor i s’executa cada vegada que s’invoca. Les funcions retornen un valor.     

<img src="https://github.com/user-attachments/assets/ab1ffa0b-816b-421d-82b8-b9c11806f2bb" width="500">     

+ **RETURN**: amb aquesta sentència retornem la dada des de la funció. Una funció que no retorna res (void) seria com un stored procedure.    

> Exemple:   
> ```   
> create or replace function find_film_by_id(p_film_id int)
> returns varchar
> language plpgsql
> as $$
> declare
>    film_title film.title%type;
> begin
>   -- find film title by id
>   select title into film_title
>   from film where film_id = p_film_id;
>   
>   return film_title;
>   
> end;$$
> ```     

#### CRIDES A SUBPROGRAMES     

Les funcions es poden cridar des d'una comanda SELECT.    

<img src="https://github.com/user-attachments/assets/07efc91b-0cb6-4ec2-9afb-8f0581739e7a" width="500">     

En el cas tant de procediments com de funcions podem cridar-los des d'un bloc anònim.    

<img src="https://github.com/user-attachments/assets/54e6b115-d5ba-4044-b94c-b61c352d8f7d" width="500">   

#### PAS DE PARÀMETRES     

**IN**: . Són els paràmetres que en altres llenguatges s’anomenen *per valor*. El procediment rep una copia del valor o variable que s’utilitza com a paràmetre al cridar el procediment. Aquests paràmetres poden ser: valors literals (18 per exemple), variables ( v_num per exemple) o expressions (com v_num+18). A aquests paràmetres se’ls hi pot assignar un valor per defecte. Si no especifiquem cap clàusula en el pas de paràmetres per defecte s'enten que és un paràmetre tipus IN.       

> Exemple:  
> ```     
> create or replace function find_film_by_id(IN p_film_id int)
> returns varchar
> language plpgsql
> as $$
> declare
>    film_title film.title%type;
> begin
>   -- find film title by id
>   select title into film_title
>   from film where film_id = p_film_id;
>   
>   return film_title;
>   
> end;$$
> ```     

**OUT**: Relacionats amb el pas *per variable o referència* d’altres llenguatges. Només poden ser variables i no poden tenir un valor per defecte. Son variables que es poden utilitzar per enviar un valor al procediment i/o perquè el procediment hi guardi algun valor. És a dir, els paràmetres OUT són variables que s’envien al procediment de manera que si en el procediment canvia el seu valor, aquest valor es manté quan el procediment acaba.    

> Exemple: 
> ```    
> create or replace function get_film_stat(
>     out min_len int,
>     out max_len int,
>     out avg_len numeric) 
> language plpgsql
> as $$
> begin
>   
>   select min(length),
>          max(length),
>          avg(length)::numeric(5,1)
>   into min_len, max_len, avg_len
>   from film;
> 
> end;$$
> ```    

**INOUT**: Són una combinació dels dos anteriors. Es tracta de variables on el valor es pot utilitzar pel procediment que, a més a més, pot guardar hi un valor. No se’ls hi pot assignar un valor per defecte.    

> Exemple:    
> ```    
> create or replace function swap(
> 	inout x int,
> 	inout y int) 
> language plpgsql	
> as $$
> begin
>    select x,y into y,x;
> end; $$;
> ```     

### EXCEPCIONS - BLOC EXCEPTION     

S’anomena excepció a una acció que li succeeix a un programa que provoca que la seva execució acabi. Òbviament això causa que el programa
acabi de forma anòmala.   

Quan es produeix una excepció?

+ Quan es produeixi un error detectat per Postgresql (per exemple si un SELECT no retorna dades es produeix l’error P0002 també anomenat NO_DATA_FOUND).    
+ Quan el programador les provoqui (comanda RAISE).        

Per capturar les excepcions i fer-ne el tractament corresponent per evitar l’acabament inesperat del codi PL/pgSQL utilitzarem el bloc **EXCEPTION**.    

Si el programador no tracta una excepció aquesta serà gestionada per Postgresql.     
Tipus d'excepcions:    
+ Excepcions preestablertes. Ja tenen assignat un nom d’excepció.     
+ Excepcions del postgresql sense definir. No tenen nom assignat però se’ls pot tractar mitjançant SQLSTATE i el seu codi d’excepció.     
+ Definides per l’usuari. Les ha de cridar el programador.     

<img src="https://github.com/user-attachments/assets/e6a70982-bdc4-4f9d-9e11-431e250b5626" width="500">     

Les possibles excepcions s’avaluen en l’ordre que les hem escrit.     
**WHEN OTHERS**, per tractar qualsevol excepció no controlada prèviament.     

> Exemple:   
> ```    
> do $$
> declare
>   x numeric :=0;
>   y numeric :=3;
>   res numeric;
> begin
>   res := y/x;
>   raise notice '%', res;
> exception
>   when division_by_zero then
>     raise notice 'No es pot dividir per zero.';
>   when others then
>     raise notice 'Error no esperat.';
> end $$;
> ```     

En el Postgresql totes les excepcions tenen un codi i un nom associat, podem però tractar les utilitzant només el codi amb la variable global **SQLSTATE**.    

> Exemple:   
> ```    
> do $$
> declare
>   x numeric :=0;
>   y numeric :=3;
>   res numeric;
> begin
>   res := y/x;
>   raise notice '%', res;
> exception
>   when SQLSTATE '22012' then
>     raise notice 'No es pot dividir per zero.';
>   when others then
>     raise notice 'Error no esperat.';
> end $$;
> ```    

### DISPARADORS - TRIGGERS    

+ Un trigger és una 'funció' invocada automàticament quan es produeix un determinat event associat a una taula.     
+ Aquest event pot ser un dels següents: INSERT, UPDATE, DELETE o TRUNCATE.     
+ Un trigger és una funció d’usuari especial associada a una taula.    
+ Per a crear triggers haurem de definir primer una funció tipus 'trigger' i a continuació associar aquesta funció a una taula.     
+ La diferència entre un trigger i una funció d’usuari és que el trigger s’executarà automàticament.     

#### TIPUS DE DISPARADORS     

Disparadors **d'instrucció**: El cos del trigger s’executa una única vegada per cada esdeveniment que fa que s'activi el trigger. Aquesta és la opció per defecte. El codi s’executa encara que la instrucció DML no afecti a cap fila.    

Disparadors **de fila**: El codi s’executa una vegada per cada fila afectada per l’esdeveniment. Per exemple, si una instrucció UPDATE que activa un trigger i aquest UPDATE actualitza 10 files si el trigger és de fila llavors s’executa una vegada per cada fila.   

> Exemple: Us de trigger de fila     
> 1. Crearem la funció de trigger.    
> <img src="https://github.com/user-attachments/assets/d93f1b17-3895-4b34-858f-6c582b2fe055" width="500">    
>    
> ```sql    
> CREATE OR REPLACE FUNCTION log_last_name_changes()
>   RETURNS TRIGGER 
>   LANGUAGE PLPGSQL
>   AS $$
> BEGIN
>   IF NEW.last_name <> OLD.last_name THEN
>      INSERT INTO employee_audits(employee_id,last_name,changed_on)
>      VALUES(OLD.id,OLD.last_name,now());
>   END IF;
>   RETURN NEW;
> END; $$
> ```     

Les funcions que retornen un trigger reben dades del propi entorn que les ha cridat mitjançant estructures de dades especials anomenades TriggerData que contenen un conjunt de variables locals. Per exemple, **OLD** i **NEW** representen els estats d’una fila de la taula abans i després de l’execució del trigger.   

> 2. Crearem el trigger i l'associarem a la funció.    
> <img src="https://github.com/user-attachments/assets/53bc38c7-a8b4-4233-a76c-e62c99f984d8" width="500">    
>       
> ```sql   
> CREATE TRIGGER last_name_changes
>   BEFORE UPDATE
>   ON employees
>   FOR EACH ROW
>   EXECUTE PROCEDURE log_last_name_changes();
> ```     

> Exemple: Us de trigger d'instrucció 
> Abans de crear el trigger crearem una nova taula anomenada 'auditoria_depts':      
>    
> ```sql   
> CREATE TABLE auditoria_depts (
>    usuari    varchar(50),
>    data      timestamp,
>    operacio  char(1),
>    primary key (usuari,data));
> ```     
> A continuació crearem la funció de trigger.
> ```    
> CREATE OR REPLACE FUNCTION process_dept_audit() 
> RETURNS TRIGGER AS $dept_audit$
> DECLARE 
>   var_operacio char(1);
> BEGIN  
>       IF TG_OP = 'DELETE' THEN  
>        var_operacio := 'D'; 
>       ELSIF TG_OP = 'INSERT' THEN  
>        var_operacio := 'I';
>       ELSEIF TG_OP = 'UPDATE' THEN
>        var_operacio := 'U';
>       END IF;
>       
>       INSERT INTO auditoria_depts values (user, now(), 
>                   var_operacio);
>       RETURN NULL;
> END;  
> $dept_audit$ LANGUAGE plpgsql;
> ```    
> Seguidament creem el trigger i li associem la funció anterior. 
> ```    
> CREATE TRIGGER control_depts  
>     BEFORE INSERT OR DELETE OR UPDATE ON employees
>     FOR EACH STATEMENT EXECUTE PROCEDURE process_dept_audit();
> ```    
> Possible resultat:    
> <img src="https://github.com/user-attachments/assets/b3a75f5a-a0c6-4444-8861-bf8e539ecc13" width="500">    

#### VALORS DE RETORN D'UN TRIGGER     

Les funcions de TRIGGER sempre es declaren amb una “RETURNS TRIGGER", però el que realment es torna és:    
+ per als TRIGGERS de nivell d’instrucció, el valor NULL.
+ per als TRIGGERS de nivell de fila, una fila de la taula en què es defineix el disparador
El valor de retorn s'ignora per als triggers de nivell de fila AFTER , de manera que també podem tornar NULL en aquest cas. Això deixa el nivell de fila BEFORE dels TRIGGERS com l'únic cas interessant.    

En el nivell de fila BEFORE dels activadors, el valor de retorn té el significat següent:
+ si el disparador retorna NULL, l'operació d'activació s’aborta i la fila no es modificarà.   
+ per als activadors INSERT i UPDATE, la fila retornada és l'entrada per a la declaració DML que s'activa

Tinguem en compte també que podem tenir més d’un TRIGGER BEFORE a nivell de fila activat en una taula. En aquest cas, els TRIGGERS s'executen en
l'ordre alfabètic del seu nom i el resultat de la funció TRIGGER anterior es converteix en l'entrada per a la següent funció TRIGGER.    

#### NEW i OLD EN ELS TRIGGER DE FILA     

Les variables especials NEW i OLD en una funció TRIGGER de nivell de fila contenen la versió nova(NEW) i antiga(OLD) de la fila. Es poden modificar i
utilitzar en la declaració RETURN.     
Tinguem en compte que NEW és NUL als TRIGGERS ON DELETE i OLD és NULL als TRIGGERS ON INSERT.     

<img src="https://github.com/user-attachments/assets/5e93357d-3f83-449a-b42e-892d173af9f6" width="500">     

<img src="https://github.com/user-attachments/assets/16ef62a8-640a-496e-b98d-4a793f45c1ab" width="500">    

#### ADMINISTRACIÓ DE TRIGGERS     

Esborrar triggers:   

<img src="https://github.com/user-attachments/assets/c4d7c055-5f89-4b5c-a361-e6e0c77bfd0f" width="500">   

Desactivar un trigger:  
  
<img src="https://github.com/user-attachments/assets/dc13b06a-87a7-4534-a339-252d2217f106" width="500">   

Activar un trigger:     

<img src="https://github.com/user-attachments/assets/16bf188c-4192-406f-b7ce-d0b5049c0f0b" width="500">   





























  

 
