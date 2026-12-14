# Google Forms – Studio Reprise (à recopier dans Google Forms)

**Titre du formulaire** : Réservez votre séance d'essai – Studio Reprise
**Description** : 2 minutes pour nous parler de vous. Particuliers : première séance offerte. Entreprises : devis gratuit sous 5 jours. Réponse sous 48 h ouvrées.

Le formulaire compte **12 questions**, dont un consentement obligatoire et une inscription facultative à la newsletter.

Paramètres à vérifier : **Paramètres > Réponses > décocher « Limiter à 1 réponse »** et **ne pas restreindre aux utilisateurs de ton organisation**. Sinon, le formulaire demande une connexion et ne pourra pas être évalué.

---

### Section 1 : Vous

1. **Prénom et nom**. Réponse courte. *Obligatoire.*
2. **Adresse e-mail**. Réponse courte, avec validation « Adresse e-mail ». *Obligatoire.*
3. **Vous êtes…**. Choix multiples. *Obligatoire.*
   - Un particulier
   - Une entreprise (RH, qualité de vie au travail, CSE)
4. **Ville**. Liste déroulante : Nanterre / Puteaux / Courbevoie / Rueil-Malmaison / Je travaille à La Défense / Autre

### Section 2 : Votre besoin

5. **Quel est votre objectif principal ?** Choix multiples. *Obligatoire.*
   - Reprendre le sport après une longue pause
   - Soulager mon dos ou améliorer ma posture
   - Perdre du poids ou me tonifier
   - Préparer une course ou un objectif sportif
   - Proposer du sport à mes salariés
6. **Quelle formule vous intéresse ?** Cases à cocher : Petit groupe / Coaching individuel / Coaching en entreprise / Je ne sais pas encore
7. **Quand souhaitez-vous commencer ?** Choix multiples *(sert à classer le lead : chaud / tiède / froid)*
   - Dans les 2 prochaines semaines
   - Dans le mois
   - D'ici 1 à 3 mois
   - Je me renseigne simplement
8. **Budget mensuel envisagé**. Choix multiples : moins de 50 € / 50-100 € / 100-200 € / plus de 200 € / Budget entreprise (sur devis)

### Section 3 : Pour vous recontacter

9. **Créneau préféré pour vos séances**. Cases à cocher : Matin (7h-9h) / Midi (12h-14h) / Soir (18h-21h) / Samedi matin
10. **Comment avez-vous connu Studio Reprise ?** Choix multiples : Instagram / Recherche Google ou Google Maps / LinkedIn / Recommandation d'un proche ou d'un collègue / Flyer ou affiche / Autre
11. **Consentement**. Case à cocher unique. *Obligatoire.*
    - ☐ J'accepte que Studio Reprise utilise ces informations pour me recontacter au sujet de ma demande. Elles sont conservées 3 ans au maximum. Je peux demander leur suppression à contact@studio-reprise.fr.
12. **Newsletter**. Case à cocher. *Facultatif.*
    - ☐ Je souhaite recevoir la newsletter mensuelle (conseils, planning, places disponibles).

---

**Message de confirmation** (Paramètres > Présentation) :
> Merci ! Votre demande est bien enregistrée. Inès vous recontacte sous 48 h ouvrées pour fixer votre séance d'essai (ou préparer votre devis). À très vite au studio !

**Suivi des leads** : onglet Réponses > icône Google Sheets > « Créer une feuille de calcul ». Ajoute ensuite à la main les colonnes `Statut (chaud/tiède/froid)`, `Date du 1er contact`, `Essai réalisé (oui/non)` et `Client (oui/non)`. Elles servent à calculer tes KPI.

**Intégrer le lien dans le site** : dans le fichier `formulaire.html`, remplace les **deux** occurrences de `https://forms.gle/REMPLACER_PAR_TON_LIEN` :
- celle du bouton, par le lien court (Envoyer > icône lien) ;
- celle de l'`<iframe>`, par le lien d'intégration (Envoyer > icône `< >`, copie seulement l'URL qui suit `src="`). Si tu ne veux pas d'iframe, supprime simplement la balise.
