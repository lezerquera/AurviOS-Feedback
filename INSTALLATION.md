# AurviOS Beta 1 / Guía rápida · Quick guide

## Español

### Antes de instalar

AurviOS Beta 1 es una primera versión pública de evaluación, gratuita, basada en Arch Linux y KDE Plasma Wayland para equipos x86_64. Puedes explorar la sesión Live sin instalar. Haz una copia de seguridad de tus datos y conserva un medio de recuperación de tu sistema actual. Si tienes Windows u otro Linux en el mismo equipo, revisa cuidadosamente el disco y las particiones seleccionadas antes de confirmar cualquier cambio. La instalación y la elección de particiones se realizan con Calamares.

Se ha probado la instalación en máquinas virtuales y en el equipo de desarrollo. No existe todavía una matriz completa de compatibilidad ni un mínimo de hardware acreditado. Prueba primero tu gráfica, pantallas, audio, red y Bluetooth en la sesión Live. Secure Boot no está acreditado para esta beta.

### 1. Descarga y verifica

- [AurviOS Beta 1 ISO](https://downloads.aurvios.org/AurviOS-Beta-1-x86_64.iso) (3,54 GB).
- [Archivo SHA-256](https://downloads.aurvios.org/ISO.sha256).
- [Firma de la ISO](https://downloads.aurvios.org/AurviOS-Beta-1-x86_64.iso.sig).
- [Clave pública de lanzamiento](https://aurvios.org/aurvios-release.gpg).

En Linux, guarda los cuatro archivos en la misma carpeta y abre una terminal en ella:

```sh
sha256sum -c ISO.sha256
gpg --show-keys --with-fingerprint aurvios-release.gpg
gpgv --keyring "$PWD/aurvios-release.gpg" AurviOS-Beta-1-x86_64.iso.sig AurviOS-Beta-1-x86_64.iso
```

Huella primaria oficial: `5AD7 512D AA8D AC76 B338 8918 007A 9CBD 66E0 83E9`. Subclave de firma: `2A5F 8A0F 8707 5724 92AB 7F12 E0F8 21DF 4A5A A33E`. Comprueba las huellas y que ambas verificaciones sean satisfactorias. Si no coinciden, no instales y vuelve a descargar desde la web oficial.

En Windows puedes comprobar primero la suma SHA-256 con PowerShell:

```powershell
Get-FileHash .\AurviOS-Beta-1-x86_64.iso -Algorithm SHA256
```

Compara el resultado con el archivo oficial; para autenticar la firma necesitas una herramienta OpenPGP de confianza. SHA-256 por sí solo comprueba integridad; la firma y una clave autenticada comprueban el origen.

### 2. Arranca y prueba

Usa tu herramienta de creación de USB Live habitual siguiendo sus instrucciones. Si usas Ventoy, copia la ISO completa al USB Ventoy ya preparado. No necesitas unir fragmentos. Atención: preparar un USB de arranque por primera vez puede borrar sus datos. Selecciona el dispositivo correcto. Arranca desde el USB en el menú de arranque de tu equipo y prueba AurviOS. Si la sesión no funciona bien, no necesitas instalar para informar del problema.

**Credenciales de la sesión Live:** el inicio de sesión es automático. Si aparece una solicitud de contraseña, el usuario temporal es `capsule-live` y la contraseña es `aurvios` (minúsculas). `sudo` no requiere contraseña en esta sesión. Estas credenciales son únicamente del entorno Live, no de tu instalación.

### 3. Instala

Abre Calamares, elige idioma y zona horaria, revisa particiones y confirma únicamente si el resumen corresponde a lo que deseas conservar y cambiar. No selecciones borrar disco si quieres conservar otro sistema o información de ese disco. Al finalizar, reinicia y retira el USB cuando se indique. En la nueva sesión, Welcome te orienta. Las futuras actualizaciones se ofrecen mediante el sistema de paquetes y Aurvi Mind; revisa sus propuestas antes de autorizarlas. No es necesario reinstalar para cada actualización.

### 4. Cuéntanos tu experiencia

[GitHub – incidencias y sugerencias](https://github.com/lezerquera/AurviOS-Feedback/issues) · [X @AurviOS](https://x.com/AurviOS).

Indica si ocurrió en Live o ya instalado, qué equipo o componente relevante usas, qué estabas haciendo, qué esperabas y qué ocurrió. Distingue una incidencia reproducible de una impresión general. Si incluyes registros o capturas, elimina nombres personales, tokens y datos privados. Nunca publiques contraseñas ni claves.

## English

### Before installing

AurviOS Beta 1 is a free public evaluation release based on Arch Linux and KDE Plasma Wayland for x86_64 computers. Explore the Live session without installing first. Back up your files and keep recovery media for your current operating system. If you share a drive with Windows or another Linux installation, carefully review the selected disk and partitions before confirming any changes. Calamares handles installation and partition selection.

Installation has been tested in virtual machines and on the development PC. A comprehensive hardware compatibility matrix and validated minimum hardware requirements are not yet available. Test graphics, displays, audio, networking and Bluetooth in the Live session first. Secure Boot support has not been validated for this beta.

### 1. Download and verify

- [AurviOS Beta 1 ISO](https://downloads.aurvios.org/AurviOS-Beta-1-x86_64.iso) (3.54 GB).
- [SHA-256 checksum](https://downloads.aurvios.org/ISO.sha256).
- [ISO signature](https://downloads.aurvios.org/AurviOS-Beta-1-x86_64.iso.sig).
- [Release public key](https://aurvios.org/aurvios-release.gpg).

On Linux, save all four files in the same folder, then open a terminal in that folder:

```sh
sha256sum -c ISO.sha256
gpg --show-keys --with-fingerprint aurvios-release.gpg
gpgv --keyring "$PWD/aurvios-release.gpg" AurviOS-Beta-1-x86_64.iso.sig AurviOS-Beta-1-x86_64.iso
```

Official primary fingerprint: `5AD7 512D AA8D AC76 B338 8918 007A 9CBD 66E0 83E9`. Signing subkey: `2A5F 8A0F 8707 5724 92AB 7F12 E0F8 21DF 4A5A A33E`. Check the fingerprints and both verification results. If they do not match, do not install; download again from the official website.

On Windows, first check SHA-256 with PowerShell:

```powershell
Get-FileHash .\AurviOS-Beta-1-x86_64.iso -Algorithm SHA256
```

Compare the output with the published checksum. To authenticate the signature, use a trusted OpenPGP tool. SHA-256 alone checks integrity; the signature and an authenticated key establish origin.

### 2. Boot and explore

Use your usual Live USB creation tool according to its instructions. With an already-prepared Ventoy USB, copy the complete ISO onto it. There are no fragments to combine. Warning: preparing a bootable USB for the first time may erase its contents. Select the correct device. Boot the USB from your computer’s boot menu and explore AurviOS. If the Live session does not work well, you can report that without installing.

**Live session credentials:** sign-in is automatic. If a password is requested, the temporary username is `capsule-live` and the password is `aurvios` (lowercase). `sudo` does not require a password in this session. These credentials apply only to the Live environment, not your installed system.

### 3. Install

Open Calamares, choose your language and time zone, review the partitions and proceed only if the summary matches what you intend to preserve and change. Do not choose erase disk if you want to keep another OS or files on that disk. When installation completes, restart and remove the USB when prompted. Welcome introduces you to your new desktop. Future updates are available through the package system and Aurvi Mind; review proposed actions before approving them. Reinstalling for each update is not necessary.

### 4. Tell us about your experience

[GitHub – issues and suggestions](https://github.com/lezerquera/AurviOS-Feedback/issues) · [X @AurviOS](https://x.com/AurviOS).

Tell us whether the problem occurred in Live mode or after installation, your relevant hardware, what you were doing, what you expected and what happened. Separate reproducible issues from general feedback. Remove personal information, tokens and private data from screenshots and logs. Never post passwords or keys.
