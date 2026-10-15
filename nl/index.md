---
title: Privacybeleid - KipitHome
---

# Privacybeleid van KipitHome

**Laatst bijgewerkt: 15 oktober 2026**
**Uitgever: Youkar.** Contact: YoukarC@hotmail.com

> Deze tekst beschrijft wat de app doet. Het is geen juridisch advies.
>
> Ook beschikbaar in het [Français](../) · [English](../en/).

## In één zin

KipitHome is een volledig offline huisboekje, op Android en op iPhone en iPad.
De app heeft **geen server**, **geen account** en verstuurt zelf niets: wat je
erin noteert, verlaat je toestel alleen als **jij** het naar buiten brengt
(exporteren, delen, back-up van het toestel — zie verderop).

Geen enkele code in de app verstuurt je gegevens, en het label
"App-privacy" in de App Store zegt "Geen gegevens verzameld".

De enige communicatie van de app hangt samen met de optionele in-app-aankoop,
hieronder beschreven: ze verloopt met de winkel van je systeem (Apple of
Google) en bevat geen enkel gegeven uit je huisboekje.

## Wat op je toestel blijft

Alles wat je invoert: je woningen, je apparaten en hun serienummers, je
garanties en hun datums, foto's van facturen en typeplaatjes, de pdf-documenten
die je toevoegt, je onderhoudstaken en hun vervaldata, je verbruiksproducten,
je administratieve deadlines, en ook je instellingen.

