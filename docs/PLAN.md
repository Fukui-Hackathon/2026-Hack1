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
│                  Webブラウザ（TypeScript + React）                 │
│                                                                   │
│  ┌──────────┐  ┌──────────────┐  ┌─────────────────────────┐   │
│  │ 音声入力  │  │ Google Maps  │  │ ナビゲーションエンジン    │   │
│  │ Web Speech│→│ Directions   │→│ - Geolocation API       │   │
│  │ API      │  │ API          │  │ - カルマンフィルタ        │   │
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
│                                   │ Web Bluetooth API        │   │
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
[Webアプリ（ブラウザ）]
  │ (1) Google Maps Directions API → ルート（ポリライン）取得
  │ (2) Geolocation API でGPS取得（カルマンフィルタ適用）
  │ (3) DeviceMotion + DeviceOrientation でDead Reckoning補完
  │ (4) OSM歩道データにマップマッチング
  │ (5) Cross-track distance算出（ルートからのズレ）
  │ (6) ズレ量 → 振動パターン決定
  │ (7) 振動コマンド生成
  ▼
[Web Bluetooth GATT Write] ── 100ms周期 ──→ [ESP32]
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

#define LEFT_MOTOR_PIN   25
#define RIGHT_MOTOR_PIN  27
#define MOTOR_SLEEP_PIN  13
#define PWM_FREQ         1000
#define PWM_RESOLUTION   8
#define PWM_CH_LEFT      0
#define PWM_CH_RIGHT     1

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
        ledcWrite(PWM_CH_LEFT, 0);
        ledcWrite(PWM_CH_RIGHT, 0);
      } else if (patternId == 0x01) {
        arrivalPattern();
      } else {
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
  ledcSetup(PWM_CH_LEFT, PWM_FREQ, PWM_RESOLUTION);
  ledcSetup(PWM_CH_RIGHT, PWM_FREQ, PWM_RESOLUTION);
  ledcAttachPin(LEFT_MOTOR_PIN, PWM_CH_LEFT);
  ledcAttachPin(RIGHT_MOTOR_PIN, PWM_CH_RIGHT);
  pinMode(MOTOR_SLEEP_PIN, OUTPUT);
  digitalWrite(MOTOR_SLEEP_PIN, HIGH);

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
  delay(10);
}
```

---

### 4.2 Webアプリ（TypeScript + React）

#### 開発環境
- Vite + React + TypeScript
- Node.js 20+
- 対応ブラウザ: Chrome 56+（Web Bluetooth API必須）
- HTTPS必須（Geolocation / Web Bluetooth の要件）

#### 使用パッケージ

| パッケージ | 用途 |
|-----------|------|
| `react` + `react-dom` | UIフレームワーク |
| `@googlemaps/js-api-loader` | Google Maps JavaScript API読み込み |
| `@types/google.maps` | Google Maps型定義 |
| `@googlemaps/polyline-codec` | ポリラインデコード |
| `zustand` | 状態管理 |
| `axios` | HTTP通信（Directions API） |
| **Web標準API（パッケージ不要）** | |
| Web Bluetooth API | BLE通信 |
| Geolocation API | GPS取得 |
| Web Speech API (`SpeechRecognition`) | 音声入力 |
| SpeechSynthesis API | 音声読み上げ（TTS） |
| DeviceMotionEvent / DeviceOrientationEvent | 加速度・方位（Dead Reckoning） |

#### ディレクトリ構成

```
src/
├── main.tsx                           # エントリポイント
├── App.tsx                            # ルーティング・レイアウト
│
├── config/
│   ├── constants.ts                   # 閾値・定数定義
│   └── apiKeys.ts                     # APIキー（.gitignore対象）
│
├── models/
│   ├── routePoint.ts                  # 緯度経度+メタデータ
│   ├── navigationState.ts             # ナビ状態（ズレ量・方向等）
│   └── vibrationCommand.ts            # 振動コマンドモデル
│
├── services/
│   ├── bleService.ts                  # Web Bluetooth 接続・コマンド送信
│   ├── locationService.ts             # Geolocation API + カルマンフィルタ
│   ├── routeService.ts                # Directions API呼び出し
│   ├── navigationEngine.ts            # Cross-track distance計算
│   ├── vibrationPatternService.ts     # ズレ→振動パターン変換
│   ├── deadReckoningService.ts        # DeviceMotion+方位で補完
│   └── mapMatchingService.ts          # OSM歩道スナップ
│
├── stores/
│   ├── navigationStore.ts             # ナビ状態管理（zustand）
│   ├── bleStore.ts                    # BLE接続状態管理
│   └── destinationStore.ts            # 目的地管理
│
├── pages/
│   ├── HomePage.tsx                   # 目的地入力画面
│   ├── NavigationPage.tsx             # ナビ中画面（地図+状態表示）
│   └── SettingsPage.tsx               # 設定画面
│
├── components/
│   ├── VoiceInputButton.tsx           # 音声入力ボタン
│   ├── ConnectionStatus.tsx           # BLE接続状態表示
│   ├── DeviationIndicator.tsx         # ズレ量の視覚表示（デバッグ用）
│   └── RouteMap.tsx                   # 地図上のルート描画
│
└── utils/
    ├── geoMath.ts                     # Haversine, Cross-track等
    ├── kalmanFilter.ts                # カルマンフィルタ実装
    └── polylineDecoder.ts             # Googleポリライン解析
