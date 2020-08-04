# **Guía de instalación y uso**  

## Para usar el SuperCeveFrontend:  

1.- Clonar este repositorio con git clone.  
2.- Haber instalado ya MongoDB y clonado **SuperCeveBackend** https://github.com/Bishuu1/SuperCeveBackend.  
3.- Ejecutar MongoDB como servicio y ejecutar la API SuperCeveBackend.  
4.- Ejecutar SuperCeveFrontend desde la terminal con el comando npm start.  
  
SuperCeveFrontend se ejecuta en el puerto 3000 de forma predeterminada, mientras SuperCeveBackend en el 4000, pudiendo acceder a la plataforma desde la uri
http://localhost:3000/
  
## Para crear el usuario administrador  
  
Esto redirigirá a http://localhost:3000/login, para esto se debe crear un usuario tipo administrador desde la API, es decir, desde SuperCeveBackend, para ello se debe enviar una petición HTTP REST, para esto sugerimos utilizar Postman o Insomnia app.  
  
### Formato de json para crear administrador:
  
{  
	"CorreoUsuario" : "_Correo o nombre de usuario para Administrador_",  
	"Contraseña": "_Contraseña para el Administrador_",  
	"NivelAcceso": "1"  
}  
  
## Creación de usuarios
  
Desde la pestaña usuarios se puede crear usuarios del tipo administrador, académico o secretaria, con ello generar nuevas cuentas de usuario. Para ello se requiere un correo y una contraseña para estos nuevos usuarios.