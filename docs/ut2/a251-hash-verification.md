# A251 — Verificación de integridad con hash SHA-256

**Alumno/a:** Pablo Nicora Sánchez
**Módulo:** Sistemas Informáticos — UT2
**Fecha:** 15/12/2026
**Entorno:** Windows 11 

---

## 1. Introducción

En esta práctica se comprueba que la inspección visual no basta para detectar archivos alterados y se utiliza la función hash **SHA-256** para verificar la integridad de ficheros, tanto entre compañeros como sobre software oficial (Ventoy).

Se evita el uso de algoritmos como `MD5` o `SHA-1`, ya que presentan colisiones demostradas y no son adecuados para detectar manipulaciones maliciosas.

---

## 2. Ejercicio 1. Creación de documentos y huellas originales

### 2.1 Procedimiento

1. Se crea el directorio de trabajo `a251-hash`.
2. Se crean tres ficheros de texto plano:
   - `nombre.txt` → nombre de pila.
   - `apellido1.txt` → primer apellido.
   - `apellido2.txt` → segundo apellido.
3. Se calcula el hash SHA-256 de los tres ficheros y se guarda en `firmas.sha256`.

### 2.2 Comandos utilizados

**GNU/Linux (`bash`):**

```bash
mkdir -p ~/a251-hash && cd ~/a251-hash

printf "TuNombre\n" > nombre.txt
printf "TuPrimerApellido\n" > apellido1.txt
printf "TuSegundoApellido\n" > apellido2.txt

sha256sum nombre.txt apellido1.txt apellido2.txt | tee firmas.sha256
```

**Windows (`PowerShell`):**

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\a251-hash" | Out-Null
Set-Location "$HOME\a251-hash"

Set-Content -Path .\nombre.txt -Value "TuNombre"
Set-Content -Path .\apellido1.txt -Value "TuPrimerApellido"
Set-Content -Path .\apellido2.txt -Value "TuSegundoApellido"

Get-FileHash -Algorithm SHA256 .\nombre.txt, .\apellido1.txt, .\apellido2.txt |
  ForEach-Object { "$($_.Hash.ToLower())  $(Split-Path $_.Path -Leaf)" } |
  Tee-Object -FilePath .\firmas.sha256
```

### 2.3 Captura: mi hash

![Hash SHA-256 de mis ficheros originales](img/a251/comando%20para%20generar.png)

*Figura 1. Huellas SHA-256 de `nombre.txt`, `apellido1.txt` y `apellido2.txt` guardadas en `firmas.sha256`.*  
[Ver imagen](img/a251/comando%20para%20generar.png) · Ruta: `img/a251/comando para generar.png`

### 2.4 Resultado

| Fichero | Hash SHA-256 original |
|---|---|
| `nombre.txt` | `6418afaf1d0b609d5df4538b8e403955e1b6626a6e36f4dce4b7d1cac92b7f83` |
| `apellido1.txt` | `e0bc472e31d3d465abbeb0c4fb226873a04399f7707ac0fe21d3526966878b3d` |
| `apellido2.txt` | `613ce65d728f7d0c9768b80e740308ae6c40b7d191ca46dab50d54fe68806d9c` |

---

## 3. Ejercicio 2. El «archivo infiltrado» (auditoría por parejas)

### 3.1 Modificación realizada

Se modificó **únicamente** el fichero `apellido1.txt` con el siguiente cambio casi imperceptible:

- *(Se ha cambiado una o por un 0 en el archivo especificado)*

> El archivo `firmas.sha256` **no se regeneró** tras la modificación, de modo que conserva los valores originales.

### 3.2 Intercambio de ficheros

Se enviaron a mi compañero/a los tres ficheros `.txt` junto con `firmas.sha256` mediante *(carpeta compartida / SFTP / correo del centro)*. Los cuatro ficheros recibidos de mi compañero/a se guardaron en `~/a251-recibidos`.

### 3.3 Comandos de verificación

**GNU/Linux:**

```bash
cd ~/a251-recibidos
sha256sum -c firmas.sha256
```

**Windows (`PowerShell`):**

```powershell
Set-Location "$HOME\a251-recibidos"

Get-Content .\firmas.sha256

Get-FileHash -Algorithm SHA256 .\nombre.txt, .\apellido1.txt, .\apellido2.txt |
  Select-Object @{Name="Archivo";Expression={Split-Path $_.Path -Leaf}}, Hash
