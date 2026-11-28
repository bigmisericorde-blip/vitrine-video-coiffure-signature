> **Rectification après la demande de reprise de la logique du partenaire :** cet audit décrivait la situation avant les corrections de liaison. T3 dispose maintenant d’un guide JSON des 12 états utilisé par le parcours ; T4 dispose d’un plan JSON chargé par son moteur. Voir [LIAISONS-QUESTIONS-12-ECRANS-MONTAGE.md](LIAISONS-QUESTIONS-12-ECRANS-MONTAGE.md) pour la situation actuelle. Le rejet du schéma restaurant ne signifie pas que la logique de liaison ne pouvait pas être reprise pour la beauté.

# Audit complémentaire — liaison au projet du partenaire et musiques

## Conclusion importante

Les quatre ZIP beauté publiés au commit `82e1c8b46e54d3e2f15dadec6dc4618b3f9cbffe` sont des ateliers Web testés, **pas des paquets prouvés interchangeables avec le contrat ou le moteur du partenaire**. Les démonstrations Web et le fait d'avoir 4 prises × 3 états ne démontrent pas cette interchangeabilité. Il ne faut pas renommer un JSON ni copier le manifeste restaurant en faisant passer ses constantes pour un contrat beauté : cela masquerait des comportements contradictoires.

## Référence examinée

Dépôt `https://github.com/j9028379-hue/vitrine-video-t1-pilot`, branche principale vérifiée à `9d761f4f1f1f3ce1b0a3e9b66c76a5adab92a68b`. C'est bien le JSON restaurant référencé dans l'audit antérieur : `config/T1_special_menu_template_v1_0_0.json` et `schemas/T1_template_package.schema.json`. Son README précise que l'application Android n'est pas disponible et que la maquette navigateur n'est pas une validation Android. Le dépôt contient aussi un adaptateur et un moteur Python de référence ; leur existence ne prouve pas qu'ils exécutent les paquets beauté.

## Chaîne du partenaire

- Six champs commerçant : nom, produit, prix, whatsapp, quartier et accroche facultative ; ils sont associés aux cibles graphiques du manifeste.
- Quatre slots `captures.S1` à `captures.S4`. Chaque prise passe par A consigne, B enregistrement, C relecture : 12 états de capture distincts, et non 12 rushs. Le handoff définit les identifiants, liens vers les consignes, événements, navigation, reprise et passage au rendu.
- Durées fixes des prises : 6 / 8 / 7 / 9 secondes ; 720 × 1280, 30 i/s et 900 images. Le contrat de capture prévoit la présence d'audio, conservé à vitesse 1×. La timeline spéciale du paquet canonique comporte 14 plans, pas 12. Un autre fichier, `render_plan_v4_demo.json`, contient 12 plans ; ne pas confondre ces plans de montage avec les 12 états de capture.
- Le schéma de paquet est strict, notamment `template_id: T1`, identifiant restaurant constant, six champs, valeurs et coupes imposées, 14 plans. Le JSON de job, les contrats de résultat et d'erreur, l'ingestion et les critères de conformité sont séparés dans `schemas/` et `fixtures/`.

## Ce que font les ZIP beauté

| Lot | Capture et fichiers effectivement utilisés | Écart important avec le partenaire |
|---|---|---|
| T1 beauté | `config/t1-beaute.json` décrit cinq champs, S1–S4, 12 états et le chemin `ingenierie/plan.json` ; `assets/t2-render.worker.mjs` charge le contrat puis le plan et lie les prises au rendu. Prises 6/7/7/7 s. | 12 plans maison ; contrat différent, son des prises non assimilable à la politique partenaire, et interface / rendu Web. |
| T2 beauté | `gabarits/coiffure-t2/formulaire/questions.json`, `capture/guide.json` (12 états), `config/template.json` et moteur propre. S1–S4 : 6/7/7/7 s. L'outil renseigné est transmis au rendu corrigé. | Six champs et étapes proches en nombre, mais champs, contrat, séquencement, audio et durée des captures différents ; T2 accepte aussi le cas spécial à trois prises avec réutilisation S2 pour S3. |
| T3 beauté | `config.json#/contrat/prises`, `formulaire/questions.json`, `plan-t3-candidat.json`, `plan-durees-candidat.mjs`, `render.worker.mjs`. Quatre prises, 12 états ; durée variable et maximum de sortie audio de 899 images. | Pas de manifeste partenaire, timeline/ingestion variable et politique audio propres. Reprise locale optionnelle partielle, testée seulement en simulation. |
| T4 beauté | `formulaire/questions.json`, `capture/guide.json`, `config.json#/contrat` et `render.worker.mjs`. Quatre prises, 12 états ; minima 2 s, maxima 5/11/8/5,9 s, maximum de 29,9 s d'images. `ingenierie/contrat-t4.json` est descriptif, pas consommé par le moteur. | Huit réponses métier, durée variable, sous-titres manuels et autre politique sonore ; ce n'est pas le schéma restaurant. |