```

#### 主要クラス設計

**BleService（Web Bluetooth API）**

```typescript
const SERVICE_UUID = "4e615653-7469-636b-0001-000000000000";
const CHAR_VIBRATION_UUID = "4e615653-7469-636b-0001-000000000001";
const CHAR_STATUS_UUID = "4e615653-7469-636b-0001-000000000002";

export class BleService {
  private device: BluetoothDevice | null = null;
  private vibrationChar: BluetoothRemoteGATTCharacteristic | null = null;

  async connect(): Promise<void> {
    this.device = await navigator.bluetooth.requestDevice({
      filters: [{ name: "NavStick" }],
      optionalServices: [SERVICE_UUID],
    });

    const server = await this.device.gatt!.connect();
    const service = await server.getPrimaryService(SERVICE_UUID);
    this.vibrationChar = await service.getCharacteristic(CHAR_VIBRATION_UUID);

    // ステータス通知の購読
    const statusChar = await service.getCharacteristic(CHAR_STATUS_UUID);
    await statusChar.startNotifications();
    statusChar.addEventListener("characteristicvaluechanged", (event) => {
      const value = (event.target as BluetoothRemoteGATTCharacteristic).value!;
      const battery = value.getUint8(0);
      const state = value.getUint8(1);
      console.log(`Battery: ${battery}%, State: ${state}`);
    });
  }

  async sendVibrationCommand(left: number, right: number, patternId: number): Promise<void> {
    if (!this.vibrationChar) return;
    const data = new Uint8Array([left, right, patternId]);
    await this.vibrationChar.writeValueWithoutResponse(data);
  }

  async stop(): Promise<void> {
    await this.sendVibrationCommand(0, 0, 0xff);
    this.device?.gatt?.disconnect();
  }
}
```

**NavigationEngine（中核クラス）**

```typescript
import { GeoMath, LatLng } from "../utils/geoMath";
import { BleService } from "./bleService";
import { VibrationPatternService, TurnDirection } from "./vibrationPatternService";
import { LocationService } from "./locationService";
import { RouteService } from "./routeService";

export class NavigationEngine {
  private routePolyline: LatLng[] = [];
  private currentSegmentIndex = 0;
  private intervalId: number | null = null;

  constructor(
    private locationService: LocationService,
    private routeService: RouteService,
    private vibrationService: VibrationPatternService,
    private bleService: BleService,
  ) {}

  async startNavigation(destination: string): Promise<void> {
    const origin = await this.locationService.getCurrentPosition();
    this.routePolyline = await this.routeService.getRoute(origin, destination);

    // 100ms周期でナビゲーションループ開始
    this.intervalId = window.setInterval(() => this.navigationTick(), 100);
  }

