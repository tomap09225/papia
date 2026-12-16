# Réseaux de neurones
![](../img/cerveau.jpg)

Un petit asssortiment d'articles sur les réseaux de neurones (lecture progressive)

- *www.iso.org/fr/intelligence-artificielle/reseaux-neurones*
  Intelligence artificielle : une technologie en pleine évolution
  Une présentation des **réseaux de neurones**
  assez complète, sans trop rentrer dans les détails techniques

- *www.learningrobots.ai/blog/les-reseaux-de-neurones-en-intelligence-artificielle-comment-ca-fonctionne*
  Les réseaux de neurones : comment ça fonctionne ?
  plus synthétique, mais aussi plus précis sur des définitions techniques

- *www.math.univ-toulouse.fr/~besse/Wikistat/pdf/st-m-app-rn.pdf*
  Wikistat : Réseaux de neurones
  Cours (9 pages), pour creuser un peu plus

- *https://fr.wikipedia.org/wiki/Réseau_de_neurones_artificiels*
  Tour d'horizon assez complet (c'est Wikipédia !)

## Les technologies du deep learning
### Cuda

CUDA (*Compute Unified Device Architecture*) est une plate-forme de calcul parallèle et un modèle de programmation développés par NVIDIA depuis 2007 pour ses cartes graphiques (GPU) GeForce 8.
Un GPU moderne embarque plusieurs milliers de cœurs conçus pour exécuter des opérations simultanément. Cette architecture est parfaitement adaptée aux opérations matricielles qui constituent l'essentiel des calculs en deep learning.

Concrètement, CUDA permet :
. de paralléliser massivement les calculs,
. d'accéder directement à la mémoire GPU (VRAM),
. d'utiliser des bibliothèques optimisées : *cuBLAS* pour l'algèbre linéaire, ou *cuDNN* pour les réseaux de neurones.
- *https://blent.ai/blog/a/cuda-tout-savoir*
- *https://www.lenovo.com/fr/fr/glossary/what-is-the-cuba-toolkit/*
- *https://fr.wikipedia.org/wiki/Compute_Unified_Device_Architecture*

### cuDNN
cuDNN est la bibliothèque d'apprentissage profond de NVIDIA.
PyTorch et TensorFlow s'appuient sur elle pour accélérer les convolutions et les autres briques des réseaux neuronaux.
- *https://developer.nvidia.com/cuda/cuda-x-libraries/cudnn*

### PyTorch
PyTorch est une bibliothèque logicielle d'apprentissage automatique développée en Python et qui s'appuie sur la bibliothèque de machine learning (ML) Torch développée par Meta.

PyTorch permet notamment de manipuler des tenseurs (tableaux multidimensionnels, supports de graphes et de réseaux) qui peuvent être supportés par des GPU sous plateforme CUDA-cuDNN, et exploiter ainsi pleinement le parallélisme offert par les GPU.

Ce framework PyTorch est aujourd’hui open source. Il est gouverné par la PyTorch Foundation.
Il est utilisé par les plus grandes entreprises comme Meta, IBM et Tesla. 
- *https://www.nexa.fr/blog/pytorch-tout-savoir-sur-ce-logiciel-open-source*
- *https://www.ibm.com/fr-fr/think/topics/pytorch*
- *https://fr.wikipedia.org/wiki/PyTorch*

### TensorFlow

TensorFlow est un autre framework de Deep Learning, très utilisé par les développeurs.
Il a été créé par Google et est devenu open source en 2015.
Il possède de nombreuses fonctionnalités.
Il repose sur l’utilisation de tenseurs et de différents modes d’exécution dans lesquels des opérations mathématiques sont effectuées.
- *https://www.tensorflow.org/learn?hl=fr*
- *https://www.ionos.fr/digitalguide/sites-internet/developpement-web/tensorflow/*
- *https://fr.wikipedia.org/wiki/TensorFlow*

&nbsp;
<div style="
  background-color: #eef3f8;
  color: #062;
  padding: 10px 15px;
  font-size: 12px;
  line-height: 1.1;
">
    Manuel Samualides, Paul Bourret & co (CERT-DTIM) ont travaillé sur les réseaux de neurones à partir de <b>1988</b>.
</div>
