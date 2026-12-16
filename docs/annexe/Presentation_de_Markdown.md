# C'est quoi, Markdown ?

C'est du **texte brut** (donc lisible dans n'importe quel éditeur), mais avec des conventions de mise en forme très légères :

- `#` = titre, `##` = sous-titre
- `-` = puce, `1.` = liste numérotée
- `**gras**`, `*italique*`
- `` ``` `` ... `` ``` `` = bloc de code
- `|` = tableau

**L'intérêt :**  

le fichier reste lisible tel quel, mais un logiciel adapté **l'affiche mis en forme**  
(titres en grand, encadrés pour le code, vrais tableaux=.
&ndash;  
&nbsp;
## Comment sauvegarder et lire ?

**La sauvegarde :** exactement comme des fichiers `.txt`  
—> copier-coller, mais avec l'extension **`.md`** au lieu de `.txt`.  
*Exemple* : `mode-demploi-sauvegardes-iphone.md`.

**Pour le lire :**  

- **Sans rien installer** : ouvrez-le dans un éditeur de texte, c'est déjà lisible ;  

- **Pour la mise en forme** : un éditeur « Markdown aware » vous l'affiche en beau — comme les documents que je vous fournis dans le panneau.

**Sur Ubuntu, quelques logiciels gratuits :**  

- **Visionneurs rapides** : `gThumb`-style...  
plus précisément :  *`Gnome Text Editor`* ne le rend pas ; préférez :  

  - **Retext** (`sudo apt install retext`) — simple, francophone, avec aperçu ;  

  - **Ghostwriter** (`sudo apt install ghostwriter`) — très bon éditeur Markdown avec aperçu en direct ;    
  
  - **VS Codium** (`sudo apt install codium` ou via site) — éditeur généraliste avec aperçu Markdown (`Ctrl+Shift+V`) ;  
  
  - **Zettlr** ou **Obsidian** (téléchargement) — plus orientés gestion de notes.  
  -&nbsp;  

**Conversion vers PDF** :  
si vous voulez un PDF à partir du Markdown, le plus simple est **pandoc** :  
  &nbsp;&nbsp;&nbsp;&nbsp;*bash*  
  &nbsp;&nbsp;&nbsp;&nbsp;*sudo apt install pandoc*  
  &nbsp;&nbsp;&nbsp;&nbsp;*pandoc [Kit_IA_locale.md](https://hedgedoc.formationgeomatique.fr/M8QYaH_qSjGVK5ThcMu0zA) -o ~/Bureau/Kit_IA_locale.pd*
  

## Que choisir ?

Pour archiver les réponses de chatbots avec leurs blocs de code, Markdown est **plus adapté que .txt brut** :  
les commandes restent dans des blocs séparés, la structure est conservée.  

Pour rédiger des documents (comme des modes d'emploi), LaTeX offre un PDF soigné.  
&nbsp;  
**Conclusion :**  

le `.md` est le bon format de travail quotidien, le `.tex` pour le format d'impression.
