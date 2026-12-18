<p align="center">
  <img src="res/128x128.png" width="96" alt="Icono de Nullpoint">
</p>

<h1 align="center">Nullpoint</h1>

<p align="center">
  Una app de escritorio remoto personalizada, basada en <a href="https://github.com/rustdesk/rustdesk">RustDesk</a>.<br>
  <a href="README.md">English</a> · <a href="README.pt-BR.md">Português</a> · <b>Español</b>
</p>

---

## Acerca de

Nullpoint es un fork de RustDesk 1.5.5 con un aspecto propio, configurado y probado para el acceso desatendido en Linux con Wayland. Mantiene el protocolo de RustDesk, así que se conecta con clientes RustDesk normales en ambos sentidos.

> Nullpoint es un proyecto independiente. No tiene relación oficial con RustDesk ni con Purslane Tech Pte. Ltd.

## Qué cambia respecto a RustDesk

- **Identidad visual:** icono y logo nuevos, una paleta morada en el tema oscuro, un tema claro en lila suave y avisos morados.
- **Nombre Nullpoint en toda la interfaz:** título de la ventana, bandeja, página Acerca de y todas las traducciones. Los textos que hablan del RustDesk real (su red pública, RustDesk Server Pro, los créditos) conservan el nombre original.
- **Acceso desatendido en Wayland:** usa la captura de pantalla DRM/KMS de RustDesk (libdrmtap), así que se puede acceder al equipo sin nadie delante: con la sesión abierta, con la pantalla bloqueada y en la pantalla de inicio de sesión después de reiniciar.
- **Sin avisos de actualización de RustDesk:** Nullpoint todavía no tiene un canal de actualizaciones propio, por eso la comprobación de actualizaciones de RustDesk está desactivada.
- **Créditos en la página Acerca de:** "Basado en RustDesk", la licencia y un enlace a este código fuente.

Los identificadores técnicos (nombre del paquete, ejecutable, carpeta de configuración, servicio del sistema) siguen siendo `rustdesk` a propósito. Cambiarlos rompería la compatibilidad y haría más difícil seguir las actualizaciones de RustDesk.

## Probado en

- Ubuntu 26.04 LTS (GNOME, sesión Wayland)
- AMD Radeon 610M con Mesa 26.2, libdrmtap 0.6.1
- Conexiones desde RustDesk 1.4.9 en Android

## Cómo compilar

Nullpoint se compila igual que RustDesk. Primero instala las dependencias de la [guía de compilación de RustDesk](https://rustdesk.com/docs/en/dev/build/), además de `meson` y `ninja` para libdrmtap, y `flutter_rust_bridge_codegen` 1.80.1 con `cargo-expand` (las versiones exactas están en `.github/workflows/bridge.yml`). Después:

```bash
git clone --recurse-submodules https://github.com/KawaDavid/nullpoint.git
cd nullpoint

# El proyecto usa Flutter 3.24.5
export PATH="/ruta/a/flutter-3.24.5/bin:$PATH"
# Necesario con GCC 15
export CXXFLAGS="-include cstdint"

# Genera el puente entre Rust y Flutter (también necesario después de cada sincronización con RustDesk)
(cd flutter && flutter pub get)
flutter_rust_bridge_codegen --rust-input ./src/flutter_ffi.rs \
  --dart-output ./flutter/lib/generated_bridge.dart \
  --c-output ./flutter/macos/Runner/bridge_generated.h

python3 build.py --flutter
```

Esto genera `rustdesk-1.5.5.deb`. La captura DRM viene incluida por defecto; con `--no-drm` se compila sin ella.

## Cómo instalar

```bash
sudo apt install ./rustdesk-1.5.5.deb
```

El paquete reemplaza una instalación normal de `rustdesk` y también el paquete antiguo `rustdesk-unattended-wayland`. La app aparece como Nullpoint en el menú de aplicaciones. Si la barra lateral muestra un icono genérico justo después de instalar, cierra la sesión y vuelve a entrar.

## Cómo configurar el acceso desatendido

1. Instala el paquete de arriba. El servicio del sistema se inicia solo.
2. En la pantalla de inicio, haz clic en **Habilitar** en el aviso sobre Wayland para activar la captura de pantalla DRM. El aviso desaparece cuando está activa.
3. Ve a **Ajustes → Seguridad**, desbloquea los ajustes de seguridad, define una contraseña permanente fuerte (12 caracteres o más) y elige aceptar sesiones mediante contraseña.
4. Activa la autenticación de dos factores.
5. Comprueba que el servicio esté en marcha:

   ```bash
   systemctl is-active rustdesk    # debe mostrar "active"
   systemctl is-enabled rustdesk   # debe mostrar "enabled"
   ```

## Comportamientos conocidos

- **Pantalla de inicio de sesión:** al conectarte en la pantalla de inicio de sesión después de reiniciar, la conexión se corta cuando el usuario entra en su cuenta ("Connection reset by peer"). Basta con volver a conectar y funciona con normalidad.
- **Detener el servicio:** el botón Detener en los Ajustes y la opción de detener en la bandeja apagan y desactivan el servicio, y el acceso desatendido deja de funcionar. La app guarda esta elección en su configuración como `stop-service = 'Y'`, y el servicio sigue apagándose solo mientras esté ahí, incluso después de reinstalar el paquete. Para volver a activarlo, ve a **Ajustes → General → Servicio**. Si el servicio sigue desactivado, cierra la app y corrige la opción a mano:

   ```bash
   pkill -u "$USER" -x rustdesk
   sudo sed -i "s/^stop-service = 'Y'/stop-service = 'N'/" /root/.config/rustdesk/RustDesk2.toml ~/.config/rustdesk/RustDesk2.toml
   sudo systemctl enable --now rustdesk
   ```

## Seguridad

Quien tenga tu ID y tu contraseña puede controlar tu equipo. Usa una contraseña fuerte y la autenticación de dos factores, y nunca compartas capturas que muestren ambos.

Nullpoint está basado en RustDesk 1.5.5 y no recibe automáticamente las correcciones de seguridad de RustDesk. Estas llegan cuando este fork se sincroniza con el proyecto original.

## Licencia y créditos

Nullpoint usa la licencia [GNU AGPL-3.0](LICENCE), la misma que RustDesk. El código original es copyright de Purslane Tech Pte. Ltd. y de los colaboradores de RustDesk. El nombre RustDesk pertenece a sus dueños y aparece aquí solo para dar crédito al proyecto original.
