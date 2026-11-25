# План работ: Driver-for-Cact x86_64 (CactOS 3.0.0)

Сборник **не-сетевых** драйверов CactOS — все out-of-tree модули ядра (`.cctk`)
в одном месте, упакованные в один архив `drvrepo.tar.zst`. Репозиторий не
содержит собственного кода драйверов: каждый драйвер — самостоятельный
Meson-проект в своём репозитории (`<Name>-for-Cact-x86_64`), а этот репозиторий
лишь собирает их вместе и даёт единую точку сборки + упаковки.

## Состав (см. `drivers.list`)

| Репозиторий | Модуль | Шина | Собственный план |
|---|---|---|---|
| `../AHCI-for-Cact-x86_64` | `ahci.cctk` | PCI storage | `AHCI-for-Cact-x86_64/PORTING-x86_64.md` |
| `../NVMe-for-Cact-x86_64` | `nvme.cctk` | PCI storage | `NVMe-for-Cact-x86_64/PORTING-x86_64.md` |
| `../Intel-HDA-for-Cact-x86_64` | `hda_audio.cctk` | PCI audio | `Intel-HDA-for-Cact-x86_64/PORTING-x86_64.md` |
| `../EXT4-for-Cact-x86_64` | `ext4.cctk` | filesystem | `EXT4-for-Cact-x86_64/PORTING-x86_64.md` |
| `../FAT32-for-Cact-x86_64` | `fat32.cctk` | filesystem | `FAT32-for-Cact-x86_64/PORTING-x86_64.md` |
| `../USB-storage-for-Cact-x86_64` | `usb_storage.cctk` | USB storage | `USB-storage-for-Cact-x86_64/PORTING-x86_64.md` |

Сетевые модули (`virtio_net`, `yukon`, `rt2800usb`) сюда **не** входят — они
ездят своим модулем `netdrvrepo` из `Network-for-Cact-x86_64`.

## Решения

1. **Сборник, а не слияние кода.** Драйверы остаются в своих репозиториях как
   есть; этот репозиторий не копирует их исходники (в отличие от
   `Network-for-Cact-x86_64`, где драйверы вложены через `git subtree`).
2. **Свой список.** `drivers.list` в корне перечисляет **репозитории-соседи**
   (суффикс `-for-Cact-x86_64` подразумевается); агрегирующий `meson.build`
   читает его, собирает каждый драйвер (его build-meson переиспользуется) и
   упаковывает `.cctk` в архив.
3. **Отдельный boot-модуль.** Не-сетевые модули больше не кладутся в
   `LocalRepoCactOS-x86_64/lib/` (то есть в `localbinrepo.img`): они ездят
   собственным Multiboot2-модулем `drvrepo`, ядро отдаёт его как `/dev/drvrepo`.
   Пути по умолчанию — как у отдельных драйверов: `../CactKernel-x86_64`.
4. **Формат архива — как у `firmrepo`.** ustar + zstd, все модули под
   `usr/lib/modules/`, подпись ECDSA (`tools/cact_sign.py`), сборка в корне
   репозитория (артефакт, в git не попадает).

## Этапы

1. ✅ Репозиторий + цель `drvrepo` (архив).
2. Ядро: `mb2_drvrepo_module` + `/dev/drvrepo`.
3. GRUB/пакеры: строка `module2 … drvrepo` (kernel `grub.cfg`, CactBridge
   `menu-with-mb2.cfg` + `build.py`, `cact_make_iso.sh`, `cact-rootfs`,
   `cact-install`).
4. Вынуть не-сетевые `.cctk` из `localbinrepo` (CactBridge `drivers.list`,
   `ENV_PROJECTS`, ослабить требование паковщика ≥1 `.cctk`).
5. Путь загрузки модулей: `modload`/ленивый PCI-загрузчик/`fs_mod`/
   `cact-install` находят `.cctk` из `drvrepo`.
6. Инсталлятор: раскладка `drvrepo`/`netdrvrepo` на целевой диск.
7. Документация и память.
