# IA Locale

## Définition

Faire tourner des modèles en local sur sa machine. (PC ou serveur)
- Avantages : 
    - eco-responsable
    - confidentialité / ne sort pas sur internet
- Inconvénients:
    - pas la puissance d'une IA d'un gros fournisseur
    - dépend de la machine qui héberge
- configuration matérielle :
    - llama cpp
    - ollama = interface
    - lm studio = interface 

&nbsp;  
## Rappels / Mes confs

### Ordi boulot P52-Lenovo
    - Intel Core i7-8850H CPU 2.60GHz 6 coeurs 12 proce...
    - RAM 64 GO - DDR4 - Vitesse 2667 MT/s
    - Carte graphique : nvidia quadro p3200 with max-q design 
        - Memory SIze : 6 Go
        - Memory Type : DDR5
        - Memory Bus : 192 bit
        - Bandwidth : 168.3 GB/s
        - vitesse : 1753 MHz
**[Guide d'utilisation du P52](https://download.lenovo.com/pccbbs/mobiles_pdf/p52_ug_fr.pdf) :**
{%pdf https://download.lenovo.com/pccbbs/mobiles_pdf/p52_ug_fr.pdf%}

&nbsp;  

## Ressources

### LM Studio

*https://llms.fr/local/lm-studio/*
LM Studio : Guide Complet pour Débutants

*https://quelllm.fr/guide/lm-studio-francais-guide-complet*
LM Studio en français : guide complet 2026

&nbsp;  

## Informations

### Les modèles à poids ouvert

- *www.lemondeinformatique.fr/donnees-ia/2026-05-22-les-modeles-ia-open-weight-gagnent-du-terrain*

- *https://fr.linkedin.com/pulse/open-weight-models-what-offer-demand-software-mind-zbbjf?tl=fr*

- *www.wildcodeschool.com/blog/open-source-vs-open-weight-quelles-différences*

### L'accélérateur - Kit IA locale

*https://lm.laccelerateuria.com/kit-ia-locale/bUsMBCGniPXbjaqNAT3rhE-D*  
- [x] Inscription  
- [x] Récupération des pdf

- la [vidéo](https://www.youtube.com/watch?v=MNFZoZUExSQ) très pédagogique (2h quand même) 

<iframe width="560" height="315" src="https://www.youtube.com/embed/MNFZoZUExSQ?si=Tyt3EzRHl_XghrXO" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

- Test sur mon instance Ollama locale ```bonjour``` !!!   

![](../img/test_Ollama.jpg)  

### Double Slash - Podcast de dévelloppeurs web

Des geeks qui vulgarisent assez bien !
- *https://double-slash.dev/*
Page principale

- *https://double-slash.dev/articles/ia-local/*
Article : Faire tourner une IA en local : outils, modèles et configuration matérielle
- *https://www.youtube.com/watch?v=bItXp5CWpjs*
Vidéo
<iframe width="560" height="315" src="https://www.youtube.com/embed/bItXp5CWpjs?si=TrV3e2fVvWR54lJT" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

:::info
**à explorer** : 
- canirun et llmfit (calibration de la machine hôte)
- bancher ollama avec vscodium 
:::

### Kiara - IA Locale
MOE ??
sceptique, vidéo générée par IA, mais ça à l'air crédible.
> L'idée est de pousser une carte graphique qui n'aurait que 8Go de VRAM ... idée à suivre en tout cas

<iframe width="560" height="315" src="https://www.youtube.com/embed/eYNdQTp2dPs?si=iWex3x1K93F7T2yv" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

### Tech_sama - Youtubeur - Vidéo de vulgarisation IA Locale

Beaucoup de choses déjà vues, mais il détaille bien les tailles de modèle ...
    - à creuser la notion de VRAM vs GPU
    - sur les modèles cf les notions de **vision, utiliser des outils externe et du raisonnement (intéressant pour faire du code)**
    - Options dévelloppeur de LLM studio
<iframe width="560" height="315" src="https://www.youtube.com/embed/FR_DUs_WNyQ?si=sVlUm96CTZwq55UG" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
