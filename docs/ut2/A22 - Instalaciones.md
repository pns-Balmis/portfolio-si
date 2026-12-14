# A22 — Instalación de sistemas operativos, controladores y software

**Alumno/a:** _Tu nombre y apellidos_
**Módulo:** Sistemas Informáticos · UT2
**Actividad:** A22 (individual)

---

## Tarea 1. Instalar GNU/Linux y actualizar

### 1.1. Creación e instalación de `SI-UT2-Linux`

**Configuración de la máquina virtual**

| Parámetro | Valor |
| --- | --- |
| Nombre | `SI-UT2-Linux` |
| Disco duro | Dinámico, 45 GB |
| Memoria RAM | 2500 MB |
| Memoria de vídeo | 128 MB |
| Audio | Deshabilitado |
| Red | Dirección MAC refrescada |

![Nombre, ISO y tipo de la VM](img/t1-01-vm-nombre-iso.png)

![Memoria RAM 2500 MB](img/t1-02-vm-ram.png)

![Disco dinámico de 45 GB](img/t1-03-vm-disco.png)

![Memoria de vídeo 128 MB](img/t1-04-vm-video.png)

![Audio deshabilitado](img/t1-05-vm-audio.png)

![MAC refrescada](img/t1-06-vm-mac.png)

![Resumen de la VM](img/t1-07-vm-resumen.png)

**Proceso de instalación** (Lubuntu, ISO descargada del FTP, usuario `admin` / contraseña `admin`)

Tipo de instalación mínima:

![Instalación mínima](img/t1-08-inst-tipo.png)

Sin actualizar durante la instalación:

![Sin actualizaciones durante la instalación](img/t1-09-inst-actualizaciones.png)

Particionado «Borrar disco»:

![Particionado: borrar disco](img/t1-10-inst-particionado.png)

Creación del usuario:

![Usuario admin](img/t1-11-inst-usuario.png)

**Escritorio final**

![Escritorio de Lubuntu](img/t1-12-escritorio.png)

### 1.2. Actualización en Lubuntu

Comandos utilizados:

```bash
sudo apt update
sudo apt upgrade
```

![Actualización de aplicaciones en curso](img/t1-13-update-apps.png)

![Actualización del sistema en curso (detenida con Ctrl + C)](img/t1-14-update-sistema.png)

### 1.3. Caso práctico: EndeavourOS

EndeavourOS está basado en Arch Linux, por lo que se actualiza con el gestor `pacman`. En modo texto:

```bash
sudo pacman -Syu
```

- `-S`: sincronizar paquetes con los repositorios.
- `-y`: actualizar la base de datos de paquetes.
- `-u`: actualizar todos los paquetes instalados que tengan versión nueva.

_(Opcional: añade aquí que existe `eos-update` y `yay -Syu` para paquetes del AUR.)_

---

## Tarea 2. Instalar Windows

### 2.1. Creación e instalación de `SI-UT2-Windows`

**Configuración de la máquina virtual**

| Parámetro | Valor |
| --- | --- |
| Nombre | `SI-UT2-Windows` |
| Sistema operativo | _Windows 10 (Tiny10) / Windows 11 Pro_ |
| Disco duro | Dinámico, 75 GB |
| Memoria RAM | 2500 MB |
| Memoria de vídeo | 128 MB |
| Audio | Deshabilitado |
| Red | Dirección MAC refrescada |
| Usuario | `admin` / `admin` |

![Nombre, ISO y tipo de la VM](img/t2-01-vm-nombre-iso.png)

![Memoria RAM 2500 MB](img/t2-02-vm-ram.png)

![Disco dinámico de 75 GB](img/t2-03-vm-disco.png)

![Memoria de vídeo 128 MB](img/t2-04-vm-video.png)

![Audio deshabilitado](img/t2-05-vm-audio.png)

![MAC refrescada](img/t2-06-vm-mac.png)

![Resumen de la VM](img/t2-07-vm-resumen.png)

**Proceso de instalación**

![Inicio de la instalación de Windows](img/t2-08-inst-inicio.png)

![Instalación en curso / creación del usuario admin](img/t2-09-inst-usuario.png)

**Escritorio final y comprobación de funcionamiento**

![Escritorio de Windows](img/t2-10-escritorio.png)

![Comprobación de red y funcionamiento](img/t2-11-comprobacion.png)

### 2.2. Recurso de red (FTP del profesor)

**En el equipo anfitrión:**

![Recurso FTP añadido en el anfitrión](img/t2-12-ftp-anfitrion.png)

**Desde dentro de la máquina virtual:**

![Intento de añadir el FTP desde la VM](img/t2-13-ftp-vm.png)

**¿Se puede añadir también desde la máquina virtual?**

_Responde aquí (sí/no) y justifica según lo que hayas comprobado: modo de red de la VM (NAT/puente), si hay salida a la red del centro, etc._

---

## Tarea 3. Controladores

### Identificación del hardware

