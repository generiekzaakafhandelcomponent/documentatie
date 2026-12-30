# Releases

### GZAC Valtimo v13.60.0

30 december 2026 - een nieuwe release met verbeteringen en bugfixes:

* Er is een nieuwe Document preview-formuliercomponent toegevoegd waarmee gebruikers documenten direct binnen een taakformulier kunnen bekijken. PDF-bestanden en afbeeldingen worden in het formulier weergegeven, terwijl andere bestandstypen in een nieuw tabblad kunnen worden geopend.
* De zoekmogelijkheden binnen de takenlijst zijn uitgebreid. Taken kunnen nu ook worden gezocht op de volledige naam van de toegewezen behandelaar.
* Er zijn ook diverse problemen opgelost, waaronder: taakgegevens worden na een zaakmigratie correct opgeslagen in de bijbehorende building blocks, datumvelden behouden hun leesbare weergave, sortering op datum houdt ook rekening met het tijdstip en vaste zoekopties in dropdownlijsten worden correct meegenomen bij het exporteren en importeren van zaakdefinities. Daarnaast is een probleem opgelost waarbij de zoekknop binnen IKO onterecht geblokkeerd bleef.

### GZAC Valtimo v13.59.0

23 december 2026 - een nieuwe release met verbeteringen en bugfixes:

* Er zijn diverse problemen opgelost, waaronder: de audittrail van een zaak toont nu ook taak- en procesactiviteiten van gekoppelde building blocks, toegangsrechten worden vooraf gecontroleerd bij het wijzigen van een zaak en het starten van een proces, en zoekvelden worden correct geopend en opgeslagen.
* Daarnaast worden de typen lijstkolommen en zoekvelden binnen zaakgroepen weergegeven in de gekozen taal. Afgeronde taken verdwijnen nu ook direct uit de takenlijst van andere gebruikers die dezelfde zaak geopend hebben.
* Tot slot is een beveiligingsverbetering doorgevoerd rondom het importeren van externe pluginconfiguraties. Hiermee wordt ongeautoriseerde toegang tot serverinstellingen en bestanden voorkomen en wordt het versturen van verzoeken naar ongewenste adressen geblokkeerd.

### GZAC Valtimo v13.58.0

16 december 2026 - een nieuwe release met verbeteringen en bugfixes:

* Gebruikers kunnen nu zelf bepalen of hun takenlijsten automatisch of handmatig worden vernieuwd. Deze voorkeur wordt per gebruiker opgeslagen en geldt voor alle takenlijsten. Bij handmatig vernieuwen is zichtbaar wanneer de lijst voor het laatst is bijgewerkt. Ook is het automatisch vernieuwen geoptimaliseerd, zodat meerdere taakwijzigingen in één keer worden verwerkt.
* Daarnaast is een probleem opgelost waarbij specifieke gegevens uit een lijst niet correct konden worden gekoppeld aan een building block.

### GZAC Valtimo v13.57.0

9 december 2026 - een nieuwe release met verbeteringen en bugfixes:

* De configuratie van externe plugins is flexibeler gemaakt. Aanvullende pluginhost-adressen kunnen nu worden toegevoegd zonder de bestaande lijst met toegestane adressen te overschrijven.
* Processen met een timer als startmoment kunnen nu automatisch een nieuwe zaak aanmaken, mits het proces hiervoor is geconfigureerd.
* Daarnaast is een probleem opgelost waarbij de naam van het toegewezen team niet correct werd weergegeven in het zaaklogboek.
* Tot slot zijn beveiligingsverbeteringen doorgevoerd rondom externe plugins. De controle op toegestane pluginhost-adressen is aangescherpt om te voorkomen dat gevoelige configuratiegegevens naar ongeautoriseerde systemen worden verstuurd.

### GZAC Valtimo v13.56.0

25 november 2026 - een nieuwe minor release met nieuwe functionaliteiten en bugfixes:

* Externe plugins kunnen nu met elkaar samenwerken. Zo kan een plugin gebruikmaken van functionaliteiten die door een andere plugin worden aangeboden, zoals het genereren van een brief of het ophalen van gegevens. Beheerders bepalen welke plugins aan elkaar worden gekoppeld en kunnen de voortgang van langdurige verzoeken vanuit de beheeromgeving volgen en beheren.
* Vanuit schermen van externe plugins kunnen gebruikers nu rechtstreeks een zaakdetailpagina openen, mits zij over de juiste toegangsrechten beschikken. Daarnaast past de weergave van pluginconfiguraties zich automatisch aan de hoeveelheid getoonde informatie aan.
* Er zijn ook diverse problemen opgelost, waaronder: documenten kunnen met de juiste rechten worden bewerkt, ook wanneer deze een definitieve status hebben en de Documenten API dit ondersteunt. Formulieren die nog binnen processen worden gebruikt, kunnen niet meer worden verwijderd.&#x20;
*   Daarnaast zijn verbeteringen doorgevoerd in de navigatie, de weergave van paginatitels, vertalingen en het openen van externe pluginpagina’s.



### GZAC Valtimo v13.55.0

18 november 2026 - een nieuwe minor release met nieuwe functionaliteiten en bugfixes:

* Het beheer van OpenSearch is uitgebreid met een nieuw overzicht van zaken die niet correct zijn geïndexeerd. Beheerders kunnen zien welke zaken problemen hebben en deze afzonderlijk of allemaal tegelijk opnieuw laten verwerken.
* Daarnaast is het opnieuw opbouwen van zoekindexen verbeterd. Dit kan nu per zaakdefinitie worden uitgevoerd, zonder dat de zakenlijsten tijdelijk onbeschikbaar worden. Bij het inschakelen van OpenSearch worden bestaande zaken automatisch op de achtergrond geïndexeerd.
* De prestaties van team- en zakenlijsten zijn verbeterd, vooral in omgevingen met veel teams of gebruikers. Ook kan de sleutel van een dashboard voortaan handmatig worden aangepast.
* Er zijn diverse problemen opgelost, waaronder: zaken blijven zichtbaar wanneer het indexeren niet lukt, zoekresultaten worden correct weergegeven bij verschillende veldtypen, het startmenu wordt automatisch bijgewerkt bij statuswijzigingen en het aanpassen van de volgorde van tabs en widgets werkt weer in Safari. Daarnaast zijn verbeteringen doorgevoerd voor imports, dashboards, toegangsrechten, proceslinks en de Notificaties API.

### GZAC Valtimo v13.54.0

11 november 2026 - een nieuwe minor release met nieuwe bugfixes en functionaliteiten:

* Zaakgroepen kunnen nu rechtstreeks vanuit de beheeromgeving worden verwijderd. De bijbehorende zaakdefinities en zaken blijven behouden. Daarnaast zijn de zoekmogelijkheden binnen zaakgroepen verbeterd, met een duidelijk onderscheid tussen exact zoeken en zoeken op een deel van de tekst.
* De kleurweergave van zaakgroepen en zaaktypen is verbeterd. De ingestelde kleuren zijn nu consistent zichtbaar in het zakenoverzicht en het navigatiemenu.
* Er zijn ook diverse problemen opgelost, waaronder: instellingen van startformulieren blijven correct behouden, verborgen acties blijven verborgen na wijzigingen in zaakdefinities, pluginconfiguraties worden correct meegenomen bij imports en dashboardgrafieken blijven overzichtelijk bij grote hoeveelheden gegevens. Daarnaast zijn verbeteringen doorgevoerd in de weergave van formuliergegevens en de navigatie.
* Tot slot zijn meerdere belangrijke beveiligingsverbeteringen doorgevoerd. De toegangscontrole op bestanden en documenten is aangescherpt, zodat gebruikers alleen bestanden kunnen bekijken, toevoegen of verwijderen waarvoor zij de juiste rechten hebben. Ook zijn de controles bij het uploaden van bestanden en het gebruik van de Objecten API en Documenten API verbeterd.

### GZAC Valtimo v13.53.0

4 november 2026 - een nieuwe minor release met nieuwe bugfixes en functionaliteiten:

* Zaakdefinities kunnen nu worden samengevoegd in zaakgroepen, met één gezamenlijk zakenoverzicht en eigen lijstkolommen en zoekvelden. Zaakgroepen kunnen via de beheeromgeving worden aangemaakt, beheerd, geëxporteerd en geïmporteerd.
* Er is een nieuw zakenoverzicht toegevoegd waarin gebruikers alle zaakgroepen en zaaktypen kunnen bekijken waarvoor zij toegang hebben. Veelgebruikte onderdelen kunnen worden vastgezet in het navigatiemenu en zaakgroepen en zaaktypen kunnen een eigen kleur krijgen.
* De weergave van documentacties is verbeterd. Acties die niet beschikbaar zijn, kunnen nu volledig worden verborgen en plugins kunnen eigen acties toevoegen.&#x20;
* Langere teksten van meer dan 4.000 tekens kunnen nu correct worden opgeslagen en weergegeven in formulieren.
* Er zijn ook diverse problemen opgelost, waaronder: zaken zonder status kunnen weer correct worden geopend, zaakdefinities met bestaande building blocks kunnen worden geïmporteerd, instellingen in de proceseditor blijven behouden en widgets houden correct rekening met ingestelde voorwaarden en toegangsrechten. Ook zijn problemen met dubbele procesvermeldingen bij imports en het invoeren van widgetvoorwaarden verholpen.

### GZAC Valtimo v13.52.0

28 oktober 2026 - een nieuwe minor release met nieuwe bugfixes:

* Er zijn ook diverse problemen opgelost, waaronder: zaakdetailpagina’s zonder headerwidget worden correct geopend, formulieren kunnen niet meer per ongeluk meerdere keren worden verzonden, foutmeldingen vanuit plugins worden correct verwerkt binnen processen en building blocks, dashboardwidgets tonen nauwkeurige aantallen en wijzigingen in taken worden correct opgeslagen. Daarnaast verdwijnen afgeronde taken direct uit de takenlijst.
* Tot slot zijn meerdere belangrijke beveiligingsverbeteringen doorgevoerd. De toegang tot procesgegevens en beheerfunctionaliteiten is verder beperkt tot bevoegde gebruikers. Ook is de beveiliging van JavaScript-uitvoering aangescherpt en wordt voorkomen dat gevoelige informatie via formulieren of tussentijdse opslag toegankelijk wordt.

### GZAC Valtimo v13.51.0

21 oktober 2026 - een nieuwe minor release met nieuwe functionaliteiten en bugfixes:

* De Documenten API plugin is uitgebreid met een nieuwe actie waarmee documenten direct vanuit een proces kunnen worden verwijderd. Hierbij worden dezelfde controles uitgevoerd als bij het verwijderen van documenten via de applicatie.
* De weergave van bedragen in formulieren is verbeterd. Valutasymbolen, duizendtallen, decimalen en negatieve bedragen worden nu correct weergegeven volgens de ingestelde taal- en landinstellingen.
* Daarnaast zijn enkele problemen opgelost: bij het openen van een taak vanuit een gefilterde takenlijst worden de toegewezen gebruiker en het team weer correct weergegeven. Ook is de beveiliging van foutmeldingen aangescherpt, zodat technische details niet langer standaard zichtbaar zijn voor gebruikers.

### GZAC Valtimo v13.50.0

14 oktober 2026 - een nieuwe minor release met nieuwe functionaliteiten en bugfixes:

