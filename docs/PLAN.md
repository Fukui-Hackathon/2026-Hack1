# NavStick - 仮想点字ブロック ナビゲーションシステム 実装計画書

## 1. プロジェクト概要

### 名前
**NavStick**（仮称） — 白杖取り付け型 振動ナビゲーションデバイス

### コンセプト
視覚障害者が点字ブロックのない場所でも安全にまっすぐ歩けるよう、白杖に取り付けるアタッチメント型デバイスとスマホアプリの組み合わせでルート誘導を行う。最大の差別化ポイントは**「仮想点字ブロック」機能** — 点字ブロックの凹凸を踏んでいる感覚を振動で再現し、ルートからのズレをリアルタイムに左右の振動差で伝える。

### 競合比較

| 項目 | あしらせ | WeWALK | NavStick（本プロジェクト） |
|------|---------|--------|--------------------------|
| 価格 | 約2.2万円 | 約10万円 | 目標2〜3万円 |
| 形態 | 靴インソール型 | 白杖グリップ型 | 白杖アタッチメント型 |
| センサー | GPS | 超音波センサー | ToF（MVPでは非搭載） |
| フィードバック | 足裏振動（6点配置） | グリップ振動 | グリップ左右2点振動 |
| 特許 | 靴の甲・側面・かかと6点配置 | 超音波+白杖グリップ振動 | ToF（光学式）+ 仮想点字ブロック |
| 仮想点字ブロック | なし | なし | **あり（独自機能）** |

### 特許回避ポイント
- WeWALKの超音波センサー特許 → ToFセンサー（光学式）で回避
- あしらせの靴インソール特許 → 白杖グリップ型で回避
- 仮想点字ブロックによるルート誘導は既存特許に該当しない

---

## 2. システムアーキテクチャ

### 全体構成図

```
┌─────────────────────────────────────────────────────────────────┐
│                        スマートフォン（Flutter）                    │
│                                                                   │
│  ┌──────────┐  ┌──────────────┐  ┌─────────────────────────┐   │
│  │ 音声入力  │  │ Google Maps  │  │ ナビゲーションエンジン    │   │
│  │ /テキスト │→│ Directions   │→│ - GPS取得               │   │
│  │ 入力UI   │  │ API          │  │ - カルマンフィルタ        │   │
│  └──────────┘  └──────────────┘  │ - Cross-track distance  │   │
│                                   │ - Dead Reckoning        │   │
│                                   │ - マップマッチング        │   │
│                                   └───────────┬─────────────┘   │
│                                               │                  │
│                                   ┌───────────▼─────────────┐   │
│                                   │ 振動パターン決定ロジック   │   │
│                                   └───────────┬─────────────┘   │
│                                               │                  │
│                                   ┌───────────▼─────────────┐   │
│                                   │ BLE通信マネージャー       │   │
│                                   └───────────┬─────────────┘   │
└───────────────────────────────────────────────┼──────────────────┘
                                                │ BLE (GATT)
┌───────────────────────────────────────────────┼──────────────────┐
│                      白杖デバイス（ESP32）       │                  │
│                                   ┌───────────▼─────────────┐   │
│                                   │ BLE GATT Server         │   │
│                                   └───────────┬─────────────┘   │
│                                               │                  │
│                                   ┌───────────▼─────────────┐   │
│                                   │ 振動モーター制御          │   │
│                                   │ PWM: 左モーター / 右モーター│  │
│                                   └─────────────────────────┘   │
└──────────────────────────────────────────────────────────────────┘
```

### 通信フロー

```
[ユーザー]
  │ 音声 or テキストで行き先入力
  ▼
[スマホアプリ]
  │ (1) Google Maps Directions API → ルート（ポリライン）取得
  │ (2) GPS取得（50ms周期でカルマンフィルタ適用）
  │ (3) 加速度+コンパスでDead Reckoning補完
  │ (4) OSM歩道データにマップマッチング
  │ (5) Cross-track distance算出（ルートからのズレ）
  │ (6) ズレ量 → 振動パターン決定
  │ (7) 振動コマンド生成
  ▼
[BLE GATT Write] ── 100ms周期 ──→ [ESP32]
                                     │ (8) コマンド解析
                                     │ (9) PWM値設定
                                     ▼
                                   [左モーター] [右モーター]
```

