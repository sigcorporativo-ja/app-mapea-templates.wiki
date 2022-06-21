En la pantalla de Map se muestra un mapa con un buscador tipo selector. Al pulsar este buscador, se mostrará una pequeña ventana con las provincias que puede seleccionar. Si presiona "Cancelar" no buscará nada y se cerrará esa ventana, si presiona "Aceptar" tras seleccionar alguna provincia, te lleva en el mapa realizando zoom al centro de la provincia seleccionada.

![map](https://raw.githubusercontent.com/wiki/sigcorporativo-ja/app-mapea-templates/images/map.png)

``` javascript 
// el id corresponde al id del buscador, el placeholder es un título que aparece antes de seleccionar. El value en este caso son las coordenadas para que al seleccionar "Sevilla" te lleve a esas coordenadas correspondientes al centro de esta provincia
<ion-select id="selectProv" placeholder="Selecciona una provincia" cancel-text="Cancelar" ok-text="Aceptar">
  <ion-select-option value="236403,4143685">Sevilla</ion-select-option>
  <ion-select-option value="212861,4047064">Cádiz</ion-select-option>
  <ion-select-option value="150572,4132895">Huelva</ion-select-option>
  <ion-select-option value="343815,4196655">Córdoba</ion-select-option>
  <ion-select-option value="370300,4065211">Málaga</ion-select-option>
  <ion-select-option value="447303,4115729">Granada</ion-select-option>
  <ion-select-option value="431608,4182922">Jaén</ion-select-option>
  <ion-select-option value="551281,4079925">Almería</ion-select-option>
</ion-select>
```  
Para crear un selector nuevo hay que introducir en el map.html creado para esta pantalla.
``` javascript 
<ion-select id="id" placeholder="texto" cancel-text="Cancelar" ok-text="Aceptar">
  <ion-select-option value="valor para la acción">Nombre que aparece para seleccionar</ion-select-option>
</ion-select>
``` 

En el map.js creado para esta pantalla hay que crear un connectedCallback para que el buscador creado en el html funcione.
``` javascript 
connectedCallback() {
    this.innerHTML = html
    this._selectProv = this.querySelector('#selectProv')

    this._selectProv.addEventListener('ionChange', evt => {
      this.mMap.setCenter(evt.detail.value).setZoom(ZOOM_PROV)
    })

    this.mMap = new M.map({
      container: 'map',
      controls: ['scale'],
    })
    this.olMap = this.mMap.getMapImpl()
    this.sizeObserver.observe(this)
}
``` 