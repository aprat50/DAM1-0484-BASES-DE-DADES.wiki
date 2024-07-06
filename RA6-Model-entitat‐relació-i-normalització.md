## ETAPES EN EL DISSENY D'UNA BASE DE DADES

![Etapes disseny d'una base de dades](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/Etapes%20disseny%20BDD.PNG)

### DISSENY CONCEPTUAL

Primer haurem de recopilar tota la informació necessària de la part del món real que ens proposem modelitzar amb una base de dades.
Per això necessitarem:

+ Fer entrevistes amb els futurs usuaris de la base de dades que s’està dissenyant.  
+ Examinar la documentació proporcionada per aquests mateixos usuaris.  
+ Fer una observació directa dels processos a informatitzar.  

Finalment, haurem de triar un model de dades d’alt nivell i traduir els requisits anteriors a un esquema conceptual de la futura base de dades.   
Un dels	models de dades d’alt nivell més utilitzats és el **model entitat/relació**.  

### DISSENY LÒGIC

Es treballa amb el model abstracte de dades obtingut al final de l’etapa de disseny conceptual, per tal de traduir-lo al model de dades utilitzat pel  sistema gestor de bases de dades (SGBD)	amb el qual es vol implementar i mantenir la base de dades.

Quan el model del SGBD sigui relacional, caldrà traduir el nostre model Entitat/relació a un model de dades relacional.

### DISSENY FÍSIC

El disseny físic consisteix a fer certs tipus de modificacions sobre l’esquema lògic obtingut en la fase anterior de disseny lògic, per tal d’incrementar l’eficiència.

Algunes accions per a incrementar l'eficiència de l’esquema:

+ Afegir algun atribut calculable en alguna relació.  
+ Dividir una relació en altres dues o en més.   
+ Incloure en la base de dades una relació que sigui el producte de combinar dues o més relacions.

Finalment, es fa la implementació física de la base de dades.

+ Definició d’índexs.
+ Assignació de l’espai inicial per a les taules, i previsió del seu creixement ulterior.
+ Selecció de la mida de les memòries intermèdies.
+ Parametrització del SGBD segons les opcions que aquest ofereixi.

## CONCEPTES BÀSICS DEL MODEL ENTITAT/RELACIÓ (O MODEL ER) - PART I  

+ **Entitat:** quelcom sobre el que el sistema ha de guardar informació i és diferenciable dels altres.  
>Ex: un alumne, un producte, una transacció bancària...  

+ **Atribut:** cadascuna de les propietats/característiques que  descriuen una entitat.  
>Ex: atributs entitat alumne: DNI, nom, cognoms, data naixement, telèfon...  

+ **Conjunt d’entitats:** Defineix un conjunt d’entitats amb els  mateixos atributs.   
>Ex: tots els alumnes del centre, tots els mòduls o assignatures...  

+ **Valor d’un atribut:** representa la informació que descriu  aquell atribut per aquella entitat.    
>Ex: el valor de l’atribut nom per una entitat Alumne és Pere, per un altre entitat Alumne serà Maria...  

+ **Domini d’un atribut:** representa el conjunt de valors admesos per aquest  atribut.  
>Ex: el domini de l’atribut data de naixement és una data lògica i el de l’atribut NIF consta de 8 dígits numèrics seguits d’una lletra.  

+ **Clau primària:** atribut o conjunt d’atributs tal que els seus	valors identifiquen  de manera unívoca a una entitat.  
>Ex: el número de matrícula dels alumnes, el DNI, el NIF, el nº de SS, el codi de mòdul...  

+ **Atributs multivaluats:** Atributs que poden	tenir diferents valors.  
>[!important] 
>NO ELS FAREM SERVIR, el model relacional no els permet. 

>Ex: Mòduls que cursa un alumne, telèfons de l’alumne...  

+ **Atributs compostos:** Atributs que es poden dividir.  
>Ex: nom complert d’una persona: nom + cognom 1 + cognom2, una adreça postal: nom de la via pública + número + escala + pis + porta...  

+ **Atributs derivats:** que es poden obtenir a partir d’un altre atribut. No es solen guardar.
>Ex: l’edat, es pot obtenir a partir de la data de naixement...   

## NOTACIÓ DELS DIAGRAMES ER - PART I

Per a representar gràficament un diagrama ER utilitzarem la següent notació:

![Notació model ER](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/Notaci%C3%B3%20ER.PNG)

## CONCEPTES BÀSICS DE MODEL ENTITAT/RELACIÓ (O MODEL ER) - PART II  

+ **Relació:** associació entre diverses entitats. Sempre tenen un nom.  
>Ex: Hi ha una relació (matricula) entre el conjunt d’entitats Alumne i el conjunt d’entitats Mòduls. Un alumne es pot matricular en diversos mòduls...   

+ **Grau d’una relació:** és el nombre de conjunts d’entitats que intervenen en una relació.  
>Ex: En la relació matricula intervenen el conjunt d’entitats Alumne i el conjunt d’entitats Mòduls, per tant parlem d’una relació binària o de grau 2.   

+ **Conjunt de relacions:** conjunt que conté totes les relacions del mateix tipus.  

+ **Atributs de les relacions:** una relació pot tenir atributs específics.

>[!Important]
>Tot sovint ens referirem a:   
>L’**entitat** Alumne entenent que fem referència al conjunt d’ocurrències d’Alumnes.   
>La **relació** “estar matriculat” entenent que fem referència al conjunt de relacions “estar matriculat”.   

## NOTACIÓ DELS DIAGRAMES ER - PART II

![Notació relacions amb conjunts](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/Notaci%C3%B3%20conjunts.PNG)  
<sub>Representació en forma de conjunts</sub>

![Notació relacions ER](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/Notaci%C3%B3%20ER%20Relacions.PNG)   
<sub>Representació en el model ER</sub>

![Notació atributs relacions ER](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/Notaci%C3%B3%20ER%20Relacions%20Atribut.PNG)    
<sub>Representació d'atributs en les relacions en el model ER</sub>  

## RESTRICCIONS SOBRE ELS TIPUS DE RELACIONS

**La cardinalitat d’assignació:** especifica el nombre d’ocurrències d’entitats que  participen en una relació. En les relacions binàries tenim els casos següents:
   + Relacions un a un (1:1)
   + Relacions un a molts (1:N)
   + Relacions molts a molts (N:M)

### Relacions un a un (1:1)

Una entitat d’A està relacionada, com a molt, amb una  entitat de B i viceversa.

>Exemple: un departament només pot tenir un director i aquest només pot ser-ho en un departament.   
> ![Exemple un a un](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/Exemple%20ER%201%20a%201.PNG)   

### Relacions un a molts (1:N)  

Una entitat d’A està relacionada amb un nombre qualsevol d’entitats de B, mentre que una entitat de B està relacionada com a màxi  amb una única entitat d’A.   

>Exemple: un departament té un o més empleats i un empleat sempre pertany a un únic departament.
> ![Exemple un a molts](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/Exemple%20ER%201%20a%20N.PNG)   

### Relacions de molts a molts (N:M)

Una entitat d’A	està relacionada amb un número qualsevol d’entitats de B i viceversa.

>Exemple: un alumne està matriculat a diversos mòduls i un mòdul té molts alumnes matriculats.
> ![Exemple molts a molts](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/Exemple%20ER%20N%20a%20M.PNG)  

### Restricció de participació:   

Indica si totes les entitats d’ambdós conjunts d’entitats participen en la relació o si només ho fan algunes.

**Participació total:** tota entitat d’A està relacionada amb alguna entitat de B.
>Exemle: En un departament hi treballen un o més empleats, un empleat sempre treballa en un únic departament.
> ![Exemple participacio total](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/Exemple%20ER%201%20a%20N.PNG)     

**Participació parcial:** no totes les entitats d’A estan relacionades amb entitats de B.   
>Exemple: En un departament hi treballen un o més empleats, però podem tenir empleats que no treballin a cap departament (ex: bidell, telefonista,  personal de neteja).   
> ![Exemple participacio parcial](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/Exemple%20ER%201%20a%20N%20parcial.PNG)  

## ENTITATS FEBLES

En certs casos haurem de representar algunes entitats amb una notació diferent, tot indicant que són **entitats febles**. 
Les entitats febles compleixen les següents característiques:

+ No disposen de prou atributs per formar la clau primària.   

+ S’han d’associar amb una altra entitat -> “Entitat forta”.   

+ La relació entre una entitat feble i la seva forta té sempre cardinalitat 1:N. La forta sempre és al costat 1 i la feble al costat N.

+ L’entitat feble no té clau primària, però sí que disposa d’un atribut o conjunt d’atributs que conformen el **discriminant**. Aquests atributs juntament amb la clau primària de l'entitat forta amb qui es relaciona identificaran de forma unívoca qualsevol instància d'aquesta.   

>Exemple: un préstec i els diversos pagaments que es van fent. El pagament no pot existir per i mateix si no tenim un préstec relacionat.
> ![Exemple entitat feble 1](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/Entitat%20feble%20exemple%201.PNG)   

>Exemple: si tenim identificats els despatxos amb un número, aquests es podrien repetir per cada planta.
> ![Exemple entitat feble 2](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/Entitat%20feble%20exemple%202.PNG)  

## RELACIONS RECURSIVES, REFLEXIVES O UNÀRIES

Existeix una relació entre instàncies d’un determinat conjunt d’entitats i altres ocurrències del mateix conjunt. 

>Exemple: 
> + Hi ha empleats que supervisen la feina d’altres empleats (encarregats, directors, caps d’àrea, etc).  
> + Òbviament no tots els empleats són supervisors.  
> + Hi ha empleats que no tenen supervisor, com a mínim el Gerent.   
> ![Exemple entitat unària](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/Relaci%C3%B3%20un%C3%A0ria%20exemple.PNG)   

## RELACIONS N-ÀRIES

Hi ha relacions on intervenen més de dos entitats: tres, quatre… (A la pràctica solen ser com a màxim ternàries).
Poden ser de tipus 1:1:1, 1:1:N, 1:N:M, N:M:P

>Exemple:
> + Considerem diferents proveïdors que subministren components per a un projecte. Cada component només és subministrat per un proveïdor.   
> + Obtenim la relació “subministrar” (per exemple, amb un atribut de relació: quantitat)   
> + Relaciona els proveïdors (atributs: número de proveïdor, etc.) que subministren components (atribut: número de component, etc.) per un projecte (atribut: número del projecte, etc.)   
> + És una relació ternària ja que intervenen tres tipus d’entitats.   
> ![Relació n-aria exemple](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/Relacio%20ternaria%20exemple.PNG)    

## MODEL ER ESTÈS

>[!Note]  
> Problemàtica:  
> + Què fem quan hi ha entitats amb alguns atributs comuns i altres específics per cada entitat?   
> + Exemple: en una empresa tenim diferents tipus de treballadors dels que ens interessa identificar algunes característiques:   
>   + Camioners; tipus de carnet; relacionat amb camions.   
>   + Tècnics: carrera i formació; relacionat amb projectes.   
>   + Tots ells comparteixen atributs d’empleats (DNI, nom, telèfon, etc.)   

>[!Note]   
> Solució:   
> + Emprar els conceptes de generalització / especialització.   

+ Anomenarem **superclasse** a l'entitat vàlida per tots els exemplars. Conté els atributs comuns a tots els exemplars de l’entitat.  

+ Anomenarem **subclasse** a les entitats especialitzades. Conté els atributs propis de cada especialització.  
 
> Exemple:   
> ![Model ER estès](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/Model%20ER%20est%C3%A8s.PNG)    

### MODEL ER-ESTÈS GENERALITZACIÓ

+ També anomenat top-down; primer s’identifica la superclasse i posteriorment es troben les subclasses.

### MODEL ER-ESTÈS ESPECIALITZACIÓ

+ També anomenat bottom-up; primer s’observen les subclasses i llavors la superclasse.

### MODEL ER-ESTÈS (DISJUNT/SOLAPAT - PARTICIPACIÓ PARCIAL/TOTAL)

Direm que la generalització/especialització pot ser **Disjunta (D)** quan un exemplar només pot aparèixer en una subclasse, i **Solapada (S)** quan un exemplar pot aparèixer en vàries subclasses.   

Direm que la generalització/especialització té participació **Total (T)** si qualsevol exemplar de la superclasse ha de pertànyer a una	subclasse i **Parcial (P)** si no és necessari algun exemplar de la superclasse aparegui en una subclasse. 

> Exemple, model estès Disjunt amb participació Total.
> Haurem de considerar disjuntes les subclasses de PERSONA si els reglaments de funcionament del centre no permeten que cap professor s’hi matriculi com a alumne, simultàniament amb l’exercici de la seva tasca docent. Al mateix temps, les considerarem totals si la nostra BD registra exclusivament les dades de professors i d’alumnes, sense ocupar-se d’altres categories de persones (com podria ser el personal administratiu, de manteniment, de neteja, etc.).   
![Model estes DT](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/Model%20ER%20DT.png)    

> Exemple, model estès Solapat amb participació Parcial.
> Haurem de considerar solapades les subclasses de PROFESSOR si volem reflectir el fet que alguns professors, tot i exercir com a tals amb una especialitat concreta en un curs acadèmic, poden tenir altres especialitats. Per tant, un professor podrà ser simultàniament INFORMATIC i ADMINISTRATIU. D’altra banda, les considerarem parcials perquè al nostre institut hi podrà haver, amb tota seguretat, professors d’altres especialitats (com ara electròniques, comercials, etc.), que no seran ni informàtics ni administratius.   
![Model estès SP](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/Model%20ER%20SP.png)   

### MODEL ER-ESTÈS EXEMPLE   

> Una empresa dedicada a la venda de vehicles, necessita organitzar les dades de la següent manera:   
> + Tenim una sèrie de vehicles dels que volem guardar un número de  bastidor i un preu.    
> + Cada	vehicle	ve d’un	fabricant del que es guardaran les dades principals.    
> + Un fabricant pot fabricar molts vehicles.   
> + Els vehicles poden ser de varis tipus: motos, cotxes o camions.   
> + Dels camions ens interessa guardar també el tonatge i	el número d’eixos.    
> + Dels cotxes volem tenir el número de portes i el número de places.    
> + De les motos volem guardar la cilindrada.    
> + Algunes motos porten assignat un sidecar. Si en tenen, volem guardar el color, la mida, el  costat al que s’enganxa i el número de rodes. No es té mai un sidecar sense ser assignat a una motocicleta. 

![Model ER estès exemple](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/Model%20ER%20est%C3%A8s%20exemple.PNG)    
  
## NORMALITZACIÓ

El disseny d’una base de dades pot ser una tasca molt complexa. Hi ha diferents metodologies que permeten abordar el problema de trobar l’esquema relacional que representi millor la realitat que es vol modelitzar.   

Coneixem el model ER i el procés de traducció a un model relacional. Si es segueix aquesta metodologia el model final serà el correcte. Però no sempre serà així ja que a vegades hi ha dissenyadors que no voldran perdre el temps en un model ER o perquè s’ha hagut de modificar la base de dades per noves funcionalitats.   

Situacions derivades de mals dissenys:   

+ Repetició de la informació.    
+ Impossibilitat de representar certa informació.   

Situacions derivades de bons dissenys:

+ Emmagatzemar tota la informació necessària amb el mínim d’informació redundant.   
+ Millorar la consultabilitat de les dades.   
+ Minimitzar els problemes d’actualització.   

La teoria de la **normalització** és un mètode que permet assegurar si un disseny relacional (tant si prové de la traducció d’un diagrama ER com si
s’ha efectuat directament en el model relacional) és més o menys correcte.  

La teoria de la normalització defineix les formes normals com a indicadors per avaluar el grau de normalitat de les relacions, i es diu que una relació està en una forma normal determinada quan satisfà un conjunt determinat de condicions.   

### GRAUS DE NORMALITZACIÓ

Hi ha diferents graus de normalitat i, per tant, de formes normals, les quals compleixen la relació d’inclusió, a mesura que augmenta el nivell de
la forma normal, la relació ha de complir un conjunt de condicions més restrictiu i, per tant, continua verificant les condicions de les formes normals de nivell inferior.

![Diagrama formes normals](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/Diagrama%20Formes%20Normals.png) 

En aquest curs veurem fins a la 3<sup>a</sup> forma normal.

### 1FN - PRIMERA FORMA NORMAL   

Una relació està en primera forma normal (1FN) **si tots els atributs són atòmics**. 
> [!Note]
> Un atribut és atòmic si els elements del domini son simples e indivisibles. 

> [!Important]  
> El procés que s’ha de seguir per assolir una 1FN és afegir tantes files com sigui necessari per a cadascun dels diferents valors del camp o camps que
tinguin valors no atòmics.  

> Exemple:  
> Relació amb atributs multivalor, no està en 1FN.  
> ![Exemple 1FNa](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/1FN%20Exemple%201.PNG)   
> 
> Relació actualitzada a 1FN   
> ![Exempel 1FNb](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/1FN%20Exemple%202.PNG)   

### 2FN - SEGONA FORMA NORMAL   

Una relació està en segona forma normal (2FN) **si està en 1FN i tot atribut que no pertany a la clau té dependència funcional total de la clau**. És a dir, tots els atributs que no son clau principal han de dependre únicament de la clau principal.   

>[!Note]   
> Una dependencia funcional 𝑥→𝑦 és completament funcional si en eliminar els atributs A de X significa que la dependencia no es mantinguda, això és que:   
![image](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/assets/113371303/791efc2a-cd14-4ceb-8ded-81e5967980a2)  

> [!Important]  
> El procés que s’ha de seguir per assolir una 2FN és dividir la relació (conservant la informació i les dependències) en tantes relacions com sigui
necessari de manera que cada relació verifiqui que els seus atributs no-clau tenen dependència funcional total de la clau.

> Exemple:  
> Relació anterior en 1FN:  
> ![Exemple 1FNb](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/1FN%20Exemple%202.PNG)   
> Relacions obtingudes en el procés de normalitzar a 2FN:
> ![Exemple 2FNa](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/2FN%20Exemple%201.PNG)  
>   
> ![Exemple 2FNb](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/2FN%20Exemple%202.PNG)  
>  
> ![Exemple 2FNc](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/2FN%20Exemple%203.PNG)   

### 3FN - TERCERA FORMA NORMAL

Una relació està en tercera forma normal (3FN) **si està en 2FN i cap atribut que no pertany a la clau depèn transitivament de la clau**. 

> [!Note]
> Una dependencia funcional X → Y en un esquema de relació R és una dependencia transitiva si existeix un conjunt d'atributs Z que no és un subconjunt d'alguna clau de R, on es manté X → Z i Z → Y.

> [!Important]
> El procés que s’ha de seguir per assolir una 3FN és dividir la relació (conservant la informació i les dependències) en noves relacions més simples, de manera que cada relació verifiqui que cap dels seus atributs no clau depèn transitivament de la clau.

> Exemple:   
> Analitzem la relació Comanda de l'exemple anterior, està en 2FN però conté el país del proveïdor PaisProv, aquest atribut depèn transitivament de Num a través de NomProv, per tant no està en 3FN.   
> Així doncs per passar a 3FN dividirem la relació creant noves relacions de manera que en cada una d'elles cap atribut no clau depengui transitivament de la clau.    
> Aquestes serien les relacions obtingudes en 3FN:   
> ![Exemple 3FN](https://github.com/aprat50/DAM1-0484-BASES-DE-DADES/blob/master/RA6%20Model%20entitat-relaci%C3%B3%20i%20normalitzaci%C3%B3/Recursos/3FN%20Exemple.PNG) 

## DESNORMALITZACIÓ

La desnormalització és pot definir com la introducció de redundàncies de forma controlada en una bases de dades, per tal de fer més eficients alguns
processos que, altrament, farien que globalment el rendiment del sistema resultés poc òptim.

El que hem vist de disseny de bases de dades és des d’un punt de vista acadèmic. Moltes vegades haurem de “renunciar” a un disseny normalitzat per millorar rendiments o per complir requisits legals. 




  
















