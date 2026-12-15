# IT-03 Équipements – Analyse

Les pièces montrent trois points faibles dans le processus d'équipement : des demandes incomplètes, un inventaire Excel pas mis à jour à chaque mouvement et aucune date de remise enregistrée. La DSI ne mesure pas son délai de bout en bout : notre première recommandation est de le mesurer.

Sources : D3-IT-03-A (procédure), D3-IT-03-B (inventaire au 04/11), D3-IT-03-C (fiche IT-2026-1881), guide d'entretien L4 (Q12, Q13), notes d'entretien et dossier B3.

## AS IS v2 : le processus réel

Ce schéma suit la demande IT-2026-1881 (3 portables performants, Direction Data & BI) du 04/11 au 19/11.

```mermaid
flowchart LR
  subgraph Demandeur
    A["04/11 Demande IT-2026-1881<br/>3 portables pour le 16/11"]
    B["Date souhaitée 16/11<br/>Réception le 19/11<br/>Remise non tracée"]
  end
  subgraph Manager
    M["Validation, budget<br/>budget en attente le 09/11<br/>date de validation inconnue"]
  end
  subgraph DSI["DSI / gestionnaire de parc"]
    D["04/11 Stock Excel<br/>PC-0473 « Disponible » mais prêté (02/11)"]
    E["Inventaire Excel pas à jour au 04/11<br/>PC-0473 prêté 02/11<br/>PC-0475 rendu 03/11"]
    F["Remise utilisateur<br/>date non renseignée"]
  end
  subgraph Achats
    G["05/11 DA-2026-0931<br/>06/11 demandent caractéristiques et validation"]
    H["09/11 reçu : caractéristiques<br/>budget en attente"]
  end
  subgraph Fournisseur
    I["CF-2026-2876 TechOffice<br/>prévue le 17/11, reçue le 19/11"]
  end
  A --> D --> G --> H
  H -.->|budget à confirmer| M
  H -.->|commande : date inconnue| I
  I -.-> F
```

Le processus réel s'arrête à la réception du fournisseur le 19/11 : la remise à l'utilisateur, la validation du budget et la date de commande ne sont pas tracées, et Excel n'est pas à jour. Les flèches en pointillé indiquent une information non renseignée dans les pièces.

## Écarts entre la procédure et la pratique

Les écarts viennent de règles écrites mais non appliquées, et d'un manque : aucune règle ne fixe de délai ni de date de remise.

| Règle écrite (D3-IT-03-A) | Ce qui se passe réellement | Preuve |
| --- | --- | --- |
| Le demandeur fournit l'usage, la référence ou les caractéristiques, la quantité, la date souhaitée, le budget et la validation du manager. | Pour IT-2026-1881, les achats redemandent les caractéristiques et la validation le 06/11. Le 09/11, les caractéristiques sont reçues mais le budget est encore en attente. | D3-IT-03-C |
| La DSI contrôle la disponibilité des équipements. | Le 04/11, Excel indique PC-0473 « Disponible » alors qu'il est prêté à un collaborateur depuis le 02/11. | D3-IT-03-B, D3-IT-03-C (contrôle du stock au 04/11) |
| À l'attribution ou à la restitution, le gestionnaire de parc enregistre l'identifiant, l'utilisateur, la localisation et le statut. | Le prêt de PC-0473 (02/11) n'est pas saisi dans Excel au 04/11. | D3-IT-03-B |
| Statut « Restitué » : contrôle, puis réaffectation ou sortie. | PC-0475, restitué à la DSI le 03/11, reste « Affecté – Finance » dans Excel au 04/11. | D3-IT-03-B |
| Si le matériel doit être acheté, la demande suit le circuit ACH-01. | La demande d'achat DA-2026-0931 est créée le 05/11. Les dates de commande et de validation du budget ne sont pas renseignées. Réception fournisseur le 19/11, après la date souhaitée (16/11) et après la date initialement prévue (17/11). | D3-IT-03-C |
| Aucune règle écrite sur le délai ni sur la date de remise à l'utilisateur. | La date de remise des 3 portables n'est pas renseignée. La réception fournisseur ne vaut pas remise. | D3-IT-03-A, D3-IT-03-C |
| Le gestionnaire de parc enregistre chaque attribution ou restitution lors de l'événement. | Selon le directeur (Q12), l'inventaire est mis à jour par le manager ou l'utilisateur autorisé du département DSI, une fois tous les 6 mois. Cela concorde avec les 2 actifs faux au 04/11. | Notes d'entretien (Q12), D3-IT-03-B |
| Si le matériel doit être acheté, la demande suit le circuit ACH-01, avec la validation du manager. | Selon le directeur (Q13), une demande non standard nécessite aussi une validation de la finance ou des directions métiers. Cette étape n'est pas écrite dans D3-IT-03-A et son délai n'est pas connu. | Notes d'entretien (Q13), D3-IT-03-A |

