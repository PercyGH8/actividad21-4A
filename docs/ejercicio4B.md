# Ejercicio 4B. Documentación MkDocs en S3 (y CloudFront)

**Alumno:** Percy Guitens
**Módulo:** Implantación de Aplicaciones Web (IAW)
**Sitio:** Documentación de la Actividad 2.1 (MkDocs con el tema Material)
**Bucket:** `iaw-actividad21-4b-percyguitens` (región `us-east-1`)
**Endpoint:** `http://iaw-actividad21-4b-percyguitens.s3-website-us-east-1.amazonaws.com`

El enunciado pide subir la documentación del ejercicio 4A a un bucket S3 público y servirla de dos formas: con Amplify (parte A) y con una distribución de CloudFront (parte B). La publicación en S3 la he completado; **ni Amplify ni CloudFront han podido hacerse**, porque mi usuario del Learner Lab no tiene permisos para esos servicios (ver apartado de incidencias).

---

## 1. Compilar la documentación

El enunciado pide dejar `site_url` vacío al compilar. Mi `mkdocs.yml` lo tiene definido para GitHub Pages, así que creé un segundo archivo que lo hereda y lo vacía, sin tocar el original:

```yaml
INHERIT: mkdocs.yml
site_url: ""
```

Lo guardé como `mkdocs-s3.yml` y compilé en `nodo-1`, con el entorno virtual `actividad21-4A` activado:

```bash
cd ~/actividad21-4A
source ~/entornos/actividad21-4A/bin/activate
mkdocs build --clean -f mkdocs-s3.yml
ls site
ls site/index.html site/404.html
```

El resultado queda en la carpeta `site/`, con `index.html`, `404.html`, las páginas de los ejercicios y sus capturas.

📷 *Captura: contenido de `mkdocs-s3.yml` y salida de `mkdocs build`.*

---

## 2. Bucket público

1. **Crear el bucket.** S3 → Crear bucket, con nombre `iaw-actividad21-4b-percyguitens` y región `us-east-1`.
   📷 *Captura.*
2. **Acceso público.** En Permisos desactivo *Bloquear todo el acceso público* y confirmo el aviso.
   📷 *Captura.*
3. **Alojamiento web estático.** En Propiedades lo activo, con índice `index.html` y error `404.html`.
   📷 *Captura, con el punto de enlace del sitio web.*
