# Tuya RGBCCT 8002 for Home Assistant

# Tuya RGBCCT 8002 for Home Assistant

Local control for paired Tuya RGBCCT 8002 BLE lamps through a Bluetooth advertisement transmitter. Each lamp gets its own Home Assistant light entity with on/off, brightness, white temperature, and HSV color selection. For chandeliers, create a Home Assistant light group under Settings → Devices & Services → Helpers.

Home Assistant stores the lamp keys and encodes commands. The transmitter only sends the 31-byte BLE advertisement frame. Add more lamps in Home Assistant without reflashing firmware.

## Transmitter options

Two transmitter paths are supported:

1. **ESP32 (original path)**
   A classic ESP32 running ESPHome with the ESP-IDF Bluedroid stack and the custom action ending in `_tuya_8002_send`.

2. **Android BLE proxy (this branch)**
   An Android phone running the `trylik/homeassistant-mobile-ble-proxy` fork with `ble_adv` enabled. It exposes an ESPHome action ending in `_adv_svc_v1`, which this branch uses instead of `_tuya_8002_send`.

This branch targets the Android proxy path only. It replaces `const.py` and `transport.py`; all other integration files stay unchanged.

## Requirements

- Home Assistant 2026.11 or newer, with Bluetooth and ESPHome integrations.
- Lamp paired in Tuya Smart, with a Tuya localKey. If the built-in Tuya integration already exposes the lamp in its device cache, setup can reuse that key automatically. This is the device secret from authorized Tuya device metadata, not an IoT project API access key. A Tuya cloud account is needed if device metadata is not cached. After setup, normal control is local.
- For ESP32: classic ESP32, ESPHome 2026.11.0 example, ESP-IDF Bluedroid.
- For Android proxy: `https://github.com/trylik/homeassistant-mobile-ble-proxy`, version `v2026.08.8-hatab63` or newer, with `BLE advertisement proxy (ble_adv)` enabled.

## Installation

### Android BLE proxy path

1. Install the trylik fork on the Android phone.
2. Open **Proxy configuration → Integrations & logging**, enable **BLE advertisement proxy (`ble_adv`)**, save, then Stop proxy → Start proxy. If the action does not appear in HA, force stop the App and start the proxy again, because `ble_adv` is read only when the ESPHome service starts.
3. In Home Assistant, add the phone as an ESPHome integration: Settings → Devices & Services → Add Integration → ESPHome → phone IP:6053 + the API encryption key shown in the App.
4. In Developer Tools → Actions, confirm that an action ending in `_adv_svc_v1` exists, e.g. `esphome.android_ble_proxy_adv_svc_v1`.
5. Install `Tuya RGBCCT 8002` from this branch (`custom_components/tuya_rgbcct_8002`), then restart Home Assistant if needed.

### ESP32 path

Keep the original ESPHome transmitter YAML. Confirm that Developer Tools → Actions contains an action ending in `_tuya_8002_send`.

## Adding a lamp

Go to Settings → Devices & Services → Add → Tuya RGBCCT 8002.

- Choose **Select a lamp from Tuya**, or use **Learn from Tuya Smart** / **Enter known lamp parameters**.
- Select the ESPHome transmit action:
  - Android proxy: `_adv_svc_v1`
  - ESP32: `_tuya_8002_send`
- When the capture screen opens, use Tuya Smart over Bluetooth to switch this lamp off and on once within two minutes, then submit. The integration verifies the two captured frames with the key before creating the light.
- Close Tuya Smart and test the new light in Home Assistant. Repeat for each lamp.

## Notes

- White temperature range: 2700–6500 K, relative warm-to-cool scale.
- White brightness uses a 10–1000 device scale. Color brightness uses 1–100%, saturation 0–100%.
- BLE transmissions are serialized; white updates may send multiple frames.
- Android BLE proxy clamps broadcast duration to roughly 350–3000 ms. A command can take about 1 second.
- Scene effects, music modes, device schedules, and Do Not Disturb are out of scope.

## Compatibility

This branch is only for the Android BLE proxy `_adv_svc_v1` path. It replaces the original ESP32 `_tuya_8002_send` path. For upstream use, a configurable transmitter mode or automatic detection between `_tuya_8002_send` and `_adv_svc_v1` would be better.

Tested: on/off through the Tuya Smart learning flow with no ESP32 and no Tuya gateway. Brightness, color temperature, and RGB modes were not fully verified.
中文版
# Tuya RGBCCT 8002 for Home Assistant

通过蓝牙广播发射端，本地控制已配对的 Tuya RGBCCT 8002 BLE 灯泡。每盏灯都会在 Home Assistant 中获得一个自己的灯实体，支持开关、亮度、白温和 HSV 色彩选择。对于吊灯，可在 **设置 → 设备与服务 → 辅助元素** 中把各个灯具创建成 Home Assistant 灯组。

