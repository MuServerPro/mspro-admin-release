<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/logo-dark.png">
  <img src="img/logo-light.png" alt="MSPro" width="181">
</picture>

# MSPro Admin

Panel para administrar servidores de MU Online MSPro V18. Corre en la misma PC que el server y se usa desde el navegador.

[Descargar la última versión](https://github.com/MuServerPro/mspro-admin-release/releases/latest)

![Spawns de Lorencia](img/spawns.jpg)

Desde el panel prendés y apagás el server, editás tiendas, spawns, ítems, eventos y mapas sin abrir los .txt, y manejás cuentas y personajes. Si un proceso se cae, lo vuelve a levantar y puede avisarte por Discord.

![Tienda de Hanzo](img/tienda.jpg)

## Instalación

1. Bajá `MSPro-Agent.exe` de la [última versión](https://github.com/MuServerPro/mspro-admin-release/releases/latest).
2. Renombralo a `MSPro-Agent-Setup.exe`. Con ese nombre abre el instalador.
3. Ejecutalo y seguí los pasos.
4. Entrá al panel en `http://localhost:8090`, o en el puerto que hayas elegido.

Para montar un server necesitás una carpeta que ya tengas o el .zip que te pasa MSPro, y tu `Data.xtr`. Si no tenés SQL Server, el asistente puede instalar la versión Express.

Usa Windows de 64 bits y permisos de administrador.

## Actualizar

El panel busca versiones nuevas cada seis horas. También podés ir a **Actualizaciones** y tocar **Buscar ahora**. No hace falta bajar nada a mano ni reinstalar.

Cada versión va firmada. Si el archivo no es de MSPro o está modificado, el panel no lo instala.

## Preguntas comunes

**Cerré la ventana y sigue andando.** Es así a propósito: queda en el ícono junto al reloj. Para apagarlo, clic derecho y **Exit**. El server no se apaga con el panel.

**Me olvidé la contraseña.** En la ventana del panel, en la PC del server, entrá a **Panel access** y tocá **Reset password**.

**El server no arranca y habla del Data.xtr.** Esa licencia no corresponde a los ejecutables que tenés. Pedile a MSPro la que va con tu versión.

---

[muserverpro.com](https://www.muserverpro.com)

En este repositorio están solo las versiones para descargar, no el código fuente.