La comparaison par `jsonschema.Draft202012Validator` entre le schéma de paquet partenaire et respectivement `config/t1-beaute.json`, `gabarits/coiffure-t2/config/template.json`, `gabarits/coiffure-t3/ingenierie/contrat-t3.json`, `gabarits/coiffure-t4/ingenierie/contrat-t4.json` renvoie 35, 36, 36 et 36 erreurs de validation respectivement. Il s'agit des quatre documents testés, non d'une preuve qu'aucun adaptateur futur n'est possible ; ces documents ne sont simplement pas des instances du paquet restaurant. Les comptes d'erreurs dépendent du document et du validateur. Aucune intégration du moteur partenaire avec les quatre gabarits beauté n'a été exécutée ni prouvée.

Les champs de ville et lieu peuvent contenir le quartier, mais il n'y a pas de champ quartier indépendant. Les confirmations ou consentements ne sont pas des textes commerciaux à incruster. L'audit précédent `AUDIT-LIAISONS-BEAUTE.md` documente les valeurs fictives visibles et les corrections T2 outil / T4 public. Il n'établit pas que tous les cas possibles d'affichage et tous les appareils sont validés.

## Musiques : fichiers présents dans les ZIP

Lecture des répertoires des ZIP puis contrôle de chaque ressource extraite avec `ffprobe` :

| ZIP | Ressources locales | Contrôle |
|---|---|---|
| T1 | `media/afrobeat/fma-265362.mp4`, `fma-279236.mp4`, `fma-279237.mp4`, `fma-279239.mp4` | Ces quatre fichiers sont des MP4, non des fichiers MP3 séparés ; chacun contient une piste AAC 48 kHz et dure 30,000 s. |
| T2 | `audio/music/fonds/A.m4a`, `B.m4a`, `C.m4a`, `D.m4a` | Quatre pistes AAC 48 kHz, 30,000 s. |
| T3 | `coiffure-t3/audio/01.flac` à `04.flac` | Quatre pistes FLAC 48 kHz, 30,000 s. |
| T4 | `coiffure-t4/audio/02.flac`, `03.flac`, `06.flac`, `09.flac` | Quatre pistes FLAC 48 kHz, 30,000188 s chacune ; le moteur adapte la musique à la durée du film. |

Les tests antérieurs ont produit depuis les ZIP extraits un MP4 avec piste audio pour chacun des quatre gabarits : T1 30,000 s, T2 30,000 s, T3 29,952 s, T4 23,018667 s, conteneur compris. Ils ne prouvent pas l'écoute subjective de toutes les pistes et variantes ni les droits de diffusion des images ou l'absence de réclamation Content ID. Les licences et crédits figurent dans les ZIP ; respecter les crédits et vérifier les droits des images et autres tiers avant publication.

**Rotation différente** : `docs/T1_MUSIC_INTEGRATION.md` du partenaire prévoit quatre pistes précises, l'ordre strict 1→2→3→4→1, un état persistant et la mise à jour seulement après succès. Les catalogues beauté et leurs sélections ne sont pas ces quatre pistes ; T3/T4 conservent un `last` en mémoire de page et n'appliquent pas le même contrat persistant strict. Une correspondance ou une nouvelle politique musicale doit être convenue et testée, pas simplement supposée.

## Ce qu'il reste à décider et à tester

Le schéma restaurant verrouille des valeurs et un montage qui entrent en conflit avec les gabarits beauté. Pour une intégration exacte sans casser les films validés, le partenaire doit fournir ou convenir d'un contrat beauté versionné (extension du moteur ou adaptateur, mapping complet des champs et captures, règles audio et durées), puis permettre des essais du vrai moteur cible, notamment rejet des erreurs, rendu des quatre variantes, reprise et tests sur appareil Android. Recopier le schéma restaurant sans modification du moteur ne résout pas cette incompatibilité. Aucune modification supplémentaire du rendu ni nouvelle release ZIP n'a été faite lors de cet audit : les liens restent ceux de la release Web `audit-beaute-82e1c8b`.

## Accès

Les quatre ZIP et quatre démonstrations finales ont été partagés en lecture par lien, sans indexation. Les pages Drive ont répondu sans session. Les quatre liens directs GitHub ont été téléchargés intégralement sans authentification : HTTP 200 et empreintes SHA-256 identiques aux quatre ZIP locaux. Les ZIP locaux ont été contrôlés précédemment et utilisés pour les quatre exports. Les dossiers historiques n'ont pas été ouverts au public en bloc.
