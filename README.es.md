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

Nullpoint es un fork de RustDesk 1.5.0 con un aspecto propio y una compilación pensada para el acceso desatendido en Linux con Wayland. Mantiene el protocolo de RustDesk, así que se conecta con clientes RustDesk normales en ambos sentidos.

> Nullpoint es un proyecto independiente. No tiene relación oficial con RustDesk ni con Purslane Tech Pte. Ltd.

## Qué cambia respecto a RustDesk

- **Identidad visual:** icono y logo nuevos, una paleta morada en el tema oscuro y un tema claro en lila suave.
- **Nombre Nullpoint en toda la interfaz:** título de la ventana, bandeja, página Acerca de y todas las traducciones. Los textos que hablan del RustDesk real (su red pública, RustDesk Server Pro, los créditos) conservan el nombre original.
- **Acceso desatendido en Wayland:** la compilación usa captura de pantalla DRM/KMS (libdrmtap), así que se puede acceder al equipo sin nadie delante: con la sesión abierta, con la pantalla bloqueada y en la pantalla de inicio de sesión después de reiniciar.
- **Sin avisos de actualización de RustDesk:** Nullpoint todavía no tiene un canal de actualizaciones propio, por eso los avisos de nuevas versiones de RustDesk están desactivados.
- **Créditos en la página Acerca de:** "Basado en RustDesk", la licencia y un enlace a este código fuente.

Los identificadores técnicos (nombre del paquete, ejecutable, carpeta de configuración, servicio del sistema) siguen siendo `rustdesk` a propósito. Cambiarlos rompería la compatibilidad y haría más difícil seguir las actualizaciones de RustDesk.

## Probado en

- Ubuntu 26.04 LTS (GNOME, sesión Wayland)
- AMD Radeon 610M con Mesa 26.2
- Conexiones desde RustDesk 1.4.9 en Android

## Cómo compilar

Nullpoint se compila igual que RustDesk. Primero instala las dependencias de la [guía de compilación de RustDesk](https://rustdesk.com/docs/en/dev/build/), además de `meson` y `ninja` para libdrmtap. Después:

```bash
git clone --recurse-submodules https://github.com/KawaDavid/nullpoint.git
cd nullpoint

# El proyecto usa Flutter 3.24.5
export PATH="/ruta/a/flutter-3.24.5/bin:$PATH"
# Necesario con GCC 15
export CXXFLAGS="-include cstdint"

python3 build.py --flutter --drm
```

Esto genera `rustdesk-unattended-wayland-1.5.0.deb`. Sin `--drm` se obtiene `rustdesk-1.5.0.deb`, una compilación normal sin acceso desatendido en Wayland.

## Cómo instalar

```bash
sudo apt install ./rustdesk-unattended-wayland-1.5.0.deb
```

El paquete reemplaza una instalación normal de `rustdesk`. La app aparece como Nullpoint en el menú de aplicaciones.

## Cómo configurar el acceso desatendido

1. Instala el paquete con DRM de arriba. El servicio del sistema se inicia solo.
2. Abre Nullpoint, ve a **Ajustes → Seguridad** y desbloquea los ajustes de seguridad.
3. Define una contraseña permanente fuerte (12 caracteres o más) y elige aceptar sesiones mediante contraseña.
4. Activa la autenticación de dos factores.
5. Comprueba que el servicio esté en marcha:

   ```bash
   systemctl is-active rustdesk   # debe mostrar "active"
   ```

## Comportamientos conocidos

- **Pantalla de inicio de sesión:** al conectarte en la pantalla de inicio de sesión después de reiniciar, la conexión se corta cuando el usuario entra en su cuenta ("Connection reset by peer"). Basta con volver a conectar y funciona con normalidad.
- **Aviso sobre Wayland:** la pantalla de inicio todavía muestra el aviso de RustDesk que dice que el soporte de Wayland es experimental. Con la compilación DRM, el acceso desatendido funciona en Wayland de todos modos.

## Seguridad

Quien tenga tu ID y tu contraseña puede controlar tu equipo. Usa una contraseña fuerte y la autenticación de dos factores, y nunca compartas capturas que muestren ambos.

Nullpoint está basado en RustDesk 1.5.0 y no recibe automáticamente las correcciones de seguridad de RustDesk. Estas llegan cuando este fork se sincroniza con el proyecto original.

## Licencia y créditos

Nullpoint usa la licencia [GNU AGPL-3.0](LICENCE), la misma que RustDesk. El código original es copyright de Purslane Tech Pte. Ltd. y de los colaboradores de RustDesk. El nombre RustDesk pertenece a sus dueños y aparece aquí solo para dar crédito al proyecto original.
