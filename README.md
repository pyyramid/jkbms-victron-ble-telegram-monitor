# ☀️ ESP32 Solar & Battery 24V Monitor (ESPHome)

[Українська](#-основні-можливості) | [English](#-english)

Автономна система моніторингу сонячної електростанції (24V LiFePO4 8S) на базі **ESP32-S3** та **ESPHome**. Пристрій зчитує дані по Bluetooth (BLE) з **JK BMS** та контролера **Victron SmartSolar MPPT**, розраховує споживання інвертора та відправляє звіти й критичні сповіщення у **Telegram** (працює повністю автономно, навіть без сервера Home Assistant).

## ✨ Основні можливості

<img width="421" height="355" alt="{B7337E6F-8877-47A8-AC9F-1A938D856806}" src="https://github.com/user-attachments/assets/be428b2b-84f9-4085-8488-a6253c75312b" />

* **Моніторинг JK BMS (BLE):** загальна напруга, струм заряду/розряду, відсоток заряду (SoC), температура батареї (2 датчики) та плати BMS, min/max/delta комірок і статус MOSFET-ключів заряду/розряду (`binary_sensor`, **тільки перегляд**). Окремі сенсори `cell_voltage_1..8` приховані (`internal: true`), а у вебінтерфейсі та Home Assistant виводиться один компактний текстовий рядок **«АКБ Комірки 1–8»** (склад вибирається параметром `cells_display`).
* **Моніторинг Victron MPPT (BLE):** потужність сонячних панелей (Вт), струм заряду, напруга АКБ, виробіток електроенергії за день (кВт·год).
* **Розрахунок навантаження інвертора:** автоматична оцінка споживання інвертора по DC-лінії за формулою $(I_{\text{MPPT}} - I_{\text{BMS}}) \times U_{\text{BMS}}$ (при свіжих даних BMS та MPPT).
* **Вбудований Telegram-бот (без зовнішніх серверів):**
  * Зручна клавіатура в чаті з кнопками **«📊 Поточні показники»** та **«🔋 Комірки»**.
  * Підтримка текстових команд (`/start`, `/status`, `/cells` — тільки перегляд статусу).
  * Захист від спаму та збоїв: гістерезис, debounce проти коротких пускових просадок, backoff при помилках відправки, фільтр обривів NTC-термодатчиків (`-35…100 °C`), автопересинхронізація черги `getUpdates` при пошкодженому/завеликому JSON (опитування кожні 45 с).
* **Локальний веб-інтерфейс:** вбудований веб-сервер (v3) із захистом паролем (Digest Auth, для довіреної LAN) та впорядкованими групами: головні показники АКБ та **«АКБ Комірки 1–8»** угорі, далі інші показники JK BMS, Victron MPPT / інвертор і кнопки тесту Telegram.
* **Безпека та інтеграція з Home Assistant:** шифрування нативного API ESPHome, OTA-оновлення по Wi-Fi (без пароля, для довіреної LAN), синхронізація часу (`sntp`) для перевірки TLS-сертифікатів, `logger` з рівнем `WARN` (`baud_rate: 0`).

## 🚨 Система сповіщень у Telegram

Усі пороги задаються у файлі `alerts.yaml`. Сповіщення про низький заряд у відсотках (`SoC %`) **не відправляється** — контролюється напруга комірок. Типові значення (усі алерти мають повідомлення про відновлення):

* ⚠️ **Напруга комірки:** низька `< 2.88 В` (скидання `> 3.00 В`), критична `< 2.85 В` (скидання `> 2.95 В`), висока `> 3.60 В` (скидання `< 3.55 В`).
* ⚖️ **Розбаланс комірок:** `Δ > 0.10 В` (скидання `< 0.06 В`).
* 🔥 **Перегрів (окремі алерти):** АКБ `> 40 °C` (скидання `< 37 °C`), плата BMS `> 70 °C` (скидання `< 60 °C`).
* 🌡️ **Температурні межі:** заряд при `≥ 45 °C` (скидання `< 42 °C` або припинення заряду), розряд при `≥ 55 °C` (скидання `< 52 °C` або припинення розряду).
* ❄️ **Мороз:** заряд нижче `0 °C` (скидання `> 3 °C` або припинення заряду), розряд при `≤ -15 °C` (скидання `> -12 °C` або припинення розряду).
* ⚡ **Струм:** заряд `≥ 120 А` (скидання `< 108 А`), розряд `≥ 80 А` (скидання `< 72 А`).
* 📡 **Втрата зв'язку:** немає даних від JK BMS (`> 180 с`) або Victron MPPT (`> 300 с`), зокрема якщо пристрій відсутній від самого старту ESP32 (`> 300 с`).

### Попередження у звіті статусу
У звіті **«📊 Поточні показники»** відображається блок `⚠️ Попередження АКБ:` (лише якщо є відхилення):
* Критично низька напруга комірки (`< 2.85 В`) або низька (`< 2.88 В`)
* Висока напруга комірки (`> 3.60 В`)
* Розбаланс комірок Δ (`> 0.10 В`)
* Перегрів АКБ (`> 40 °C`)
* Заряд при перегріві АКБ (`> 45 °C`)
* Перегрів плати BMS (MOSFET) (`> 60 °C`)
* Високий струм розряду (`> 50 А`)
* Холодний заряд АКБ (`< 0 °C`)

### Статус заряду і розряду (тільки перегляд)
Керування MOSFET-ключами з ESP32 та Telegram **вимкнено** (команд перемикання і `switch:` у конфігу немає). Захист і керування виконує виключно сама **JK BMS**.

Поточний стан ключів (`УВІМКН.` / `ВИМКН.` або `—`, якщо дані застаріли) відображається у звіті **«🔋 Комірки»** та в Home Assistant / веб-інтерфейсі як `binary_sensor`.

## 🛠️ Апаратне забезпечення

* **Мікроконтролер:** ESP32-S3-N16R8 (16MB Flash, 8MB Octal PSRAM, фреймворк `esp-idf`, `flash_chip: gd`).
  * *Примітка:* для модулів без Octal PSRAM приберіть або змініть секцію `psram:`, а якщо флеш-чіп іншого виробника (не GigaDevice) — приберіть або змініть `flash_chip: gd` у `esp32 > framework > advanced`.
* **BMS:** JK BMS (протокол `JK02_32S`, плати версій v11+/v14+/PB; для старіших `<v11` змініть на `JK02_24S`).
* **Сонячний контролер:** Victron SmartSolar MPPT із підтримкою BLE Instant Readout.

## ⚙️ Налаштування та встановлення

### 1. Підготовка `secrets.yaml`
Скопіюйте `secrets.yaml.example` у `secrets.yaml` у корені проєкту та заповніть свої дані:

```yaml
wifi_ssid: "YOUR_WIFI_SSID"
wifi_password: "YOUR_WIFI_PASSWORD"
ap_password: "YOUR_STRONG_AP_PASSWORD"

# Згенеруйте валідний 32-байтний base64 ключ / Generate a valid 32-byte base64 key: openssl rand -base64 32
api_key: "BASE64_32_BYTE_KEY"

# Лише ASCII-символи (надійніше для Web Digest Auth) / ASCII characters only (more reliable for Web Digest Auth)
web_password: "YOUR_STRONG_WEB_PASSWORD"

# Дані Telegram-бота / Telegram bot credentials
tg_token: "123456789:ABCDEF_YOUR_BOT_TOKEN"
tg_chat: "123456789"          # для групи починається з мінуса, напр. "-1001234567890" / starts with minus for groups

# Ключ шифрування Victron (можна отримати у додатку VictronConnect) / Victron encryption key (from VictronConnect app)
victron_bindkey: "0123456789abcdef0123456789abcdef"
```

### 2. Налаштування MAC-адрес
У файлі `solar-monitor.yaml` вкажіть реальні MAC-адреси ваших пристроїв:
* У секції `ble_client:` — MAC-адресу **JK BMS**.
* У секції `victron_ble:` — MAC-адресу **Victron MPPT**.

### 3. Компоненти та прошивка
Переконайтеся, що поруч із `solar-monitor.yaml` знаходяться `alerts.yaml`, `secrets.yaml` і папка `my_components/victron_ble` (перевірте, що `YIELD_TODAY` повертає значення у **кВт·год**). Скомпілюйте та прошийте пристрій через **ESPHome Device Builder** або CLI:

```bash
esphome run solar-monitor.yaml
```

---

## 🌐 English

Autonomous solar power monitoring system (24V LiFePO4 8S) built on **ESP32-S3** and **ESPHome**. The device reads data over Bluetooth (BLE) from a **JK BMS** and a **Victron SmartSolar MPPT** charge controller, estimates inverter DC power draw, and sends reports and critical alerts to **Telegram** (works fully standalone, even without a Home Assistant server).

### ✨ Key Features

* **JK BMS Monitoring (BLE):** total voltage, charge/discharge current, state of charge (SoC), battery temperatures (2 probes) and BMS board temperature, cell min/max/delta voltages, and charge/discharge MOSFET key status (`binary_sensor`, **read-only**). Individual `cell_voltage_1..8` sensors are hidden (`internal: true`), and the web UI and Home Assistant show a single compact text row **"АКБ Комірки 1–8"** (selected cells are configured via `cells_display`).
* **Victron MPPT Monitoring (BLE):** PV power (W), charge current, battery voltage, and daily energy yield (kWh).
* **Inverter Load Estimation:** automatic DC-side inverter consumption estimate using $(I_{\text{MPPT}} - I_{\text{BMS}}) \times U_{\text{BMS}}$ (only when both BMS and MPPT data are fresh).
* **Built-in Telegram Bot (no external servers):**
  * Persistent chat keyboard with **"📊 Поточні показники"** (Current readings) and **"🔋 Комірки"** (Cells) buttons.
  * Text command support (`/start`, `/status`, `/cells` — read-only status).
  * Anti-spam and fault protection: hysteresis, debounce against brief inrush voltage sags, retry backoff on send errors, NTC open-circuit/glitch filter (`-35…100 °C`), and automatic `getUpdates` queue resync on corrupted/oversized JSON (polled every 45 s).
* **Local Web Interface:** built-in web server (v3) with password protection (Digest Auth, for a trusted LAN) and sorted groups: main battery metrics and **"АКБ Комірки 1–8"** at the top, followed by remaining JK BMS metrics, Victron MPPT / inverter metrics, and Telegram test buttons.
* **Security & Home Assistant Integration:** encrypted native ESPHome API, Wi-Fi OTA updates (no password, for a trusted LAN), `sntp` time sync for TLS certificate verification, and `logger` set to `WARN` (`baud_rate: 0`).

### 🚨 Telegram Alerts

All thresholds are configured in `alerts.yaml`. Low battery percentage (`SoC %`) alerts are **disabled** — cell voltages are monitored instead. Default values (all alerts include recovery notifications):

* ⚠️ **Cell voltage:** low `< 2.88 V` (reset `> 3.00 V`), critical `< 2.85 V` (reset `> 2.95 V`), high `> 3.60 V` (reset `< 3.55 V`).
* ⚖️ **Cell imbalance:** `Δ > 0.10 V` (reset `< 0.06 V`).
* 🔥 **Overtemperature (separate alerts):** battery `> 40 °C` (reset `< 37 °C`), BMS board `> 70 °C` (reset `< 60 °C`).
* 🌡️ **Temperature limits:** charging at `≥ 45 °C` (reset `< 42 °C` or charging stops), discharging at `≥ 55 °C` (reset `< 52 °C` or discharging stops).
* ❄️ **Cold weather:** charging below `0 °C` (reset `> 3 °C` or charging stops), discharging at `≤ -15 °C` (reset `> -12 °C` or discharging stops).
* ⚡ **Current:** charging `≥ 120 A` (reset `< 108 A`), discharging `≥ 80 A` (reset `< 72 A`).
* 📡 **Connection loss:** no data from JK BMS (`> 180 s`) or Victron MPPT (`> 300 s`), including if a device is absent from ESP32 boot (`> 300 s`).

#### Warnings in Status Report
The **"📊 Поточні показники"** report includes a `⚠️ Попередження АКБ:` block (shown only when deviations are active):
* Critically low cell voltage (`< 2.85 V`) or low (`< 2.88 V`)
* High cell voltage (`> 3.60 V`)
* Cell imbalance Δ (`> 0.10 V`)
* Battery overtemperature (`> 40 °C`)
* Charging while battery is overtemperature (`> 45 °C`)
* BMS board (MOSFET) overtemperature (`> 60 °C`)
* High discharge current (`> 50 A`)
* Cold battery charging (`< 0 °C`)

#### Charge & Discharge Status (Read-Only)
MOSFET key control from ESP32 and Telegram is **disabled** (there are no toggle commands or `switch:` entries in the config). Protection and switching are handled exclusively by the **JK BMS** itself.

The current key state (`УВІМКН.` / `ВИМКН.` or `—` if data is stale) is shown in the **"🔋 Комірки"** report and in Home Assistant / web UI as a `binary_sensor`.

### 🛠️ Hardware

* **Microcontroller:** ESP32-S3-N16R8 (16MB Flash, 8MB Octal PSRAM, `esp-idf` framework, `flash_chip: gd`).
  * *Note:* for modules without Octal PSRAM, remove or adjust the `psram:` section; if your flash chip vendor is not GigaDevice, remove or change `flash_chip: gd` under `esp32 > framework > advanced`.
* **BMS:** JK BMS (`JK02_32S` protocol for v11+/v14+/PB boards; change to `JK02_24S` for older `<v11` boards).
* **Solar Controller:** Victron SmartSolar MPPT with BLE Instant Readout enabled.

### ⚙️ Setup & Installation

#### 1. Prepare `secrets.yaml`
Copy `secrets.yaml.example` to `secrets.yaml` in the project root and fill in your credentials (see example above).

#### 2. Configure MAC Addresses
Set the real MAC addresses of your devices in `solar-monitor.yaml`:
* Under `ble_client:` — **JK BMS** MAC address.
* Under `victron_ble:` — **Victron MPPT** MAC address.

#### 3. Components & Flashing
Ensure `alerts.yaml`, `secrets.yaml`, and the `my_components/victron_ble` folder sit alongside `solar-monitor.yaml` (verify that `YIELD_TODAY` reports in **kWh**). Compile and flash via **ESPHome Device Builder** or CLI:

```bash
esphome run solar-monitor.yaml
```
