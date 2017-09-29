Cette page du groupe de travail [[Communication]] sert à recenser les nouveautés ajoutées à Firefox, référencer les pages web qui en parlent et travailler en commun à la rédaction des articles de nouvelle version du navigateur de Mozilla ([toutes les 6 semaines ou à peu près](https://mozillazine-fr.org/produits/#calendrier_firefox "Calendrier des trains de sorties et versions de Firefox – MozillaZine-fr")).

Sommaire : [Firefox 56](#firefox-56) | [Firefox 57](#firefox-57) ) | [Firefox 58](#firefox-58)| [Test Pilot](#test-pilot)


| Version | Notes finales | Notes bêta | Notes Nightly | Notes développeurs | Compatibilité des sites | Compatibilité des modules | WebExtensions |
|---------| ------------- | ---------- | ------------ | ------------------ | ----------------------- | --------------- |--------------- |
| 56 Desktop | 26 sept. 2017 | [8 août 2017](https://www.mozilla.org/en-US/firefox/56.0beta/releasenotes/ "Firefox — Beta Notes (56.0beta) — Mozilla") | [12 juin 2017](https://www.mozilla.org/en-US/firefox/56.0a1/releasenotes/ "Firefox — Notes (55.0a1) — Mozilla") | [56 – MDN](https://developer.mozilla.org/fr/Firefox/Releases/56 "Firefox 56 for developers - Mozilla – MDN") | [56](https://www.fxsitecompat.com/en-CA/versions/56/ "Firefox 56 Site Compatibility – Firefox Site Compatibility") | [18 juil. 2017](https://blog.mozilla.org/addons/2017/07/18/compatibility-firefox-56/ "Add-on Compatibility for Firefox 56 (18 juil. 2017) Jorge Villalobos, Mozilla Add-ons Blog") | [10 août 2017](https://blog.mozilla.org/addons/2017/08/10/webextensions-firefox-56/ "WebExtensions in Firefox 56 – Mozilla Add-ons Blog") |
| 56 Android | 26 sept. 2017 | [8 août 2017](https://www.mozilla.org/en-US/firefox/android/56.0beta/releasenotes/ "Firefox for Android — Beta Notes (56.0beta) — Mozilla") | 12 juin 2017 |  |  |  |
| 57 Desktop | 14 nov. 2017 | [26 sept. 2017](https://www.mozilla.org/en-US/firefox/57.0beta/releasenotes/ "Firefox — Beta Notes (57.0beta) — Mozilla") | [2 août 2017](https://www.mozilla.org/en-US/firefox/57.0a1/releasenotes/ "Firefox — Nightly Notes (57.0a1) — Mozilla") | [57 – MDN](https://developer.mozilla.org/fr/Firefox/Releases/57 "Firefox Quantum 57 for developers - Mozilla – MDN") | [57](https://www.fxsitecompat.com/en-CA/versions/57/ "Firefox 57 Site Compatibility – Firefox Site Compatibility") |  | [28 sept. 2017](https://blog.mozilla.org/addons/2017/09/28/webextensions-in-firefox-57/ "WebExtensions in Firefox 57 (28 sept. 2017) Andy McKay, Mozilla Add-ons Blog") |
| 57 Android | 14 nov. 2017 | [26 sept. 2017](https://www.mozilla.org/en-US/firefox/android/57.0beta/releasenotes/ "Firefox for Android — Beta Notes (57.0beta) — Mozilla") | ~ 8 août 2017 |  |  |  |
| 58 Desktop | 16 janv. 2018 | ~ 14 nov. 2017 | [26 sept. 2017](https://www.mozilla.org/en-US/firefox/58.0a1/releasenotes/ "Firefox — Nightly Notes (57.0a1) — Mozilla") | 58 – MDN | 58 |  |  |
| 58 Android | 16 janv. 2018 | ~ 14 nov. 2017 | 26 sept. 2017 |  |  |  |

Légende : ~~nouveauté traitée dans le brouillon du futur article~~

## Firefox 56

_Reports de Firefox 50-55_

19 août 2016 : Firefox 51: new Search Restore feature, Martin Brinkmann, gHacks http://www.ghacks.net/2016/08/19/firefox-51-search-restore-feature/

24 août 2016 : Mozilla plans to add Webp support to Firefox, Martin Brinkmann, gHacks http://www.ghacks.net/2016/08/24/mozilla-webp-support-firefox/
> Il semble que Mozilla ait changé son fusil d'épaule et qu'il implémente le format d'images WebP de Google promettant une taille de fichier plus petite sans perdre la qualité de l'image. La prise en charge est désactivé par défaut derrière une préférence cachée.

13 oct. 2016 : Tor Project and Mozilla Making It Harder for Malware to Unmask Users, Joseph Cox, Motherboard https://motherboard.vice.com/read/tor-project-and-mozilla-making-it-harder-for-malware-to-unmask-users?update  
Le projet Tor et Mozilla rendent la vie difficile aux malwares qui veulent démasquer les utilisateurs (Richard Barnes, Firefox security lead, cité)
> At the moment, Firefox’s support will only work on platforms that have those sockets, like macOS and Linux. Barnes said support will be included with Firefox 51, which will be released in January.

----

19 sept. 2016 : Firefox : une première ébauche du nouveau débogueur open source, Vincent Hermann, Nextinpact ; testable dans Firefox Nightly http://www.nextinpact.com/news/101422-firefox-premiere-ebauche-nouveau-debogueur-open-source.htm
> Debugger rewrite in HTML, Console rewrite in HTML, Responsive Design Mode rewrite in HTML (A rewrite of Responsive Design Mode using HTML adds new features like a device selector (applies size, UA, dPR), UI redesign, and there's more still to come.) https://developer.mozilla.org/en-US/Firefox/Experimental_features#Developer_Tools

7 oct. 2016 : Firefox sandbox on Linux tightened, Gian-Carlo Pascutto, Garf's blog http://www.morbo.org/2016/10/firefox-sandbox-on-linux-tightened.html

1er nov. 2016 : async/await support in Firefox, Soledad Penadés, Firefox Nightly News https://blog.nightly.mozilla.org/2016/11/01/async-await-support-in-firefox/

4 déc. 2016 : Firefox 51 Beta and 52 Developer Edition come with some important changes, Firefox Site Compatibility https://www.fxsitecompat.com/en-CA/blog/2016/firefox-51-beta-and-52-developer-edition-come-with-some-important-changes/
> Firefox 52 will [enable touch event support on Windows desktop](https://www.fxsitecompat.com/en-CA/docs/2016/touch-event-support-has-been-re-enabled-on-windows-desktop/). As explained in the document, you should never rely on touch events to detect mobile, or your site will be unusable for people using a touchscreen laptop.

10 janv. 2016 : Mozilla prévoit de retirer le module de déchiffrement de contenu Adobe Primetime de Firefox 52 in Firefox 52: Adobe Primetime CDM removal, Martin Brinkmann, gHacks http://www.ghacks.net/2017/01/10/firefox-52-adobe-primetime-cdm-removal/

----

10 nov. 2016 : Faire respecter la sécurité des contenus par défaut dans Firefox (centralisation des contrôles dans Necko)  
Enforcing Content Security By Default within Firefox, Christoph Kerschbaumer, Mozilla Security Blog https://blog.mozilla.org/security/2016/11/10/enforcing-content-security-by-default-within-firefox/
> For an in-depth description of our implementation, which will be fully enforced within Firefox (v. 53)…

23 nov. 2016 : Bugzilla@Mozilla : Bug 418833 – can't define the style of input when the type is set to &quot;checkbox&quot; or &quot;radio&quot; with CSS https://bugzilla.mozilla.org/show_bug.cgi?id=418833
in https://blog.nightly.mozilla.org/2016/11/23/these-weeks-in-firefox-issue-6/

12 janv. 2017 : Firefox 53 sortira avec un lecteur de JSON activé dans tous les canaux de distribution : Release, Beta et Aurora (DevEd) in Firefox 53: JSON Viewer on by default, Martin Brinkmann, gHacks http://www.ghacks.net/2017/01/12/firefox-53-json-viewer-on-by-default/

16 févr. 2017 : The Road to Firefox 57 – Compatibility Milestones, Jorge Villalobos, Mozilla Add-ons Blog https://blog.mozilla.org/addons/2017/02/16/the-road-to-firefox-57-compatibility-milestones/
> Firefox will run in multiprocess mode by default for all users, with some exceptions. If your add-on has the multiprocessCompatible flag set to false, Firefox will run in single process mode if the add-on is enabled.
> Add-ons that are reported and confirmed as incompatible with Multiprocess Firefox (and don’t have the flag set to false) will be marked as incompatible and disabled in Firefox.
> Add-ons will only be able to load binaries using the Native Messaging API.
> No new legacy add-ons will be accepted on addons.mozilla.org (AMO). Updates to existing legacy add-ons will still be accepted.

----

16 févr. 2017 : The Road to Firefox 57 – Compatibility Milestones, Jorge Villalobos, Mozilla Add-ons Blog https://blog.mozilla.org/addons/2017/02/16/the-road-to-firefox-57-compatibility-milestones/
> Legacy add-ons that work with Multiprocess Firefox in 53 may still run into compatibility issues due to followup work:
> Sandboxing will be launched in Firefox 54. Additional security restrictions will prevent certain forms of file access from content processes.

----

7 mars 2017 : Mozilla updating Firefox preferences, Martin Brinkmann, gHacks https://www.ghacks.net/2017/03/07/mozilla-updating-firefox-preferences/

18 avr. 2017 : [Firefox L10n Report – Nightly 55](https://blog.mozilla.org/l10n/2017/04/18/firefox-l10n-report-nightly-55/ "Firefox L10n Report – Nightly 55 (18 avr. 2017) Francesco Lodolo,Mozilla L10N"), Mozilla L10N
> **Browser**
>
> Preferences are going to be [heavily reorganized](https://bugzilla.mozilla.org/show_bug.cgi?id=1335907). 13 existing files (513 strings) have been copied from /preferences to /preferences-old as part of merge day migration scripts.
>
> In some other cases, you will have to translate new strings twice, since the new preferences are currently only enabled in Nightly (hidden behind a preference), and might not move to Beta with Firefox 55.

4 mai 2017 : Firefox propose l'option « Toujours ouvrir dans ce conteneur », qui permet de réduire le risque d'être victime d'un site de hameçonnage, Stéphane le calme, Developpez https://www.developpez.com/actu/134147/Firefox-propose-l-option-Toujours-ouvrir-dans-ce-conteneur-qui-permet-de-reduire-le-risque-d-etre-victime-d-un-site-de-hameconnage/

12 mai 2017 : Préférences de Firefox : la gestion globale des permissions reviendra dans une future version du navigateur : Firefox Settings: Permissions Management incoming, Martin Brinkmann, gHacks https://www.ghacks.net/2017/05/12/firefox-settings-permissions-management-incoming/

11 juil. 2017 : Le support de <link rel=preload> a été ajouté: https://bugzilla.mozilla.org/show_bug.cgi?id=1222633 via https://forums.mozfr.org/viewtopic.php?p=845495#p845495
> https://w3c.github.io/preload/ https://w3c.github.io/preload/#use-cases

1er sept. 2017 : Firefox intègre un nouveau mode “headless” sans interface dans Firefox 55 pour Linux et Firefox 56 pour Windows et macOS  
Firefox gets a new headless mode, Martin Brinkmann, gHacks https://www.ghacks.net/2017/09/01/first-look-at-firefoxs-headless-mode/

11 sept. 2017 : Firefox joue la carte de la transparence, heso59, Comment ça marche http://www.commentcamarche.net/news/5870325-firefox-joue-la-carte-de-la-transparence  
> La technique est classique : proposer un lien lors de l'installation d'un navigateur Internet pour envoyer l'utilisateur consulter les clauses de politique de confidentialité. Tous les concurrents du marché le font, ou le faisaient, car dorénavant, Firefox veut changer de méthode. Selon la fondation Mozilla, moins de 1 % des utilisateurs cliquent sur le lien et lisent des conditions générales d'utilisation. Il était temps de prendre de nouvelles initiatives pour apporter plus de transparence sur ce sujet.
>
> Dès la mise à jour 56 du 26 septembre, la page de la politique de confidentialité va s'ouvrir automatiquement lors de l'installation de Firefox. Autre innovation évoquée sur le [blog de Mozilla](https://blog.mozilla.org/netpolicy/2017/09/06/making-privacy-transparent/ "Making Privacy More Transparent - Open Policy &amp; Advocacy") (lien en anglais): la structure de la page a été revisitée, pour tenir compte de l'importance des informations de chaque paragraphe. Concrètement, cela signifie que Firefox affichera en haut d'écran les éléments les plus essentiels de sa politique de collecte de données personnelles. Des paragraphes déroulants permettront également de détailler des points spécifiques.

## Firefox 57

16 févr. 2017 : The Road to Firefox 57 – Compatibility Milestones, Jorge Villalobos, Mozilla Add-ons Blog https://blog.mozilla.org/addons/2017/02/16/the-road-to-firefox-57-compatibility-milestones/
> Firefox will only run WebExtensions.
> AMO will continue to support listing and updating legacy add-ons after the release of 57 in order to have an easier transition. The exact cut-off time for this support hasn’t been determined yet.
> Multiprocess compatibility shims are removed from Firefox. This doesn’t affect WebExtensions, but it’s one of the reasons went with this timeline.

16 févr. 2017 : Improving Themes in Firefox, Justin Dolske, Mozilla Add-ons Blog https://blog.mozilla.org/addons/2017/02/24/improving-themes-in-firefox/
> Our goal is to have this in place before Firefox 57 ships in November, which will end support for Complete Themes. We currently expect early testing to begin in Nightly over the next few months.

13 mai 2017 : Firefox 57 aura une fonctionnalité pour « rechercher un module équivalent » pour les extensions qui ne seront plus prises en charge alors : Firefox 57 gets &quot;find a replacement&quot; feature for unsupported extensions, Martin Brinkmann, gHacks https://www.ghacks.net/2017/05/13/firefox-57-gets-find-a-replacement-feature-for-unsupported-extensions/

14 mai 2017 : Objectif Firefox 57 : de nouvelles maquettes du thème redessiné Photon émergent : Firefox 57: new Photon design screenshots, Martin Brinkmann, gHacks https://www.ghacks.net/2017/05/14/firefox-57-new-photon-design-screenshots/

17 août 2017 : Social API has been completely removed – Firefox Site Compatibility https://www.fxsitecompat.com/en-CA/docs/2017/social-api-has-been-completely-removed/

29 août 2017 : Firefox 57 (Firefox Nightly) : nouvelle liste des outils d'accessibilité tiers qui ont accès aux activités de navigation
Firefox 57 lists third-party accessibility tools that may spy on users, Martin Brinkmann, gHacks https://www.ghacks.net/2017/08/29/firefox-57-lists-third-party-accessibility-tools-that-may-spy-on-users/
Firefox veut éviter le détournement des options d'accessibilité à des fins d’espionnage, David Legrand, 30 août 2017 https://www.nextinpact.com/news/105049-firefox-veut-eviter-detournement-options-daccessibilite-a-fins-despionnage.htm

30 août 2017 :
* Nightly ce jour : prenez des captures d'écran depuis le menu d'actions de la page et accéder à vos captures via le bouton bibliothèque ; https://twitter.com/madhava/status/902880948940922880 Madhava Enros @madhava
* Nightly ce jour : une confirmation légère immédiate lors de la copie de l'URL et de l'envoi à un appareil dans le menu d'actions de la page https://twitter.com/madhava/status/902890798001344512 Madhava Enros @madhava
* Firefox 57 (Firefox Nightly) sera moins bavard avec les lecteurs d'écran dans certaines situations #accessibilité #a11y ; Firefox 57 will be less chatty to screen readers in some situations, Marco Zehe, Marco's Accessibility Blog https://www.marcozehe.de/2017/08/30/firefox-57-will-less-chatty-screen-readers-situations/

5 sept. 2017 : Brian Birtles @brianskold : My first Photon patch landed in @FirefoxNightly. Tab throbber CSS animations are now synchronized via Web Animations API. [GIF] https://twitter.com/brianskold/status/904892948663242752

## Firefox 58

19 sept. 2017 : Double authentification : le support des clés de sécurité (U2F) enfin natif dans Firefox, David Legrand, Next INpact https://www.nextinpact.com/news/105197-double-authentification-support-cles-securite-u2f-enfin-natif-dans-firefox.htm
> Il y a trois ans pourtant, [une implémentation avait été demandée](https://bugzilla.mozilla.org/show_bug.cgi?id=1065729#c0). S'en est suivie une longue discussion qui a tourné en rond… jusqu'au [début de l'année](https://bugzilla.mozilla.org/show_bug.cgi?id=1065729#c278). On apprenait ainsi que le support de l'U2F [était prévu pour le troisième trimestre](https://wiki.mozilla.org/Security/CryptoEngineering#Web_Authentication), avec une intégration finalisée attendue pour Firefox 58 qui doit arriver [dans quatre mois](https://wiki.mozilla.org/RapidRelease/Calendar).
>
> Mais cela pourrait arriver plus vite que prévu. Car [ce week-end](https://bugzilla.mozilla.org/show_bug.cgi?id=1065729#c287), de premiers utilisateurs commençaient à évoquer un dispositif fonctionnel au sein de la version Nightly de Firefox (branche 57) comme l'a repéré [@Sphinx_Twitt](https://twitter.com/Sphinx_Twitt/status/909842597891526656 "Julien / Sphinx sur Twitter : &quot;@Yubico @FirefoxNightly Il faut lire https://t.co/CXe6AfHvTq (poke @davlgd)&quot;"). Nous avons pour notre part pu confirmer que tout fonctionnait bien avec une clé U2F de base et un modèle Yubikey 4, aussi bien sous Linux (Debian Stretch) que Windows 10 (Creators Update).

## Test Pilot
