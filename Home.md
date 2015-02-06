# Fork de eneboo modules para subir nuestras mejoras

## Son las siguientes:
###- Módulo de gestión documental. 
Cambios sobre el módulo oficial:
- Añadimos en configuración general para definir el comando de borrado, para compatibilizar con sistemas windows. Es preciso definir un fichero copiar.bat y borrar.bat, que cambie los slashes(/) por backslashes(\).
- En configuración general, hacemos que la URL del repositorio se guarde también en el fichero de configuración para ese PC en particular (.qt/eneboorc). La razón es que para compatibilizar sistemas windows y linux necesitamos que pueda ser diferente si usamos samba. En linux se monta la carpeta samba en una carpeta cualquiera. En windows se accede creando una unidad de red (Z:\....).

###- Módulo de pesos y medidas
