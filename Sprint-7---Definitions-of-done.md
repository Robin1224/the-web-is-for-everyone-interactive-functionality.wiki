⚠️ Deze wiki pagina gaat over sprint 7 - connect-your-tribe-squad-page, NIET the-web-is-for-everyone-interactive-functionality. <br />
⚠️ Repo sprint 7: https://github.com/Robin1224/Squadpage-FDND

***
# 📝 Definitions of done

## ✅ Je hebt een squad page ontworpen en gemaakt met Node en de WHOIS API

Al heb ik helaas niet de tijd gehad om een eigen squad page te ontwerpen aan het begin van de sprint, heb ik wel met mijn groepje een gezamenlijke squad page gemaakt in Node, wat bijvoorbeeld te zien is in deze code:

```node
// Maakt een route voor de index, get = informate die je terugkrijgt vanuit de database
app.get('/', (request, response) => { // Dit zorg ervoor dat je de informatie ontvangt. Je vraagt en krijgteen antwoord terug
  console.log(request.query.squad) // test met de onderstaande slug squad-a-2022

  let slug = request.query.squad || 'squad-a-2022' // Deze squad is standaard zichtbaar bij een request
  let orderBy = request.query.orderBy || 'name' // Voor als je wilt sorteren op naam ipv op squad
  let squadUrl = url + slug + '?orderBy=' + orderBy + '&direction=ASC' // bovenstaande url regel 4 + slug + orderby + volgorde voor naar achter

  fetchJson(squadUrl).then((data) => { // bij gebruik url -> zie je data -> vervolgens response met de index +  data
    response.render('index', data)
  })

})
```
___

## ✅ Je squad page is online gepubliceerd

Onze squad page is gepubliceerd op cyclic, en is te vinden op:
[long-slug-loafers.cyclic.app/](https://long-slug-loafers.cyclic.app/)
___

## ❎ Je hebt gewerkt volgens de verschillende fases van de development-lifecycle en je hebt je proces bijgehouden in de Wiki

Omdat ik best veel lessen heb moeten missen tijdens deze sprint -- vooral in het begin -- heb ik niet de kans gehad om alle fases van de development lifecycle langs te gaan. Tegen de tijd dat ik weer regelmatig aanwezig kon zijn en goed kon meewerken, waren de eerste paar fases van de development lifecycle eigenlijk al voorbij, en was het tijd om als groep te werken aan een al bestaand design, wat dus betekende dat vooral de design fases van de DLC niet echt meer nodig waren om uit te voeren.
___

## ✅ Je hebt comments in je Node-code waarmee de code is uitgelegd

In onze Node code staan eigenlijk overal wel comments die de code stap voor stap uitleggen. Dit is te zien in bijvoorbeeld dit stuk code uit onze Node entry file:

```node
app.set('view engine', 'ejs') // verwijst naar de html code
app.set('views', './views') // verwijst naar de footer, header en de index
app.use(express.static('public')) // verwijst naar alle zichtbare onderdelen in de public map

// Maakt een route voor de index, get = informatie die je terugkrijgt vanuit de database
app.get('/', (request, response) => { // Dit zorg ervoor dat je de informatie ontvangt. Je vraagt en krijgt een antwoord terug
  console.log(request.query.squad) // test met de onderstaande slug squad-a-2022
```
___

## ✅ Je hebt comments in de EJS bestanden waarmee een loop of andere Control Flow is uitgelegd

In onze EJS bestanden hebben we ook comments gebruikt, onder anderen om een loop uit te leggen, wat bijvoorbeeld te zien is in deze code uit index.ejs:

```node
<!-- Onderstaande regel geeft aan dat voor elke member van de squad de  class .card van toepassing is  -->
        <% squad.members.forEach(member=> { %>
          <div class="card">
            <!-- Op het kaartje wordt bij onderstaande url + de ingevulde GithubHandle de avatar laten zien die in Whois is ingevuld.   -->
            <a href="<%= " https://github.com/" + member.gitHubHandle %>" target="_blank">
              <!-- Als de avatar is ingesteld wordt onderstaande  avatar + naam van member laten zien -->
              <% if (member.avatar) { %>
                <img src="<%= member.avatar %>" alt="De avatar van <%= member.name %>" />
                <!-- Als de avatar niet is ingesteld wordt onderstaande placeholder laten zien -->
                <% }else{ %>
                  <img src="/img/placeholder.jpeg" alt="Placeholder avatar" />
                  <% } %>
                    <h2 class="name__card">
                      <%= member.name %>
                        <!-- <%= member.prefix %> -->
                        <%= member.surname %>
                          <!-- <img class="git-logo" src="https://upload.wikimedia.org/wikipedia/commons/thumb/e/eb/Ei-sc-github.svg/768px-Ei-sc-github.svg.png"> -->
                    </h2>
```
___

## ✅ Je hebt in de Readme bij 'Kenmerken' uitgelegd wat Node is, wat Express is en wat EJS doet

In onze readme staat het volgende, wat Node, Express en EJS uitlegt:

> - Kenmerken

> Dit project is gemaakt met Node, Express, EJS.
> Wat is Node: Node.js is een software platform waarmee ontwikkelaars JavaScript kunnen gebruiken om applicaties te bouwen die op de computer kunnen draaien, net zoals in een webbrowser. Het biedt veel handige functies en is populair vanwege de snelle en efficiënte manier waarop het met data kan omgaan.

> Wat is Express: Express is een framework voor Node.js waarmee ontwikkelaars gemakkelijk web-applicaties en API's kunnen bouwen. Het biedt veel handige tools en functies om het proces te versnellen en te vereenvoudigen, en kan worden aangepast aan de behoeften van elk project. Express is erg populair en wordt veel gebruikt in de ontwikkeling van webtoepassingen en server-side applicaties.

> Wat is EJS: EJS is een sjabloontaal waarmee ontwikkelaars dynamische HTML-pagina's kunnen maken in Node.js-applicaties. Het wordt gebruikt om variabelen, conditionele logica en herbruikbare componenten in HTML-pagina's in te voegen, waardoor het bouwen van webpagina's eenvoudiger en efficiënter wordt.
