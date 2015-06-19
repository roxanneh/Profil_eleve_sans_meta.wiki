<p>Vous noterez sans doute que le nom du projet est "Profil_eleve_sans_meta_". La raison pour ceci est que les fichiers dans le dossier ".metadata" de votre JasperSoftWorkspace sont créés spécifiquement pour votre station et ils sont mis à jour avec des informations qui changent tout le temps. Ces fichiers ne sont pas essentiel dans le partage du projet. Dans cet intérêt, on vous demande de s'il vous plais suivre les instruction sur la page web du lien au bas de la page pour exclure les fichiers inclus dans le dossier ".metadata". Les informations nécessaires sont dans la sections "Explicit repository excludes". </p>
<p>Dans la même veine, le fichier ".project" ce met aussi à jour avec des informations qui sont spécifiques à votre station seulement. À cette effet, ajoutez aussi une exception pour ce fichier. </p>
<p>L'expression exacte à ajouter au fichier _.git/info/exclude_ est la suivante:</p>
`/JasperSoftWorkspace/.metadata/**`   
`/JasperSoftWorkspace/MyReports/.project`

<p>Finalement, si vous avez encore un fichier ".project" qui cherche à se synchroniser vers le projet, simplement rejetez ce changement dans le GUI GitHUB.</p>
[Instructions au sujet du Exclude file](https://help.github.com/articles/ignoring-files/#explicit-repository-excludes)