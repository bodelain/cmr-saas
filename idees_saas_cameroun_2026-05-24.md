# 🔍 Rapport hebdomadaire — Idées SaaS Cameroun — 24 mai 2026

---

## Résumé exécutif

Cette semaine confirme et affine les signaux de la semaine du 14 mai, avec plusieurs évolutions notables. La maturité du Mobile Money s'accélère (135,8 milliards FCFA de transactions en 2024, volumes quadruplés) et crée une pression croissante sur les commerçants sans outils de gestion adaptés. Deux événements institutionnels de la semaine précédente changent le paysage concurrentiel : le lancement du Guichet d'Affrètement des Cargaisons (GAC) en avril 2026 cible le fret routier — mais laisse entier le problème du dernier kilomètre urbain — et la digitalisation des paiements douaniers BGFIBANK/Visa ne résout pas les besoins de gestion pour les PME importatrices. La confirmation de l'obligation de télédéclaration DGI via Fiscalis Harmony 2 (OTP + NIU) crée une urgence supplémentaire pour la comptabilité cloud OHADA. Enfin, deux signaux émergents méritent une attention nouvelle : la demande explosive pour l'automatisation WhatsApp B2B (95 % de pénétration smartphone) et la validation du marché de gestion scolaire par la fermeture gouvernementale de 154 établissements non conformes.

---

## 🏆 TOP 10 Idées SaaS — Classées par Score de Validation

---

**#1 — Comptabilité Cloud OHADA + Connecteur DGI/CNPS pour PME camerounaises**