Home Assistant 保存灯泡密钥并编码命令。发射端只负责发送 31 字节的 BLE 广播帧。在 Home Assistant 里添加更多灯泡，不需要重新刷固件。

## 发射端选项

支持两种发射路径：

1. **ESP32（原始路径）**  
   使用经典 ESP32，运行 ESPHome，启用 ESP-IDF Bluedroid 协议栈，并使用以 `_tuya_8002_send` 结尾的自定义动作。

2. **Android BLE 代理（本分支）**  
   使用运行 `trylik/homeassistant-mobile-ble-proxy` 分支的安卓手机，并启用 `ble_adv`。它会暴露一个以 `_adv_svc_v1` 结尾的 ESPHome 动作，本分支使用这个动作替代 `_tuya_8002_send`。

本分支只针对 Android 代理路径。它只替换 `const.py` 和 `transport.py`，其余集成文件保持不变。

## 要求

- Home Assistant 2026.11 或更新版本，并支持蓝牙和 ESPHome 集成。
- 灯泡已在涂鸦智能中配对，并拥有 Tuya 本地密钥 `localKey`。如果内置的 Tuya 集成已经在设备缓存中暴露了该灯泡，安装程序可以自动复用这个密钥。这是已授权涂鸦设备元数据中的设备密钥，不是 IoT 项目的 API 访问密钥。如果设备元数据尚未缓存，则需要 Tuya 云账号来获取设备元数据。设置完成后，正常控制都在本地进行。
- ESP32 路径：经典 ESP32，ESPHome 2026.11.0 示例，ESP-IDF Bluedroid。
- Android 代理路径：`https://github.com/trylik/homeassistant-mobile-ble-proxy`，版本 `v2026.08.8-hatab63` 或更新版本，并启用 `BLE advertisement proxy (ble_adv)`。

## 安装

### Android BLE 代理路径

1. 在安卓手机上安装 trylik 分支版本。
2. 打开 **Proxy configuration → Integrations & logging**，启用 **BLE advertisement proxy (`ble_adv`)**，保存，然后 Stop proxy → Start proxy。如果动作没有出现在 HA 中，请强制停止 App 后重新启动代理，因为 `ble_adv` 只在 ESPHome 服务启动时读取一次。
3. 在 Home Assistant 中把手机添加为 ESPHome 集成：**设置 → 设备与服务 → 添加集成 → ESPHome → 手机 IP:6053 + App 中显示的 API 加密密钥**。
4. 在 **开发者工具 → 动作** 中确认存在以 `_adv_svc_v1` 结尾的动作，例如 `esphome.android_ble_proxy_adv_svc_v1`。
5. 从本分支安装 `Tuya RGBCCT 8002`（`custom_components/tuya_rgbcct_8002`），必要时重启 Home Assistant。

### ESP32 路径

保留原来的 ESPHome 发射端 YAML。确认 **开发者工具 → 动作** 中存在以 `_tuya_8002_send` 结尾的动作。

## 添加灯泡

进入 **设置 → 设备与服务 → 添加 → Tuya RGBCCT 8002**。

- 选择 **Select a lamp from Tuya**，或使用 **Learn from Tuya Smart** / **Enter known lamp parameters**。
- 选择 ESPHome 发射动作：
  - Android 代理：`_adv_svc_v1`
  - ESP32：`_tuya_8002_send`
- 当捕获画面打开时，在两分钟内使用涂鸦智能的蓝牙功能把这盏灯关闭并打开一次，然后提交。集成会在创建灯实体前，用你的密钥核对捕获到的两帧。
- 关闭涂鸦智能，并在 Home Assistant 中测试新灯。每增加一盏灯都重复相同步骤。

## 说明

- 白光色温范围：2700–6500 K，使用相对暖到冷的刻度。
- 白色亮度使用 10–1000 的设备刻度。彩色亮度使用 1–100%，饱和度使用 0–100%。
- BLE 发送是串行化的；白光更新可能会发送多帧。
- Android BLE 代理会把广播时长限制在大约 350–3000 毫秒。单条命令可能需要约 1 秒。
- 场景特效、音乐模式、设备排程和免打扰不在本集成范围内。

## 兼容性

本分支仅适用于 Android BLE 代理的 `_adv_svc_v1` 路径。它会替换原来的 ESP32 `_tuya_8002_send` 路径。若要合并到上游，最好做成可配置的发射端模式，或自动检测 `_tuya_8002_send` 与 `_adv_svc_v1` 两种动作。

已测试：无 ESP32、无涂鸦网关，通过涂鸦智能学习流程控制开关。亮度、色温和 RGB 模式尚未完整验证。
