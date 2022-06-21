Muestra un mapa con un buscador de puntos singulares, lugares de interés, servicios, edificios de la junta, monumentos, etc. Al buscar un lugar te lleva a ese punto concreto haciendo zoom y mostrando su información.

![search](https://raw.githubusercontent.com/wiki/sigcorporativo-ja/app-mapea-templates/images/search-map.png)

En el html del search-map se crea el buscador en el header
``` javascript  
<ion-header>
  <ion-toolbar color="tertiary">
    <ion-title>Search Map</ion-title>
    <ion-buttons slot="start"> </ion-buttons>
  </ion-toolbar>
  <ion-toolbar>
    <ion-searchbar placeholder="Busca"></ion-searchbar>
  </ion-toolbar>
</ion-header>
```

En el index.js creado para esta pantalla hay que crear una función para buscar los elementos deseados (“_getData”) y otra para que al seleccionar lo buscado te lleve a sus coordenadas (“_showElement”)
``` javascript  
_getData(search) {
    this._items.innerHTML = ''
    fetch(SEARCH_API + search)
      .then(data => data.json())
      .then(res => {
        this._jsonRes = JSON.parse(res.content).response
        this._jsonRes.docs.forEach(element => {
          const ionItemElem = document.createElement('ion-item') //create the item element
          ionItemElem.button = true //visually as a button
          // create child elements
          ionItemElem.innerHTML = `
            <ion-label>${
              element.nombre ? element.nombre : element.tipo
            }</ion-label>
            <ion-note slot="end">${element.municipio} (${
            element.provincia
          })</ion-note>
          `
          //manage click
          ionItemElem.addEventListener('click', () =>
            this._showElement(element)
          )
          this._items.append(ionItemElem) //append to item list
        })
      })
  }

  _showElement(element) {
    this._showList(false)
    const parser = new jsts.io.WKTReader()
    const pointCoords = parser.read(element.geom).getCoordinate()
    this.mMap
      .setCenter({
        x: pointCoords.x,
        y: pointCoords.y,
        draw: true,
      })
      .setZoom(11)
  }

```

En el connectedCallback se llama a estas nuevas funciones.
``` javascript  
this._searchbar.addEventListener('ionChange', event => {
      const search = event.detail.value
      if (search != '') {
        this._getData(search)
        this._showList(true)
      } else {
        this._showList(false)
      }
})
```
