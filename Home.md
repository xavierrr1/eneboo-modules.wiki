# Fork de eneboo modules para subir nuestras mejoras#

## Son las siguientes:##
### - Módulo de gestión documental. 
Cambios sobre el módulo oficial:
- Añadimos en configuración general para definir el comando de borrado, para compatibilizar con sistemas windows. Es preciso definir un fichero copiar.bat y borrar.bat, que cambie los slashes(/) por backslashes(\).
- En configuración general, hacemos que la URL del repositorio se guarde también en el fichero de configuración para ese PC en particular (.qt/eneboorc). La razón es que para compatibilizar sistemas windows y linux necesitamos que pueda ser diferente si usamos samba. En linux se monta la carpeta samba en una carpeta cualquiera. En windows se accede creando una unidad de red (Z:\....) o bien poniendo como URL //servidor/carpetacompartida. En todo caso, hace falta crear un copiar.bat y un borrar.bat, que cambie los slashes (/) por backslashes(\) para que funcione en windows.
(Ya subidos los cambios a git).

### - Extensión de pesos y medidas
- Se añade en facturación/facturas de cliente una funcionalidad para que si el artículo se expresa en volumen, al introducir la línea de factura(y pedidos y albaranes)salgan campos de LargoXAnchoxAlto si es de volumen, y LargoXAncho si es de superficie. Además, se almacenan los valores en la base de datos, para sacarlos en el report de la factura. La venta se detrae del stock por volumen o superficie, pero con esto se permite expresarlo sin tener que calcularlo con la calculadora, y se permite que salga en la factura). No se incluye el report.
(No subido a github todavía)