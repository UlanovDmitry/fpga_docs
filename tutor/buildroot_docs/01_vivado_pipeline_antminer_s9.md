# Часть 1. Конвейер Vivado 2024.2 и подготовка артефактов для Antminer S9 (Zynq-7010)

Данная инструкция соответствует **Подграфу 1** и описывает полный цикл аппаратной подготовки: от установки файлов описания платы в Vivado 2024.2 до извлечения инициализации DDR3 и генерации корректного дерева устройств (Device Tree) через утилиту `xsct`.

---

## Шаг 1. Подготовка исходных файлов платы (Board Files и Constraints)

Так как контрольная плата Antminer S9 (чип `xc7z010clg400-1`) отсутствует в стандартной поставке Xilinx, перед созданием проекта необходимо подготовить аппаратные описания.

### 1.1. Установка Board Files (`board.xml`, `part0_pins.xml`, `preset.xml`)
1. Скачайте комплект board-файлов для Antminer S9 (например, из открытого репозитория `trebisky/Antminer` на GitHub).
2. Скопируйте папку с файлами платы в каталог установки Vivado 2024.2:
   ```bash
   # Пример для Linux / WSL2
   sudo mkdir -p /tools/Xilinx/Vivado/2024.2/data/boards/board_files/antminer_s9/
   sudo cp board.xml part0_pins.xml preset.xml /tools/Xilinx/Vivado/2024.2/data/boards/board_files/antminer_s9/
   ```
3. **Назначение каждого файла:**
   * `board.xml` — паспорт платы: связывает проект с кристаллом `xc7z010clg400-1` и определяет логические интерфейсы (`ps7_fixedio`, `leds_2bits`).
   * `part0_pins.xml` — карта физических выводов (BGA-шариков) и электрических стандартов (`LVCMOS33` для 3.3 В, `SSTL15` для DDR3 1.5 В).
   * `preset.xml` — готовый пресет для процессорной части `ZYNQ7 Processing System` (входной кварц `33.333333 МГц`, частота ARM Cortex-A9 `666.666 МГц`, шина DDR3 `533.333 МГц`, мультиплексор MIO).

### 1.2. Подготовка файла ограничений ПЛИС (`antminer_s9.xdc`)
Файл `.xdc` описывает привязку сигналов **программируемой логики (PL)** к физическим пинам чипа (банки 34 и 35 на плате S9 запитаны от `3.3 В`, поэтому используется стандарт `LVCMOS33`). Если логика ПЛИС не используется, файл может оставаться пустым.

Пример содержимого `antminer_s9.xdc` (для ревизии v1.3):
```tcl
# Пользовательские светодиоды на плате (подключены к банкам PL)
set_property -dict { PACKAGE_PIN F16 IOSTANDARD LVCMOS33 } [get_ports { led_red_o }];
set_property -dict { PACKAGE_PIN M19 IOSTANDARD LVCMOS33 } [get_ports { led_green_o }];

# Кнопка IP Report (подключена к PL)
set_property -dict { PACKAGE_PIN N18 IOSTANDARD LVCMOS33 } [get_ports { btn_ip_i }];

# Пример вывода сигнала на разъём хэш-платы J1
set_property -dict { PACKAGE_PIN T11 IOSTANDARD LVCMOS33 } [get_ports { j1_pin_io }];
```

---

## Шаг 2. Конфигурация и сборка проекта в Vivado 2024.2

### 2.1. Создание проекта и Block Design
1. Запустите **Vivado 2024.2** -> выберите **Create Project**.
2. На этапе выбора целевого устройства перейдите на вкладку **Boards** и выберите добавленную плату **Antminer S9**.
3. В меню слева (**Flow Navigator**) нажмите **Create Block Design**, задайте имя (например, `system`).
4. Нажмите кнопку **+** (**Add IP**), найдите и добавьте блок **ZYNQ7 Processing System**.
5. Нажмите на зелёную плашку сверху **Run Block Automation** — Vivado применит настройки из `preset.xml`.

### 2.2. Обязательные ручные правки в блоке ZYNQ7 для Linux
При использовании пресета от `trebisky` (ориентированного на bare-metal) необходимо скорректировать настройки периферии, иначе в Linux не заработают сеть или память. Сделайте двойной клик по блоку **ZYNQ7 Processing System**:

1. **Настройка консоли UART 1:**
   * Перейдите в раздел **MIO Configuration** -> **I/O Peripherals**.
   * Убедитесь, что включён **UART 1** на пинах **MIO 24 .. 25** (на контрольной плате S9 консольный разъём `J12` разведён именно на UART1).