- 💡 **Problème identifié :** Plus de 200 000 PME camerounaises n'utilisent aucun logiciel de comptabilité. La Loi de Finances 2025 a rendu la télédéclaration et le télépaiement obligatoires via le portail DGI (teledeclaration-dgi.cm, système Fiscalis Harmony 2). En 2026, le portail exige un OTP et la synchronisation avec un NIU (Numéro d'Identification Unique), créant une complexité technique que les PME ne peuvent pas gérer à la main. L'IGS (Impôt Général Synthétique), institué en 2025 pour les entreprises sous 50 M FCFA de CA, simplifie le régime fiscal mais oblige quand même à une tenue comptable numérique. Les charges CNPS restent séparées et non libérées par l'IGS.
- 📍 **Secteur :** Fintech / Gestion financière PME
- 🗣️ **Source(s) :**
  - [LeFisk.cm — Fiscalis Harmony 2 DGI Cameroun 2026 (OTP, NIU, ACF, Synchronisation)](https://lefisk.cm/blog/fiscalis-harmony2-teledeclaration-dgi-otp-niu-acf-synchronisation) : documentation des nouvelles obligations DGI 2026 avec la complexité technique du portail.
  - [LeFisk.cm — DSF Définition / Déclaration Statistique et Fiscale Cameroun 2026](https://www.lefisk.cm/blog/dsf-definition-champ-application-ohada-cameroun-2026) : la DSF annuelle est obligatoire pour toutes les entreprises soumises au SYSCOHADA.
  - [CGA3S — Procédure de déclaration de l'IGS 2025](https://www.cga3s.com/procedure-declaration-igs-cameroun-2025/) : nouvelle procédure simplifiée mais toujours non automatisée.
  - [Guide complet de la fiscalité au Cameroun — Espace PME Cam](https://espacepmecam.com/guide-complet-de-la-fiscalite-au-cameroun/) : TVA, IS, IRPP, CNPS — complexité totale du système pour les PME.
  - [Cairn.info — Pratiques comptables des PME dans une économie africaine en développement](https://shs.cairn.info/revue-management-et-sciences-sociales-2016-1-page-18?lang=fr) : les PME camerounaises produisent des états financiers exclusivement orientés fisc, sans pilotage de gestion.
- 🔥 **Fréquence du signal :** Très fréquent
- 💰 **Taille de marché estimée au Cameroun :** Grande (200 000+ PME ; priorité : 50 000 PME réalisant 10 M–500 M FCFA de CA)
- ✅ **Signaux de validation :**
  - Obligation légale DGI 2025-2026 : télédéclaration + télépaiement obligatoires — demande forcée, non optionnelle.
  - Fiscalis Harmony 2 : nouveau portail 2026 avec OTP + NIU crée une barrière technique supplémentaire pour les PME non digitalisées.
  - IGS 2025 : simplifie le régime fiscal mais exige tout de même une tenue numérique pour les entreprises sous 50 M FCFA.
  - CNPS : cotisations sociales non couvertes par l'IGS, déclarations séparées = second flux de conformité à automatiser.
  - Études académiques (Cairn) : carence documentée des PME camerounaises en matière de comptabilité de gestion.
  - Solutions artisanales (Excel, papier) ultra-répandues = signal classique de marché SaaS existant mais non servi.
- ⚠️ **Concurrents locaux existants :**
  - ECOHADA (logiciel desktop, non cloud)
  - Compta Expert (desktop, recommandé DGI)
  - LeFisk.cm (portail d'information fiscale — pas un logiciel comptable)
  - SmartERP WEBGRAM (cloud, mais cher, orienté grandes PME, basé à Dakar)
- 🌍 **Solutions africaines comparables :**
  - **Accounteer** (Nigeria) — comptabilité cloud B2B, PME africaines
  - **Sage Business Cloud** (Afrique du Sud) — non conforme OHADA, pas de FCFA natif
  - **Dext / QuickBooks** — non adaptés au système camerounais
- 💡 **Angle SaaS proposé :** Application web + mobile légère, offline-first, plan comptable SYSCOHADA intégré, génération automatique de la DSF, connecteur natif vers Fiscalis Harmony 2 (DGI), calcul automatique CNPS/IRPP, facturation en FCFA, paiement abonnement par MTN MoMo/Orange Money, bilinguisme FR/EN. Tarification : 5 000–15 000 FCFA/mois selon le régime fiscal.
- ⭐ **Score de validation (9/10) :** Douleur clairement articulée, double obligation réglementaire (DGI + CNPS) créant une demande forcée non optionnelle, marché de 200 000 PME, quasi-absence de solution cloud locale, confirmation par LeFisk.cm de la complexité croissante du portail DGI 2026. Score maintenu à 9/10 — c'est l'idée la plus urgente de ce rapport.

---

**#2 — Plateforme de Traçabilité Agro RDUE pour Coopératives Cacao/Café**

- 💡 **Problème identifié :** Le Règlement de l'UE sur la déforestation (RDUE) est entré en vigueur en janvier 2026 pour les grandes entreprises exportatrices, avec une extension aux PME en juin 2026. Chaque lot de cacao exporté vers l'Europe doit être accompagné d'une déclaration de diligence raisonnée prouvant l'absence de déforestation et incluant la géolocalisation précise de la parcelle d'origine. Le Cameroun annonce que 99 % des bassins de production sont couverts par des dispositifs de géoréférencement — mais ce chiffre cache la réalité terrain : les "coxeurs" (intermédiaires informels représentant ~40 % du volume collecté) ne sont pas enregistrés et ne tiennent pas de registres, créant une rupture de traçabilité au niveau critique de la chaîne. Les coopératives gèrent cela avec des cahiers papier.
- 📍 **Secteur :** Agriculture / Agro-industrie / Conformité export
- 🗣️ **Source(s) :**
  - [Investir au Cameroun — Cacao/café : 99 % des bassins tracés, Cameroun prêt pour le marché européen](https://www.investiraucameroun.com/agriculture/1607-22252-cacao-cafe-99-des-bassins-deja-tracables-le-cameroun-se-dit-pret-pour-les-nouvelles-exigences-du-marche-europeen) : les chiffres officiels masquent la réalité des coxeurs non enregistrés.
  - [CED Cameroun — Atelier RDUE et justice sociale avec les petits producteurs 2026](https://cedcameroun.org/evenements/atelier/rdue-cacao-et-justice-sociale-cap-sur-2026-avec-les-petits-producteurs-camerounais/) : les petits producteurs ne sont pas encore conformes malgré les annonces officielles.
  - [Zéro Déforestation Hub — Traçabilité numérique cacao au Cameroun](https://zerodeforestationhub.eu/news/digital-roots-towards-traceability-in-the-cocoa-sector-in-cameroon/) : ni le Cameroun ni les États membres UE ne sont entièrement prêts à mettre en œuvre le RDUE.
  - [Agence Ecofin — Initiative de traçabilité dans le cacao](https://www.agenceecofin.com/gestion-publique/3008-121127-cameroun-une-initiative-lancee-pour-renforcer-la-tracabilite-dans-le-cacao) : interface partagée CICC en cours, non encore disponible commercialement.
  - [Mongabay — Embellie filière cacao et déforestation continue au Cameroun](https://fr.mongabay.com/2025/08/au-cameroun-lembellie-de-la-filiere-cacao-saccompagne-dune-deforestation-continue-et-des-menaces-de-perte-de-la-biodiversite/) : 360 000 ha de forêt disparus depuis 2020 dans les zones productrices.
- 🔥 **Fréquence du signal :** Très fréquent (sujet dominant de l'actualité agro-export depuis 6 mois)
- 💰 **Taille de marché estimée au Cameroun :** Grande (600 000+ producteurs, 200+ coopératives, filière ~450 Mds FCFA d'exportation cacao seul)
- ✅ **Signaux de validation :**
  - Deadline réglementaire européenne non négociable — les exportateurs perdront leurs marchés sans conformité.
  - La contradiction entre les annonces officielles (99 % tracés) et la réalité terrain (coxeurs non enregistrés) confirme une opportunité commerciale réelle pour combler le gap.
  - Financements disponibles : CAFI (60 M USD 2025-2027), dont 20 M$ pour les coopératives.
  - GIZ + ONCC : expérimentation terrain avec 95 % de taux d'adoption en autonomie à Talba (2025).
- ⚠️ **Concurrents locaux existants :**
  - CICC/GS1 Cameroun : protocole institutionnel, pas de produit SaaS commercialisé.
  - ONCC : outil expérimental non commercialisé.
  - TRACAM / NITIDAE : projet ONG, non commercial.
  - Aucun SaaS privé identifié sur ce segment au Cameroun.
- 🌍 **Solutions africaines comparables :**
  - **Farmforce** (Suisse/Afrique) — gestion coopératives, déployé en Côte d'Ivoire.
  - **Fairfood Trace** (Pays-Bas) — traçabilité cacao en Côte d'Ivoire.
  - **Sourcemap** (international) — trop cher pour coopératives locales.
- 💡 **Angle SaaS proposé :** Application mobile offline-first pour agents de coopérative : enregistrement des producteurs (GPS parcelle), des apports (volume, qualité), génération de due diligence statements conformes RDUE, tableau de bord coopérative, export au format GS1 pour les acheteurs européens. Abonnement coopérative : 50 000–200 000 FCFA/mois selon taille.
- ⭐ **Score de validation (9/10) :** Urgence réglementaire confirmée et déjà active (RDUE janvier 2026), gap entre annonces officielles et réalité terrain prouvant le besoin concret, financement institutionnel disponible, quasi-absence de solution locale commerciale. Score confirmé à 9/10.

---

**#3 — POS/Caisse Digitale Offline-First avec Mobile Money Natif**

- 💡 **Problème identifié :** L'e-commerce camerounais entre en phase de "maturité" en 2026 selon Econuma, avec 135,8 milliards FCFA de transactions Mobile Money en 2024 (volumes quadruplés vs 2022). Mais cette croissance expose massivement une lacune : des centaines de milliers de petits commerçants encaissent via WhatsApp Business ou en communiquant verbalement leur numéro MTN/Orange, sans aucun outil de gestion des ventes, de suivi des stocks, ni de réconciliation des paiements. En 2025, MaxIt (solution paiement CamPost) a subi des pannes répétées, paralysant des commerçants pendant des heures. Une taxe de 4 FCFA sur chaque transaction Mobile Money est active depuis 2026, réduisant les marges sur les micro-transactions et renforçant le besoin d'optimisation.
- 📍 **Secteur :** Commerce / Fintech / Point de Vente
- 🗣️ **Source(s) :**
  - [Econuma — E-commerce Cameroun 2026 : l'ère de la maturité (Mobile Money, logistique)](https://econuma.com/go-digital/e-commerce-cameroun-2026-maturite-mobile-money-logistique-1771593998) : 135,8 Mds FCFA de transactions en 2024, quadruplement des volumes, confirmation de la maturité du marché.
  - [TechGriot — Réseaux instables, Mobile Money en panne : les abonnés à bout (avril 2025)](https://techgriot.co/francais/cameroun/2025/04/cameroun-reseaux-instables-mobile-money-en-panne-les-abonnes-a-bout/) : impact documenté des pannes réseau sur les commerçants.
  - [KAMERANDROID — Paiement en ligne Cameroun 2026 : frais cachés, sécurité](https://kamer-android.com/2026/01/19/paiement-en-ligne-cameroun-2026-frais-caches-securite/) : MaxIt : pannes répétées en 2025, taxe Mobile Money active depuis 2026.
  - [TechGriot — E-commerce in Cameroon: facing expectations and frustrations (2025)](https://techgriot.co/english/kmer-tech/2025/02/e-commerce-in-cameroon-facing-expectations-and-frustrations/) : frustrations commerçants documentées.
  - [Biro Integrated Tech — Digital Marketing Trends Cameroon 2026](https://birointegratedtech.com/digital-marketing-trends-cameroon-2026/) : 95 % des accès internet via mobile, WhatsApp utilisé par 95 % des utilisateurs de smartphones.
- 🔥 **Fréquence du signal :** Très fréquent
- 💰 **Taille de marché estimée au Cameroun :** Grande (économie informelle = 70 % du PIB, centaines de milliers de commerces de détail ; MTN MoMo : 7 M+ utilisateurs actifs, Orange Money : 11 M clients)
- ✅ **Signaux de validation :**
  - 135,8 Mds FCFA de transactions Mobile Money en 2024 = infrastructure mature.
  - Pannes documentées de MaxIt en 2025 = marché actif en souffrance cherchant une alternative stable.
  - Taxe de 4 FCFA/transaction Mobile Money en 2026 = pression sur les marges qui rend la gestion des transactions encore plus nécessaire.
  - WhatsApp Business utilisé comme caisse de remplacement = validation d'une solution artisanale en place (signal de marché).
- ⚠️ **Concurrents locaux existants :**
  - PayouGo (terminal virtuel, pas de gestion stock)
  - Tranzak (paiements uniquement, pas de POS complet)
  - MaxIt / CamPost (pannes répétées, peu fiable)
  - M2U Money UBA (limité aux clients UBA)
- 🌍 **Solutions africaines comparables :**
  - **Traction Apps** (Nigeria) — POS + gestion stock pour petits commerçants.
  - **Wave** (Sénégal/Côte d'Ivoire) — paiements sans frais pour commerçants.
  - **Yoco** (Afrique du Sud) — terminal POS cloud-first.
- 💡 **Angle SaaS proposé :** Application Android légère, offline-first (sync auto dès reconnexion) : caisse enregistreuse avec catalogue produits, encaissement MTN/Orange via API USSD, gestion de stock basique, rapport journalier des ventes, alertes de rupture de stock. Freemium : gratuit jusqu'à 50 transactions/mois, puis 3 000–8 000 FCFA/mois.
- ⭐ **Score de validation (9/10) :** Monté d'un cran cette semaine (8→9) grâce aux nouvelles données confirmant la maturité du Mobile Money (135,8 Mds FCFA, quadruplement), les pannes documentées des solutions existantes et la taxe 2026 qui renforce l'urgence de mieux gérer les transactions. Solution artisanale (WhatsApp) omniprésente = preuve de marché classique.

---

**#4 — Scoring de Crédit Alternatif pour PME via Données Mobile Money**

- 💡 **Problème identifié :** Les banques camerounaises prêtent peu aux PME malgré une surliquidité bancaire paradoxale : garanties exigées à plus de 120 % de la valeur du prêt, taux d'intérêt autour de 18 %, et seulement 7 % des PME ont un accès facile au crédit bancaire. Le besoin de financement non satisfait des PME est estimé à plus de 800 milliards FCFA par an. Pourtant, 40 % des Camerounais adultes disposent désormais d'un compte Mobile Money (contre 20 % en 2018) : ces données transactionnelles — fréquence des dépôts, régularité des paiements, volume des transferts — constituent un proxy de solvabilité inexploité par les banques et MFI locales.
- 📍 **Secteur :** Fintech / Accès au crédit
- 🗣️ **Source(s) :**
  - [Investir au Cameroun — Deux obstacles au crédit bancaire des PME selon le Ministre des Finances](https://www.investiraucameroun.com/entreprises/2901-10167-deux-principaux-obstacles-limitent-l-acces-des-pme-camerounaises-au-credit-bancaire-selon-le-ministre-des-finances) : faible structuration des PME et garanties insuffisantes — deux obstacles que le scoring alternatif peut contourner.
  - [Cameroun24.net — Garantie des prêts 2026 : 200 milliards FCFA de fonds, mais taxe de 0,75 %](https://cameroun24.net/article/72249-garantie-des-prets-2026-yaounde-impose-une-taxe-aux-entreprises-pour-acceder-au-fonds-de-200-milliards.html) : l'État garantit les emprunts mais ajoute des coûts supplémentaires.
  - [Cairn.info — Faible financement PME dans un contexte de liquidités bancaires excessives](https://shs.cairn.info/revue-internationale-des-sciences-de-l-organisation-2024-2-page-107?lang=fr) : paradoxe documenté.
  - [Fintech Myriad Group — Cameroun : 5 stratégies pour digitaliser la finance](https://fintech.myriadgroup.com/cameroun-digitalisation-services-financiers-5-strategies/) : confirmation du potentiel du scoring alternatif Mobile Money.
  - [DataReportal — Digital in Cameroon](https://datareportal.com/digital-in-cameroon) : 40 % d'adultes avec Mobile Money en 2025 (vs 20 % en 2018).
- 🔥 **Fréquence du signal :** Fréquent
- 💰 **Taille de marché estimée au Cameroun :** Grande (200 000+ PME sous-bancarisées, marché crédit PME non satisfait : 800 Mds FCFA/an)
- ✅ **Signaux de validation :**
  - 40 % d'adultes avec Mobile Money = données comportementales disponibles à grande échelle.
  - 800 Mds FCFA de besoin non satisfait = taille de marché documentée.
  - SFI (Banque mondiale) cherche activement des instruments pour faciliter l'accès au crédit PME au Cameroun.
  - Modèle M-Shwari (Kenya), Jumo, Asante déjà validés dans d'autres pays africains.
  - 385 Établissements de Microfinance (EMF) agréés au Cameroun en 2026 = clients B2B potentiels pour l'API de scoring.
- ⚠️ **Concurrents locaux existants :**
  - Maviance (paiements B2B, pas de scoring crédit)
  - Diool (cross-border, pas de scoring)
  - UBA XtraCash (crédit consommateur uniquement, pas PME)
  - SmartMifin WEBGRAM (microfinance générique Afrique, pas de scoring Mobile Money Cameroun-specific)
- 🌍 **Solutions africaines comparables :**
  - **M-Shwari** (Kenya, Safaricom + KCB) — micro-crédit via Mobile Money.
  - **Jumo** (Afrique du Sud) — scoring alternatif via données télécoms.
  - **Asante** (Ghana/Ouganda) — crédit PME via Mobile Money.
- 💡 **Angle SaaS proposé :** API de scoring B2B intégrée aux données Mobile Money (partenariat MTN/Orange), accessible aux banques et MFI, avec un portail de demande de crédit en ligne pour les PME (soumission, scoring automatisé, décision sous 48h). Modèle : commission sur prêt décaissé (0,5–1 %) + abonnement MFI (500 000–2 M FCFA/an).
- ⭐ **Score de validation (8/10) :** Douleur documentée par les chiffres (800 Mds FCFA non servis), modèle éprouvé dans d'autres marchés africains, masse critique Mobile Money atteinte (40 % adultes), partenariat réglementaire COBAC/opérateurs télécoms reste le principal obstacle à anticiper.

---

**#5 — SaaS de Gestion Logistique Dernier Kilomètre (Douala/Yaoundé)**

- 💡 **Problème identifié :** L'e-commerce camerounais en phase de maturité (2026) bute sur un mur logistique : absence d'adressage standardisé dans les quartiers informels (une livraison se fait encore par GPS + WhatsApp vocal), pas d'outil unifié pour les marchands pour gérer plusieurs prestataires de livraison simultanément, aucun suivi en temps réel partageable avec le client final. Le Guichet d'Affrètement des Cargaisons (GAC) lancé en avril 2026 par le PTP cible le fret routier interurbain — pas la livraison B2C dernier kilomètre à Douala et Yaoundé. Le service postal Bolamba (232 bureaux de poste) couvre la distribution rurale mais pas la livraison rapide urbaine.
- 📍 **Secteur :** Logistique / E-commerce
- 🗣️ **Source(s) :**
  - [Eco Finances — PTP lance le Guichet d'Affrètement des Cargaisons (GAC) à Douala, avril 2026](https://ecofinances.net/2026/04/05/transport-routier-et-digitalisation-a-douala-le-ptp-lance-le-guichet-daffretement-des-cargaisons-pour-encadrer-le-fret-au-cameroun/) : nouveau concurrent sur le fret interurbain, confirme la demande globale de digitalisation logistique.
  - [Econuma — E-commerce Cameroun 2026 : logistique et adressage](https://econuma.com/go-digital/e-commerce-cameroun-2026-maturite-mobile-money-logistique-1771593998) : "l'absence d'adressage fiable transforme chaque livraison en quête incertaine".
  - [Logistique Magazine — Secteurs boostant la logistique en 2025 au Cameroun](https://logistiquemagazine.com/%F0%9F%93%88-quels-secteurs-vont-booster-la-logistique-en-2025-au-cameroun/) : digitalisation limitée, retards récurrents, manque d'entrepôts de proximité.
  - [Eco Finances — Visa + BGFIBANK digitalisent les paiements douaniers (avril 2026)](https://ecofinances.net/2026/04/01/digitalisation-des-paiements-douaniers-visa-et-bgfibank-officialisent-une-solution-digitale-pour-le-dedouanement-au-cameroun/) : signal de digitalisation du secteur logistique institutionnel, mais pas pour les PME e-commerçantes.
- 🔥 **Fréquence du signal :** Fréquent
- 💰 **Taille de marché estimée au Cameroun :** Grande (e-commerce en forte croissance, +135,8 Mds FCFA Mobile Money en 2024 ; Douala = 4 M+ habitants, Yaoundé = 3 M+)
- ✅ **Signaux de validation :**
  - GAC (fret) et BGFIBANK/Visa (douanes) : institutions et grands acteurs investissent la logistique digitale, validant la demande systémique.
  - "Social Logistics" émergente (FindMe pour adressage + WhatsApp coordination) = solution artisanale complexe signalant un besoin fort et non satisfait.
  - Initiative Bolamba (232 bureaux de poste) valide le modèle hub logistique mais ne couvre pas le dernier kilomètre rapide urbain.
- ⚠️ **Concurrents locaux existants :**
  - ColiXpress (B2C, Douala uniquement, early-stage)
  - Chronopost Cameroun (international, pas dernier kilomètre urbain rapide)
  - GAC/PTP (fret interurbain, pas livraison B2C)
  - Bolamba/CamPost (distribution rurale, pas rapidité urbaine)
- 🌍 **Solutions africaines comparables :**
  - **Sendy** (Kenya) — plateforme logistique B2B, 10 000 livreurs connectés.
  - **Kobo360** (Nigeria) — gestion de fret B2B.
  - **Lori Systems** (Afrique de l'Est) — freight SaaS.
- 💡 **Angle SaaS proposé :** Plateforme web + mobile pour marchands : (1) commande de livraison multi-prestataire avec comparaison de tarifs en temps réel, (2) suivi GPS avec lien partageable client par WhatsApp, (3) gestion des retours, (4) paiement des livreurs par Mobile Money, (5) adressage par point de repère + géolocalisation (no formal address required). Commission : 5–8 % par livraison.
- ⭐ **Score de validation (8/10) :** Signal renforcé cette semaine par la confirmation de la maturité e-commerce 2026 et le lancement du GAC (qui valide la demande de digitalisation logistique sans adresser le dernier kilomètre). Complexité opérationnelle réelle à ne pas sous-estimer.

---

**#6 — SaaS RH & Paie Conforme au Droit Camerounais (CNPS + Code du Travail)**

- 💡 **Problème identifié :** Les logiciels de paie généralistes (Sage, SAP, Workday) ignorent les spécificités camerounaises : cotisations CNPS (taux exacts et plafonds), allocations familiales, régimes de retraite CNPS, calcul de l'IRPP sur salaires, règles strictes sur les CDD (requalification automatique en CDI en cas de renouvellement abusif), bilinguisme français/anglais. Pour les PME employant des travailleurs étrangers, les obligations légales sont encore plus complexes selon Squarhe RH. Les PME gèrent la paie sous Excel ou à la main, exposées aux redressements CNPS qui peuvent atteindre plusieurs millions de FCFA.
- 📍 **Secteur :** Ressources humaines / Conformité sociale
- 🗣️ **Source(s) :**
  - [WEBGRAM — Digitalisation RH : Top 5 des SaaS adaptés au marché africain](https://www.agencewebgram.com/2026/03/Digitalisation-RH-Top-5-des-logiciels-SaaS-adaptes-au-marche-africain.html) : confirmation que les solutions internationales (BambooHR, Factorial, Workday) ratent les spécificités africaines.
  - [Squarhe RH — Embaucher un travailleur étranger au Cameroun : obligations légales](https://squarhe.com/blog/article/embaucher-un-travailleur-etranger-au-cameroun-obligations-legales-et-erreurs-frequentes) : complexité spécifique du droit camerounais, risque de sanctions.
  - [Ministère de la Défense CM — Gestion de la carrière et de la paie (2025)](https://mindef.gov.cm/wp-content/uploads/2025/02/Gestion-de-la-carriere-et-de-la-paie.pdf) : la complexité de la paie camerounaise même pour l'administration publique.
  - [Job Cameroun — Salaires moyens au Cameroun par secteur en 2026](https://job-cameroun.com/blog/salaires-moyens-cameroun-2026) : structuration croissante du marché de l'emploi formel.
- 🔥 **Fréquence du signal :** Fréquent
- 💰 **Taille de marché estimée au Cameroun :** Moyenne à Grande (PME formelles employant 5–200 salariés : dizaines de milliers d'entreprises)
- ✅ **Signaux de validation :**
  - Digitalisation CNPS : déclarations sociales dématérialisées = obligation numérique créant une demande forcée.
  - Redressements CNPS coûteux pour PME mal organisées = motivation financière directe.
  - SmartTeam WEBGRAM (Dakar) : existence d'un concurrent reconnaît le marché mais reste générique Afrique francophone, pas camerounais-specific.
  - Squarhe RH : existence d'un service d'accompagnement valide la demande (les PME paient pour de l'aide RH).
- ⚠️ **Concurrents locaux existants :**
  - SmartTeam WEBGRAM (Dakar, générique Afrique francophone)
  - AfricaPaieRH (peu présent au Cameroun)
  - Emploi.cm (job board uniquement, pas de SIRH)
- 🌍 **Solutions africaines comparables :**
  - **Workpay** (Kenya) — SIRH + paie Afrique de l'Est.
  - **Bento Africa** (Nigeria) — gestion paie et bénéfices.
  - **Omni HR** (Côte d'Ivoire) — paie locale francophone.
- 💡 **Angle SaaS proposé :** Outil web mobile-ready : calcul automatique CNPS/IRPP/sursalaire/13e mois, génération bulletins de paie conformes, suivi congés et absences, alertes CDD avant renouvellement illégal, export CNPS au format déclaration en ligne, contrats de travail types conformes au Code camerounais (FR+EN). Tarification : 1 000 FCFA/employé/mois (minimum 10 000 FCFA).
- ⭐ **Score de validation (8/10) :** Besoin spécifique non couvert par les solutions génériques, obligation CNPS renforcée, modèle SaaS RH éprouvé en Afrique de l'Est et de l'Ouest, signal de douleur documenté chez les PME en croissance.

---

**#7 — SaaS de Gestion pour Cliniques et Cabinets Médicaux (HMS Léger)**

- 💡 **Problème identifié :** Le Cameroun publie son Plan Stratégique National de Santé Numérique 2026-2030 avec un niveau actuel estimé à 1,8/5 — signalant un retard structurel massif. Les startups de santé digitale (Healthlane, Waspito, E-Santé Cameroun, MonDocteur237, Mhurai) se sont toutes positionnées en B2C côté patient (téléconsultation, prise de RDV). La gestion interne des cliniques privées — dossiers patients, planification, facturation des actes, stocks médicaments — reste entièrement sur papier dans la grande majorité des 2 000+ cliniques privées de Douala et Yaoundé.
- 📍 **Secteur :** Santé / Gestion d'établissements médicaux
- 🗣️ **Source(s) :**
  - [Agence Ecofin — Cameroun dévoile son plan stratégique national de santé numérique 2026-2030](https://www.agenceecofin.com/actualites/0603-136402-le-cameroun-devoile-son-plan-strategique-national-de-sante-numerique-2026-2030) : niveau digital du système de santé = 1,8/5 — marché immense.
  - [MonDocteur237](https://www.mondocteur237.com/) : prise de RDV en ligne uniquement, pas de gestion clinique backend.
  - [E-Santé Cameroun](https://www.e-santecameroun.cm/) : application côté patient, dossiers patients seulement.
  - [Mhurai](https://www.mhurai.com/) : télémédecine B2C, pas de HMS.
  - [MboaPharma](https://mboapharma.cm/) : consultation en ligne + pharmacie, pas de gestion clinique.
- 🔥 **Fréquence du signal :** Modéré
- 💰 **Taille de marché estimée au Cameroun :** Moyenne (2 000+ cliniques privées et centres médicaux, 5 000+ cabinets — consultation privée : 5 000–30 000 FCFA/acte)
- ✅ **Signaux de validation :**
  - Score santé numérique 1,8/5 = confirmation officielle du vide à combler.
  - Multiples startups B2C validant l'adoption digitale dans la santé camerounaise = écosystème prêt.
  - Les cliniques facturent des actes significatifs = budget disponible pour des outils de gestion.
  - Modèle validé : Helium Health (Nigeria) valorisé à plusieurs dizaines de M$ sur ce segment.
- ⚠️ **Concurrents locaux existants :**
  - Prossaba (à surveiller — concurrent potentiel direct sur la gestion clinique)
  - SanteLink+ (à qualifier)
  - MonDocteur237, E-Santé, Mhurai (B2C uniquement, pas HMS)
- 🌍 **Solutions africaines comparables :**
  - **Helium Health** (Nigeria) — HMS SaaS, référence du secteur.
  - **mPharma** (Ghana) — chaîne d'approvisionnement pharmacies.
  - **LifeBank** (Nigeria) — gestion logistique hospitalière.
- 💡 **Angle SaaS proposé :** HMS léger web + mobile : registre patients, agenda praticiens, facturation actes avec reçus automatiques, suivi stocks médicaments de base, tableau de bord financier mensuel, export données pour assurances/CNAM. Abonnement : 25 000–75 000 FCFA/mois selon taille.
- ⭐ **Score de validation (7/10) :** Score maintenu — marché clair, vide B2B confirmé par le plan gouvernemental 2026-2030, acteurs B2C validant l'adoption digitale. Prossaba reste à qualifier comme concurrent potentiel.

---

**#8 — CRM/Automatisation WhatsApp B2B pour PME Camerounaises**

- 💡 **Problème identifié :** Au Cameroun, 95 % des utilisateurs de smartphones utilisent WhatsApp, et WhatsApp est devenu le canal principal de transaction commerciale pour les PME. Mais les PME gèrent leur relation client entièrement à la main : des dizaines de conversations simultanées, des commandes perdues dans les fils de discussion, aucun suivi du statut client, aucun rappel automatique, des messages envoyés à 2h du matin qui restent sans réponse jusqu'à 9h (permettant aux concurrents d'intervenir). Aucune solution CRM locale n'est adaptée au contexte WhatsApp-first, bilinguisme FR/EN, et paiement Mobile Money.
- 📍 **Secteur :** Commerce / CRM / Automatisation
- 🗣️ **Source(s) :**
  - [Biro Integrated Technologies — Digital Marketing Trends Cameroon 2026](https://birointegratedtech.com/digital-marketing-trends-cameroon-2026/) : "le temps de réponse aux clients est un problème critique — quelqu'un qui écrit à 2h du matin n'obtient pas de réponse avant 9h, permettant au concurrent avec un chatbot de capturer la vente". WhatsApp = 95 % des utilisateurs smartphones.
  - [Econuma — E-commerce Cameroun 2026](https://econuma.com/go-digital/e-commerce-cameroun-2026-maturite-mobile-money-logistique-1771593998) : WhatsApp cité comme canal de coordination dominant entre vendeurs et clients.
  - [Digital Business Africa — Numérique au Cameroun : diaspora et stratégie nationale](https://www.digitalbusiness.africa/numerique-au-cameroun-il-est-urgent-dimpliquer-la-diaspora-dans-la-strategie-nationale/) : 95 % des accès internet via mobile — mobile-first absolu.
- 🔥 **Fréquence du signal :** Fréquent (nouveau signal identifié cette semaine)
- 💰 **Taille de marché estimée au Cameroun :** Moyenne à Grande (toutes les PME avec une activité commerciale via smartphone — estimation : 100 000+ PME actives sur WhatsApp Business)
- ✅ **Signaux de validation :**
  - 95 % de pénétration WhatsApp sur smartphones = infrastructure de distribution déjà en place, pas d'éducation marché nécessaire.
  - Biro Integrated Tech : article publié en 2026 sur ce besoin spécifique avec exemple concret de perte de ventes — signal de douleur articulé par un acteur local.
  - WhatsApp Business API disponible (Meta) = infrastructure technique accessible.
  - Aucune solution CRM WhatsApp-native adaptée au contexte camerounais (FCFA, Mobile Money, FR/EN) identifiée.
- ⚠️ **Concurrents locaux existants :**
  - Aucun CRM WhatsApp adapté au Cameroun identifié.
  - Des outils génériques (HubSpot, Zoho, Trengo) existent mais ne s'intègrent pas à Mobile Money et ne sont pas adaptés au marché local.
- 🌍 **Solutions africaines comparables :**
  - **Mteja** (Kenya) — automatisation WhatsApp pour PME africaines.
  - **Simpu** (Nigeria) — inbox omnicanal pour équipes commerciales africaines.
  - **Freshdesk** (global) — non adapté contexte camerounais.
- 💡 **Angle SaaS proposé :** Plateforme web de gestion des conversations WhatsApp Business : boîte de réception unifiée multi-agents, chatbot configurable (réponses automatiques, catalogue produits, prise de commande), suivi du pipeline client, intégration lien de paiement Mobile Money (MTN/Orange) directement dans la conversation, rapports de performance commerciale. Bilingue FR/EN. Abonnement : 15 000–50 000 FCFA/mois selon nombre d'agents.
- ⭐ **Score de validation (7,5/10) :** Signal nouveau et fort, infrastructure technique disponible (WhatsApp API), besoin exprimé clairement par des acteurs locaux, aucun concurrent local direct. Risque : dépendance aux conditions d'accès à l'API Meta.

---

**#9 — SaaS de Gestion des Établissements Scolaires Privés (Conformité MINEDUB/MINESEC)**

- 💡 **Problème identifié :** Pour la rentrée 2025-2026, le MINESEC a ordonné la fermeture de 154 établissements secondaires privés pour non-conformité réglementaire (formalités de création, d'ouverture ou d'extension non respectées). Le Cameroun ne dispose d'aucune plateforme numérique publique et fiable listant les établissements privés agréés, créant une confusion massive chez les parents. Les directeurs d'écoles privées gèrent les inscriptions, la scolarité, la comptabilité scolaire et les déclarations MINEDUB avec des cahiers et Excel — les exposant à des fermetures administratives.
- 📍 **Secteur :** Éducation / Gestion scolaire
- 🗣️ **Source(s) :**
  - [StopBlabla Cam — Rentrée 2025 : 154 établissements secondaires privés fermés pour non-conformité](https://www.stopblablacam.com/societe/0808-14681-rentree-scolaire-2025-154-etablissements-secondaires-prives-fermes-pour-non-conformite-reglementaire) : fermetures massives, signal de marché fort.
  - [Journal Chrétien — 154 écoles privées fermées au Cameroun](https://chretiens.com/education/rentree-scolaire-2025-2026-154-ecoles-privees-au-cameroun-fermees-pour-non-conformite-aux-regles/2025/08/13/22/39/) : contexte et impact sur les parents.
  - [EcoTech Solutions — Comment digitaliser son école au Cameroun : Guide complet 2026](https://www.ecotech-solutions.net/blog/guides/digitaliser-ecole-cameroun) : guide publié en 2026 — signal que la demande existe et est reconnue.
  - [EcoTech Solutions — Choisir le bon logiciel de gestion scolaire 2026](https://www.ecotech-solutions.net/blog/guides/choisir-logiciel-gestion-scolaire) : acteur local reconnaissant le besoin.
  - [ProsoftAfrica — School Management Software in Cameroon](https://www.prosoftafrica.com/school-management-software-in-cameroon-school-management-software-in-cameroon-prosoft-africa/) : concurrent générique africain.
- 🔥 **Fréquence du signal :** Modéré (mais renforcé par la pression gouvernementale documentée)
- 💰 **Taille de marché estimée au Cameroun :** Moyenne (5 000+ établissements privés ; école privée = 50 000–500 000 FCFA/an de frais de scolarité/élève)
- ✅ **Signaux de validation :**
  - 154 fermetures = preuve que le gouvernement applique les règles — demande forcée par la conformité.
  - Absence de plateforme nationale d'agrément = problème institutionnel reconnu.
  - EcoTech Solutions publie un guide de digitalisation scolaire en 2026 = validation commerciale du besoin.
  - Les écoles paient des frais de scolarité et des frais d'agrément = budget disponible.
- ⚠️ **Concurrents locaux existants :**
  - EcoTech Solutions (guide + logiciel, très local, petite structure)
  - ProsoftAfrica (générique africain, pas camerounais-specific)
  - Zukulu Feg, TurboSchool (identifiés semaine du 14 mai — à surveiller)
- 🌍 **Solutions africaines comparables :**
  - **Skoolex** (Côte d'Ivoire) — gestion scolaire francophone.
  - **Fedena** (Inde/Afrique) — open-source, déployé dans plusieurs pays.
- 💡 **Angle SaaS proposé :** Outil web + mobile pour directeurs d'écoles privées : registre élèves, suivi des inscriptions et des paiements de scolarité (Mobile Money), génération des bulletins scolaires, gestion du personnel enseignant (contrats, absences), tableau de bord de conformité MINEDUB/MINESEC (documents requis, dates d'échéance d'agrément). Tarification : 20 000–60 000 FCFA/an selon effectif.
- ⭐ **Score de validation (7/10) :** Signal renforcé cette semaine vs rapport précédent (était dans les idées "écartées" le 14 mai) — les 154 fermetures prouvent une pression gouvernementale réelle créant une demande de conformité. Reclassée en Top 10 cette semaine.

---

**#10 — Plateforme de Gestion des Tontines d'Entrepreneurs (B2B, avec Scoring Bancaire)**

- 💡 **Problème identifié :** Les tontines (njangi) déplacent plus de 1 500 milliards FCFA par an au Cameroun selon la Banque mondiale — plus que certaines banques locales. Les apps existantes (Djangui 3.0, Yankap, Tontiin) digitalisent les tontines de consommation (ménages, amis). Mais les tontines entrepreneuriales — groupements de PME cotisant pour financer à tour de rôle les projets de chacun — n'ont aucun outil dédié : pas de registre numérique des contributions, pas de notation de fiabilité membre, pas de mécanisme de prêt formalisé, et surtout, pas de connexion avec le système bancaire pour valoriser l'historique d'épargne collective comme preuve de solvabilité.
- 📍 **Secteur :** Fintech / Financement alternatif PME
- 🗣️ **Source(s) :**
  - [Djangui.net — Tontine au Cameroun : L'Épargne Communautaire Réinventée en 2026](https://djangui.net/blog/tontine-cameroun-epargne-communautaire-2026) : Djangui 3.0 confirme que MTN MoMo et Orange Money structurent désormais les tontines digitales — marché B2C saturé, angle B2B inexploité.
  - [Tontiin.com — How Tontiin is Revolutionizing Njangi Management in Cameroon](https://tontiin.com/en/blog/post/how-tontiin-is-revolutionizing-njangi-management-a/) : validation du marché B2C.
  - [Yankap.cm — La tontine digitale du Cameroun](https://yankap.cm/) : troisième acteur B2C confirmé.
  - [Paykko Blog — Qu'est-ce qu'une tontine ?](https://blog.paykko.com/blogs/quest-ce-quune-tontine) : 1 500 Mds FCFA/an de flux tontines au Cameroun.
- 🔥 **Fréquence du signal :** Modéré
- 💰 **Taille de marché estimée au Cameroun :** Moyenne (segment entrepreneurial : 10–15 % des 1 500 Mds FCFA = 150–225 Mds FCFA estimés)
- ✅ **Signaux de validation :**
  - Trois acteurs B2C actifs (Djangui, Yankap, Tontiin) = adoption culturelle massive du digital pour les tontines, mais angle B2B non adressé.
  - 1 500 Mds FCFA/an de flux = taille de marché documentée.
  - Connexion tontine → scoring bancaire : angle inexploité et potentiellement disruptif (voir idée #4).
- ⚠️ **Concurrents locaux existants :**
  - Djangui 3.0 (B2C)
  - Yankap (B2C)
  - Tontiin (B2C, avec module prêt entre membres)
  - Aucun acteur B2B dédié aux groupements d'entrepreneurs identifié.
- 🌍 **Solutions africaines comparables :**
  - **Esusu** (USA/diaspora africaine) — épargne collective digitale.
  - **Chipper Cash** (pan-africain) — transferts entre membres de groupe.
- 💡 **Angle SaaS proposé :** Plateforme web + mobile dédiée aux groupements d'entrepreneurs : registre membres et contributions, rotation de la mise automatisée par Mobile Money, notation de fiabilité membre (historique), module "prêt express" entre membres, et export d'un rapport de fiabilité PDF utilisable auprès des banques comme justificatif de capacité d'épargne. Abonnement : 10 000 FCFA/mois par groupe.
- ⭐ **Score de validation (7/10) :** Score maintenu — adoption culturelle massive prouvée, 1 500 Mds FCFA de flux validant la taille, angle B2B inexploité — mais l'entrée du marché nécessite un travail d'évangélisation auprès des groupements d'entrepreneurs.

---

## 📊 Signaux Faibles (idées à surveiller la semaine prochaine)

1. **KYC/Identité numérique pour fintech camerounaises** — Le projet national d'identité numérique biométrique (annoncé pour 2025, en cours) ouvrira une opportunité pour des solutions d'onboarding digital conforme. Plus de 40 % des résidents ruraux manquent d'ID officielle, augmentant les coûts KYC de 20 %. Signal à confirmer avec l'avancement du projet gouvernemental.

2. **Micro-assurance digitale via Mobile Money** — Les PME et travailleurs indépendants manquent d'accès à une assurance abordable. MTN et Orange ont les canaux de distribution. Aucun produit assurantiel micro-ticket adapté (matériel, stock, maladie) n'est clairement identifié. COBAC régule — barrière d'entrée élevée mais opportunité réelle.

3. **Plateforme marketplace agricole B2B (producteurs → acheteurs locaux)** — PATNUC cible 70 250 petits exploitants pour la digitalisation agropastorale avec subventions de contrepartie. Une marketplace qui connecte producteurs locaux (maïs, manioc, légumes, volaille) aux acheteurs formels (hôtels, supermarchés, restaurants) pourrait capter ce flux — aucun acteur dominant identifié.

4. **Gestion de flotte et visibilité fret routier** — Le lancement du GAC (PTP, avril 2026) valide la demande de digitalisation du transport routier. La lettre de voiture obligatoire numérique est un vecteur. Un SaaS de gestion de flotte adapté aux transporteurs camerounais (tracking, maintenance, chargement) serait complémentaire.

5. **Formation professionnelle certifiante en ligne (SkillTech local)** — PATNUC subventionne la formation numérique. Les formations Coursera/Udemy ne sont pas accessibles (pas de carte bancaire FCFA). Un LMS local avec certification reconnue État camerounais et paiement Mobile Money adresserait des centaines de milliers de jeunes en reconversion.

---

## 🚫 Idées Écartées Cette Semaine

- **Application de télémédecine B2C généraliste** : Healthlane, Waspito, E-Santé Cameroun (200+ médecins), MonDocteur237, Mhurai, MboaPharma sont tous actifs sur ce segment. Saturation précoce du B2C.

- **Agrégateur de paiement Mobile Money** : Maviance (300 Mds FCFA de flux), Diool (1,2 M utilisateurs), Monetbil, CinetPay, PayouGo, Tranzak couvrent le segment. Sur-concurrencé et licence COBAC requise.

- **Tontines B2C généralistes** : Djangui 3.0, Yankap, Tontiin — trois acteurs bien établis. Seul l'angle B2B entrepreneurial reste inexploité (idée #10 conservée).

- **Traçabilité cacao au niveau macro/institutionnel** : CICC/GS1 et TRACAM/NITIDAE couvrent le pilotage institutionnel. L'opportunité reste au niveau des coopératives individuelles (idée #2 conservée).

- **Logiciel ERP pour grandes entreprises** : Odoo (avec intégrateurs locaux), SAP, WEBGRAM SmartERP couvrent ce segment. La cible est les PME sans ERP (200 000+), pas les grands comptes.

---

## 📌 Sources les Plus Riches Cette Semaine

| Source | Qualité du signal | Meilleure contribution |
|---|---|---|
| [Econuma](https://econuma.com) | ⭐⭐⭐⭐⭐ | Confirmation maturité e-commerce 2026, 135,8 Mds FCFA Mobile Money, lacune logistique dernier kilomètre |
| [LeFisk.cm](https://lefisk.cm) | ⭐⭐⭐⭐⭐ | Documentation précise Fiscalis Harmony 2 / DGI 2026 — urgence comptabilité cloud validée |
| [Investir au Cameroun](https://www.investiraucameroun.com) | ⭐⭐⭐⭐⭐ | Traçabilité cacao/RDUE, obstacles crédit PME, énergie solaire — source la plus riche en données sectorielles |
| [Biro Integrated Tech](https://birointegratedtech.com) | ⭐⭐⭐⭐ | Signal nouveau : WhatsApp automation B2B — besoin exprimé avec exemple concret de perte de revenus |
| [Eco Finances](https://ecofinances.net) | ⭐⭐⭐⭐ | Lancement GAC (fret digital) + BGFIBANK/Visa (douanes) — cartographie des acteurs logistiques 2026 |
| [TechGriot](https://techgriot.co) | ⭐⭐⭐⭐ | Pannes Mobile Money documentées, frustrations commerçants — signal de douleur direct |
| [KAMERANDROID](https://kamer-android.com) | ⭐⭐⭐ | Frais cachés, taxe 4 FCFA/transaction, pannes MaxIt — validation des problèmes POS/paiement |
| [CED Cameroun](https://cedcameroun.org) | ⭐⭐⭐ | Gap entre annonces officielles (99 % tracés) et réalité terrain RDUE — signal critique pour idée #2 |
| [CAMEROONCEO](https://cameroonceo.com) | ⭐⭐⭐ | Analyse structurelle écosystème tech, financement, brain drain — contexte de fond utile |
| [StopBlabla Cam](https://www.stopblablacam.com) | ⭐⭐⭐ | 154 fermetures d'écoles — signal gouvernemental fort justifiant la reclassification de l'idée gestion scolaire |
| Reddit r/cameroon | ⭐ | Inaccessible cette semaine (restrictions scraping). À retenter via VPN ou recherche indirecte. |
| Quora francophone | ⭐ | Peu de résultats pertinents cette semaine. Source à privilégier directement pour les semaines suivantes. |

---

## 🔄 Évolutions vs Rapport du 14 Mai 2026

| Idée | Évolution | Motif |
|---|---|---|
| #1 — Comptabilité Cloud OHADA | Confirmée (9/10 → 9/10) | Fiscalis Harmony 2 (OTP/NIU) renforce l'urgence du connecteur DGI |
| #3 POS/Caisse Offline-First | Montée en score (8→9/10) | 135,8 Mds FCFA, volumes quadruplés, pannes MaxIt documentées, taxe 4 FCFA |
| #4 Logistique Dernier Km | Clarifiée (8/10 → 8/10) | GAC (fret) confirme la demande mais ne couvre pas le dernier kilomètre urbain |
| #8 CRM WhatsApp B2B | **NOUVELLE idée** (7,5/10) | Signal identifié cette semaine via Biro Integrated Tech — WhatsApp 95 % pénétration |
| Gestion scolaire | **Reclassée en Top 10** (#9, 7/10) | 154 fermetures = pression gouvernementale créant une demande de conformité réelle |
| Tontines B2C | Maintenue en #10 | Mais angle B2B entrepreneurial reste inexploité malgré la saturation B2C |

---

*Rapport généré le 24 mai 2026 — Prochaine analyse recommandée : 31 mai 2026*
*Méthodologie : recherche web multi-sources (Econuma, Investir au Cameroun, LeFisk.cm, TechGriot, EcoFinances, Biro Integrated Tech, CED Cameroun, StopBlabla Cam, KAMERANDROID, CamerooonCEO, Cairn.info, DataReportal, fintech.myriadgroup.com, et données agrégées sources publiques disponibles). Vérification systématique de l'existence de solutions locales avant classement. Reddit et Quora inaccessibles cette semaine — à retenter la semaine prochaine.*
