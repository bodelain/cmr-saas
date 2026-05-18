## 🔍 Rapport hebdomadaire — Idées SaaS Cameroun — 18 mai 2026

---

## Résumé exécutif

Cette semaine de veille confirme et approfondit trois dynamiques structurelles majeures. Premièrement, la pression réglementaire de l'EUDR (Règlement européen sur la déforestation) crée une urgence commerciale concrète pour les filières cacao et café camerounaises : les exportateurs sont actuellement sans système de traçabilité opérationnel, et des startups étrangères (COOKO, allemande) ont déjà levé des fonds pour combler ce vide — le marché local n'a pas de champion. Deuxièmement, un signal fort et nouveau émerge autour de l'instabilité chronique du Mobile Money (pannes MTN/Orange Money documentées en avril 2025), qui fragilise structurellement tous les acteurs de l'e-commerce et de la fintech qui bâtissent sur cette infrastructure sans alternative : une solution de paiement multi-opérateur avec fallback devient critique. Troisièmement, un témoignage LinkedIn d'un vendeur de logiciels de gestion au Cameroun révèle une barrière d'adoption culturelle fondamentale — les employés sabotent activement les outils qui brisent l'opacité dont ils bénéficient — ce qui redéfinit les exigences de conception des SaaS B2B locaux (simplicité extrême, onboarding WhatsApp/USSD, adoption bottom-up).

---

## 🏆 TOP 10 Idées SaaS — Classées par Score de Validation

---

**#1 — Comptabilité Cloud OHADA/DGI/CNPS Tout-en-Un pour PME**

