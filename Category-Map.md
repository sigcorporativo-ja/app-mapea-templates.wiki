Muestra un mapa de Mapea con un botón que al presionarlo aparecen los 3 iconos que hay en el mapa (transporte, cafetería y tienda). Al seleccionar o deseleccionar en el desplegable cualquier icono, hace que aparezcan o desaparezcan los iconos seleccionados en el mapa.

![category](https://raw.githubusercontent.com/wiki/sigcorporativo-ja/app-mapea-templates/images/category-map.png)

En el html del category-map 
``` javascript  
 <ion-fab horizontal="start" vertical="bottom" slot="fixed">
    <ion-fab-button color="dark">
      <ion-icon name="caret-up"></ion-icon>
    </ion-fab-button>
    <ion-fab-list side="top">
      <ion-fab-button color="dark" id="bar">
        <ion-icon name="cafe"></ion-icon>
      </ion-fab-button>
      <ion-fab-button color="dark" id="shop">
        <ion-icon name="basket"></ion-icon>
      </ion-fab-button>
      <ion-fab-button color="dark" id="bus">
        <ion-icon name="bus"></ion-icon>
      </ion-fab-button>
    </ion-fab-list>
 </ion-fab>
```

Para crear una categoría nueva hay que introducir un nuevo “fab” dentro del “ion-fab-list”.
``` javascript  
 <ion-fab-button color="Color" id="id_name">
     <ion-icon name="nombre_del_icono"></ion-icon>
 </ion-fab-button>
```

En el index.js creado para esta pantalla hay que crear una función para realizar la acción cada vez que pulsemos los iconos.
``` javascript  
_toggleCategory(btn, category) {
    btn.addEventListener('click', (evt) => {
      const icon = btn.querySelector('ion-icon')
      if (icon.name.indexOf('-outline') != -1) {
        //active
        btn.color = 'dark'
        icon.name = icon.name.replace('-outline', '')
        filters.push(M.filter.EQUAL('type', category))
      } else {
        //deactive
        filters = filters.filter((f) => f.toCQL() != `type='${category}'`)
        btn.color = 'light'
        icon.name += '-outline'
      }
      lyData.setFilter(M.filter.OR(filters))
    })
}
```

En el connectedCallback se llama a esta nueva función.
``` javascript  
this._toggleCategory(this.querySelector('#bus'), 'bus') 
this._toggleCategory(this.querySelector('#shop'), 'shop')
this._toggleCategory(this.querySelector('#bar'), 'bar')
```

Para llamar la nueva categoría hay que introducir el siguiente código:
``` javascript  
this._toggleCategory(this.querySelector('#id_name), 'nombre_del_icono') 
```

