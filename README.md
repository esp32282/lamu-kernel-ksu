# lamu-kernel-ksu

Kernel 6.6 para Motorola lamu con KernelSU-Next y SUSFS, compilado con GitHub Actions.

## Caracteristicas
- Base: LineageOS android_kernel_motorola_lamu (rama lineage-24 / lineage-24.0)
- Kernel: 6.6, GKI android15-6.6
- KernelSU-Next (rama dev-susfs)
- SUSFS (rama gki-android15-6.6)
- Defconfig: gki_defconfig

## Compilar
La compilacion es automatica con GitHub Actions:
1. Ve a la pestana Actions
2. Elige el workflow build-lamu-24-ksu-susfs
3. Run workflow
4. Al terminar, descarga el artifact con la Image

El proceso completo esta en .github/workflows/build.yml
y el script de compilacion es build_mgk_64_k66.sh del arbol de LineageOS.

## Aviso
Experimental. Haz backup de tu boot.img original antes de flashear.
No me hago responsable por bricks o perdida de datos.

## Creditos
- LineageOS: https://github.com/LineageOS/android_kernel_motorola_lamu_manifest
- KernelSU-Next: https://github.com/pershoot/KernelSU-Next
- SUSFS: https://gitlab.com/simonpunk/susfs4ksu

## Licencia
GPL-2.0
