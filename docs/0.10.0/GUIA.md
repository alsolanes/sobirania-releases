# Sobirania 0.10.0 · Del PC al mòbil

[Partides al núvol](#partides-al-núvol) · [Primeres passes](#els-primers-deu-minuts) · [Partides](#desa-i-recupera-les-partides) · [Crèdits](#necessites-crèdits) · [Pols de la plaça](#el-pols-de-la-plaça) · [Escenaris](#tria-lescenari) · [Controls](#controls)

![La portada de Windows mostra la campanya que acaba d’arribar d’Android i el botó Núvol](portada.png)

## Els primers deu minuts

1. Crea el partit i prem **Amb guia**. El rellotge quedarà aturat. A **Què puc fer?** prem **Assenyala’m el míting**. Fes-lo i veuràs com es mouen els escons. El primer repte et retorna els 2 crèdits.
2. Envia la militància al mercat o toca el **saldo daurat → Ràdio +3** per guanyar diners. A la caixa hi tens els moviments, els ingressos regulars i quan cobraràs. Pots seguir jugant mentre l’equip treballa.
3. Per tornar a la guia prem **F1**, el dia de campanya o el requadre **Què puc fer?**. La pestanya **Ara** prioritza cites i decisions pendents. **Més endavant** explica l’oposició, el govern, l’exili, les forces i l’espai.
4. Toca una maqueta al mapa per seleccionar la zona. Un altre toc obre la visita. Pots amagar les maquetes amb el botó **3D**. Són models artístics sobre les coordenades del quadern, ampliats per poder-los seleccionar. Les rutes, les capes i les ordres militars tenen prioritat.

## Partides al núvol

Pots deixar una votació a mitges al PC i reprendre-la al mòbil, o fer el camí invers. Instal·la la versió 0.10.0 o posterior als dos dispositius. La sincronització és opcional i cal un compte de Nextcloud o un servidor WebDAV compatible.

### Connecta els dos dispositius

1. A la portada, prem **Núvol**. Si ja jugues, ves a **Desa → Núvol**.
2. Tria **Nextcloud** i indica l’adreça HTTPS que fas servir per entrar al teu servidor. A Windows, **Detecta al PC** pot omplir-la si tens el client d’escriptori configurat. Revisa l’adreça i prem **Connecta amb Nextcloud**.
3. Al navegador, inicia sessió i autoritza Sobirania. Torna al joc, comprova el compte i el recompte de partides i prem **Activa i sincronitza**. Espera que aparegui **Al dia**.
4. Repeteix els passos a l’altre dispositiu amb **el mateix compte i servidor**. La sessió queda desada. Si tens dos comptes al navegador, comprova quin estàs autoritzant.

![Adreça del servidor i opcions de Nextcloud i WebDAV](entrada.png)

Si fas servir **WebDAV**, indica l’adreça HTTPS completa de la mateixa carpeta privada als dos dispositius. Prem **Següent**, escriu l’usuari i una contrasenya d’aplicació creada per a Sobirania i prem **Comprova el compte**. El servidor ha de permetre lectura i escriptura amb ETag fort i respectar les condicions If-Match i If-None-Match. Consulta [com trobar l’adreça WebDAV a Nextcloud](https://docs.nextcloud.com/server/stable/user_manual/en/files/access_webdav.html).

### Canvia de pantalla

- **On estàs jugant**, deixa el joc en pausa i espera **Al dia** a **Desa → Núvol**. Els canvis s’envien automàticament. Si tens pressa, prem **Sincronitza ara**. Deixa que acabi abans de tancar l’aplicació o apagar la xarxa.
- **A l’altre dispositiu**, espera **Al dia** i prem **Continua la partida**. La portada indica el partit, el dia, els crèdits i d’on prové la partida. S’obre en pausa, fins i tot a mitja ronda del pols de la plaça.
- **Si ja tenies la mateixa campanya oberta**, quan arribi l’avís podràs prémer **Continua aquí** per recuperar el progrés o **Torna al joc** per conservar la partida que tenies a la pantalla. També pots obrir **Desa → Núvol**.

![El joc en pausa permet reprendre la campanya oberta al mòbil o tornar al mapa](arribada.png)

### Què es comparteix?

| A Núvol | Què hi trobaràs |
|---|---|
| Campanyes | Els autodesaments de les tres darreres campanyes de cada dispositiu. Si una campanya ha avançat en un altre aparell, en veuràs la continuació. |
| Manuals | Les vuit ranures amb nom de cada dispositiu. La ranura 1 del PC i la del mòbil poden contenir partides diferents. |
| Fites | Els últims 24 moments i desaments ràpids de cada dispositiu, incloent-hi els que fas amb F6. |

Obrir una partida manual o una fita del núvol crea un autodesament al dispositiu on l’obres. Les **Arxivades** i les **Còpies anteriors** es guarden localment. Per posar una partida arxivada al núvol, obre-la i desa-la en una ranura manual. Per conservar tota la biblioteca fora del joc, fes una [còpia conjunta](#còpia-manual-i-exportació).

### Si falla la connexió

- Pots continuar jugant. El joc desa els canvis localment i torna a intentar enviar-los quan recupera la connexió. Si surts amb **Surt amb còpia local**, obre de nou el joc en aquest dispositiu quan tinguis xarxa i espera **Al dia**.
- Si has pres decisions diferents als dos aparells, prem **Tria la versió → Compara**. Revisa el dia, la ronda, el saldo i la darrera notícia. Tria la partida que vols seguir. Les altres versions queden a **Partides → Arxivades** del dispositiu on fas la tria.
- Si et falta una partida, comprova **Núvol → Compte** als dos aparells i prem **Sincronitza ara** a l’aparell on l’has jugat. Revisa també **Manuals** i **Fites**. Si ha caducat l’autorització, desconnecta el compte i torna’l a vincular.

![Dues campanyes del mateix dia amb saldos diferents, llestes per comparar](conflicte.png)

![Opcions per tornar al joc, reintentar o sortir amb una còpia al dispositiu](sortida.png)

### Privacitat i desconnexió

Sobirania envia les partides, amb els noms i el diari, al servidor que triïs mitjançant HTTPS. El servidor pot llegir aquest contingut. El repositori públic de GitHub distribueix el joc, les actualitzacions i la documentació. Les partides queden fora de GitHub.

La [sessió de Nextcloud](https://docs.nextcloud.com/server/stable/developer_manual/client_apis/LoginFlow/index.html) pot donar accés a altres fitxers del compte. El joc només sincronitza el document **Sobirania-Partides-v1.json**, a l’arrel dels teus fitxers Nextcloud o a la carpeta WebDAV que indiquis. Conserva’l en privat i evita editar-lo. La credencial de cada dispositiu es protegeix amb [DPAPI a Windows](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.protecteddata?view=windowsdesktop-9.0) o [Android Keystore](https://developer.android.com/privacy-and-security/keystore). La sincronització pot consumir dades mòbils. Cada col·lecció admet fins a dotze dispositius i un document de 8 MiB.

A **Núvol → Compte**, tria **Desconnecta aquest dispositiu** per deixar de sincronitzar o **Treu les seves còpies del núvol** per retirar-hi també les partides publicades per aquest aparell. Les còpies locals i les dels altres dispositius es conserven. Espera que s’enviïn els canvis abans de desconnectar. Si utilitzes una contrasenya d’aplicació WebDAV, la pots revocar al servei.

## Desa i recupera les partides

| Què vols fer? | Al joc | Al PC |
|---|---|---|
| Canviar de dispositiu | **Núvol → Activa i sincronitza** als dos aparells | **F5 → Núvol** |
| Guardar amb nom | **Desa** i tria una de les 8 ranures manuals | **F5** |
| Guardar sense triar ranura | **Desa → Desament ràpid** | **F6** |
| Recuperar un moment | **Partides → Fites → Obre** | **F5 → Fites** |
| Desfer una sobreescriptura | **Partides → Còpies anteriors** | **F5 → Còpies anteriors** |
| Moure totes les partides | **Partides → Trasllada → Còpia conjunta** | **F5 → Trasllada → Còpia conjunta** |

A la portada veuràs el partit, el dia i els crèdits de la partida que obre **Continua**. Es desen automàticament les tres últimes campanyes. Les automàtiques roten a mesura que comences partides o obres branques. Per conservar una partida concreta, tria una ranura manual o l’arxiu. A la llista, toca el títol per veure el retrat, els detalls i la darrera notícia.

- **Protecció → Sí → Aplica** evita sobreescriure una ranura manual. També hi pots canviar el títol. **Duplica** crea una còpia independent en una altra ranura manual.
- **Arxiva → Arxiva i allibera** trasllada la partida i les còpies anteriors disponibles a **Arxivades**. El joc comprova les còpies abans d’alliberar la ranura. Si està protegida, primer l’has de desbloquejar. A l’arxiu pots filtrar, carregar, duplicar, traslladar i eliminar amb confirmació.
- A **Fites** es conserven les últimes 24 fites i desaments ràpids del dispositiu. Inclouen l’inici de campanya, els debats, l’escrutini, els pressupostos, les respostes de Madrid, els ultimàtums i el començament d’un pols amb premi. Tria una fita per comparar-la amb la partida oberta. **Comença una branca** enceta un altre autodesament. Amb **Duplica** pots conservar la fita en una ranura manual.
- Als debats, la investidura i altres pantalles pots prémer **Partides**. Es recorden les decisions pendents, l’escrutini, els moviments, els crèdits, l’emissora, les negociacions i les ordres del pols. La partida es reprèn en pausa. Si un desament s’interromp, el joc intenta recuperar una còpia íntegra. Si no es pot escriure, abans de sortir podràs tornar-ho a provar o treure el codi de la partida.

![El botó Núvol a la part superior de Partides i les ranures amb nom](partides.png)

### Còpia manual i exportació

Pots exportar una còpia independent, també si tens la sincronització activada. Conserva els fitxers i els codis en privat perquè contenen els noms i el diari. Fes una còpia fora de l’aplicació abans de desinstal·lar-la.

1. Obre **Partides → Trasllada**. Tria una ranura o prem **Còpia conjunta** per incloure les manuals, les automàtiques, les fites, les còpies anteriors i les arxivades. Revisa els recomptes. Si hi ha diversos volums, desa’ls un a un. Si el joc avisa d’una còpia que no s’ha pogut llegir o convertir, conserva’n l’original.
2. Prem **Desa un fitxer .txt** o, si és prou petit, **Copia el codi**. Passa el fitxer o el codi complet a l’altre dispositiu. Fes servir la mateixa versió del joc o una de posterior compatible.
3. Al dispositiu de destí, obre **Partides → Trasllada** i prem **Obre un fitxer .txt** o **Enganxa el codi**. Amb una partida individual, tria una ranura manual i confirma. Amb una còpia conjunta, desmarca les que no necessitis i prem **Afegeix a Arxivades**.
4. Cada volum de la còpia conjunta es comprova abans d’importar-lo. **Obre les arxivades** per jugar o duplicar-ne una en una ranura manual. Tornar a importar el mateix volum conserva les còpies ja restaurades sense afegir-ne de repetides. Les ranures i les fites del dispositiu de destí queden intactes.

![Revisió de la còpia abans d’afegir les partides a Arxivades](../0.9.0/trasllat.png)

## Necessites crèdits?

Toca el **saldo daurat** a la barra superior. Hi veuràs el saldo, la data i l’import de la pròxima entrada regular, els ingressos i les despeses acumulades i els 80 moviments més recents.

- Reps **1 crèdit cada 3 dies**. Cada seu aporta un crèdit cada sis dies, fins a cinc seus.
- **Militància → Parada al mercat** dona 3 crèdits i 2 de confiança en dos dies. Pots enviar un segon equip a obrir una seu en una altra comarca. Amb dues seus guanyes un equip.
- Una **Col·lecta** et dona 3 crèdits immediats i costa 1 punt de confiança. Es pot fer cada cinc dies.
- **Agenda → Casals a l’exterior** ofereix una fira gratuïta amb 7 crèdits de premi. A **Visita 3D → El pols de la plaça**, conservar el mercat aporta 2 crèdits i controlar tres parades et dona 1 crèdit més.

![Saldo de la campanya, ingressos i moviments a la caixa del partit](../0.9.0/caixa.png)

### Guanya crèdits amb la ràdio

Toca el **saldo daurat → Ràdio +3** o **Llengua** a la barra superior. A **Ràdio Plaça** tria **Mercat amb veu → Prepara el programa**. No costa res. Pots **delegar** el control tècnic i rebre 3 crèdits a l’estrena, o bé girar els cables per connectar el micròfon amb les tres antenes i guanyar-ne 5. Les pistes són de franc. Prem **Emet** si ho has fet a mà i després **Avança** fins al dia de l’emissió. Els ingressos apareixen a la caixa del partit.

### Una emissora a cada zona

Hi ha 16 emissores de ficció i quatre programes. Una sèrie de barri, una retransmissió esportiva o una tertúlia amb queixes en directe poden capgirar la partida. Pots emetre un cop per zona i cicle. Obrir una seu a la plaça de l’emissora escurça l’espera un dia. A l’oposició guanyes pressió i a l’exili, suport exterior. Amb 4, 8 i 16 zones en xarxa reps premis. Pots desar a mitja connexió i recuperar el circuit tal com l’has deixat.

## El pols de la plaça

A la campanya, tria una comarca i obre **Visita 3D → El pols de la plaça**. El **Quadern** dona accés a les 47 escenes de Catalunya i Andorra. Els carrers es basen en dades d’OpenStreetMap. Les cinc parades, les colles rivals i les accions són de ficció.

1. Prem **Comença en pausa** o **En directe**. Hi ha sis rondes. En directe tens set segons per donar ordres a cada ronda. Pots pausar i resoldre-les al teu ritme. El calendari de la campanya queda aturat.
2. Tria l’equip **A** i toca una parada. La selecció passa a **B**. Pots enviar-los junts o separats. A suma dos punts si es mou i un si es queda. B suma dos punts si es queda i un si es mou.
3. Observa les ordres rivals en vermell. A la puntuació de cada parada s’hi sumen els teus punts i se’n resten els del rival. El suport queda entre −2 i +2. Les parades amb puntuació positiva són teves. **Previsió** mostra quantes en tindries si resolguessis ara.
4. Prem **Resol ara** o espera el compte enrere. Pots desar a mitja ronda. Al PC tria l’equip amb **A** o **B**, envia’l a una parada amb **1–5**, prem **Retorn** per resoldre i **Espai** per canviar entre pausa i directe.

| Parada | Premi si la conserves després de la sisena ronda |
|---|---|
| Mercat | 2 crèdits |
| Ràdio | 2 punts de català |
| Plaça | 4 punts locals |
| Ateneu | 1 dossier de debat, fins a 5 |
| Casal | 2 de confiança |

Amb tres parades o més, suma també 1 crèdit i 3 punts locals. A l’oposició guanyes 2 de pressió i a l’exili, 4 de suport exterior. Si no arribes a tres, perds 1 de confiança. Els efectes es limiten al màxim de cada indicador.

El rival puja de nivell després de dues i quatre victòries. Hi ha un repte amb efectes per lloc, modalitat i cicle. Calen tres dies entre reptes amb premi. La pràctica és il·limitada i manté els recursos.

![Ronda 5 a Barcelona, en pausa a Android després de continuar una partida del PC](pols.png)

### Maniobres

Si governes un estat, a la mateixa maqueta pots triar **Maniobres**. Els equips són peces de blindats i brigades. Cada punt controlat aporta dues provisions, fins a omplir la reserva. Una majoria dona un avantatge local durant sis dies. En territori propi tens 16 punts addicionals de defensa. En una zona rival, la defensa es redueix en 16, fins a un mínim de 12. Només s’aplica l’últim avantatge aconseguit. Sense majoria perds 1 de prestigi.

La simulació de carrer és un repte opcional. A **Forces** es dirigeixen les unitats i es resolen els fronts per regions. Les maniobres no declaren cap guerra. Les ordres que obren un front demanen confirmació.

## El pes de la paraula

A la pantalla de candidatura, entra a **Obre el taller**. Tria el nom del cap de llista, el pentinat, la roba i els complements, gira el retrat i crea un cartell amb sigles, símbol i lema. Pots escollir una trajectòria amb avantatges i costos o començar sense bonificació. Les faccions, el color de pell i els complements no modifiquen el vot. La roba adequada a l’acte pot ajudar-te.

Toca el **Programa** abans de començar per triar una línia política i ajustar les posicions econòmica i territorial. El gràfic compara afinitats fictícies i mostra com canvia la projecció. Pots triar dues promeses entre deu. També les pots anunciar un cop comença el joc, abans del termini corresponent.

- A la campanya, prova d’obrir dues seus o completar tres cinefòrums. Només compten les accions posteriors a l’anunci. Pots assumir una promesa de carrer fins al dia 32. Se’n fa balanç el dia 42.
- Les promeses de legislatura es poden anunciar fins al dia 6 de legislatura i vencen el 21. Des de l’oposició pots complir amb un acord de Rodalies o amb un pla de transport aprovat al ple. Una convocatòria anticipada tanca els compromisos pendents.
- Cada promesa complerta dona 3 crèdits i 5 punts de confiança. Si incompleixes, perds 8 de confiança i suport electoral. Toca **Programa → Balanç** per seguir el progrés i la trajectòria.
- En els cinc debats i entrevistes de cada campanya, compara el resultat abans de triar. Toca la roba per canviar-la i escull el to. Amb els dossiers d’investigació, del concurs o de la ràdio comarcal podràs argumentar amb dades. Se’n poden acumular cinc.

## De plaça en plaça

Toca **Gira → Suggereix → Surt de gira** per provar una ruta de tres parades. També pots traçar el teu recorregut. Toca una comarca al mapa i prem **Afegeix** fins a un màxim de quatre. Prem la creu per treure una parada i el nom per situar-la. Mentre el bus viatja, pots fer la resta d’accions. Prem **Avança** per saltar a la següent cita.

- La ruta **veïnal** és gratuïta, guanya un punt de confiança extra per parada i necessita un dia per tram més un dia de preparació a cada acte. L’**exprés** fa dos trams diaris i costa dos crèdits per parada. **Ràdio en ruta** costa un crèdit per parada i et dona un dossier per acte, fins a cinc.
- Hi ha **43 incidents ficticis**, un per comarca. A cada parada pots escoltar, invertir o recaptar. Si combines les tres opcions en una sola gira, guanyes el premi **Tres veus** amb 3 crèdits, 3 de confiança i 1 de campanya. Cada comarca admet un acte de gira per cicle. A l’oposició també pots sumar pressió.
- Arribar amb el bus a temps et permet guanyar el pols a un rival. Si perds una comarca del trajecte o marxes a l’exili, es retorna el preu de les parades pendents. Si deixes una decisió per més tard, prem **Acte!** al mapa per reprendre-la.

### Què et diu el mapa?

Prem **Capes** per comparar el suport del partit, la diferència amb la candidatura rival més forta o la xarxa de seus i equips. Les fletxes permeten recórrer els informes. Per buscar una nova comarca toca **Informes**. Investiga o envia un equip per aixecar la boira. Les xifres de campanya són simulades. A **Arxiu electoral**, el mapa històric es consulta amb el joc aturat i pots tornar a la posició anterior.

## Casals a l’exterior

Des del primer dia, obre **Agenda → Casals a l’exterior** o tria al mapa una regió de fora de Catalunya. Escull una comarca germana i munta una fira gratuïta per guanyar set crèdits, aconsegueix un acord de mediació o organitza un festival de doblatge. Prem **Avança**. Al cap de dos dies, prova les propostes abans de triar-ne una. Dos dies després hi haurà un imprevist i una votació. Les entitats són fictícies. Cada entitat dona suport al projecte si ha rebut tres punts.

## Parlament i legislatura

### Nit electoral

El dia 42 arriba el recompte. El mapa mostra les comarques comptades i el color de la candidatura més votada. Toca’n una per veure-hi el rànquing de vots. Les primeres cinc tandes són projeccions. La sisena completa els 135 escons amb el Barcelonès i el vot exterior. La distribució temporal de les urnes és de ficció.

Prem **Final** per veure el desenllaç o **Investidura** per anar directament als pactes. Amb **El meu vot** pots veure el teu suport territorial. A **Parlament → Nit electoral** pots recuperar l’escrutini durant la legislatura. Les legislatures d’una versió anterior comencen a registrar-lo a les eleccions següents.

Des de l’oposició pots presentar lleis i sumar pressió per disputar el govern amb una moció de censura. Si governes, les teves decisions afecten les llibertats, el català, la sobirania i la confiança. Cada set dies recuperes una acció fins a cinc. Pots convocar eleccions i continuar amb la mateixa formació.

### Pactòmetre

Obre **Parlament → Pactòmetre**. Prova acords, filtra les combinacions per una llei que vulguis preservar o tria tu les ofertes. El pla es desa com a esborrany. A la investidura prem **Recupera el pla** per revisar els escons reals de la partida i porta-hi els acords vigents. Pots ajustar-los abans de prémer **Forma govern**. El pactòmetre també es pot fer servir per a una moció.

### Ple de pressupostos

Prem els escons de la barra superior o la tecla **P**. Reparteix 10 punts entre llengua, serveis, territori, economia i llibertats. Treu punts amb **−** abans de donar-los a una altra partida amb **+**. Toca el nom d’una partida per marcar-la com a prioritària. Ha de tenir almenys 2 punts. Pots adquirir 2 punts addicionals per 4 crèdits.

Arrossega l’hemicicle en 3D per girar-lo o canvia entre tres vistes. Toca els escons o **Esmenes** per consultar les prioritats dels grups. Una esmena dona 3 punts de negociació amb el grup i costa 1 crèdit en votar. Pots acceptar-ne dues. Calen 68 vots favorables entre els 135 diputats.

- Durant la campanya tens un assaig amb la projecció del moment. Si l’aproves, sumes 2 punts de campanya, un dossier si encara hi ha lloc i una promesa sobre la prioritat. Respectar-la al primer pressupost et dona 6 de confiança. Trencar-la o avançar les eleccions amb la promesa pendent en resta 7.
- Durant la legislatura la votació consumeix una acció. Si s’aprova, tens 6 dies per fer el projecte de l’acta i obtenir 3 crèdits i 4 de prestigi addicionals. El balanç aplica els efectes del repartiment. Si no passa, perds 2 de confiança i pots tornar a votar al cap de 3 dies.
- També pots impulsar un pressupost alternatiu des de l’oposició. Obtenir la majoria et dona 4 de pressió. Si cau la proposta, en guanyes 2. Amb representació, 8 de pressió i una acció pots intentar una moció de censura.

## Tria l’escenari

| Escenari | Inici de la partida |
|---|---|
| De la plaça al Parlament | Candidatura amb 12 crèdits i 42 dies per buscar el govern |
| Govern a l’ombra | Oposició. Busca una majoria o prepara una moció de censura |
| La Generalitat | Majoria pròpia. Negocia amb Madrid, convoca una consulta o canvia el règim |
| La república | Estat reconegut. Recluta unitats, obre fronts o negocia una federació |
| Maletes a Brussel·les | Exili. Guanya suport exterior i negocia les condicions per tornar |
| Sense límits | Govern amb estat, flota, programa espacial i 9.999 crèdits |

**Per provar la política**, comença amb La Generalitat. Obre Gabinet i nomena un coordinador. A País, tria la taula amb Madrid. Proposa un acord, mira quina força tens i decideix quina contrapartida estàs disposat a acceptar. Pots fer-ho sense entrar en conflicte armat. Per provar l’exili tria Maletes a Brussel·les.

**Per provar les unitats**, tria La república. A Forces, selecciona una unitat. Tria una regió com a destí i comprova les etapes, la força i les defenses. Una ala aèria de suport pot marcar la diferència a la muntanya. Si controles zones i tens 15 punts, obre Fronts per pactar la seva incorporació. També pots pactar l’alto el foc.

**Per provar les visites**, toca una comarca i obre Visita 3D. Al Quadern hi ha totes les destinacions. Gira la maqueta, visita la zona i tria una resposta. Quatre dies més tard en sabràs el resultat. Pots fer una visita des de la campanya.

## Controls

Arrossega el mapa per moure’l, amplia amb dos dits o la roda i toca una regió per seleccionar-la. A l’ordinador, prem espai per aturar o reprendre el temps i 1–5 per seleccionar el ritme. Inici centra el mapa.

| Tecla | Acció al mapa |
|---|---|
| F1 | Què puc fer? |
| F5 | Partides |
| F6 | Desament ràpid |
| P | Ple de pressupostos |
| G | Gira |
| L | Ràdio i enquesta de llengua |
| C | Capes |

Durant l’escrutini, **Espai** el posa en pausa, les fletxes canvien la tanda i **Retorn** obre el Parlament.

## Atles electoral

Toca **Arxiu electoral → Altres països** o **Atles mundial → Històric de vot**. Consulta Espanya, França, Itàlia i Andorra per territori. A les europees hi ha 193 taules estatals. A la sèrie mundial pots tocar les barres per consultar anys diferents i veure al mapa el darrer percentatge disponible de la força més votada. La data varia segons el país. Les classificacions mundials per vot i per escons són independents.

### Enquesta d’usos lingüístics

A **Llengua → Enquesta** pots alternar entre milers de persones i percentatges, consultar la [llengua habitual a Catalunya](https://www.idescat.cat/pub/?id=eulp&n=3202) del 2008 al 2023 i comparar el 2018 i el 2023 a les 16 zones de la mostra. Consulta les taules de [llengua habitual per estrats](https://www.idescat.cat/pub/?id=eulp&n=21431) i [usos per àmbits](https://www.idescat.cat/pub/?id=eulp&n=21432). Les seleccions de respostes es refereixen a la població de 15 anys o més. Cada zona té una estimació pròpia i «s/d» indica una dada sense publicar, de fiabilitat baixa o no disponible.

Font de l’edició del 2023, Idescat i Departament de Política Lingüística, EULP. Percentatges aproximats d’elaboració pròpia sobre les xifres arrodonides de l’Idescat. Dins del joc trobaràs les fonts de les quatre edicions i les dates d’actualització. Les xifres de l’enquesta són de consulta. Els punts de català i els efectes sobre el suport són ficticis.

## Versions

A Windows, extreu el ZIP en una carpeta d’usuari amb permisos d’escriptura i obre Sobirania.exe. L’executable no té signatura Authenticode. A Android, instal·la l’APK i gira el dispositiu en horitzontal per jugar.

Des de la 0.2.0, el joc consulta aquest canal en obrir-se i descarrega la nova versió. Comprova la signatura del manifest i el resum SHA-256. A Windows s’aplica en sortir. A Android cal confirmar la instal·lació. Ho pots desactivar a **Versió**. Pot consumir dades mòbils. Si tens la 0.1.1, actualitza manualment sense desinstal·lar l’aplicació. La 0.1 de depuració té les dades separades.

Els desaments locals continuen disponibles quan actives el núvol. Abans d’actualitzar convé conservar una còpia. Obre les còpies amb la mateixa versió del joc o una de posterior compatible.

## Dades i llicències

Arxiu del Parlament de Catalunya, 1980–2024. [Idescat · vots](https://www.idescat.cat/pub/?id=elepc&n=6011&geo=com) i [dades generals](https://www.idescat.cat/pub/?id=elepc&n=389&geo=prov). Els escenaris, els pactes, les reaccions dels personatges i els resultats de la partida són ficticis. La projecció pondera la implantació territorial a partir de 2024 i reparteix els escons per circumscripció. El mapa mostra els límits actuals.

Visites urbanes amb dades © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). La base de dades derivada es pot descarregar a [Carrers de Sobirania · dades ODbL](https://github.com/alsolanes/sobirania-releases/releases/download/v0.10.0/Carrers-ODbL.zip), amb la llicència [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Cartografia adaptada de les [divisions administratives de l’ICGC](https://www.icgc.cat/ca/Geoinformacio-i-mapes/Dades-i-productes/Geoinformacio-cartografica/Divisions-administratives), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), [Natural Earth](https://www.naturalearthdata.com/) i [Mapzen](https://registry.opendata.aws/terrain-tiles/). Llicències dins del joc i al ZIP.

Consulta l’**Atles electoral** dins del joc o baixa les [taules i criteris de recompte](https://github.com/alsolanes/sobirania-releases/releases/download/v0.10.0/Atles-electoral.zip). Els vots territorials procedeixen de la [Junta Electoral Central](https://www.boe.es/buscar/doc.php?id=BOE-A-2023-18907), del [Govern d’Andorra](https://www.govern.ad/ca/w/les-eleccions-generals-donen-16-consellers-a-democrates-cc-aco-up-3-a-concordia-3-al-partit-socialdemocrata-progressistes-sdp-3-a-andorra-endavant-i-1-a-accio-1), del [Ministère de l’Intérieur](https://www.data.gouv.fr/datasets/donnees-des-elections-agregees) i del [Ministero dell’Interno](https://data.europa.eu/data/datasets/m_it-elezioni-politiche-2022?locale=it). Les [taules europees](https://results.elections.europa.eu/en/tools/download-datasheets/) són © European Union, 1979–2024 – Source: European Parliament. La sèrie mundial és una selecció de [V-Dem Country-Year v16](https://doi.org/10.23696/vdemds26), sota [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