**Entretien.** D'après nos notes : à Q12 (qui met à jour l'inventaire, et quand), le directeur indique que c'est le manager ou l'utilisateur avec l'autorisation (département DSI), une fois tous les 6 mois. À Q13 (demande non standard avec les achats), il indique qu'elle nécessite une validation auprès de la finance ou des directions métiers. Sur l'ensemble de l'entretien, il a surtout répondu « non » ou « je ne sais pas ».

## Matrice des pain points

Quatre pain points ressortent. La fréquence vient uniquement des pièces ; l'impact sur 5 est notre évaluation, à valider avec Amed pour la matrice consolidée.

| # | Pain point | Cause probable | Conséquence | Fréquence observée | Impact /5 (notre évaluation) |
| --- | --- | --- | --- | --- | --- |
| P1 | Demande incomplète au départ | Rien ne vérifie la demande avant l'envoi aux achats : caractéristiques et budget arrivent après coup | Allers-retours avec les achats ; au moins 15 jours calendaires entre la demande (04/11) et la réception (19/11) pour IT-2026-1881 | 1 cas documenté ; 26 % des demandes d'équipement incomplètes (dossier B3) | 4 |
| P2 | Budget validé tard | Le budget n'est pas demandé dès la demande ; un achat non standard demande aussi la validation de la finance ou des directions métiers (Q13) ; date de validation non renseignée | Budget encore en attente le 09/11, 5 jours après la demande | 1 cas documenté (IT-2026-1881) | 3 |
| P3 | Inventaire Excel pas mis à jour à chaque mouvement | Mise à jour manuelle, sans déclencheur ; selon le directeur (Q12), une fois tous les 6 mois par le manager ou l'utilisateur autorisé de la DSI | Stock affiché faux : un PC prêté apparaît disponible, un PC rendu apparaît affecté | 2 actifs sur 9 faux au 04/11 (extrait ciblé, non représentatif) ; 7 % d'écart (dossier B3) | 3 |
| P4 | Aucune date de remise à l'utilisateur | Pas de règle ni de champ pour cette date : D3-IT-03-A ne la prévoit pas | Délai de bout en bout impossible à mesurer | 1 cas documenté ; fréquence globale inconnue | 4 |

P1 et P2 ont la même racine : la demande part aux achats avant d'être complète. Le dossier B3 indique aussi 9 jours ouvrés en moyenne pour mettre du matériel à disposition ; son mode de calcul n'est pas connu.

## Besoins métier

Les besoins portent sur des règles claires et des données fiables, pas sur un nouvel outil.

| Besoin | Pour qui | Pain point couvert |
| --- | --- | --- |
| Savoir ce qu'il faut fournir pour qu'une demande soit acceptée du premier coup | Demandeur (par exemple la Direction Data & BI) | P1 |
| Faire valider le budget avant l'envoi aux achats | Demandeur, manager, achats | P2 |
| Ne pas redonner les mêmes informations aux achats | Demandeur, gestionnaire de parc, achats | P1, P2 |
| Connaître l'état de la demande et la date prévue de remise | Demandeur | P4 |
| Voir le stock réellement disponible | Gestionnaire de parc | P3 |
| Enregistrer une date de remise pour mesurer et piloter le délai | Directeur de la DSI | P4 |

## TO BE : le processus cible

Le processus cible vérifie la demande dès le départ, date la remise et met l'inventaire à jour à chaque mouvement, avec les outils actuels.

```mermaid
flowchart TD
  R0["Demande complète dès le départ<br/>6 champs obligatoires (budget et accord inclus)<br/>Changements 1, 2"]
  R1["Contrôle du stock<br/>inventaire à jour : statut réel de chaque actif<br/>Changements 5, 6"]
  R2{"Standard et en stock ?<br/>Gestionnaire de parc"}
  S["Oui : réservation<br/>après accord du manager"]
  R3["Non : achat par le circuit ACH-01<br/>demande déjà complète, sans aller-retour<br/>Changements 1, 2"]
  R4["Remise à l'utilisateur<br/>date de remise saisie dans la demande<br/>Changements 3, 4"]
  R5["Inventaire mis à jour<br/>identifiant, utilisateur, lieu, statut<br/>Changements 5, 6"]
  R6["Mesure<br/>délai, % de demandes incomplètes, % d'écart<br/>Changement 7"]
  R0 --> R1 --> R2
  R2 -->|Oui| S --> R4
  R2 -->|Non| R3 --> R4
  R4 --> R5 --> R6
```

Les numéros du schéma renvoient au tableau ci-dessous.

### Ce qui change

