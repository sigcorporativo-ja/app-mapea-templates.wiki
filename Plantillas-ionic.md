Plantillas web y móvil para incorporar Mapea. Las plantillas están realizadas para que cualquiera que coja el código lo pueda adaptar a sus necesidades teniendo ya una buena base y pudiendo incorporar el frontend framework que desee (Angular, React, Vue, etc).

En primer lugar tenemos un menú básico que por defecto se despliega de izquierda a derecha. 

``` javascript 
<ion-menu side="start" menu-id="main-menu">
    <ion-header>
      <ion-toolbar>
        <ion-title>Menu</ion-title>
      </ion-toolbar>
    </ion-header>
    <ion-content>
      <ion-list>
        <ion-menu-toggle>
            <ion-item href="/">
                <ion-icon name="home" slot="start"></ion-icon>
                <ion-label>Home</ion-label>
            </ion-item>
	<ion-item href="map">
              <ion-icon name="map" slot="start"></ion-icon>
              <ion-label>Map</ion-label>
            </ion-item>
            <ion-item href="category-map">
              <ion-icon name="barcode" slot="start"></ion-icon>
              <ion-label>Category Map</ion-label>
            </ion-item>
            <ion-item href="search-map">
              <ion-icon name="search" slot="start"></ion-icon>
              <ion-label>Search Map</ion-label>
            </ion-item>
            <ion-item href="about">
              <ion-icon name="information-circle" slot="start"></ion-icon>
              <ion-label>About</ion-label>
            </ion-item>
            <ion-item href="/tabs/tab-map">
              <ion-icon name="ellipsis-horizontal-outline" slot="start"></ion-icon>
              <ion-label>Tabs Map</ion-label>
            </ion-item>
        </ion-menu-toggle>
      </ion-list>
    </ion-content>
</ion-menu>
```  


La pantalla principal (home) consta de un componente card. El primer card muestra el componente básico sin datos, el segundo muestra un ejemplo de como quedaría introduciendo un mapa (Mapea), un subtitulo (“Monumento”), un título (“Plaza de toros de la Maestranza”) y una descripción (“Reprehenderit consectetur esse consectetur proident id culpa mollit laborum eiusmod in magna excepteur nulla.”).
``` javascript 
<ion-card>
    <ion-card-header>
      <ion-card-subtitle>Card Subtitle</ion-card-subtitle>
      <ion-card-title>Card Title</ion-card-title>
    </ion-card-header>

    <ion-card-content>
      Keep close to Nature's heart... and break clear away, once in awhile,
      and climb a mountain or spend a week in the woods. Wash your spirit clean.
    </ion-card-content>
</ion-card>

<mapea-card id="mapHomeCard" mapid="home-map" center="[234518.685, 4141879.3865]" zoom="12" category="Monumento"
    title="Plaza de toros de la Maestranza"
    description="Reprehenderit consectetur <b>esse consectetur proident id</b> culpa mollit laborum eiusmod in magna excepteur nulla.">
</mapea-card>
```  
