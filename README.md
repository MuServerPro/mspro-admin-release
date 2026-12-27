<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/logo-dark.png">
  <img src="img/logo-light.png" alt="MSPro" width="181">
</picture>

# MSPro Admin

Panel para administrar servidores de MU Online MSPro V18. Se instala donde corre el server, sea un VPS o una PC local, y se usa desde el navegador.

[Descargar la última versión](https://github.com/MuServerPro/mspro-admin-release/releases/latest)

![Spawns de Lorencia](img/spawns.jpg)

Desde el panel prendés y apagás el server, editás tiendas, spawns, ítems, eventos y mapas sin abrir los .txt, y manejás cuentas y personajes. Si un proceso se cae, lo vuelve a levantar y puede avisarte por Discord.

![Tienda de Hanzo](img/tienda.jpg)

## Dónde se instala

Siempre en la misma máquina donde corre el server. El panel abre los procesos y edita los archivos directamente, así que no puede manejar un server que está en otra PC.

- **VPS o dedicado:** entrá por Escritorio remoto e instalalo ahí. Después lo usás desde tu casa con el navegador.
- **PC local:** instalalo en esa PC. Para usarlo desde otra de la misma red, activá **Permitir acceso desde otras computadoras** en el instalador y entrá con la IP local.

En tu PC de todos los días no hay que instalar nada si el server está en un VPS.

## Instalación

1. Bajá `MSPro-Agent.exe` de la [última versión](https://github.com/MuServerPro/mspro-admin-release/releases/latest).
2. Renombralo a `MSPro-Agent-Setup.exe`. Con ese nombre abre el instalador.
3. Ejecutalo y seguí los pasos.
4. Entrá al panel desde esa misma máquina en `http://localhost:8090`, o en el puerto que hayas elegido.

Para montar un server necesitás una carpeta que ya tengas o el .zip que te pasa MSPro, y tu `Data.xtr`. Si no tenés SQL Server, el asistente puede instalar la versión Express.

Usa Windows de 64 bits y permisos de administrador.

## Acceso desde internet y HTTPS

El panel trabaja en HTTP. En la misma PC o en tu red local alcanza. Si lo abrís a internet así, la contraseña viaja sin cifrar, así que en un VPS usá HTTPS.

La forma más simple es poner [Caddy](https://caddyserver.com) adelante, que saca y renueva el certificado solo:

1. Apuntá un dominio o subdominio a la IP del VPS, por ejemplo `panel.tudominio.com`.
2. En el instalador, dejá apagado **Permitir acceso desde otras computadoras**. Así solo se entra pasando por Caddy.
3. Abrí los puertos 80 y 443 en el firewall. El 8090 dejalo cerrado.
4. En el VPS, corré Caddy:

   ```
   caddy reverse-proxy --from panel.tudominio.com --to 127.0.0.1:8090
   ```

5. Entrá por `https://panel.tudominio.com`.

Con Caddy adelante, el panel ve todas las visitas como `127.0.0.1`. Si querés limitar el acceso por IP, hacelo en el firewall y no en la lista de IPs del panel.

Si no tenés dominio, no abras el puerto: entrá al VPS por Escritorio remoto y usá el panel desde ahí, o conectate por una VPN.

En todos los casos, usá una contraseña larga que no uses en otro lado y dale a cada persona su propio usuario.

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
