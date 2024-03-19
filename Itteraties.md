# Vindt hier alle gewerkte dagen 

***

## Dag 1: 18-3-2024
**Belangrijke punten die ik vandaag gedaan heb**
* Ik heb de eerste interacties gedesigned en een uitgebreide UML map gemaakt

[Bekijk hier](https://github.com/TomDeeterink1/the-web-is-for-everyone-interactive-functionality/wiki/2.-Ontwerpen#uitwerking-van-favorieten-functie)

* Ik heb vandaag mijn project en code. over gekopieerd.\

[Bekijk hier](https://github.com/TomDeeterink1/the-web-is-for-everyone-interactive-functionality)
* Ook ben ik vandaag begonnen aan mijn wiki.

## Dag 2: 19-3-2024
**Belangrijke punten die ik vandaag gedaan heb**

Vandaag heb ik me voornamelijk bezig gehouden met het maken van een favorieten carousel voor diverse items.
Dit heb ik gedaan door een form te maken met een action die de huidig url meegeeft aan de post. De input hiervan staat op hidden omdat dit dynamisch bepaald is in mijn code.


Ook heb ik ervoor gezorgd dat deze data wordt opgehaald in de post route met een extra fetch json, hierna worden de items correct ingeladen in de carousel.

_EJS code alleen de form, [de carousel kan je hier vinden ](https://github.com/TomDeeterink1/server-side-rendering-server-side-website/wiki/3.-Bouwen#carousel-component)._

```ejs
  <form action="/detail/<%= items.id %>" method="POST">
                    <input type="hidden" name="carousel" value="<%= items.id %>">
                    <button type="submit">Toevoegen aan mijn lijst</button>
                </form>

```

_hier de server code voor het posten van de juiste data_

```js


const favorieten = [];

// GET route for a detail page with a request parameter id
app.get('/detail/:id', function (request, response) {
    // Use the request parameter id to fetch the data from the API
    fetchJson(`https://fdnd-agency.directus.app/items/oba_item/${request.params.id}`)
        .then((items) => {
            response.render('detail', { items: items.data, favorieten: favorieten });
        })
});

// POST route 
app.post('/detail/:id', function (request, response) {
    // Push het huidige item door naar de favorieten array
    // uiteraard moet er is gefetched worden vanuit de api, zodat er de juist data gepost kan worden
    fetchJson(`https://fdnd-agency.directus.app/items/oba_item/${request.params.id}`)
        .then((item) => {
          // favorieten is in dit geval inrelevant, de item data is wel belangrijk
            favorieten.push(item.data);
            // Redirect back to the detail page
            response.redirect(303, '/detail/' + request.params.id);
        })
});


```