* Er is een nieuw zijpaneel toegevoegd waarmee gebruikers taken, formulieren en aanvullende informatie direct naast de zaakdetailpagina kunnen bekijken. Het paneel blijft geopend bij het wisselen tussen zaak-tabs en behoudt de ingevulde formuliergegevens. De breedte kan naar wens worden aangepast en wordt automatisch onthouden.&#x20;
* Ook externe plugins kunnen informatie in het zijpaneel tonen. Daarnaast past de weergave van actieknoppen zich automatisch aan de beschikbare schermruimte aan, waardoor de interface overzichtelijk blijft.
* Tot slot zijn diverse beveiligingsverbeteringen doorgevoerd. De toegangscontrole op zaakgegevens, documenten, widgets en procesinformatie is aangescherpt, zodat gebruikers alleen informatie kunnen bekijken waarvoor zij de juiste rechten hebben. Ook is de toegang tot configuratiebestanden beter beveiligd.

### GZAC Valtimo v13.49.0

7 oktober 2026 – een nieuwe minor release met voornamelijk systeemverbeteringen en bugfixes:

* De zakenlijst blijft beschikbaar wanneer externe gegevens voor een zaak niet kunnen worden opgehaald
* De formulieren blijven in het zijpaneel geopend bij het wisselen tussen zaak-tabs en worden startformulieren op alle tabs correct in het zijpaneel geopend.
* Daarnaast zijn er diverse problemen opgelost, waaronder: widgets en zoekresultaten tonen nu een duidelijke melding met de mogelijkheid om opnieuw te proberen wanneer gegevens niet geladen kunnen worden, definitieve building blocks kunnen correct naar productieomgevingen worden uitgerold en gebruikte form flows kunnen vanuit conceptversies worden verwijderd en andere...

### GZAC Valtimo v13.48.0

30 september 2026 - een nieuwe minor release met nieuwe functionaliteiten en bugfixes

* Lopende zaken kunnen nu worden gemigreerd naar een nieuwere versie van de zaakdefinitie. Met een migratieplan kunnen zaakgegevens, actieve processen en building blocks worden overgezet, zodat wijzigingen ook toegepast kunnen worden op zaken die al in behandeling zijn. Migraties kunnen handmatig, gepland of automatisch na een ander migratieplan worden uitgevoerd.
* Building blocks worden automatisch meegenomen tijdens een zaakmigratie. Ze kunnen naar een nieuwe versie worden overgezet, vervangen, toegevoegd of weer onderdeel worden van de hoofdzaak.
* De Documenten API plugin is uitgebreid met een nieuwe actie waarmee vanuit een proces een trefwoord aan een bestaand document kan worden toegevoegd.
* Er zijn ook diverse problemen opgelost, waaronder een probleem waarbij het kiezen van een startproces niet het bijbehorende startformulier opende. Het startformulier wordt nu weer correct weergegeven en zaakpagina’s met meerdere widgets laden sneller.

### GZAC Valtimo v13.47.0

23 september 2026 - een nieuwe minor release met nieuwe functionaliteiten, bugfixes en beveiligingsverbeteringen

* Er is ondersteuning toegevoegd voor **externe plugins** die buiten de applicatie-backend draaien. Beheerders kunnen deze plugins en externe applicaties rechtstreeks vanuit de beheeromgeving koppelen, installeren, configureren en beheren.
* De takenwidget biedt nu uitgebreidere filtermogelijkheden. Taken kunnen worden gefilterd op één zaaktype en voorwaarden kunnen flexibel worden gecombineerd, waardoor specifiekere tellingen in één widget mogelijk zijn.
* De Catalogi API plugin is uitgebreid met nieuwe acties waarmee roltypen van een zaaktype kunnen worden opgehaald en gebruikt binnen processen en formulieren.
* Het taakpaneel op de zaakdetailpagina kan nu breder of smaller worden gemaakt. De gekozen breedte wordt automatisch onthouden, ook na opnieuw inloggen.
* Daarnaast is de opstarttijd aanzienlijk verbeterd voor grote zaakdefinities met veel processen.
* Er zijn ook diverse problemen opgelost, waaronder: building block-acties kunnen correct op andere versies worden opgeslagen en oudere versies van SmartDocuments of Exact zorgen niet langer voor het onbedoeld meenemen van een oudere Valtimo-versie.
* Tot slot zijn meerdere belangrijke beveiligingsverbeteringen doorgevoerd, waaronder strengere beveiliging van JavaScript-taken en updates voor databaseverbindingen en onderliggende softwarecomponenten.

### GZAC Valtimo v13.46.0

16 september 2026 - een nieuwe minor release met nieuwe functionaliteiten en bugfixes

* Bij het toevoegen van lijstkolommen en zoekvelden wordt nu automatisch een sleutel voorgesteld op basis van de ingevoerde titel. Deze kan indien nodig handmatig worden aangepast
* In de proceseditor krijgen nieuwe processtappen automatisch een herkenbare ID op basis van hun naam, waardoor processen eenvoudiger te configureren en beheren zijn.
* Er zijn ook diverse problemen opgelost, waaronder: bestanden die vanuit een building block worden geüpload, worden correct aan de zaak toegevoegd, paginering in zaken- en takenlijsten werkt correct bij sortering, getallen en standaardteksten in formulieren worden weergegeven volgens de gekozen taal, en trage externe systemen blokkeren andere onderdelen van de applicatie niet langer. Daarnaast is de verwerking van trage Zaken- en Objecten API-calls verbeterd en kunnen zoekvelden in takenlijsten zonder titel worden opgeslagen.

### GZAC Valtimo v13.45.0

9 september 2026 - een nieuwe minor release met nieuwe functionaliteiten en bugfixes

* De takenlijst kan nu optioneel handmatig worden vernieuwd. Met deze instelling blijft de lijst ongewijzigd totdat de gebruiker op 'Taken vernieuwen' klikt, zodat taken tijdens het werken niet onverwacht van positie veranderen.
* De eerste keer openen van de applicatie is aanzienlijk sneller gemaakt doordat alleen onderdelen worden geladen die op dat moment nodig zijn.&#x20;
* Ook automatische updates van de takenlijst verlopen nu op de achtergrond, zonder zoeken, sorteren of lezen te onderbreken.
* Systeemprocessen kunnen voortaan net als andere processen worden aangepast en opgeslagen, zonder bestaande zaken te beïnvloeden.&#x20;
* Het scherm voor procesmigratie vernieuwd en overzichtelijker gemaakt.
* Er zijn ook diverse problemen opgelost, waaronder: alle zaak- en procesversies worden weer correct weergegeven en gesorteerd, zaken kunnen worden verwijderd wanneer de gekoppelde zaak in de Zaken API al is verwijderd, documenten uit form flows worden correct aan de zaak toegevoegd en niet meer dubbel opgeslagen, bedragen in formulieren worden correct weergegeven en pluginconfiguraties behouden de juiste instellingen. Ook zijn verbeteringen doorgevoerd voor procesmigratie, takenlijsten en Notificaties API-abonnementen.

### GZAC Valtimo v13.44.0

2 september 2026 - een nieuwe minor release met nieuwe functionaliteiten en bugfixes:

* Form flows kunnen nu visueel worden opgebouwd met de nieuwe Editor (beta), als alternatief voor de bestaande JSON-editor. Stappen, overgangen en acties kunnen via een overzichtelijke interface worden ingesteld en direct worden gevalideerd.
* Er is een nieuwe E-mail preview Form.io-component toegevoegd waarmee een gegenereerde e-mail direct in een formulier kan worden bekeken. Zo kan een zaakbehandelaar de volledige e-mail controleren voordat deze verder wordt verwerkt.
* Het verwerken van documenten en zaken is sneller gemaakt, met name bij grotere configuraties.&#x20;
* Daarnaast is het building block-overzicht verbeterd met zoeken, sorteren en paginering, waardoor building blocks eenvoudiger te vinden en beheren zijn.
* Het leegmaken van velden houdt nu beter rekening met de regels van het zaakmodel, waardoor wordt voorkomen dat verplichte gegevens onbedoeld worden verwijderd.
* Er zijn ook diverse problemen opgelost, waaronder: dropdownlijsten en veldselecties worden correct weergegeven, nieuwe conceptversies van zaken met building blocks kunnen weer worden aangemaakt, procesinformatie wordt volledig getoond in definitieve versies, zoekresultaten houden correct rekening met toegangsrechten, procesnamen worden volledig weergegeven en wijzigingen aan form flows en building block-configuraties worden correct opgeslagen.

### GZAC Valtimo v13.43.0

26 augustus 2026 - een nieuwe minor release met nieuwe functionaliteiten en bugfixes:

* Processen kunnen nu compleet worden geëxporteerd, inclusief gekoppelde subprocessen, beslissingstabellen, formulieren en proceslinks. Hierdoor kunnen processen eenvoudiger naar een andere omgeving worden overgezet zonder onderdelen handmatig opnieuw te configureren.
* Het configureren van procesexpressies is eenvoudiger gemaakt. Gebruikers kunnen nu een service en bijbehorende actie selecteren en de benodigde gegevens invullen, zonder technische namen of methodes te hoeven kennen.
* De BPMN-modeler toont nu visuele markeringen waarmee direct zichtbaar is welke configuraties aan een procesonderdeel zijn gekoppeld. Ook automatisch ingevulde waarden worden duidelijk gemarkeerd, zodat deze eenvoudig gecontroleerd kunnen worden.
* De validatie van processen is verder verbeterd met slimmere controles en duidelijkere, consistente foutcodes. Daarnaast toont de zaakinspectie nu ook de sleutel en versie van de zaakdefinitie.
* Er zijn ook diverse problemen opgelost, waaronder: onzichtbare achtergebleven elementen worden bij het opslaan automatisch verwijderd, formulieren in widgets worden correct meegenomen in zaakexports, configuratiewaarschuwingen verdwijnen wanneer de oorzaak is verwijderd, lange teksten in widgets worden correct weergegeven en zaken met building blocks kunnen weer worden verwijderd. Daarnaast zijn verbeteringen doorgevoerd voor grafieken, formulieren, zoekvelden, taken, proceslinks, procesuploads en de Notificaties API.

### GZAC Valtimo v13.42.0

19 augustus 2026 - een nieuwe minor release met nieuwe functionaliteiten en bugfixes:

* Dashboardwidgets met aantallen tonen nu alleen zaken die de gebruiker daadwerkelijk mag bekijken. Hierdoor sluiten de cijfers op het dashboard beter aan op de zakenlijst.&#x20;
* De toegangscontrole voor objecten is verder aangescherpt, zodat rechten worden gecontroleerd voordat gegevens worden opgehaald.
* Daarnaast zijn diverse problemen opgelost. Pagina’s blijven nu correct werken wanneer een gekoppelde gebruiker is verwijderd, form flows kunnen als startformulier voor building blocks worden gebruikt en verwijderde processen worden correct opgeschoond. Ook zijn meerdere verbeteringen doorgevoerd voor form flows en taakformulieren, dashboardgrafieken en de navigatie rond beslissingstabellen.
* Tot slot zijn verschillende beveiligingsverbeteringen doorgevoerd en meerdere kwetsbaarheden in onderliggende softwarecomponenten opgelost.

### GZAC Valtimo v13.41.0

12 augustus 2026 - een nieuwe minor release met nieuwe functionaliteiten en bugfixes:

* Processen kunnen nu een bericht sturen naar een hele zaak: zowel de processen van de zaak zelf als al haar building blocks ontvangen dat bericht. Hierdoor kan een building block reageren op iets dat elders in de zaak gebeurt en kunnen building blocks elkaar onderling informeren. Ook een andere, bijvoorbeeld gerelateerde, zaak kan op deze manier een bericht ontvangen.
* Een building block kan voortaan ook worden gestart door een bericht naar de zaak te sturen, in plaats van alleen vanuit een call activity of het startmenu van de zaak.
* De keuzelijsten op de pagina _Procesmigratie_ en de proceskeuzelijst op het tabblad **Voortgang** van een zaak zijn nu doorzoekbaar. In omgevingen met veel procesdefinities is het juiste proces daardoor eenvoudiger te vinden.
* Er zijn ook diverse problemen opgelost, waaronder het starten van een building block vanuit de acties van een zaak, waarbij nu altijd de aan de zaak gekoppelde versie wordt gebruikt, het openen van startformulieren van building blocks in het zijpaneel, de weergave en het dupliceren van dividerwidgets zonder titel, en het exporteren van zaakdefinities waarvan een procesdefinitie ontbreekt.

