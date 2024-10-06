# Analysis

## To list

```
https://subastas.boe.es/reg/subastas_ava.php?campo[2]=SUBASTA.ESTADO.CODIGO&dato[2]=EJ&campo[3]=BIEN.TIPO&dato[3]=I&campo[8]=BIEN.COD_PROVINCIA&dato[8]=03&campo[17]=SUBASTA.FECHA_INICIO&dato[17][0]=&dato[17][1]=&page_hits=40&sort_field[0]=SUBASTA.FECHA_FIN&sort_order[0]=desc&accion=Buscar
```

so it is pretty easy to compose URLs for houses or vehicles, being

being
* campo[X]=FIELD_TYPE
* dato[X]=EJ

### Example - Inmuble in Alicante

```
https://subastas.boe.es/reg/subastas_ava.php?campo[2]=SUBASTA.ESTADO.CODIGO&dato[2]=EJ&campo[3]=BIEN.TIPO&dato[3]=I&campo[8]=BIEN.COD_PROVINCIA&dato[8]=03&campo[17]=SUBASTA.FECHA_INICIO&dato[17][0]=&dato[17][1]=&page_hits=40&sort_field[0]=SUBASTA.FECHA_FIN&sort_order[0]=desc&accion=Buscar
```

### Example - Inmuble - Vivienda in Alicante

```
https://subastas.boe.es/reg/subastas_ava.php?campo[2]=SUBASTA.ESTADO.CODIGO&dato[2]=EJ&campo[3]=BIEN.TIPO&dato[3]=I&dato[4]=501&campo[8]=BIEN.COD_PROVINCIA&dato[8]=03&campo[17]=SUBASTA.FECHA_INICIO&dato[17][0]=&dato[17][1]=&page_hits=40&sort_field[0]=SUBASTA.FECHA_FIN&sort_order[0]=desc&accion=Buscar
```

### Example - Vehículo - Turismo in Murcia

```
https://subastas.boe.es/reg/subastas_ava.php?campo[2]=SUBASTA.ESTADO.CODIGO&dato[2]=EJ&campo[3]=BIEN.TIPO&dato[3]=I&dato[4]=501&campo[8]=BIEN.COD_PROVINCIA&dato[8]=03&campo[17]=SUBASTA.FECHA_INICIO&dato[17][0]=&dato[17][1]=&page_hits=40&sort_field[0]=SUBASTA.FECHA_FIN&sort_order[0]=desc&accion=Buscar
```

## Field List

Let's list the revelants fields for the different list we want to get

* Estado de la subasta: **2** | SUBASTA.ESTADO.CODIGO | [EJ:on going, PU: next] | example -> `campo[2]=SUBASTA.ESTADO.CODIGO&dato[2]=EJ`
* Tipo del bien subastado: **3** | BIEN.TIPO | [I:Inmueble, V: vehicles] | -> example -> `campo[3]=BIEN.TIPO&dato[3]=I`
* Subtipo del bien subastado: **4** | sin campo/no field | [501:Vivienda, 9101: Turismo] | example -> `dato[4]=501`
* Provincia: **8** | BIEN.COD_PROVINCIA | [03: Alicante, 30: Murcia, 46: Valencia, 02: Albacete] | example -> campo[8]=BIEN.COD_PROVINCIA&dato[8]=03
* Fecha Inicio Subasta: **18** | SUBASTA.FECHA_INICIO | dato[18][0] `dd/mm/yyyy` - dato[18][1] `dd/mm/yyyy` | -> example -> `campo[18]=SUBASTA.FECHA_INICIO&dato[18][0]=23/10/2024&dato[18][1]=01/11/2024`
* Fecha Fin Subasta: **17** | SUBASTA.FECHA_FIN | dato[17][0] `dd/mm/yyyy` - dato[17][1] `dd/mm/yyyy` | -> example -> `campo[18]=SUBASTA.FECHA_INICIO&dato[17][0]=23/10/2024&dato[17][1]=01/11/2024`

### Provincias

* 01 - Araba/Álava
* 02 - Albacete
* 03 - Alicante/Alacant
* 04 - Almería
* 05 - Ávila
* 06 - Badajoz
* 07 - Illes Balears
* 08 - Barcelona
* 09 - Burgos
* 10 - Cáceres
* 11 - Cádiz
* 12 - Castellón/Castelló
* 13 - Ciudad Real
* 14 - Córdoba
* 15 - A Coruña
* 16 - Cuenca
* 17 - Girona
* 18 - Granada
* 19 - Guadalajara
* 20 - Gipuzkoa
* 21 - Huelva
* 22 - Huesca
* 23 - Jaén
* 24 - León
* 25 - Lleida
* 26 - La Rioja
* 27 - Lugo
* 28 - Madrid
* 29 - Málaga
* 30 - Murcia
* 31 - Navarra
* 32 - Ourense
* 33 - Asturias
* 34 - Palencia
* 35 - Las Palmas
* 36 - Pontevedra
* 37 - Salamanca
* 38 - Santa Cruz de Tenerife
* 39 - Cantabria
* 40 - Segovia
* 41 - Sevilla
* 42 - Soria
* 43 - Tarragona
* 44 - Teruel
* 45 - Toledo
* 46 - Valencia/València
* 47 - Valladolid
* 48 - Bizkaia
* 49 - Zamora
* 50 - Zaragoza
* 51 - Ceuta
* 52 - Melilla
* 00 - No consta