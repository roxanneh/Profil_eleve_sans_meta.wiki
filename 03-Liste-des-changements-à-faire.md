Suivant est la liste des changements que vous devriez faire afin que le rapport puisse fonctionner à son plein potentiel pour vous et vos besoins.

* Le path pour le logo de votre conseil.  
    * **Pour le modifier:** sélectionnez l'image en haut à gauche sur la page du rapport principal. Dans les `Propriétés`, naviguez vers l'onglet `Image` et changez l'`Expression` qui s'y trouve. 

* Le path pour les photos des élèves.
    * **Pour le modifier:** sélectionnez l'image en haut à droite sur la page du rapport principal. Dans les `Propriétés`, naviguez vers l'onglet `Image` et changez l'`Expression` qui s'y trouve.

* Plusieurs queries élémentaires ont une clause `where sr.school_code not in ('ESA', 'ESF' 'ESE')`. Il s'agit de changer cette clause pour qu'elle convient aux codes de vos écoles secondaires. 


>À noter que les paths doivent inclure un escape character ('\') pour chaque backslash que vous avez dans votre path. Par exemple `\\serveurTest\Images\logos` deviendra `\\\\serveurTest\\Images\\logos`. À votre discrétion,  vous pouvez optez d'utiliser des forward slashs au lieu `//sreveurTest/Images/logos`.