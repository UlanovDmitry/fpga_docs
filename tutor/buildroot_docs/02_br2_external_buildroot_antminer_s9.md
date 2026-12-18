# Часть 2. Структура слоя BR2_EXTERNAL и сборка образа в Buildroot 2025.02

Данная инструкция соответствует **Подграфу 2** и описывает создание внешнего дерева конфигурации `BR2_EXTERNAL`, размещение артефактов из Vivado, настройку загрузчика U-Boot, сборку итогового образа `sdcard.img` и запуск платы Antminer S9.

---

## Шаг 1. Подготовка рабочей директории и дерева `BR2_EXTERNAL`

Хранение настроек во внешнем слое `BR2_EXTERNAL` позволяет обновлять сам Buildroot независимо от ваших конфигураций, Device Tree и скриптов.

### 1.1. Создание структуры каталогов
Рядом с распакованным каталогом `buildroot-2025.02/` создайте директорию `br2_antminer_s9/` со следующей иерархией:

```bash
mkdir -p workspace && cd workspace
# Предполагается, что buildroot-2025.02 уже скачан и распакован сюда

mkdir -p br2_antminer_s9/configs
mkdir -p br2_antminer_s9/board/antminer_s9/dts
mkdir -p br2_antminer_s9/board/antminer_s9/uboot
mkdir -p br2_antminer_s9/board/antminer_s9/rootfs_overlay/etc/network
```

Итоговая структура рабочего пространства должна выглядеть так:
```text
workspace/
├── buildroot-2025.02/                  <-- Чистые исходники Buildroot 2025.02
└── br2_antminer_s9/                    <-- Ваш внешний слой BR2_EXTERNAL
    ├── external.desc
    ├── Config.in
    ├── external.mk
    ├── configs/
    │   └── antminer_s9_defconfig
    └── board/
        └── antminer_s9/
            ├── dts/
            │   ├── system-top.dts
            │   ├── zynq-7000.dtsi
            │   ├── pcw.dtsi
            │   └── pl.dtsi
            ├── uboot/
            │   ├── ps7_init_gpl.c
            │   ├── ps7_init_gpl.h
            │   ├── system.bit          <-- (Опционально)
            │   └── uEnv.txt
            ├── rootfs_overlay/
            │   └── etc/network/interfaces
            ├── genimage.cfg
            └── post-image.sh
```

### 1.2. Перенос артефактов из Части 1 (Vivado / xsct)
Скопируйте подготовленные ранее файлы в соответствующие папки:
```bash
# 1. Файлы инициализации DDR3 и MIO для U-Boot SPL
cp ~/zynq_xsa_extract/ps7_init_gpl.c br2_antminer_s9/board/antminer_s9/uboot/
cp ~/zynq_xsa_extract/ps7_init_gpl.h br2_antminer_s9/board/antminer_s9/uboot/

# 2. Битовый поток ПЛИС (если используется логика PL)
cp ~/zynq_xsa_extract/system.bit br2_antminer_s9/board/antminer_s9/uboot/

# 3. Отредактированный system-top.dts и все его .dtsi зависимости
cp ~/zynq_dts_work/dts_out/system-top.dts br2_antminer_s9/board/antminer_s9/dts/
cp ~/zynq_dts_work/dts_out/pcw.dtsi br2_antminer_s9/board/antminer_s9/dts/
cp ~/zynq_dts_work/dts_out/pl.dtsi br2_antminer_s9/board/antminer_s9/dts/
cp ~/zynq_dts_work/dts_out/zynq-7000.dtsi br2_antminer_s9/board/antminer_s9/dts/
```

---

## Шаг 2. Заполнение обязательных метаданных слоя `BR2_EXTERNAL`

Buildroot требует наличия трёх обязательных файлов в корне внешнего дерева.

### 2.1. `br2_antminer_s9/external.desc`
Определяет имя слоя. На основе поля `name` Buildroot автоматически создаст переменную `$(BR2_EXTERNAL_ANTMINER_S9_PATH)`:
```text
name: ANTMINER_S9
desc: Custom Buildroot configuration for Bitmain Antminer S9 (Zynq-7010)
```
*(Важно: в значении `name` допускаются только латинские буквы, цифры и символ подчёркивания `_`).*