Dit alles wordt lokaal opgeslagen, in de privéruimte van de app, waar andere
apps geen toegang toe hebben. Als je KipitHome verwijdert, worden deze
gegevens van het toestel gewist. Alleen de kopieën die je zelf hebt gemaakt
blijven bestaan (exports, back-up van het toestel — zie "Back-up van je
toestel") en, op iPhone en iPad, de wachtzin van de back-ups, die de
iOS-sleutelhanger na een verwijdering kan bijhouden.

## De toestemmingen, en waarom

### Op Android

- **Meldingen** — om je te waarschuwen dat een onderhoud binnenkort moet
  gebeuren of dat een garantie bijna afloopt. Optioneel: de app werkt ook
  zonder.
- **Opstarten van het toestel** — om diezelfde herinneringen opnieuw in te
  plannen na een herstart. Zonder dit zouden al je herinneringen bij de
  eerste herstart verdwijnen.
- **Trillen** — de haptische feedback van meldingen.
- **Vingerafdruk / biometrie** — de vergrendeling bij het openen, als je ze
  inschakelt, met terugval op de pincode of het patroon van het toestel. De
  controle gebeurt door Android; de app krijgt alleen "in orde" of "niet in
  orde" terug. Ze ziet nooit je vingerafdruk of je code, en KipitHome slaat
  niets biometrisch op.
- **Opslag, enkel op Android 12 en ouder** — een overblijfsel van
  bibliotheken voor het kiezen van bestanden, voor Android-versies die nog
  geen systeemkiezer hadden. Vanaf Android 13 wordt ze helemaal niet meer
  gevraagd.

Op Android vraagt KipitHome **geen toegang tot je fotobibliotheek**. Dat is
een belangrijk onderscheid: zo'n toestemming zou een app toelaten om door je
foto's te bladeren wanneer ze maar wil, zonder dat je het weet.

Dat is niet wat er gebeurt. Wanneer je een foto, een factuur of een pdf
toevoegt, opent de kiezer van Android — een systeemapp, niet de onze. Je
duidt daar een bestand aan, en Android geeft ons toegang tot dat ene bestand,
net lang genoeg om het naar de privéruimte van de app te kopiëren. De rest
zien we nooit.

Daarom verschijnt de toestemming "camera" ook niet op Android: een kasticket
fotograferen opent de camera van het systeem, die de afbeelding aan ons
doorgeeft.

### Op iPhone en iPad

- **Camera** — iOS vraagt je toestemming de eerste keer dat je vanuit
  KipitHome een kasticket of typeplaatje fotografeert. Je kunt ze op elk
  moment intrekken in de Instellingen van iOS.
- **Bestaande foto's** — die kies je via de fotokiezer van iOS. KipitHome
  ontvangt alleen de foto die je aanduidt. Afhankelijk van de iOS-versie kan
  er een toegangsvraag verschijnen; in elk geval bladert de app niet door je
  fotobibliotheek.
- **Face ID, Touch ID of toegangscode van het toestel** — de vergrendeling
  bij het openen, als je ze inschakelt. De controle gebeurt door iOS; de app
  krijgt alleen "geslaagd" of "mislukt" terug. Ze ziet noch je gezicht, noch
  je vingerafdruk, noch je code, en KipitHome slaat niets biometrisch op.
- **Meldingen** — iOS vraagt je toestemming, om je te waarschuwen dat een
  onderhoud binnenkort moet gebeuren of dat een garantie bijna afloopt.
  Optioneel: de app werkt ook zonder.

## In-app-aankoop (KipitHome Compleet)

KipitHome Compleet is een eenmalige, optionele aankoop. Die wordt volledig
afgehandeld door de App Store van Apple (iPhone en iPad) of door Google Play
(Android).

De betaling, het account en het ontvangstbewijs blijven bij Apple of Google,
volgens hun eigen privacybeleid. KipitHome ziet noch je naam, noch je e-mail,
noch je betaalmiddelen: de app krijgt alleen de bevestiging dat de aankoop
actief is, en bewaart die op je toestel.

"Aankopen herstellen" raadpleegt de winkel opnieuw op jouw verzoek. Daarvoor
neemt de app contact op met de winkel van je systeem (Apple of Google). Dat is
de enige communicatie van de app, en ze bevat geen enkel gegeven uit je
huisboekje.

## Wat de app niet doet

Er is **geen account** aan te maken: geen e-mailadres, geen wachtwoord, geen
profiel. Niets identificeert je.

Er is **geen bezoekersmeting**, geen analysetool, geen automatisch
crashrapport, geen advertentie-ID, **geen reclame**, en geen enkel component
van derden dat je gebruik zou observeren. De app bevat geen enkele
bibliotheek van dat type.

Niets wordt verkocht, verhuurd, gedeeld of doorgegeven aan wie dan ook — niet
uit belofte, maar omdat er geen enkel mechanisme bestaat om het te doen.

## Je back-ups

De app kan je gegevens naar een bestand exporteren, om van gsm te veranderen
of een kopie te bewaren. Dit bestand kan **versleuteld** worden met een
wachtzin die je zelf kiest: AES-256-GCM, uitgevoerd door de cryptografie van
het systeem (CryptoKit op iPhone en iPad, die van Android op Android), met een
sleutel afgeleid via PBKDF2-HMAC-SHA256 met 120.000 iteraties. Je wachtzin
wordt bewaard in de beveiligde kluis van je toestel (Keystore op Android,
iOS-sleutelhanger — Keychain — op iPhone en iPad), nooit in de gegevens van
de app.

Deze wachtzin kan niet worden hersteld. Als je ze kwijtraakt, is de
versleutelde back-up definitief onleesbaar — ook voor ons.

Waar dit bestand naartoe gaat, bepaal **jij**: lokale map, usb-stick, cloud,
e-mail. Vanaf het moment dat je het ergens anders naartoe stuurt, verlaat het
de app, en geldt het privacybeleid van de dienst die je hebt gekozen.

## Back-up van je toestel

- **iPhone en iPad**: als de iCloud-reservekopie van je toestel is
  ingeschakeld (Instellingen van iOS), bevat ze ook de gegevens van
  KipitHome, zoals die van andere apps. Ze wordt gemaakt door Apple, volgens
  hun eigen privacybeleid; je kunt ze uitschakelen in de Instellingen van iOS.
- **Android**: de automatische back-up van het systeem is uitgeschakeld voor
  KipitHome.

## Wanneer de app iets anders opent

Sommige functies geven de fakkel door aan een andere app op je toestel. Er
vertrekt niets zonder een actie van jou, en dan geldt het beleid van die app
of die dienst:

- **Officiële bronnen en websites**, en **links die je zelf hebt ingevoerd**
  (de pagina van een product, een online handleiding): geopend in je browser.
- **"Een fout melden"** en **"Mijn mening geven"**: openen je e-mailapp met een
  vooraf ingevuld bericht (voor een fout: de betrokken regel, het land, de
  datum van de inhoud). Jij leest het bericht, past het aan als je wilt, en
  jij verstuurt het.
- **Een dienstverlener bellen of mailen** van wie je de contactgegevens hebt
  genoteerd: opent je telefoon- of e-mailapp naar dat contact.
- **Delen of exporteren** (back-up, pdf, csv-export, foto): opent het
  deelmenu van het systeem, en jij kiest de bestemming.

Er wordt geen enkele inhoud van je huisboekje bij foutmeldingen of
feedbackberichten gevoegd.

## Kinderen

KipitHome richt zich niet tot kinderen en verzamelt bewust geen gegevens over
hen. Aangezien de app helemaal niets verzamelt, stelt de vraag zich voor hen
niet anders.

## Je rechten

De AVG (GDPR) geeft je een recht op toegang, rectificatie, wissing en
overdraagbaarheid van je gegevens. Hier oefen je die rechten rechtstreeks uit
in de app, zonder ons te schrijven en zonder vertraging:

- **Toegang en rectificatie**: alles wordt weergegeven en kan worden
  aangepast in de app.
- **Overdraagbaarheid**: de exportfunctie maakt een bestand dat je kunt
  meenemen.
- **Wissing**: de app verwijderen wist alle gegevens volledig.

Wij hebben geen enkele kopie van de gegevens in je huisboekje: we zouden ze
je niet kunnen bezorgen, noch in jouw plaats wissen, omdat we ze niet hebben.

**Berichten die je ons stuurt.** Als je ons schrijft (feedback, fout, vraag),
ontvangen we je e-mailadres en de inhoud van je bericht. Ze dienen enkel om je
te antwoorden en de app te verbeteren, worden nooit aan wie dan ook doorgegeven
en worden gewist wanneer het contact niet langer nuttig is, of eerder op
simpel verzoek via het onderstaande adres.

## De onderhoudsfiches

KipitHome biedt onderhoudsfiches aan — suggesties, waarvan jij de frequentie
kiest. Wanneer een onderwerp door regelgeving wordt omkaderd, verwijst de
fiche naar de officiële Belgische of Franse bron, met de datum waarop die link
werd nagekeken. De app berekent geen enkele wettelijke verplichting of
termijn, en vertegenwoordigt geen enkele overheidsdienst.

Deze inhoud kan fouten bevatten of intussen gewijzigd zijn. Bij twijfel is de
officiële bron doorslaggevend. KipitHome is geen juridisch advies.

## Wijzigingen

Als dit beleid verandert, wordt de datum bovenaan de pagina bijgewerkt. Omdat
de app je niet kan bereiken, moet je hier kijken.

## Contact

YoukarC@hotmail.com
