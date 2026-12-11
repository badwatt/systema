# systema

![systema en funcionamiento](vhs/systema.gif)

**Systema** es una herramienta rápida y ligera, escrita en Zig, que muestra información del sistema en la terminal, al estilo de neofetch.

## Características

- Usuario y hostname, sistema operativo, kernel y entorno de escritorio.
- CPU, shell, tiempo activo, uso de memoria y almacenamiento de la partición raíz.
- Logo ASCII integrado o personalizado, con colores y espaciado configurables.
- Binario Linux estático, sin dependencias de runtime de glibc.

## Instalación y actualización

Descarga la versión más reciente directamente en `~/.local/bin`. Ejecuta el mismo comando para actualizarla:

```sh
mkdir -p "$HOME/.local/bin" && curl -fsSL https://github.com/badwatt/systema/releases/latest/download/systema -o "$HOME/.local/bin/systema" && chmod +x "$HOME/.local/bin/systema"
```

Asegúrate de que `~/.local/bin` esté en tu `PATH`:

```sh
export PATH="$HOME/.local/bin:$PATH"
```

> [!NOTE]
> Los releases publican un binario estático para Linux x86_64. Para otras arquitecturas Linux, puedes compilar desde el código fuente.

## Uso

```sh
systema [opciones]
```

| Opción | Descripción |
| --- | --- |
| `-h`, `--help` | Muestra la ayuda. |
| `-v`, `--version` | Muestra la versión. |
| `--logo-path=<ruta>` | Usa un archivo de logo ASCII. |
| `--logo-gap=<número>` | Ajusta el espacio entre el logo y la información (por defecto: `3`). |
| `--logo-color=<color>` | Cambia el color del logo. |
| `--icons-color=<color>` | Cambia el color de los iconos. |
| `--labels-color=<color>` | Cambia el color de las etiquetas. |

Los colores aceptan valores hexadecimales, por ejemplo `--logo-color=#112233`.

## Compilar desde el código fuente

Requiere Zig `0.17.0` o posterior. El objetivo predeterminado es Linux con musl.

```sh
git clone https://github.com/badwatt/systema.git
cd systema
zig build -Doptimize=ReleaseFast
./zig-out/bin/systema
```

Para ejecutar las pruebas:

```sh
zig build test
```

También puedes compilar o ejecutar con Nix Flakes en Linux x86_64 o aarch64:

```sh
nix build
./result/bin/systema

# O ejecutar sin instalar
nix run
```

### Instalar en NixOS

Añade el flake como input y el paquete a `environment.systemPackages` en tu configuración:

```nix
{
  inputs.systema.url = "github:badwatt/systema";

  outputs = { nixpkgs, systema, ... }: {
    nixosConfigurations.mi-equipo = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux"; # También admite aarch64-linux
      modules = [
        ({ pkgs, ... }: {
          environment.systemPackages = [
            systema.packages.${pkgs.system}.default
          ];
        })
      ];
    };
  };
}
```

Después reconstruye el sistema con `sudo nixos-rebuild switch --flake .#mi-equipo`.
