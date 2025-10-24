Welcome to the ESP32 wiki!

Python 3.12.6 oder höher installieren

python -m pip install --upgrade pip
python -m pip install esptool

python -m esptool --chip esp32s3 --port COM3 flash-id


2️⃣ Komplettes Flash-Backup erstellen
python -m esptool --chip esp32s3 --port COM3 --baud 115200 read_flash 0x00000 0x400000 C:\esp_backups\esp32s3_flash_4MB_$(Get-Date -Format yyyyMMdd_HHmmss).bin
