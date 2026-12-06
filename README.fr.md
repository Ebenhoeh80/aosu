# aosu-desktop (titre de travail)

[![Sponsoriser sur GitHub](https://img.shields.io/badge/%E2%9D%A4%20Sponsoriser%20sur%20GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Ebenhoeh80)
[![Faire un don via PayPal](https://img.shields.io/badge/%E2%9D%A4%20Faire%20un%20don-PayPal-00457C.svg?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/pool/9p84qTHCFr?sr=wccr)
[![Buy Me a Coffee](https://img.shields.io/badge/%E2%98%95%20Buy%20me%20a%20coffee-FFDD00.svg?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/daneben)

**Langue :** [English](README.md) · [Deutsch](README.de.md) · **Français** · [Español](README.es.md)



Projet open source indépendant (licence MIT) pour un client de bureau Linux et Windows destiné aux écosystèmes de caméras basés sur Tuya. Aosu est le premier écosystème pris en charge, et non le seul envisageable. Non affilié à Aosu/Glazero. Aucun code source, graphisme ni marque de l'application d'origine n'est utilisé.

## Statut : interface produit complète, chemins de données réels pour l'inventaire et les événements ; médias uniquement avec un adaptateur autorisé

**Version v0.1.1 (2 décembre 2026) :** version de maintenance avec dépendances mises à jour ; aucune modification fonctionnelle. Détails dans [RELEASE_NOTES.md](RELEASE_NOTES.md) et [CHANGELOG.md](CHANGELOG.md) ; versions allemandes dans [RELEASE_NOTES.de.md](RELEASE_NOTES.de.md) et [CHANGELOG.de.md](CHANGELOG.de.md).

L'application est **entièrement utilisable sans caméra réelle, sans compte cloud et sans `local_key` résolu** — c'est voulu : l'inventaire des appareils, l'historique des événements, le centre de notifications, le centre de diagnostic et les paramètres fonctionnent intégralement avec des appareils simulés. En outre, il existe des chemins réels en lecture seule : inventaire cloud et firmware, ainsi que le flux d'événements cloud (`/v1/event/getImageList` ; `errno=0` vérifié en conditions réelles, aucune ligne actuellement sur le compte de test), ainsi que `push-log`. La vidéo en direct, la communication bidirectionnelle (talk), les enregistrements, le PTZ et les commandes sont utilisables dans l'interface, mais ne prennent effet qu'avec un transport sous licence et vérifié. L'adaptateur officiel Tuya est implémenté et couvert par des tests unitaires, mais **pas encore vérifié en conditions réelles**. Les raisons pour lesquelles l'authentification réelle a pris autant de temps : `docs/adr-0001-client-strategy.md`, `docs/adr-0002-path-reassessment.md`.

### Ce qu'un nouvel utilisateur peut faire (sans matériel)

1. Lancer l'application → l'introduction explique ce qui est réel et ce qui est simulé.
2. Parcourir l'**inventaire des appareils**, filtrer (fabricant/statut), trier, regroupé par fabricant — y compris un second fabricant volontairement fictif (« Kestrel Labs ») pour vérifier l'architecture.
3. **Ouvrir un appareil** : vue d'ensemble, **Médias et contrôle**, diagnostic, transport, événements, notifications, métadonnées. L'onglet médias n'affiche que les réponses réelles du transport actif ; les fonctions non prises en charge apparaissent comme des erreurs, jamais comme un flux ou une commande inventée.
4. **Historique des événements** avec chronologie, filtre de gravité et recherche.
5. **Centre de notifications** : marquer comme lu, filtrer par gravité.
6. **Centre de diagnostic** : rapport des capacités, analyse des ports réseau, export au format JSON.
7. **Paramètres** : basculer entre les transports enregistrés (`mock`, `kestrel-mock`, `local`, `cloud`, `push-log`, `tuya-cloud`). `push-log` lit de vrais enregistrements push depuis un fichier JSONL et en déduit les événements, l'activité des appareils, les analyses et les exports. Pour `cloud` et `tuya-cloud`, le mot de passe et le secret client Tuya restent respectivement en RAM, uniquement pour cette session.

## Ce qui fonctionne aujourd'hui

| Domaine | Chemin | État (vérifié 2026-11-26) |
|---|---|---|
| Noyau Rust (trait `Transport`, modèle de capacités, diagnostic, registre, magasin d'événements) | `crates/aosu-core` | 89/89 tests réussis, 5 sondes live ignorées volontairement (1 E2E avec un enregistrement réel) |
| Connexion cloud réelle, liste des appareils, requête de firmware et flux d'événements | `crates/aosu-core/src/transports/cloud` | vérifié en conditions réelles : HTTP 200, `errno=0`, 5 appareils, 5 versions de firmware ; `/v1/event/getImageList` répond `errno=0` avec des champs observés (compte de test : 0 ligne). Identifiants uniquement en RAM, URL et identifiants d'images écartés |
| Adaptateur cloud Tuya officiel (projet IoT propre, « Link App Account ») | `crates/aosu-core/src/transports/tuya_cloud.rs` | compile et testé unitairement ; live, talk, commandes DP, charges PTZ et lecture cloud sont câblés, mais **pas vérifiés en conditions réelles**. Aucun secret d'APK ; configuration, jeton et URL de flux restent locaux au processus |
| Protocole LAN Tuya réutilisable | `crates/tuya-lan-protocol` | 5/5 tests réussis, indépendant de la marque |
| Application de bureau (Tauri + React), interface produit complète, onglet médias inclus | `app/` | 58/58 Vitest, 7/7 Playwright ; le repli hors ligne connaît les 6 transports du registre ; DTO sans repli mock pour live, talk, enregistrements et commandes |
| Intégration Home Assistant (modèle + pont de notifications) | `homeassistant/custom_components/aosu` | 12/12 tests réussis |
| Pont push, pipeline d'événements et magasin | `tools/notification_bridge.py`, `tools/event_pipeline.py`, `tools/event_store.py` | 44/44 tests réussis (14 pont, 16 pipeline, 10 magasin, 4 sonde LAN) |
| Diagnostic LAN passif | `tools/lan_probe.py` | accessible via l'interface |

Voir le `README.md` respectif dans `app/` et `homeassistant/` pour les commandes de développement, `docs/ROADMAP.md` pour l'avancement et `docs/ecosystem-integration.md` pour l'architecture de la plateforme.

## Contribuer : vérifier votre propre station de base sur le LAN

Si vous disposez d'une H1L sur votre propre réseau, un test passif est utile (lecture seule et contrôle de ports, sans connexion, sans cloud) :

```
python tools/lan_probe.py --listen 120
python tools/lan_probe.py --host <IP of the H1L>
```

Merci de publier les résultats sous forme d'issue, sans numéros de série, adresses MAC ni données de compte.

## Limites

Aucune extraction de clés d'applications OEM, aucun contournement de mécanismes de protection, aucun accès aux comptes ou appareils d'autrui. L'adaptateur Tuya n'utilise qu'un projet IoT propre et la liaison OAuth documentée « Link App Account » ; `client_secret`, jetons, URL de flux et données de session restent en RAM et ne sont jamais journalisés ni stockés. Les médias en direct restent verrouillés tant qu'aucun chemin éprouvé et conforme à la licence n'existe : la communication bidirectionnelle nécessite un go2rtc local, les enregistrements cloud une URL de rappel HTTPS joignable publiquement, le PTZ un test STOP réussi. Voir [SECURITY.md](SECURITY.md).

## ❤️ Soutenir ce projet

<div align="center">

**Je développe et maintiens ce projet pendant mon temps libre et je paie moi-même les frais courants — mon temps, l'électricité, les outils et le matériel informatique.**

Le parrainage est volontaire et n'ouvre droit à aucun support, aucune fonctionnalité ni aucun délai de réponse. Chaque contribution, même modeste, aide. Merci ! 🙏

  <img src="https://img.shields.io/badge/%E2%9D%A4%20Sponsoriser%20sur%20GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Sponsoriser sur GitHub" height="42">
</a>
  <img src="https://img.shields.io/badge/%E2%9D%A4%20Faire%20un%20don-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white" alt="Faire un don via PayPal" height="42">
</a>
  <img src="https://img.shields.io/badge/%E2%98%95%20Buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy Me a Coffee" height="42">
</a>

</div>

## Licence

MIT, voir [LICENSE](LICENSE). Toutes les découvertes, tous les documents et tous les scripts propres à ce projet sont couverts par cette licence. Les projets tiers (p. ex. `smart-aosu-cloud`, PolyForm Strict) ne sont que liés et évalués ; leur code n'est pas repris.
