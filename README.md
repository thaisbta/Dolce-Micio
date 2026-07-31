# Dolce Micio

Site vitrine de **Dolce Micio**, boutique cat hotel au cœur de Rouen.

## Lancer en local

```bash
npm install
npm run dev
```

Ouvrir l’URL affichée (par défaut `http://localhost:5173`).

## Build

```bash
npm run build
npm run preview
```

Le dossier `dist/` contient le site statique prêt à déployer.

## Contenu

Le site reprend la maquette fournie, section par section :

1. Hero + présentation
2. La pièce des chats
3. Qui suis-je + le séjour
4. Rouen + contact

Les boutons mènent vers la réservation / le contact (`mailto`, téléphone, Instagram).

## Remplacer les visuels par les originaux

Les fichiers de `public/assets/` sont des reconstitutions proches de la maquette.
Pour un rendu **pixel-perfect** avec tes photos et illustrations d’origine, remplace simplement les fichiers du même nom dans `public/assets/` (même dimensions approximatives), puis relance `npm run dev`.