### 2.2. `br2_antminer_s9/Config.in`
Файл для добавления пользовательских пунктов в `make menuconfig` (для старта достаточно комментария):
```kconfig
# Custom packages and configuration options for ANTMINER_S9
```

### 2.3. `br2_antminer_s9/external.mk`
Makefile для подключения собственных пакетов (на старте может быть пустым):
```makefile
# Custom makefiles for ANTMINER_S9
```

---

## Шаг 3. Настройка загрузочных скриптов, оверлея и разметки диска

### 3.1. Параметры загрузчика: `br2_antminer_s9/board/antminer_s9/uboot/uEnv.txt`
Универсальный загрузчик U-Boot (`xilinx_zynq_virt`) при старте с SD-карты читает `uEnv.txt` с первого раздела (FAT32) и выполняет команду из переменной `uenvcmd`.

Создайте файл `uEnv.txt`:
```text
kernel_image=uImage
devicetree_image=system-top.dtb
bitstream_image=system.bit

# Параметры передачи управления ядру Linux: консоль UART1 (ttyPS0) 115200 бод, rootfs на 2-м разделе SD-карты
bootargs=console=ttyPS0,115200 root=/dev/mmcblk0p2 rw earlyprintk rootfstype=ext4 rootwait

# Стандартная загрузка (без прошивки ПЛИС на этапе U-Boot)
uenvcmd=run sdboot
sdboot=echo Booting Linux from SD card...; fatload mmc 0 0x3000000 ${kernel_image} && fatload mmc 0 0x2A00000 ${devicetree_image} && bootm 0x3000000 - 0x2A00000

# --- АЛЬТЕРНАТИВА: загрузка битового потока ПЛИС (system.bit) перед стартом ядра ---
# Если нужно прошить ПЛИС в U-Boot, закомментируйте строку uenvcmd выше и раскомментируйте 2 строки ниже:
# uenvcmd=run fpga_load && run sdboot
# fpga_load=echo Loading FPGA bitstream...; fatload mmc 0 0x1000000 ${bitstream_image} && fpga loadb 0 0x1000000 ${filesize}
```
*Примечание по адресам ОЗУ:* `0x1000000` (16 МБ — буфер под `.bit`), `0x2A00000` (42 МБ — DTB), `0x3000000` (48 МБ — ядро `uImage`). Все адреса укладываются даже в минимальный объём ОЗУ 256 МБ (`0x10000000`).

### 3.2. Оверлей корневой ФС: `br2_antminer_s9/board/antminer_s9/rootfs_overlay/etc/network/interfaces`
Чтобы плата автоматически получала IP-адрес по DHCP при подключении сетевого кабеля, создайте файл `interfaces`:
```text
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet dhcp
```

### 3.3. Конфигурация разметки образа диска: `br2_antminer_s9/board/antminer_s9/genimage.cfg`
Описывает структуру итогового образа `sdcard.img` (загрузочный раздел FAT32 на 32 МБ + раздел корневой ФС ext4):
```hcl
image boot.vfat {
    vfat {
        files = {
            "BOOT.BIN",
            "u-boot.img",
            "uImage",
            "system-top.dtb",
            "uEnv.txt"
        }
    }
    size = 32M
}

image sdcard.img {
    hdimage {
    }

    partition boot {
        partition-type = 0xC
        bootable = "true"
        image = "boot.vfat"
    }

    partition rootfs {
        partition-type = 0x83
        image = "rootfs.ext4"
    }
}
```
*(Если в `uEnv.txt` включена загрузка ПЛИС, добавьте `"system.bit",` в список `files = { ... }` внутри `image boot.vfat`).*

### 3.4. Скрипт пост-обработки: `br2_antminer_s9/board/antminer_s9/post-image.sh`
Скрипт копирует `uEnv.txt` (и `system.bit`, если используется) в выходную папку `output/images/` и вызывает утилиту `genimage` для упаковки `sdcard.img`.