2. **Настройка гигабитного Ethernet (ENET 0 + MDIO):**
   * В разделе **MIO Configuration** -> **I/O Peripherals** раскройте **ENET 0**.
   * В выпадающем списке **I/O** переключите значение с `EMIO` на **MIO 16 .. 27**.
   * Раскройте пункт **MDIO** внутри ENET 0, поставьте галочку и выберите **MIO 52 .. 53**.
   * Перейдите на вкладку **Clock Configuration** -> **IO Peripheral Clocks** и проверьте, что для **ENET 0** выбран источник `IO PLL` и частота **125 MHz** (для 1000 Mbps; драйвер `macb` в Linux сам согласует скорость).
   * *Проверка конфликтов:* убедитесь, что в разделе `GPIO -> MIO GPIO` пины 16–27 и 52–53 не заняты (нет красной подсветки).

3. **Настройка слота карты памяти (SD 0 и Card Detect):**
   * В разделе **MIO Configuration** -> **I/O Peripherals** раскройте **SD 0**.
   * Проверьте, что выбраны пины **MIO 40 .. 45**.
   * **Настройка пина CD (Card Detect):**
     * *Вариант А (для ревизии v1.3):* поставьте галочку **CD** и выберите **MIO 47**.
     * *Вариант Б (универсальный, если CD не срабатывает на вашей ревизии):* снимите галочку **CD** (Linux будет считать карту вставленной постоянно).
     * Галочку **WP** (Write Protect) оставьте снятой.
   * На вкладке **Clock Configuration** убедитесь, что частота **SD 0** установлена на **50 MHz**.
   * В таблице пинов справа убедитесь, что для пинов `MIO 40..45` включён **Pullup** (`enabled`) и скорость выставлена в **fast**.

4. **Проверка уровней напряжения банков MIO:**
   * В верхней части вкладки **MIO Configuration** проверьте:
     * **Bank 0 (MIO 0..15):** `LVCMOS 3.3V` (шины NAND).
     * **Bank 1 (MIO 16..53):** `LVCMOS 3.3V` (или `LVCMOS 1.8V` согласно номиналу питания `VCCO_MIO1` на вашей ревизии платы).

5. **Проверка объёма и модели памяти DDR3:**
   * Перейдите на вкладку **DDR Configuration** (слева).
   * Проверьте параметр **Memory Part**:
     * Если на плате распаяна микросхема на **256 МБ**: выберите `MT41K128M16 JT-125` (ширина шины `16 Bit`).
     * Если на вашей ревизии распаяна микросхема на **512 МБ**: поменяйте на `MT41K256M16 RE-125` (ширина шины `16 Bit`).

6. Нажмите **OK** для сохранения настроек ZYNQ7.

### 2.3. Валидация, генерация Bitstream и экспорт `.xsa`
1. Соедините выходной тактовый сигнал `FCLK_CLK0` блока ZYNQ7 со входом `M_AXI_GP0_ACLK` (если требуется для валидации).
2. Нажмите кнопку **Validate Design** (клавиша **F6**) — убедитесь, что ошибок нет.
3. В окне **Sources** нажмите правой кнопкой на ваш Block Design (`system.bd`) -> **Create HDL Wrapper** (выберите *Let Vivado manage wrapper and auto-update*).
4. При необходимости добавьте файл `antminer_s9.xdc` через **Add Sources** -> **Add or create constraints**.
5. В меню **Flow Navigator** нажмите **Generate Bitstream** и дождитесь завершения синтеза и трассировки.
6. Выполните экспорт аппаратной платформы:
   * В верхнем меню: **File -> Export -> Export Hardware...**
   * В открывшемся окне обязательно выберите **Include bitstream**.
   * Укажите путь и имя файла (например, `hardware_wrapper.xsa`) и нажмите **Finish**.

---

## Шаг 3. Извлечение файлов инициализации и генерация Device Tree из `.xsa`

Выходной файл `hardware_wrapper.xsa` является обычным ZIP-архивом. Из него необходимо получить файлы для загрузчика U-Boot и сгенерировать исходники Device Tree для ядра Linux.

