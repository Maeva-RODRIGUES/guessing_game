# guessing_game
 
![Rust](https://img.shields.io/badge/Rust-000000?style=flat&logo=rust&logoColor=white)
 
Mon premier programme en Rust : un jeu de devinette en ligne de commande, réalisé en suivant le [chapitre 2 du *Rust Book*](https://doc.rust-lang.org/book/ch02-00-guessing-game-tutorial.html).
 
Le programme tire un nombre secret entre 1 et 100, lit la proposition du joueur et indique si elle est trop petite, trop grande ou exacte.
 
## Ce que j'y ai appris
 
- Déclarer des variables immuables et mutables (`let`, `let mut`), et masquer une variable par une autre du même nom (*shadowing*)
- Lire une saisie au clavier avec `std::io`
- Convertir une chaîne en entier avec `parse()`, et typer explicitement le résultat (`u32`)
- Comparer deux valeurs avec `cmp` et traiter chaque cas avec `match` sur l'énumération `Ordering`
- Ajouter une dépendance externe (`rand`) avec Cargo
 
## Lancer le jeu
 
Prérequis : [Rust et Cargo](https://www.rust-lang.org/fr/tools/install).
 
```bash
git clone https://github.com/Maeva-RODRIGUES/guessing_game.git
cd guessing_game
cargo run
```
 
## État actuel et suites
 
Le jeu s'arrête après une seule proposition, et le nombre secret est encore affiché pour faciliter le développement. Prochaines étapes :
 
- [ ] Rejouer en boucle (`loop`) jusqu'à la bonne réponse
- [ ] Redemander un nombre au lieu de s'arrêter si la saisie est invalide (`match` sur le `Result` de `parse()`)
- [ ] Ne plus afficher le nombre secret
- [ ] Compter le nombre d'essais
 