  private navigationTick(): void {
    const position = this.locationService.getFilteredPosition();

    // Cross-track distance計算
    const deviation = GeoMath.crossTrackDistance(
      position,
      this.routePolyline[this.currentSegmentIndex],
      this.routePolyline[this.currentSegmentIndex + 1],
    );

    this.updateSegmentIndex(position);
    const distanceToTurn = this.distanceToNextTurn();

    // 振動パターン決定
    const command = this.vibrationService.determine({
      deviation,
      distanceToTurn,
      turnDirection: this.nextTurnDirection(),
      isArrived: this.isNearDestination(position),
    });

    // BLEで送信
    this.bleService.sendVibrationCommand(command.left, command.right, command.patternId);
  }

  stopNavigation(): void {
    if (this.intervalId !== null) {
      clearInterval(this.intervalId);
      this.intervalId = null;
    }
    this.bleService.stop();
  }

  private updateSegmentIndex(position: LatLng): void {
    if (this.currentSegmentIndex >= this.routePolyline.length - 2) return;
    const along = GeoMath.alongTrackDistance(
      position,
      this.routePolyline[this.currentSegmentIndex],
      this.routePolyline[this.currentSegmentIndex + 1],
    );
    const segLen = GeoMath.haversineDistance(
      this.routePolyline[this.currentSegmentIndex],
      this.routePolyline[this.currentSegmentIndex + 1],
    );
    if (along > segLen) this.currentSegmentIndex++;
  }

  private distanceToNextTurn(): number {
    // 簡易実装: 次のセグメント端までの距離
    const pos = this.locationService.getFilteredPosition();
    return GeoMath.haversineDistance(pos, this.routePolyline[this.currentSegmentIndex + 1]);
  }

  private nextTurnDirection(): TurnDirection | null {
    if (this.currentSegmentIndex >= this.routePolyline.length - 2) return null;
    const bearing1 = GeoMath.bearing(
      this.routePolyline[this.currentSegmentIndex],
      this.routePolyline[this.currentSegmentIndex + 1],
    );
    const bearing2 = GeoMath.bearing(
      this.routePolyline[this.currentSegmentIndex + 1],
      this.routePolyline[this.currentSegmentIndex + 2],
    );
    const diff = bearing2 - bearing1;
    if (Math.abs(diff) < 0.3) return null; // 直進
    return diff > 0 ? "right" : "left";
  }

  private isNearDestination(position: LatLng): boolean {
    const dest = this.routePolyline[this.routePolyline.length - 1];
    return GeoMath.haversineDistance(position, dest) < 5.0;
  }
}
```

**GeoMath（地理計算ユーティリティ）**

```typescript
export interface LatLng {
  latitude: number;
  longitude: number;
}

export class GeoMath {
  static readonly EARTH_RADIUS = 6371000; // メートル

  static haversineDistance(a: LatLng, b: LatLng): number {
    const dLat = this.toRad(b.latitude - a.latitude);
    const dLon = this.toRad(b.longitude - a.longitude);
    const lat1 = this.toRad(a.latitude);
    const lat2 = this.toRad(b.latitude);

    const h =
      Math.sin(dLat / 2) ** 2 +
      Math.cos(lat1) * Math.cos(lat2) * Math.sin(dLon / 2) ** 2;
    const c = 2 * Math.atan2(Math.sqrt(h), Math.sqrt(1 - h));
    return this.EARTH_RADIUS * c;
  }

  /** 正の値 = ルートの左側、負の値 = ルートの右側 */
  static crossTrackDistance(point: LatLng, lineStart: LatLng, lineEnd: LatLng): number {
    const distAP = this.haversineDistance(lineStart, point) / this.EARTH_RADIUS;
    const bearingAP = this.bearing(lineStart, point);
    const bearingAB = this.bearing(lineStart, lineEnd);
    return Math.asin(Math.sin(distAP) * Math.sin(bearingAP - bearingAB)) * this.EARTH_RADIUS;
  }