4. **Política de lectura pública** en Permisos → Política del bucket:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "LecturaPublica",
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::iaw-actividad21-4b-percyguitens/*"
  }]
}
```

Permite a cualquiera (`Principal: "*"`) leer (`s3:GetObject`) cualquier objeto del bucket (`/*`). No permite listar, escribir ni borrar.

📷 *Captura de la política guardada.*

---

## 3. Subir la documentación con la CLI

La CLI de AWS v2 está instalada en `nodo-1` y configurada con las credenciales temporales del Learner Lab (`~/.aws/credentials`, fuera de cualquier repositorio). Primero comprobé la identidad y después sincronicé:

```bash
aws sts get-caller-identity
aws s3 sync site/ s3://iaw-actividad21-4b-percyguitens --delete
```

📷 *Captura: `get-caller-identity` y salida del `sync`.*

### Comprobación en el endpoint de S3

Abrí `http://iaw-actividad21-4b-percyguitens.s3-website-us-east-1.amazonaws.com` y comprobé la portada y las páginas de los ejercicios 1B, 2B y 3B, con sus imágenes.

📷 *Captura de la portada y de una página con imágenes.*

> El endpoint de S3 es `http`, no `https`: el navegador lo marca como «No seguro». Es lo esperado: S3 como sitio web no admite HTTPS por sí solo.

---

## 4. Parte A: el bucket alimenta a Amplify

**No realizada.** Amplify → Crear aplicación → Amazon S3 requiere permisos sobre Amplify que mi cuenta del Learner Lab no tiene.

📷 *Captura del error o de la limitación, si se tiene.*

Lo que pedía el enunciado en esta parte era copiar la política del bucket tras conectar Amplify y explicar cada regla. Como la conexión no se ha podido hacer, no hay una regla de Amplify que analizar; la política del bucket que sí existe es la de lectura pública del apartado 2.

---

## 5. Parte B: CloudFront delante del bucket

**No realizada: error de permisos.** Preparé la distribución con los datos que pedía el enunciado:

- **Origen:** el endpoint de sitio web del bucket (`iaw-actividad21-4b-percyguitens.s3-website-us-east-1.amazonaws.com`), pegado a mano y no el bucket que sugiere el desplegable, con tipo de origen *Other*.
- **Protocolo del origen:** solo HTTP, porque el endpoint web de S3 no admite HTTPS.
- **Política de protocolo del visor:** redirigir HTTP a HTTPS.
- **WAF:** desactivado.

Al pulsar *Create distribution*, la consola devolvió:

```
User: arn:aws:sts::194350525698:assumed-role/voclabs/user5449850=pguitensh01@educantabria.es
is not authorized to perform: cloudfront:CreateDistribution on resource:
arn:aws:cloudfront::194350525698:distribution/* because no identity-based policy
allows the cloudfront:CreateDistribution action
```

📷 *Captura de la configuración del origen (Other, endpoint, HTTP only).*
📷 *Captura del error de permisos.*

El error indica que la política del rol del laboratorio no incluye esa acción, así que no se puede resolver desde mi cuenta. Se lo he comunicado al profesor.

### Qué se esperaba comprobar (no probado)

El apartado «Actualizar en los dos sitios» busca mostrar la diferencia entre el endpoint de S3 y CloudFront: S3 sirve el cambio al instante, pero CloudFront guarda copias en caché y puede seguir enseñando la versión anterior hasta que caduque o se invalide. **Esta parte no la he podido comprobar** porque no tengo la distribución.

---

## 6. Actualizar el sitio en S3

Sí he podido hacer la parte de actualización sobre el bucket. Añadí una línea a la portada, recompilé y sincronicé:

```bash
cd ~/actividad21-4A
mkdocs build --clean -f mkdocs-s3.yml
aws s3 sync site/ s3://iaw-actividad21-4b-percyguitens --delete
```

📷 *Captura de la salida del `sync`.*
📷 *Captura de la portada en el endpoint con el cambio ya visible (recarga con Ctrl+F5).*

---

## 7. Incidencias y soluciones

**1. Amplify y CloudFront sin permisos.**
Mi usuario del Learner Lab no puede usar Amplify ni crear distribuciones de CloudFront (`cloudfront:CreateDistribution`). Al no poder resolverse desde mi cuenta, documento lo que preparé y el error, y se lo comunico al profesor.

**2. Compilar con `site_url` vacío sin perder el de GitHub Pages.**
Mi `mkdocs.yml` tiene `site_url` para GitHub Pages. En lugar de editarlo y volver a cambiarlo, uso `mkdocs-s3.yml` con `INHERIT`, que hereda toda la configuración y solo vacía `site_url` para la compilación de S3.

**3. Credenciales de la CLI en una máquina nueva.**
`nodo-1` no tenía la CLI ni las credenciales. Instalé la CLI v2 y copié el bloque de *AWS Details* del Learner Lab a `~/.aws/credentials`. Esas credenciales son temporales y hay que renovarlas cuando el laboratorio se reinicia.

---

## 8. Conclusión

La publicación en S3 con la CLI funciona bien para una documentación estática, aunque sin HTTPS ni caché. Poner delante CloudFront resolvería ambas limitaciones, pero en el Learner Lab no está disponible con mi usuario, igual que Amplify. Lo que se ha podido comprobar es el flujo de compilar con MkDocs, sincronizar con `aws s3 sync` y verificar el cambio en el endpoint.
