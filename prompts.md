# Journal des prompts – TP Site vitrine « Studio Reprise »

**Auteur** : Lucas – M2 MELS, Université Paris Nanterre
**LLM utilisé** : Claude (Anthropic), modèle Claude Opus 5.5, via claude.ai
**Période** : décembre 2026

> ⚠️ À compléter et à personnaliser avant le rendu. Les passages entre [crochets] sont à remplir avec **tes propres** vérifications et corrections. L'enseignant évalue ton esprit critique : ajoute ce que tu as réellement testé, modifié ou refusé.

---

## Étape 1 – Stratégie (thème, cible, proposition de valeur)

**Prompt 1**
> Voici le sujet de mon TP (PDF joint). Aide-moi à faire ce travail. Je veux un site vitrine pour un coach ou une salle de sport, que je mettrai en ligne sur GitHub.

**Analyse** : Le LLM a proposé un studio de coaching fictif à Nanterre qui vise les actifs de La Défense, avec une proposition de valeur centrée sur des séances de 45 min en petit groupe. Il a volontairement évité de reprendre l'exemple du sujet (coach running à Lyon). [Pourquoi ce positionnement te paraît cohérent, ce que tu as changé : nom, persona, prix…]

**Prompt 2**
> Construis un persona principal B2C et un persona secondaire B2B pour ce studio, avec âge, profession, niveau, besoins, freins, habitudes numériques et canaux. Propose aussi 2 à 3 objectifs SMART sur 3 mois.

**Analyse** : Le LLM a produit les personas Sophie (cadre à La Défense) et Karim (RH). [Vérifie que les tarifs proposés (69 €/mois, 60 € la séance individuelle) sont cohérents avec des studios réels du 92 : compare 2 ou 3 concurrents et note ce que tu as trouvé.]

## Étape 2 – Pipeline et KPI

**Prompt 3**
> Propose un pipeline de conversion en 6 étapes et 6 à 8 KPI avec formule, cible à 3 mois, outil et fréquence. Les chiffres doivent être cohérents entre le pipeline, les KPI et les objectifs SMART.

**Analyse** : Dans une première version, les chiffres ne concordaient pas : 800 visiteurs × 3 % donnent 24 leads, pas 25. Le LLM a recalculé avec une base de 850 visiteurs par mois. Il a aussi corrigé la capacité du studio (20 cours par semaine et non 23, après comptage du planning). [Refais les calculs toi-même : 850 × 3 % ; 25 × 60 % ; 15 × 60 % ; 9 × 55 % ; CPL = 600 € ÷ 75 ; CAC = 600 € ÷ 15. Prépare la justification orale du taux de 3 %.]

## Étape 3 – Code HTML/CSS

**Prompt 4**
> Génère un site statique de 7 pages (index, coach, offres, tarifs, contact, informations, formulaire) avec une seule feuille css/style.css, un menu identique sur toutes les pages, un design adaptatif (viewport + media queries, menu burger sans JavaScript), sans police ni ressource externe, et des boutons d'appel à l'action visibles.

**Analyse** : Le code a été généré puis testé par captures d'écran sur ordinateur (1280 px) et sur smartphone (390 px). Un bug d'affichage a été repéré dans l'illustration « petit groupe » : un personnage apparaissait coupé dans l'angle. Il venait d'un élément SVG mal placé et a été corrigé. Tous les liens internes ont été vérifiés automatiquement. [Ajoute tes propres tests : ouvrir index.html en double-cliquant, tester chaque lien du menu sur chaque page, tester sur ton téléphone via GitHub Pages.]

## Étape 4 – Images

**Prompt 5**
> Crée des illustrations légères et libres de droits pour le site (accueil, coach, cours en petit groupe, entreprise), avec un texte alternatif pour chacune.

**Analyse** : Le LLM a généré 4 illustrations au format SVG (moins de 3 Ko chacune), ce qui règle à la fois la question des droits et celle du poids. Les sources sont indiquées sur la page « FAQ & contact > Crédits ». [Si tu remplaces des illustrations par des photos Unsplash ou Pexels, indique ici l'URL et la licence de chaque photo.]

## Étape 5 – Google Forms

**Prompt 6**
> Propose les questions du Google Forms (6 à 12), cohérentes avec la définition du lead et la qualification chaud/tiède/froid, avec consentement RGPD.

**Analyse** : La première proposition comptait 15 champs, au-delà de la limite de 12. Elle a été réduite en supprimant l'âge, le niveau et le téléphone (minimisation des données). La page Informations a ensuite été mise à jour pour rester cohérente avec le formulaire. [Colle ici le lien de ton formulaire et confirme que tu l'as testé depuis un autre compte Google.]

---

## Ce que j'ai vérifié ou corrigé moi-même

- [ ] Prix comparés avec des studios réels du secteur
- [ ] Calculs du pipeline et des KPI refaits à la main
- [ ] Lien Google Forms remplacé dans formulaire.html (bouton et iframe)
- [ ] Formulaire testé depuis un autre compte Google
- [ ] Site testé sur ordinateur et sur smartphone
- [ ] Textes relus, formulations génériques supprimées
- [ ] [Autre correction personnelle]