  static alongTrackDistance(point: LatLng, lineStart: LatLng, lineEnd: LatLng): number {
    const distAP = this.haversineDistance(lineStart, point) / this.EARTH_RADIUS;
    const xtd = this.crossTrackDistance(point, lineStart, lineEnd) / this.EARTH_RADIUS;
    return Math.acos(Math.cos(distAP) / Math.cos(xtd)) * this.EARTH_RADIUS;
  }

  static bearing(from: LatLng, to: LatLng): number {
    const dLon = this.toRad(to.longitude - from.longitude);
    const lat1 = this.toRad(from.latitude);
    const lat2 = this.toRad(to.latitude);
    const y = Math.sin(dLon) * Math.cos(lat2);
    const x = Math.cos(lat1) * Math.sin(lat2) - Math.sin(lat1) * Math.cos(lat2) * Math.cos(dLon);
    return Math.atan2(y, x);
  }

  private static toRad(deg: number): number {
    return (deg * Math.PI) / 180;
  }
}
```

**KalmanFilter（GPS精度補正）**

```typescript
import { LatLng } from "./geoMath";

class KalmanFilter1D {
  private estimate: number;
  private errorEstimate: number;

  constructor(
    initialEstimate: number,
    errorEstimate = 1.0,
    private processNoise = 0.01,
    private measurementNoise = 3.0,
  ) {
    this.estimate = initialEstimate;
    this.errorEstimate = errorEstimate;
  }

  update(measurement: number): number {
    this.errorEstimate += this.processNoise;
    const kalmanGain = this.errorEstimate / (this.errorEstimate + this.measurementNoise);
    this.estimate += kalmanGain * (measurement - this.estimate);
    this.errorEstimate = (1 - kalmanGain) * this.errorEstimate;
    return this.estimate;
  }
}

export class LocationKalmanFilter {
  private latFilter: KalmanFilter1D;
  private lngFilter: KalmanFilter1D;

  constructor() {
    this.latFilter = new KalmanFilter1D(0, 1.0, 0.01, 3.0);
    this.lngFilter = new KalmanFilter1D(0, 1.0, 0.01, 3.0);
  }

  filter(raw: LatLng): LatLng {
    return {
      latitude: this.latFilter.update(raw.latitude),
      longitude: this.lngFilter.update(raw.longitude),
    };
  }
}
```

---

### 4.3 仮想点字ブロック アルゴリズム

#### 振動パターン決定ロジック

```typescript
export type TurnDirection = "left" | "right";

export interface VibrationCommand {
  left: number;   // 0-255
  right: number;  // 0-255
  patternId: number;
}

// 閾値定数
const THRESHOLD_SMALL = 1.5;   // メートル: 軽微なズレ
const THRESHOLD_LARGE = 5.0;   // メートル: 大幅ズレ
const TURN_APPROACH_DIST = 10.0; // メートル: 曲がり角接近通知
const ARRIVAL_DIST = 5.0;      // メートル: 到着判定

// 振動強度定数
const INTENSITY_WEAK = 40;
const INTENSITY_MEDIUM = 100;
const INTENSITY_STRONG = 200;
const INTENSITY_MAX = 255;

