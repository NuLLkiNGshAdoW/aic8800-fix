# AIC8800 Linux Driver

This project provides a Linux driver for the AIC8800 chipset, supporting both USB and SDIO interfaces.

## Table of Contents
- [Project Overview](#project-overview)
- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
  - [Compiling the Driver](#compiling-the-driver)
  - [Installing the Driver](#installing-the-driver)
- [Usage](#usage)
- [License](#license)

## Project Overview

The AIC8800 Linux Driver supports the AIC8800 chipset for wireless communication, enabling functionality on devices using Linux-based operating systems. This driver is compatible with various kernel versions and can be used with different hardware configurations, such as USB or SDIO interfaces.

## Features

- Support for USB interface
- FullMAC driver with 802.11ac capabilities
- WPA/WPA2 encryption
- MAC randomization support
- Power management features (DCDC_VRF mode)
- WPA3 compatibility (for kernels supporting it)
- MU-MIMO support (requires compatible firmware)
- Wireless extensions support

## Requirements

To compile and install this driver, ensure the following dependencies are installed:

- Linux kernel headers and development files
- GCC and Make
- Git (for cloning the repository)

```bash
# Fedora example
sudo dnf install kernel-devel kernel-headers gcc make git
```

## Installation

### Compiling the Driver

1. Clone the repository:

   ```bash
   git clone git@github.com:goecho/aic8800_linux_drvier.git
   cd aic8800_linux_drvier
   ```

2. Compile the driver:

   ```bash
   make
   ```

   This will generate the necessary kernel module (`.ko` file).

### Installing the Driver

3. Install the compiled driver:

   ```bash
   sudo make install
   ```

4. Load the driver:

   ```bash
   sudo modprobe aic8800_fdrv
   ```

5. To verify the driver is loaded, run:

   ```bash
   lsmod | grep aic8800_fdrv
   ```

### Uninstalling the Driver

If you need to remove the driver:

```bash
sudo make uninstall
```

## Usage

Once the driver is installed and loaded, the AIC8800 chipset will be automatically recognized by the Linux system. You can verify the wireless device is working by checking the network interfaces:

```bash
ip link
```

You can also manage the wireless device using standard Linux network management tools like `iwconfig`, `ifconfig`, or `nmcli`.



Markdown
# AIC8800 Wi-Fi Driver (Patched for Kali Linux)

Репозиторий содержит пропатченную версию драйвера для беспроводных адаптеров на чипсете **AIC8800**. В данной версии добавлена поддержка устройства с ID `368b:8d81` и подтверждена работа в режиме мониторинга на Kali Linux.

## Особенности
* **Поддержка чипсета:** AIC8800 / AIC8800DC.
* **Режим монитора (Monitor Mode):** Поддерживается (проверено через `tcpdump` и `wireshark`).
* **Frame Injection:** Экспериментально (требуется проверка через `aireplay-ng`).
* **Совместимость:** Протестировано на ядре Linux 6.x (Kali Rolling).

## Установка

### 1. Подготовка системы
Установите необходимые заголовки ядра и инструменты сборки:
 ```bash
sudo apt update
sudo apt install build-essential linux-headers-$(uname -r) bc dkms git
```
2. Сборка и установка
Скомпилируйте модуль и установите его в систему:

 ```bash
make clean
make -j$(nproc)
sudo make install
```
3. Загрузка драйвера
Если ваше устройство имеет ID 368b:8d81 , выполните следующие команды для инициализации:

 ```bash
sudo modprobe aic8800_fdrv
echo "368b 8d81" | sudo tee /sys/bus/usb/drivers/aic8800/new_id
```
если другое просто измените "368b 8d81" в это на свой айди, его можно увидеть через комманду lsusb ↥ здесь код 
Использование в режиме монитора
Для перевода адаптера в режим мониторинга используйте современный стек nl80211 (команды ip и iw):


# Выключаем интерфейс
 ```bash
sudo ip link set wlan0 down
```
# Устанавливаем режим монитора
 ```bash
sudo iw dev wlan0 set type monitor
```
# Поднимаем интерфейс
 ```bash
sudo ip link set wlan0 up
```
# Проверка режима
 ```bash
iw dev
```
Устранение неполадок
Ошибка "Device is not up": Убедитесь, что вы выполнили 
 ```bash
sudo ip link set wlan0 up
```
после смены режима.

NetworkManager: Если система автоматически отключает режим монитора, используйте 
 ```bash
sudo airmon-ng check kill.
```
Прошивка: Убедитесь, что файлы прошивки находятся в /lib/firmware/aic8800DC/.

Разработчик: NuLLkiNGshAdoW

Базовый код: Основано на драйверах от Terence-n-t / Goecho.


---
 ```bash

sudo modprobe -r aic8800_fdrv
sudo modprobe aic8800_fdrv

echo "368b 8d81" | sudo tee /sys/bus/usb/drivers/aic8800_fdrv/new_id
```

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for more details.

