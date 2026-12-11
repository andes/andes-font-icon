# Webfont - Andes Desing Icons

Webfont de [Andes Design Icons](https://www.andes.gob.ar).

```
npm install @andes/icons
```

## Uso

Agregar en style.scss:

```scss
$adi-font-path: '~@andes/icons/fonts/';
@import '~@andes/icons/scss/andes-icons';
```

```html
<i class="adi adi-rup-semantic-plan">
```

## Agregar nuevo ícono

Diseñar los íconos [siguiendo esta guía](https://github.com/fontello/fontello/wiki/How-to-use-custom-images#importing-svg-images)

1. Instalar y correr Docker.

2. Sobre la consola, realizar: `npm run server`. Esta acción corre fontello en el navegador, se abre automáticamente en http://localhost:3000.

3. En fontello agregar íconos, cambiar configuraciones (nombres, etc).

4. Descargar el archivo config.json (dropdown rojo "Download webfont", arriba a la derecha) y reemplazarlo en la raíz de proyecto.

5. Considerar que fontello no se este ejecutando y sobre la consola, realizar: `npm run build`. Regenerar todo el paquete de íconos (lo hace usando el archivo config.json, previamente descargado).


6. Hacer commit de los cambios y abrir un pull request con un título en formato [conventional commit](#conventional-commits), por ejemplo `feat: agrega íconos de laboratorio`.

7. Al mergear a `master`, la versión se calcula y se publica sola. No hay que tocar `package.json`, crear tags ni correr `npm publish`.

## Publicación

La publicación la hace GitHub Actions (`.github/workflows/publish.yml`) con [Trusted Publishing](https://docs.npmjs.com/trusted-publishers) de npm: no hay tokens ni credenciales de npm.

**Prod.** Cada merge a `master` corre semantic-release:

1. Lee los commits desde el último release y calcula la versión.
2. Si hay un `feat:`, `fix:` o `BREAKING CHANGE`, crea el tag `icons-vX.Y.Z` y el release en GitHub.
3. Publica esa versión en npm con el dist-tag `latest`.

Si el merge es `ci:`, `docs:`, `chore:`, etc., no se publica nada.

**Dev.** Para probar un cambio antes de mergear, ponerle el label `publish-dev` al pull request. Publica un prerelease `X.Y.Z-dev.<PR>.<run>` con el dist-tag `dev` (`npm install @andes/icons@dev`) y no toca `latest`. Se vuelve a publicar con cada push al PR.

`package.json` no se actualiza: la versión se fija al publicar, por eso en el repo queda en `1.1.30`. El tag base es `icons-v1.1.30` y `.releaserc.json` usa el formato `icons-v${version}`.

## Versionado semántico

La versión tiene la forma `MAJOR.MINOR.PATCH` (por ejemplo `1.2.3`):

| Parte | Cuándo sube | Ejemplo |
|---|---|---|
| `PATCH` | Arreglos que no cambian la API | Se corrige un ícono mal dibujado: `1.1.30` → `1.1.31` |
| `MINOR` | Funcionalidad nueva compatible | Se agregan íconos: `1.1.30` → `1.2.0` |
| `MAJOR` | Cambios que rompen compatibilidad | Se renombra o elimina un ícono: `1.1.30` → `2.0.0` |

Al subir una parte, las de la derecha vuelven a cero.

## Conventional commits

El título del PR (que con squash merge es el mensaje del commit) define qué versión sale. El formato es `tipo(scope opcional): descripción`, con el tipo en minúscula. El check `pr-title.yml` falla si no se respeta.

| Tipo | Versión | Cuándo usarlo |
|---|---|---|
| `fix:` | patch | Corrección de un ícono o de un bug |
| `feat:` | minor | Íconos nuevos o funcionalidad nueva |
| `feat!:` o `BREAKING CHANGE:` en el cuerpo | major | Se renombra o elimina algo existente |
| `ci:`, `docs:`, `chore:`, `refactor:` | no publica | Cambios que no afectan el paquete |

Ejemplos:

```
feat: agrega íconos de laboratorio
fix: corrige el trazo del ícono de receta
feat!: renombra adi-rup-plan a adi-rup-semantic-plan
docs: actualiza el README
```