---

## 3. ハードウェア設計

### 部品リスト（BOM）

| 部品 | 型番/仕様 | 数量 | 単価（税込概算） | 備考 |
|------|----------|------|----------------|------|
| マイコン | ESP32-DevKitC V4 (ESP32-WROOM-32E) | 1 | ¥1,200 | BLE 4.2内蔵、技適取得済み |
| 振動モーター | ERMモーター 3V DC (1020サイズ) | 2 | ¥150 | 10mm x 2.0mm コイン型 |
| モータードライバ | DRV8833 デュアルHブリッジ | 1 | ¥350 | 2ch PWM制御、1個で左右制御可能 |
| バッテリー | LiPo 3.7V 700mAh | 1 | ¥600 | JST-PHコネクタ付 |
| 充電モジュール | TP4056 USB-C充電モジュール | 1 | ¥200 | 過充電・過放電保護付き |
| 電圧レギュレータ | AMS1117-3.3V | 1 | ¥50 | LiPo→3.3V安定化 |
| その他 | ユニバーサル基板、配線、コネクタ | - | ¥500 | |
| ケース | 3Dプリント or 既製品 | 1 | ¥500 | 白杖クリップ取付用 |
| **合計** | | | **約¥3,550** | |

### 回路接続図

```
[LiPo 3.7V 700mAh]
  │
  ├──→ [TP4056 USB-C充電] ←── USB-C
  │
  ├──→ [AMS1117-3.3V] ──→ ESP32 3V3ピン
  │
  └──→ [DRV8833 VM] (モーター電源: 3.7V直結)

[ESP32]
  GPIO25 (PWM Ch0) ──→ DRV8833 AIN1 (左モーター正転)
  GPIO26 (PWM Ch1) ──→ DRV8833 AIN2 (左モーター逆転) ※GNDに固定でもOK
  GPIO27 (PWM Ch2) ──→ DRV8833 BIN1 (右モーター正転)
  GPIO14 (PWM Ch3) ──→ DRV8833 BIN2 (右モーター逆転) ※GNDに固定でもOK
  GND ──→ DRV8833 GND

[DRV8833]
  AOUT1/AOUT2 ──→ 左ERMモーター
  BOUT1/BOUT2 ──→ 右ERMモーター
  nSLEEP ──→ ESP32 GPIO13 (HIGH=有効)
```

### 振動モーター配置

```
白杖グリップ上面図:

  ←── 杖先側                     握り側 ──→

  [左ERM]  ────── グリップ ──────  [右ERM]
   ~30mm          ~80mm           ~30mm

  ※ 左右のモーターは指の感覚で区別できる距離（約80mm間隔）
  ※ クリップで白杖グリップに固定、ケースで防水
```

---

## 4. ソフトウェア設計

### 4.1 ESP32ファームウェア

#### 開発環境
- Arduino IDE 2.x + ESP32 Board Package v2.0.x
- ライブラリ: BLEDevice（ESP32 BLE Arduino）

#### BLE GATT設計

```
Service: NavStick Vibration Service
  UUID: "4e615653-7469-636b-0001-000000000000"

  Characteristic: Vibration Command
    UUID: "4e615653-7469-636b-0001-000000000001"
    Properties: Write Without Response
    Format: 3 bytes
      Byte 0: 左モーター強度 (0-255, PWM duty cycle)
      Byte 1: 右モーター強度 (0-255, PWM duty cycle)
      Byte 2: パターンID (0x00=直接制御, 0x01=到着通知, 0xFF=停止)

  Characteristic: Device Status
    UUID: "4e615653-7469-636b-0001-000000000002"
    Properties: Read, Notify
    Format: 2 bytes
      Byte 0: バッテリーレベル (0-100%)
      Byte 1: 接続状態 (0x00=idle, 0x01=navigating)
```

