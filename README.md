# harvy-arch-packages

Personal Arch Linux `PKGBUILD` recipes for `x86_64`:

- `antigravity`
- `claude-code`
- `google-chrome`
- `session-manager-plugin`
- `visual-studio-code-bin`

The binary packages are published in
[`harvy-pacman-repo`](https://github.com/HarCar/harvy-pacman-repo/releases).

Detailed maintenance and recovery instructions live in the main workstation
repository: [`harvy-arch-workstation`](https://github.com/HarCar/harvy-arch-workstation).

---

## Actualización automática (`update-packages.sh`)

El repositorio incluye un script para automatizar todo el proceso de verificación, actualización de `PKGBUILD`, cálculo de sumas de verificación, compilación con `makepkg`, firma GPG, regeneración de base de datos de Pacman (`repo-add`), subida a GitHub Releases y limpieza de archivos temporales y de las versiones antiguas locales que ya tienen copia en GitHub.

### Uso común

1. **Comprobar si hay versiones nuevas (sin modificar nada):**
   ```bash
   ./update-packages.sh --check
   ```

2. **Actualización interactiva (detecta upstream y pide confirmación):**
   ```bash
   ./update-packages.sh
   ```

3. **Actualizar todo automáticamente sin preguntar:**
   ```bash
   ./update-packages.sh --yes
   ```

4. **Actualizar solo un paquete específico:**
   ```bash
   ./update-packages.sh google-chrome
   ```

5. **Especificar versiones manualmente:**
   ```bash
   ./update-packages.sh --chrome 158.0.8127.36 --vscode 1.147.0 --antigravity 2.33.0:4731201358004224
   ```

6. **Modo simulación (dry-run):**
   ```bash
   ./update-packages.sh --dry-run
   ```

### Claude Code

La receta empaqueta el binario oficial de Anthropic para `x86_64`. El
actualizador sigue el canal estable y valida la firma GPG del manifiesto de
Anthropic antes de fijar el SHA-256 que comprueba `makepkg`. Para cambiar de
versión, usa el actualizador para conservar esa verificación. El lanzador de
`claude` desactiva las actualizaciones internas para que pacman gestione la
versión instalada.

El actualizador también comprueba si la versión de la receta aparece en la
base publicada de `[harvy]`. Si falta, ofrece publicarla aunque coincida
con la versión estable.

```bash
./update-packages.sh --check claude-code
./update-packages.sh claude-code
```

Una vez publicado en el repositorio `[harvy]`, instala el paquete con
`sudo pacman -Syu harvy/claude-code`.

### AWS Session Manager

`session-manager-plugin` usa el paquete Debian oficial de AWS para x86_64.
El actualizador consulta `plugin/latest/VERSION` y descarga la versión exacta.
Verifica la firma con la [clave pública de AWS](https://docs.aws.amazon.com/systems-manager/latest/userguide/install-plugin-linux-verify-signature.html)
en un llavero temporal y comprueba la versión del ejecutable antes de firmar
el paquete Arch con la clave de Harvy.

```bash
./update-packages.sh --check session-manager-plugin
./update-packages.sh session-manager-plugin
```

Para compilar manualmente desde la carpeta de la receta, usa un llavero temporal.

```bash
(
    set -e
    export GNUPGHOME="$(mktemp -d)"
    trap 'rm -rf -- "$GNUPGHOME"' EXIT
    gpg --batch --no-autostart --import keys/pgp/7959637124CE093AD501D47A2C4D4AFF6F6757EE.asc
    makepkg --verifysource
    makepkg --check
)
```
