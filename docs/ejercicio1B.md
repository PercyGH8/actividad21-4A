# Ejercicio 1B. Blog Jekyll en un bucket de AWS S3

**Alumno:** Percy Guitens
**Módulo:** Implantación de Aplicaciones Web (IAW)
**Sitio:** Apuntes de IAW (blog del ejercicio 1A)
**Bucket:** `iaw-actividad21-1b-percyguitens` (región `us-east-1`)
**Endpoint:** `http://iaw-actividad21-1b-percyguitens.s3-website-us-east-1.amazonaws.com`

El objetivo es publicar el blog del ejercicio 1A usando solo Amazon S3 como servidor web: sin CDN, sin HTTPS y sin compilación en la nube. El sitio se compila en local (una máquina virtual Ubuntu Server en VMware, a la que me conecto con Visual Studio Code por SSH) y solo se suben los archivos ya generados.

---

## 1. Preparar el sitio

### 1.1 Configuración específica para S3

En GitHub Pages el sitio vive en una subruta (`/Actividad21-1A`), pero en S3 vive en la raíz, así que `baseurl` debe ir vacío. Para no tocar el `_config.yml` original (el de GitHub Pages) creé un segundo archivo, `_config.s3.yml`, que sobrescribe solo lo necesario:

```yaml
baseurl: ""
url: "http://iaw-actividad21-1b-percyguitens.s3-website-us-east-1.amazonaws.com"
exclude:
  - Gemfile
  - Gemfile.lock
  - README.md
  - docs
  - si
```

> Nota: en Jekyll, la clave `exclude` de un segundo archivo de configuración **sustituye** a la del primero, no se suma. Por eso repito los tres excluidos originales y añado `docs` y `si`.

📷 *Captura: contenido de `_config.s3.yml` en VS Code.*

### 1.2 Compilación

```bash
cd ~/myblog
rm -rf _site
bundle exec jekyll build --config _config.yml,_config.s3.yml
```

Los avisos `Deprecation Warning` que aparecen son de Sass y del tema Minima (usa funciones antiguas como `lighten()`); no son errores.

📷 *Captura: salida de la compilación (`done in ... seconds`).*

### 1.3 Comprobaciones

```bash
ls _site/index.html _site/404.html
grep -o 'href="[^"]*about[^"]*"' _site/index.html
```

El enlace sale como `href="/about/"`, sin el prefijo `/Actividad21-1A`, lo que confirma que la configuración de S3 se ha aplicado.

📷 *Captura: `ls` de `index.html` y `404.html` y resultado del `grep`.*

---

## 2. Crear y configurar el bucket (consola web)

1. **Crear el bucket.** S3 → Crear bucket. Nombre `iaw-actividad21-1b-percyguitens`, región `us-east-1`. (El nombre va en minúsculas porque S3 no admite mayúsculas.)
   📷 *Captura.*
2. **Acceso público.** En Permisos desactivo *Bloquear todo el acceso público* y confirmo el aviso.
   📷 *Captura.*
3. **Alojamiento de sitios web estáticos.** En Propiedades → Alojamiento de sitios web estáticos lo activo, con documento de índice `index.html` y documento de error `404.html`.
   📷 *Captura, incluyendo el punto de enlace del sitio web.*
