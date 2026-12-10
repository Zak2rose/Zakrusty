# Chapitre 0 — Vocabulaire de base, mots-clés et rappels de syntaxe

Objectif : à la fin de ce chapitre, tu dois pouvoir **lire** du Rust simple sans
être bloqué par le vocabulaire, et **écrire** un petit programme avec variables,
fonctions, boucles et `match`. On ne touche pas encore à l'ownership (chapitre 1),
mais on va déjà croiser son vocabulaire, parce qu'il est partout.

---

## 0.1 Le modèle mental Rust vs Python/Java

| Concept | Python / Java | Rust |
|---|---|---|
| Compilation | Interprété / bytecode JVM | Compilé natif, binaire autonome |
| Mémoire | Garbage collector | Gérée à la compilation (ownership) |
| Types | Dynamique (Python) / statique (Java) | Statique, **inférés** |
| Valeurs par défaut | `null` possible partout | Pas de `null` : `Option<T>` |
| Erreurs | Exceptions | Valeurs : `Result<T, E>` |
| Collections | Listes/dicts qui grossissent | `Vec<T>`, `HashMap<K, V>`, `String` |

Les trois idées à garder en tête dès maintenant :

1. **Tout est une expression ou une déclaration.** Un bloc `if`, un `{}`, une
   `match` peuvent *retourner une valeur* (comme le ternaire de Python, mais généralisé).
2. **Pas de `null`, pas d'exceptions.** L'absence est une valeur (`Option<T>`),
   l'erreur est une valeur (`Result<T, E>`).
3. **La mutabilité est explicite.** Une variable est immuable par défaut ;
   on écrit `mut` pour la rendre modifiable.

---

## 0.2 Installation et outillage (VS Code)

```bash
# 1. Installer la toolchain (Linux/macOS ; sous Windows : rustup-init.exe)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# 2. Vérifier
rustc --version
cargo --version
```

- **rustup** : le gestionnaire de toolchain (comme `pyenv` pour Python).
- **rustc** : le compilateur.
- **cargo** : le couteau suisse — build, dépendances, tests, doc. Tu ne
  invoqueras presque jamais `rustc` directement.

### Vocabulaire Cargo (à connaître par cœur)

