# Murder Mystery SQL - Rapport Thomas Andreck

## Initialisation
On commence avec comme unique information que le meurtre a eu lieu à SQL City et aux alentours du 15 Janvier 2018.

On peut donc commencer par se rendre dans la table **crime_scene_report**, qui recense tous les crimes et délits commis, avec le lieu, la date et le type de crime.

On cherche un meurtre à SQL City, on fait donc la requête suivante:
```SQL
SELECT * FROM crime_scene_report
WHERE type = 'murder'
AND city = 'SQL City';
```

On obtient alors 3 meurtres: 2 ayant eu lieu le 15 Février 2018 et un ayant eu lieu le 15 Janvier 2018.

|Date|Type|Description|City
--|--|--|--
20180215|murder|REDACTED REDACTED REDACTED|SQL City
20180215|murder|Someone killed the guard! He took an arrow to the knee!|SQL City
20180115|murder|Security footage shows that there were 2 witnesses. The first witness lives at the last house on "Northwestern Dr". The second witness, named Annabel, lives somewhere on "Franklin Ave".|SQL City

On a donc notre meurtre: celui du 15 Janvier 2018. (les 2 autres sont trop loin pour être considérés comme aux alentours du 15 Janvier)
La description du meurtre nous donne l'adresse de 2 témoins: l'un habitant dans la dernière maison de la rue **"Northwestern Dr"** et l'autre à **"Franklin Ave"**.

## Recherche des témoins
On remarque que la table **person** comporte une colonne **address_street_name** et une colonne **address_number**.
On peut donc utiliser cette colonne pour retrouver l'identité des 2 témoins.

Dans un premier temps, on cherche le témoin habitant dans la dernière maison de la rue Northwestern Dr.
Pour cela, on exécute la requête suivante qui nous permet d'obtenir toutes les maisons de la rue listées selon leur numéro dans l'ordre décroissant:
```SQL
SELECT * FROM person
WHERE address_street_name = 'Northwestern Dr'
ORDER BY address_number DESC;
```
La requête nous renvoie alors plusieurs dizaines de maisons, toutes situées dans la rue Northwestern Dr. Grâce au order by, le premier élément renvoyé correspond à la dernière maison de la rue, la numéro 4919. On obtient alors l'identité du témoin: Morty Schapiro.

ID | Nom | ID de Permis | Numéro d'adresse | Nom de rue | ssn
--|--|--|--|--|--
14887 | Morty Schapiro | 118009 | 4919 | Northwestern Dr |111564949