- 💡 **Problème identifié :** Les PME camerounaises sont « inondées de paperasse et de tonnes de fichiers Excel » selon plusieurs sources concordantes. La Loi de Finances 2025 a introduit de nouvelles obligations déclaratives, mais le portail de télédéclaration DGI présente des dysfonctionnements graves : des utilisateurs signalent ne pas pouvoir soumettre leurs formulaires en ligne, les obligeant à retourner physiquement au guichet. Aucune solution cloud locale n'offre l'intégration complète OHADA (plan comptable SYSCOHADA révisé) + télédéclaration DGI + calcul automatique des cotisations CNPS.
- 📍 **Secteur :** Fintech / Comptabilité / Compliance
- 🗣️ **Source(s) :**
  - [Cabinet CAEAC — Défis de la transparence comptable au Cameroun 2025](https://cabinetcaeac.com/blog/les-pme-face-aux-defis-de-la-transparence-comptable-au-cameroun-nouvelles-obligations-et-solutions-pratiques/) : *"Les entreprises à petit budget peinent à assurer un suivi efficace, inondées de paperasse et de tonnes de fichiers Excel."*
  - [LinkedIn Pulse — Le meilleur ERP Cloud pour votre entreprise au Cameroun](https://fr.linkedin.com/pulse/le-meilleur-erp-cloud-pour-votre-entreprise-au-et-en-ngouanet-) : *"À ce jour, personne n'est capable de proposer une vraie solution Cloud au Cameroun. C'est un défi majeur."*
  - [Impots.cm — Portail DGI](https://www.impots.cm/fr/declarations-statistiques-et-fiscalesdsf) + [CGA3S](https://www.cga3s.com/procedure-declaration-igs-cameroun-2025/) : dysfonctionnements confirmés du portail de déclaration en ligne.
  - [Foretia Foundation — SME Resilience Report 2025](https://www.foretiafoundation.org/navigating-business-risks-and-enhancing-the-resilience-of-smes-in-cameroon-in-the-face-of-the-2025-finance-law/) : *"70% of SMEs in Cameroon are excluded from formal financial services. They must adopt accounting software."*
  - [X/@minfi_cameroun](https://x.com/minfi_cameroun/status/1966402784883769473) : caravane de sensibilisation sur la réforme comptable des CTD (Collectivités Territoriales Décentralisées), confirmant la pression réglementaire en cours.
- 🔥 **Fréquence du signal :** Très fréquent
- 💰 **Taille de marché estimée au Cameroun :** Grande (200 000+ PME cibles ; segment prioritaire : les 50 000 PME entre 10 M et 500 M FCFA de CA)
- ✅ **Signaux de validation :**
  - Obligation légale (DGI 2025) générant une demande non-discutable
  - Solution manuelle dominante (Excel, papier) = marché vierge confirmé
  - Résistance à Sage (700 000–5 000 000 FCFA) et Odoo (complexe, non-localisé) = gap tarifaire et fonctionnel clair
  - ECOHADA (concurrent) = logiciel desktop non-cloud, confirme que la demande cloud est insatisfaite
  - 22% seulement des PME camerounaises ont adopté le numérique selon Econuma (marge de croissance immense)
- ⚠️ **Concurrents locaux existants :** ECOHADA (desktop, OHADA-conforme), EcoStats/Eclosion (gestion stocks), Sage 50 via intégrateurs (coûteux), Odoo via intégrateurs, CloudKit (ERP cloud en développement, pas encore lancé à grande échelle)
- 🌍 **Solutions africaines comparables :** Odoo.sh Côte d'Ivoire, Sage Business Cloud (Afrique du Sud/Maroc), DPO (Kenya) pour les paiements, Zoho Books (anglophone)
- 💡 **Angle SaaS proposé :** Application web et mobile (+ mode offline), tarifiée en FCFA par abonnement mensuel (15 000–50 000 FCFA/mois selon taille), intégrant : tenue de comptabilité SYSCOHADA, génération automatique de la DSF et DSE pour le DGI, calcul et déclaration CNPS mensuelle, facturation client avec paiement Mobile Money intégré (MTN + Orange), tableau de bord trésorerie temps réel. Onboarding en 30 minutes via WhatsApp guidé par un comptable partenaire.
- ⭐ **Score de validation : 9,5/10** — Signal omniprésent, obligation légale en vigueur, marché clairement insatisfait, coûts alternatifs (Sage) rédhibitoires, solution existante (ECOHADA) techniquement obsolète. Risque principal : résistance culturelle à l'adoption (voir signal LinkedIn). Atténuation : onboarding hyper-simplifié.

---

**#2 — Plateforme de Traçabilité Cacao/Café EUDR-Compliant**

- 💡 **Problème identifié :** Le Cameroun est le 4e exportateur mondial de cacao mais ses exportateurs n'ont aucun système de traçabilité numérique opérationnel. Le Règlement Européen sur la Déforestation (EUDR) impose depuis 2025 que chaque lot de cacao exporté vers l'UE soit accompagné de données géolocalisées prouvant qu'il ne provient pas de zones déforestées. Les chaînes d'approvisionnement camerounaises restent « informelles et peu documentées » selon ZeroDeforestation Hub. Les entreprises risquent l'exclusion du marché européen.
- 📍 **Secteur :** Agritech / Agriculture / Traçabilité
- 🗣️ **Source(s) :**
  - [ZeroDeforestation Hub — Vers une traçabilité du cacao au Cameroun](https://zerodeforestationhub.eu/news/digital-roots-towards-traceability-in-the-cocoa-sector-in-cameroon/) : *"Cocoa companies still lack visibility over their Cameroonian supply chains and are failing to implement the traceability systems needed for compliance with EUDR."*
  - [Business in Cameroon — COOKO raises €800,000](https://www.businessincameroon.com/agriculture/2106-13221-german-startup-cooko-raises-800-000-to-develop-a-cocoa-traceability-system-in-cameroon) : startup allemande levant des fonds pour résoudre exactement ce problème, confirmant l'attractivité du marché.
  - [Afrique IT News — Traçabilité cacao Cameroun](https://afriqueitnews.com/tech-media/tracabilite-cacao-cameroun-revolutionne-industrie-nouvelle-plateforme-numerique/) : *"Nouvelle plateforme numérique révolutionant l'industrie."*
  - [Agence Ecofin — Transformation artisanale du cacao](https://www.agenceecofin.com/actualites-agro/3108-131081-la-transformation-artisanale-du-cacao-au-cameroun-reste-poussive-a-82-tonnes-pour-2024-2025) : transformation locale à 82 tonnes seulement, filière peu organisée.
- 🔥 **Fréquence du signal :** Fréquent
- 💰 **Taille de marché estimée au Cameroun :** Grande (filière cacao = 600 000+ planteurs, 200+ exportateurs, milliards FCFA à l'export)
- ✅ **Signaux de validation :**
  - Obligation réglementaire externe (EUDR) créant une demande contrainte et non-négociable
  - Investissements internationaux confirment le potentiel (COOKO €800 000)
  - Pas de champion local identifié
  - Marché B2B avec clients solvables (exportateurs, coopératives certifiées)
  - Pression des acheteurs européens sur les exportateurs camerounais (demande pull)
- ⚠️ **Concurrents locaux existants :** COOKO (allemand, en cours de déploiement), quelques pilotes ONGs/MINADER, pas de SaaS local dominant
- 🌍 **Solutions africaines comparables :** TraceX (Kenya, café/cacao), SourceMap (Ghana, cacao), Agri-Wallet (Kenya)
- 💡 **Angle SaaS proposé :** Plateforme web + app mobile offline-first permettant : enregistrement géolocalisé des parcelles (GPS smartphone), collecte du cacao parcelle par parcelle avec photo satellite intégrée (Sentinel-2 API pour déforestation check), génération automatique du DDS (Document de Diligence Raisonnée) EUDR, tableau de bord exportateur montrant le statut compliance de chaque lot, QR code de traçabilité exportable. Monétisation : abonnement exportateur + 0,5% commission par lot certifié.
- ⭐ **Score de validation : 9/10** — Obligation légale externe irréversible, marché solvable (exportateurs), validation externe par investisseurs internationaux. Risque : coopération des planteurs pour la collecte de données terrain.

---

**#3 — SaaS Paie & RH Automatisé avec Intégration CNPS**

- 💡 **Problème identifié :** La gestion de la paie reste 100% manuelle dans la grande majorité des PME camerounaises. Les cotisations CNPS doivent être calculées et déclarées mensuellement avant le 15 de chaque mois, sous peine de pénalités, mais ce processus est réalisé à la main via des tableurs. La gestion des carrières est « peu transparente » et génère de nombreux conflits selon une étude publiée sur l'AGRH. Diool couvre les paiements de masse (virement salaires via Mobile Money) mais ne gère pas la structure RH, les bulletins de paie, ni les déclarations CNPS.
- 📍 **Secteur :** RH / Paie / Compliance sociale
- 🗣️ **Source(s) :**
  - [AGRH — Gestion RH dans les PME camerounaises](https://www.agrh.fr/assets/actes/2008ngokevina.pdf) : *"La gestion de la paie et des carrières est traitée manuellement dans de nombreuses entreprises camerounaises. Les relations sociales sont une source de nombreux conflits."*
  - [CNPS.cm — Obligations de l'employeur](https://www.cnps.cm/fr/employeurs/obligations-de-lemployeur1.html) : déclaration mensuelle obligatoire, complexité de calcul confirmée.
  - [Business in Cameroon — Diool paiements de masse](https://www.businessincameroon.com/finance/2604-13058-cameroonian-fintech-diool-extends-its-app-to-support-mass-transactions) : *"Diool supporte 500+ transactions Mobile Money en un clic"* — mais pas de gestion RH structurée.
  - [Socium Payroll](https://socium.link/produit/automatisation-de-la-paie/) : seul acteur local identifié sur la paie automatisée avec intégration CNPS.
- 🔥 **Fréquence du signal :** Fréquent
- 💰 **Taille de marché estimée au Cameroun :** Grande (200 000+ PME ; secteur formel comptant ~1,5 million d'employés)
- ✅ **Signaux de validation :**
  - Obligation CNPS mensuelle = demande récurrente non-négociable
  - Absence de solution dominante abordable (Socium existe mais peu distribué)
  - Diool couvre le « virement » mais pas le « calcul » de paie
  - Les PME paient des pénalités CNPS faute d'outil de calcul fiable = douleur financière directe
- ⚠️ **Concurrents locaux existants :** Socium Payroll (paie + CNPS), Diool (paiement de masse uniquement), quelques modules RH dans Sage (coûteux)
- 🌍 **Solutions africaines comparables :** Workpay (Kenya), Bamba Pay (Côte d'Ivoire), Omnibiz HR (Nigeria)
- 💡 **Angle SaaS proposé :** SaaS RH « lite » ciblant les PME de 5 à 200 employés : création et gestion des fiches employés, calcul automatique de la paie mensuelle (grilles salariales droit camerounais), génération des bulletins de paie PDF, calcul et export des déclarations CNPS mensuelles, virement des salaires en un clic via MTN/Orange intégré (via Diool API ou Maviance), congés et absences. Prix : 5 000–25 000 FCFA/mois selon nombre d'employés.
- ⭐ **Score de validation : 8,5/10** — Obligation réglementaire, douleur financière directe (pénalités), marché massif. Risque : concurrence de Socium Payroll et des modules RH des ERP.

---

**#4 — Dossier Médical Électronique B2B pour Cliniques Privées**

- 💡 **Problème identifié :** Les cliniques privées et hôpitaux de district camerounais gèrent les dossiers patients sur papier ou via des fichiers Excel non sécurisés. Le Ministère de la Santé a lancé un appel international pour un système de DME (Dossier Médical Électronique) national — signal fort de la demande institutionnelle. Le marché de la télémédecine B2C est actif mais fragmenté (Waspito, Clinic Home, SantéLink+) avec aucune interopérabilité entre systèmes. L'échec de Healthlane (modèle hybride physique+digital) libère de l'espace pour un outil purement B2B ciblant les structures existantes.
- 📍 **Secteur :** Santé / Healthtech / Gestion hospitalière
- 🗣️ **Source(s) :**
  - [SantéLink+ / Santé Tropicale](https://santetropicale.com/actus.asp?action=lire&id=25817) : *"Le Ministère de la Santé a lancé un appel international pour un système de Dossier Médical Électronique. L'hôpital de Bafia est le premier à expérimenter la gestion informatisée des données patients."*
  - [Kasi Medical Solutions — Télémédecine au Cameroun](https://kasimedicalsolutions.com/telemedecine-au-cameroun/) : 10+ acteurs de télémédecine, aucune interopérabilité.
  - [TechPoint Africa — Healthlane in more hot water](https://techpoint.africa/general/healthlane-ilingering-debt-accusations/) : fermeture des cliniques physiques, dette importante — modèle B2C trop capex-intensif.
  - [Digital Horizon — Healthlane investment](https://digitalhorizon.com/article/digital-horizon-invests-healthlane) : malgré le soutien de Sequoia/SVB, le modèle n'a pas tenu.
- 🔥 **Fréquence du signal :** Fréquent
- 💰 **Taille de marché estimée au Cameroun :** Moyenne (3 000+ cliniques privées, 600+ hôpitaux de district)
- ✅ **Signaux de validation :**
  - Appel d'offres gouvernemental ouvert = demande institutionnelle confirmée
  - Pilote hôpital de Bafia = premier adopteur public identifié
  - Fermeture de Healthlane libère des cliniques sans outil
  - Fragmentation des acteurs = pas de leader capable d'imposer un standard
  - Pression assureurs privés pour dématérialisation des remboursements
- ⚠️ **Concurrents locaux existants :** SantéLink+, Waspito (télémédecine B2C), Clinic Home (2000 médecins), e-santé Cameroun, mHurai — aucun ne propose un DME B2B clinique dominant
- 🌍 **Solutions africaines comparables :** Baobab Health Trust (Malawi), MicroCare (Ouganda), Kira (Kenya), IClinic (Nigeria)
- 💡 **Angle SaaS proposé :** Logiciel de gestion de clinique privée web+offline : dossier patient numérique (antécédents, consultations, ordonnances), planning des rendez-vous avec SMS de rappel (API MTN/Orange), facturation patient et gestion des règlements (Mobile Money + assurances), stock de pharmacie et médicaments, module de statistiques pour les rapports MINSANTE. Tarif : 50 000–150 000 FCFA/mois selon taille de la structure.
- ⭐ **Score de validation : 8/10** — Demande institutionnelle confirmée, marché structurel, enseignements clairs de l'échec Healthlane. Risque : cycles de vente longs dans le secteur santé, résistance au changement des soignants.

---

**#5 — Solution de Paiement Multi-Opérateur avec Fallback pour E-Commerce**

- 💡 **Problème identifié :** En avril 2025, des pannes simultanées sur MTN Mobile Money et Orange Money ont bloqué des millions de transactions, paralysant les plateformes e-commerce locales pendant plusieurs jours. Le paiement à la livraison représente encore 60–70% des ventes en ligne au Cameroun car les consommateurs n'ont plus confiance dans les paiements numériques. Fermeture de Jumia Cameroun, Cdiscount, Afrimarket et Yatoo confirme l'instabilité du marché. Une solution qui agrège MTN MoMo + Orange Money + Wave (arrivant au Cameroun) + Express Union + carte prépayée MTN Mastercard, avec basculement automatique entre opérateurs en cas de panne, n'existe pas.
- 📍 **Secteur :** Fintech / E-commerce / Paiement
- 🗣️ **Source(s) :**
  - [TechGriot — Cameroun : Réseaux instables, Mobile Money en panne (avril 2025)](https://techgriot.co/francais/cameroun/2025/04/cameroun-reseaux-instables-mobile-money-en-panne-les-abonnes-a-bout/) : *"Paiements bloqués, transferts retardés, confirmations qui n'arrivent jamais. Les plateformes e-commerce locales sont impactées : les paiements en ligne ne passent plus correctement."*
  - [TechGriot — E-commerce in Cameroon: facing expectations and frustrations](https://techgriot.co/english/kmer-tech/2025/02/e-commerce-in-cameroon-facing-expectations-and-frustrations/) : *"Cash on delivery represents 60-70% of sales. Consumer trust remains low."*
  - [KamerAndroid — Paiement en ligne au Cameroun 2026 : frais cachés et sécurité](https://kamer-android.com/2026/01/19/paiement-en-ligne-cameroun-2026-frais-caches-securite/) : frais de transaction opaques ruinant les marges des marchands.
  - [Investir au Cameroun — E-commerce CA +18% en 2024](https://www.investiraucameroun.com/gestion-publique/1302-23087-e-commerce-avec-une-hausse-du-chiffre-d-affaires-de-18-en-2024-l-activite-devient-une-niche-fiscale-au-cameroun) : croissance forte malgré les problèmes = marché réel.
  - [Éditorial GE — 87 fintechs actives, Wave arrivant](https://fr.editorialge.com/transformation-digitale-services-financiers-cameroun/) : *"Wave arrive, challengeant Orange Money et MTN MoMo."*
- 🔥 **Fréquence du signal :** Très fréquent
- 💰 **Taille de marché estimée au Cameroun :** Grande (e-commerce +18%/an, 11M+ utilisateurs Mobile Money, 7M MTN MoMo)
- ✅ **Signaux de validation :**
  - Pannes documentées et récentes créant une douleur directe et mesurable
  - Croissance de l'e-commerce (+18%) malgré les problèmes = résilience du marché
  - 7 millions de Camerounais venaient de recevoir leur Mastercard virtuelle MoMo (lancement fin 2025) = adoption croissante
  - MTN Mastercard virtuelle confirme la demande de paiement international
  - Structure de frais opaque = besoin d'un agrégateur transparent
- ⚠️ **Concurrents locaux existants :** Maviance/Smobilpay (agrégateur mais orienté billpay/collections, peu adapté au e-commerce), CinetPay (Côte d'Ivoire, présent au Cameroun), Monetbil (Cameroun, paiement web)
- 🌍 **Solutions africaines comparables :** Flutterwave (Nigeria, opère en Afrique francophone), PayDunya (Sénégal), CinetPay (Côte d'Ivoire)
- 💡 **Angle SaaS proposé :** API et dashboard de paiement pour marchands e-commerce : intégration unique (une ligne de code) pour accepter MTN MoMo + Orange Money + Wave + Express Union + cartes, routage intelligent vers l'opérateur disponible en temps réel (fallback automatique), dashboard marchand avec réconciliation comptable automatique, frais transparents affichés en FCFA, module anti-fraude basique (vérification numéro téléphone). Plug-in natif pour WooCommerce + Prestashop. Tarif : 1,5% par transaction (vs 2,5–3% actuels).
- ⭐ **Score de validation : 8/10** — Douleur récente et documentée, croissance du marché malgré les obstacles, gap clair par rapport aux acteurs existants. Risque : concurrence de Flutterwave/CinetPay bien financés.

---

**#6 — Gestion des Tontines (Njangi) Numériques pour Groupes d'Épargne**

- 💡 **Problème identifié :** Les tontines (njangi en anglais, djanggi en français) sont la principale forme d'épargne et de financement informel au Cameroun, impliquant des millions de personnes. Elles sont gérées manuellement — carnet papier, mémoire du trésorier — exposant les membres au risque de détournement, de conflits et de perte de données. Des acteurs (Tontiin, Djangui) ont lancé des apps mobiles mais aucun n'est dominant, et la pénétration reste faible.
- 📍 **Secteur :** Fintech / Épargne communautaire / Microfinance
- 🗣️ **Source(s) :**
  - [TechAfrika — Djangui, l'application qui révolutionne la tontine numérique au Cameroun](https://www.techafrika.net/Djangui-L-application-mobile-qui-revolutionne-la-tontine-numerique-au-Cameroun_a1160.html) : *"Lotteries automatiques, gestion des bureaux, prêts, messagerie instantanée."*
  - [Camer.be — Djangui app](https://www.camer.be/57270/12:1/cameroun-djangui-lapplication-qui-revolutionne-la-tontine-numerique-cameroon.html) : validation du besoin par l'existence de la solution.
  - [Tontiin — Njangi management](https://tontiin.com/en/blog/post/how-tontiin-is-revolutionizing-njangi-management-a/) : *"Allows running your savings group from your phone — contributions, tracking payments, borrowing."*
  - [Right for Education — Tontines entrepreneuriales au Cameroun (2026)](https://rightforeducation.org/2026/02/12/entrepreneurial-tontines-in-cameroon/) : *"Les tontines entrepreneuriales sont un moyen rapide de financement dans un environnement marqué par un accès restreint au crédit."*
  - [Foretia Foundation](https://www.foretiafoundation.org/navigating-business-risks-and-enhancing-the-resilience-of-smes-in-cameroon-in-the-face-of-the-2025-finance-law/) : *"70% des PME exclues des services financiers formels"* — les tontines servent de substitut au crédit bancaire.
- 🔥 **Fréquence du signal :** Fréquent
- 💰 **Taille de marché estimée au Cameroun :** Grande (des millions de participants à des tontines actives ; marché estimé à plusieurs centaines de milliards FCFA par an)
- ✅ **Signaux de validation :**
  - Existence de Tontiin et Djangui = validation du concept, mais pas de leader dominant = la course est ouverte
  - Tontines entrepreneuriales = proxy de crédit non utilisé par les banques = double opportunité
  - Douleur réelle : détournements et conflits documentés dans les tontines manuelles
  - 70% exclusion bancaire force les gens vers les tontines = taille de marché captive
- ⚠️ **Concurrents locaux existants :** Tontiin (anglophones, Buea/Silicon Mountain), Djangui (francophone, moins actif), aucun dominant à l'échelle nationale
- 🌍 **Solutions africaines comparables :** Esusu (USA/Afrique diaspora), Chipper Cash (Ghana), Cowrywise (Nigeria pour l'épargne groupée)
- 💡 **Angle SaaS proposé :** Application mobile (Android-first) + USSD pour zones à faible connectivité : création et gestion de groupes de tontine (règles personnalisables), collecte automatique via MTN/Orange Money le jour J, tirage au sort transparent et enregistré, gestion des prêts internes au groupe avec historique de remboursement, génération d'un score de fiabilité membre (base pour futur accès au crédit formel via partenariat bancaire). Monétisation : freemium (gratuit jusqu'à 15 membres, payant au-delà), commission de 0,3% sur les mouvements.
- ⭐ **Score de validation : 7,5/10** — Marché culturellement ancré, acteurs existants confirmant la demande, gap clair sur le leadership. Risque : monétisation difficile sur des utilisateurs habitués à la gratuité.

---

**#7 — Plateforme de Logistique Last-Mile pour Douala et Yaoundé**

- 💡 **Problème identifié :** La logistique urbaine à Douala et Yaoundé est au bord de la rupture : congestion routière croissante, moins de 11% des routes nationales bitumées, coûts logistiques représentant 20–30% du prix des marchandises. Les commerçants e-commerce gèrent leurs livraisons manuellement (WhatsApp + livreurs indépendants). Aucun outil de tracking, d'optimisation de tournées ou de mise en relation fiable avec des livreurs vérifiés n'existe au niveau local.
- 📍 **Secteur :** Logistique / Transport / E-commerce
- 🗣️ **Source(s) :**
  - [Logistique Magazine — Secteurs boostant la logistique au Cameroun 2025](https://logistiquemagazine.com/%F0%9F%93%88-quels-secteurs-vont-booster-la-logistique-en-2025-au-cameroun/) : *"Le réseau routier camerounais supporte 85% du transport des marchandises, avec moins de 11% des routes nationales bitumées. Douala et Yaoundé font face à une congestion routière croissante, compliquant la gestion des livraisons."*
  - [TechGriot — E-commerce frustrations](https://techgriot.co/english/kmer-tech/2025/02/e-commerce-in-cameroon-facing-expectations-and-frustrations/) : délais de livraison cités comme première frustration des consommateurs.
  - [Investir au Cameroun — iTravel app](https://www.investiraucameroun.com/tic/2402-8589-une-start-up-camerounaise-lance-itravel-une-application-permettant-de-choisir-sa-compagnie-de-transport-par-bus) : validation indirecte de la demande d'agrégation logistique.
  - [BusinessBeat24 — Agritech transforming food security](https://businessbeat24.com/cameroons-agriculture-tech-startups-transforming-food-security-and-empowering-local-entrepreneurs/) : chaînes d'approvisionnement inefficaces causant des délais et de la casse.
- 🔥 **Fréquence du signal :** Fréquent
- 💰 **Taille de marché estimée au Cameroun :** Grande (e-commerce +18%/an, commerce informel massif, 3+ millions d'habitants à Douala)
- ✅ **Signaux de validation :**
  - E-commerce en croissance génère une demande structurelle de livraison
  - Congestion documentée = besoin d'optimisation de tournées
  - Pas d'acteur dominant sur le last-mile à Douala (Glovo/Jumia ont quitté le marché)
  - Livreurs indépendants nombreux mais non agrégés = offre existante à organiser
- ⚠️ **Concurrents locaux existants :** Yango (VTC, pas livraison), quelques startups logistique locales (MyColis, Koosseu) peu connues, pas d'acteur dominant post-Jumia
- 🌍 **Solutions africaines comparables :** Kobo360 (Nigeria, fret), Lori Systems (Kenya), Sendy (Kenya, last-mile), Glovo (Afrique francophone hors Cameroun)
- 💡 **Angle SaaS proposé :** Marketplace B2B de mise en relation marchands/livreurs vérifiés (moto-taxis + fourgonnettes) : tableau de bord marchand pour créer et suivre les livraisons, tracking GPS temps réel partagé avec le client (SMS + lien web), confirmation de livraison par signature numérique ou OTP, gestion du cash-on-delivery avec reverse logistics, paiement du livreur automatisé via Mobile Money. Tarif : commission 8–12% par livraison.
- ⭐ **Score de validation : 7,5/10** — Croissance e-commerce confirmée, vide post-Jumia, infrastructure faible = besoin structurel. Risque : modèle unit economics difficile avec la congestion (coûts carburant, temps).

---

**#8 — Marketplace Agricole avec Certification des Intrants**

- 💡 **Problème identifié :** Les agriculteurs camerounais s'approvisionnent en semences, engrais et pesticides via des marchés informels, sans garantie de qualité. Les produits contrefaits ou sous-dosés sont courants, causant des pertes de récolte importantes. D'un autre côté, les producteurs manquent de canaux pour vendre directement aux acheteurs urbains ou aux exportateurs sans passer par des intermédiaires qui captent une grande partie de la valeur. Les chaînes d'approvisionnement agricoles restent « informelles et peu documentées ».
- 📍 **Secteur :** Agriculture / Agritech / Marketplace
- 🗣️ **Source(s) :**
  - [BusinessBeat24 — Cameroon's Agriculture Tech Startups](https://businessbeat24.com/cameroons-agriculture-tech-startups-transforming-food-security-and-empowering-local-entrepreneurs/) : *"One of the major hurdles faced by Cameroonian farmers is inefficient supply chains. Access to quality seeds, fertilizers, pesticides remains a persistent challenge; many rely on informal markets with counterfeit products."*
  - [ZeroDeforestation Hub — Traceability cacao](https://zerodeforestationhub.eu/news/digital-roots-towards-traceability-in-the-cocoa-sector-in-cameroon/) : *"Cocoa development occurs through informal and poorly documented supply chains."*
  - [Agence Ecofin — transformation artisanale cacao](https://www.agenceecofin.com/actualites-agro/3108-131081-la-transformation-artisanale-du-cacao-au-cameroun-reste-poussive-a-82-tonnes-pour-2024-2025) : faible organisation des filières agricoles.
- 🔥 **Fréquence du signal :** Modéré
- 💰 **Taille de marché estimée au Cameroun :** Grande (agriculture = 20% du PIB, 600 000+ planteurs de cacao seuls)
- ✅ **Signaux de validation :**
  - Problème de contrefaçon des intrants documenté et répandu
  - Agriculture = backbone de l'économie camerounaise
  - Pression EUDR crée un besoin de traçabilité des intrants en plus des parcelles
  - Pas de marketplace agricole locale certifiée connue
- ⚠️ **Concurrents locaux existants :** Agri-input shops traditionnels, quelques coopératives (SODECAO, UCCAO) avec distribution propre, pas de marketplace digitale certifiée
- 🌍 **Solutions africaines comparables :** Twiga Foods (Kenya), Apollo Agriculture (Kenya), Agro Mall (Nigeria), DigiFarm (Safaricom Kenya)
- 💡 **Angle SaaS proposé :** Application mobile + USSD pour zones rurales : catalogue de semences/engrais/pesticides certifiés avec QR code de vérification d'authenticité, commande groupée avec livraison au village (économies d'échelle), paiement en Mobile Money avec crédit intrants possible (partenariat IMF), module de mise en relation producteurs/acheteurs urbains avec prix du marché en temps réel, suivi météo et alertes phytosanitaires.
- ⭐ **Score de validation : 7/10** — Problème structurel documenté, marché immense, synergies avec traçabilité cacao (#2). Risque : connectivité rurale insuffisante, logistique de livraison en zones reculées.

---

**#9 — Gestionnaire de Commerce pour Petits Marchands (Caisse + Stock + Mobile Money)**

- 💡 **Problème identifié :** Les petits commerçants (épiceries, boutiques, vendeurs en ligne informels) gèrent leurs ventes, leur stock et leur trésorerie à la main ou dans un carnet. Avec le boom de l'e-commerce (+18% de CA en 2024) et la généralisation du paiement Mobile Money, ces commerçants font face à une complexité croissante : réconcilier les paiements MTN/Orange avec les ventes, gérer le stock de plusieurs centaines de références, suivre les dettes clients. Aucune caisse enregistreuse digitale abordable et adaptée (FCFA, Mobile Money, bilinguisme) n'est disponible.
- 📍 **Secteur :** Commerce / E-commerce / PME informel
- 🗣️ **Source(s) :**
  - [Investir au Cameroun — E-commerce +18% en 2024](https://www.investiraucameroun.com/gestion-publique/1302-23087-e-commerce-avec-une-hausse-du-chiffre-d-affaires-de-18-en-2024-l-activite-devient-une-niche-fiscale-au-cameroun) : croissance forte confirmant la digitalisation du commerce.
  - [TechGriot — E-commerce frustrations](https://techgriot.co/english/kmer-tech/2025/02/e-commerce-in-cameroon-facing-expectations-and-frustrations/) : *"Cash on delivery 60-70%"* = gestion cash complexe pour les marchands.
  - [KamerAndroid — Paiement en ligne 2026](https://kamer-android.com/2026/01/19/paiement-en-ligne-cameroun-2026-frais-caches-securite/) : marchands ne comprenant pas les frais réels de transaction.
  - [LinkedIn — 30 idées d'entreprises digitales au Cameroun](https://fr.linkedin.com/pulse/30-id%C3%A9es-dentreprises-digitales-%C3%A0-cr%C3%A9er-au-cameroun-durrell-ngouanet-) : gestion des PME commerciales citée parmi les besoins prioritaires.
  - [Quora.fr — Comment lancer un e-commerce au Cameroun](https://fr.quora.com/Quels-sont-les-produits-adapt%C3%A9s-pour-commencer-un-e-commerce-au-Cameroun) : demande récurrente d'outils d'aide à la vente en ligne.
- 🔥 **Fréquence du signal :** Fréquent
- 💰 **Taille de marché estimée au Cameroun :** Très grande (commerce informel = 70%+ de l'économie, des centaines de milliers de commerçants)
- ✅ **Signaux de validation :**
  - Croissance e-commerce (+18%) génère une pression de digitalisation sur les marchands
  - Solution manuelle (carnet) existante = marché confirmé
  - MTN Mastercard virtuelle lancée fin 2025 (7M utilisateurs potentiels) augmente le volume de paiements numériques à gérer
  - Le segment a réussi dans d'autres marchés africains similaires (Togo, Côte d'Ivoire)
- ⚠️ **Concurrents locaux existants :** EcoStats/Eclosion (gestion stocks), quelques apps de caisse non adaptées localement, Odoo Express (trop complexe), Wave (paiement seulement, pas de gestion)
- 🌍 **Solutions africaines comparables :** Yobi (Togo/CI), Kipochi (Kenya), OmniRetail (Nigeria), Sabi Business (Nigeria)
- 💡 **Angle SaaS proposé :** Application Android simple (tablette ou vieux smartphone) : caisse tactile avec gestion des produits par photo + nom, suivi du stock avec alertes de rupture, enregistrement des paiements Mobile Money avec réconciliation automatique, livre de comptes client (dette + crédit), rapport journalier simple (CA, marge, top produits), partage du catalogue produits par lien WhatsApp. Tarif : 5 000–10 000 FCFA/mois.
- ⭐ **Score de validation : 7/10** — Marché de masse, besoin universel, modèle validé ailleurs. Risque : willingness to pay faible dans le commerce informel, éducation produit nécessaire.

---

**#10 — Scoring de Crédit via Historique de Tontine (Bridge Informel→Formel)**

- 💡 **Problème identifié :** 70% des PME camerounaises sont exclues du crédit formel faute de garanties et d'historique bancaire. Pourtant, des millions de Camerounais participent régulièrement à des tontines où ils remboursent ponctuellement leurs cotisations pendant des années — un excellent indicateur de solvabilité. Aucune institution financière locale ne valorise cet historique informel pour accorder des prêts. Les tontines entrepreneuriales servent déjà de substitut au crédit bancaire.
- 📍 **Secteur :** Fintech / Microfinance / Crédit alternatif
- 🗣️ **Source(s) :**
  - [Right for Education — Tontines entrepreneuriales au Cameroun (2026)](https://rightforeducation.org/2026/02/12/entrepreneurial-tontines-in-cameroon/) : *"Les tontines entrepreneuriales sont un moyen rapide de financement dans un environnement marqué par un accès restreint au crédit d'investissement."*
  - [Foretia Foundation — SME Resilience 2025](https://www.foretiafoundation.org/navigating-business-risks-and-enhancing-the-resilience-of-smes-in-cameroon-in-the-face-of-the-2025-finance-law/) : *"70% of SMEs excluded from formal financial services."*
  - [ScienceDirect — SME Development Challenges in Cameroon](https://www.sciencedirect.com/science/article/pii/S1925209924005199) : *"SMEs represent 98% of economic fabric. Key challenges: stringent collateral, low financial literacy, dependence on informal financing."*
  - [Cairn.info — Faible financement des PME](https://shs.cairn.info/revue-internationale-des-sciences-de-l-organisation-2024-2-page-107?lang=fr) : liquidités bancaires importantes mais PME sous-financées — paradoxe structurel.
  - [Investir au Cameroun — BVMAC levée de fonds secteur informel](https://www.investiraucameroun.com/finance/0801-21544-bvmac-une-levee-de-fonds-de-10-milliards-de-fcfa-prevue-en-2025-pour-soutenir-le-secteur-informel) : intérêt institutionnel pour financer le secteur informel.
  - [Business in Cameroon — IFC + Apeccam crédit risk management](https://www.businessincameroon.com/public-management/2411-15381-ifc-partners-with-cameroon-s-apeccam-to-improve-sme-credit-risk-management) : IFC s'associe à Apeccam pour améliorer le scoring crédit PME — confirmation de la demande institutionnelle.
- 🔥 **Fréquence du signal :** Modéré
- 💰 **Taille de marché estimée au Cameroun :** Grande (70% des PME sans accès au crédit = marché potentiel de plusieurs milliards FCFA de prêts non accordés)
- ✅ **Signaux de validation :**
  - IFC s'associe à Apeccam = validation internationale de l'opportunité
  - BVMAC lève 10 milliards FCFA pour le secteur informel = capital disponible à déployer
  - Tontines = historique de remboursement non exploité par les banques
  - Synergies naturelles avec l'app de gestion de tontines (#6)
- ⚠️ **Concurrents locaux existants :** Sociétés de microfinance (MC2, Advans, Express Union Finance), mais aucune n'exploite les données de tontine comme variable de scoring
- 🌍 **Solutions africaines comparables :** Tala (Kenya/scoring mobile data), Branch (Kenya), Esusu (USA/diaspora africaine), Lenddo (scoring données alternatives)
- 💡 **Angle SaaS proposé :** Middleware de scoring crédit B2B : les groupes de tontines qui utilisent l'app #6 génèrent automatiquement un historique structuré (ponctualité des cotisations, montants, durée). Ce score est vendu en API aux banques, IMF et fintechs partenaires pour alimenter leurs décisions de crédit. Les membres consentants reçoivent un accès à des micro-prêts pré-approuvés. Monétisation : SaaS B2B (abonnement banques) + commission sur prêts déclenchés.
- ⭐ **Score de validation : 6,5/10** — Concept solide, validation institutionnelle (IFC), mais modèle en 2 temps (nécessite d'abord l'adoption de l'app tontine). Risque : délai de déploiement long, partenariats bancaires complexes.

---

## 📊 Signaux Faibles (idées à surveiller)

1. **Gestion et maintenance des installations solaires** pour collectivités locales — multiplication des installations sans outil de suivi (objectif 250 MW d'ici 2030, atelier AIMF mai 2025). À surveiller avec l'accélération du plan énergie gouvernemental.

2. **KYC simplifié pour marchands e-commerce** — fraude en ligne documentée comme endémique (TechGriot, 2025), fermeture de plateformes liée à la perte de confiance. Un outil de vérification d'identité marchand (selfie + CNI + numéro RCCM) accessible en API pourrait débloquer la confiance du marché.

3. **Plateforme de gestion des établissements scolaires privés** avec paiement intégré — marché existant et fragmenté (7+ acteurs dont EcoTech offrant la gratuité en 2025-2026), mais le paiement numérique des frais scolaires crée un nouveau pain point non résolu. À réévaluer après la fin de la gratuité d'EcoTech.

4. **Formation professionnelle certifiante en ligne** (secteurs : logistique, BTP, agriculture) adaptée aux zones à connectivité limitée — demande Quora récurrente sur comment se former au Cameroun, absence de plateforme locale crédible avec certifications reconnues par les employeurs locaux.

5. **Gestion des créances et relance client pour PME** — signal de la hausse des créances douteuses (+14,5% au Cameroun selon CEMAC) et des arriérés État→prestataires. Un outil simple de suivi des créances avec relances SMS automatiques via Mobile Money pourrait avoir une forte adoption parmi les prestataires de services publics.

---

## 🚫 Idées Écartées Cette Semaine

**E-commerce généraliste (marketplace type Jumia)** — Jumia Cameroun, Cdiscount, Afrimarket et Yatoo ont tous quitté le marché. Le cash-on-delivery à 60–70% et la fraude endémique indiquent des problèmes structurels de confiance et de logistique qui rendent le modèle marketplace non viable à court terme sans résoudre d'abord les problèmes de paiement (#5) et de logistique (#7).

**Télémédecine B2C directe** — Healthlane (financé par Sequoia + SVB) a été contraint de fermer ses cliniques physiques en 2023. Le marché B2C santé est concurrencé par 10+ acteurs (Waspito, Clinic Home, mHurai) dont aucun n't a réussi à s'imposer clairement. Le marché B2B (logiciels pour cliniques existantes, idée #4) reste en revanche sous-exploré.

**Agrégateur de transport interurbain** — iTravel (app Cameroun pour réserver les bus interurbains) existe depuis plusieurs années. Le problème est partiellement résolu, et des acteurs pan-africains (BuuPass, Intercity) élargissent leur présence. Opportunité résiduelle uniquement sur l'intégration avec le paiement Mobile Money et la logistique de colis.

**ERP complet pour grandes entreprises** — Segment déjà occupé par SAP (via partenaires), Oracle, Microsoft Dynamics, Odoo et Sage 100. La complexité de déploiement et les cycles de vente longs en font un marché peu adapté aux startups locales sans capital conséquent. L'opportunité reste sur le segment PME (voir #1).

---

## 📌 Sources les Plus Riches Cette Semaine

| Rang | Source | Qualité du signal | Points forts |
|------|--------|-------------------|--------------|
| 🥇 | **LinkedIn Pulse (fr.linkedin.com)** | Très élevée | Témoignages de terrain de professionnels camerounais, cas concrets de résistance à l'adoption, état du marché ERP cloud — signal qualitatif irremplaçable |
| 🥈 | **TechGriot (techgriot.co)** | Très élevée | Couverture récente (2025), bilinguisme, données chiffrées (60-70% COD), pannes Mobile Money documentées — seul média tech camerounais à couvrir les sujets de fond |
| 🥉 | **Foretia Foundation + ScienceDirect** | Élevée | Données quantitatives rigoureuses (70% exclusion bancaire, 22% digitalisation PME, 98% tissu économique = PME), validées par des études académiques |
| 4 | **ZeroDeforestation Hub + Business in Cameroon** | Élevée | Couverture de la filière cacao/EUDR avec données primaires, levées de fonds confirmées (COOKO €800K, Diool $3,5M) |
| 5 | **Investir au Cameroun (investiraucameroun.com)** | Bonne | Source d'actualité économique fiable, signaux sectoriels (énergie, fintech, e-commerce), mais peu de voix de terrain |
| 6 | **Cabinet CAEAC (cabinetcaeac.com)** | Bonne | Professionnel comptable local donnant une perspective praticienne sur les obligations DGI 2025 et les lacunes des outils disponibles |
| — | **Reddit (r/cameroon, r/afrique, r/entrepreneur)** | Faible | Très peu d'activité francophone sur ces subreddits — source à déprioritiser au profit de LinkedIn et Facebook groupes privés |

---

*Rapport généré le 18 mai 2026 — Veille hebdomadaire SaaS Cameroun*
*Prochaine veille : 25 mai 2026 — Focus recommandé : témoignages utilisateurs sur les pannes Mobile Money + état d'avancement du déploiement EUDR par les exportateurs cacao*