Создайте файл `post-image.sh`:
```bash
#!/bin/bash
set -e

BOARD_DIR="$(dirname "$0")"
GENIMAGE_CFG="${BOARD_DIR}/genimage.cfg"
GENIMAGE_TMP="${BUILD_DIR}/genimage.tmp"

# Копируем uEnv.txt в output/images/ для упаковки в boot.vfat
cp "${BOARD_DIR}/uboot/uEnv.txt" "${BINARIES_DIR}/uEnv.txt"

# Если используете прошивку ПЛИС через U-Boot, раскомментируйте строку ниже:
# cp "${BOARD_DIR}/uboot/system.bit" "${BINARIES_DIR}/system.bit"

rm -rf "${GENIMAGE_TMP}"

genimage     --rootpath "${TARGET_DIR}"     --tmppath "${GENIMAGE_TMP}"     --inputpath "${BINARIES_DIR}"     --outputpath "${BINARIES_DIR}"     --config "${GENIMAGE_CFG}"

exit 0
```
**Обязательно сделайте скрипт исполняемым:**
```bash
chmod +x br2_antminer_s9/board/antminer_s9/post-image.sh
```

---

## Шаг 4. Главный конфигурационный файл `configs/antminer_s9_defconfig`

Создайте файл `br2_antminer_s9/configs/antminer_s9_defconfig` и внесите в него полную конфигурацию сборки:

```text
# 1. Целевая архитектура: Zynq-7000 (ARM Cortex-A9)
BR2_arm=y
BR2_cortex_a9=y
BR2_ARM_ENABLE_VFP=y

# 2. Ядро Linux (официальный репозиторий Xilinx)
BR2_LINUX_KERNEL=y
BR2_LINUX_KERNEL_CUSTOM_GIT=y
BR2_LINUX_KERNEL_CUSTOM_REPO_URL="https://github.com/Xilinx/linux-xlnx.git"
BR2_LINUX_KERNEL_CUSTOM_REPO_VERSION="xlnx_rel_v2024.2"
BR2_LINUX_KERNEL_DEFCONFIG="xilinx_zynq"
BR2_LINUX_KERNEL_UIMAGE=y
BR2_LINUX_KERNEL_UIMAGE_LOADADDR="0x8000"

# Подключение Device Tree и ВСЕХ вложенных .dtsi файлов
BR2_LINUX_KERNEL_DTS_SUPPORT=y
BR2_LINUX_KERNEL_CUSTOM_DTS_PATH="$(BR2_EXTERNAL_ANTMINER_S9_PATH)/board/antminer_s9/dts/system-top.dts $(BR2_EXTERNAL_ANTMINER_S9_PATH)/board/antminer_s9/dts/pcw.dtsi $(BR2_EXTERNAL_ANTMINER_S9_PATH)/board/antminer_s9/dts/pl.dtsi $(BR2_EXTERNAL_ANTMINER_S9_PATH)/board/antminer_s9/dts/zynq-7000.dtsi"

# 3. Загрузчик U-Boot + генерация BOOT.BIN через U-Boot SPL
BR2_TARGET_UBOOT=y
BR2_TARGET_UBOOT_BUILD_SYSTEM_KCONFIG=y
BR2_TARGET_UBOOT_CUSTOM_GIT=y
BR2_TARGET_UBOOT_CUSTOM_REPO_URL="https://github.com/Xilinx/u-boot-xlnx.git"
BR2_TARGET_UBOOT_CUSTOM_REPO_VERSION="xlnx_rel_v2024.2"
BR2_TARGET_UBOOT_BOARD_DEFCONFIG="xilinx_zynq_virt"
BR2_TARGET_UBOOT_NEEDS_DTC=y
BR2_TARGET_UBOOT_NEEDS_OPENSSL=y
BR2_TARGET_UBOOT_FORMAT_IMG=y
BR2_TARGET_UBOOT_SPL=y
BR2_TARGET_UBOOT_SPL_NAME="spl/boot.bin"

# Указываем U-Boot использовать встроенный DTS платы Antminer S9 (для вывода консоли в UART1)
BR2_TARGET_UBOOT_CUSTOM_MAKEOPTS="DEVICE_TREE=bitmain-antminer-s9"

# Автоматическая сборка BOOT.BIN с подстановкой ps7_init_gpl.c/.h из Vivado
BR2_TARGET_UBOOT_ZYNQ_IMAGE=y
BR2_TARGET_UBOOT_ZYNQ_PS7_INIT_FILE="$(BR2_EXTERNAL_ANTMINER_S9_PATH)/board/antminer_s9/uboot/ps7_init_gpl.c"

# 4. Корневая файловая система (ext4) и пользовательский оверлей
BR2_TARGET_ROOTFS_EXT2=y
BR2_TARGET_ROOTFS_EXT2_4=y
BR2_TARGET_ROOTFS_EXT2_SIZE="128M"
BR2_ROOTFS_OVERLAY="$(BR2_EXTERNAL_ANTMINER_S9_PATH)/board/antminer_s9/rootfs_overlay"

# 5. Инструменты и пост-скрипт упаковки образа SD-карты
BR2_PACKAGE_HOST_GENIMAGE=y
BR2_PACKAGE_HOST_DOSFSTOOLS=y
BR2_PACKAGE_HOST_MTOOLS=y
BR2_ROOTFS_POST_IMAGE_SCRIPT="$(BR2_EXTERNAL_ANTMINER_S9_PATH)/board/antminer_s9/post-image.sh"
```

