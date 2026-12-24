# obs-overlays

Overlays transparentes para **OBS** (**Cuenta atrás** y **Marcador**) y panel de control unificado para móvil y PC, protegidos con **Firebase Auth** y **Firebase Realtime Database**.

> Los repositorios antiguos `CuentaAtras` y `marcador` se mantienen intactos como respaldo hasta confirmar que OBS funciona correctamente con estas URLs.

## URLs públicas (GitHub Pages)

- **Panel de control (móvil / PC):** https://tonikukoc07.github.io/obs-overlays/
- **Overlay Contador OBS:** https://tonikukoc07.github.io/obs-overlays/contador.html
- **Overlay Marcador OBS (vertical):** https://tonikukoc07.github.io/obs-overlays/marcador.html
- **Overlay Marcador OBS (horizontal):** https://tonikukoc07.github.io/obs-overlays/marcador.html?layout=horizontal

## Seguridad — Reglas de Firebase Realtime Database

La configuración web de Firebase en el cliente es pública. La protección real se aplica en **Firebase Console → Realtime Database → Rules**, sustituyendo `TU_UID_DE_FIREBASE_AUTH` por el UID del usuario autorizado en **Authentication → Users**:

```json
{
  "rules": {
    ".read": false,
    ".write": false,
    "contador": {
      ".read": true,
      ".write": "auth != null && auth.uid === 'TU_UID_DE_FIREBASE_AUTH'"
    },
    "marcador": {
      ".read": true,
      ".write": "auth != null && auth.uid === 'TU_UID_DE_FIREBASE_AUTH'"
    }
  }
}
```

### Pasos recomendados en Firebase Console
1. Activa el proveedor **Correo electrónico/contraseña** en **Authentication → Sign-in method**.
2. Crea tu usuario administrador en **Authentication → Users** y copia su **UID**.
3. Publica las reglas JSON anteriores en **Realtime Database → Rules**.
4. Añade `tonikukoc07.github.io` en **Authentication → Settings → Authorized domains**.
5. Si no existe aún, los nodos `/contador` y `/marcador` se crearán automáticamente al pulsar **Reiniciar** o **+1** desde el panel una vez iniciada sesión.

## Estructura

- `index.html`: panel oscuro responsive con inicio de sesión persistente, vista previa en vivo, controles de `/contador` y `/marcador` y personalización en tiempo real de colores (texto/números y borde) y grosor del borde (`0`–`12 px`) con restauración al formato por defecto.
- `contador.html`: overlay OBS transparente que lee únicamente `/contador` (`MM:SS` / `HH:MM:SS`, protegido frente a `NaN:NaN`, colores y grosor del borde configurables).
- `marcador.html`: overlay OBS transparente que lee únicamente `/marcador` (soporta `?layout=horizontal`, colores y grosor del borde configurables).
- `.github/workflows/ci.yml`: validación automática con `node --check` sobre los `<script type="module">` de los 3 HTML.

## Validación local

Extrae cada `<script type="module">` a un `.mjs` temporal y ejecuta `node --check archivo.mjs`.
