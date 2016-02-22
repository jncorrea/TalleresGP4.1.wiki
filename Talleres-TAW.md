
# PROYECTO DE TALLERES DE GP 4.1 (TAW)




**Integrantes:**
* Jessica Nathaly Correa Tenesaca
* Edgar Segundo Quezada Patiño


##Introducción

En el presente trabajo se pretende mejorar la visualización de datos estadísticos de universidades de latinoamérica, encontrados en formatos CSV, categorizados por países, los cuales deben ser tratados y generados en formato json, rdf, mapas geográficos, gráficos estadísticos, etc para permitir una mayor comprensión al usuario de los datos almacenados.

##Desarrollo

1. ###Tecnologías Usadas



1. ###Refinamiento y creación de datos

Primeramente se obtuvo la latitud y longitud de cada institución educativa, verificando que sus puntos de ubicación sean correctos en el mapa. Puntos que fueron recopilados desde google maps y en algunos casos desde las páginas oficiales de las universidades, tal como se muestra en la Figura 1.

![googleMaps](https://xivj9w.bn1304.livefilestore.com/y3mCuhlqH5_ZoeKU7wsn5-H5KF2LdJQYg3r2ptB75fCRJoDRguGQYQPs5pq8zcgTedAFxzjGD_op-r2gVTZLkKFtZIMavoZKVpbtULU3OmtkWz8dcxR0uY-oQNrxNfiDH3-dJShp_xEfJ7Etv5S2kYm2_hDlhKhsXLIOgREqSUMLo8?width=1331&height=622&cropmode=none)
**Figura 1.** _Json obtenido desde google maps de la Universidade Federal de Mato Grosso do Sul, Brasil_

Posterior a ello, se realizó el refinamiento de todos los datos obtenidos en formato CSV, en el cual mediante el uso de google refine se verificó que no existan inconsistencias en los mismos, para luego proceder a crear los RDF. Basándose en el data Model propuesto (Ver Figura 2), y con la ayuda de la extensión de RDF para google refine, se procedió a crear los RDF.
 
![dataModel](https://wyvj9w.bn1304.livefilestore.com/y3m2_e0zmMYnNoX1H7zxgFYVe88o6TR-ce4d_pJi3h5K_hb0lMswxL-cHo1bSQZgGLq1N7zf_Rky4nKdlWAV8PbbCbxvH9-0JDq7vAIVf_CiwRitJfrRvAhi9rt3V2r5zQFG41EH0MLIPOKrVB0OjN4lVX2mcl-GuNl7jSeaD5XBtg?width=660&height=213&cropmode=none)

**Figura 2.** _Data Model propuesto para la generación de RDF_

Para la creación de RDF, se hizo uso de los prefijos:
* dbpedia-owl (<http://dbpedia.org/ontology/>)
* rdf (<http://www.w3.org/1999/02/22-rdf-syntax-ns#>)
* x (<http://example.org/univranking/>)
* foaf (<http://xmlns.com/foaf/0.1/>)

1. ###Creación de Web Services en Java

1. ###Visualización de datos

##Conclusiones