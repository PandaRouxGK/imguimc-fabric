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

- Passage à Minecraft 26.4.1 : Fabric API 0.170.0+26.4.1, version `2.0.5-port.1+mc26.4.1`.

- `4e0de8f` — déplace le build sur Minecraft 26.4, loader 0.20.1 et Loom 1.19.7.
- `503d6eb` — porte le renderer sur l'API de pipeline RenderPearl 26.4.
- `cb4acd6` — met à jour les cibles des mixins d'entrée pour 26.4.
- `1179dac` — corrige l'orientation native ImGui et la découpe hors écran.
- `4fd4aa3` — retire les rapports de portage obsolètes et les guides Markdown en double.

## Tests en jeu

- 26.4 : l'assembly Fabric passe et l'initialisation du client natif passe (voir
  `GAMEPLAY_AUDIT.md` et l'état du dépôt). Aucune session de jeu 26.4 complète n'est
  enregistrée avec des chiffres.
- Audit existant, 26.3 : marqueur UI vert trouvé à `[0,255,0,255]` après correction de
  l'orientation ; découpe hors écran ramenée de **128** à **64** pixels rouges opaques.
  L'audit tourne sous Java 25, Loader 0.19.5, API 0.165.0+26.3, macOS et MoltenVK.

## Ce qui reste ouvert

- Aucun contrôle natif complet n'est enregistré pour la 26.4 : orientation, découpe,
  entrées SDL et rechargement de ressources n'ont pas été rejoués.
- Non certifié : autres backends et systèmes d'exploitation, gamepad physique, tous les
  layouts DPI et d'écran.
- Les plages de police par défaut ne veulent pas dire que tous les glyphes Unicode sont
  rendus.

## Rappel

Rien n'est fusionné dans la branche par défaut. Ce fork vit sur `port/26.4`.

La licence LGPL-3.0 reste dans `LICENSE`.
