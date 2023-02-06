**URL Ambientes**

**QA** http://129.151.113.66:8080/share/page/
**PROD** http://144.22.52.220:8080/share/page/

**NOTA** Se debe estar conectado a la VPN


**1.-** Ingresar con usuario y contraseña al administrador ALFRESCO

![image](https://user-images.githubusercontent.com/89033316/216990412-572f1c37-c00a-4710-a139-b41ecf290a86.png)

**2.-** Seleccionar opción **Mis Ficheros**

![image](https://user-images.githubusercontent.com/89033316/216990982-680939a8-7b22-4b83-a113-f8b9367afbb7.png)

**3.-** Seleccionar opción **Solicitudes de Crédito**
![image](https://user-images.githubusercontent.com/89033316/216991532-566ccb44-273e-4209-94b8-c2f65ef77504.png)

**4.-** Al seleccionar la opción **Solicitudes de Crédito** se despliega todas las solicitudes generadas por rut. En este caso se ejemplificará con el rut **17.982.192-3** Buscamos la carpeta con el rut a consultar.
![image](https://user-images.githubusercontent.com/89033316/216992138-3f297c97-5368-4150-8b07-aa5c2615c7d8.png)

**5.-** Al ingresar a la carpeta del rut se desplegaran todos los documentos con un código numérico como se aprecia en la siguiente imagen
![image](https://user-images.githubusercontent.com/89033316/216992999-a2402b41-0a6b-4c6e-8771-7f961f3e9447.png)

***NOTA*** para saber que documento corresponde a que solicitud se debe ejecutar la siguiente QUERY en donde, AND d.reference_value LIKE '%000028556'; corresponde al numero de documento. **(BD PENDIENTE)**

**SELECT d.document_type_id, d.description, s.*, d.filename
FROM eappfisa.tdmm_document d , eappfisa.tdmm_sign_document s
WHERE d.document_id = s.document_id
--AND sign_result = '00000000000000002265_121241102-63805600831051906';
AND d.reference_value LIKE '%000028556';**

**6.-** Al ingresar en el código, en este caso 24572, se puede obtener el documento **Comunicación de Crédito APROBADO-VALIDADO**
![image](https://user-images.githubusercontent.com/89033316/216993862-25c7f5d2-b6dd-4a9b-a077-bc1da7f1d7f0.png)

**7.-** Al ingresar se puede obtener el documento y descargar.
![image](https://user-images.githubusercontent.com/89033316/216993993-802506db-9189-455f-b0db-5e5e03c7d569.png)

**8.-** Para descargar se debe presionar en el botón descargar.
![image](https://user-images.githubusercontent.com/89033316/216994544-d49a4365-144c-4070-9709-1d3dc426f220.png)

![image](https://user-images.githubusercontent.com/89033316/216994643-e20990a6-4576-4364-a545-5ee3461de699.png)









# [VOLVER](https://github.com/eosorioMAF/CreSe/wiki/Proyecto-CreSe-(OMNIA))