# Sobirania

Joc d’estratègia política en català per a Windows i Android. Funda un partit, recorre les comarques i mira fins on arriben els teus suports al Parlament.

## Descarrega la versió de proves 0.8.0

[Windows x64 · ZIP](https://github.com/alsolanes/sobirania-releases/releases/download/v0.8.0/Sobirania-Windows.zip) · [Android · APK](https://github.com/alsolanes/sobirania-releases/releases/download/v0.8.0/Sobirania.apk) · [Canvis i requisits](https://github.com/alsolanes/sobirania-releases/releases/tag/v0.8.0)

[Guia il·lustrada del joc](docs/0.8.0/GUIA.md) · [Com guardar i recuperar una partida](docs/0.8.0/GUIA.md#desa-una-partida-i-torna-a-una-decisió) · [Com guanyar crèdits](docs/0.8.0/GUIA.md#necessites-crèdits)

**El ple** et permet negociar un pressupost amb els grups del Parlament. Toca els escons o prem **P**. Reparteix els punts, pacta dues esmenes si et calen i busca els 68 vots. Si ets en campanya, pots fer un assaig que et compromet de cara a la legislatura.

![Els escons, les esmenes i la majoria al ple de Sobirania](docs/0.8.0/esmenes.png)

## Instal·lació

- A **Windows**, extreu el ZIP en una carpeta d’usuari i executa Sobirania.exe. L’executable no té signatura Authenticode.
- A **Android**, obre l’APK i confirma la instal·lació. Es juga en horitzontal.
- Les versions 0.1.x s’han d’actualitzar manualment. Des de la 0.2.0, el joc consulta aquest canal en obrir-se i descarrega l’actualització quan està disponible. En comprova la signatura del manifest i el resum SHA-256. A Windows s’aplica quan surts del joc. A Android cal confirmar la instal·lació. Pots desactivar la comprovació a **Versió**. Pot consumir dades mòbils.

## Primera partida

1. Crea la candidatura o tria una de les vuit forces que van obtenir representació al Parlament el 2024. Al **Taller** crea el retrat i el cartell, tria una trajectòria i determina el programa. Tria **Amb guia** per fer el primer míting. Pots tornar a la guia amb **Què puc fer?** o **F1**.
2. Toca el saldo daurat per veure els moviments i la pròxima entrada. Envia la militància al mercat per guanyar tres crèdits o obre una seu per tenir ingressos regulars.
3. A **Agenda → Casals a l’exterior** pots muntar una fira de franc i guanyar set crèdits. Toca cada proposta per saber quins suports pots obtenir. Hi ha dues reunions i un imprevist.
4. Obre l’**Agenda** i prem **Avança** per saltar a la pròxima cita. El dia 42 busca una majoria de 68 escons. Si passes a l’oposició pots presentar iniciatives i disputar el govern amb una moció de censura.

![Mapa de campanya amb el saldo, la data d’ingrés i la primera missió](docs/0.8.0/mapa.png)

## Partides

Prem **Desa** o **F5** per guardar la partida en una de les vuit ranures manuals. Les tres últimes campanyes es desen automàticament. Recupera-les amb **Partides** a la portada. Les **Còpies anteriors** permeten tornar a l’estat anterior d’una ranura. Toca el nom d’una partida per obrir la fitxa. Pots canviar el títol, fer una còpia amb **Duplica** i, en ranures manuals, triar **Protecció → Sí → Aplica** per evitar sobreescriptures.

Amb **F6** o **Partides → Fites → Desament ràpid** guardes un moment de joc per provar camins diferents. Es conserven les últimes 24 fites i desaments ràpids del dispositiu. Per alliberar una ranura, entra a la fitxa i tria **Arxiva → Arxiva i allibera**. Pots tornar-hi amb **Partides → Arxivades**.

Els desaments són locals. Per passar una partida de Windows a Android o a l’inrevés, obre **Partides → Trasllada**, desa una còpia .txt o copia el codi complet i importa’l a l’altre dispositiu. Conserva el fitxer en privat perquè conté el diari de la partida.

## Dades i llicències

L’arxiu de llengua inclou dades de l’EULP de l’Idescat i els organismes de política lingüística. [Catalunya](https://www.idescat.cat/pub/?id=eulp&n=3202), [estrats](https://www.idescat.cat/pub/?id=eulp&n=21431) i [usos per àmbits](https://www.idescat.cat/pub/?id=eulp&n=21432). Percentatges aproximats d’elaboració pròpia sobre xifres arrodonides. Els efectes polítics són ficticis.

Les decisions, els pactes i els resultats simulats són ficticis. L’arxiu electoral mostra els històrics d’[Idescat](https://www.idescat.cat/pub/?id=elepc&n=6011&geo=com). Consulta els crèdits al joc. Les [versions anteriors](https://github.com/alsolanes/sobirania-releases/releases) es conserven per a proves.

Visites urbanes amb dades © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). La base de dades derivada es pot descarregar a [Carrers de Sobirania · dades ODbL](https://github.com/alsolanes/sobirania-releases/releases/download/v0.8.0/Carrers-ODbL.zip), amb la llicència [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Cartografia adaptada de les [divisions administratives de l’ICGC](https://www.icgc.cat/ca/Geoinformacio-i-mapes/Dades-i-productes/Geoinformacio-cartografica/Divisions-administratives), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), [Natural Earth](https://www.naturalearthdata.com/) i [Mapzen](https://registry.opendata.aws/terrain-tiles/). Llicències dins del joc i al ZIP.

Consulta l’**Atles electoral** dins del joc o baixa les [taules i criteris de recompte](https://github.com/alsolanes/sobirania-releases/releases/download/v0.8.0/Atles-electoral.zip). Els vots territorials procedeixen de la [Junta Electoral Central](https://www.boe.es/buscar/doc.php?id=BOE-A-2023-18907), del [Govern d’Andorra](https://www.govern.ad/ca/w/les-eleccions-generals-donen-16-consellers-a-democrates-cc-aco-up-3-a-concordia-3-al-partit-socialdemocrata-progressistes-sdp-3-a-andorra-endavant-i-1-a-accio-1), del [Ministère de l’Intérieur](https://www.data.gouv.fr/datasets/donnees-des-elections-agregees) i del [Ministero dell’Interno](https://data.europa.eu/data/datasets/m_it-elezioni-politiche-2022?locale=it). Les [taules europees](https://results.elections.europa.eu/en/tools/download-datasheets/) són © European Union, 1979–2024 – Source: European Parliament. La sèrie mundial és una selecció de [V-Dem Country-Year v16](https://doi.org/10.23696/vdemds26), sota [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

Aquest repositori conté descàrregues, documentació i el manifest d’actualització. Els fitxers automàtics de GitHub anomenats *Source code* no inclouen el joc.
