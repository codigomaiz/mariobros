# Álbum de estampas — IT´S-A ME, MARIO!

Aplicación web para llevar el control de un álbum de estampas: cuáles ya pegaste, cuáles te faltan y cuáles tienes repetidas. También sirve para encontrar a otros coleccionistas y hacer intercambios.

Esta versión está hecha para el álbum **IT´S-A ME, MARIO!**, conocido como **el álbum amarillo de Mario de 2025**. Tiene dos secciones:

| Sección | Estampas |
|---|---|
| IT´S-A ME, MARIO! | 1 a 180 |
| A TRAVÉS DE LOS AÑOS | M1 a M44 |

El código **se puede reutilizar para cualquier otro álbum**: solo hay que cambiar los nombres de las secciones y cuántas estampas tiene cada una (ver [Usarlo para otro álbum](#usarlo-para-otro-álbum)).

<p align="center">
  <img src="docs/img/album.jpg" alt="Vista del álbum con estampas llenadas, faltantes y repetidas" width="640">
  <img src="docs/img/movil.jpg" alt="Vista del álbum en el celular" width="200">
</p>

## Qué puedes hacer

### Llevar tu álbum
- Cada estampa tiene tres estados: **me falta** (gris), **llenada** (verde) y **repetida** (amarillo, con el número de repetidas).
- Un clic en la estampa suma una; el botón **−** resta una.
- Filtros: *Todas*, *Llenadas*, *Me faltan* y *Repetidas*.
- Inicias sesión con Google y tu álbum se guarda en la nube: lo ves igual en el celular y en la computadora.
- **Exportar** la lista del filtro activo como texto simple, para que otra persona la entienda de un vistazo:

  ```
  4, 11, 12, M7
  ```

### Intercambiar estampas
- Cada usuario tiene un **código** de 6 caracteres, un **link** y un **QR** para compartir.
- Al abrir el álbum de otra persona ves dos listas:
  - **Te puede dar**: sus repetidas que a ti te faltan.
  - **Tú le puedes dar**: tus repetidas que a él o ella le faltan.
- Seleccionas las estampas del cambio y tocas **Aplicar a mi álbum**: las que recibes pasan a llenadas y las que das se descuentan de tus repetidas. Cada quien aplica su parte en su propio álbum.
- Puedes **guardar amigos**, mandar la propuesta por **WhatsApp** y, si quieres, aparecer en el **mercado público** para que otros coleccionistas te encuentren.

<p align="center">
  <img src="docs/img/intercambios.jpg" alt="Pestaña de intercambios con código, amigos y mercado público" width="420">
  <img src="docs/img/match.jpg" alt="Estampas que se pueden intercambiar con otro usuario" width="420">
</p>

## Tecnología

- HTML, CSS y JavaScript sin frameworks ni compilación: todo vive en `index.html`.
- [Bootstrap 5](https://getbootstrap.com/) y Bootstrap Icons.
- [Firebase](https://firebase.google.com/): Authentication (Google), Realtime Database y Hosting.

## Instalación

Necesitas [Node.js](https://nodejs.org/) y la herramienta de Firebase:

```bash
npm install -g firebase-tools
```

```bash
firebase login
```

### Retomar el proyecto que ya existe

Si el proyecto de Firebase ya está creado y solo vas a trabajar desde otra computadora:

1. Clona el repositorio:

   ```bash
   git clone https://github.com/codigomaiz/mariobros.git
   ```

2. Recupera la configuración, que no está en el repositorio porque `firebase-config.js` se ignora en git: en la [consola de Firebase](https://console.firebase.google.com/) abre el proyecto → ⚙️ **Configuración del proyecto** → **Tus apps** → la app web → **Configuración del SDK** (opción *Config*). Copia `firebase-config.example.js` como `firebase-config.js` y pega esos valores.
3. `firebase login` con la cuenta de Google dueña del proyecto y `firebase use --add` para elegirlo; eso crea `.firebaserc`, que no se sube a git.
4. Pruébalo en local y publica como en los pasos 4 y 5 de abajo.

Si usas otro dominio que no sea `localhost` o `*.web.app`, agrégalo en **Authentication → Configuración → Dominios autorizados** para que funcione el login con Google.

### Proyecto nuevo

1. Crea un proyecto en la [consola de Firebase](https://console.firebase.google.com/) y:
   - activa **Authentication → Método de acceso → Google**;
   - crea una **Realtime Database**.
2. Copia `firebase-config.example.js` como `firebase-config.js` y pon los datos de tu proyecto (Configuración del proyecto → Tus apps).
3. Ejecuta `firebase use --add` y elige tu proyecto; eso crea `.firebaserc` (no se sube a git).
4. Pruébalo en local:

   ```bash
   firebase emulators:start --only hosting
   ```

   y abre `http://localhost:5050`. El login con Google no funciona si abres el archivo directamente (`file://`).
5. Publica el sitio y las reglas de la base de datos:

   ```bash
   firebase deploy
   ```

### Probar con usuarios de prueba

Con los emuladores de Firebase puedes probar intercambios entre dos usuarios sin tocar los datos reales. Requiere Java (en macOS: `brew install openjdk`).

```bash
PATH=/opt/homebrew/opt/openjdk/bin:$PATH firebase emulators:start --only hosting,auth,database
```

Abre `http://localhost:5050/?emu` para un usuario y `http://127.0.0.1:5050/?emu` para otro (cada dirección guarda su propia sesión). Con `?emu`, el inicio de sesión te pide un correo de prueba.

## Usarlo para otro álbum

1. En `index.html`, cambia las secciones en el objeto `SECTIONS`:

   ```js
   const SECTIONS = {
     main:  { title: "IT´S-A ME, MARIO!",   total: 180, prefix: "",  icon: "bi-star-fill" },
     years: { title: "A TRAVÉS DE LOS AÑOS", total: 44,  prefix: "M", icon: "bi-hourglass-split" }
   };
   ```

   - `title`: nombre de la sección.
   - `total`: cuántas estampas tiene.
   - `prefix`: letra antes del número (`"M"` para M1–M44, o `""` si no lleva).
   - `icon`: cualquier icono de [Bootstrap Icons](https://icons.getbootstrap.com/).
2. Cambia los textos visibles del álbum: el `<title>`, el encabezado `<h1>`, las pestañas de sección y el saludo de la propuesta por WhatsApp (busca `IT´S-A ME, MARIO!`).
3. Si cambias los nombres internos de las secciones (`main`, `years`) o agregas más, actualízalos también en `database.rules.json`, donde dice `$section == 'main' || $section == 'years'`.
4. Ajusta los colores en las variables `--mario-*` al inicio del `<style>`.

## Cómo se guardan los datos

| Ruta en Realtime Database | Contenido | Quién la lee |
|---|---|---|
| `users/{uid}/counts` | Tu álbum: 0 = falta, 1 = llenada, 2 o más = repetida | Solo tú |
| `users/{uid}/friends` | Tus amigos guardados | Solo tú |
| `codes/{código}` | A qué usuario pertenece cada código | Quien conoce el código |
| `shared/{uid}` | Copia de tu álbum para intercambiar | Quien tiene tu código |
| `market/{uid}` | Tu nombre en el mercado, si lo activas | Usuarios con sesión |

Las reglas en `database.rules.json` impiden que alguien lea tu álbum privado, modifique el de otra persona o use un código ajeno.

## Licencia

Código por **Alberto Hernández Angel** ([codigomaiz](https://github.com/codigomaiz)), bajo la licencia [Creative Commons Atribución-NoComercial-CompartirIgual 4.0 Internacional (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.es).

[![Licencia CC BY-NC-SA 4.0](https://licensebuttons.net/l/by-nc-sa/4.0/88x31.png)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.es)

Puedes copiarlo, modificarlo y adaptarlo para otros álbumes, siempre que:

- **Atribución**: des crédito al autor original y enlaces a este repositorio y a la licencia.
- **No comercial**: no lo uses con fines comerciales, ni el original ni tus versiones.
- **Compartir igual**: compartas tus versiones bajo esta misma licencia, para que también puedan editarse y nunca se comercialicen.

Detalles en [LICENSE](LICENSE).

*IT´S-A ME, MARIO!*, Mario y sus personajes son marcas de sus respectivos dueños. Este es un proyecto de aficionados, sin relación con Nintendo ni con la editorial del álbum. La licencia aplica solo al código de este repositorio.