export class VibrationPatternService {
  determine(params: {
    deviation: number;          // 正=左ズレ, 負=右ズレ
    distanceToTurn: number;
    turnDirection: TurnDirection | null;
    isArrived: boolean;
  }): VibrationCommand {
    const { deviation, distanceToTurn, turnDirection, isArrived } = params;

    // 到着判定
    if (isArrived) {
      return { left: INTENSITY_MAX, right: INTENSITY_MAX, patternId: 0x01 };
    }

    const absDeviation = Math.abs(deviation);

    // 大幅ズレ（5m超）: 左右両方強振動で警告
    if (absDeviation > THRESHOLD_LARGE) {
      return { left: INTENSITY_MAX, right: INTENSITY_MAX, patternId: 0x00 };
    }

    let leftIntensity: number;
    let rightIntensity: number;

    if (absDeviation <= THRESHOLD_SMALL) {
      // ルート上: 左右均等の軽いリズム
      leftIntensity = INTENSITY_MEDIUM;
      rightIntensity = INTENSITY_MEDIUM;
    } else if (deviation > 0) {
      // 左にズレた → 右モーター強く（「右に戻れ」）
      const ratio = (absDeviation - THRESHOLD_SMALL) / (THRESHOLD_LARGE - THRESHOLD_SMALL);
      leftIntensity = INTENSITY_WEAK;
      rightIntensity = INTENSITY_MEDIUM + Math.floor((INTENSITY_STRONG - INTENSITY_MEDIUM) * ratio);
    } else {
      // 右にズレた → 左モーター強く（「左に戻れ」）
      const ratio = (absDeviation - THRESHOLD_SMALL) / (THRESHOLD_LARGE - THRESHOLD_SMALL);
      leftIntensity = INTENSITY_MEDIUM + Math.floor((INTENSITY_STRONG - INTENSITY_MEDIUM) * ratio);
      rightIntensity = INTENSITY_WEAK;
    }

    // 曲がり角接近時: 曲がる側を強調
    if (distanceToTurn < TURN_APPROACH_DIST && turnDirection) {
      const urgency = 1.0 - distanceToTurn / TURN_APPROACH_DIST;
      if (turnDirection === "left") {
        leftIntensity = Math.min(255, Math.floor(leftIntensity + INTENSITY_STRONG * urgency));
      } else {
        rightIntensity = Math.min(255, Math.floor(rightIntensity + INTENSITY_STRONG * urgency));
      }
    }

    return {
      left: Math.max(0, Math.min(255, leftIntensity)),
      right: Math.max(0, Math.min(255, rightIntensity)),
      patternId: 0x00,
    };
  }
}
```

#### リズム制御

```typescript
export class RhythmController {
  private rhythmIntervalMs = 600;

  updateRhythm(distanceToTurn: number): void {
    if (distanceToTurn < 10.0) {
      this.rhythmIntervalMs = Math.floor(200 + (400 * distanceToTurn) / 10.0);
    } else {
      this.rhythmIntervalMs = 600;
    }
  }

