# Requisits funcionals de Conduit https://realworld.app.is/
Autor/a: Daniel Carballido\
Grup: Marc Flores i Eric Lago\
Data: 09/12/2026
## 1. Perfils d'usuari

### Visitant:
- Podem llegir els articles publicats pels usuaris.
- No podem donar likes, comentar ni escriure res. Quan ho intentem, ens demana iniciar sessió.
- Podem veure un llistat de tots els articles publicats per un usuari.
- També podem veure els articles que un usuari té als seus favorits.

### Usuari registrat:
- El registre és ràpid i no demana cap verificació. Només cal introduir un correu electrònic, un nom d'usuari i una contrasenya.
- El correu electrònic pot ser inventat i funciona igualment.
- Per tancar la sessió cal anar a *Settings*. Per iniciar-la, cal introduir el correu electrònic i la contrasenya.
- En editar el perfil, podem canviar la contrasenya, el correu electrònic i el nom d'usuari.
- També podem afegir una petita descripció personal i una foto de perfil. Aquesta última s'ha d'afegir mitjançant l'URL de la imatge.
- Podem comentar articles, donar likes i seguir altres usuaris.
- Per filtrar els articles per etiquetes, podem fer clic en qualsevol dels *Popular Tags* i només ens apareixeran els articles que tinguin aquella etiqueta.

### Autor:
- En crear un article, podem afegir-hi un títol, un petit resum del contingut, el text de l'article (en Markdown) i les etiquetes que volem que tingui.
- En editar un article, tornen a aparèixer els mateixos camps i podem modificar-ne qualsevol.
- Un cop creat l'article, podem escriure un comentari i enviar-lo. Aquest apareixerà a la part inferior de l'article.
- Podem esborrar els nostres comentaris fent clic a la icona de la paperera que hi ha a la part inferior dreta del comentari.
- No he trobat cap manera d'esborrar els comentaris d'altres usuaris; només podem eliminar els nostres.
- Podem esborrar un article creat per nosaltres fent clic al botó *Delete Article*.

## 2. Històries d'usuari

### Rol visitant

**Acció:** Puc llegir articles publicats per altres usuaris.\
**Història d'Usuari:** Com a usuari visitant vull poder llegir articles que hagin escrit altres usuaris registrats.

**Acció:** No puc posar Like als articles, em redirigeix a la pàgina de Login.\
**Història d'Usuari:** Com a usuari visitant vull poder veure el nombre de Likes d'un article, però no poder donar Like i que, en intentar-ho, em redirigeixi a la pàgina d'iniciar sessió.

**Acció:** No puc comentar articles, em demana iniciar sessió.\
**Història d'Usuari:** Com a usuari visitant vull poder llegir els comentaris dels articles, però no poder escriure'n de nous sense iniciar sessió.

**Acció:** Puc veure tots els articles publicats per un usuari.\
**Història d'Usuari:** Com a usuari visitant vull poder consultar el llistat de tots els articles que ha publicat un usuari.

**Acció:** Puc veure els articles que un usuari té als seus favorits.\
**Història d'Usuari:** Com a usuari visitant vull poder consultar els articles que un altre usuari ha afegit als seus favorits.

### Rol registrat

**Acció:** Puc registrar-me introduint un correu electrònic, un nom d'usuari i una contrasenya, sense necessitat de verificar el correu.\
**Història d'Usuari:** Com a usuari visitant vull poder crear un compte de manera ràpida i senzilla introduint les meves dades personals.

**Acció:** Puc iniciar sessió introduint el meu correu electrònic i la contrasenya.\
**Història d'Usuari:** Com a usuari registrat vull poder iniciar sessió amb les meves credencials per accedir a les funcionalitats reservades als usuaris registrats.

**Acció:** Puc tancar la sessió des de l'apartat Settings.\
**Història d'Usuari:** Com a usuari registrat vull poder tancar la sessió des de l'apartat de configuració del meu compte.

**Acció:** Puc editar el meu perfil i modificar la contrasenya, el correu electrònic i el nom d'usuari.\
**Història d'Usuari:** Com a usuari registrat vull poder modificar les meves dades personals i les credencials del meu compte.

**Acció:** Puc afegir una descripció personal al meu perfil.\
**Història d'Usuari:** Com a usuari registrat vull poder afegir una petita descripció personal al meu perfil perquè altres usuaris puguin conèixer-me millor.

**Acció:** Puc afegir una foto de perfil mitjançant l'URL d'una imatge.\
**Història d'Usuari:** Com a usuari registrat vull poder afegir una imatge al meu perfil introduint-ne l'adreça URL.

**Acció:** Puc comentar els articles d'altres usuaris.\
**Història d'Usuari:** Com a usuari registrat vull poder escriure i publicar comentaris als articles per expressar la meva opinió.

**Acció:** Puc donar Like als articles.\
**Història d'Usuari:** Com a usuari registrat vull poder donar Like als articles que m'agradin per mostrar el meu interès.

**Acció:** Puc seguir altres usuaris.\
**Història d'Usuari:** Com a usuari registrat vull poder seguir altres usuaris per estar al corrent de la seva activitat i dels seus articles.

**Acció:** Puc filtrar els articles fent clic a qualsevol dels Popular Tags.\
**Història d'Usuari:** Com a usuari registrat vull poder filtrar els articles per etiquetes per trobar més fàcilment els continguts que m'interessen.

**Acció:** Puc consultar un feed personal amb els articles publicats pels usuaris que segueixo.\
**Història d'Usuari:** Com a usuari registrat vull poder veure en un feed personal els articles publicats pels usuaris que segueixo per estar al corrent de les seves publicacions i trobar fàcilment els continguts que m'interessen.

### Rol Autor

**Acció:** Puc crear un article introduint un títol, un resum, el contingut en Markdown i les etiquetes.\
**Història d'Usuari:** Com a usuari registrat vull poder crear i publicar articles introduint-ne el títol, una breu descripció, el contingut i les etiquetes corresponents.

**Acció:** Puc editar els meus articles modificant el títol, el resum, el contingut i les etiquetes.\
**Història d'Usuari:** Com a autor vull poder editar els articles que he publicat per modificar-ne o actualitzar-ne el contingut quan sigui necessari.

**Acció:** Puc escriure i enviar comentaris als meus articles.\
**Història d'Usuari:** Com a autor vull poder comentar els meus propis articles i publicar aquests comentaris perquè apareguin a la part inferior de l'article.

**Acció:** Puc esborrar els meus propis comentaris fent clic a la icona de la paperera.\
**Història d'Usuari:** Com a autor vull poder eliminar els comentaris que he escrit als articles fent clic a la icona de la paperera.

**Acció:** No puc esborrar els comentaris escrits per altres usuaris.\
**Història d'Usuari:** Com a autor vull que els comentaris d'altres usuaris no es puguin eliminar des del meu compte, ja que només puc esborrar els comentaris que he escrit jo mateix.

**Acció:** Puc esborrar un article creat per mi fent clic al botó Delete Article.\
**Història d'Usuari:** Com a autor vull poder eliminar els articles que he publicat mitjançant el botó Delete Article.

## 3. Criteris d'acceptació
## 4. Prioritats
## 5. Contrast amb l'especificació oficial
