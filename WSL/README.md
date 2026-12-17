
# WSL – Windows Subsystem for Linux

Ermöglicht es Linux-Programme in Windows zu starrten.

![Logo](wsl.png)

## Voraussetzungen

- Debian

## Installation

### ungoogled-chromium – Browser installieren

### Flatpak installieren

```
sudo apt update
sudo apt install flatpak
sudo flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
```

### ungoogled-chromium installieren
```
sudo flatpak install flathub io.github.ungoogled_software.ungoogled_chromium
```

### ungoogled-chromium starten

```
flatpak run io.github.ungoogled_software.ungoogled_chromium
```

### Alias anlegen

```
echo "alias chromium='flatpak run io.github.ungoogled_software.ungoogled_chromium'" >> ~/.bashrc
source ~/.bashrc
```

### ungoogled-chromium aktualisieren

```
sudo flatpak update io.github.ungoogled_software.ungoogled_chromium
```
