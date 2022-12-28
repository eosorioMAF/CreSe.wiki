El flujo Automotriz esta definido de la siguiente forma:

![image](https://user-images.githubusercontent.com/89033316/209837730-051c483a-0cb3-480c-a88d-c71778e706d6.png)

Donde:

**1.-** Etapa de Simulación donde se presentan las distintas ofertas.

**2.-** Etapa “Completar Información” complementar con los datos del cliente, IMPORTANTE que se debe ingresar los datos correctos del usuario.

**3.-** Si el motor Experian no aprueba la solicitud se va a Preaprobación manual (área de análisis).

**4a.-** En etapa “Completar Documentos Originación” deben cargar los documentos relacionados al cliente (Ultima Liquidación, AFP, CI, Domicilio.

**4b.-** Se generan los documentos formales que el cliente va a firmar (EN ESTA ETAPA EL CLIENTE AUN NO FIRMA).

**5a.-** Si el área de análisis encuentra observaciones en la información ingresada en la etapa "Completar Documentos Originación", rechazarán la solicitud, esto genera la etapa "Regularizar Crédito" donde se puede "Apelar" o "Cambiar Información".

**5.-** Análisis valida la información que ustedes ingresaron. Si la información no es correcta la solicitud será devuelta a ustedes a la etapa “Regularizar”.

**6.-** El cliente puede firmar los documentos, si desean firmar por Esign es necesario enrolar al cliente en la etapa “Completar Información” para enrolar es necesaria la cedula del cliente. De lo contrario se puede firmar de forma FISICA o con MOBISIGNER.

**7.-** La etapa “Verificar Documentos Formalización” se genera siempre y cuando se haya finalizado las etapas correspondientes al punto N°5 y N°6. esta etapa corresponde a garantía

**7a.-** Garantía analiza los documentos firmados, si encuentra alguna observación en los documentos enviará a la etapa "Regularizar Documentos Formalización" **IMPORTANTE:** En esta etapa no es posible modificar datos del crédito, solo es para modificar la documentación adjunta

**8.-** Etapa “Subir Factura” se debe cargar la factura, nota de crédito, etc.

**9.-** Etapa “Verificar Factura e Inscripción del Vehículo” la valida el área de garantía


# [VOLVER](https://github.com/eosorioMAF/CreSe/wiki/Proyecto-CreSe-(OMNIA))