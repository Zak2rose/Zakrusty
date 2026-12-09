# Cours Rust — fil rouge : traitement de données

Cours d'apprentissage de Rust, orienté traitement de données (fichiers, CSV, logs,
conversions de mesures — dans l'esprit de ce qu'on fait avec Pandas ou MATLAB),
conçu pour quelqu'un venant de Python (8 ans), Java (3 ans) et MATLAB (4 ans).

## Environnement

- Éditeur : Visual Studio Code
- Extensions recommandées : `rust-lang.rust-analyzer` (obligatoire),
  `vadimcn.vscode-lldb` (débogueur), `tamasfe.even-better-toml` (fichiers TOML)
- Toolchain : via [rustup](https://rustup.rs) (`rustup update` pour mettre à jour)

## Les chapitres

| Chapitre | Contenu |
|---|---|
| 00 | Vocabulaire de base, mots-clés, rappels de syntaxe |
| 01 | Ownership, borrowing, références — le cœur de Rust |
| 02 | Types composés : struct, enum, Option, Result, pattern matching |
| 03 | Collections (Vec, HashMap, String) et itérateurs |
| 04 | Traits, génériques, lifetimes |
| 05 | Gestion d'erreurs idiomatic, modules, organisation d'un projet |
| 06 | Lecture/écriture de fichiers, CSV, serde — brique du projet final |
| +  | Projet final de traitement de données (défini ensemble) |

## Comment travailler chaque chapitre

1. Lire le chapitre (`.md`).
2. Créer un projet d'exercice : `cargo new exercices-ch00`.
3. Faire les exercices dans `src/main.rs`.
4. Vérifier en continu : `cargo run`, `cargo test`, `cargo clippy`.
5. Les solutions sont dans `solutions/` — ne les ouvre qu'après avoir essayé.

## Le projet final (idées en vrac, à affiner ensemble)

Piste principale — une boîte à outils de traitement de données en CLI, par exemple :

- charger un CSV de mesures de capteurs (avec valeurs manquantes, formats mixtes),
- filtrer / agréger / convertir les colonnes (moyennes glissantes, unités, timestamps),
- exporter le résultat (CSV, JSON),
- avec tests sur des jeux de données réalistes.

Ce projet fera naturellement toucher : ownership, traits, itérateurs, gestion
d'erreurs, modules, `serde`, et un peu de performance (éviter les allocations).
