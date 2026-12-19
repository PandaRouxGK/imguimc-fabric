# ImGuiMC — Fabric 26.4.1

ImGuiMC donne des bindings ImGui natifs à Minecraft sur Fabric, RenderPearl et SDL3 :
fenêtres ImGui, polices, entrées et rendu dans le cadre du jeu.

## Le portage

Ce dépôt est un fork de Killian (PandaRouxGK). La branche de travail est `port/26.4`.
Elle porte ImGuiMC de Minecraft 26.3 vers Minecraft 26.4.1 sur Fabric. Rien n'est fusionné
dans la branche par défaut (`26.3`).

## L'amont

- Projet d'origine : [FoundryMC/imguimc](https://github.com/FoundryMC/imguimc), version
  2.0.5, LGPL-3.0. La révision reprise et les empreintes des fichiers sont dans
  `UPSTREAM.json` (commit `a73cb6bf0029ba3c48137ee8ecf94934cee461a9`).
- Modèle de dépôt : `nedogimov-m/imguimc-fabric`, branche 26.3.
- Repris : le sous-ensemble Fabric, les sources communes, les mixins, les polices et
  l'API publique. Les dépendances natives viennent de Maven et sont imbriquées au build.

## Versions du parc

Minecraft 26.4.1, Fabric Loader 0.20.1, Loom 1.19.7, Fabric API 0.170.0+26.4.1, Java 25,
backend Vulkan, GPU Intel Arc A750.

## Build

```sh
./gradlew assemble --no-configuration-cache
```

Sortie : `build/libs/imguimc-fabric-2.0.5-port.1+mc26.4.1.jar`.

## Le jar

- Fichier : `build/libs/imguimc-fabric-2.0.5-port.1+mc26.4.1.jar`
- Taille : 10 686 441 octets
- SHA-256 : `047470ea1dc6bfa8ddaf13adbbb1f9e0459fe62d0699476b7f80c16566cb7acf`

Le jar est déjà construit. Il n'a pas été reconstruit pour ce README.

## Changements du port

- `60ccad44` — déplace le build sur Minecraft 26.4.1 et Fabric API 0.170.0+26.4.1
  (version `2.0.5-port.1+mc26.4.1`).
- `4e0de8f` — déplace le build sur Minecraft 26.4, loader 0.20.1 et Loom 1.19.7.
- `503d6eb` — porte le renderer sur l'API de pipeline RenderPearl 26.4.
- `cb4acd6` — met à jour les cibles des mixins d'entrée pour 26.4.
- `1179dac` — corrige l'orientation native ImGui et la découpe hors écran.
- `4fd4aa3` — retire les rapports de portage obsolètes et les guides Markdown en double.

## Tests fonctionnels 26.4.1

Test avec un mod de test temporaire, hors dépôt.

- Souris, clavier et capture ImGui : OK.
- Clic sur un bouton et saisie dans un champ texte : OK.
- Un clic dans la fenêtre n'atteint pas le jeu.
- Échap n'est pas transmis au jeu.
- Ouverture et fermeture par la touche F8 et par la commande client : OK.
- F3+T garde l'interface et recharge les polices.
- Redimensionnement 854x443 → 1100x700 → 640x360 : OK.
- Aucune exception dans le journal.

Incertain : pas de test de charge (environ 1 image par seconde, fenêtre occultée). Les
entrées sont injectées au niveau SDL. Pas de test multi-écran, DPI ni autre backend
graphique.

Audit existant, 26.3 : marqueur UI vert trouvé à `[0,255,0,255]` après correction de
l'orientation ; découpe hors écran ramenée de **128** à **64** pixels rouges opaques.
L'audit tourne sous Java 25, Loader 0.19.5, API 0.165.0+26.3, macOS et MoltenVK.

## Ce qui reste ouvert

- Pas de test de charge : environ 1 image par seconde, fenêtre occultée.
- Les entrées sont injectées au niveau SDL ; une souris et un clavier physiques n'ont pas
  été testés.
- Non certifié : multi-écran, DPI, autres backends graphiques et autres systèmes
  d'exploitation, gamepad physique.
- Les plages de police par défaut ne veulent pas dire que tous les glyphes Unicode sont
  rendus.

## Rappel

Rien n'est fusionné dans la branche par défaut. Ce fork vit sur `port/26.4`.

La licence LGPL-3.0 reste dans `LICENSE`.
