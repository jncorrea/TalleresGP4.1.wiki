# PROYECTO DE TALLERES DE GP 4.1 (TAW)



**Integrantes:**
* Jessica Nathaly Correa Tenesaca
* Edgar Segundo Quezada Patiño


##Introducción

En el presente trabajo se pretende mejorar la visualización de datos estadísticos de universidades de latinoamérica, encontrados en formatos CSV, categorizados por países, los cuales deben ser tratados y generados en formato json, rdf, mapas geográficos, gráficos estadísticos, etc para permitir una mayor comprensión al usuario de los datos almacenados.

##Desarrollo

###Refinamiento y creación de datos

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

y una URI base denominada <http://example.org/univranking/data/>.

![creacionRDF](https://xcvj9w.bn1304.livefilestore.com/y3mflNn0qUR2jlqA6hDcGba2erS5E8Bro5ZUb2skY602Wc8TJGey-qsE052Hs4KBsGj58qpq3voMyThGiok5eaKA4V7nB8AMArhH8zp9n7iCFqxMg8EY3imKklXee1sn45LJHFaCT0pC_GL804qRnINxdLyYI_XU8Jwnh_PxsdQlVo?width=899&height=486&cropmode=none)

**Figura 3.** _Esqueleto RDF en google refine_

y finalmente exportamos el archivo en formato Turtle para subirlo a un repositorio semántico local (virtuoso), tal como se observa en la Figura 4.

![Virtuoso](https://wsvj9w.bn1304.livefilestore.com/y3m4hyd06ltjpLnAKAnboJl0diqCgG3zbZ2w8DWRbcG_bxzRg3-KEBFemFz_soGi1OQsrZ-sqU1z9xggwUwZnmgNtTw9zIiZucs-OnnyvdZQnG4SUS-M98VvvnTOqRPTjqpepeXPsHz74KvrpHKP6oLBMEUEOz_wPUmxfZnVobwvUA?width=1160&height=670&cropmode=none)

**Figura 4.** _Resultado de consulta SPARQL en virtuoso (local)_

###Creación de Web Services en Java

Se generó un web Services en Java por medio del IDE Netbeans y Xampp, el cual se encargara de ofrecer acceso completo a nuestra base de datos.
Para la creación se realizaron los siguientes pasos:
* Construcción de la base de datos relacional haciendo uso de MySQL, a través de phpMyAdmin.
![Base de Datos](https://5mxhma.by3301.livefilestore.com/y3mkbAQnEqKEMy7mGHVSNaBxrAB7iS0DaAEbh6ENcUrt7ukI_wt6R5kV4tp0CRyRIbF3OHhjJxCId3JaWcBTWr-vlFXsDm1vX95QJqC1pXOijmNyRtud2yfGF2fsxUB1EZHmG4okArtp5zT6sROGumDm1Vr9fETQ5YPfHPIhRMVXjo?width=1000&height=196&cropmode=none)

**Figura 5.** _Base de Datos en MySQL (local)_

* Creación de un proyecto Java Web.
* Conexión de la base de datos MySQL en java.
* Creación de servicio RESTFul.
* Configuración de Servidor GlashFish creando conexiones JDBC Pools y JDBC Resources.
* Editando archivos Facade.java para personalizar el acceso a la base de datos con diferentes parámetros enviados por URL.
![Archivos Facade](https://5cxhma.by3301.livefilestore.com/y3max_533LAbI6djoFrgYZbhWsNEs3JDx1AKC5xYj31er78zDu1BaFuGxBtgPLH0TPTcG01vAjr7KQ_2jG4HvTepBzjasns-SnQsNM68sy5Q2nxr5_4RLffCLyXgxuxuKosgwIL-dOfnwfzGAurTF8bytw-2nwFf2wGWFIEW3jj5wQ?width=1338&height=624&cropmode=none)

**Figura 6.** _Archivos Facade.java del servicio. (local)_

* Probando servicio por medio de la opción "Test RESTful Web Services".
![Test Web Service](https://58xhma.by3301.livefilestore.com/y3mPScp_vXqRc9WoBBQJmDaL1Py4ptHzKIabFpBRibYuqClb5Ct6AyDetjtUJaYvKKBzz_YNAOeu9cCC3thdTxGsOzjhBv1JwebF6DO0cTGY2v66bXi_I2mxZEWefkEHjoml7lVEEIqMYUG3-W6fN5YmxH8BsDbixIkjLJqoUZqasE?width=1366&height=646&cropmode=none)

**Figura 7.** _Probando el Servicio Web. (local)_

###Visualización de datos

Para una mejor compresión de los datos se creo una aplicación web, mediante el uso de HTML5, CSS3 y JavaScript.

Este portal WEB cuenta con las siguiente características:

* Consumo del servicio RESTFul.
* Buscador de universidades.
![Buscador](https://6sxhma.by3301.livefilestore.com/y3morYbWxgkttHyPzZ5A3VB2tHb1uN9UGV3ODarOlSNxTplgKuyAU-JLBLlu4yssj69NiYuWfkVHhVo9X4CSzozjg1gUcXYG6jbs046VXPzwelZ4qJgvfZcLVTKHcRkBVRp1oKk_XIvzWnzv5PtqdmXnpgJflVoKcDv4rpTH2qaOfU?width=587&height=500&cropmode=none)

**Figura 8.** _Buscador de Universidades. (local)_

* Mapa de Navegación.

![Mapa](https://68xhma.by3301.livefilestore.com/y3mjLFCTFZKC5SwxQAnL6hqOksqxeMzmU8jc-hk0Uz6YvDEeg2TY8-Ny6qHb0e7vSE5FicxxY0NnN1o81KwCuVIwySyeLYi-OuMT2Rn3HyllARFauVrKTnTnhBb3AuuPZbTTS_eRTlPQR0vnfAYCXbeEs5FNlTQ5yrDULNFTwlc9Gs?width=316&height=338&cropmode=none)

**Figura 9.** _Mapa de navegación para un acceso fácil. (local)_

* Mapa con ubicación de las diferentes universidades de manera grupal (por país) o individual.
![Mapa universidades](https://4mzguw.by3301.livefilestore.com/y3mbi9_XndzFH7LHCGEu6bZQwgJxQDEGD6h685Is-gtgEZPOEuepnTpl-zvQp5KO0L3zeAXn4UnTzu5o_betIpMJTZUmbiGdrB_DVTIvgMmQ1__Vc9g5HDNAhFX8OrSpXRyU5DoSuMeiIkzgUOP8w2KGgHHBEBoOCN3t5ysQyrt_dU?width=851&height=467&cropmode=none)

**Figura 10.** _Mapa con ubicación de Universidades. (local)_

* Variedad de filtros para la información.

![Filtros](https://4szguw.by3301.livefilestore.com/y3m6BH9P274-VDCsN5xg2Vh0IRF_nyPlCC_GGwmh1h1Qt2aWpfyMLV4Q8NxIvJfGXCOA0q-w_Tiuw1ducl6Yme78ClKIi18PAsaAqyXRd8I2QtSBKCSjGEZR7wEvdyhR1qMrM_hXOyFaGjFAM4dYR_TGvVs_tuw7RiBU0RqAB2tckM?width=736&height=170&cropmode=none)

**Figura 11.** _Filtros y opciones. (local)_

* Visualización de los datos por medio de gráficos estadísticos. 

![Estadísticas](https://48zguw.by3301.livefilestore.com/y3m7rClpgraOYMWEbeLVvgECmLzoo2-MFcb1RLBG6m7bONnQ512hnRqltbjE19HIHNXXFw0aFbutWDW9_EwDHYfgmo7kd7-iw72aB-lVHhksFxJEOkyr3035WIqkWY4_zSg1gswqtvojQTz8zh7jflAW6deU0dgvC0Dr3KqL0gn2PM?width=816&height=521&cropmode=none)

**Figura 12.** _Gráficos Estadísticos. (local)_

* Portal responsivo.

##Conclusiones