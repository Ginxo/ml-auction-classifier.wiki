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
* Provincia: **8** | BIEN.COD_PROVINCIA | [03: Alicante, 30: Murcia, 46: Valencia, 02: Albacete, empty: all, see [Provincias](/Ginxo/ml-auction-classifier/wiki/Provincias)] | example -> campo[8]=BIEN.COD_PROVINCIA&dato[8]=03
* Fecha Inicio Subasta: **18** | SUBASTA.FECHA_INICIO | dato[18][0] `yyyy-mm-dd` - dato[18][1] `yyyy-mm-dd` | -> example ->  `campo[18]=SUBASTA.FECHA_INICIO&dato[18][0]=2024-10-23&dato[18][1]=2024-10-24`
* Fecha Fin Subasta: **17** | SUBASTA.FECHA_FIN | dato[17][0] `yyyy-mm-dd` - dato[17][1] `yyyy-mm-dd` | -> example -> `campo[17]=SUBASTA.FECHA_FIN&dato[17][0]=2024-10-23&dato[17][1]=2024-10-24`

## To read info

### type of views
* (Sin lotes) Información general/Auditoría gestora/Bienes/Relacionados/Pujas
  * Info in main tab
* (Con lotes) Información general/Auditoría gestora/Lotes/Relacionados/Pujas
  * Info in each row from "Lotes" tab


## Expected output
* Value
* Claimed value
* Auction range amount
* Deposit Amount
* Address
* Estimated value for the address
* Estimated rent for the address
* Renting revenue per month/year
* Sale revenue
* Calification (A++,A+, A, B, C, D)
