En primer lugar tenemos un menú básico que por defecto se despliega de izquierda a derecha. Se muestran los elementos home, map, category map, search map, about y tabs map.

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