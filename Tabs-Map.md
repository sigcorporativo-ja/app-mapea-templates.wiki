Muestra un mapa de Mapea con puntos de interés que al presionarles aparece su información. Justo debajo se ven dos pestañas, una es “Mapa” que es en la que nos encontramos y la otra es “información” que muestra una lista de puntos de interés que se corresponden a los anteriormente mencionados. Si presionamos alguno de esos puntos de la lista nos llevará de nuevo a “Mapa” justo en el punto dónde se encuentra el seleccionado, haciendo zoom y mostrando la información de ese punto.

![tabsmap](https://raw.githubusercontent.com/wiki/sigcorporativo-ja/app-mapea-templates/images/tabs-map-mapa.png)
![tabsinfo](https://raw.githubusercontent.com/wiki/sigcorporativo-ja/app-mapea-templates/images/tabs-map-informacion.png)

En el html de principal (index) de la sección tabs se crea el tab-map en el que se muestra el mapa y tab-information en el que se muestra una lista
``` javascript 
<ion-tabs>
    
    <ion-tab tab="tab-map" component="tab-map"></ion-tab>
    <ion-tab tab="tab-information" component="tab-information"></ion-tab>

    <ion-tab-bar slot="bottom">
      <ion-tab-button tab="tab-map" selected="true">
        <ion-icon name="map"></ion-icon>
        <ion-label>Mapa</ion-label>
      </ion-tab-button>

      <ion-tab-button tab="tab-information">
        <ion-icon name="information"></ion-icon>
        <ion-label>Información</ion-label>
        <ion-nav-view name="tab-information"></ion-nav-view>
      </ion-tab-button>

    </ion-tab-bar>

</ion-tabs>  
```