### GZAC Valtimo v13.40.0

05 augustus 2026 - een nieuwe minor release met nieuwe functionaliteiten en bugfixes:

* Gebruikers kunnen een process timer nu direct overslaan vanuit het tabblad **Voortgang** van een zaak. Met de juiste rechten kan een proces hierdoor direct verdergaan, zonder te wachten tot de timer afloopt. Alle acties worden automatisch vastgelegd in de audittrail.
* Er is een nieuw **Tekst-widget** toegevoegd waarmee beheerders vaste toelichtingen, werkinstructies of andere informatieve content kunnen tonen op de zaakdetailpagina. De inhoud wordt centraal beheerd en kan eenvoudig worden opgemaakt met Markdown.
* Bij het koppelen van een zaaktype worden nu ook de begin- en einddatum van het zaaktype getoond, waardoor verschillende versies eenvoudiger van elkaar te onderscheiden zijn.
* Daarnaast is een nieuwe optie toegevoegd om Form.io-tokens alleen tijdens de sessie in het geheugen te bewaren.
* Er zijn ook diverse problemen opgelost, waaronder verbeteringen in versiebeheer van zaakdefinities, een stabielere navigatie en menuweergave, oplossingen voor vastlopende zaken- en takenlijsten in bepaalde browsers, een betere positionering van actiemenu's in lijsten en een oplossing voor problemen bij het importeren van zaakdefinities met building blocks.

### GZAC Valtimo v13.39.0

29 juli 2026 - een nieuwe minor release met nieuwe functionaliteiten en bugfixes:

* Exports van zaakdefinities en building blocks bevatten voortaan automatisch een manifestbestand met een overzicht van de inhoud, zoals de versie en de benodigde afhankelijkheden. Hierdoor is direct inzichtelijk wat een export bevat en wat nodig is voor een succesvolle import.
* De zaakdetailpagina wordt nu automatisch bijgewerkt wanneer de status of behandelaar verandert, zodat gebruikers altijd de meest actuele informatie zien zonder de pagina te vernieuwen.
* Daarnaast is de logging rondom Notificatie API-abonnementen uitgebreid, waardoor het eenvoudiger is om wijzigingen en eventuele problemen te volgen.
* Er zijn ook diverse problemen opgelost, waaronder verbeterde autorisatie bij exports, stabielere documentweergave wanneer gekoppelde documenten ontbreken, correct werkende sortering in zakenlijsten, consistente terminologie in de gebruikersinterface en diverse verbeteringen aan taken, meldingen, dialoogvensters en de synchronisatie van Notificatie API-abonnementen.
* Tot slot zijn meerdere beveiligingsverbeteringen doorgevoerd door kwetsbaarheden in onderliggende softwarecomponenten te verhelpen.

### GZAC Valtimo v13.38.0

22 juli 2026 - een nieuwe minor release met nieuwe functionaliteiten en bugfixes:

* Er is een nieuwe globale zoekfunctie toegevoegd waarmee gebruikers vanuit één zoekveld kunnen zoeken in alle zaken. Zo kunnen zaken eenvoudig worden gevonden op basis van tekst uit de zaakinhoud, zonder te weten in welk veld de informatie staat. Zoekresultaten worden automatisch gefilterd op basis van de toegangsrechten van de gebruiker.
* OpenSearch kan worden gebruikt als zoekmachine voor zaken en documenten. Dit zorgt voor snellere zoekresultaten en betere prestaties, vooral in omgevingen met grote hoeveelheden gegevens.
* Het startmenu op de zaakdetailpagina wordt nu automatisch bijgewerkt wanneer beschikbare ondersteunende processen veranderen, zodat gebruikers altijd de actuele opties zien zonder de pagina te hoeven vernieuwen.
* Er zijn ook diverse problemen opgelost, waaronder de weergave van tags in takenlijsten, het behouden van geüploade documenten in formulieren, verbeteringen aan building block-configuraties, een stabielere weergave van lijsten tijdens het laden en verschillende verbeteringen aan widgettabs, taakformulieren, versiebeheer en documentrechten.

### GZAC Valtimo v13.37.0

15 juli 2026 - een nieuwe mini-minor release met een paar nieuwe functionaliteiten en bugfixes:

* De Documenten API File Upload-component ondersteunt nu een maximaal aantal bestanden per upload, zodat beheerders meer controle hebben over het upload proces.
* Er zijn ook diverse problemen opgelost, waaronder een verbeterde weergave van brede lijsten, die nu horizontaal scrollen, en een oplossing waardoor complete objecten binnen building block-mappings weer eenvoudig in één keer kunnen worden geselecteerd en verschillende network dependencies.

### GZAC Valtimo v13.36.0

8 juli 2026 - nieuwe minor release met nieuwe functionaliteiten, verbeteringen en bugfixes:

* Er is een nieuwe visuele editor toegevoegd voor het beheren van toegangsrechten. Naast de bestaande JSON-editor kunnen beheerders rechten nu eenvoudig configureren via een overzichtelijke interface, inclusief een samenvatting van alle ingestelde permissies.
* De Catalogi API plugin bevat een nieuwe actie waarmee informatieobjecttypen van een zaaktype kunnen worden opgehaald en beschikbaar gemaakt binnen processen.
* Een nieuwe afbeeldingswidget maakt het mogelijk om afbeeldingen die aan een zaak zijn gekoppeld direct weer te geven op de zaakdetailpagina, zowel als galerij als in een carrouselweergave.
* Daarnaast is een nieuwe Form.io-component toegevoegd voor het selecteren van objecten uit Object Management, met ondersteuning voor zoeken, filteren, sorteren, paginering en meervoudige selectie.
* Object Management is verder uitgebreid met ondersteuning voor autorisaties op basis van rechten (PBAC) en sorteren van objectlijsten, waardoor beheerders meer controle hebben over toegang en presentatie van gegevens.
* Ook zijn diverse problemen opgelost, waaronder verbeterde mogelijkheden voor dashboardwidgets, correcte werking van gedeelde takenlijst-URL's, verbeteringen aan dropdowns en startformulieren, en verschillende oplossingen voor Object Management, zoals paginering, zichtbaarheid voor niet-beheerders en het beheren van lijstkolommen.

### GZAC Valtimo v13.35.0

1 juli 2026 - nieuwe minor release met nieuwe functionaliteiten, verbeteringen en bugfixes:

* DMN-beslissingstabellen kunnen nu volledig binnen GZAC worden aangemaakt en bewerkt. Via de knop _Create DMN table_ opent een venster waarin een naam en optioneel invoerkolommen kunnen worden opgegeven, waarna de tabel direct bruikbaar is en verder kan worden uitgewerkt in de editor. Bestaande tabellen kunnen worden hernoemd, aangepast of verwijderd. Dit werkt voor zaak-, building block- en losstaande beslissingstabellen. Het bewerken van beslissingstabellen is hiermee geen experimentele functie meer en is voortaan zonder feature toggle beschikbaar.
* Procesdefinities kunnen nu vóór het uitrollen worden gecontroleerd. Met de nieuwe knop _Validate_ in de modeler worden BPMN-modellen gecontroleerd op onder andere ontbrekende koppelingen, onjuiste expressies en onvolledige configuraties. Problematische onderdelen worden gemarkeerd en zijn met één klik te vinden. Fouten blokkeren het uitrollen, terwijl waarschuwingen dit toestaan na bevestiging. Daarnaast is een nieuwe _Draft_-schakelaar toegevoegd waarmee een procesdefinitie als concept kan worden gemarkeerd. Voor conceptdefinities wordt het grootste deel van de validatie overgeslagen, zodat werk in uitvoering eenvoudiger kan worden opgeslagen. Wel is bij conceptprocessen een extra bevestiging vereist voordat ze worden gestart.
* De Catalogi API plugin is uitgebreid met een nieuwe actie waarmee een informatieobjecttype dynamisch kan worden opgehaald en in een procesvariabele kan worden opgeslagen.
* Taakeigenschappen (zoals aanmaakdatum, naam, behandelaar, vervaldatum en het toegewezen team) kunnen nu overal worden gebruikt waar een waardepad kan worden ingesteld.
* De standaardstand van het zijpaneel (ingeklapt of uitgeklapt) kan nu applicatiebreed worden ingesteld via de instellingenpagina. Persoonlijke voorkeuren van gebruikers gaan hier vervolgens boven.
* De actie _download document_ in de Documenten API plugin werkt nu ook wanneer alleen het document-ID beschikbaar is. Bestaande processen waarin de document-URL wordt gebruikt, blijven ongewijzigd werken.
* Het padveld bij het configureren van kolommen in de takenlijst is nu een doorzoekbare keuzelijst in plaats van een vrij tekstveld.
* Daarnaast zijn diverse problemen opgelost. In de kolomconfiguratie van zaken- en takenlijsten worden de sorteeropties nu verborgen wanneer het gekozen pad geen sortering ondersteunt. Ook toont het overzicht van losstaande beslissingstabellen voortaan alleen nog echte losstaande tabellen, en niet langer tabellen die bij een zaakdefinitie of building block horen.

### GZAC Valtimo v13.34.0

24 juni 2026 - nieuwe minor release met nieuwe verbeteringen en bugfixes:

* De Documenten API plugin biedt nu meer flexibiliteit bij het opslaan van documenten. Eigenschappen zoals vertrouwelijkheidsniveau, taal en status kunnen nu dynamisch worden gevuld op basis van gegevens uit het proces of document, wat het hergebruik binnen building blocks vereenvoudigt.
* Ondersteunende processen kunnen nu direct worden gestart vanuit het zijpaneel van de zaakdetailpagina. Beheerders kunnen per proces bepalen of een startformulier wordt geopend in een modaalvenster of in het zijpaneel, waardoor gebruikers processen kunnen starten zonder de context van de zaakdetailpagina te verlaten. Wanneer een zijpaneel niet beschikbaar is, blijft het formulier automatisch in een modaalvenster openen.
*   Daarnaast zijn diverse problemen opgelost. Zaakdefinities met gekoppelde form flows kunnen nu in één keer worden verwijderd, zonder eerst de form flow te hoeven verwijderen. Ook zijn form flows binnen conceptversies van zaakdefinities weer volledig bewerkbaar.

    Verder is een probleem verholpen waarbij het uploaden van documenten vanuit een building block in sommige situaties het gekoppelde uploadproces niet correct startte.

### GZAC Valtimo v13.33.0

17 juni 2026 - nieuwe minor release met nieuwe verbeteringen en bugfixes:

* Form flows kunnen nu automatisch gegevens ophalen van een bestaande zaak, zodat deze informatie direct beschikbaar is tijdens het invullen van een formulier.
* Bij het starten van een zaak kan de grootte van het formulier-venster voortaan worden ingesteld, waardoor formulieren beter aansluiten op de hoeveelheid informatie die getoond moet worden.
* De Besluiten API plugin biedt meer flexibiliteit bij het invullen van datumvelden en building blocks kunnen nu eenvoudiger gegevens uit complexe document-structuren verwerken.
* Daarnaast is meer controle toegevoegd over de weergave van widgets. Beheerders kunnen kiezen uit verschillende indelingen om informatie overzichtelijker en compacter te presenteren.
* Er zijn ook diverse problemen opgelost, waaronder onjuiste weergave van instellingen bij building blocks, compatibiliteitsproblemen met nieuwere Keycloak-versies en onduidelijke foutmeldingen tijdens configuratie en beveiligingsupdates zijn doorgevoerd door onderliggende softwarecomponenten bij te werken naar een veiligere versie.

