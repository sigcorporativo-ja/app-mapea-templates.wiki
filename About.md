Es un contenedor con una imagen y un texto. Este se puede deslizar de izquierda a derecha y aparecerá otro contenedor con otra imagen y texto. Se puede retroceder deslizando de nuevo en sentido contrario.

![about](/Users/teresarodriguezperez/Documents/app-mapea-templates.wiki/images/about1.png)
![about](/Users/teresarodriguezperez/Documents/app-mapea-templates.wiki/images/about2.png)

En el html del about
``` javascript   
<ion-slides>
  <ion-slide>
    <img src="./slide-1.png" />
    <h2>IDEAvisor</h2>
    <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Iure aut asperiores in neque minus excepturi maiores
      maxime necessitatibus, aliquid nulla perferendis itaque, laborum ipsam quia, a repudiandae debitis modi sit?</p>
  </ion-slide>

  <ion-slide>
    <img src="./slide-2.png" />
    <h2>Mapa Fosas</h2>
    <p>Lorem ipsum, dolor sit amet consectetur adipisicing elit. Neque in voluptatum dignissimos similique nulla a
      libero optio debitis possimus reprehenderit fuga, eos accusantium omnis numquam dolorem, voluptas modi. Unde,
      placeat.</p>
  </ion-slide>
</ion-slides>
```

En el connectedCallback se llama al html.
``` javascript   
this.innerHTML = html
```
