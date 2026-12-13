# Gigabyte EC Battery Limit (A18)

[English](#english) | [Polski](#polski)

---

## English

Script for setting the battery charge limit by writing directly to the
Embedded Controller (EC) register on **Gigabyte A18** laptops.

This makes the charge limit (e.g. 60–80%) persist across reboots — the script
creates a systemd service that restores the value on every boot, including
after waking from suspend/hibernate.

### ⚠Warnings

- **The script requires root privileges** and writes directly to the EC
  register. An invalid value or hardware incompatibility may cause system
  instability.
- The script loads the `ec_sys` kernel module with `write_support=1`, which
  **reduces kernel security** (it allows writing to kernel memory).
- This script is intended **only for the Gigabyte A18 model**
  (EC register `0x05`). Running it on other hardware may corrupt the EC
  configuration or the battery.
- Always verify in your documentation or community resources that register
  `0x05` corresponds to the charge limit on your specific model.

### Requirements

- Linux with the `ec_sys` module (usually available in the standard kernel)
- Python 3
- systemd
- `sudo` privileges

### Usage

```bash
sudo python3 battery_limit.py
```

The script will:
1. Read and display the current charge limit from the EC register.
2. Prompt you for a new value (20–100%).
3. Write the value directly to the EC register.
4. Create and enable `battery-limit.service` so the limit survives reboots.

### Removing

```bash
sudo systemctl disable --now battery-limit.service
sudo rm /etc/systemd/system/battery-limit.service
sudo systemctl daemon-reload
```

---

## Polski

Skrypt do ustawiania limitu ładowania baterii przez bezpośredni zapis do
rejestru Embedded Controller (EC) w laptopach **Gigabyte A18**.

Dzięki temu limit ładowania (np. 60–80%) działa również po restarcie —
skrypt tworzy usługę systemd, która przywraca wartość przy każdym starcie
systemu, w tym po wybudzeniu ze suspend/hibernacji.

### ⚠Ostrzeżenia

- **Skrypt wymaga uprawnień roota** i zapisuje bezpośrednio do rejestru EC.
  Nieprawidłowa wartość lub brak kompatybilności sprzętu może prowadzić do
  niestabilności systemu.
- Skrypt ładuje moduł `ec_sys` z opcją `write_support=1`, co **obniża
  bezpieczeństwo jądra** (pozwala na zapis do pamięci podręcznej jądra).
- Skrypt jest przeznaczony **wyłącznie dla modelu Gigabyte A18**
  (rejestr EC `0x05`). Uruchomienie na innym sprzęcie może uszkodzić
  konfigurację EC lub baterię.
- Zawsze sprawdzaj w dokumentacji lub wśród społeczności, czy rejestr `0x05`
  odpowiada limitowi ładowania w Twoim modelu.

### Wymagania

- Linux z modułem `ec_sys` (zwykle dostępny w standardowym jądrze)
- Python 3
- systemd
- Uprawnienia `sudo`

### Użycie

```bash
sudo python3 battery_limit.py
```

Skrypt:
1. Odczyta i wyświetli bieżący próg ładowania z rejestru EC.
2. Pozwoli wprowadzić nową wartość (20–100%).
3. Zapisze wartość bezpośrednio do rejestru EC.
4. Utworzy i włączy usługę `battery-limit.service`, aby limit przetrwał restart.

### Usunięcie

```bash
sudo systemctl disable --now battery-limit.service
sudo rm /etc/systemd/system/battery-limit.service
sudo systemctl daemon-reload
```

---

## License

Apache-2.0