### GZAC Valtimo v13.32.0

10 juni 2026 - nieuwe minor release met nieuwe verbeteringen en bugfixes:

* De `FormCustomComponent`-interface is uitgebreid met een `documentId`, waardoor maatwerkcomponenten binnen process links direct weten op welk document zij opereren en processen of taken aan de juiste zaak kunnen koppelen.
* Er is een nieuw overzichtstabblad toegevoegd voor toegangsbeheer, waarin rechten op een leesbare en overzichtelijke manier worden weergegeven.
* De backend is verder aangescherpt met extra server-side validatie van invoer op REST-endpoints.
* De metroline widget nu ook worden gebruikt binnen IKO-widgettabbladen en
* De volledige zaaknaam is nu getoond in het Zaken-menu als tooltip.
* Er zijn diverse problemen opgelost rondom process links in user tasks en startmodals. Form View Model- en UI-componenten functioneren nu correct binnen user tasks en verouderde inhoud in startmodals wordt niet langer getoond bij het wisselen tussen verschillende proceslinktypen.
* Tot slot is de Keycloak-documentatie uitgebreid met aanbevolen instellingen voor sessiebeheer en het ongeldig maken van refresh tokens bij uitloggen.

### GZAC Valtimo v13.31.0

3 juni 2026 - nieuwe minor release met nieuwe verbeteringen en bugfixes:

* De editors voor form flows en toegangsbeheer zijn uitgebreid met autocomplete-suggesties en inline documentatie, waardoor configuraties sneller en eenvoudiger kunnen worden opgesteld.
* Daarnaast zijn foutmeldingen verbeterd bij problemen met plugins en building blocks. In plaats van technische placeholderteksten worden nu duidelijke en leesbare meldingen getoond, zodat sneller inzichtelijk is wat er misgaat.

### GZAC Valtimo v13.30.0

27 mei 2026 - nieuwe minor release met nieuwe functionaliteiten en bugfixes:

* Er is een nieuwe `timerService` process bean toegevoegd waarmee actieve BPMN-timerjobs opnieuw ingepland kunnen worden op basis van een business key. Hierbij kunnen optioneel specifieke activity ID’s worden meegegeven en verlopen timerjobs worden automatisch overgeslagen.
* De plugin-acties “create-zaak” en “patch-zaak” ondersteunen nu alle schrijfbare eigenschappen uit de Zaken API-specificatie, waaronder identificatie, vertrouwelijkheid, archivering, verlenging, opschorting, gerelateerde zaken en producten/diensten. De configuratie-interface is uitgebreid met een dynamische add/remove-structuur voor alle beschikbare velden.
* Daarnaast zijn diverse problemen opgelost, waaronder een issue waarbij plugins in building block-subprocessen niet correct werden gevonden en een probleem waarbij output mappings van building blocks gestart als zaakactie niet werden teruggeschreven naar het zaakdocument.

### GZAC Valtimo v13.29.0

20 mei 2026 - mini release met een nieuwe functionaliteit en een verbetering:

* Quick search-items zijn toegevoegd aan de takenlijst. Gebruikers kunnen ingevulde zoekfilters nu opslaan als quick search en met één klik opnieuw uitvoeren.
* Daarnaast zijn diverse afhankelijkheden bijgewerkt om meerdere beveiligingsproblemen (CVE’s) op te lossen.

### GZAC Valtimo v13.28.1

18 mei 2026 - nieuwe minor release met de nieuwe functionaliteiten, verbeteringen en bugfixes:

* De mapwidget ondersteunt nu Nederlandse adressen als kaartlaag. Adresgegevens worden automatisch gegeocodeerd via de PDOK Locatieserver en weergegeven als punt op de kaart.
* Per zaakdefinitie kan nu zaak-synchronisatie worden ingesteld via een nieuw beheerpaneel. Hiermee kunnen wijzigingen in Valtimo automatisch worden doorgezet naar de gekoppelde zaak in de Zaken API, waaronder synchronisatie van behandelaars en zaaknotities.
* Er is een nieuwe beheerpagina toegevoegd voor applicatie-instellingen, waarmee beheerders logo’s, accentkleuren en frontend feature flags centraal kunnen beheren. Wijzigingen worden direct toegepast en kunnen automatisch worden gedeployed via het importer framework.
* Paginagroottes voor taken- en zakenlijsten worden nu per zaakdefinitie onthouden, zodat gebruikers bij een volgend bezoek automatisch dezelfde instellingen terugzien.
* Er zijn meerdere nieuwe widgettypes toegevoegd aan de zaakdetailpagina, waaronder een _**person-card widget**_ voor persoonsgegevens, een _**metroline widget**_ voor statusverloop en een _**highlight widget**_ voor het uitlichten van kerninformatie of aantallen.
* Daarnaast is een generieke zakenlijst toegevoegd waarmee zaken van alle zaakdefinities in één overzicht kunnen worden weergegeven, vergelijkbaar met de takenlijst.
* De beveiliging van actuator-endpoints en health checks is aangescherpt. Niet-geauthenticeerde gebruikers zien alleen nog de algemene status, terwijl detailinformatie beperkt blijft tot gebruikers met de juiste rechten.
* De voortgangstab op de zaakdetailpagina laadt nu aanzienlijk sneller, vooral bij zaken met veel gekoppelde processen. Ook ondersteunen widgetlinks voortaan het openen van pagina’s in een nieuw browsertabblad.
* Verder zijn diverse verbeteringen en problemen opgelost, waaronder compatibiliteit met nieuwere SmartDocuments-versies, issues rond header widgets en permissies op taakgegevens, een niet-bewerkbare enumeratiekolomconfiguratie, afgekapt zoektooltips en vastlopende migratielocks na onderbroken deployments.

### GZAC Valtimo v13.27.0

06 mei 2026 - nieuwe minor release met de nieuwe functionaliteiten, verbeteringen en bugfixes:

* Bij het importeren van een zaakdefinitie toont Valtimo nu automatisch welke pluginconfiguraties nodig zijn en kunnen beheerders deze koppelen aan bestaande configuraties in de doelomgeving. Dit voorkomt kapotte proceskoppelingen na import en vermindert handmatig configuratiewerk. Hiervoor is een export vereist uit GZAC Valtimo 13.25.0 of nieuwer.
* Daarnaast zijn diverse afhankelijkheden bijgewerkt, waaronder Spring Boot, om meerdere HIGH-severity CVE’s op te lossen.
* Hibernate, de MySQL-driver en Groovy zijn afgestemd op de Spring Boot 3.5.14 BOM.
* Taaklijsten ondersteunen nu ook tags als kolomtype voor een verbeterde weergave van informatie.
* Verder zijn meerdere problemen opgelost, waaronder niet-werkende pan- en zoomfunctionaliteit in BPMN-diagrammen, onjuiste sortering op datum-, tijd- en numerieke documentvelden en inconsistente widgetkleuren. Ook wordt nu een foutmelding getoond wanneer een bestaande process definition key opnieuw wordt aangemaakt binnen dezelfde context.

### GZAC Valtimo v13.26.0

29 april 2026 - nieuwe minor release met de nieuwe functionaliteiten en verbeteringen:

* De documenten-api-preview plugin ondersteunt nu configuratie van PDF-archiveringsmethoden. PDF-archivering staat standaard uit, maar kan door beheerders worden ingeschakeld via de pluginconfiguratie.
* Bij het genereren van documentpreviews wordt nu een toelichtende laadmelding getoond boven de spinner, zodat gebruikers beter begrijpen wat er gebeurt tijdens het laden.
* Er is een nieuwe FormIO-component toegevoegd waarmee zaakbehandelaars direct binnen een user task formulier IKO-resultaten kunnen zoeken en selecteren. Geselecteerde gegevens worden als één object opgeslagen in het zaakdocument en kunnen hergebruikt worden in vervolgstappen of widgets, zonder extra IKO API-calls.
* De logging van REST-clientfouten is veiliger gemaakt: gevoelige gegevens zoals headers en body’s worden niet langer opgenomen in foutmeldingen. Gedetailleerde informatie is alleen nog beschikbaar op DEBUG-niveau, terwijl uitzonderingen beperkt blijven tot statuscode en -tekst.

### GZAC Valtimo v13.25.0

22 april 2026 - nieuwe minor release met de nieuwe functionaliteiten en bugfixes:

* Building blocks ondersteunen nu DMN-beslissingstabellen, die beheerd kunnen worden via het tabblad _Decision tables_. Ze zijn inzetbaar in business rule tasks, worden meegenomen bij import/export en kunnen automatisch worden gedeployed via de juiste mapstructuur.
* De Notificaties API plugin is uitgebreid met de acties “Publiceer een notificatie” en “Ontvang een notificatie”, waarmee BPMN-processen notificaties kunnen verzenden en ontvangen.
* De Documenten API plugin bevat een experimentele versie met ondersteuning voor het _objectinformatieobjecten_-endpoint. Nieuwe acties maken het mogelijk documenten te koppelen aan ZGW-objecten en koppelingen weer te verwijderen, inclusief bijbehorende procesvariabelen.
* Autorisatie op ZGW-documenten is verfijnd met rechten op basis van documenteigenschappen zoals vertrouwelijkheid, status en type. Actieknoppen passen zich hier automatisch op aan.
* Daarnaast is een nieuwe actie “Get audit trail” toegevoegd aan de Documenten API plugin, waarmee documenthistorie als JSON beschikbaar wordt in processen.
* Diverse problemen zijn ook opgelost in deze versie, waaronder een niet-werkende documentpreview voor niet-beheerders en dubbele documentdefinities die fouten veroorzaakten.

### GZAC Valtimo v13.24.0

15 april 2026 - nieuwe minor release met de nieuwe functionaliteiten, verbeteringen en bugfixes:

* Na afronding van een form flow wordt de gebruiker automatisch doorgestuurd naar de detailpagina van de nieuw aangemaakte zaak, in plaats van terug naar het zakenoverzicht zonder context.
* De plugin-actie “Publiceer een notificatie” is toegevoegd aan de Notificaties API, waarmee notificaties vanuit een BPMN-proces kunnen worden verstuurd (bijv. via een '_send task of intermediate throw event'_).
* Taken met een candidate group die overeenkomt met de team-sleutel van de zaak krijgen nu automatisch het juiste team toegewezen (mits '_canHaveAssignee'_ en '_autoAssignTasks'_ zijn ingeschakeld).
* Zaakdefinities hebben nu een tabblad _Acties_ in de configuratie, waar beheerders bepalen wat via de _Start_-knop op de zaakdetailpagina gestart kan worden. Het tabblad toont zowel gekoppelde processen als ad-hoc bouwblokken en biedt één centrale plek om zichtbaarheid en volgorde te beheren.
* Daarnaast is de automatische (her)toewijzing van gebruikers en teams verfijnd: synchronisatie gebeurt alleen als de huidige taaktoewijzing nog overeenkomt met de vorige zaaktoewijzing. Handmatig of extern aangepaste taken blijven ongewijzigd.
* Alle frontend-afhankelijkheden zijn vastgezet op specifieke versies om consistentie en veiligheid te waarborgen.
* Er zijn ook diverse problemen opgelost, waaronder: formulieren en form flows worden nu correct meegenomen bij nieuwe versies van building blocks en een 403-fout in de Operaton Cockpit.

### GZAC Valtimo v13.23.0

