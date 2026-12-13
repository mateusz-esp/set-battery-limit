# Gigabyte EC Battery Limit (A18)

Skrypt do ustawiania limitu ładowania baterii przez bezpośredni zapis do
rejestru Embedded Controller (EC) w laptopach **Gigabyte A18**.

Dzięki temu limit ładowania (np. 60–80%) działa również po restarcie —
skrypt tworzy usługę systemd, która przywraca wartość przy każdym starcie
systemu, w tym po wybudzeniu ze suspend/hibernacji.

##  Ostrzeżenia

- **Skrypt wymaga uprawnień roota** i zapisuje bezpośrednio do rejestru EC.
  Nieprawidłowa wartość lub brak compatybilności sprzętu może prowadzić do
  niestabilności systemu.
- Skrypt ładuje moduł `ec_sys` z opcją `write_support=1`, co **obniża
  bezpieczeństwo jądra** (pozwala na zapis do pamięci podręcznej jądra).
- Skrypt jest przeznaczony **wyłącznie dla modelu Gigabyte A18**
  (rejestr EC `0x05`). Uruchomienie na innym sprzęcie może uszkodzić
  konfigurację EC lub baterię.
- Zawsze sprawdzaj w dokumentacji svc / społeczności, czy rejestr `0x05`
  odpowiada limitowi ładowania w Twoim modelu.

## Wymagania

- Linux z modułem `ec_sys` (zwykle dostępny w standardowym jądrze)
- Python 3
- systemd
- Uprawnienia `sudo`

## Użycie

```bash
sudo python3 battery_limit.py
```

## Usunięcie

```bash
sudo systemctl disable --now battery-limit.service
sudo rm /etc/systemd/system/battery-limit.service
sudo systemctl daemon-reload
