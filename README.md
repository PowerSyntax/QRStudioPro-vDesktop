# QRStudioPro vDesktop

Cliente de escritorio de [QRStudioPro](https://qrstudiopro.pxio.top), construido con Tauri 2 y Rust. Carga la aplicación web oficial y requiere conexión a Internet.

## Compilación

Instala Rust, las dependencias de sistema de Tauri 2 y ejecuta `cargo install tauri-cli --version '^2' --locked`, seguido de `cargo tauri build` desde la raíz.

## CI

[GitHub Actions](https://github.com/PowerSyntax/QRStudioPro-vDesktop/actions) compila para Linux, Windows y macOS. Los paquetes se descargan como artefactos de cada ejecución exitosa.

## Licencia

[0BSD](LICENSE). Las dependencias conservan sus propias licencias.