4. **Política del bucket.** En Permisos → Política del bucket pego una política de lectura pública:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "LecturaPublica",
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::iaw-actividad21-1b-percyguitens/*"
  }]
}
```

Esta política permite a cualquiera (`Principal: "*"`) leer (`s3:GetObject`) cualquier objeto del bucket (`/*`). No permite listar, escribir ni borrar.

📷 *Captura de la política guardada.*

---

## 3. Primera subida: consola

La consola web solo sube archivos que están en mi equipo, y el sitio compilado está en la VM. Descargué la carpeta `_site` desde VS Code (clic derecho → *Download*) y, en Objetos → Cargar, arrastré el **contenido** de `_site` (no la carpeta, para que `index.html` quede en la raíz del bucket).

📷 *Captura: lista de objetos subidos.*

### Comprobaciones en el endpoint

| Prueba | URL | Resultado |
|---|---|---|
| Portada | `/` | Correcta |
| Un post | `/servidores/2026/10/08/apache-frente-a-nginx.html` | Correcta |
| Página interna | `/about/` | Correcta |
| Página interna | `/proyectos/` | Correcta (ver incidencia 3) |
| URL inexistente | `/esto-no-existe` | Muestra mi página 404 |

📷 *Una captura por cada prueba.*

> El endpoint de S3 es `http`, no `https`: el navegador lo marca como «No seguro». Es lo esperado, porque este método no incluye certificado.

---

## 4. Segunda subida: AWS CLI

### 4.1 Instalación de la CLI en la VM

```bash
sudo apt update && sudo apt install -y unzip curl
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o awscliv2.zip
unzip awscliv2.zip && sudo ./aws/install
aws --version
```

### 4.2 Credenciales del Learner Lab

Las copié del panel *AWS Details* del laboratorio a `~/.aws/credentials` (fuera del repositorio, para no subirlas a GitHub por error) y fijé la región en `~/.aws/config`. Estas credenciales son temporales y hay que repetirlas cada vez que se reinicia el laboratorio.

```bash
aws sts get-caller-identity
```

📷 *Captura de `aws sts get-caller-identity` (se puede difuminar la cuenta).*

### 4.3 Cambio visible y sincronización

Como cambio visible corregí `contacto.md`: el enlace de correo no llevaba `mailto:` y el enlace a GitHub usaba una variable mal escrita (`{{ PercyGH8 }}`, que se renderizaba vacía) en lugar de `{{ site.github_username }}`.

```bash
rm -rf _site
bundle exec jekyll build --config _config.yml,_config.s3.yml
aws s3 sync _site/ s3://iaw-actividad21-1b-percyguitens --delete
```

`--delete` elimina del bucket los archivos que ya no existen en `_site`.

📷 *Captura de `/contacto/` **antes**.*
📷 *Captura de la salida del `sync`.*
📷 *Captura de `/contacto/` **después** (recarga con Ctrl+F5).*

---

## 5. Incidencias y soluciones

**1. Error `SignatureDoesNotMatch` al usar la CLI.**
`aws sts get-caller-identity` falló con «Signature not yet current». AWS firma las peticiones con la hora y rechaza las que difieren más de 15 minutos. El reloj de la VM iba dos horas adelantado. `chrony` no lograba sincronizar (los servidores NTS de Canonical no eran alcanzables desde mi red de VMware), así que fijé la zona horaria `Europe/Madrid` y la hora manualmente con `timedatectl`. Para evitar que se repita, conviene activar en VMware la sincronización de hora con el anfitrión.

**2. Carpetas sobrantes en `_site`.**
La primera compilación incluía `docs/`, `si/` y `proyectos/`. `docs/` era una compilación antigua con otro `baseurl`, que habría dejado enlaces rotos en el bucket. Lo resolví añadiendo `docs` y `si` a `exclude` en `_config.s3.yml` (repitiendo los excluidos originales, porque la clave se sustituye y no se suma).

**3. `/proyectos/` daba 404.**
El archivo `proyectos/index.md` no tenía la línea `---` de apertura del front matter, así que Jekyll lo copió como archivo plano (`index.md`) en lugar de generar un `index.html`. Añadí el front matter completo (`layout`, `title`, `permalink`), recompilé y sincronicé; `--delete` retiró el `index.md` sobrante del bucket.

**4. Comandos pegados en el terminal.**
Pegué líneas de YAML directamente en bash y devolvió `command not found`. Las líneas de configuración van dentro del archivo, no en el terminal.

---

## 6. Conclusión

El método de S3 obliga a configurar a mano lo que plataformas como GitHub Pages hacen solas: ajustar `baseurl`, abrir el acceso público, activar el alojamiento web y escribir la política de lectura. A cambio, es el más transparente para entender cómo se sirve un sitio estático: solo hace falta un lugar donde guardar los archivos y algo que los entregue. Las limitaciones son claras: sin HTTPS, sin caché de CDN y con compilación manual en local.