#### ファームウェア主要コード

```cpp
// navstick.ino

#include <BLEDevice.h>
#include <BLEUtils.h>
#include <BLEServer.h>

// PWMチャンネル設定
#define LEFT_MOTOR_PIN   25
#define RIGHT_MOTOR_PIN  27
#define MOTOR_SLEEP_PIN  13
#define PWM_FREQ         1000  // 1kHz
#define PWM_RESOLUTION   8     // 8bit (0-255)
#define PWM_CH_LEFT      0
#define PWM_CH_RIGHT     1

// BLE UUIDs
#define SERVICE_UUID        "4e615653-7469-636b-0001-000000000000"
#define CHAR_VIBRATION_UUID "4e615653-7469-636b-0001-000000000001"
#define CHAR_STATUS_UUID    "4e615653-7469-636b-0001-000000000002"

class VibrationCallback : public BLECharacteristicCallbacks {
  void onWrite(BLECharacteristic *pChar) {
    uint8_t *data = pChar->getData();
    size_t len = pChar->getLength();
    if (len >= 3) {
      uint8_t leftIntensity  = data[0];
      uint8_t rightIntensity = data[1];
      uint8_t patternId      = data[2];

      if (patternId == 0xFF) {
        // 停止
        ledcWrite(PWM_CH_LEFT, 0);
        ledcWrite(PWM_CH_RIGHT, 0);
      } else if (patternId == 0x01) {
        // 到着通知: 長振動x3
        arrivalPattern();
      } else {
        // 直接制御
        ledcWrite(PWM_CH_LEFT, leftIntensity);
        ledcWrite(PWM_CH_RIGHT, rightIntensity);
      }
    }
  }
};

void arrivalPattern() {
  for (int i = 0; i < 3; i++) {
    ledcWrite(PWM_CH_LEFT, 200);
    ledcWrite(PWM_CH_RIGHT, 200);
    delay(500);
    ledcWrite(PWM_CH_LEFT, 0);
    ledcWrite(PWM_CH_RIGHT, 0);
    delay(300);
  }
}

void setup() {
  // PWM設定
  ledcSetup(PWM_CH_LEFT, PWM_FREQ, PWM_RESOLUTION);
  ledcSetup(PWM_CH_RIGHT, PWM_FREQ, PWM_RESOLUTION);
  ledcAttachPin(LEFT_MOTOR_PIN, PWM_CH_LEFT);
  ledcAttachPin(RIGHT_MOTOR_PIN, PWM_CH_RIGHT);
  pinMode(MOTOR_SLEEP_PIN, OUTPUT);
  digitalWrite(MOTOR_SLEEP_PIN, HIGH);

  // BLE初期化
  BLEDevice::init("NavStick");
  BLEServer *pServer = BLEDevice::createServer();
  BLEService *pService = pServer->createService(SERVICE_UUID);

  BLECharacteristic *pVibChar = pService->createCharacteristic(
    CHAR_VIBRATION_UUID,
    BLECharacteristic::PROPERTY_WRITE_NR
  );
  pVibChar->setCallbacks(new VibrationCallback());

  pService->start();
  BLEAdvertising *pAdv = BLEDevice::getAdvertising();
  pAdv->addServiceUUID(SERVICE_UUID);
  pAdv->start();
}

void loop() {
  delay(10); // BLEイベント処理はバックグラウンド
}
```

---

### 4.2 Flutterアプリ

#### 使用パッケージ

| パッケージ | バージョン | 用途 |
|-----------|----------|------|
| `flutter_blue_plus` | ^1.31.0 | BLE通信 |
| `google_maps_flutter` | ^2.6.0 | 地図表示 |
| `geolocator` | ^11.0.0 | GPS取得 |
| `http` | ^1.2.0 | Directions API呼び出し |
| `flutter_tts` | ^4.0.0 | 音声読み上げ（TTS） |
| `speech_to_text` | ^6.6.0 | 音声入力 |
| `provider` | ^6.1.0 | 状態管理 |
| `sensors_plus` | ^4.0.0 | 加速度・ジャイロ（Dead Reckoning） |
| `flutter_compass` | ^0.8.0 | 方位取得 |
| `google_polyline_algorithm` | ^3.1.0 | ポリラインデコード |
| `permission_handler` | ^11.3.0 | 権限管理 |

