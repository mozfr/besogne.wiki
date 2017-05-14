Cette page du groupe de travail [[Communication]] sert à recenser les nouveautés ajoutées à Firefox, référencer les pages web qui en parlent et travailler en commun à la rédaction des articles de nouvelle version du navigateur de Mozilla ([toutes les 6 semaines ou à peu près](https://mozillazine-fr.org/produits/#calendrier_firefox "Calendrier des trains de sorties et versions de Firefox – MozillaZine-fr")).

Sommaire : [Firefox 53](#firefox-53) | [Firefox 54](#firefox-54) | [Firefox 55](#firefox-55) | [Firefox 56](#firefox-56) | [Firefox 57](#firefox-57) | [Test Pilot](#test-pilot)


| Version | Notes finales | Notes bêta | Notes Nightly | Notes développeurs | Compatibilité des sites | Compatibilité des modules | WebExtensions |
|---------| ------------- | ---------- | ------------ | ------------------ | ----------------------- | --------------- |--------------- |
| 54 Desktop | 13 juin 2017 | [21 avr. 2017](https://www.mozilla.org/en-US/firefox/android/54.0beta/releasenotes/ "Firefox for Android — Beta Notes (54.0beta) — Mozilla") | N/A | [54 – MDN](https://developer.mozilla.org/fr/Firefox/Releases/54 "Firefox 54 for developers – Mozilla – MDN") | [54](https://www.fxsitecompat.com/en-CA/versions/54/ "Firefox 54 Site Compatibility – Firefox Site Compatibility") | [5 avr. 2017](https://blog.mozilla.org/addons/2017/04/05/compatibility-firefox-54/ "Add-on Compatibility for Firefox 54 (5 avr. 2017) Mozilla Add-ons Blog") | [13 mars 2017](https://blog.mozilla.org/addons/2017/03/13/webextensions-firefox-54/ "WebExtensions in Firefox 54 (13 mars 2017) Andy McKay, Mozilla Add-ons Blog") |
| 54 Android | 13 juin 2017 | [21 avr. 2017](https://www.mozilla.org/en-US/firefox/android/54.0beta/releasenotes/ "Firefox for Android — Beta Notes (54.0beta) — Mozilla") | N/A |  |  |  |
| 55 Desktop | 8 août 2017 | ~ 12 juin 2017 | [6 mars 2017](https://www.mozilla.org/en-US/firefox/55.0a1/releasenotes/ "Firefox — Notes (55.0a1) — Mozilla") | [55 – MDN](https://developer.mozilla.org/fr/Firefox/Releases/55 "Firefox 55 for developers – Mozilla – MDN") | [55](https://www.fxsitecompat.com/en-CA/versions/55/ "Firefox 55 Site Compatibility – Firefox Site Compatibility") |  |
| 55 Android | 8 août 2017 | ~ 12 juin 2017 | N/A |  |  |  |

Légende : ~~nouveauté traitée dans le brouillon du futur article~~

## Firefox 53

(En Nightly depuis le 15/11/2016, en Aurora vers le 27/01/2017, sortira le mercredi 19/04/2017 à cause du lundi de Pâques)

_Report de Firefox 50-52_

6 sept. 2016 : How to use Firefox's new simplify page printing feature, Ian Paul, PCWorld http://www.pcworld.com/article/3115732/software/how-to-use-firefoxs-new-simplify-page-printing-feature.html

16 août 2016 : WebVR 1.0 available in Firefox Nightly, Kearwood "Kip" Gilbert, Mozilla VR Blog https://blog.mozvr.com/webvr-1-0-available-in-firefox-nightly/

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

20 oct. 2016 : Intent to ship: TLS 1.3 draft, Martin Thomson, mozilla.dev.platform via Google Groupes https://groups.google.com/forum/#!topic/mozilla.dev.platform/sfeqeMkyxCI

17 oct. 2016 : De meilleurs marque-pages par défaut pour Firefox Nightly : Better default bookmarks for Nightly, Pascal Chevrel, Firefox Nightly News https://blog.nightly.mozilla.org/2016/10/17/better-default-bookmarks-for-nightly/

1er nov. 2016 : async/await support in Firefox, Soledad Penadés, Firefox Nightly News https://blog.nightly.mozilla.org/2016/11/01/async-await-support-in-firefox/

7 nov. 2016 : Simuler les connexions lentes avec l'outil de limitation de la bande passante, dans Firefox Nightly  
Simulate slow connections with the network throttling tool, Soledad Penadés, Firefox Nightly News https://blog.nightly.mozilla.org/2016/11/07/simulate-slow-connections-with-the-network-throttling-tool/

23 nov. 2016 : Bugzilla@Mozilla : Bug 1282768 – Convert permission notifications to use two buttons instead of the drop-down menu https://bugzilla.mozilla.org/show_bug.cgi?id=1282768 New permission doorhanger UI has landed!  
Bugzilla@Mozilla : Bug 1271765 – Visual refresh of media controls https://bugzilla.mozilla.org/show_bug.cgi?id=1271765 The new HTML-based visual video controls have landed!  
They also note that work on the contextual warning for insecure passwords made great progress and is currently slated for Firefox 52. Flip `security.insecure_field_warning`.contextual.enabled to true and `signon.autofillForms.http` to false to test the feature. Bugzilla@Mozilla : Bug 1240829 – [userstory] Contextual Feedback on Insecure Passwords https://bugzilla.mozilla.org/show_bug.cgi?id=1240829  
the ability to style -moz-appearance: none checkbox and radio input form fields has landed on central! Aiming to try to uplift to 52. Bugzilla@Mozilla : Bug 418833 – can't define the style of input when the type is set to &quot;checkbox&quot; or &quot;radio&quot; with CSS https://bugzilla.mozilla.org/show_bug.cgi?id=418833
in https://blog.nightly.mozilla.org/2016/11/23/these-weeks-in-firefox-issue-6/

14 nov. 2016 : Firefox L10n Report – Aurora 52, Francesco Lodolo, Mozilla L10N https://blog.mozilla.org/l10n/2016/11/14/firefox-l10n-report-aurora-52/
> The entire /searchplugins folder was removed as part of Merge Day. Searchplugins are now stored directly in mozilla-central.

4 déc. 2016 : Firefox 51 Beta and 52 Developer Edition come with some important changes, Firefox Site Compatibility https://www.fxsitecompat.com/en-CA/blog/2016/firefox-51-beta-and-52-developer-edition-come-with-some-important-changes/
> Firefox 52 will [enable touch event support on Windows desktop](https://www.fxsitecompat.com/en-CA/docs/2016/touch-event-support-has-been-re-enabled-on-windows-desktop/). As explained in the document, you should never rely on touch events to detect mobile, or your site will be unusable for people using a touchscreen laptop.

10 janv. 2016 : Mozilla prévoit de retirer le module de déchiffrement de contenu Adobe Primetime de Firefox 52 in Firefox 52: Adobe Primetime CDM removal, Martin Brinkmann, gHacks http://www.ghacks.net/2017/01/10/firefox-52-adobe-primetime-cdm-removal/

----

27 sept. 2016 : Firefox 53: no support for Windows XP or Vista, Martin Brinkmann, gHacks http://www.ghacks.net/2016/09/27/firefox-53-no-support-for-windows-xp-or-vista/

10 nov. 2016 : Faire respecter la sécurité des contenus par défaut dans Firefox (centralisation des contrôles dans Necko)  
Enforcing Content Security By Default within Firefox, Christoph Kerschbaumer, Mozilla Security Blog https://blog.mozilla.org/security/2016/11/10/enforcing-content-security-by-default-within-firefox/
> For an in-depth description of our implementation, which will be fully enforced within Firefox (v. 53)…

_voir aussi Fx52_  
Bugzilla@Mozilla : Bug 1305453 – Prevent non-esr stand alone installers from installing on XP/Vista (Fx53 and up) https://bugzilla.mozilla.org/show_bug.cgi?id=1305453
> We plan to eol XP/Vista by first moving those users out to ESR 52. Once 52 merges to aurora, we should land changes to the stand alone installer to prevent install by XP and Vista users. Initially there shouldn't be an issue with running but eventually we'll import a system dependency that will break browser startup.

23 nov. 2016 : Bugzilla@Mozilla : Bug 418833 – can't define the style of input when the type is set to &quot;checkbox&quot; or &quot;radio&quot; with CSS https://bugzilla.mozilla.org/show_bug.cgi?id=418833
in https://blog.nightly.mozilla.org/2016/11/23/these-weeks-in-firefox-issue-6/

25 nov. 2016 : Firefox 53: better doorhanger notifications, Martin Brinkmann, gHacks http://www.ghacks.net/2016/11/25/firefox-53-better-doorhanger-notifications/ Firefox 53 aura un meilleur panonceau de notification qui ne partira pas quand vous cliquez ailleurs

12 janv. 2017 : Firefox 53 sortira avec un lecteur de JSON activé dans tous les canaux de distribution : Release, Beta et Aurora (DevEd) in Firefox 53: JSON Viewer on by default, Martin Brinkmann, gHacks http://www.ghacks.net/2017/01/12/firefox-53-json-viewer-on-by-default/

12 janv. 2017 : Report Site Issue button in Firefox Nightly, Mike Taylor https://miketaylr.com/posts/2017/01/report-site-issue-button-in-firefox-nightly.html Un bouton pour signaler un site dans Firefox Nightly

18 janv. 2017 : Deux nouveaux thèmes basés sur ceux de la DevEd devraient intégrer par défaut Firefox 53 actuellement en Nightly in These Weeks in Firefox: Issue 8, Mike Conley, Firefox Nightly News https://blog.nightly.mozilla.org/2017/01/18/these-weeks-in-firefox-issue-8/

16 févr. 2017 : The Road to Firefox 57 – Compatibility Milestones, Jorge Villalobos, Mozilla Add-ons Blog https://blog.mozilla.org/addons/2017/02/16/the-road-to-firefox-57-compatibility-milestones/
> Firefox will run in multiprocess mode by default for all users, with some exceptions. If your add-on has the multiprocessCompatible flag set to false, Firefox will run in single process mode if the add-on is enabled.
> Add-ons that are reported and confirmed as incompatible with Multiprocess Firefox (and don’t have the flag set to false) will be marked as incompatible and disabled in Firefox.
> Add-ons will only be able to load binaries using the Native Messaging API.
> No new legacy add-ons will be accepted on addons.mozilla.org (AMO). Updates to existing legacy add-ons will still be accepted.

## Firefox 54

(En Nightly depuis le 23/01/2017)

16 févr. 2017 : The Road to Firefox 57 – Compatibility Milestones, Jorge Villalobos, Mozilla Add-ons Blog https://blog.mozilla.org/addons/2017/02/16/the-road-to-firefox-57-compatibility-milestones/
> Legacy add-ons that work with Multiprocess Firefox in 53 may still run into compatibility issues due to followup work:
> Sandboxing will be launched in Firefox 54. Additional security restrictions will prevent certain forms of file access from content processes.

30 mars 2017 : Developer Edition 54: New inspector and debugger features, MDN help in the netmonitor, and more, Patrick Brosset, Mozilla Hacks https://hacks.mozilla.org/2017/03/developer-edition-54-new-inspector-and-debugger-features/

## Firefox 55

16 févr. 2017 : The Road to Firefox 57 – Compatibility Milestones, Jorge Villalobos, Mozilla Add-ons Blog https://blog.mozilla.org/addons/2017/02/16/the-road-to-firefox-57-compatibility-milestones/
> Legacy add-ons that work with Multiprocess Firefox in 53 may still run into compatibility issues due to followup work:
> Multiple content processes is being launched in Firefox 55. This enables multiple content processes, instead of the single content process currently used.

7 mars 2017 : Mozilla updating Firefox preferences, Martin Brinkmann, gHacks https://www.ghacks.net/2017/03/07/mozilla-updating-firefox-preferences/

14 mars 2017 : Firefox 55: Geolocation requires secure origin, Martin Brinkmann, gHacks https://www.ghacks.net/2017/03/14/firefox-55-geolocation-requires-secure-origin/

18 avr. 2017 : [Firefox L10n Report – Nightly 55](https://blog.mozilla.org/l10n/2017/04/18/firefox-l10n-report-nightly-55/ "Firefox L10n Report – Nightly 55 (18 avr. 2017) Francesco Lodolo,Mozilla L10N"), Mozilla L10N
> **Browser**
>
> Preferences are going to be [heavily reorganized](https://bugzilla.mozilla.org/show_bug.cgi?id=1335907). 13 existing files (513 strings) have been copied from /preferences to /preferences-old as part of merge day migration scripts.
>
> In some other cases, you will have to translate new strings twice, since the new preferences are currently only enabled in Nightly (hidden behind a preference), and might not move to Beta with Firefox 55.
>
> **Mobile**
>
> Searchplugins are now managed similarly to desktop. The entire mobile/searchplugins folder is not used anymore and has been removed as part of merge day.
>
> **New Languages**
>
> A few new languages are moving to Beta (and later release) with Firefox 54:
>
>* Burmese (my) for desktop.
>* Bulgarian (bg) and Kabyle (kab) for Android.

4 mai 2017 : Firefox propose l'option « Toujours ouvrir dans ce conteneur », qui permet de réduire le risque d'être victime d'un site de hameçonnage, Stéphane le calme, Developpez https://www.developpez.com/actu/134147/Firefox-propose-l-option-Toujours-ouvrir-dans-ce-conteneur-qui-permet-de-reduire-le-risque-d-etre-victime-d-un-site-de-hameconnage/

12 mai 2017 : Préférences de Firefox : la gestion globale des permissions reviendra dans une future version du navigateur : Firefox Settings: Permissions Management incoming, Martin Brinkmann, gHacks https://www.ghacks.net/2017/05/12/firefox-settings-permissions-management-incoming/

## Firefox 56


## Firefox 57

16 févr. 2017 : The Road to Firefox 57 – Compatibility Milestones, Jorge Villalobos, Mozilla Add-ons Blog https://blog.mozilla.org/addons/2017/02/16/the-road-to-firefox-57-compatibility-milestones/
> Firefox will only run WebExtensions.
> AMO will continue to support listing and updating legacy add-ons after the release of 57 in order to have an easier transition. The exact cut-off time for this support hasn’t been determined yet.
> Multiprocess compatibility shims are removed from Firefox. This doesn’t affect WebExtensions, but it’s one of the reasons went with this timeline.

16 févr. 2017 : Improving Themes in Firefox, Justin Dolske, Mozilla Add-ons Blog https://blog.mozilla.org/addons/2017/02/24/improving-themes-in-firefox/
> Our goal is to have this in place before Firefox 57 ships in November, which will end support for Complete Themes. We currently expect early testing to begin in Nightly over the next few months.

13 mai 2017 : Firefox 57 aura une fonctionnalité pour « rechercher un module équivalent » pour les extensions qui ne seront plus prises en charge alors : Firefox 57 gets &quot;find a replacement&quot; feature for unsupported extensions, Martin Brinkmann, gHacks https://www.ghacks.net/2017/05/13/firefox-57-gets-find-a-replacement-feature-for-unsupported-extensions/

14 mai 2017 : Objectif Firefox 57 : de nouvelles maquettes du thème redessiné Photon émergent : Firefox 57: new Photon design screenshots, Martin Brinkmann, gHacks https://www.ghacks.net/2017/05/14/firefox-57-new-photon-design-screenshots/

## Test Pilot

18 août 2016 : Firefox proposera (peut-être) de simplifier le partage des captures d'écran (via TestPilot),  Guillaume Belfiore, Clubic http://www.clubic.com/navigateur-internet/mozilla-firefox/actualite-813942-firefox-proposera-simplifier-partage-captures-ecran.html

1er oct. 2016 : Devenez pilote d’essai des nouveautés de Firefox - Communauté Mozilla francophone https://blog.mozfr.org/post/2016/10/Devenez-pilote-essai-des-nouveautes-Firefox

18 févr. 2017 : Des expériences Test Pilot s’arrêtent, d’autres arrivent - Communauté Mozilla francophone https://blog.mozfr.org/post/2017/02/experiences-Test-Pilot-arretent-autres-arrivent

22 févr. 2017 : SnoozeTabs and Pulse: New Experiments Coming to Firefox Test Pilot,  Nick Nguyen, The Mozilla Blog https://blog.mozilla.org/blog/2017/02/22/snoozetabs-and-pulse-new-experiments-coming-to-firefox-test-pilot/