# 🔷 TypeScript Fundamentals - Vehicle & Car Implementation

## 📌 Description

Ce projet est un exercice pratique réalisé dans le cadre de l'apprentissage des fondamentaux de **TypeScript**.

L'objectif de ce checkpoint est de comprendre l'utilisation des **interfaces**, des **classes**, de l'implémentation (`implements`) et de la compilation TypeScript vers JavaScript.

Dans ce projet, une interface `Vehicle` est créée afin de définir la structure d'un véhicule, puis une classe `Car` implémente cette interface avec ses propres propriétés et méthodes.

---

## ✨ Fonctionnalités

Le projet permet de :

* 🚗 Définir une interface `Vehicle` contenant :

  * `make` : marque du véhicule (`string`)
  * `model` : modèle du véhicule (`string`)
  * `year` : année du véhicule (`number`)
  * `start()` : méthode retournant `void`

* 🏗️ Créer une classe `Car` qui implémente l'interface `Vehicle`.

* ⚙️ Initialiser un véhicule avec un constructeur.

* ▶️ Exécuter la méthode `start()` pour afficher un message dans la console.

* 🔄 Compiler le code TypeScript en JavaScript.

---

## 🛠️ Technologies utilisées

* TypeScript
* JavaScript
* Node.js
* TypeScript Compiler (`tsc`)

---

## 📁 Structure du projet

```text id="9k3tqf"
Checkpoint-TypeScript-Fundamentals/
│── src/
│   └── index.ts
│
│── dist/
│   └── index.js
│
│── tsconfig.json
│── package.json
└── README.md
```

---

## 🚀 Installation

### 1. Cloner le dépôt

```bash id="x2u7aq"
git clone https://github.com/Khalloufi992/Checkpoint-TypeScript-Fundamentals.git
```

### 2. Accéder au dossier du projet

```bash id="w4q0kc"
cd Checkpoint-TypeScript-Fundamentals
```

### 3. Installer les dépendances

```bash id="m1b6cw"
npm install
```

---

## ⚙️ Compilation TypeScript

Pour compiler le fichier TypeScript en JavaScript :

```bash id="j2w5xk"
tsc
```

Le compilateur génère ensuite le fichier JavaScript correspondant.

---

## ▶️ Exécution

Après compilation, exécuter le fichier JavaScript :

```bash id="r7f9qx"
node dist/index.js
```

Résultat attendu dans la console :

```text
Car engine started
```

---

## 📚 Concepts TypeScript utilisés

* Interfaces
* Classes
* `implements`
* Constructors
* Type annotations
* Methods
* Compilation TypeScript vers JavaScript
* Configuration avec `tsconfig.json`

---

## 🧩 Exemple de fonctionnement

### Interface Vehicle

Définit les règles qu'un véhicule doit respecter :

```typescript
interface Vehicle {
  make: string;
  model: string;
  year: number;
  start(): void;
}
```

### Classe Car

Implémente l'interface et fournit une fonctionnalité spécifique :

```typescript
class Car implements Vehicle {
  constructor(
    public make: string,
    public model: string,
    public year: number
  ) {}

  start(): void {
    console.log("Car engine started");
  }
}
```

---

## 🎯 Objectifs pédagogiques

Ce projet permet de comprendre :

* Comment définir des contrats avec les interfaces.
* Comment créer des classes en TypeScript.
* Comment garantir la structure des objets grâce au typage.
* Comment transformer du TypeScript en JavaScript exécutable.

---

## 👨‍💻 Auteur

**Anouar Khalloufi**

* GitHub : https://github.com/Khalloufi992
* Projet : https://github.com/Khalloufi992/Checkpoint-TypeScript-Fundamentals

---

## 📄 Licence

Ce projet a été réalisé dans un objectif d'apprentissage des bases de TypeScript.