_Explica cómo has averiguado que la placa base es **MSI PRO B850-S EVO** e indica el software o utilidad usada (por ejemplo `msinfo32`, `wmic baseboard get product,manufacturer`, CPU-Z, HWiNFO)._

![Identificación de la placa base](img/t3-01-identificacion-placa.png)

### Desinstalación previa del controlador de red

_Explica los pasos: Administrador de dispositivos → Adaptadores de red → clic derecho sobre el adaptador → Desinstalar dispositivo._

![Administrador de dispositivos: adaptador de red](img/t3-02-adaptador-red.png)

![Desinstalación del controlador](img/t3-03-desinstalar-driver.png)

### Actualización paso a paso

1. _Paso 1: …_

   ![Web del fabricante: página del modelo y descarga del driver](img/t3-04-descarga-driver.png)

2. _Paso 2: …_

   ![Instalación del controlador](img/t3-05-instalacion-driver.png)

3. _Paso 3: reiniciar y comprobar que el adaptador funciona…_

   ![Adaptador de red funcionando tras la actualización](img/t3-06-verificacion.png)

---

## Tarea 4. Línea de comandos GNU/Linux: instalación de apps

### Actualización previa del sistema

```bash
sudo apt update && sudo apt upgrade -y
```

![Sistema actualizado](img/t4-01-actualizacion-previa.png)

### Tienda de aplicaciones: Weather Monitor y/o FileZilla

_Indica qué tienda has usado y, si ha hecho falta, el comando con el que la has instalado._

![Tienda de aplicaciones](img/t4-02-tienda.png)

![Instalación de la aplicación desde la tienda](img/t4-03-instalacion-tienda.png)

### Con `apt`: Kazam y/o Visual Studio Code

```bash
sudo apt install kazam
```

![Instalación de Kazam con apt](img/t4-04-apt-kazam.png)

_Para VS Code, indica el método usado (repositorio de Microsoft o paquete `.deb`) y los comandos._

![Instalación de Visual Studio Code](img/t4-05-apt-vscode.png)

### Con Flatpak: OBS y/o Spotify

```bash
sudo apt install flatpak
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
flatpak install flathub com.obsproject.Studio
flatpak install flathub com.spotify.Client
```

![Instalación de Flatpak y repositorio Flathub](img/t4-06-flatpak-config.png)

![Instalación de OBS con Flatpak](img/t4-07-flatpak-obs.png)

![Instalación de Spotify con Flatpak](img/t4-08-flatpak-spotify.png)

_Si algo no ha funcionado con Flatpak, documéntalo aquí y explica la alternativa con instalador nativo._

### Aplicaciones instaladas en funcionamiento

![Aplicaciones abiertas](img/t4-09-apps-funcionando.png)

---

## Tarea 5. Línea de comandos Windows: `winget`

### Nivel básico

**1. Buscar aplicaciones** (anota los IDs)

```powershell
winget search vlc
winget search 7zip
winget search notepad++
```

| Aplicación | ID |
| --- | --- |
| VLC | _…_ |
| 7-Zip | _…_ |
| Notepad++ | _…_ |

![winget search de VLC, 7-Zip y Notepad++](img/t5-01-search.png)

**2. Instalar 7-Zip**

```powershell
winget install <ID>
```

![Instalación de 7-Zip](img/t5-02-install-7zip.png)

**3. Mostrar información de VLC**

```powershell
winget show <ID>
```

![winget show de VLC](img/t5-03-show-vlc.png)

### Nivel intermedio

**4. Actualizar aplicaciones**

```powershell
winget upgrade
winget upgrade <ID de Notepad++>
```

![Lista de actualizaciones disponibles](img/t5-04-upgrade-lista.png)

![Actualización de Notepad++](img/t5-05-upgrade-notepad.png)

**5. Desinstalar 7-Zip**

```powershell
winget uninstall <ID>
```

![Desinstalación de 7-Zip](img/t5-06-uninstall.png)

**6. Exportar programas**

```powershell
winget export -o apps.json
```

![Exportación a apps.json](img/t5-07-export.png)

**7. Importar programas**

```powershell
winget import apps.json
```

![Importación desde apps.json](img/t5-08-import.png)

### Nivel avanzado

**8. Instalar una versión concreta de Node.js**

```powershell
winget show <ID de Node.js> --versions
winget install <ID de Node.js> --version <versión>
```

![Versiones disponibles de Node.js](img/t5-09-versiones-node.png)

![Instalación de la versión elegida](img/t5-10-install-version.png)

**9. Instalar Google Chrome sin interacción**

```powershell
winget install <ID de Chrome> --silent --accept-package-agreements --accept-source-agreements
```

![Instalación silenciosa de Chrome](img/t5-11-install-silent.png)

**10. Gestión de orígenes**

```powershell
winget source list
winget source disable msstore
winget source enable msstore
```

![Lista de orígenes](img/t5-12-source-list.png)

![Origen msstore deshabilitado y habilitado de nuevo](img/t5-13-source-msstore.png)