Pour le deuxième témoin, le processus est similaire, à la seule différence qu'au lieu d'avoir une info sur son numéro de maison, on connait son prénom: Annabel.
La table **person** comporte également une colonne **name**. On utilisera donc "name LIKE" afin de sélectionner uniquement les personnes ayant le prénom recherché.
(j'utilise un LIKE et pas un = car la colonne renvoie prénom + nom de famille, or nous ne connaissons que le prénom).

```SQL
SELECT * FROM person
WHERE address_street_name = 'Franklin Ave'
AND name LIKE 'Annabel%';
```

ID | Nom | ID de Permis | Numéro d'adresse | Nom de rue | ssn
--|--|--|--|--|--
16371|Annabel Miller|490173|103|Franklin Ave|318771143

La requête ne renvoie qu'une seule personne donc pas de doute: Annabel Miller.

Nous avons donc toutes les infos sur nos 2 témoins: Morty Schapiro et Annabel Miller.

## Recherche et interprétation des témoignages
Maintenant que nous avons l'identité exacte et l'ID des 2 témoins, nous pouvons simplement retrouver leurs témoignages dans la table **interview** prévue à cet effet.
La table ne comporte que 2 colonnes: person_id et transcript.
Les requêtes sont très simples: nous chercons le transcript correspond à l'id du témoin. On répète donc la même commande 2 fois en changeant juste l'ID: dans un premier temps 14887 pour Morty Schapiro, puis 16371 pour Annabel Miller.
```SQL
SELECT transcript FROM interview
WHERE person_id = {id du témoin};
```

On obtient alors les 2 témoignages suivants:

**Morty Schapiro**: "I heard a gunshot and then saw a man run out. He had a "Get Fit Now Gym" bag. The membership number on the bag started with "48Z". Only gold members have those bags. The man got into a car with a plate that included "H42W"."

**Annabel Miller**: "I saw the murder happen, and I recognized the killer from my gym when I was working out last week on January the 9th."

On peut déjà souligner que les 2 témoignages sont cohérents, car ils mentionnent tous les 2 une personne allant à la salle de sport.
Je décide de d'abord partir du témoignage de Morty Schapiro.

Il indique que le numéro sur le sac du suspect commençait par "48Z". Lorsque l'on regarde dans la table **get_fit_now_member**, on remarque que la colonne id semble suivre le même format (NL318, AOE21, etc).
Ma première idée est donc de chercher dans cette table les id qui commençent par 48Z avec la requête suivante:
```SQL
SELECT * FROM get_fit_now_member
WHERE id LIKE '48Z%';
```

On obtient 3 personnes:
ID|person_id|Nom|Date d'inscription|Abonnement
--|--|--|--|--
48Z38|49550|Tomas Baisley|20170203|silver
48Z7A|28819|Joe Germuska|20160305|gold
48Z55|67318|Jeremy Bowers|20160101|gold

Cependant le témoignage de Morty nous disait également que le suspect avait un abonnement gold (en raison de son sac), on peut donc éliminer Tomas Baisley qui a un abonnement silver.

Cela nous laisse avec 2 suspects: Joe Germuska et Jeremy Bowers.

A partir de là, une piste permet de les départager: chercher lequel des 2 était présent à la salle le 9 Janvier, en rapport avec le témoignage d'Annabel.

## Trouver l'identité du tueur
Grâce à la requête précédente, on connait les noms complet des 2 suspects ainsi que leur person_id et leur id de membre à la salle de sport. Cette dernière valeur va nous être utile.

La table **get_fit_now_check_in** nous permet de consulter quand est-ce que les membres se sont rendus à la salle de sport pour la dernière fois en fonction de leur ID de membre. On essaie donc pour les 2 suspects avec cette requête:
```SQL
SELECT * FROM get_fit_now_check_in
WHERE membership_id = {id};
```
Member ID | Date de visite | Heure de "check in" | Heure de "check out"
--|--|--|--
48Z55|20180109|1530|1700
48Z7A|20180109|1600|1730



Pour les 2 suspects, nous obtenons la date du 9 Janvier 2018, ce qui correspond bien à la date indiquée par Annabel.. cependant cette piste ne nous permet donc pas de départager lequel est le véritable tueur.

Nous pouvons alors comparer leurs heures de visite avec celles d'Annabel pour savoir lequel des 2 était à la salle en même temps qu'elle.

Grâce à nos recherches précédentes nous savons déjà que l'id d'Annabel est 16371. Avec l'aide de la table **get_fit_now_member** nous retrouvons son id de membre avec une simple requête:
```SQL
SELECT * FROM get_fit_now_member
WHERE person_id = 16371;
``` 
ID|person_id|Nom|Date d'inscription|Abonnement
--|--|--|--|--
90081|16371|Annabel Miller|20160208|gold

On obtient le member_id 90081. On retourne alors dans la table **get_fit_now_check_in** pour trouver à quel moment Annabel se trouvait à la salle.

```SQL
SELECT * FROM get_fit_now_check_in
WHERE membership_id = 90081;
```
Member ID | Date de visite | Heure de "check in" | Heure de "check out"
--|--|--|--
90081|20180109|1600|1700

La requête renvoie 1600 - 1700, ce qui peut malheureusement correspondre aux 2 suspects (1600 - 1730 et 1530 - 1700). On conclut donc que les 2 suspects étaient tous les 2 à la salle en même temps qu'Annabel, le 9 Janvier 2018, et que son témoignage nous disant qu'elle a reconnu le tueur grâce à ça ne nous aide pas.

Il va donc falloir employer une autre méthode: le témoignage de Morty nous parlait de la plaque d'immatriculation du tueur, qui contenait "H42W".
Nous pouvons retrouver l'id du permis de conduire avec la table **person** des suspects car nous avons déjà leur person_id. Il suffit simplement de faire la requête:
```SQL
SELECT license_id FROM person
WHERE id = {id du suspect};
```

Nous obtenons les ID de permis suivant: 173289 pour Joe Germuska, et 423327 pour Jeremy Howers.

Nous pouvons maintenant utiliser la table **drivers_license** pour regarder la plaque d'immatriculation des 2 suspects, en utilisant la même requête suivante:
```SQL
SELECT plate_number FROM drivers_license
WHERE id = {id du permis}
```

Lorsque nous exécutons la requête avec l'ID du permis de Joe Germuska, rien n'est renvoyé: on peut supposer qu'il n'a pas de voiture.

En revanche, lorsque nous l'exécutons avec l'ID du permis de Jeremy Howers, nous obtenons la plaque "0H42W2", qui contient exactement ce que Morty avait dit.

On peut donc déterminer que le coupable du meurtre est Jeremy Howers !

## Le véritable coupable

Nous avons donc toutes les infos sur le tueur:
- Nom: Jeremy Howers
- ID: 67318
- Plaque d'immatriculation
- etc.

Cependant, l'enquête n'est pas finie. Effectivement, si on interroge le tueur dans la table interview (requête déjà utilisée précédemment), on obtient cette réponse: "I was hired by a woman with a lot of money. I don't know her name but I know she's around 5'5" (65") or 5'7" (67"). She has red hair and she drives a Tesla Model S. I know that she attended the SQL Symphony Concert 3 times in December 2017."

On apprend donc que Jeremy était simplement un tueur à gage, et pas le véritable cerveau derrière le meurtre. Nous allons donc maintenant chercher la véritable coupable.
Nous avons 5 indices: son genre, sa taille, ses cheveux, sa voiture et enfin le fait qu'elle a assisté au SQL Symphony Concert 3 fois en Décembre 2017.

On remarque que parmis les indices cités précédemment, 4 se retrouvent dans une table commune: la table **drivers_license** qui contient les colonnes gender, height, hair_color, et car_make/car_model.
Nous nous rendons donc dans cette table pour exécuter une requête qui correspond à toutes les infos données par Jeremy:

```SQL
SELECT * FROM drivers_license
WHERE gender = 'female'
AND height >= 65
AND height <= 67
AND hair_color = 'red'
AND car_make = 'Tesla'
AND car_model = 'Model S';
```

ID Permis|Age|Taille|Couleur des yeux|Couleur de cheveux|Genre|Plaque d'immatriculation|Voiture|Modèle
--|--|--|--|--|--|--|--|--
202298|68|66|green|red|female|500123|Tesla|Model S
291182|65|66|blue|red|female|08CM64|Tesla|Model S
918773|48|65|black|red|female|917UU3|Tesla|Model S


Cette requête nous permet de nous retrouver avec seulement 3 personnes ! Leurs ID de permis respectifs sont 202298, 291182, et 918773.
En réutilisant une requête déjà expliquée précédemment (dans la table **person**), on trouve que leurs person_id sont 99716, 90700 et 78881.

Nous avons donc maintenant besoin du dernier indice laissé par Jeremy: le fait qu'elle s'est rendue 3 fois au SQL Symphony Concert en Décembre 2017.

La table **facebook_event_checkin** nous permet justement de consulter les personnes qui se sont rendues à un certain événement.

Pour faire simple, on peut simplement tester les 3 id chacun leur tour jusqu'à tomber sur celle qui a assisté 3 fois au SQL Symphony concert.
On fait la requête suivante:

```SQL
SELECT * FROM facebook_event_checkin
WHERE person_id = {id};
```

Lorsque l'on exécute la requête avec les id 90700 et 78881, rien n'est renvoyé: cela signifie que ces 2 personnes n'ont assisté à aucun événement.
En revanche, lorsqu'on l'exécute avec l'id 99716, on obtient le résultat suivant:

person_id|event_id|Nom de l'événement|Date
--|--|--|--
99716|1143|SQL Symphony Concert|20171206
99716|1143|SQL Symphony Concert|20171212
99716|1143|SQL Symphony Concert|20171229
 
Signifiant que cette personne est bien allée 3 fois au concert, elle est donc notre coupable.

Ainsi, on peut en déduire que la coupable du meurtre qui a engagé le tueur à gage est la personne ayant l'id 99716. Grâce à la table **person**, on retrouve qu'il s'agit de **Miranda Priestly**.


## Version plus optimisée pour retrouver la coupable

La méthode employée précédemment peut être apparentée à de la force brute: tester tous les id jusqu'à trouver celui qui remplit la condition. Dans ce cas ça a fonctionné car il n'y avait que 3 suspects à départager, mais il est intéressant de trouver une requête qui permettrait de trouver la coupable directement.

Nous faisons donc une requête SQL qui gère tous les indices laissés par Jeremy en même temps, à l'aide de JOIN qui permet de vérifier les conditions dans plusieurs tables à la fois.

```SQL
SELECT person.* FROM person
JOIN facebook_event_checkin fb_event ON person.id = fb_event.person_id
JOIN drivers_license license ON person.license_id = license.id
WHERE gender = 'female'
AND height >= 65
AND height <= 67
AND hair_color = 'red'
AND car_make = 'Tesla'
AND car_model = 'Model S'
AND fb_event.event_name = 'SQL Symphony Concert'
AND fb_event.date BETWEEN 20171201 AND 20171231
GROUP BY person.id  
HAVING count(fb_event.event_id) = 3;
```

La requête utilise donc les tables **person**, **drivers_license** et **facebook_event_checkin** à l'aide de 2 JOIN.

Dans un premier temps elle vérifie que la personne remplit les conditions décrites par Jeremy (physique, voiture). Ensuite, elle vérifie que la personne s'est rendu au SQL Symphony Concert et qu'elle a assisté à un événement entre le 01/12/2017 et le 31/12/2017 (dates indiquées par Jeremy qui a dit que c'était pendant le mois de Décembre). Enfin, on utilise un GROUP BY pour obtenir la liste d'événements auxquels la personne a assisté, et ainsi vérifier qu'il y en a 3. 

Le seul moyen que toutes ces conditions soient vraies en même temps et que la requête renvoie une personne est donc que la personne en question soit une femme aux cheveux rouges, mesurant entre 5'5" et 5'7", conduisant une Tesla Model S et ayant assisté au SQL Symphony Concert 3 fois durant le mois de Décembre 2017. Ceci correspond à la description exacte de Miranda Priestly selon tous les indices qu'on a récupéré. 

Ainsi, lorsque l'on exécute la requête:
person_id|Nom|license_id|Numéro d'adresse|Rue|ssn
--|--|--|--|--|--
99716|Miranda Priestly|202298|1883|Golden Ave|987756388



### CONCLUSION : Le crime a été commi par Jeremy Howers mais commandité par Miranda Priestly.


