Muestra un mapa de Mapea con un selector en modo acordeón, es decir que se pliega y despliega al pulsar la flecha. Al presionar en las imágenes del desplegable, cambia la capa WMS, es decir, la capa visible de Mapea. 

![accordion](https://raw.githubusercontent.com/wiki/sigcorporativo-ja/app-mapea-templates/images/acordeon.png)

``` javascript  
<ion-accordion-group id="contextAccordion">
    <ion-accordion>
    <ion-item slot="header">
        <ion-label>Capa</ion-label>
    </ion-item>
    <ion-list slot="content">
        <ion-item>
        <ion-label>Callejero</ion-label>
        <img src="https://www.ideandalucia.es/visor/leyendas/ortofoto2016_color.png" id="cdau" >
        </ion-item>
        <ion-item>
        <ion-label>Satélite</ion-label>
        <img src="https://www.ideandalucia.es/visor/leyendas/cdau_base.png" id="satelite">
        </ion-item>
    </ion-list>
    </ion-accordion>
</ion-accordion-group> 
```
Para crear otro item hay que crear un "ion-item" dentro de la lista.
``` javascript  
<ion-item>
  <ion-label>Nombre_que_aparecerá_en_la_lista</ion-label>
  <img src="Capa_para_seleccionar" id="id_item" >
</ion-item>
```