# Cellule robotisée — Pick-and-Place (CoppeliaSim)

Simulation d’une cellule robotisée avec convoyeur, **ABB IRB 140** et pince **RG2**, développée dans le cadre d’un projet de jumeau numérique de bras robotique.

**Auteur / contribution personnelle : Michael Essomba.**  
Ma contribution porte notamment sur l’intégration et la coordination du scénario de convoyage, détection, préhension, transport et dépôt, ainsi que sur les vues de caméra et le tableau de bord.

Les modèles de robot, pince et convoyeur proviennent de la bibliothèque CoppeliaSim et ne sont pas présentés comme des créations personnelles.  
Projet réalisé dans un contexte collaboratif ; les attributions complémentaires pourront être précisées.

---

## Aperçu visuel

<p align="center">
  <img src="media/Coppelia.png" alt="Vue générale de la cellule robotisée" width="900"/>
</p>

<p align="center">
  <em>Vue d’ensemble de la cellule robotisée : convoyeur, ABB IRB 140, pince RG2 et tableau de bord.</em>
</p>

---

## Démonstration

Le scénario vise **trois cycles successifs** :

1. arrivée d’une pièce sur le convoyeur ;
2. détection par capteur ;
3. arrêt du convoyeur ;
4. prise avec la pince RG2 ;
5. transport vers la table ;
6. dépôt de la pièce ;
7. retour du robot à sa position de repos.

Les essais précédents ont montré **trois cycles terminés** et **trois pièces immobilisées sur la table**.

**Important :** la reproduction complète de la version `scene/Cube2.ttt` après réouverture sur un autre poste reste encore à confirmer.  
Le compteur visible dans l’interface indique des cycles terminés, mais ne constitue pas encore une vérification automatique complète de conformité.

🔗 **Vidéo de démonstration :**  
[Publication LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7521463799107735553/)

---

## Galerie

<table>
  <tr>
    <td align="center">
      <img src="media/readme/Coppelia2.png" alt="Transport et dépôt d'une pièce" width="420"/><br/>
      <em>Transport et dépôt d’une pièce sur la table.</em>
    </td>
    <td align="center">
      <img src="media/readme/Coppelia3.png" alt="Préhension d'une pièce par la pince RG2" width="420"/><br/>
      <em>Préhension d’une pièce sur le convoyeur.</em>
    </td>
  </tr>
</table>

---

## Démarrage

1. Installer **CoppeliaSim Edu**.
2. Vérifier que les composants nécessaires, notamment **simIK** et **simUI**, sont disponibles.
3. Ouvrir `scene/Cube2.ttt`.
4. Vérifier que la scène et les scripts se chargent sans erreur.
5. Lancer la simulation avec **Play**.
6. Observer les cycles de production, les déplacements du robot et le compteur de pièces traitées.

**Remarque :** ce dépôt correspond à une **première exportation des sources**.  
Il s’agit d’une base publiable et documentée, mais pas encore d’une version totalement qualifiée sur installation propre.

---

## Structure du dépôt

```text
scene/Cube2.ttt              Scène CoppeliaSim
scripts/cell_controller.lua  Contrôle principal des cycles
scripts/irb140_ik.lua        Cinématique inverse
scripts/rg2.lua              Commande de la pince
scripts/conveyor.lua         Script du convoyeur
scripts/dynamic_camera.lua   Vues de démonstration
scripts/dashboard.lua        Tableau de bord
scripts/irb140_legacy.lua    Ancien script d'approche (à vérifier / désactiver)
media/readme/                Captures utilisées dans le README