| # | Ce qui change | Option du benchmark | Pain point traité |
| --- | --- | --- | --- |
| 1 | Formulaire de demande avec les 6 champs de D3-IT-03-A obligatoires ; une demande incomplète n'est pas envoyée aux achats | A – Optimiser l'existant | P1 |
| 2 | Budget et accord du manager demandés dès la demande, avant l'envoi aux achats | A – Optimiser l'existant | P2, P1 |
| 3 | Une date à chaque étape (demande, DA, commande, réception, remise), visible par le demandeur | B – Intégrer les outils : relier la demande et la DA de l'ERP achats (faisabilité à vérifier) | P4 |
| 4 | Date de remise obligatoire pour fermer la demande | A – Optimiser l'existant | P4 |
| 5 | Inventaire mis à jour à chaque attribution ou restitution (au lieu d'une fois tous les 6 mois), avant de fermer la demande ; contrôle physique d'un échantillon chaque mois | A – Optimiser l'existant | P3 |
| 6 | Une seule saisie : l'attribution ou la restitution dans la demande met à jour le statut de l'actif | B – Intégrer les outils (faisabilité à vérifier) | P3 |
| 7 | Trois indicateurs suivis chaque mois : délai de bout en bout, demandes incomplètes, écart d'inventaire | A – Optimiser l'existant | P4 |

### Pourquoi l'option C n'est pas nécessaire

L'option C (remplacer l'outil) n'est pas nécessaire pour IT-03. Les causes relevées sont des règles déjà écrites mais non appliquées (champs obligatoires, enregistrement à chaque mouvement) et des données non mesurées. Aucune pièce ne montre que l'outil actuel ne peut pas les porter. Un nouvel outil ne remplirait pas non plus, seul, un inventaire que personne ne met à jour. L'option C est à reconsidérer si le test de l'option B montre que les outils ne peuvent pas être reliés ; à confronter avec le benchmark L8.

## KPI de réussite

Cinq indicateurs suivent IT-03. Les objectifs de 4 jours, moins de 5 % et moins de 1 % viennent du dossier B3 ; les autres objectifs sont nos propositions, à valider avec la direction.

| Indicateur | Valeur aujourd'hui | Objectif | Source de mesure |
| --- | --- | --- | --- |
| Délai de bout en bout (demande complète à remise) | Non mesuré. IT-2026-1881 : au moins 15 jours calendaires jusqu'à la réception (04/11 au 19/11), remise non datée. Dossier B3 : 9 jours ouvrés en moyenne, mode de calcul inconnu. | 4 jours ouvrés (dossier B3) | Date de création et date de remise saisies dans la demande |
| Demandes d'équipement incomplètes | 26 % (dossier B3) | Moins de 5 % (dossier B3) | Champ « complète à la création » dans la demande, relevé chaque mois |
| Écart d'inventaire (Excel contre constat physique) | 7 % (dossier B3) ; 2 actifs sur 9 dans l'extrait du 04/11 | Moins de 1 % (dossier B3) | Contrôle physique d'un échantillon comparé à Excel, chaque mois |
| Demandes fermées avec une date de remise | Non renseignée pour IT-2026-1881 ; fréquence globale inconnue | 100 % (proposition) | Une demande ne se ferme qu'avec la date de remise |
| Délai de validation du budget | Budget encore en attente 5 jours après la demande pour IT-2026-1881 ; date de validation non renseignée | À fixer avec la direction | Date de la demande et date de validation du budget |

## Zones d'incertitude

Ces questions restent sans réponse : le dossier et l'entretien ne les tranchent pas, donc nous ne les inventons pas.

- [ ] Q12 : qui est exactement « le manager ou l'utilisateur avec l'autorisation » (gestionnaire de parc ou autre rôle) ? Pourquoi seulement tous les 6 mois ?
- [ ] Les mises à jour se font-elles vraiment tous les 6 mois, ou aussi à chaque prêt ? Le prêt du 02/11 et le retour du 03/11 n'étaient pas saisis au 04/11.
- [ ] Quand le budget de la demande IT-2026-1881 a-t-il été validé, et par qui (finance ou direction métier, d'après Q13), et en combien de temps ?
- [ ] Quelle est la date de la commande CF-2026-2876 ?
- [ ] Quand les 3 portables ont-ils été remis à l'utilisateur ?
- [ ] Comment le délai de 9 jours ouvrés du dossier B3 est-il calculé (quelle date de début, quelle date de fin) ?
- [ ] Sur quelle base le dossier B3 donne-t-il 7 % d'écart d'inventaire ? L'extrait D3-IT-03-B (2 actifs sur 9) est ciblé et non représentatif.
- [ ] Quelles sont les étapes et les durées du circuit ACH-01 ?
- [ ] Existe-t-il un délai cible écrit pour une demande d'équipement ?
- [ ] L'outil de ticketing actuel peut-il rendre des champs obligatoires et se relier à l'ERP achats ? (condition de l'option B)
- [ ] Licences : le dossier B3 annonce 46 licences non utilisées, mais son tableau en montre 34 non attribuées ; hors périmètre de cette analyse, à clarifier.

**Pour la soutenance :** « Ces informations n'existent pas aujourd'hui ; notre première recommandation est justement de les mesurer. »
