---
title: "Atelier - Scripts Bash 3"
description: "Trois exercices de script Bash sur les fonctions : addition, soustraction et menu de calcul"
show_toc: true
---

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "Atelier - Scripts Bash 2"](https://simplonco.github.io/infra-atelier-scripts-bash-2/)

## Exercice 1 - Fonction addition

### Objectif du script

Avoir un script Bash qui fait la somme de 2 nombres et qui affiche le résultat.

### Contraintes

- Les 2 nombres sont donnés en argument du script
- On test en début de script si les 2 arguments sont bien présent. Si ce n'est pas le cas on affiche :

```
Il manque des nombres !
```

- Dans le script ces 2 nombres sont stockés dans les variables `nombre1` et `nombre2`
- Une fonction `addition` est créée et utilisée
- L'affichage de sortie est :

```
Résultat : <Somme des 2 nombres>
```

### Aide

Les 2 variables qui contiennent la valeur des 2 nombres sont passées en argument de la fonction.  
Par exemple, pour la fonction `fonction1` les arguments `$arg1` et `$arg2` sont passés de la manière suivante : `fonction1 $arg1 $arg2`

## Exercice 2 - Fonction soustraction

### Objectif du script

Avoir un script Bash qui fait la soustraction de 2 nombres et qui affiche le résultat.

### Contraintes

- Les 2 nombres sont donnés en argument du script
- On test en début de script si les 2 arguments sont bien présent. Si ce n'est pas le cas on affiche :

```
Il manque des nombres !
```

- Dans le script ces 2 nombres sont stockés dans les variables `nombre1` et `nombre2`
- Une fonction `soustraction` est créée et utilisée

Si le résultat de la soustraction est supérieur ou égal à 0 on affiche :

```
Résultat : <Soustraction des 2 nombres>
```

Si le résultat est inférieur à 0, on affiche _en plus_ le message suivant :

```
Warning : Résultat inférieur à 0
```

### Aide

Les 2 variables qui contiennent la valeur des 2 nombres sont passées en argument de la fonction.  
Par exemple, pour la fonction `fonction2` les arguments `$arg1` et `$arg2` sont passés de la manière suivante : `fonction2 $arg1 $arg2`

## Exercice 3 - Menu de calcul

### Objectif du script

Avoir un script Bash qui affiche un menu de calcul et ensuite le résultat.

### Contraintes

- Le script est exécuté avec 3 arguments :
  - Le premier argument est le symbole `+` ou `-`
  - Les 2 arguments suivants sont 2 nombres
- On test en début de script si les 3 arguments sont bien présent. Si ce n'est pas le cas on affiche :

```
Il manque des nombres !
```

- 2 fonctions **addition** et **soustraction** sont utilisées.

**Fonction addition**  
Si le premier argument est `+`, les 2 nombres sont passés en paramètre d’une fonction `addition` qui fait la somme des 2 nombres.  
L'affichage de sortie est :

```
Résultat : <Somme des 2 nombres>
```

**Fonction soustraction** :  
Si le premier argument est `-`, les 2 nombres sont envoyés dans une fonction `soustraction` qui fait la soustraction des 2 nombres.  
Si le résultat de la soustraction est supérieur ou égal à 0 on affiche :

```
Résultat : <Soustraction des 2 nombres>
```

Si le résultat est inférieur à 0, on affiche _en plus_ le message suivant :

```
Warning : Résultat inférieur à 0
```

### Aide

Reprendre les 2 fonctions créées précédemment.
