Welcome to the South_America_NextStrain wiki!

### Análisis de muestras de Sudamérica
Obtener las muestras de GISAID, al 22 de julio son 1139.
Se deben descargar dos archivos, las secuencias en formato ``fasta`` y la metadata en formato ``tsv``.
Los archivos están aquí
https://drive.google.com/drive/folders/1qo5HH6p9ysL0ffzl2j6bqJvNMhc78Gan?usp=sharing

La metadata original tiene estos headers de las columnas 
``Virus name	Accession ID	Collection date	Location	Host	Additional location information	Gender	Patient age	Patient status	Passage	Specimen	Additional host information	Lineage	Clade
`` 

Se debe crear tres columnas más después de  ``location`` para añadir ``country`` ``city`` y ``town`` (que correspondería a distrito, aunque esta información no está para todos).
![image](https://user-images.githubusercontent.com/65085733/88181058-e8b6b180-cbf3-11ea-98a5-9d4a8dcac495.png)

Si jugamos con los filtros, veremos que hay información para 8 países. No para Paraguay ni Bolivia. Para el caso de las ciudades comenzamos a ver problemas en la data, por ejempo Sao Paulo y S£o Paulo. también hay problemas con ciudades con tilde, Ceará, Goiás, Maranhao. Finalmente hay Buenos Aires y Ciudad Autónoma de Buenos Aires. Es bueno tener esto presente por si tenemos algún error más adelante.

También en la columna date definir el estilo de fecha como YYYY-MM-DD (Año-Mes-Día).

El archivo ``tsv`` debe tener estos headers ``strain	accession	date	location	country	city	town	host	gender	age	status	passage	specimen	additional_info	lineage	clade
``

Luego, debemos usar la terminal para poder eliminar ciertas características de los nombres. En particular borraremos información redundante como hCoV-19 y estandarizamos que los nombres de las secuencias coincidan en el fasta y en el tsv.
```
#Elminar todo lo que se encuentre después de la barra pipe "|" en los nombres de las secuencias
cat gisaid_hcov-19_2020_07_22_02.fasta | sed -r 's/\|.*//g' > sequences.fasta 

#Eliminar hCoV-19 de los nombres de las secuencias
sed -i 's/hCoV-19\///g' sequences.fasta 

#Modificar el tsv
sed 's/hCoV-19\///g' gisaid_hcov-19_2020_07_22_02.tsv > metadata.tsv
```
### Configurar directorio de entrada
Se deben crear tres carpetas
```
mkdir config
mkdir data
mkdir results
```
La metadata y las secuencias van a ``data``, ``config`` debe tener el genoma de referencia ``coronavirus.gb`` y además se deben crear dos archivos. Los puedes encontrar en el link de arriba.
```
#colors.tsv
country	Argentina	#8C3ED1
country	Brazil	#30A0F5
country	Chile	#1EF361
country	Colombia	#ECFE0C
country	Ecuador	#FFAD65
country	Peru	#C8331B
country	Venezuela	#FD63B0
country	Uruguay	#5EDFDB

#lat_longs.tsv
country	Argentina	-38.4161	-63.6167
country	Brazil	-14.235	-51.9253
country	Chile	-35.675147	-71.542969
country	Colombia	4.5709	-74.297333
country	Ecuador	-1.8312	-78.1834
country	Peru	-9.189967	-75.015152
country	Uruguay	-32.522779	-55.765835
country	Venezuela	6.42375	-66.58973

``` 
Estoy usando la paleta de colores rainbow
https://www.schemecolor.com/actual-unicorn.php
https://www.schemecolor.com/china-rainbow-mountains.php

### Filtrar las secuencias por país
```
augur filter   --sequences data/sequences.fasta   --metadata data/metadata.tsv   --output results/filtered.fasta   --group-by country year month 
```
### Alinear las secuencias
```
augur align   --sequences results/filtered.fasta   --reference-sequence config/coronavirus.gb   --output results/aligned.fasta   --fill-gaps  --nthreads 8
```
### Construir el árbol filogenético
```
augur tree   --alignment results/aligned.fasta   --output results/tree_raw.nwk   --nthreads 8 
```
### Calibrar el árbol
Este paso demora un poco más que los demaás
```
augur refine   --tree results/tree_raw.nwk   --alignment results/aligned.fasta   --metadata data/metadata.tsv   --output-tree results/tree.nwk   --output-node-data results/branch_lengths.json   --timetree   --coalescent opt   --date-confidence   --date-inference marginal   --clock-filter-iqd 4
```
### Reconsturir características ancestrales
```
augur traits   --tree results/tree.nwk   --metadata data/metadata.tsv   --output results/traits.json   --columns country 
```
### Reconstruir secuencias ancestrales
```
augur ancestral   --tree results/tree.nwk   --alignment results/aligned.fasta   --output-node-data results/nt_muts.json   --inference joint
```
### Traducir las secuencias a amino ácidos
```
augur translate   --tree results/tree.nwk   --ancestral-sequences results/nt_muts.json   --reference-sequence config/coronavirus.gb   --output results/aa_muts.json
```
### Exportar usando Augur
```

augur export v2   --tree results/tree.nwk   --metadata data/metadata.tsv   --node-data results/branch_lengths.json               results/traits.json               results/nt_muts.json               results/aa_muts.json   --colors config/colors.tsv   --lat-longs config/lat_longs.tsv   --auspice-config config/auspice_config.json   --output auspice/coronavirus.json 

#dará un error puesto que las ciudades no está nbien definida, si ocurre usar el archivo auspice_config.json que está en el link

#También tuve problemas con los nombres de los países
cat data/metadata.tsv | sed 's/Brazil /Brazil/g' | sed 's/Argentina /Argentina/g' | sed 's/Chile /Chile/g'|sed 's/Colombia /Colombia/g' | sed 's/Ecuador /Ecuador/g' | sed 's/Peru /Peru/g'| sed 's/Uruguay /Uruguay/g'| sed 's/Venezuela /Venezuela/'g > data/metadata2.tsv
```
### Observar con Auspice
```
auspice.js view --datasetDir auspice/
```
Los resultados pueden verse localmente o en esta web
https://nextstrain.org/community/quipupe/South_America_NextStrain