# Ejercicio 2B. Blog Lagrange publicado en un bucket de AWS S3

**Alumno:** Percy Guitens
**Módulo:** Implantación de Aplicaciones Web (IAW)
**Sitio:** Apuntes de IAW (blog del ejercicio 2A, tema Lagrange)
**Bucket:** `iaw-actividad21-2b-percyguitens` (región `us-east-1`)
**Endpoint:** `http://iaw-actividad21-2b-percyguitens.s3-website-us-east-1.amazonaws.com`

El enunciado pide conectar el repositorio del ejercicio 2A a AWS Amplify para que cada `git push` compile y publique el sitio. En mi cuenta del Learner Lab no tengo permisos para usar Amplify, así que he publicado el mismo sitio en un bucket de **Amazon S3**, como en los ejercicios 1B y 3B: el sitio se compila en local y se sube ya generado.

---

## 1. Preparar el repositorio

### 1.1 Configuración para S3

El sitio del 2A se publica en GitHub Pages con `baseurl: "/actividad21-2A"`. En S3 el sitio vive en la raíz, así que `baseurl` debe ir vacío. Para no tocar el `_config.yml` original uso un archivo aparte, `_config.aws.yml`, que sobrescribe solo lo necesario:

```yaml
baseurl: ""
url: "http://iaw-actividad21-2b-percyguitens.s3-website-us-east-1.amazonaws.com"
exclude:
  - README.md
  - LICENSE.md
  - lagrange.gemspec
  - Gemfile
  - Gemfile.lock
  - vendor
  - docs
  - capturas2A
  - amplify.yml
```

> En Jekyll, la clave `exclude` de un segundo archivo de configuración **sustituye** a la del primero, no se suma. Por eso repito los excluidos originales y añado `docs` (la compilación para GitHub Pages), las capturas y `amplify.yml`.

📷 *Captura: contenido de `_config.aws.yml`.*

### 1.2 `amplify.yml`

Dejé preparado en la raíz el archivo que pide el enunciado, por si se pudiera usar Amplify:

```yaml
version: 1
frontend:
  phases:
    preBuild:
      commands:
        - ruby -v
        - gem install bundler
        - bundle config set path 'vendor/bundle'
        - bundle install
    build:
      commands:
        - JEKYLL_ENV=production bundle exec jekyll build --config _config.yml,_config.aws.yml
  artifacts:
    baseDirectory: _site
    files:
      - '**/*'
  cache:
    paths:
      - 'vendor/**/*'
```

### 1.3 Compilación y comprobaciones

```bash
cd ~/actividad21-2A
rm -rf _site
bundle exec jekyll build --config _config.yml,_config.aws.yml
ls _site/index.html _site/404.html
grep -o 'href="[^"]*about[^"]*"' _site/index.html | head -2
```

El enlace de «Sobre mí» sale como `/about.html`, sin el prefijo `/actividad21-2A`, lo que confirma que se ha aplicado `baseurl: ""`. En `_site` no aparecen `docs` ni las capturas.



---

## 2. Crear y configurar el bucket (consola web)

1. **Crear el bucket.** S3 → Crear bucket. Nombre `iaw-actividad21-2b-percyguitens`, región `us-east-1`.
   
2. **Acceso público.** En Permisos desactivo *Bloquear todo el acceso público* y confirmo el aviso.
   
3. **Alojamiento de sitios web estáticos.** En Propiedades lo activo, con documento de índice `index.html` y documento de error `404.html`.
   
4. **Política del bucket.** En Permisos → Política del bucket pego una política de lectura pública:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "LecturaPublica",
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::iaw-actividad21-2b-percyguitens/*"
  }]
}
```

Permite a cualquiera (`Principal: "*"`) leer (`s3:GetObject`) cualquier objeto del bucket (`/*`). No permite listar, escribir ni borrar.



---

## 3. Primera subida: consola

Descargué la carpeta `_site` desde VS Code a mi equipo y, en Objetos → Cargar, arrastré su **contenido** para que `index.html` quede en la raíz del bucket.



### Comprobaciones en el endpoint

| Prueba | URL | Resultado |
|---|---|---|
| Portada | `/` | Correcta |
| Publicación con imagen | `/publicar-blog-en-s3.html` | Correcta |
| Página interna | `/about.html` | Correcta |
| URL inexistente | `/esto-no-existe` | Muestra la página 404 |

📷 *Una captura por cada prueba.*

> El endpoint de S3 es `http`, no `https`: el navegador lo marca como «No seguro». Es lo esperado porque este método no incluye certificado.

---

## 4. Segunda subida: AWS CLI

Como cambio visible añadí una línea al final de la página «Sobre mí» (`menu/about.md`), recompilé y sincronicé con la CLI:

```bash
cd ~/actividad21-2A
rm -rf _site
bundle exec jekyll build --config _config.yml,_config.aws.yml
aws s3 sync _site/ s3://iaw-actividad21-2b-percyguitens --delete
```

`--delete` elimina del bucket los archivos que ya no existen en `_site`.



Salida de `aws s3 sync` con los archivos actualizados:

![Salida del sync con la CLI](capturas2B/sync.png)

Después de sincronizar (recarga con Ctrl+F5), con la línea nueva ya visible:

![Página Sobre mí después del cambio](capturas2B/despues-about.png)

---

## 5. Incidencias y soluciones

**1. Error de CORS al guardar la política.**
Pegué la política del bucket en el cuadro de **CORS** en lugar del de **Política del bucket**, ambos en la pestaña Permisos, y la consola respondió *«La configuración CORS debe escribirse en JSON válido: n is not iterable»*. CORS espera una lista (`[ ... ]`) y la política es un objeto (`{ ... }`). Cancelé sin guardar, dejé CORS vacío (no hace falta en este ejercicio) y pegué la política en su sitio.

**2. Credenciales caducadas de la CLI.**
`aws sts get-caller-identity` devolvió `ExpiredToken`. Las credenciales del Learner Lab son temporales; hay que copiar el bloque nuevo de *AWS Details* a `~/.aws/credentials` cada vez que se reinicia el laboratorio.

**3. Amplify no disponible.**
El ejercicio pide usar AWS Amplify, pero mi cuenta del Learner Lab no tiene permisos para ese servicio. Lo sustituí por S3 como servidor web; el repositorio incluye `amplify.yml` y `_config.aws.yml` preparados por si se pudiera usar.

---

## 6. Conclusión

La publicación en S3 obliga a configurar a mano lo que Amplify hace automáticamente: ajustar `baseurl`, abrir el acceso público, activar el alojamiento web y escribir la política de lectura. A cambio, es un método muy transparente. Sus limitaciones son claras: sin HTTPS, sin CDN y con la compilación y la subida hechas a mano.