### 3.1. Распаковка `.xsa` (получение `ps7_init_gpl` и `system.bit`)
Выполните в терминале Linux / WSL2:
```bash
mkdir -p ~/zynq_xsa_extract
unzip hardware_wrapper.xsa -d ~/zynq_xsa_extract
```
Из распакованной папки вам потребуются:
* `ps7_init_gpl.c` и `ps7_init_gpl.h` — C-код инициализации контроллера DDR3, PLL и MIO (будет скомпилирован в U-Boot SPL).
* `system.bit` — битовый поток ПЛИС (понадобится, если вы планируете прошивать PL при загрузке).

### 3.2. Генерация Device Tree через утилиту `xsct`
Для генерации `.dts` и `.dtsi` файлов используется утилита командной строки `xsct` (из состава Vivado/Vitis) и официальный репозиторий шаблонов `device-tree-xlnx` той же версии (`xlnx_rel_v2024.2`).

1. Создайте рабочую директорию, скопируйте туда `hardware_wrapper.xsa` и клонируйте репозиторий шаблонов Xilinx:
   ```bash
   mkdir -p ~/zynq_dts_work
   cd ~/zynq_dts_work
   cp /путь/к/hardware_wrapper.xsa ./

   git clone -b xlnx_rel_v2024.2 --depth 1 https://github.com/Xilinx/device-tree-xlnx.git
   ```

2. Создайте Tcl-скрипт автоматической генерации `gen_dts.tcl`:
   ```tcl
   # Открываем аппаратную платформу из .xsa
   hsi::open_hw_design hardware_wrapper.xsa

   # Подключаем скачанный репозиторий device-tree-xlnx
   hsi::set_repo_path ./device-tree-xlnx

   # Создаём проект device_tree для первого ядра ARM (ps7_cortexa9_0)
   hsi::create_sw_design device-tree -os device_tree -proc ps7_cortexa9_0

   # Генерируем файлы в подпапку ./dts_out
   hsi::generate_target -dir ./dts_out

   # Закрываем проект
   hsi::close_hw_design [hsi::current_hw_design]
   exit
   ```

3. Загрузите окружение Vivado 2024.2 и запустите `xsct`:
   ```bash
   source /tools/Xilinx/Vivado/2024.2/settings64.sh
   xsct gen_dts.tcl
   ```

4. В каталоге `./dts_out/` появятся сгенерированные файлы:
   * `system-top.dts` — главный файл дерева устройств.
   * `zynq-7000.dtsi` — базовое описание архитектуры Zynq-7000.
   * `pcw.dtsi` — конфигурация периферии из Vivado (MIO, частоты, периферийные контроллеры).
   * `pl.dtsi` — описание IP-блоков в программируемой логике (PL).

### 3.3. Обязательные ручные правки в `system-top.dts`
Перед переносом файлов в Buildroot откройте `./dts_out/system-top.dts` и приведите его к следующему виду:

```dts
/dts-v1/;
#include "zynq-7000.dtsi"
#include "pl.dtsi"
#include "pcw.dtsi"

/ {
	model = "Bitmain Antminer S9";
	compatible = "bitmain,antminer-s9", "xlnx,zynq-7000";

	aliases {
		ethernet0 = &gem0;
		serial0 = &uart1;   /* КРИТИЧНО: привязывает UART1 (MIO 24..25) к /dev/ttyPS0 */
		mmc0 = &sdhci0;
	};

	memory@0 {
		device_type = "memory";
		/* Укажите 0x10000000 для 256 МБ ОЗУ или 0x20000000 для 512 МБ ОЗУ */
		reg = <0x0 0x10000000>;
	};

	chosen {
		bootargs = "console=ttyPS0,115200 root=/dev/mmcblk0p2 rw earlyprintk rootfstype=ext4 rootwait";
		stdout-path = "serial0:115200n8";
	};
};

/* Настройка физического трансивера Ethernet PHY (RGMII) для платы S9 */
&gem0 {
	status = "okay";
	phy-mode = "rgmii-id";
	phy-handle = <&ethernet_phy>;

	ethernet_phy: ethernet-phy@0 {
		reg = <0>;
		device_type = "ethernet-phy";
	};
};
```

**Контрольная точка перед переходом ко второй части:**
У вас на руках должны быть готовы три группы артефактов:
1. `ps7_init_gpl.c` и `ps7_init_gpl.h` (из распакованного `.xsa`).
2. `system.bit` (из распакованного `.xsa`, опционально).
3. Отредактированный `system-top.dts` вместе со всеми `.dtsi` файлами (`pcw.dtsi`, `pl.dtsi`, `zynq-7000.dtsi`).