07 april 2026 - nieuwe minor release met de nieuwe functionaliteiten, verbeteringen en bugfixes:

* Building blocks ondersteunen nu form flow-definities. Deze kunnen worden aangemaakt, bewerkt en verwijderd via het tabblad _Form flows_ binnen building block management. Ze worden ook automatisch meegenomen bij import en export.
* Met de nieuwe plugin _Documenten API Preview_ kunnen gebruikers documenten bekijken die via de Documenten API zijn opgeslagen.
* Nieuwe methoden `sendGlobalCatchEventMessage` en `sendGlobalCatchEventMessageToAll` op de correlationService maken het mogelijk om berichten te koppelen aan procesinstanties over alle zaken heen, zonder dat een business key nodig is.
* Het concept _Team_ is geïntroduceerd binnen de applicatie. Hiermee kunnen gebruikers worden georganiseerd en toegangsrechten tot resources worden beheerd. Elk team heeft een unieke sleutel, een titel en een lijst met leden.
* Wanneer de _case handler_-optie is ingeschakeld, is er een nieuw tabblad _Teamzaken_ beschikbaar. Dit toont alle zaken die zijn toegewezen aan teams waar de gebruiker deel van uitmaakt.\
  Dit tabblad wordt standaard toegevoegd naast _Alle zaken_, _Mijn zaken_ en _Niet-toegewezen zaken_.
* Er zijn ook een aantal problemen opgelost, waaronder: de outbox circuit breaker die niet herstelde uit de OPEN-status, De case task list die aanzienlijk trager laadde bij gebruik van building blocks en andere

### GZAC Valtimo v13.22.0

01 april 2026 - nieuwe minor release met de nieuwe functionaliteiten, verbeteringen en bugfixes:

* Er zijn enkele verbeteringen en uitbreidingen doorgevoerd in de outbox-functionaliteit:
  * Een circuit breaker is toegevoegd die automatisch stopt met pollen wanneer de message broker niet beschikbaar is en dit hervat zodra de verbinding is hersteld.
  * Berichten in de outbox worden nu in configureerbare batches opgehaald en gepubliceerd, wat zorgt voor een betere doorvoer.
  * De status van de outbox publisher is inzichtelijk gemaakt via `/actuator/health`.
  * Voor objectmanagementconfiguraties kan nu de `suppressOutbox`-eigenschap worden ingesteld om outbox-schrijfacties over te slaan bij integraties die vooral lezen.
* De RabbitMQ publisher verstuurt bevestigingen voortaan parallel in plaats van één voor één, wat de prestaties verbetert.
* Ook kunnen toegangsrechten nu gebruikmaken van `CaseDefinition` als containerconditie.
* Wat is opgelost: Gevoelige gegevens worden niet langer onbedoeld gelogd in inbox-berichten en null-safety problemen in SSE event mappers zijn verholpen. Daarnaast is een probleem opgelost waarbij MySQL outbox-queries geen sortering bevatten, en is de null-safety verbeterd in de RabbitMQ outbox publisher bij het verwerken van bevestigingsresultaten.

### GZAC Valtimo v13.21.0

25 maart 2026 - nieuwe minor release met de nieuwe bugfixes:

* Wat is opgelost:
  * Het building block verwijst nu correct naar de zaakdefinitie van de bovenliggende zaak
  * Na het opnieuw opslaan van je procesdefinitie worden Camunda-versietags nu zichtbaar.
  * Automatische deployment van globale formulieren en objectmanagementconfiguraties is hersteld. Globale formulieren kunnen nu worden geplaatst in `config/global/form/*.form.json` en objectmanagementconfiguraties in `config/global/object-management/*.object-management.json`, zodat ze automatisch worden opgepakt bij het opstarten.
  * Fout in het migratiescript bij het upgraden vanaf Valtimo 12 is opgelost.
  * En, _the last but not least_ - fout in formulieren opgelost waarbij voorwaarden op velden binnen een Data Grid-veldtype niet correct werkten.

### GZAC Valtimo v13.20.0

18 maart 2026 - nieuwe minor release met de nieuwe functionaliteiten, verbeteringen en bugfixes:

* Wanneer een casedefinitie wordt geïmporteerd in een nieuwe omgeving, kan deze verwijzen naar configuraties — zoals een Zaken API-plugin of Objecten API-sync — die nog niet bestaan in die omgeving. De ontbrekende referenties worden nu gedetecteerd tijdens het importeren en waarschuwingen aan beheerder worden getoond om te helpen deze op te lossen.
*   Er is een nieuw type toegangscontrole-resource toegevoegd: "_User"._ Dit resource type maakt het mogelijk om de toegang tot gebruikersgegevens via de _/api/v1/users/_-API te beheren.

    De ondersteunde acties zijn: "_view" -_ om de details van een enkele gebruiker te bekijken en _"view\_list"_ - om een lijst van gebruikers te bekijken of naar gebruikers te zoeken.
* Wat is opgelost: Keycloak-rolopvragingen zijn nu beperkt tot de huidige client-ID, zodat rollen van andere clients binnen dezelfde realm niet langer worden meegenomen bij het bepalen van gebruikersidentiteit en menuweergave; een fout met betrekking tot _email\_notification\_settings\_days_ die eenmaal per dag optrad en andere

### GZAC Valtimo v13.19.0

11 maart 2026 - nieuwe minor release met onder andere nieuwe functionaliteiten, verbeteringen en bugfixes:

* Taken die nog niet zijn geopend, worden nu gemarkeerd met een stip naast de titel. Hierdoor kunnen behandelaars die met meerdere zaken werken sneller zien welke taken nieuw zijn of nog bekeken moeten worden

<figure><img src="../.gitbook/assets/Screenshot 2026-03-11 at 13.08.41.png" alt=""><figcaption></figcaption></figure>

* Er zijn nieuwe instellingen toegevoegd waarmee documenten die bij een zaak horen gefilterd kunnen worden op basis van rollen en het type zaak. Hierdoor kan beter worden bepaald wie toegang heeft tot welke documenten.
* Het toewijzen van een taak is vernieuwd en duidelijker gemaakt: Als een taak nog niet is toegewezen, kun je nu kiezen om de taak direct aan jezelf toe te wijzen of aan een andere gebruiker; Bij het kiezen van een andere gebruiker kun je zoeken in de gebruikerslijst; De huidige gebruiker wordt bovenaan de lijst geplaatst voor snelle selectie; Als een taak al is toegewezen, kun je via een bewerkoptie de toewijzing aanpassen of verwijderen. Deze verbeteringen gelden zowel in de takenlijst binnen een zaak als op de algemene takenpagina.
* Het aanpassen van een vervaldatum werkt nu op dezelfde manier als het aanpassen van de taaktoewijzing. Wanneer een taak al een vervaldatum heeft, kun je deze eenvoudig bewerken of verwijderen via een bewerkoptie.
* Er zijn een aantal problemen opgelost, waaronder: geselecteerde filters voor status of tags die soms per ongeluk werden verwijderd; taakzoekvelden die bij het exporteren van een zaak verkeerd werden opgeslagen, waardoor importeren niet mogelijk was; een proceslink bij een gebruikerstaak die soms niet werd uitgevoerd; een documentveld dat soms niet geselecteerd kon worden bij het configureren van een kolom in een zaakoverzicht; problemen bij het in bulk toewijzen van zaken waarbij rechtencontroles niet altijd correct werden toegepast; en een fout waarbij het twee keer selecteren van hetzelfde item in een keuzelijst in de takenlijst ervoor kon zorgen dat de lijst niet meer goed werkte en andere bugs.

### GZAC Valtimo v13.18.0

04 maart 2026 - nieuwe minor release met verbeteringen en bugfixes:

* Het toewijzen van een gebruiker aan een zaak is nu duidelijker en consistenter. Je kunt een gebruiker zoeken en de toewijzing bevestigen met een knop, vergelijkbaar met hoe taken worden toegewezen.
* Enkele maatwerkinterface-onderdelen zijn vervangen door standaardcomponenten. Dit zorgt voor een meer consistente gebruikerservaring binnen de applicatie.
* Sommige elementen in pop-ups passen zich nu beter aan aan lichte en donkere thema’s, waardoor de leesbaarheid verbetert.
* Het systeem kan nu meer gebruikers laden bij het selecteren van iemand om een zaak aan toe te wijzen. Dit is vooral handig voor organisaties met grote gebruikersdirectories.
* Bug-fixes: bepaalde technische velden uit authenticatietokens worden niet langer automatisch geïnterpreteerd als gebruikersrollen; de toegewezen gebruiker en de vervaldatum worden nu consistent getoond in het taakdetailvenster; wanneer taken in real time worden bijgewerkt, blijft informatie zoals de toegewezen gebruiker en referentiesleutel behouden; als de vervaldatum van een taak is wijzigt, wordt de takenlijst nu automatisch vernieuwd; wanneer een vervaldatum wordt ingesteld of verwijderd, verschijnt er nu een melding; oude taakinformatie blijft niet langer zichtbaar nadat het taakdetailvenster is gesloten.

### GZAC Valtimo v13.17.0

25 februari 2026 - nieuwe minor release met een nieuwe functionaliteit en bugfixes:

* Er is een nieuwe feature uitgerold: Slimmere zoekfilters in tabellen. Filters passen zich automatisch aan het type gegevens in een kolom aan (bijvoorbeeld tekst of datum). Hierdoor kunnen waarden in het juiste formaat worden ingevoerd en kunnen resultaten sneller en intuïtiever worden verfijnd.
* Bij het aanmaken of bekijken van een process-link wordt nu de naam van de geselecteerde pluginconfiguratie getoond. Zo is direct duidelijk welke configuratie wordt gebruikt.
* Deze release bevat ook enkele bugfixes: er is een probleem opgelost waarbij de datumkiezer van de vervaldatum in een taak niet meeveranderde wanneer de applicatietaal werd aangepast; de lijst met beschikbare processen wordt nu altijd geladen ook als er een proces zonder naam bestond; verschillende verbeteringen in formulieren en bestandsuploads en andere.

### GZAC Valtimo v13.16.0

18 februari 2026 - nieuwe minor release met onder andere nieuwe functionaliteiten, verbeteringen en bugfixes:

* Het is nu mogelijk om de oude resultaten van een zaak eenvoudig te verwijderen na heropening van een zaak
* Het is nu ook mogelijk een bewaartermijn te instellen op basis van de zaakstatus. Wanneer deze termijn verloopt wordt de zaak automatisch verwijderd, worden bijbehorende processen en historie opgeschoond en wordt de zaak (indien van toepassing) ook verwijderd uit gekoppelde systemen.
* Bouwblokken hebben nu hun eigen formulieren. Deze kunnen direct binnen het bouwblok worden aangemaakt, aangepast, geüpload en verwijderd. Bij export of import worden deze formulieren automatisch meegenomen.
* Taken vanuit bouwblokken verschijnen nu automatisch in de takenlijst van een zaak.\
  Daarnaast is automatische toewijzing mogelijk wanneer een behandelaar is ingesteld.
* Wat is opgelost: Bij het inrichten van formulieren zijn nu altijd de juiste gegevensbronnen beschikbaar, afhankelijk van het type proces; een probleem opgelost waarbij meldingsabonnementen niet opnieuw werden geactiveerd na wijzigingen; een fout verholpen waarbij de JSON-editor soms niet werd weergegeven bij het bewerken van formulieren of documenten en andere

### GZAC Valtimo v13.15.0

11 februari 2026 - nieuwe minor release met verbeteringen en verdere uitbrijdingen van widgets verbeteringen:

* De widgets _Velden_, _Collectie_ en _Tabel_ ondersteunen nu kleuraanpassing. Tijdens het aanmaken van de widget kan een kleur worden geselecteerd:

