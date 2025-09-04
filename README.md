# test-alquiler-video
api rest para una tienda virtual de videos (venta- alquiler ), construida con lenguaje de python y el framework fastaoi. El objetivo es gestionar un catalogo de discos(peliculas o videos digitales) junto con las operaciones de registro de usuario, ventas y alquileras.

##Estructuras del proyecto
|--main.py #punto de entrada de la aplicacion de la api, fastapi
|
entidades/ #Directorio de paquetes que contiene todas las clases
  |-__init__.py
  |-disco.py
  |-usuario.py
  |-venta.py
  |-alquiler.py
  |-catalogo.py

  ##Instalacion y ejecucion
  1. Clonar el repositorio
     git clone https://github.com/usuario/test-alquiler-video.git
  2. cd test-alquiler-video
  3. Crear y activar entorno virtual(opcional, recomendado)
  4. python -m venv venv
  5. source venv/bin/activate #Linux
  6. venv\Scripts\activate #Windows
  7. instalar dependencias
     7.1. pip install fastapi uvicorn pydantic
10. ejecutar el servidor
    10.1.uvicorn main:app --reload
11. Acceder a la api
    *Documentacion interactiva: http//127.0.0.1:8000/docs
    *Documentacion alternativa(ReDoc):http: //127.0.0.1:8000/redoc

##endpoints principales (version inicial)
metodo endpoint Descripcion
Get     /discos/ Lista los discos disponibles
post    /discos/ Agregar un nuevo disco
put     /discos/ {id} actualizar informacion de un disco
delete  /discos/ {id} Eliminar un disco
post    /usuario/ Registro de nuevo usuario
post    /ventas/ Registrar ventas
post    /alquileres/ Registrar un alquiler

##Tecnologias utilizadas
* python 3.12.8
* Fastapi
* uvicorn (Servidor asgi)
##Proyecto desarrollado como casa de estudio
*Nombre: **irma diaz.** <virma9484@gmail.com>
Github: @irma
  