#### ディレクトリ構成

```
lib/
├── main.dart
├── app.dart
│
├── config/
│   ├── constants.dart                 # 閾値・定数定義
│   └── api_keys.dart                  # APIキー（.gitignore対象）
│
├── models/
│   ├── route_point.dart               # 緯度経度+メタデータ
│   ├── navigation_state.dart          # ナビ状態（ズレ量・方向等）
│   └── vibration_command.dart         # 振動コマンドモデル
│
├── services/
│   ├── ble_service.dart               # BLE接続・コマンド送信
│   ├── location_service.dart          # GPS取得+カルマンフィルタ
│   ├── route_service.dart             # Directions API呼び出し
│   ├── navigation_engine.dart         # Cross-track distance計算
│   ├── vibration_pattern_service.dart # ズレ→振動パターン変換
│   ├── dead_reckoning_service.dart    # 歩数計+コンパス補完
│   └── map_matching_service.dart      # OSM歩道スナップ
│
├── providers/
│   ├── navigation_provider.dart       # ナビ状態管理
│   ├── ble_provider.dart              # BLE接続状態管理
│   └── destination_provider.dart      # 目的地管理
│
├── screens/
│   ├── home_screen.dart               # 目的地入力画面
│   ├── navigation_screen.dart         # ナビ中画面（地図+状態表示）
│   └── settings_screen.dart           # 設定画面
│
├── widgets/
│   ├── voice_input_button.dart        # 音声入力ボタン
│   ├── connection_status.dart         # BLE接続状態表示
│   ├── deviation_indicator.dart       # ズレ量の視覚表示（デバッグ用）
│   └── route_map.dart                 # 地図上のルート描画
│
└── utils/
    ├── geo_math.dart                  # Haversine, Cross-track等
    ├── kalman_filter.dart             # カルマンフィルタ実装
    └── polyline_decoder.dart          # Googleポリライン解析
```

#### 主要クラス設計

**NavigationEngine（中核クラス）**

```dart
class NavigationEngine {
  final LocationService _locationService;
  final RouteService _routeService;
  final VibrationPatternService _vibrationService;
  final BleService _bleService;
  final DeadReckoningService _drService;

  List<LatLng> _routePolyline = [];
  int _currentSegmentIndex = 0;
  Timer? _navigationTimer;

  /// ナビゲーション開始
  Future<void> startNavigation(String destination) async {
    // 1. ルート取得
    _routePolyline = await _routeService.getRoute(
      origin: await _locationService.getCurrentPosition(),
      destination: destination,
    );

    // 2. 100ms周期でナビゲーションループ開始
    _navigationTimer = Timer.periodic(
      Duration(milliseconds: 100),
      (_) => _navigationTick(),
    );
  }

  /// ナビゲーションティック（100ms毎）
  void _navigationTick() {
    // GPS + Dead Reckoning で現在位置推定
    final position = _locationService.getFilteredPosition();
    final drPosition = _drService.estimate(position);

    // Cross-track distance計算
    final deviation = GeoMath.crossTrackDistance(
      point: drPosition,
      lineStart: _routePolyline[_currentSegmentIndex],
      lineEnd: _routePolyline[_currentSegmentIndex + 1],
    );

    // セグメント進行判定
    _updateSegmentIndex(drPosition);

    // 曲がり角までの距離
    final distanceToTurn = _distanceToNextTurn();

    // 振動パターン決定
    final command = _vibrationService.determine(
      deviation: deviation,
      distanceToTurn: distanceToTurn,
      turnDirection: _nextTurnDirection(),
      isArrived: _isNearDestination(drPosition),
    );

    // BLEで送信
    _bleService.sendVibrationCommand(command);
  }
}
```

