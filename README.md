# Skills

Een openbare verzameling handige skills voor AI-assistenten, bedoeld om te delen,
aan te passen en opnieuw te gebruiken. Er zijn nog geen skills toegevoegd.

## Skills toevoegen

Geef elke skill een eigen map onder `skills/`, bijvoorbeeld:

```text
skills/
└── mijn-skill/
    ├── SKILL.md
    └── scripts/     (optioneel)
```

Beschrijf in `SKILL.md` het doel, wanneer de skill gebruikt moet worden, de
benodigdheden en de instructies. Vermeld eventuele beperkingen, vereiste
toegangsrechten en afhankelijkheden. Volg het skillformaat van de beoogde
AI-assistent; ondersteuning en installatie kunnen per toepassing verschillen.

## Skills gebruiken

1. Kies een skill en lees het bijbehorende `SKILL.md`.
2. Controleer instructies en eventuele scripts voordat je ze uitvoert.
3. Volg de installatie-instructies van je AI-assistent en de gekozen skill.

Geef alleen noodzakelijke toegangsrechten en probeer scripts eerst uit in een
veilige testomgeving. Skills kunnen fouten bevatten; controleer de resultaten.

## Bijdragen

Suggesties en foutmeldingen zijn welkom via issues; verbeteringen via pull
requests. Houd iedere wijziging gericht en beschrijf hoe je de skill hebt
gecontroleerd. Voeg geen wachtwoorden, tokens, persoonsgegevens of materiaal
zonder toestemming toe. Deel voor een beveiligingsprobleem geen gevoelige
details in een openbaar issue; gebruik GitHubs private vulnerability reporting
als dat is ingeschakeld.

## Aanbevolen GitHub-instellingen

Deze checklist betreft instellingen op GitHub; ze worden **niet automatisch**
door deze bestanden geactiveerd:

- **Zichtbaarheid:** kies `Public` zodat anderen de skills kunnen bekijken.
  Openbaar betekent niet dat iedereen rechtstreeks kan pushen: geef alleen
  vertrouwde medewerkers schrijftoegang en laat anderen pull requests indienen.
- **Standaardbranch:** gebruik bijvoorbeeld `main`. Bescherm deze met een
  branch ruleset die pull requests verplicht en force-pushes en verwijderen
  blokkeert. Verplicht pas goedkeuring door een ander als er een tweede
  maintainer beschikbaar is; koppel verplichte statuschecks pas als er CI is.
- **Beveiliging:** schakel secret scanning, push protection en private
  vulnerability reporting in waar beschikbaar. Voeg bij toekomstige
  afhankelijkheden Dependabot-waarschuwingen en beveiligingsupdates toe.
- **GitHub Actions:** als je later workflows toevoegt, geef het `GITHUB_TOKEN`
  standaard alleen leestoegang en laat workflows van externe bijdragers
  goedkeuren voordat ze worden uitgevoerd.
- **GitHub Apps:** verbind alleen apps die je echt nodig hebt, met minimale
  rechten en bij voorkeur alleen toegang tot deze repository.
- **Git-objectformaat:** deze repository gebruikt al SHA-1; voor deze inrichting
  is geen wijziging nodig.

De `.gitignore` houdt gangbare lokale bestanden en geheimen buiten nieuwe
commits, maar is geen beveiligingsgarantie en werkt niet voor bestanden die al
worden gevolgd. Controleer daarom altijd je diff. Trek per ongeluk gepubliceerde
tokens of sleutels direct in; alleen het bestand verwijderen is niet voldoende.

## Licentie

De eigen inhoud van deze repository is beschikbaar onder de [MIT-licentie](LICENSE).
Je mag deze gebruiken, aanpassen en verspreiden, ook commercieel, met behoud van
de copyright- en licentievermelding. De inhoud wordt zonder garantie aangeboden.
Respecteer voor eventueel toegevoegd materiaal van derden de bijbehorende
licentie en vermeld de herkomst.