```

### 3.4 Captura: hash del compañero comparado

![Verificación de los ficheros recibidos de mi compañero](img/a251/comando%20para%20comprobar.png)

*Figura 2. Comparación de los ficheros recibidos con el `firmas.sha256` de mi compañero/a.*  
[Ver imagen](img/a251/comando%20para%20comprobar.png) · Ruta: `img/a251/comando para comprobar.png`

### 3.5 Resultado de la auditoría

| Fichero | Resultado | Observaciones |
|---|---|---|
| `nombre.txt` | ✅ OK | El hash calculado coincide con `firmas.sha256` |
| `apellido1.txt` | ❌ FAILED | El hash calculado no coincide con el de `firmas.sha256` |
| `apellido2.txt` | ✅ OK | El hash calculado coincide con `firmas.sha256` |

Hash en `firmas.sha256` para `apellido1.txt`: `ed19123621bb24e1608f19e88665cfa299eceb5092fb85897cf4ad6a6da57dc3`
Hash calculado sobre el fichero recibido: `1f0a2e1471bc4c7581e3263e139fd93ccaabf4fa190d535d19b68ee501927d47`

**Archivo detectado como alterado:** `apellido1.txt`

**Modificación confirmada por mi compañero/a:** *(describir)*

**Conclusión:** *(¿coincidió la detección con la modificación real? ¿Por qué un cambio mínimo altera por completo el hash? — efecto avalancha.)*

---

## 4. Ejercicio 3. Verificación real de una utilidad ligera de sistemas

### 4.1 Procedimiento

1. Se accede al portal oficial de [Ventoy](https://www.ventoy.net/en/download.html).
2. Se descarga el paquete oficial para mi sistema (`ventoy-X.X.XX-linux.tar.gz` / `ventoy-X.X.XX-windows.zip`).
3. Se localiza la huella SHA-256 publicada por el autor en la web oficial (o en su archivo `sha256.txt`).
4. Se calcula el hash del paquete descargado y se compara con el oficial.

### 4.2 Captura: hash de Ventoy en la web oficial

![Hash SHA-256 publicado en la web oficial de Ventoy](img/a251/03-ventoy-hash-web.png)

*Figura 3. Huella SHA-256 oficial publicada por el desarrollador.*  
[Ver imagen](img/a251/03-ventoy-hash-web.png) · Ruta: `img/a251/03-ventoy-hash-web.png`

### 4.3 Cálculo del hash en local

**GNU/Linux:**

```bash
sha256sum ventoy-*.tar.gz
```

**Windows (`PowerShell`):**

```powershell
Get-FileHash -Algorithm SHA256 .\ventoy-*.zip
```

### 4.4 Captura: hash de Ventoy en PowerShell

![Hash SHA-256 de Ventoy calculado en PowerShell](img/a251/04-ventoy-hash-powershell.png)

*Figura 4. Hash SHA-256 del paquete descargado, calculado con `Get-FileHash`.*  
[Ver imagen](img/a251/04-ventoy-hash-powershell.png) · Ruta: `img/a251/04-ventoy-hash-powershell.png`

### 4.5 Comparación

| Origen | Hash SHA-256 |
|---|---|
| Web oficial de Ventoy (`ventoy-1.1.19-windows.zip`) | `08c5b2ffabcb81da89eb24fc3607842cb58ada3ee67579f16682208aef685b00` |
| Calculado en local (`Get-FileHash`) | `08c5b2ffabcb81da89eb24fc3607842cb58ada3ee67579f16682208aef685b00` |

**Resultado:** ✅ Los hashes **coinciden** (PowerShell muestra el hash en mayúsculas, pero es la misma cadena hexadecimal).

**Conclusión:** El paquete `ventoy-1.1.19-windows.zip` es íntegro y coincide con el publicado por el autor, por lo que puede utilizarse con seguridad. Verificar el hash de software descargado permite detectar descargas corruptas o archivos manipulados antes de ejecutarlos.

---

## 5. Conclusiones finales

- La inspección visual no es fiable para detectar alteraciones mínimas; el hash sí lo es.
- Un cambio de un solo carácter genera un hash completamente distinto (efecto avalancha).
- `sha256sum -c` permite automatizar la verificación de varios ficheros contra un archivo de firmas.
- Verificar el hash de software descargado del sitio oficial protege frente a descargas corruptas o manipuladas.
- Se debe usar siempre SHA-256 y evitar `MD5` y `SHA-1` para comprobar integridad frente a manipulaciones maliciosas.