| Terme | Signification |
|---|---|
| **crate** | L'unité de compilation. Un binaire ou une bibliothèque. |
| **Cargo.toml** | Le manifeste : nom, version, dépendances (l'équivalent de `package.json` / `pom.xml`). |
| **crate racine** | `src/main.rs` (binaire) ou `src/lib.rs` (bibliothèque). |
| **module** | Sous-unité de code dans une crate (`mod ...;`) — chapitre 5. |
| **target/** | Le dossier de sortie (à ne pas versionner, comme `node_modules`). |

Commandes du quotidien :

```bash
cargo new mon_projet    # crée un projet binaire dans mon_projet/
cargo run               # compile et exécute
cargo build             # compile (debug)
cargo build --release   # compile optimisé (dans target/release/)
cargo check             # vérifie sans générer le binaire (très rapide, à utiliser en continu)
cargo test              # exécute les tests
cargo clippy            # linter (attrape les anti-patterns)
cargo fmt               # formate le code
cargo add serde         # ajoute une dépendance au Cargo.toml
```

### VS Code

Installer les extensions : **rust-analyzer** (autocomplétion, erreurs en direct),
**CodeLLDB** (débogueur), **even-better-toml**. rust-analyzer utilise `cargo check`
en continu : les erreurs s'affichent à la frappe, comme Pylance en plus strict.

**Vérifier que tout est bien installé** : ouvre le terminal intégré de VS Code
(`Terminal > New Terminal` ou `` Ctrl+ù ``) et tape `rustc --version` puis
`cargo --version`. Si les deux répondent avec un numéro de version, c'est bon.
Si la commande est introuvable, ferme et rouvre VS Code (pour que le `PATH` mis
à jour par rustup soit repris), puis retente.

**Créer un fichier Rust : JAMAIS via `File > New File`.** C'est le point qui
te bloque : en Python tu peux créer un `.py` isolé et l'exécuter, en Rust non —
un fichier `.rs` n'a de sens qu'à l'intérieur d'un **projet Cargo**. Le workflow
est toujours le même :

```bash
# Dans le terminal de VS Code, positionne-toi où tu veux ton projet :
cd ~/Projets
cargo new exercices-ch00     # crée le dossier exercices-ch00/
code exercices-ch00          # ouvre ce dossier dans VS Code (File > Open Folder marche aussi)
```

Le projet contient :

```
exercices-ch00/
├── Cargo.toml      <- le manifeste (nom, version, dépendances)
└── src/
    └── main.rs     <- TON code va ici
```

Ouvre **le dossier du projet** (pas un fichier isolé) : VS Code détecte le
`Cargo.toml`, rust-analyzer démarre, et là seulement tu as l'autocomplétion et
les erreurs en direct. Pour ajouter un fichier, clic droit sur `src/` >
`New File` (par exemple `tests.rs`) — un fichier `.rs` créé en dehors d'un
projet ne sera jamais reconnu par rust-analyzer.

Pour exécuter : `cargo run` dans le terminal intégré (ou les boutons ▶ que
rust-analyzer affiche au-dessus de `fn main()`).

---

## 0.3 Les types de base — le tour complet

### Les entiers

| Type | Taille | Plage | Remarque |
|---|---|---|---|
| `i8` / `u8` | 1 octet | −128..127 / 0..255 | `u8` = l'octet brut (fichiers, réseau) |
| `i16` / `u16` | 2 octets | ±32 767 / 0..65 535 | audio 16 bits, pixels |
| `i32` / `u32` | 4 octets | ±2,1 × 10⁹ / 0..4,3 × 10⁹ | **défaut des entiers** |
| `i64` / `u64` | 8 octets | ±9,2 × 10¹⁸ / 0..1,8 × 10¹⁹ | timestamps, compteurs |
| `i128` / `u128` | 16 octets | ±1,7 × 10³⁸ | rare |
| `isize` / `usize` | taille pointeur | 64 bits sur machine 64 bits | **indices et tailles** : `vec.len()` rend `usize` |

Le `i`/`u` veut dire signé (int) / non signé (uint), comme en C. Le type par
défaut est `i32` : c'est presque toujours le bon choix pour un compteur.

**Le débordement** (détail qui distingue Rust du C) : `255u8 + 1` fait
**panic** (crash propre avec message) en mode debug, mais **revient à 0**
silencieusement en mode `--release` — comportement hérité du C pour la
performance. Si un débordement est possible, dis-le explicitement :

```rust
let a = 250u8;
a.checked_add(10)     // None : le débordement est détecté, pas subi
a.wrapping_add(10)    // 4 : "oui, je veux le retour à zéro" (arithmétique modulo)
a.saturating_add(10)  // 255 : "écrête au maximum" (très utile en traitement de signaux)
```

### Les flottants

| Type | Taille | Précision décimale | Usage |
|---|---|---|---|
| `f32` | 4 octets | ~7 chiffres | gros volumes de données, GPU, ML |
| `f64` | 8 octets | ~15-16 chiffres | **défaut des flottants**, le choix par défaut |

Les deux suivent la norme IEEE 754, comme le `float`/`double` de Java et le
`float` de Python. Conséquences à connaître par cœur :

```rust
0.1 + 0.2 == 0.3          // FALSE ! (représentation binaire : 0.30000000000000004)
// comparer des flottants : toujours avec une tolérance
(0.1 + 0.2 - 0.3).abs() < 1e-9   // true
f64::NAN == f64::NAN      // false aussi : NaN n'est égal à rien, même à lui-même
1.0 / 0.0                 // inf (pas de panic : le flottant déborde vers ±infinité)
0.0 / 0.0                 // NaN
```

Pour trier ou comparer des flottants qui peuvent être `NaN`, on utilise
`partial_cmp` ou `total_cmp` — le compilateur t'empêchera de trier naïvement
(chapitre 3). Et souviens-toi de la règle de la section précédente :
**entier et flottant ne se mélangent jamais implicitement**.

### `bool` et `char`

```rust
let ok: bool = true;
// pas de cast implicite depuis un entier : if 1 {} est une ERREUR (contrairement au C)
let octet = ok as u8;     // 0 ou 1 — seule direction de cast autorisée pour bool

let c: char = 'é';        // 4 OCTETS : un "scalaire Unicode", pas un octet ASCII
let emoji: char = '🦀';    // donc les emojis tiennent dans un char
let esc: char = '\n';      // échappements classiques : \n \t \\ \' \u{1F600}
```

Piège en apparence bénin : en Rust, `'A'` est un `char`, `"A"` est une `&str`
— les deux ne se mélangent pas plus que `i32` et `f64`.

### `&str` vs `String`

Différence majeure avec Python. `String` possède son contenu (dans le heap,
modifiable) ; `&str` est une *vue* (un pointeur + une longueur) sur une chaîne
existante. Pour l'instant : littéraux `"..."` → `&str`, construire/manipuler →
`String`. On approfondit au chapitre 3.

### Types composés

```rust
let paire: (i32, f64) = (1, 2.5);        // tuple : taille fixe, types hétérogènes
let (a, b) = paire;                       // destructuration (comme le unpack Python)
let mesures: [f64; 4] = [1.0, 2.0, 3.0, 4.0]; // tableau : taille fixe, types homogènes
```

Pour des tailles dynamiques, on utilisera `Vec<T>` (chapitre 3) — l'équivalent
de la liste Python.

### Les littéraux en détail

```rust
let a = 1_000_000;         // séparateur de lisibilité, ignoré par le compilateur
let h = 0xff;              // hexadécimal : 255
let o = 0o777;             // octal : 511
let bin = 0b1010_1010;     // binaire (avec séparateur, pratique pour les registres)
let octet = 42u8;          // suffixe de type sur le littéral
let petit = 1.5f32;        // idem pour les flottants
let aussi = 5.;            // "5." = 5.0 en f64 (le point suffit)
```

Et la règle du **`0` vs `0.0`**, sans exception : un littéral sans point est
un littéral *entier*. `let x: f64 = 0;` est une **erreur de compilation**
(`expected f64, found integer`) — pas d'alias, pas de promotion. Dans le
contexte opposé, en revanche, les littéraux flottants s'adaptent :
`let t: f32 = 0.5;` compile sans suffixe.

### L'inférence : à quel moment dois-je écrire le type ?

Bonne nouvelle : **presque jamais**. Le compilateur déduit (infère) le type
depuis le contexte — la valeur littérale, les opérations, la signature des
fonctions appelées :

```rust
let x = 5;            // i32 (défaut des entiers)
let y = 2.5;          // f64 (défaut des flottants)
let n = mesures.len(); // usize, déduit du retour de len()
```

Deux mécanismes pour forcer un type SANS annotation de variable :

```rust
let gros = 5i64;      // suffixe sur le littéral : 5u8, 3.14f32, 10_000_000u64...
let taux: f32 = 0.5;  // annotation : les littéraux s'adaptent au type attendu
```

Quand l'annotation devient **obligatoire** : dans les signatures de fonctions
(`fn f(x: f64)`), les champs de struct, et tout endroit où le contexte ne
suffit pas à décider (`let v = "3".parse().unwrap();` ne compile pas : parse
de quoi ? il faut `let v: f64 = ...`). Règle pratique : on écrit les types sur
les **frontières** (paramètres, retours, champs), et le compilateur propage
l'inférence dans tout le reste.

Rust reste donc **statiquement et strictement typé** — l'inférence t'épargne
l'écriture, pas la vérification. Il n'y a aucun « typage dynamique » : le type
de chaque variable est fixé à la compilation et ne change jamais.

### Mélanger les types : l'erreur de compilation typique

Aucune conversion implicite, y compris dans le sens « élargissant » qui te
semblerait inoffensif (i32 → i64 ne perd rien, mais Rust refuse quand même) :

```rust
let petit = 3i32;
let grand = 10i64;

// let somme = petit + grand;      // ERREUR
// error[E0308]: mismatched types
//   --> expected `i64`, found `i32`
//   help: you can convert an `i32` to an `i64`: `petit.into()`
// (note le `help:` : le compilateur propose souvent la correction !)

// let quotient = petit / 2.0;     // ERREUR : i32 et f64 ne se mélangent pas
// let ok = petit as f64 / 2.0;    // conversion explicite : 1.5

// let mut total = 0.0f64;
// total = 2;                      // ERREUR : 2 est entier, total est f64
// total = 2.0;                    // OK

// mesures[1.5]                    // ERREUR : un indice doit être usize, jamais un flottant
```

Les quatre situations qui produiront 90 % de tes erreurs de typage :
1. arithmétique ou comparaison entre types différents → convertis un côté,
2. affectation d'un littéral mal typé à une variable déjà typée → ajoute `.0`,
3. indexation avec un flottant ou un i32 → `as usize`,
4. passage d'argument du mauvais type à une fonction → relis sa signature.

### Conversions de types : le casting

L'opérateur de conversion primitif est **`as`**. Ce qu'il autorise, et à quel
prix :

| Conversion | Autorisé ? | Comportement |
|---|---|---|
| entier → entier (toute combinaison) | oui | **écrêtage** : `i64` → `i32` garde les bits bas (résultat possiblement faux !) ; petit → grand : zéro-extend (non signé) ou extension de signe (signé) |
| entier → flottant | oui | perte de **précision** possible au-delà de 2⁵³ pour les grands `i64` |
| flottant → entier | oui | troncature vers zéro **avec écrêtage** : `250.7 as u8` = 250, `-1.5 as u8` = 0, `1e10 as u8` = 255, `NaN as u8` = 0 (pas d'overflow panic, pas de bits incohérents) |
| flottant → flottant | oui | `f64` → `f32` perd de la précision |
| `bool` → entier | oui | `false` = 0, `true` = 1 |
| `char` → entier (u32…) | oui | donne le point Unicode |
| `u8` → `char` | oui | seul entier castable vers `char` |
| entier quelconque → `char`, flottant → `char`, `char` → `bool`… | **non** | erreur de compilation |

Démonstration des pièges de la première ligne :

```rust
let gros: i64 = 300;
println!("{}", gros as i8);   // 44 !  300 mod 256 : les bits hauts sont jetés, SILENCIEUSEMENT

println!("{}", 65u8 as char); // 'A' (code ASCII)
println!("{}", 'A' as u32);   // 65 (point Unicode)

let timestamp_ms = 9_223_372_036_854_775_807i64 as f64; // 9.223372e18 : arrondi, précision perdue
```

Le piège à retenir : **`as` ne vérifie rien**. Une conversion qui perd de
l'information passe silencieusement. Pour des conversions sûres et vérifiées,
la bibliothèque standard propose mieux :

```rust
let petit = 42i32;

let grand: i64 = petit.into();       // From/Into : seulement les conversions SANS perte
let grand = i64::from(petit);        // (équivalent, plus explicite)

let risque = 300i64;
let reduit = match i32::try_from(risque) {
    Ok(v) => v,            // 300 tenait dans un i32
    Err(_) => 0,           // débordement : ici on décide quoi faire
};
// TryFrom : i64→i32 peut déborder → retourne un Result, on vérifie

let v: f64 = "3.14".parse().unwrap(); // texte → nombre (déjà vu en exo 4)
```

### Les risques silencieux d'un mauvais typage

Ceux qui ne font **pas** d'erreur de compilation — les plus dangereux :

1. **La troncature `as`** : `gros as i8` ci-dessus. Règle : n'écris `as`
   qu'en te demandant explicitement « qu'est-ce que je perds ? ».
2. **La précision `i64` → `f64`** : au-delà de 2⁵³ (≈ 9 × 10¹⁵), tous les
   entiers ne sont plus représentables. Timestamps en nanosecondes,
   identifiants : passer par `f64` peut corrompre des valeurs *sans aucun
   avertissement*.
3. **L'accumulation en `f32`** : sommer 10 millions de mesures en `f32`
   dérive nettement plus qu'en `f64`. Pour des sommes de données réelles :
   `f64`, toujours.
4. **L'égalité de flottants** : `a == b` après calculs → presque toujours
   faux. Utilise `(a - b).abs() < EPSILON`.
5. **La propagation de `NaN`** : une seule mesure `NaN` dans ta série, et
   min, max, moyenne deviennent `NaN` à leur tour. En traitement de données,
   filtre les `NaN` avant toute agrégation (`v.is_nan()`).

### Politique pragmatique pour le fil rouge

1. **Mesures et calculs : du `f64` partout**, convertis une seule fois à
   l'entrée des données (là où tu parses).
2. **Indices, tailles, boucles : `usize`** — d'où le `mesures.len() as f64`
   de l'exercice 2 : le `len()` est un entier, la moyenne un flottant.
3. **`as` réservé aux conversions où tu ACCEPTES la perte** (arrondir un
   flottant pour l'affichage, réduire une taille). Pour tout ce qui doit être
   exact, `try_into()` ou `From`.

---

## 0.4 Variables : `let`, `mut`, `const`, `static`, et le shadowing

```rust
let x = 5;        // immuable par défaut !
// x = 6;         // ERREUR de compilation
let mut y = 5;    // mut : modifiable
y = 6;            // OK

const SEUIL: f64 = 0.5;           // constante : type obligatoire, valeur calculable à la compilation
static VERSION: &str = "1.0";     // variable globale avec durée de vie = programme entier
```

- `const` : comme `final` en Java, mais calculé à la compilation, type obligatoire,
  nom en `SCREAMING_SNAKE_CASE`.
- `static` : plus rare ; pour l'instant retiens juste que ça existe.

**Le shadowing** — piège conceptuel venu d'aucun de tes langages :

```rust
let ligne = "42";        // &str
let ligne: i32 = ligne.trim().parse().unwrap(); // redéclare ligne : nouveau binding de type i32
```

Ce n'est pas une mutation : c'est une **nouvelle variable** du même nom qui
« éclipse » la précédente. Très utilisé pour convertir un type tout en gardant
un nom lisible (`ligne_brute` → `ligne`).

---

## 0.5 Fonctions : `fn`, expressions vs instructions

```rust
fn celsius_vers_fahrenheit(c: f64) -> f64 {
    c * 9.0 / 5.0 + 32.0
}

fn main() {
    let f = celsius_vers_fahrenheit(25.0);
    println!("{f} °F");           // interpolation directe (variables simples)
    println!("{} °F", f);         // ou avec arguments positionnels
    println!("{f:.2} °F");        // formatage : 2 décimales (comme format en Python)
}
```

La subtilité majeure : **expression vs instruction**.

- Une **expression** produit une valeur (ne finit pas par `;`).
- Une **instruction** ne produit rien (fin par `;`).

La dernière expression d'un bloc sert de valeur de retour (pas de `return`
nécessaire) :

```rust
fn moyenne(valeurs: &[f64]) -> f64 {
    let mut somme = 0.0;
    for v in valeurs {
        somme += v;
    }
    somme / valeurs.len() as f64   // pas de ; → c'est la valeur retournée
}
```

Écrire `somme / valeurs.len() as f64;` (avec le point-virgule) est une erreur
classique : ça transforme l'expression en instruction, la fonction ne retourne
plus rien, et le compilateur râle. Erreur que tu feras, garanti. C'est en
faisant la faute que ça rentre.

`return` existe et sert à sortir **plus tôt** (early return) :

```rust
fn coefficient(q: f64) -> f64 {
    if q.is_nan() {
        return 0.0;            // early return, avec ;
    }
    q * 2.0
}
```

---

## 0.6 Contrôle de flux

### `if` — c'est une expression

En Python tu connais l'expression ternaire : `etat = "haut" if tension > 3.3 else "bas"`.
En Rust, le `if` **lui-même** est une expression qui produit une valeur — le
ternaire généralisé, en somme :

```rust
let tension = 3.1;                                       // un voltage fictif
let etat = if tension > 3.3 { "haut" } else { "bas" };   // if produit une valeur : etat vaut "bas"
```

Ça se lit : « `etat` reçoit le résultat du `if` ». La branche choisie
(`"haut"` ou `"bas"`) devient la valeur du `if`. Contrainte : les deux branches
doivent produire **le même type** (ici deux `&str`), sinon le compilateur refuse.

Pour le `if` classique multi-branches : pas de parenthèses autour de la
condition, pas de `elif` (comme en Python), pas de `switch` (on a mieux : `match`).

```rust
if mesure < 0.0 {
    println!("négatif");
} else if mesure == 0.0 {
    println!("nul");
} else {
    println!("positif");
}
```

### Les trois boucles

```rust
// while : classique
let mut n = 10;
while n > 0 {
    n -= 1;
}

// for : itère sur tout ce qui est itérable — LA boucle du quotidien
for i in 0..5 {          // 0,1,2,3,4 (intervalle [0, 5), comme range)
    println!("{i}");
}
for i in 0..=5 {         // 0..5 inclus : 0,1,2,3,4,5
    print!("{i} ");
}
for v in &[1.0, 2.0, 3.0] {   // itère par référence
    println!("{v}");
}

// loop : boucle infinie intentionnelle, sortable avec une VALEUR
let mut compteur = 0;
let resultat = loop {
    compteur += 1;
    if compteur == 7 {
        break compteur * 2;    // break avec valeur : la boucle "rend" 14
    }
};
```

`break` et `continue` existent comme en Python/Java. `loop` est utile pour
réessayer jusqu'à succès (lire un capteur, parser une entrée…).

### `match` — le couteau suisse (tu vas l'adorer)

C'est le `switch` de Java, mais : exhaustif (le compilateur oblige à couvrir
tous les cas), et c'est une expression.

```rust
let code = 404;
let message = match code {
    200 => "OK",
    301 | 302 => "redirection",     // plusieurs valeurs avec |
    404 => "introuvable",
    400..=499 => "erreur client",   // intervalle
    _ => "autre",                   // _ = attrape-tout (comme else/default)
};
```

Le matching sur des tuples est très utile en traitement de données :

```rust
let (min, max) = (12.5, 13.0);
let verdict = match (min, max) {          // match sur les DEUX valeurs à la fois
    (a, b) if a == b => "plat",           // garde conditionnelle avec if
    (0.0, _) => "part de zéro",
    (a, b) if b > a * 10.0 => "pic",
    _ => "normal",
};
```

---

## 0.7 Structs et enums, en aperçu

Tu les verras en profondeur au chapitre 2, mais tu vas les croiser partout,
donc définissons-les proprement dès maintenant :

**`struct` — une structure.** Un type que TU définis, qui regroupe plusieurs
valeurs nommées. C'est le cousin typé de trois choses que tu connais : le
dictionnaire Python, la classe Java (partie données), et le `struct` du C.
Deux différences majeures avec le dictionnaire Python :
- les **clés sont fixes** et écrites à la définition (on ne peut pas ajouter
  une clé en cours de route, comme `d["nouvelle_cle"] = ...`) ;
- **toutes les valeurs d'un même champ ont le même type** (ici `valeur` est
  toujours un `f64`), vérifié à la compilation.

```rust
struct Mesure {          // DÉFINITION du type : à quoi ressemble une Mesure
    capteur: String,     // un champ nommé capteur, de type String
    valeur: f64,         // un champ nommé valeur, de type f64
}

let m = Mesure { capteur: String::from("T1"), valeur: 21.5 };  // CRÉATION d'une instance
println!("{} : {}", m.capteur, m.valeur);   // accès avec le point, comme partout
```

**`enum` — une énumération.** Un type qui ne peut valoir qu'**une valeur parmi
une liste fermée de possibilités**. L'équivalent le plus proche de ton passé :
l'enum Java (`enum Unite { CELSIUS, FAHRENHEIT }`), ou en Python le
`enum.Enum` — mais en Rust c'est utilisé partout, à chaque coin de rue.

```rust
enum Unite {             // DÉFINITION : une Unite est Celsius OU Fahrenheit OU Kelvin
    Celsius,
    Fahrenheit,
    Kelvin,
}

let u = Unite::Celsius;  // CRÉATION : on choisit une variante
```

**`impl` — implémentation.** Un bloc qui **attache des fonctions (méthodes) à
un type**. En Java et Python, les méthodes vivent DANS la classe ; en Rust, les
données (`struct`) et les méthodes (`impl`) sont écrites séparément, mais le
résultat est le même : `m.est_froide()`.

```rust
impl Mesure {
    fn est_froide(&self) -> bool {   // &self = "cette instance", comme self en Python (mais typé)
        self.valeur < 10.0
    }
}
```

### Le symbole `::` — c'est quoi ?

Tu as vu `::` à deux endroits : `String::from("T1")` et `Unite::Celsius`. Il
signifie toujours la même chose : **« à l'intérieur de »**. `Unite::Celsius` =
« la variante Celsius à l'intérieur de l'enum Unite ». `String::from` =
« la fonction `from` qui vit à l'intérieur du type `String` ».

Attention, ce n'est **pas** un cast, et ce n'est **pas** un opérateur qu'on
applique à une instance :

```rust
let t = String::from("T1");   // String::from est une fonction ASSOCIÉE au type String :
                              // elle n'a pas de self, on l'appelle sur LE TYPE, pas sur une valeur
let u = t.to_uppercase();     // ici, . (point) : méthode appelée sur UNE instance (elle prend &self)
```

La règle est donc :
- `Type::chose` → fonction ou constante attachée au **type** (l'analogue des
  méthodes statiques Java, comme `Integer.parseInt(...)`) ;
- `instance.methode()` → méthode attachée à une **valeur** (comme toujours).

Et ce n'est pas un cast : les conversions se font avec `as`, `into()`,
`parse()`… comme vu en 0.3.

---

## 0.8 Le vocabulaire de l'ownership (reconnaître, pas encore maîtriser)

Tu vas lire ces mots dans chaque message d'erreur du compilateur. Vocabulaire
passif pour l'instant, cours complet au chapitre 1 :

| Terme | Sens |
|---|---|
| **owner / propriétaire** | La variable responsable d'une valeur. Il n'y en a qu'une. |
| **move** | Transfert de propriété. Après `let b = a;` (type non copiable), `a` n'est plus utilisable. |
| **borrow / emprunt** | Accéder à une valeur sans en prendre la propriété : `&a` (lecture) ou `&mut a` (écriture). |
| **référence** | Le `&T` / `&mut T` lui-même (le cousin d'un pointeur, mais jamais nul). |
| **lifetime / durée de vie** | La durée pendant laquelle une référence est valide, notée `'a`. |
| **copy** | Les types simples (`i32`, `f64`, `bool`, `char`) sont copiés automatiquement, pas "movés". |
| **dangling reference** | Référence vers une valeur libérée — le compilateur te l'interdit. |

Et l'arme secrète du compilateur : **le borrow checker**. Quand il refuse ton
code, il explique souvent très bien quoi faire — lis ses messages, ils sont
pédagogiques (bien meilleurs que les erreurs C++).

---

## 0.9 `Option`, `Result`, `?`, `panic!` (aperçu)

Pas de `null` ni d'exceptions. Deux enums standard servent partout :

```rust
enum Option<T> { Some(T), None }              // "peut-être une valeur"  (le Optional de Java)
enum Result<T, E> { Ok(T), Err(E) }           // "succès ou erreur"
```

Usage de survol pour ce chapitre :

```rust
// parse() rend un Result : on peut exiger Ok et planter sinon
let x: i32 = "42".parse().expect("pas un nombre");

// l'opérateur ? : "si c'est Err, retourne l'erreur immédiatement" (chapitre 5)
let valeur = "3.14".parse::<f64>()?;

// panic! : crash volontaire, réservé aux bugs réels (jamais pour les erreurs attendues)
```

Règle d'or : `.unwrap()` / `.expect()` = "je suis sûr que ça marche" — bien
pour les exercices, à bannir du code sérieux (chapitre 5).

---

## 0.10 Macros : le `!`

Tu verras des identifiants suivis de `!` : `println!`, `vec!`, `assert_eq!`.
Ce sont des **macros** : du code qui génère du code à la compilation. Différence
avec une fonction : elles peuvent accepter un nombre d'arguments variable et
sont évaluées à la compilation. Pour l'instant, retiens : `!` = macro, et
`println!` / `print!` / `format!` / `vec!` sont tes amies.

```rust
println!("v={:.3} ({})", v, unite);   // comme f"{v:.3}" en Python
let v = vec![1, 2, 3];                // macro pour construire un Vec facilement
assert_eq!(2 + 2, 4);                 // macro de test
```

---

## 0.11 Table des mots-clés (à parcourir, pas à mémoriser)

**Mots-clés actifs** (groupons-les par thème) :

- Variables : `let`, `mut`, `const`, `static`
- Fonctions : `fn`, `return`
- Flux : `if`, `else`, `match`, `loop`, `while`, `for`, `in`, `break`, `continue`
- Types : `struct`, `enum`, `impl`, `trait`, `type`
- Généricité : `dyn`, `where`, et `impl` dans une position de type (`impl Trait`)
- Modules : `mod`, `pub`, `use`, `crate`, `self`, `super`, `as`
- Ownership/pointeurs : `move`, `ref`, `&` (opérateur, pas un mot-clé), `'a` (lifetime)
- Bas niveau : `unsafe`, `extern`, `union`
- Asynchrone : `async`, `await`
- Divers : `true`, `false`, `_`, macro `!`

**Mots réservés pour le futur** (inutilisés aujourd'hui) : `abstract`, `become`,
`box`, `do`, `final`, `macro`, `override`, `priv`, `typeof`, `unsized`,
`virtual`, `yield`, `try` — ne pas les utiliser comme noms de variables.

**Mots-clés contextuels** (autorisés comme noms) : `union`, `raw`, `dyn`,
`macro_rules`, `auto`, `default`, `gen`.

Astuce : pour nommer une variable qui porterait un mot-clé, suffixe `_` :
`r#type` existe aussi (raw identifier), mais évite, c'est illisible.

---

## 0.12 Conventions de nommage (clippy te rattrapera sinon)

| Élément | Convention | Exemple |
|---|---|---|
| Variable, fonction, champ | `snake_case` | `valeur_max` |
| Type, struct, enum, trait | `UpperCamelCase` | `MesureCapteur` |
| Constante, statique | `SCREAMING_SNAKE_CASE` | `SEUIL_ALARME` |
| Module, crate | `snake_case` | `lecture_csv` |
| Méthode qui convertit | `to_` / `as_` / `into_` | `to_fahrenheit()` |

---

## Exercices du chapitre 0

À faire dans un projet : `cargo new exercices-ch00` puis coller les signatures
dans `src/main.rs`. Interdiction d'utiliser des crates externes — tout se fait
avec la bibliothèque standard. Objectif : le vocabulaire, pas l'élégance.

### Exercice 1 — Convertisseur (facile)

Écris une fonction `celsius_vers_kelvin(c: f64) -> f64` et
`kelvin_vers_celsius(k: f64) -> f64`. Dans `main`, convertis 25 °C → K, puis
le résultat → °C, et affiche les deux avec 2 décimales.

### Exercice 2 — Statistiques d'un tableau (moyen)

Écris `fn stats(mesures: &[f64]) -> (f64, f64, f64)` qui retourne
`(min, max, moyenne)`. Si la slice est vide, retourne `(0.0, 0.0, 0.0)`.
Teste sur `[21.5, 22.1, 19.8, 24.3, 20.9]` et sur une slice vide.

Indice : une slice se parcourt avec `for v in mesures { ... }` et sa longueur
est `mesures.len()`.

### Exercice 3 — FizzBuzz version match (moyen)

Pour `n` de 1 à 20 : affiche `fizz` si divisible par 3, `buzz` si par 5,
`fizzbuzz` si par les deux, sinon le nombre. **Contrainte : utilise `match`**
sur le tuple `(n % 3, n % 5)`, pas des if imbriqués.

### Exercice 4 — Lecture de valeur (difficile, préfiguration du fil rouge)

Écris `fn parse_mesure(ligne: &str) -> f64` qui interprète une ligne comme
`"  21.5 "` (avec espaces parasites) et retourne la valeur, ou `0.0` si la
ligne est vide ou invalide. Utilise `trim()`, puis `parse::<f64>()` et un
`match` sur le `Result` retourné. Teste sur : `"  21.5 "`, `""`, `"abc"`,
`"-3.5"`, `"1e2"` (100.0 — oui, `parse` gère la notation scientifique).

---

## Solutions (ne lire qu'après avoir essayé !)

<details>
<summary>Solution exercice 1</summary>

```rust
fn celsius_vers_kelvin(c: f64) -> f64 {
    c + 273.15
}

fn kelvin_vers_celsius(k: f64) -> f64 {
    k - 273.15
}

fn main() {
    let k = celsius_vers_kelvin(25.0);
    let c = kelvin_vers_celsius(k);
    println!("25.0 °C = {k:.2} K");
    println!("{k:.2} K = {c:.2} °C");
}
```

</details>

<details>
<summary>Solution exercice 2</summary>

```rust
fn stats(mesures: &[f64]) -> (f64, f64, f64) {
    if mesures.is_empty() {
        return (0.0, 0.0, 0.0);
    }
    let mut min = mesures[0];
    let mut max = mesures[0];
    let mut somme = 0.0;
    for v in mesures {
        if *v < min { min = *v; }
        if *v > max { max = *v; }
        somme += v;
    }
    (min, max, somme / mesures.len() as f64)
}

fn main() {
    let donnees = [21.5, 22.1, 19.8, 24.3, 20.9];
    let (min, max, moy) = stats(&donnees);
    println!("min={min:.2} max={max:.2} moy={moy:.2}");
    println!("{:?}", stats(&[]));
}
```

Note le `*v` : dans la boucle `for v in mesures`, `v` est une **référence**
vers le f64, pas le f64 lui-même. On déréférence avec `*`. `somme += v` marche
sans `*` grâce à une facilité du compilateur, mais la comparaison en exige un.
Ce mystère sera expliqué au chapitre 1.

</details>

<details>
<summary>Solution exercice 3</summary>

```rust
fn main() {
    for n in 1..=20 {
        let mot = match (n % 3, n % 5) {
            (0, 0) => "fizzbuzz",
            (0, _) => "fizz",
            (_, 0) => "buzz",
            _ => "",
        };
        if mot.is_empty() {
            println!("{n}");
        } else {
            println!("{mot}");
        }
    }
}
```

Variante encore plus rustique (expression `if/else` imbriquée, une seule
instruction d'affichage) :

```rust
fn main() {
    for n in 1..=20 {
        let mot = match (n % 3, n % 5) {
            (0, 0) => "fizzbuzz".to_string(),
            (0, _) => "fizz".to_string(),
            (_, 0) => "buzz".to_string(),
            _ => format!("{n}"),
        };
        println!("{mot}");
    }
}
```

Tu y vois au passage `to_string()` et `format!` — la fabrique de `String`
équivalente au f-string Python.

</details>

<details>
<summary>Solution exercice 4</summary>

```rust
fn parse_mesure(ligne: &str) -> f64 {
    let nettoye = ligne.trim();
    if nettoye.is_empty() {
        return 0.0;
    }
    match nettoye.parse::<f64>() {
        Ok(valeur) => valeur,
        Err(_) => 0.0,
    }
}

fn main() {
    for ligne in ["  21.5 ", "", "abc", "-3.5", "1e2"] {
        println!("{ligne:?} -> {}", parse_mesure(ligne));
    }
}
```

</details>

---

## Auto-évaluation — tu es prêt pour le chapitre 1 si…

- [ ] Tu peux expliquer la différence entre expression et instruction, et
  pourquoi un `;` en trop casse une fonction.
- [ ] Tu sais pourquoi `let x = 5; x = 6;` ne compile pas.
- [ ] Tu peux écrire un `match` sur un tuple avec des gardes `if`.
- [ ] Tu sais ce que veulent dire `move`, `borrow`, `mut`, `lifetime` — même
  vaguement, sans savoir les utiliser.
- [ ] Tu utilises `cargo run` / `cargo check` sans réfléchir.

Les 4 exercices sont faits ? On passe au **chapitre 1 : ownership, borrowing et
références** — le chapitre qui fait dire à tout le monde "ah, c'est ça, Rust".
