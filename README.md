# BoostÉtoiles : plaques NFC / QR et suivi des avis Google pour restaurants

> Une plaque posée sur chaque table. Le client scanne ou approche son téléphone, la page du restaurant s'ouvre, et il peut laisser un avis Google. Le gérant suit les scans depuis un tableau de bord.

**Site :** https://boostetoiles.fr · **Démo d'une page client :** https://boostetoiles.fr/demo/

![Page d'accueil](assets/boostetoiles-index.png)

> Ce dépôt est une **vitrine** : il présente le projet et son architecture. Le code source n'est pas public.

## Le problème

Les clients contents pensent rarement à laisser un avis. Les demander à chaque table prend du temps au service, et le gérant ne sait pas ce qui marche.

## La solution

- Une plaque **NFC + QR** de 10 × 10 cm, aux couleurs du restaurant.
- Une page par restaurant : avis Google en premier, **pour tous les clients et sans tri**, puis un mot en privé, le menu, les horaires et les réseaux.
- Un tableau de bord : scans, clics vers Google, retours privés à traiter.

## Architecture

```
plaque NFC / QR → page du restaurant → API d'ingestion → PostgreSQL → tableau de bord
```

| Partie | Technique |
|---|---|
| Site public | PHP, JavaScript, Three.js (plaque en 3D, avec version sans WebGL) |
| Tableau de bord | Next.js, TypeScript, NextAuth |
| Base de données | PostgreSQL (Neon), Prisma |
| Serveur | VPS Linux (Ubuntu), nginx, PHP-FPM, service systemd |

## Administration système

Je gère moi-même le serveur de production :

- configuration de **nginx** : site et sous-domaine du tableau de bord, HTTPS, compression, cache, page 404, blocage des dossiers sensibles ;
- **pare-feu** : seuls les ports utiles sont ouverts ;
- suivi des **mises à jour de sécurité** (système, PHP, dépendances) ;
- **mises en ligne avec sauvegarde** : chaque réglage nginx est testé, avec retour arrière automatique en cas d'erreur.

## Sécurité et données personnelles

- Accès par rôles : un gérant ne voit que son établissement.
- Formulaire protégé : jeton de protection, limite d'envois, champ piège, adresse IP hachée pour la limite d’envois.
- Consentement demandé avant de garder une adresse e-mail.
- Aucun cookie publicitaire, aucun outil de suivi tiers sur le site public.

## Résultat sur le restaurant pilote

De **412 à 547 avis Google** entre le 29 juin et le 24 décembre 2026, chez Das Brosche's (Strasbourg). [Voir le détail](https://boostetoiles.fr/resultats.php), y compris la période où les plaques ont été retirées.

*Das Brosche's est tenu par un membre de ma famille. Les résultats varient selon l'établissement et son affluence.*

## Captures

| Choix de la couleur | Résultats |
|---|---|
| ![Choix de la couleur](assets/boostetoiles-plaques.png) | ![Résultats](assets/boostetoiles-resultats.png) |

| Prise de rendez-vous | Tableau de bord |
|---|---|
| ![Rendez-vous](assets/boostetoiles-devis.png) | ![Tableau de bord](assets/boostetoiles-dashboard.png) |

*Tableau de bord : capture de juin 2026. Hors Das Brosche's, les commerces affichés sont des données de test.*

## Mon rôle

Projet que j'ai conçu et que je pilote seul : produit, modèle de données, serveur, mises en ligne et démarchage. Une partie du code est écrite avec l'aide d'un assistant IA (Claude Code), que je dirige et dont je teste le résultat.

## Statut

En service dans un restaurant pilote. Lancement commercial en cours.

## Contact

**Müttaki SERTOGLU**, étudiant en L3 Informatique à l'Université de Strasbourg
[LinkedIn](https://linkedin.com/in/m%C3%BCttaki-sertoglu-811706368) · [GitHub](https://github.com/muttakisertoglu69)