**GeoMath（地理計算ユーティリティ）**

```dart
class GeoMath {
  static const double earthRadius = 6371000; // メートル

  /// Haversine公式による2点間距離
  static double haversineDistance(LatLng a, LatLng b) {
    final dLat = _toRad(b.latitude - a.latitude);
    final dLon = _toRad(b.longitude - a.longitude);
    final lat1 = _toRad(a.latitude);
    final lat2 = _toRad(b.latitude);

    final h = sin(dLat / 2) * sin(dLat / 2) +
              cos(lat1) * cos(lat2) * sin(dLon / 2) * sin(dLon / 2);
    final c = 2 * atan2(sqrt(h), sqrt(1 - h));
    return earthRadius * c;
  }

  /// Cross-track distance（ルートからの横方向ズレ）
  /// 正の値 = ルートの左側、負の値 = ルートの右側
  static double crossTrackDistance({
    required LatLng point,
    required LatLng lineStart,
    required LatLng lineEnd,
  }) {
    final distAP = haversineDistance(lineStart, point) / earthRadius;
    final bearingAP = _bearing(lineStart, point);
    final bearingAB = _bearing(lineStart, lineEnd);

    return asin(sin(distAP) * sin(bearingAP - bearingAB)) * earthRadius;
  }

  /// Along-track distance（ルート上の進行距離）
  static double alongTrackDistance({
    required LatLng point,
    required LatLng lineStart,
    required LatLng lineEnd,
  }) {
    final distAP = haversineDistance(lineStart, point) / earthRadius;
    final xtd = crossTrackDistance(
      point: point, lineStart: lineStart, lineEnd: lineEnd,
    ) / earthRadius;
    return acos(cos(distAP) / cos(xtd)) * earthRadius;
  }

  static double _bearing(LatLng from, LatLng to) {
    final dLon = _toRad(to.longitude - from.longitude);
    final lat1 = _toRad(from.latitude);
    final lat2 = _toRad(to.latitude);
    final y = sin(dLon) * cos(lat2);
    final x = cos(lat1) * sin(lat2) - sin(lat1) * cos(lat2) * cos(dLon);
    return atan2(y, x);
  }

  static double _toRad(double deg) => deg * pi / 180;
}
```

**KalmanFilter（GPS精度補正）**

```dart
class KalmanFilter1D {
  double _estimate;
  double _errorEstimate;
  final double _processNoise;
  final double _measurementNoise;

  KalmanFilter1D({
    required double initialEstimate,
    double errorEstimate = 1.0,
    double processNoise = 0.01,
    double measurementNoise = 3.0,
  })  : _estimate = initialEstimate,
        _errorEstimate = errorEstimate,
        _processNoise = processNoise,
        _measurementNoise = measurementNoise;

  double update(double measurement) {
    _errorEstimate += _processNoise;
    final kalmanGain = _errorEstimate / (_errorEstimate + _measurementNoise);
    _estimate = _estimate + kalmanGain * (measurement - _estimate);
    _errorEstimate = (1 - kalmanGain) * _errorEstimate;
    return _estimate;
  }
}

class LocationKalmanFilter {
  final KalmanFilter1D _latFilter;
  final KalmanFilter1D _lngFilter;

  LocationKalmanFilter()
      : _latFilter = KalmanFilter1D(
          initialEstimate: 0,
          measurementNoise: 3.0,
        ),
        _lngFilter = KalmanFilter1D(
          initialEstimate: 0,
          measurementNoise: 3.0,
        );

  LatLng filter(LatLng raw) {
    return LatLng(
      _latFilter.update(raw.latitude),
      _lngFilter.update(raw.longitude),
    );
  }
}
```

---

### 4.3 仮想点字ブロック アルゴリズム

#### 振動パターン決定ロジック