---

## Шаг 5. Запуск сборки Buildroot и проверка результатов

### 5.1. Команды компиляции
Перейдите в каталог `buildroot-2025.02` и запустите сборку:
```bash
cd ~/workspace/buildroot-2025.02

# 1. Инициализация конфигурации с подключением внешнего слоя (путь запомнится в .config)
make BR2_EXTERNAL=../br2_antminer_s9 antminer_s9_defconfig

# 2. Запуск полной сборки (первая сборка займёт 20–40 минут из-за скачивания и сборки тулчейна/ядра)
make
```

**Полезные команды для дальнейшей разработки:**
* Если вы изменили настройки через `make menuconfig` и хотите сохранить их обратно в файл `antminer_s9_defconfig`:
  ```bash
  make savedefconfig
  ```
* Если вы обновили `system-top.dts` (или `.dtsi`) после правок в Vivado и хотите пересобрать только ядро, DTB и образ `sdcard.img`:
  ```bash
  make linux-rebuild && make
  ```
* Если вы обновили `ps7_init_gpl.c/.h` и хотите пересобрать только U-Boot и `BOOT.BIN`:
  ```bash
  make uboot-rebuild && make
  ```

### 5.2. Итоговые артефакты в `output/images/`
После успешного завершения команды `make` в каталоге `buildroot-2025.02/output/images/` появятся следующие файлы:
* `BOOT.BIN` — загрузчик 1-го этапа (U-Boot SPL с вшитым кодом инициализации DDR3 из `ps7_init_gpl.c`).
* `u-boot.img` — основной загрузчик 2-го этапа.
* `uImage` — сжатое ядро Linux с заголовком U-Boot.
* `system-top.dtb` — скомпилированное бинарное дерево устройств.
* `rootfs.ext4` — образ корневой файловой системы с вашими файлами из `rootfs_overlay`.
* `sdcard.img` — **готовый бинарный образ диска**, объединяющий разделы `boot.vfat` и `rootfs.ext4`.

---

## Шаг 6. Запись образа на microSD и запуск платы Antminer S9

1. **Запись `sdcard.img` на карту памяти** (в Linux / WSL2 с пробросом диска; замените `/dev/sdX` на устройство вашей microSD-карты, предварительно проверив его через `lsblk`):
   ```bash
   sudo dd if=output/images/sdcard.img of=/dev/sdX bs=4M status=progress conv=fsync
   ```
2. **Аппаратная настройка режима загрузки (Boot Mode):**
   * Найдите на контрольной плате Antminer S9 группу джамперов/перемычек выбора режима загрузки (обычно маркируется `JP1` / `JP2` рядом со слотом SD-карты).
   * Переставьте перемычку из положения **NAND** в положение **SD** (подаёт высокий уровень на пин `MIO 5`).
3. **Подключение консоли:**
   * Вставьте подготовленную microSD-карту в слот на плате.
   * Подключите USB-UART преобразователь (с логическими уровнями **3.3 В!**) к 3-пиновому разъёму **J12** (`GND`, `RX`, `TX`).
   * Откройте последовательный порт в терминале (`PuTTY`, `minicom` или `picocom`) со скоростью **115200 8N1**.
   * Подайте питание 12 В на контрольную плату — в терминале должен начаться вывод логов U-Boot SPL, U-Boot и загрузка Linux.