  shouldVibrate(tickCount: number): boolean {
    const periodTicks = Math.floor(this.rhythmIntervalMs / 100);
    const onTicks = Math.floor(periodTicks * 0.4);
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
ブラウザ → デバイス: 振動コマンド  100ms周期（Write Without Response）
デバイス → ブラウザ: ステータス    5000ms周期（Notify）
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
- Web Bluetooth API でBLE接続（ブラウザ→デバイス）
- Google Maps Directions APIでルート取得
- Geolocation APIベースのCross-track distance計算
- 振動パターン6種の実装
- Web Speech APIで音声入力
- デモ用の簡易UI（React）

### Phase 1 — 精度向上（ハッカソン後 1-2週間）
- カルマンフィルタによるGPS精度向上
- Dead Reckoning（DeviceMotion + DeviceOrientation）実装
- OSM歩道データによるマップマッチング
- 安全側ルーティング（建物寄り誘導ライン算出）
- バッテリー残量のBLE通知
- PWA化（オフライン対応・ホーム画面追加）

### Phase 2 — 障害物検知（1-2ヶ月）
- VL53L1X ToFセンサー搭載（検知距離4m）
- 障害物距離に応じた振動パターン追加
- 段差・階段の検知ロジック

### Phase 3 — 製品化（3-6ヶ月）
- PCB基板設計（専用基板）
- 防水ケース設計（IP54以上）
- バッテリー最適化（低消費電力モード）
- ネイティブアプリ化検討（React Native / Flutter）
- ユーザーテスト（視覚障害者による実地評価）
- 量産コスト最適化（目標2万円以下）

---

## 7. ハッカソン当日の実装タイムライン

**前提: 8時間（10:00-18:00）**

| 時間 | フェーズ | タスク | 成果物 |
|------|---------|-------|-------|
| 10:00-10:30 | キックオフ | 役割分担、環境構築確認 | 開発環境Ready |
| 10:30-12:00 | HW基盤 | ESP32+モーター配線、PWM動作確認 | モーター振動OK |
| 10:30-12:00 | SW基盤 | Vite+React+TSプロジェクト作成、Web Bluetooth接続実装 | BLE接続OK |
| 10:30-12:00 | API基盤 | Directions API呼び出し、ポリライン取得 | ルート取得OK |
| 12:00-13:00 | 昼食 | — | — |
| 13:00-14:30 | BLE結合 | ブラウザ→ESP32 振動コマンド送受信 | BLE振動制御OK |
| 13:00-14:30 | ナビエンジン | Cross-track distance計算実装 | ズレ計算OK |
| 14:30-16:00 | 統合 | ナビエンジン+振動パターン+BLE送信を結合 | 仮想点字ブロック動作 |
| 16:00-17:00 | テスト | 屋外歩行テスト、閾値チューニング | パラメータ調整済み |
| 17:00-17:30 | UI仕上げ | 音声入力、デモ画面の見栄え調整 | デモReady |
| 17:30-18:00 | 発表準備 | デモ動画撮影、スライド最終調整 | 発表資料完成 |

### マイルストーン確認ポイント

1. **12:00**: ESP32のPWMでモーターが回る / Web Bluetooth接続が確立する / APIからルートJSON取得
2. **14:30**: ブラウザからBLE経由でモーター強度をリアルタイム制御できる
3. **16:00**: 実際に歩いてルートからズレると振動が変化する（仮想点字ブロック動作）
4. **17:30**: 目的地を入力→ナビ開始→歩行→到着 のフルフロー動作

### リスク対応

| リスク | 対応 |
|--------|------|
| Web Bluetooth非対応ブラウザ | Chrome必須。Safari/Firefoxは非対応 |
| HTTPS必須（localhost除く） | 開発時はlocalhost、デモ時はngrok or Vercelデプロイ |
| GPS精度が悪い（屋内） | テストは屋外で実施。屋内デモはモック位置で代替 |
| モーターの振動が弱い | PWM dutycycle調整 |
| Directions APIの制限 | 無料枠で十分（デモ数回） |
| DeviceMotion権限（iOS） | iOS Safariは別途許可ダイアログが必要 |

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
| Vercelデプロイ（無料枠） | ¥0 |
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
├── web/                           # Webアプリ（TypeScript + React）
│   ├── index.html
│   ├── vite.config.ts
│   ├── tsconfig.json
│   ├── package.json
│   ├── src/
│   │   ├── main.tsx
│   │   ├── App.tsx
│   │   ├── config/
│   │   │   ├── constants.ts
│   │   │   └── apiKeys.ts        # ※.gitignore対象
│   │   ├── models/
│   │   │   ├── routePoint.ts
│   │   │   ├── navigationState.ts
│   │   │   └── vibrationCommand.ts
│   │   ├── services/
│   │   │   ├── bleService.ts
│   │   │   ├── locationService.ts
│   │   │   ├── routeService.ts
│   │   │   ├── navigationEngine.ts
│   │   │   ├── vibrationPatternService.ts
│   │   │   ├── deadReckoningService.ts
│   │   │   └── mapMatchingService.ts
│   │   ├── stores/
│   │   │   ├── navigationStore.ts
│   │   │   ├── bleStore.ts
│   │   │   └── destinationStore.ts
│   │   ├── pages/
│   │   │   ├── HomePage.tsx
│   │   │   ├── NavigationPage.tsx
│   │   │   └── SettingsPage.tsx
│   │   ├── components/
│   │   │   ├── VoiceInputButton.tsx
│   │   │   ├── ConnectionStatus.tsx
│   │   │   ├── DeviationIndicator.tsx
│   │   │   └── RouteMap.tsx
│   │   └── utils/
│   │       ├── geoMath.ts
│   │       ├── kalmanFilter.ts
│   │       └── polylineDecoder.ts
│   └── public/
│       └── favicon.ico
│
├── hardware/                      # ハードウェア関連
│   ├── schematic/                 # 回路図
│   ├── bom.csv                    # 部品表
│   └── 3d_models/                 # ケース3Dモデル
│
├── .gitignore
└── README.md
```