```dart
class VibrationPatternService {
  // 閾値定数
  static const double thresholdSmall = 1.5;  // メートル: 軽微なズレ
  static const double thresholdLarge = 5.0;  // メートル: 大幅ズレ
  static const double turnApproachDist = 10.0; // メートル: 曲がり角接近通知
  static const double arrivalDist = 5.0;     // メートル: 到着判定

  // 振動強度定数
  static const int intensityWeak = 40;
  static const int intensityMedium = 100;
  static const int intensityStrong = 200;
  static const int intensityMax = 255;

  VibrationCommand determine({
    required double deviation,      // 正=左ズレ, 負=右ズレ
    required double distanceToTurn,
    required TurnDirection? turnDirection,
    required bool isArrived,
  }) {
    // 到着判定
    if (isArrived) {
      return VibrationCommand(left: intensityMax, right: intensityMax, patternId: 0x01);
    }

    final absDeviation = deviation.abs();

    // 大幅ズレ（5m超）: 左右両方強振動で警告
    if (absDeviation > thresholdLarge) {
      return VibrationCommand(left: intensityMax, right: intensityMax, patternId: 0x00);
    }

    int leftIntensity;
    int rightIntensity;

    if (absDeviation <= thresholdSmall) {
      // ルート上: 左右均等の軽いリズム
      leftIntensity = intensityMedium;
      rightIntensity = intensityMedium;
    } else if (deviation > 0) {
      // 左にズレた → 右モーター強く（「右に戻れ」）
      final ratio = (absDeviation - thresholdSmall) / (thresholdLarge - thresholdSmall);
      leftIntensity = intensityWeak;
      rightIntensity = intensityMedium + ((intensityStrong - intensityMedium) * ratio).toInt();
    } else {
      // 右にズレた → 左モーター強く（「左に戻れ」）
      final ratio = (absDeviation - thresholdSmall) / (thresholdLarge - thresholdSmall);
      leftIntensity = intensityMedium + ((intensityStrong - intensityMedium) * ratio).toInt();
      rightIntensity = intensityWeak;
    }

    // 曲がり角接近時: 曲がる側を強調
    if (distanceToTurn < turnApproachDist && turnDirection != null) {
      final urgency = 1.0 - (distanceToTurn / turnApproachDist);
      if (turnDirection == TurnDirection.left) {
        leftIntensity = (leftIntensity + (intensityStrong * urgency)).toInt().clamp(0, 255);
      } else {
        rightIntensity = (rightIntensity + (intensityStrong * urgency)).toInt().clamp(0, 255);
      }
    }

    return VibrationCommand(
      left: leftIntensity.clamp(0, 255),
      right: rightIntensity.clamp(0, 255),
      patternId: 0x00,
    );
  }
}
```

#### リズム制御

```dart
class RhythmController {
  int _rhythmIntervalMs = 600; // 通常リズム間隔

  /// 曲がり角接近時にリズムを速くする
  void updateRhythm({required double distanceToTurn}) {
    if (distanceToTurn < 10.0) {
      // 10m→600ms、0m→200ms にリニア補間
      _rhythmIntervalMs = (200 + (400 * distanceToTurn / 10.0)).toInt();
    } else {
      _rhythmIntervalMs = 600;
    }
  }

  /// リズムのON/OFFを判定（100ms tickで呼び出し）
  bool shouldVibrate(int tickCount) {
    final periodTicks = _rhythmIntervalMs ~/ 100;
    final onTicks = (periodTicks * 0.4).toInt(); // 40%がON
    return (tickCount % periodTicks) < onTicks;
  }
}
```

---

## 5. BLE通信プロトコル設計

### GATT Service/Characteristic 定義