<figure><img src="../.gitbook/assets/image (6).png" alt="" width="375"><figcaption></figcaption></figure>

* Wat is opgelost in deze release:
  * JSON-editor wordt nu altijd weergegeven bij het werken met de JSON-editor voor document- of formulierdefinities,
  * er is een probleem opgelost waarbij aangepaste widgets onterecht gegevensophaalacties startten.
  * versietags van DMN-beslissingstabellen zijn nu correct bijgewerkt bij het koppelen van een proces aan een casusdefinitie en andere bug-fixes

### GZAC Valtimo v13.14.0

4 februari 2026 - nieuwe minor release met onder andere nieuwe functionaliteiten, verbeteringen en bug-fixes:

* De plugin “Link document to zaak” ondersteunt nu twee nieuwe properties: ‘vernietigingsdatum’ en ‘status’. Deze worden toegevoegd aan het zaakinformatieobject tijdens het koppelen van een document aan een zaak.
* Bij het verwijderen van een zaak worden gekoppelde documenten nu alleen verwijderd uit de Documenten API als ze niet aan andere zaken zijn gekoppeld. Documenten die aan meerdere zaken zijn gekoppeld blijven beschikbaar; alleen de relatie tussen de zaak en het document wordt verwijderd.
* Bouwblokken kunnen nu worden aangeroepen vanuit onafhankelijke processen die niet aan een zaak zijn gekoppeld.
* Wat is opgelost in deze release: een nieuw aangemaakte zaak binnen de Zaken API plugin is nu correct aangekoppeld aan de case wanneer deze wordt gebruikt in een bouwblok, het contextmenu in het case-detail toont de actie 'Ontkoppelen' nu alleen wanneer de gebruiker beschikt over de juiste toewijzingsrechten, de uploadmodals voor casedefinities en bouwblokken zijn consistenter vormgegeven en andere kleinere fixes

### GZAC Valtimo v13.13.0

28 januari 2026 - minor release met super belangrijke functionaliteiten waaronder:

* Bouwblokken - Met Bouwblokken kunnen veelgebruikte processtappen eenvoudig opnieuw ingezet worden in meerdere zaken. Dit zorgt ervoor dat gedeelde onderdelen van processen overal hetzelfde blijven en makkelijker te beheren zijn. Bouwblokken kunnen ook eenvoudig worden meegenomen naar andere omgevingen.
* Integratie met IKO-server - de GZAC-gebruikers kunnen nu een actueel en compleet overzicht krijgen van klant- en objectinformatie. Hierdoor kunnen burgers, bedrijven en instellingen sneller en duidelijker worden geholpen.
* Widget-configuratie is nu beschikbaar gemaakt voor custom components
* Verplichte velden zijn aangepast voor "_Employee_", "_Organisational unit_" en "_Branch_" in Zaken API
* Het is nu mogelijk om te wisselen tussen de stappen van de configuratie binnen de proceslink-modal.
* Een paar bugfixes, o.a. taken worden niet langer automatisch afgesloten wanneer een andere gebruiker de taaktoewijzing wijzigt, de LockProvider-configuratie ondersteunt nu het instellen van de tijdzone via configuratie-eigenschappen en gebruikt standaard UTC als er niets is opgegeven.

### GZAC Valtimo v13.12.0

21 januari 2026 - deze release bevat:

* Duidelijkere versieregels voor casedefinities: bij het aanmaken van een casedefinitie wordt nu duidelijk aangegeven dat het versienummer een standaard formaat moet volgen (bijvoorbeeld: 1.0.0).
* Betere zichtbaarheid wanneer een proces een probleem ondervindt - het is nu mogelijk om automatisch een foutmelding vast te leggen wanneer een Operaton-proces in een incidentstatus terechtkomt. Dit helpt teams om problemen sneller te signaleren en indien nodig meldingen (alerts) in te stellen. Meer informatie hierover vind je in de documentatie over incident error logging.
* Wat is opgelost in deze release: We hebben een probleem opgelost waarbij de applicatie `logging_event`-fouten kon tonen bij het opstarten met een lege database

###

### GZAC Valtimo v13.11.0

14 januari 2026 - nieuwe minor release met onder andere nieuwe functionaliteiten, verbeteringen en bug-fixes:

* Er is een nieuwe functionaliteit toegevoegd aan de Documenten API: het is nu mogelijk om bestandstypen te beperken in de uploader FormIO-component. De bestandsextensie van het geüploade bestand weerspiegelt nu altijd het daadwerkelijke bestandstype, ook wanneer we de bestandsnaam programmatisch instellen vanuit de Documenten API-uploadercomponent.
* Om de gebruikerservaring te verbeteren en de systeemprestaties te verhogen, hebben we lazy loading geïntroduceerd voor de case widgets.
* Wat is opgelost in deze release: paginering op de keuzeveld-pagina, een fout bij het ophalen van gebruikers uit Keycloak (versie 26.3.0 of nieuwer), de documenttype-dropdown van de Documenten API.

### GZAC Valtimo v13.10.0

7 januari 2026 – De eerste release van 2026 bevat een aantal kleine verbeteringen:

* De lijst met zaakdefinities in het menu is nu alfabetisch gesorteerd.
* Er is een nieuwe actie toegevoegd aan de Zaken API-plugin voor het bijwerken van de startdatum van een zaak.
* Diverse kleine maar belangrijke bugfixes, waaronder: de lijst met dossiers is weer zichtbaar op het JsonSchemaDocument, een migratieprobleem bij een groot aantal zaken is opgelost en everige kleine fixes

### GZAC Valtimo v13.9.0 / 13.9.1

24 december 2025 - een klein release met een belangrijke feature en bug-fix:

* Er is nieuwe functionaliteit toegevoegd: wanneer dit is ingeschakeld, worden bestanden die zijn geüpload naar de Documenten API of die zijn opgeslagen in tijdelijke bestandsopslag gescand op virussen.
* Opgelost: bij het uploaden van een ZIP-bestand worden de bestaande gegevens niet langer overschreven.

### GZAC Valtimo v13.8.0

17 december 2025 – nieuwe minor release met onder andere nieuwe functionaliteiten, verbeteringen en bug-fixes:

* De case properties kunnen nu direct vanuit Form.io worden aangepast. Ondersteunde TargetKeys-waarden:
  * `case:assigneeId` — past de case-verantwoordelijke aan
  * `case:internalStatus` — past de interne status van de case aan
  * `case:caseTags` — voegt een tag toe aan de case
* Key en value kunnen nu worden geconfigureerd in de custom component widgets.
* Documenttypes in de Documenten API zijn alfabetisch geordend en doorzoekbaar.
* De Zaken API-plugin is uitgebreid met een nieuwe actie om een zaaknotitie te creëren en aan de zaak te koppelen.
* Deze release bevat ook enkele bug-fixes, waaronder process-links zijn nu gefixt met de juiste versie; vertalingen in de Catalogi API zijn gecorrigeerd.

### GZAC Valtimo v13.7.0

10 december 2025 - een klein release met paar nieuwe features en bug-fixes:

* Er zijn drie nieuwe _retry cycle_-opties beschikbaar voor Tasks, Call Activities, Subprocesses en Events: **DEFAULT**, **QUICK** en **CRITICAL**, die aangepast en gedefinieerd kunnen worden.
* Alle widgets hebben nu ook een compacte modus. Dit kan worden ingesteld tijdens de widgetconfiguratie

<figure><img src="../.gitbook/assets/Screenshot 2025-12-10 at 15.54.29.png" alt=""><figcaption></figcaption></figure>

* Kleine bugfixes zijn ook doorgevoerd, waaronder verbeteringen aan plugin, en gedraag van Auto Key input component.

### GZAC Valtimo v13.6.0

27 november 2025 - nieuwe minor release met o.a nieuwe functionaliteiten en diverse bug-fixes:

* Zaken API-plugin heeft enkele veranderingen: een datum voor een zaakstatus kan nu worden ingesteld en zaakbesluiten kunnen nu worden opgehaald
* De Besluiten API plugin is uitgebreid met een plugin action waarmee de vervaldatum en vervalreden op een eerder vastgelegd besluit aangepast kan worden
* Een nieuwe widget — de kaart-widget — is toegevoegd
* Een actieknop kan nu bij bijna alle widgets worden toegevoegd tijdens de configuratie. Deze knop kan worden gebruikt om een zaak te starten of de gebruiker naar een externe link te brengen
* Er zijn meerdere bugfixes en UI-verbeteringen doorgevoerd. Zo worden radioknoppen nu naast elkaar getoond, gaat de applicatie beter om met tijdzone-informatie, is de verwerking bij het ophalen van gebruikers sneller, kunnen icoontjes nu worden toegevoegd tijdens de widget-configuratie en meer.

### GZAC Valtimo v13.5.0

05 november 2025 - nieuwe minor release met o.a nieuwe functionaliteiten, verbeteringen en bug-fixes:

* OpenZaak-plugin is bijgewerkt met een nieuwe actie waarmee een Zaak-rolen kunnen worden verwijderd zodra deze niet langer beschikbaar zijn.
* Meerdere beveiligingsverbeteringen aan de applicatie zijn doorgevoerd.
* Prestatieverbeteringen bij het ophalen van taken en zaken zijn nu uitgerold.
* Meerdere bug-fixes, onder anderen koppelingen tussen processen en formulieren worden nu altijd correct meegenomen, zaaktags en header-widgets worden nu goed overgenomen in nieuwe conceptversies, bij het uploaden van een document wordt het veld met document typen automatisch ingevuld (indien beschikbaar), bij het aanmaken van een nieuwe zaak-widget worden voorwaarden van eerder geopende widgets niet langer vooraf ingevuld, de titels van FormIO- en aangepaste widgets worden nu correct weergegeven, widgets UI correcties en meer.

### GZAC Valtimo v13.4.0

21 oktober 2025 – Deze release bevat:

* Snelle zoekfunctie toegevoegd aan de case lijst
* Kolommen in de case lijst kunnen nu worden verborgen of weergegeven, zodat relevante informatie gemakkelijker te zien is
* Widgets kunnen nu worden gegroepeerd
* En last but not least in dit pakket: de Case Header Widget, waarmee belangrijke case-informatie duidelijk bovenaan de detailpagina wordt weergegeven.
* Kleine bugfixes zijn ook doorgevoerd, waaronder verbeteringen aan vertalingen, de knop-UI, plugin configuraties en meer.

### GZAC Valtimo v13.3.0

8 oktober 2025: nieuwe minor release met o.a nieuwe functionaliteiten:

* Gebruikers kunnen nu case-objecten toevoegen aan een case
* Bij het aanmaken van een nieuwe case in Open Zaak is het nu mogelijk om meer case-details toe te voegen
* Condities kunnen nu worden gedefinieerd en ingesteld voor de weergave van case-widgets
* Diverse bugfixes, zoals verbeterde prestaties van widget pagina’s, algemene performance verbeteringen, kleine UI-correcties en verbeterd gedrag van de verzoek-plugin.

### GZAC Valtimo v13.2.0

16 september 2025: verdere uitbreidingen van v13, waaronder:

* Case-widgets hebben nu een klikbare link waarmee case-informatie in een nieuw tabblad kan worden geopend.
* Het is nu mogelijk om direct van een taak naar een case over te schakelen.
* Case-informatie kan nu worden geëxporteerd.
* Beveiliging van toegangsrechten is verder verbeterd.
* Een snelle zoekfunctie is toegevoegd.
* De documentdefinitie naam wordt nu automatisch ingevuld op basis van de huidige case.
* Diverse bug-fixes met betrekking tot de migratie van V12 naar V13, vertalingen en processen.

