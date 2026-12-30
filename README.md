# lamu-kernel-ksu

Kernel personalizado para **lamu** con KernelSU y SUSFS.

## Características
- KernelSU integrado
- SUSFS
- Basado en: <link al source original de Xiaomi/MediaTek>
- Versión del kernel: <ej. 5.10.xxx>
- Defconfig: `<nombre>_defconfig`

## Compilar

Requisitos: Clang <versión>, <link al toolchain>

​```bash
export ARCH=arm64
export SUBARCH=arm64
make O=out <nombre>_defconfig
make O=out -j$(nproc) CC=clang LLVM=1 LLVM_IAS=1
​```

La imagen queda en `out/arch/arm64/boot/Image.gz` <ajusta si es Image, boot.img, etc.>

## Instalación
Flashear con <AnyKernel3 / fastboot / TWRP> bajo tu propio riesgo.
Haz backup de tu boot.img original antes.

## Aviso
No me hago responsable si se brickea tu equipo. Esto es experimental.

## Licencia
GPL-2.0. El source de cada release corresponde al commit etiquetado en este repo.