```
Service: NavStick Navigation Service
  UUID: 4e615653-7469-636b-0001-000000000000

  Characteristic: Vibration Command
    UUID: 4e615653-7469-636b-0001-000000000001
    Properties: Write Without Response
    データフォーマット (3 bytes):
      Byte 0: 左モーター強度 (0-255)
      Byte 1: 右モーター強度 (0-255)
      Byte 2: パターンID
        0x00 = 直接制御（Byte 0/1のPWM値をそのまま適用）
        0x01 = 到着通知（長振動x3 パターン実行）
        0x02 = 接続確認（短い振動1回）
        0xFF = 全停止

  Characteristic: Device Status
    UUID: 4e615653-7469-636b-0001-000000000002
    Properties: Read, Notify（5秒間隔）
    データフォーマット (2 bytes):
      Byte 0: バッテリーレベル (0-100%)
      Byte 1: 動作状態
        0x00 = Idle（待機中）
        0x01 = Navigating（ナビ中）
        0x02 = Error（エラー）
```

### 通信タイミング

```
アプリ → デバイス: 振動コマンド  100ms周期（Write Without Response）
デバイス → アプリ: ステータス    5000ms周期（Notify）
接続パラメータ:
  Connection Interval: 15ms (min) - 30ms (max)
  Slave Latency: 0
  Supervision Timeout: 4000ms
```

---

## 6. 開発フェーズ（ロードマップ）

### MVP（ハッカソン）— 仮想点字ブロックのみ
**期間: ハッカソン当日（1日）**

- ESP32 + ERMモーター2個の振動制御
- BLE接続（スマホ→デバイス）
- Google Maps Directions APIでルート取得
- GPSベースのCross-track distance計算
- 振動パターン6種の実装
- 基本的な音声入力で目的地設定
- デモ用の簡易UI

### Phase 1 — 精度向上（ハッカソン後 1-2週間）
- カルマンフィルタによるGPS精度向上
- Dead Reckoning（加速度+コンパス）実装
- OSM歩道データによるマップマッチング
- 安全側ルーティング（建物寄り誘導ライン算出）
- バッテリー残量のBLE通知

### Phase 2 — 障害物検知（1-2ヶ月）
- VL53L1X ToFセンサー搭載（検知距離4m）
- 障害物距離に応じた振動パターン追加
- 段差・階段の検知ロジック

### Phase 3 — 製品化（3-6ヶ月）
- PCB基板設計（専用基板）
- 防水ケース設計（IP54以上）
- バッテリー最適化（低消費電力モード）
- iOS/Android両対応テスト
- ユーザーテスト（視覚障害者による実地評価）
- 量産コスト最適化（目標2万円以下）

---

## 7. ハッカソン当日の実装タイムライン

**前提: 8時間（10:00-18:00）**

| 時間 | フェーズ | タスク | 成果物 |
|------|---------|-------|-------|
| 10:00-10:30 | キックオフ | 役割分担、環境構築確認 | 開発環境Ready |
| 10:30-12:00 | HW基盤 | ESP32+モーター配線、PWM動作確認 | モーター振動OK |
| 10:30-12:00 | SW基盤 | Flutterプロジェクト作成、BLE接続実装 | BLE接続OK |
| 10:30-12:00 | API基盤 | Directions API呼び出し、ポリライン取得 | ルート取得OK |
| 12:00-13:00 | 昼食 | — | — |
| 13:00-14:30 | BLE結合 | スマホ→ESP32 振動コマンド送受信 | BLE振動制御OK |
| 13:00-14:30 | ナビエンジン | Cross-track distance計算実装 | ズレ計算OK |
| 14:30-16:00 | 統合 | ナビエンジン+振動パターン+BLE送信を結合 | 仮想点字ブロック動作 |
| 16:00-17:00 | テスト | 屋外歩行テスト、閾値チューニング | パラメータ調整済み |
| 17:00-17:30 | UI仕上げ | 音声入力、デモ画面の見栄え調整 | デモReady |
| 17:30-18:00 | 発表準備 | デモ動画撮影、スライド最終調整 | 発表資料完成 |

### マイルストーン確認ポイント

1. **12:00**: ESP32のPWMでモーターが回る / BLE接続が確立する / APIからルートJSON取得
2. **14:30**: スマホからBLE経由でモーター強度をリアルタイム制御できる
3. **16:00**: 実際に歩いてルートからズレると振動が変化する（仮想点字ブロック動作）
4. **17:30**: 目的地を入力→ナビ開始→歩行→到着 のフルフロー動作