### GZAC Valtimo v13.1.0

20 augustus 2025: Beta - release met uitbreidingen is beschikbaar - dit zit erin:

* Case Definition-controle maakt het nu mogelijk voor gebruikers om details te bekijken op basis van hun toegewezen rol
* Gebruikers kunnen nu kolommen en zoekvelden zelf configureren
* Widgets kunnen nu ook worden ingesteld
* Verbeteringen aan de Notificaties API zijn doorgevoerd voor meer betrouwbaarheid en betere prestaties
* Een nieuwe aanpak voor Form.io-formuliervertalingen is geïmplementeerd
* Diverse systeemverbeteringen met betrekking tot deployments, toegangsbeheer en algemene stabiliteit.

### GZAC Valtimo v13.0 Beta release

22 mei 2025: de Beta release van Valtimo 13 is uit, met daarin:

* Alles gerelateerd aan een dossier on 1 plek: een duidelijk overzicht wat bij elkaar hoort
* Alles geversioneerd: maak sneller een nieuwe iteratie zonder zorgen over backwards compatibility
* Concept dossier definities: laat de gebruikers werken de processen testen i.p.v WIP
* Betere performance, verbeterde veiligheid
* SSE: realtime updates!
* And meer.. stay tuned!

Wil je deze Beta versie uitproberen? Stuur hier dan je [verzoek](https://request.demo.k8s.ritense.com/).

### GZAC Valtimo v12.14 coming soon...

29 mei 2025: ‼️Breaking change: versie 12.13.0 introduceert de implementatie van toegevoegde rolpermissie controles. Deze versie lost kwetsbaarheid (CVE 8,6) op in de Objecten-API plugin, [hier](https://github.com/advisories/GHSA-965r-9cg9-g42p) verder uitgelegd.

### GZAC Valtimo v12.13 (alleen back-end)

### GZAC Valtimo v12.12

9 mei 2025, een kleine release met één nieuwe functionaliteit en 2 bugfixes:

*   Mogelijkheid om einddatum van een taak aan te passen vanuit de taken modal (voor een gebruiker met de juiste rechten hiervoor)

    <figure><img src="../.gitbook/assets/Screenshot 2025-06-16 at 14.51.14.png" alt=""><figcaption><p>Aanpassen einddatum in taak</p></figcaption></figure>
* Bugfix rondom procesvariabele type Map

### GZAC Valtimo v12.11

10 april 2025:

* Dossiertags kunnen nu worden toegevoegd aan een dossier om extra informatie mee te geven aan het dossier. Tags kunnen getoond worden in de dossierlijst, op het dossierdetailpagina en kunnen gebruikt worden bij het zoeken van een dossier uit de dossierlijst.

<figure><img src="../.gitbook/assets/Screenshot 2025-06-16 at 14.27.16.png" alt=""><figcaption><p>Dossiertags</p></figcaption></figure>

* Externe startformulieren kunnen geconfigureerd worden voor een dossiertype. Wanneer dit is geconfigureerd, wanneer je klikt op het aanmaken van een nieuw dossier, opent dit de geconfigureerde URL in een nieuwe browser tab.
* Meer components zijn omgezet naar het Carbon design systeem
* Verschillende bugfixes, zoals die gerelateerd aan het afhandelen van formulieren en het Form.io valuta component

### GZAC Valtimo v12.10

3 april 2025: nieuwe minor release met o.a.:

* Optie tot het verbergen van taken die niet tot de afhandelrechten behoren van betreffende gebruiker
* Verscheidene bugfixes

### GZAC Valtimo v12.9

26 maart 2025:

* De overzichtelijkheid van de loggingdetails is verbeterd. Belangrijke regels in de stacktrace zijn nu gemarkeerd zodat ze beter leesbaar zijn en zodat er sneller 'gedebugged' kan worden.
* Verscheidene bugfixes, bv. bugs gerelateerd aan geüploade bestanden en Carbon tags

### GZAC Valtimo v12.8

4 maart 2025:

* Proceslinkconfiguraties kunnen nu herbruikt worden. Je kan nu een configuratie importeren van een andere proceslink vanuit dezelfde plugin.

<figure><img src="../.gitbook/assets/image (1).png" alt="" width="375"><figcaption><p>Importeer configuratie</p></figcaption></figure>

* Verbergen van lege dossierwidgetvelden
* Rollen en rechten voor Documenten API documenten. Toegang o.b.v. gebruiker kan ingeregel worden om documenten te bekijken, creeëren, beerkend en verwijderen
* Verscheidene bugfixes

### GZAC Valtimo v12.7

21 januari 2025:

* Taakinformatie beschikbaar op het dashboard

<figure><img src="../.gitbook/assets/Screenshot 2025-06-10 at 14.37.12.png" alt=""><figcaption><p>Taakinformatie op het dashboard</p></figcaption></figure>

* Knoppen op de dossierwidgets om een ad-hoc/supporting proces te starten
* De optie om dossierwidgets and dashboardwidgets te dupliceren
* Value path selectoren, voor
  * Dashboard widgets
  * Verzoek, Portaaltaak en SmartDocuments plugin
* Ondersteuning voor custom UI componenten om taken te beheren
* Verschillende bugfixes

### GZAC Valtimo v12.6

20 december 2024: In deze laatste release van het jaar:

* Ondertitels voor taken om meer context te geven aan de zaakbehandelaar

<figure><img src="../.gitbook/assets/image (1) (1).png" alt=""><figcaption><p>Ondertitel voor een taak (configuratiescherm)</p></figcaption></figure>

<figure><img src="../.gitbook/assets/image (2).png" alt="" width="375"><figcaption><p>Ondertitel voor een taak</p></figcaption></figure>

* De mogelijkheid om een ​​zaak te verwijderen gelijk vanaf de zaakdetailpagina (gebruiker moet hier wel rechten tot hebben)
* Een enorme prestatieverbetering in PBAC door het cachen van de gebruikersgegevens
* Toegangscontrole op gegevens in de startformulieren van ondersteunende processen
* Ondersteuning voor nieuwe regels in zaaknotities
* Niet langer verwijderen en opnieuw aanmaken van Notificatie API-abonnementen bij het opstarten
* Zaakdetails-object automatisch koppelen aan de Zaak
* Dashboard:
  * Persoonlijke dashboardwidgets. Je kan bijvoorbeeld op het dashboard het 'aantal aan mij toegewezen zaken' zien)
  * Klikbare dashboardwidgets naar een configureerbare URL. Bv. een widget die het aantal dossiers laat zien o.b.v. specifieke criteria kan doorlinken naar de dossierlijstpagina met hetzelfde toegapaste filter
  * Zaakwidgets die langere teksten op meerdere regels kunnen weergeven
* Configureerbare uploadvelden voor Documenten API, zodat zaakbehandelaars niet telkens elk veld hoeven in te vullen

<figure><img src="../.gitbook/assets/image (3).png" alt="" width="375"><figcaption><p>Configureerbare Documenten API metadata</p></figcaption></figure>

* Een handige, niet-toegankelijke zaakdetailpagina wanneer u geen rechten hebt om te bekijken
* Een oplossing voor de terugknop op de zaakdetailpagina
* Diverse andere kleinere dingen en bugfixes

### GZAC Valtimo v12.5

22 november 2024: Deze release bevat:

* Logging - bekijken en filteren/zoeken van logs in admin UI (na 21 dagen worden de logs automatisch verwijderd voor het voorkomen van een alsmaar groter wordende database).

<figure><img src="../.gitbook/assets/image (4).png" alt=""><figcaption><p>Overzicht in Admin > Logs</p></figcaption></figure>

<figure><img src="../.gitbook/assets/image (5).png" alt=""><figcaption><p>Filteren van de logs</p></figcaption></figure>

* Uploaden ZGW documenten in gedeeltes (zodat grote files toch nog toegevoegd kunnen worden).
* Gebruiken omgevingsvariabelen voor proceslink autodeployment
* Bugfixes

### GZAC Valtimo v12.4

25 oktober 2024: :warning: Deze release bevat een potentiële breaking change, nl. de vervanging van WebClient door RestClient, wat de stabiliteit verbetert. Verder in deze release:

* De taken panel: bewerkstelligt gebruikers te navigeren tussen dossiertabs tegelijkertijd tijdens het invullen van het takenformulier. Admins kunnen instellen of het formulier in de modal of in de takenpanel getoond moet worden.

<figure><img src="../.gitbook/assets/Screenshot 2025-05-26 at 16.09.22.png" alt="" width="563"><figcaption></figcaption></figure>

* Veel Formulieren Flow verbeteringen
* Een nieuwe manier om formulieren te configureren is beschikbaar, nl. via een URL. Bij het gebruiken van deze feature kunnen externe formulieren worden gebruikt om een proces te starten of een gebruikerstaak te submitten.
* Bij het selecteren van een informstieobjecttype, bv. bij het uploaden van een document, de lijst van resultaten is nu gefilterd en ducmenttypes zijn alleen zichtbaar als:
  * ze definitief zijn/gepubliceerd
  * ze een valide startdatum hebben dat in het verleden ligt
  * ze geen einddatum hebben die al is gepasseerd
* De documentenlijst ondersteunt nu het tonen van resultaten op verschilende pagina's, oftewel 'pagination'
* Wanneer audit events zijn geïnitieerd bij het systeem is de auteur nu 'systeem' i.p.v. 'anoniem'.
* O.a bugfixes

### GZAC Valtimo v12.3

20 september 2024: In deze release:

* \[Documenten API] Geüploade documenten URLs worden nu lokaal opgeslagen in GZAC en opgevraagd door een REST API. Dat opent de deur naar het maken van een document-download form.io component, zowel als het uploaden van een document zonder het te hoeven selecteren voor het aanmaken van het besluit.
* De taken panel feature, achter een feature toggle (enableTaskPanel)
* Het eerste gedeelte van technische logging verbeteringen
* Verschillende bugfixes

### GZAC Valtimo v12.2

19 augustus. In GZAC Valtimo 12.2 is het mogelijk om de dossierpagina samen te stellen met behulp van de nieuwe **widgets**. Data uit meerdere **bronnen** kan eenvoudig worden getoond in een widget. Naast standaard datavelden zijn er meerdere vormen beschikbaar, zoals een tabel.

<figure><img src="../.gitbook/assets/Screenshot 2024-09-19 at 13.56.01.png" alt="" width="563"><figcaption></figcaption></figure>

In GZAC Valtimo 12.2 biedt de beheeromgeving ondersteuning voor het selecteren van data, in plaats van het handmatig opgeven van een pad (JsonPath of JsonPointer). Dit maakt het configureren van bijvoorbeeld zoekvelden of kolommen eenvoudiger, sneller en minder foutgevoelig.

### GZAC Valtimo v12.1

25 juli. In GZAC Valtimo 12.1 zijn er een aantal verbeteringen doorgevoerd aan de Documenten tab. De getoonde kolommen in de Documenten lijst zijn nu configureerbaar door de beheerder, die daarmee per dossier-type kan bepalen welke informatie relevant is. Daarnaast kan de beheerder nu trefwoorden instellen die gebruikt kunnen worden om aan de Documenten te koppelen, en deze daarmee te filteren.

{% embed url="https://player.vimeo.com/video/993513068" %}

Ook is het in v12.1 mogelijk om taken te filteren op basis van dossierdata. De beheerder kan de zoekvelden in het taakscherm configureren per dossiertype.

### GZAC Valtimo v12.0

27 juni. In deze release zit o.a. de mogelijkheid **takenlijst** te filteren op het type dossier, en data uit de (zaak)dossier te te tonen in kolommen. Zo krijgen de taken de noodzakelijke contextuele informatie om zonder de taak te open te kunnen besluiten deze te behandelen.

{% embed url="https://vimeo.com/936317640?share=copy" %}
Takenlijst filter
{% endembed %}

Er is een **dark mode** toegevoegd, na feedback over de 'witte' schermen bij intensief gebruik. Elke gebruiker kan deze instelling maken onder de persoonlijke settings.

<figure><img src="../.gitbook/assets/Screenshot 2024-04-18 at 15.43.40 (1).png" alt=""><figcaption><p>GZAC Dark mode</p></figcaption></figure>

Met behulp van **FormFlow** kunnen formulieren worden gebouwd die uit meerdere stappen bestaan, waarbij tussen de stappen backend code aangeroepen kan worden of condities kunnen worden uitgevoerd.

<figure><img src="../.gitbook/assets/Screenshot 2024-06-27 at 10.58.27.png" alt=""><figcaption></figcaption></figure>

Er is een nieuwe editor ingebouwd, de open source **Microsoft Monaco editor** . Deze biedt de mogelijkheid om via de user interface JSON bestanden te beheren.

Het **beheren van formulieren** is verbeterd, met onder meer de meer de mogelijkheid om direct via de admin in de JSON te werken. Daarnaast wordt er een preview getoond van het formulier dat gebouwd wordt, zodat je direct kan testen met data.

<figure><img src="../.gitbook/assets/Screenshot 2024-06-27 at 11.00.24.png" alt=""><figcaption></figcaption></figure>

Dossiers kunnen in GZAC 12.0 standaard voorzien worden van een **status**, in te stellen door de beheerder. De dossierstatus wordt getoond op de dossierpagina en in de dossierlijst. Dossiers filteren op basis van de status is standaard mogelijk, evenals het aangeven dat dossiers met bepaalde statussen niet standaard in de lijst getoond moeten worden.

### GZAC Valtimo v11.3

Op 2 mei is GZAC Valtimo 11.3.0 gereleased. In deze nieuwe release wordt 'termijnbewaking' geintroduceerd, waarmee de einddatum van een Zaak kan worden aangepast in geval van een hersteltermijn. Op die manier kunnen inwoners geinformeerd worden over de verwachte doorlooptijd van hun verzoek. Daarnaast biedt de Zaak plugin nu ondersteuning voor Zaakeigenschappen.

### GZAC Valtimo v11.2

5 april 2023: release 11.2.0 is uit. In deze nieuwe release zijn een aantal nieuwe features beschikbaar, waaronder het kunnen importeren en exporteren van documentdefinities vanuit een ZIP archief. Verder worden nu ook Keycloak groepsrollen ondersteund in de Access control feature en zie je nu ook de versie van het proces op de 'progress' tab van een dossier. Zie voor de volledige lijst [hier](https://docs.valtimo.nl/release-notes/11.x.x/11.2.0/valtimo-backend-libraries) en [hier](https://docs.valtimo.nl/release-notes/11.x.x/11.2.0/valtimo-frontend-libraries).

{% embed url="https://vimeo.com/936309895?share=copy" %}
Export en import van documentdefinitie
{% endembed %}

### GZAC Valtimo v11.1

22 december 2023: release 11.1 is uit. In deze versie introduceren we 'tab management'. Met deze feature kunnen beheerders configureren welke tabbladen er getoond worden op de dossier-pagina. We ondersteunen standaard tabs, tabs met formulieren of custom frontend-componenten. De laatste patch op deze minor versie is 11.1.5, zie voor meer info [hier](https://docs.valtimo.nl/release-notes/11.x.x/11.1.5/valtimo-frontend-libraries).

{% embed url="https://vimeo.com/936232003?share=copy" %}
Tab management
{% endembed %}

### GZAC Valtimo v11.0

14 december 2023: release 11.0 is beschikbaar. In deze versie wordt Access control geïntroduceerd: een framework om fijnmazig toegangsrechten te beheren. De beheerder kan de permissies configureren met behulp van de JSON-editor in de beheeromgeving.

Versie 11.0 bevat diverse security- en performance verbeteringen. Ook is verouderde code opgeschoond.

{% embed url="https://vimeo.com/936229717?share=copy" %}
Access control
{% endembed %}

### GZAC Valtimo v10.8

1 december 2023, release 10.8 is beschikbaar en de laatste patch release voor deze minor (10.8.3 is gereleased op 19 februari). In deze versie zijn er eigenschappen (verloopdatum en zaak) toegevoegd aan de portaaltaak, wanneer een portaaltaak is aangemaakt via de portaaltaak plugin.

Daarnaast is de performance is verbeterd en verschillende bug fixes zijn doorgevoerd, zie voor meer gedetailleerde informatie [hier](https://docs.valtimo.nl/release-notes/10.x.x/10.8.0/valtimo-backend-libraries).

### GZAC Valtimo v10.7

4 oktober 2023, release 10.7 is beschikbaar voor download. Nieuw in deze release:

**Dashboards**

{% embed url="https://player.vimeo.com/video/871027565" %}

**Kleine uitbreidingen**

* Notities kunnen nu worden bewerkt en verwijderd.

<figure><img src="../.gitbook/assets/Screenshot 2023-10-04 at 14.24.32.png" alt=""><figcaption></figcaption></figure>

* Taken kunnen nu automatisch met het zaakdossier verhuizen naar een andere behandelaar.
* Het kruimelpad en de paginatitel zijn omgezet naar het Carbon Design System. Er zijn in de hele applicatie nieuwe kruimelpaden en paginatitels geïntroduceerd om een consistente gebruikerservaring met Carbon-componenten te bieden.
* Menu-items kunnen in een nieuwe tab worden geopend door met de rechtermuisknop op een item te klikken.

### GZAC Valtimo v10.3

24 februari 2023, release 10.3 is beschikbaar voor download. Nieuw in deze release:

**Zoekopdrachten delen met collega's**

Zoekopdrachten kunnen nu worden gebookmarkt en worden doorgestuurd naar collega's, indien ze de juiste rechten hebben tot het Zaakdossier.

**Ondersteuning voor selectielijsten in zoek**

In de configuratie van zoekvelden is nu de mogelijkheid om keuzelijsten te maken.

{% embed url="https://vimeo.com/801879653" %}

**De lijst van bug-fixes, beveilingsverbeteringen en kleinere features** is te vinden op [https://docs.valtimo.nl/release-notes/10.x.x/10.3.0-rc/valtimo-backend-libraries](https://docs.valtimo.nl/release-notes/10.x.x/10.3.0-rc/valtimo-backend-libraries) .

### GZAC Valtimo v10.2

30 januari 202&#x33;_._ Release 10.2 is beschikbaar! Nieuw in deze tweede release van 2023:

**Notities**

De release heeft een eerste eenvoudige opzet van notities. Medewerkers kunnen aantekeningen bij een Zaakdossier maken. Dit maakt het mogelijk om naast de gestructureerde zaak-data ook wat informelere informatie bij te houden over een zaak. De informatie wordt in laag 4 opgeslagen - in de loop van dit jaar wordt ondersteuning voor de [Contactmomenten API](https://vng-realisatie.github.io/gemma-zaken/standaard/contactmomenten/) verwacht.

{% embed url="https://vimeo.com/794406845" %}

**Plugins voor de** [**VNG Realisatie Notificaties API** ](https://vng-realisatie.github.io/gemma-zaken/standaard/notificaties/index)**standaard en de** [**OpenNotificaties**](https://github.com/open-zaak/open-notificaties) **implementatie**

Er zijn twee nieuwe plugins! De Notificaties API plugin maakt het mogelijk om vanuit GZAC notificaties uit te wisselen met alle software die de VNG Realisatie standaard ondersteunt. De tweede plugin levert authenticatie voor de OpenNotificaties implementatie die is ontwikkeld door Maykin onder regie van Dimpact. Het is nu mogelijk om zonder code notificaties te sturen en te ontvangen vanuit een procesmodel.

**Beheren van kolommen in een Zaakdossierlijst**

Voor beheerders is het nu mogelijk om via de admin-schermen de kolommen van een zaakdossier in te stellen. Dit kon voorheen alleen in een configuratie-file. De beheerder kan de lijst samenstellen uit alle eigenschappen die in het Zaakdetail Object zijn opgenomen, aangevuld met enkele altijd beschikbare eigenschappen zoals de startdatum.

{% embed url="https://vimeo.com/794552794" %}

**Plant-een-boom-knop**

Vanuit een persoonlijk initiatief, onder de log-uitknop is een knop toegevoegd waarmee je een verzoek kan sturen een boom te planten om de CO2 uitstoot voor de installatie te compenseren. Eén per persoon :-).

**GZAC editie standaard plugins**

Vanaf deze release komt een selectie aan plugins standaard mee met de GZAC editie, steeds in hun laatste versie, waarbij de compatibiliteit wordt bewaakt. Zo hoef je niet zelf plugins toe te voegen - en zijn ze ook zonder bouwen beschikbaar.

**En een lijst van bug-fixes, beveilingsverbeteringen en kleinere features.** De complete lijst staat op [https://docs.valtimo.nl/release-notes/10.x.x/10.2.0/valtimo-frontend-libraries](https://docs.valtimo.nl/release-notes/10.x.x/10.2.0/valtimo-frontend-libraries) en [https://docs.valtimo.nl/release-notes/10.x.x/10.2.0/valtimo-backend-libraries](https://docs.valtimo.nl/release-notes/10.x.x/10.2.0/valtimo-backend-libraries)

### GZAC Valtimo v10.1

15 januari 2023. Release 10.1 is beschikbaar! Deze sprint is er ook nog een laatste release van Major 9 vrijgegeven (9.26.0), wat direct de laatste is in die reeks. Vanaf nu zullen er alleen security- en bugfixes worden vrijgegeven met hotfixes.

#### FormFlow

Deze release brengt uitbreidingen in FormFlow. FormFlow maakt het mogelijk om binnen een gebruikerstaak formulieren te bouwen die uit stappen bestaan – zoals de belastingdienstformulieren. Het is nu mogelijk om ‘server side’ conditionele volgende stappen te definiëren. Bijvoorbeeld, op basis van een bedrag dat de invuller aangeeft kan worden bepaald of de aanvrager in aanmerking komt voor een subsidie. Indien de aanvrager niet in aanmerking komt, wordt de aanvraag niet ingediend – en wordt dus op voorhand voorkomen dat er een Zaak wordt aangemaakt die tot afwijzing leidt – met besparing van het werk dat daarbij komt kijken.

{% embed url="https://player.vimeo.com/video/790805033" %}

Verder zijn er verbeteringen die het implementeren sneller maken, en is er feedback van gebruikers verwerkt, zoals het opslaan van gegevens als er een stap terug wordt gezet. Alle details staan in de [documentatie](https://docs.valtimo.nl/release-notes/10.x.x/10.1.0/valtimo-backend-libraries).

#### Basisprocessen

Het eerste Basisproces staat op Github. Basisprocessen helpen gemeentes om snel een bedrijfsproces op te zetten aan de hand van een voorbeeld. Een beetje van jezelf en een beetje van Maggi. Een Basisproces wordt geïmporteerd in GZAC en waar nodig aangepast aan lokale wensen en eisen. Een email-template zal bijvoorbeeld lokaal anders zijn, en een rechtenstructuur ook. Er is op dit moment een eerste voorbeeld beschikbaar. Wil je aan de slag, zorg dat je een implementatie kan builden hebt en start bij de [documentatie](https://github.com/generiekzaakafhandelcomponent/Basisprocessen).

<figure><img src="../.gitbook/assets/Screenshot 2023-01-18 at 15.25.55.png" alt=""><figcaption></figcaption></figure>
