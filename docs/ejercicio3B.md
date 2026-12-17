# Ejercicio 3B. Blog de viajes (Klisé) publicado en un bucket de AWS S3

**Alumno:** Percy Guitens
**Módulo:** Implantación de Aplicaciones Web (IAW)
**Sitio:** Cuaderno de viajes (blog del ejercicio 3A, tema Klisé)
**Bucket:** `iaw-actividad21-3b-percyguitens` (región `us-east-1`)
**Endpoint:** `http://iaw-actividad21-3b-percyguitens.s3-website-us-east-1.amazonaws.com`

El enunciado pide publicar el sitio del ejercicio 3A en AWS Amplify sin conectar ningún repositorio (subiendo un ZIP y después con la CLI). En mi cuenta del Learner Lab no tengo permisos para usar Amplify, así que he hecho el mismo ejercicio con un bucket de **Amazon S3**, igual que en el ejercicio 1B: el sitio se compila en local y se sube ya generado, sin Git y sin compilación en la nube.

---

## 1. Preparar el sitio

### 1.1 Configuración para S3

El sitio del 3A está pensado para Netlify, pero S3 también sirve el sitio en la raíz, así que `baseurl` debe ir vacío. Creo un archivo `_config.s3.yml` que sobrescribe solo lo necesario y deja intacto el `_config.yml` original:

```yaml
baseurl: ""
url: "http://iaw-actividad21-3b-percyguitens.s3-website-us-east-1.amazonaws.com"
exclude:
  - CNAME
  - Gemfile
  - Gemfile.lock
  - LICENSE
  - CHANGELOG.md
  - README.md
  - node_modules
  - CODE_OF_CONDUCT.md
  - CONTRIBUTING.md
  - lighthouse.png
  - capturas3A
  - netlify.toml
  - klise.gemspec
  - package.json
  - vercel.json
```

> En Jekyll, la clave `exclude` de un segundo archivo de configuración **sustituye** a la del primero, no se suma. Por eso repito la lista que ya traía el tema y añado los archivos que no deben publicarse (capturas, configuración de Netlify y archivos del tema que no son del sitio).

📷 *Captura: contenido de `_config.s3.yml`.*

### 1.2 Compilación

```bash
cd ~/actividad21-3A
rm -rf _site
bundle exec jekyll build --config _config.yml,_config.s3.yml
```

📷 *Captura: salida de la compilación (`done in ... seconds`).*

### 1.3 Comprobaciones

```bash
ls _site
ls _site/index.html _site/404.html
```

El enlace de la publicación de Londres sale como `/londres-big-ben-y-tower-bridge/`, sin prefijo, lo que confirma que se ha aplicado `baseurl: ""`. En `_site` no aparece la carpeta de capturas ni los archivos excluidos.

📷 *Captura: `ls _site` y comprobación de `index.html` y `404.html`.*

---

## 2. Crear y configurar el bucket (consola web)

1. **Crear el bucket.** S3 → Crear bucket. Nombre `iaw-actividad21-3b-percyguitens`, región `us-east-1`.
   📷 *Captura.*
2. **Acceso público.** En Permisos desactivo *Bloquear todo el acceso público* y confirmo el aviso.
   📷 *Captura.*
3. **Alojamiento de sitios web estáticos.** En Propiedades lo activo, con documento de índice `index.html` y documento de error `404.html`.
   📷 *Captura, con el punto de enlace del sitio web.*
4. **Política del bucket.** En Permisos → Política del bucket pego una política de lectura pública:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "LecturaPublica",
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::iaw-actividad21-3b-percyguitens/*"
  }]
}
```

Permite a cualquiera (`Principal: "*"`) leer (`s3:GetObject`) cualquier objeto del bucket (`/*`). No permite listar, escribir ni borrar.

![Bucket con la política editada y guardada](capturas3B/bucket-editado.png)

---

## 3. Primera subida: consola

El sitio compilado está en la máquina virtual, así que descargué la carpeta `_site` desde VS Code a mi equipo y, en Objetos → Cargar, arrastré su **contenido** para que `index.html` quede en la raíz del bucket.

📷 *Captura: lista de objetos subidos.*

### Comprobaciones en el endpoint

| Prueba | URL | Resultado |
|---|---|---|
| Portada | `/` | Correcta, con los tres posts |
| Publicación con imagen | `/rumania-castillo-de-bran/` | Correcta |
| Página interna | `/about/` | Correcta |
| Archivo | `/archive/` | Correcta |
| URL inexistente | `/esto-no-existe` | Muestra la página 404 del tema |

📷 *Una captura por cada prueba.*

> El endpoint de S3 es `http`, no `https`: el navegador lo marca como «No seguro». Es lo esperado porque este método no incluye certificado.

---

## 4. Segunda subida: AWS CLI

La CLI de AWS v2 está instalada en la máquina virtual y configurada con las credenciales temporales del Learner Lab (`~/.aws/credentials`, fuera del repositorio, y región `us-east-1`).

```bash
aws sts get-caller-identity
```

Como cambio visible, añadí una línea en la página «Sobre mí»: *Próximo destino en la lista: Islandia, para ver la aurora boreal.*

```bash
cd ~/actividad21-3A
rm -rf _site
bundle exec jekyll build --config _config.yml,_config.s3.yml
aws s3 sync _site/ s3://iaw-actividad21-3b-percyguitens --delete
```

`--delete` elimina del bucket los archivos que ya no existen en `_site`.

Antes del cambio, la página «Sobre mí» sin la línea nueva:

![Página Sobre mí antes del cambio](capturas3B/antes-about.png)

Salida de `aws s3 sync` con los archivos que se han actualizado:

![Salida del sync con la CLI](capturas3B/actualizacion-sync.png)

Después de sincronizar (recarga con Ctrl+F5), con la línea nueva ya visible:

![Página Sobre mí después del cambio](capturas3B/despues-about.png)

---

## 5. Incidencias y soluciones

**1. La web daba 404 tras la primera subida.**
Al subir por consola arrastré la carpeta `_site` completa en lugar de su contenido, por lo que `index.html` quedó dentro de `_site/` y no en la raíz del bucket. S3 no encontraba el documento de índice y devolvía un 404. Lo resolví subiendo de nuevo el contenido de `_site` directamente a la raíz; con `aws s3 sync _site/ s3://... --delete` se evita este error porque deja todo en la raíz y limpia lo sobrante.

**2. Amplify no disponible.**
El ejercicio pide usar AWS Amplify sin Git, pero mi cuenta del Learner Lab no tiene permisos para ese servicio. Sustituí Amplify por S3 como servidor web, manteniendo el planteamiento: sin Git, con una subida manual primero y otra con la CLI después.

**3. Archivos que sobraban en el sitio.**
La primera compilación incluía archivos del tema que no forman parte del sitio (`klise.gemspec`, `package.json`, `vercel.json`) y las capturas del repositorio. Los añadí a `exclude` en `_config.s3.yml`, recordando que ese `exclude` sustituye al del `_config.yml`.

---

## 6. Conclusión

Publicar en S3 obliga a configurar a mano lo que plataformas como Netlify hacen solas: ajustar `baseurl`, abrir el acceso público, activar el alojamiento web y escribir la política de lectura. A cambio, es un método muy transparente para entender cómo se sirve un sitio estático. Las limitaciones son claras: sin HTTPS, sin CDN y con la compilación y la subida hechas a mano.