### リスク対応

| リスク | 対応 |
|--------|------|
| BLE接続が不安定 | flutter_blue_plusのreconnect実装 + タイムアウト延長 |
| GPS精度が悪い（屋内） | テストは屋外で実施。屋内デモはモック位置で代替 |
| モーターの振動が弱い | PWM dutycycle調整 |
| Directions APIの制限 | 無料枠で十分（デモ数回） |
| Flutter BLEがiOSで動かない | Androidを優先 |

---

## 8. コスト試算

### MVP（ハッカソン用プロトタイプ）

| 項目 | コスト |
|------|--------|
| ESP32-DevKitC | ¥1,200 |
| ERMモーター x2 | ¥300 |
| DRV8833 | ¥350 |
| LiPo 700mAh | ¥600 |
| TP4056充電モジュール | ¥200 |
| ブレッドボード・配線 | ¥500 |
| **ハードウェア小計** | **¥3,150** |
| Google Maps API（無料枠内） | ¥0 |
| **MVP合計** | **約¥3,150** |

### 量産時コスト試算

| 項目 | コスト |
|------|--------|
| ESP32-S3-WROOM-1（モジュール） | ¥800 |
| ERMモーター x2 | ¥200 |
| DRV8833相当IC | ¥150 |
| VL53L1X ToFセンサー（Phase2） | ¥700 |
| LiPo 700mAh | ¥400 |
| 充電回路IC | ¥100 |
| PCB基板 | ¥300 |
| ケース（金型射出成形） | ¥500 |
| 組立・検査 | ¥1,000 |
| **製造原価** | **約¥4,150** |
| **販売目標価格（原価x5〜6倍）** | **約¥20,000-25,000** |

---

## 9. 特許リスク確認

### 回避済み

| 競合 | 特許内容 | 回避方法 |
|------|---------|---------|
| あしらせ | 靴の甲・側面・かかと6点振動配置 | 白杖グリップ型2点配置 → 非抵触 |
| WeWALK | 超音波センサー + 白杖グリップ振動 | ToFセンサー（光学式）使用 → 非抵触 |
| WeWALK | 白杖一体型グリップデバイス | アタッチメント型（後付け）→ 非抵触 |

### 本プロジェクトの独自性（特許出願候補）

1. **仮想点字ブロック方式**: GPSルートからのCross-track distanceを左右の振動差として白杖にフィードバックする方法
2. **安全側誘導ライン**: OSM歩道データと車道位置から自動で建物寄り（安全側）の誘導ラインを算出する方法

### 注意事項
- 製品化前に弁理士による正式な特許調査を推奨

---

## 10. ディレクトリ構成

```
hukui-Hackson/
├── docs/
│   ├── PLAN.md                    # 本ファイル（実装計画書）
│   └── assets/                    # 図・写真
│
├── firmware/                      # ESP32ファームウェア
│   ├── navstick/
│   │   ├── navstick.ino           # メインスケッチ
│   │   ├── ble_server.h           # BLE GATT設定
│   │   ├── motor_control.h        # PWMモーター制御
│   │   └── patterns.h             # 振動パターン定義
│   └── platformio.ini             # PlatformIO設定（代替IDE用）
│
├── app/                           # Flutterアプリ
│   ├── android/
│   ├── ios/
│   ├── lib/
│   │   ├── main.dart
│   │   ├── app.dart
│   │   ├── config/
│   │   │   ├── constants.dart
│   │   │   └── api_keys.dart      # ※.gitignore対象
│   │   ├── models/
│   │   ├── services/
│   │   ├── providers/
│   │   ├── screens/
│   │   ├── widgets/
│   │   └── utils/
│   ├── test/
│   ├── pubspec.yaml
│   └── .env.example
│
├── hardware/                      # ハードウェア関連
│   ├── schematic/                 # 回路図
│   ├── bom.csv                    # 部品表
│   └── 3d_models/                 # ケース3Dモデル
│
├── .gitignore
└── README.md
```
