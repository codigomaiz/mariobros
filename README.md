# Album Mario — IT´S-A ME, MARIO!

Mini app para llevar el control del álbum de tarjetas (1–180 y M1–M44) con login de Google y guardado en Firebase Realtime Database.

## Configuración

1. Copia `firebase-config.example.js` como `firebase-config.js` y coloca los valores de tu proyecto de Firebase.
2. Sirve la carpeta con cualquier servidor estático (por ejemplo `npx http-server -p 8790`) y abre `http://localhost:8790`.
   El login con Google no funciona abriendo el archivo con `file://`.
3. Para publicar: `firebase deploy` (despliega hosting y las reglas de `database.rules.json`).

## Intercambios

En la pestaña **Intercambios** cada usuario tiene un código de 6 caracteres, un link y un QR.
Al abrir el álbum de otra persona se ve qué repetidas suyas te faltan y cuáles tuyas le faltan.
Puedes seleccionar las estampas que cambiaron y aplicar el cambio a tu álbum. Cada quien aplica su parte.
Si alguien lo activa, también aparece en el **mercado público**.

Datos en Realtime Database:
- `codes/{código}` → uid
- `shared/{uid}`: copia de tu álbum que ven quienes tienen tu código
- `market/{uid}`: solo si activas el mercado
- `users/{uid}/friends`: tus amigos guardados (privado)

Después de cambiar `database.rules.json`, publícalas con `firebase deploy --only database`.

### Probar con usuarios de prueba (emuladores)

Requiere Java (`brew install openjdk`; Homebrew no lo agrega al PATH):

```bash
PATH=/opt/homebrew/opt/openjdk/bin:$PATH firebase emulators:start --only hosting,auth,database
```

Abre `http://localhost:5050/?emu` para un usuario y `http://127.0.0.1:5050/?emu` para otro (cada dominio guarda su propia sesión).
Con `?emu`, el login te pide un correo de prueba y no toca los datos reales.
