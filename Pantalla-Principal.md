La pantalla principal (home) consta de un componente card. El primer card muestra el componente básico sin datos, el segundo muestra un ejemplo de como quedaría introduciendo un mapa (Mapea), un subtitulo (“Monumento”), un título (“Plaza de toros de la Maestranza”) y una descripción (“Reprehenderit consectetur esse consectetur proident id culpa mollit laborum eiusmod in magna excepteur nulla.”).

![card](https://raw.githubusercontent.com/wiki/sigcorporativo-ja/app-mapea-templates/images/home.png)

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

Para introducir un nuevo elemento al menú hay que incorporar el siguiente código:
``` javascript 
<ion-card>
    <ion-card-header>
      <ion-card-subtitle>Subtítulo</ion-card-subtitle>
      <ion-card-title>Título</ion-card-title>
    </ion-card-header>

    <ion-card-content>
      Descripción
    </ion-card-content>
</ion-card>
``` 