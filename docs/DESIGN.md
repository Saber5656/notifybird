# notifybird 設計書 (v1)

- Repository: github.com/Saber5656/notifybird
- License: MIT（仮）
- Status: Draft / v1 設計
- 作成日: 2026-07-05

---

## 1. コンセプト

notifybird は「A notification layer where a bird carries messages onto the screen.」を掲げるデスクトップ常駐ツールである。
通知の**中身**には一切手を加えず、**届き方**だけをスキン化する。
画面外から小鳥が手紙をくわえて飛来し、画面の縁の「止まり木」にとまり、吹き出しで通知本文を見せ、読み終わると飛び去る。
機能としては通知バナーの代替演出レイヤーにすぎないが、「OS の無機質なバナーが生き物の所作に変わる」体験を最小構成で提供し、デモ GIF 一枚で伝わるプロダクトを目指す。
クラウド送信なし・ローカル完結・MIT の個人 OSS として、v1 は小さく早く出す。

---

## 2. プラットフォーム別: 通知取得の実現可能性調査結果

**この調査結果が v1 スコープを決定する。** 結論から言うと、「OS 通知の完全横取り」が公式に成立するのは Windows と Linux（デーモン代替）のみで、開発者の主環境である macOS には公開 API が存在しない。

| OS | 手段 | 公式性 | 実現可能性 | 根拠 |
|---|---|---|---|---|
| macOS | 公開 API で他アプリの通知を読む | 公式手段**なし** | ❌ 不可能。UserNotifications framework は自アプリの通知管理のみ。Notification Center の内容取得は Private API の領域 | [Chrome for Developers: macOS 通知](https://developer.chrome.com/blog/native-mac-os-notifications) / [Medium: macOS 通知の教訓](https://medium.com/macos-app-development/4-lessons-learned-in-handling-user-notification-in-macos-8102a651fd54) |
| macOS | 私有 DB (`db2/db`) ポーリング | 非公式・私有 | ⚠️ 技術的には可能だが**極めて脆い**。Sequoia で DB が `~/Library/Group Containers/group.com.apple.usernoted/db2/db` へ移動し TCC 保護下に入った（Full Disk Access 必須）。パス・スキーマは OS 更新で予告なく変わる実績あり | [9to5Mac: Sequoia の通知 DB 保護](https://9to5mac.com/2024/09/01/security-bite-apple-addresses-privacy-concerns-around-notification-center-database-in-macos-sequoia/) / [Csaba Fitzl の報告](https://x.com/theevilbit/status/1811758367045537990) / [Objective-See: 通知のダークサイド](https://objective-see.org/blog/blog_0x2E.html) |
| macOS | Accessibility API でバナー監視 | 非公式用途 | ⚠️ 通知検出の公開 API はなく、AXObserver でのバナー読み取りは brittle と報告されている。非サンドボックス必須、取りこぼし前提の reconcile ループが要る | [Late Night Software forum: Sequoia の通知パース](https://forum.latenightsw.com/t/parsing-notifications-in-macos-sequoia/5001) / [AXObserverAddNotification](https://developer.apple.com/documentation/applicationservices/1462089-axobserveraddnotification) |
| Windows | `UserNotificationListener` (WinRT) | **公式 API** | ✅ 可能。全アプリのトースト通知を列挙・購読できる。manifest に `User Notification Listener` capability を宣言し、`RequestAccessAsync` でユーザー許可を得る。ユーザーはいつでも設定から取り消せる（取り消し後は空リストが返る silent fail） | [UserNotificationListener Class](https://learn.microsoft.com/en-us/uwp/api/windows.ui.notifications.management.usernotificationlistener?view=winrt-26100) / [Notification listener ガイド](https://learn.microsoft.com/en-us/windows/apps/design/shell/tiles-and-notifications/notification-listener) |
| Linux | 通知デーモン代替（`org.freedesktop.Notifications` を own する） | **標準仕様** | ✅ 可能。dunst などと同じ立場で bus name を取得し `Notify` を受ける。既存デーモン（GNOME Shell 内蔵等）との name 競合の調停が必要で、**自分が通知描画の全責任を負う** | [ArchWiki: Desktop notifications](https://wiki.archlinux.org/title/Desktop_notifications) / [Kevin Locke: 通知 D-Bus サービス競合の解決](https://kevinlocke.name/bits/2020/04/12/resolving-desktop-notifications-dbus-service-conflicts/) |
| Linux | eavesdrop / BecomeMonitor で盗み見 | 準公式（監視用途） | ⚠️ `eavesdrop=true` は dbus 1.11.14 / spec 0.31 で**非推奨**。後継の `BecomeMonitor` はポリシーで AccessDenied になる環境があり、monitor 接続は応答を返せない（通知 ID の採番や Close を担えない）。観測専用であり「代替演出」には不向き | [godbus issue #253: Eavesdrop is deprecated](https://github.com/godbus/dbus/issues/253) / [GNOME Discourse: BecomeMonitor で通知を監視](https://discourse.gnome.org/t/use-gdbus-to-eavesdrop-notifications-using-becomemonitor/22952) / [Red Hat Bugzilla #1748326](https://bugzilla.redhat.com/show_bug.cgi?id=1748326) |

### 判断（v1 スコープの核）

1. **macOS で「OS 通知の完全横取り」は v1 で追わない。**
   公開 API が存在せず、私有 DB ポーリングは (a) Sequoia で TCC 保護下に移された = Apple が明確に「読ませない」方向へ舵を切った、(b) Full Disk Access という最重量級の権限を非開発者に要求することになり「可愛い演出ツール」の権限要求として不釣り合い、(c) OS マイナーアップデートで壊れるたびに個人 OSS の保守が焼かれる。Accessibility 監視も同様に brittle。**「動くかもしれない」ではなく「保守し続けられない」が結論。**
2. **Linux は「デーモン代替」一択。** BecomeMonitor は非推奨 API の後継でも観測専用で、通知のライフサイクル（ID 採番・expire・CloseNotification）を握れないため、演出の主導権が取れない。代替デーモンになれば標準仕様の範囲で完全な主導権を得る。
3. **Windows は公式 API があるため確実に可能**だが、capability 宣言のためのパッケージング（MSIX / package identity）整備コストがあるので v1.1 に置く。
4. したがって v1 の核は **「自前チャネル（CLI / webhook）を全 OS 共通の土台にし、ネイティブ統合は Linux デーモン代替から始める」**。macOS ユーザー（開発者含む）にも CLI / webhook 経由で初日から価値が出る。

---

## 3. v1 スコープ

**方針: v1 = 「全 OS で動く自前チャネル + Linux ネイティブ統合」+ 演出エンジン。**

| 区分 | 項目 | 判断 | 理由 |
|---|---|---|---|
| 入れる | 鳥の演出エンジン（飛来 → 止まり木 → 吹き出し → 飛び去り） | ✅ v1 | プロダクトの存在意義。デモ映えの本体 |
| 入れる | 透過・クリック透過・最前面のオーバーレイウィンドウ | ✅ v1 | 演出の前提 |
| 入れる | `NotificationSource` 抽象化 | ✅ v1 | 後から Windows/macOS ソースを差すための骨格。v1 で切らないと後付け不能 |
| 入れる | CLI ソース: `notifybird send "title" "body"` | ✅ v1 | 全 OS で動く。スクリプト・CI・cron から即使える。デモが最速で作れる |
| 入れる | webhook ソース: `POST http://127.0.0.1:9999/notify`（localhost バインド固定） | ✅ v1 | 他ツール連携の受け口。クラウド送信なしの原則は「受けるだけ」なので保たれる |
| 入れる | Linux: `org.freedesktop.Notifications` デーモン代替ソース | ✅ v1 | 標準仕様で「OS 通知の完全スキン化」が成立する唯一の v1 候補。`notify-send` がそのまま鳥になるデモは強い |
| 入れる | 通知キュー・殺到時の制御（§7） | ✅ v1 | 常駐ツールとしての最低限の品位 |
| 入れる | トレイ常駐・最小設定（位置 / 速度 / 一時停止） | ✅ v1 | 常駐ツールの基本 |
| 入れない | Windows `UserNotificationListener` ソース | 🔜 v1.1 | API は確実。MSIX パッケージングと実機検証が必要なため v1 から分離 |
| 入れない | macOS の OS 通知横取り（DB ポーリング / AX 監視） | ❌ 予定なし | §2 の判断の通り。要望が強ければ「実験的・自己責任・デフォルト無効」の別リポジトリ扱いを検討 |
| 入れない | 元 OS 通知の抑制（macOS/Windows） | ❌ v1 | 抑制も横取りと同じく不可能/高コスト。v1 は「並走」を明記 |
| 入れない | 鳥スキンのテーマ機構・スキンストア | 🔜 v2 | スプライト差し替え可能な構造にはするが、機構化は後 |
| 入れない | アクション付き通知（返信・ボタン） | 🔜 v2 | Linux デーモンとしては capability を返さないことで仕様上正当に省略できる |
| 入れない | 通知履歴・通知センター UI | ❌ 予定なし | 「記録しない」プライバシー原則（§8）と衝突するため意図的に持たない |
| 入れない | クラウド連携・テレメトリ | ❌ 恒久 | プロダクト原則 |

**開始点: 全 OS 共通の CLI + webhook ソース、ネイティブ統合の第一号は Linux デーモン代替。**

---

## 4. 対応プラットフォームと優先順位

| 優先 | OS | v1 での位置づけ | 理由 |
|---|---|---|---|
| 1 | macOS | 自前チャネルのみ（CLI / webhook） | 開発者の主環境であり動作検証が最速。横取り不可でも、開発者向けデモ（ビルド完了通知・長時間コマンド完了を鳥が運ぶ）で十分刺さる |
| 2 | Linux | 自前チャネル + **デーモン代替（唯一のフル体験）** | 標準仕様で完全スキン化が成立する唯一の v1 ターゲット。`notify-send` デモの訴求力が最大。ただし開発機でないため CI + VM 検証が前提 |
| 3 | Windows | 自前チャネルのみ → v1.1 で Listener 統合 | 公式 API があり将来性は最も高いが、package identity・実機検証コストを v1 から外して出荷を早める |

デモ GIF の主役は「macOS で `notifybird send` した鳥」と「Linux で `notify-send` がそのまま鳥になる」の 2 本立てとする。

---

## 5. 技術選定

### 言語・フレームワーク比較

| 候補 | 透過・クリック透過・最前面 | バイナリ/メモリ | DBus/WinRT | アニメ制作効率 | 判定 |
|---|---|---|---|---|---|
| **Tauri v2 (Rust + WebView)** | 3 OS 対応。`transparent` + `alwaysOnTop` + `decorations:false` + クリック透過が公式にサポートされ、[デスクトップペット実装の公式系ブログ実例](https://crabnebula.dev/blog/building-a-desktop-pet-with-tauri/)がある | 小（数 MB〜） | Rust 側で zbus / windows crate が使える | CSS/Canvas/WebGL でスプライトも物理風イージングも書きやすい | ✅ **採用** |
| Electron | 同等機能あり | 大（100MB 超・常駐でメモリ重い） | Node ネイティブモジュール要 | 同等 | ❌ 常駐ペットに対して重すぎる |
| Rust + winit/wgpu (純ネイティブ) | 可能だが透過・ヒットテストを OS ごとに手書き | 最小 | 直結 | 吹き出しのテキストレイアウト・絵文字描画を自前実装する羽目になる | ❌ v1 の速度が出ない |
| Flutter | overlay/透過はプラグイン頼みで成熟度低 | 中 | FFI 要 | 高 | ❌ 透過オーバーレイが本丸なのに一番弱い |

**注意点（既知の落とし穴）**: Tauri の完全透過ウィンドウは macOS でヒットテストに癖があり、`rgba(255,255,255,0.01)` のような極薄背景を敷くワークアラウンドが知られている（[実例](https://dev.to/rain9/tired-of-boring-ai-assistants-i-built-a-desktop-pet-copilot-that-wanders-around-your-screen-and-52pg)、[関連 issue](https://github.com/tauri-apps/tauri/issues/13070)）。§11 の検証項目 P0 に含める。

### 主要ライブラリ

| 領域 | 選定 | 理由 |
|---|---|---|
| コア | Rust (Tauri v2 backend) | ソース抽象・キュー・IPC を型安全に。単一バイナリ配布 |
| Linux DBus | `zbus`（pure Rust） | libdbus 不要でクロスコンパイルしやすい。server（name own）実装が素直 |
| Windows 通知 (v1.1) | `windows` crate (WinRT projection) | `UserNotificationListener` を Rust から直接叩ける |
| CLI | `clap` + 既存プロセスへの IPC（Unix socket / 名前付きパイプ） | `notifybird send` は常駐プロセスへ渡すだけの薄いクライアント |
| webhook | `axum`（127.0.0.1 固定バインド） | 軽量・Tauri と同一 tokio ランタイム |
| 描画 | WebView 内 Canvas 2D + スプライトシート | GIF/APNG より制御しやすく、テーマ差し替えは画像 1 枚交換で済む |
| 設定 | TOML（`~/.config/notifybird/config.toml`） | 手で編集できる。GUI 設定は最小限 |

---

## 6. アーキテクチャ

```
                      ┌──────────────────────────────────────────┐
                      │  notifybird daemon (Tauri backend, Rust) │
 ┌──────────────┐     │                                          │
 │ CLI `send`   │──┐  │  ┌─────────────┐   ┌──────────────────┐  │
 └──────────────┘  │  │  │ Source Hub  │   │ Presentation     │  │
 ┌──────────────┐  ├──┼─▶│ (mpsc merge)│──▶│ Queue / Policy   │  │
 │ webhook :9999│──┘  │  └─────────────┘   │ (rate, coalesce) │  │
 └──────────────┘     │        ▲           └────────┬─────────┘  │
 ┌──────────────┐     │        │                    │ IPC(event) │
 │ DBus daemon  │─────┼────────┘                    ▼            │
 │ (Linux only) │     │              ┌──────────────────────────┐│
 └──────────────┘     │              │ Overlay WebView          ││
 ┌──────────────┐     │              │ (bird engine, Canvas)    ││
 │ UserNotif    │─ ─ ─┼─(v1.1)       └──────────────────────────┘│
 │ Listener(Win)│     └──────────────────────────────────────────┘
 └──────────────┘
```

### NotificationSource 抽象

```rust
/// 演出エンジンに渡る正規化済み通知。ソース差は Hub までで吸収する。
pub struct BirdNote {
    pub id: NoteId,               // notifybird 内部採番
    pub app_name: String,         // 表示用ソース名
    pub summary: String,          // タイトル
    pub body: String,             // 本文（メモリ内のみ。Drop で消える。ログ禁止 §8）
    pub urgency: Urgency,         // low / normal / critical
    pub icon: Option<IconRef>,
    pub received_at: Instant,     // 壁時計ではなく単調時刻（記録目的でないことの表明）
}

#[async_trait]
pub trait NotificationSource: Send {
    fn name(&self) -> &'static str;               // "cli" | "webhook" | "dbus" | "winrt"
    async fn run(self: Box<Self>, tx: mpsc::Sender<BirdNote>) -> anyhow::Result<()>;
    async fn shutdown(&mut self);
    /// このソースが「元の OS 通知の描画責任」を持つか（Linux デーモン代替 = true）
    fn owns_presentation(&self) -> bool;
}
```

- 各ソースは独立 task として動き、失敗しても他ソースを巻き込まない（webhook が死んでも CLI は生きる）。
- **Linux デーモン代替ソースの特則**: `org.freedesktop.Notifications` を own した瞬間から**通知描画の全責任を負う**。
  - 仕様必須メソッド `Notify` / `CloseNotification` / `GetCapabilities` / `GetServerInformation` と `NotificationClosed` / `ActionInvoked` シグナルを実装する。
  - `GetCapabilities` は v1 では `["body"]` のみ返し、actions 非対応を仕様上正当に宣言する。
  - `expire_timeout` と `replaces_id` を尊重する（置換は「同じ鳥の吹き出しを差し替える」演出に写像）。
  - **name 競合**: 既存デーモン（GNOME Shell 内蔵等）が name を持つ環境では奪わない。起動時に取得失敗したら「共存モード不可」の案内を出して CLI/webhook のみで動く。`--replace` 明示時のみ取得を待機する。導入手順は [D-Bus service ファイルによる調停](https://kevinlocke.name/bits/2020/04/12/resolving-desktop-notifications-dbus-service-conflicts/)に従い README に明記。
  - **クラッシュ時のフォールバック**: デーモンモードのプロセス異常終了はユーザーが通知を失うことを意味する。systemd user service (`Restart=on-failure`) での導入を標準手順とする。

### 演出エンジン（WebView 側）

- 状態機械: `Offscreen → FlyIn → Perch → Bubble(open→hold→close) → FlyAway → Despawn`
- backend からは `bird:spawn` / `bird:update` / `bird:dismiss` イベントのみを受ける。**WebView 側は通知を保持せず、表示が終わったら DOM/メモリから破棄**（§8）。
- スプライトシート 1 枚（idle / flap / perch / peck）+ ベジェ曲線の飛行パス。paper-plane 的な直線移動ではなく、着地前のフレア（減速して羽ばたく）を必ず入れる。ここが「可愛さ」の 8 割。
- 止まり木はデフォルトで画面右上縁。マルチモニタは v1 ではプライマリのみ。

### 処理フロー

1. ソースが `BirdNote` を Hub へ送出
2. Presentation Policy が重複除去（`replaces_id` / 同一 app+summary の 1 秒内連投）・レート制御・キューイング
3. 空いている鳥スロットがあれば `bird:spawn`、なければキュー待ち（§7）
4. 表示完了（クリック or タイムアウト）で `NotificationClosed`（DBus ソース時）を発火し、`BirdNote` を drop

---

## 7. UI/UX

### 演出の流れ（1 通知）

| フェーズ | 時間目安 | 内容 |
|---|---|---|
| FlyIn | 0.8–1.2s | 画面外（設定辺）から手紙をくわえて飛来。ベジェ + 着地フレア |
| Perch | 0.3s | 止まり木に着地、羽繕いの 1 モーション |
| Bubble | 5s（設定可、critical は 10s） | 吹き出しにアイコン + タイトル + 本文（2 行で省略）。ホバーで全文・タイマー停止 |
| FlyAway | 0.8s | 吹き出しを畳み、手紙を置かずに飛び去る（=「記録が残らない」ことのメタファ） |

- 吹き出しクリック: 即時 dismiss（v1 ではソースアプリ起動はしない。DBus の `default` action も v1 非対応）
- 鳥本体クリック: dismiss + ちょっとした鳴きモーション（遊び）

### 通知殺到時の挙動

| 状況 | 挙動 |
|---|---|
| 同時 2–3 件 | 鳥を最大 3 羽まで並列スポーン（止まり木に横並び）。3 は画面占有と可愛さのバランスで固定初期値、設定で 1–5 |
| 4 件以上が滞留 | **群れモード**: 4 羽目は出さず、1 羽が「束ねた手紙」を運び、吹き出しは `「+N 件: Slack (3), CI (2)…」` のダイジェスト表示。クリックで順送り |
| 毎秒連投（暴走アプリ） | ソース別レートリミット（既定 10 件/10 秒超で同一 app を自動ダイジェスト化）。ドロップはせずまとめる |
| キュー上限（既定 50 件） | 古い low urgency から間引き、間引いた事実だけを最後のダイジェストに載せる（本文は残さない） |
| 一時停止（DND） | トレイからワンクリック。鳥は出ないが、Linux デーモンモード中は**描画責任があるため** DND 中も件数バッジだけ止まり木アイコンに出す |

### 設定項目（v1 は最小）

| 項目 | 既定 | 備考 |
|---|---|---|
| 止まり木の位置 | 右上 | 四隅 + 上下辺中央 |
| 表示時間 | 5s | 1–30s |
| 最大同時羽数 | 3 | 1–5 |
| アニメ速度 | 1.0x | 0.5–2.0x（「せっかち鳥」モード） |
| 効果音 | off | 既定 off。鳴き声は好みが割れるため |
| 自動起動 | on 提案 | OS ごとの login item / autostart / systemd user |

### 初回起動体験

1. 起動すると**説明ダイアログではなく、鳥が 1 羽飛んできて**「Hi! I'm your notifybird. Try: `notifybird send "hello"`」という通知を自分で運んでくる（チュートリアル＝デモ）
2. トレイアイコン常駐を案内
3. Linux のみ: 既存通知デーモンを検出した場合「デーモン代替として設定するか（手順リンク）/ CLI・webhook のみで使うか」を選ばせる。**勝手に奪わない**

---

## 8. プライバシー設計

原則: **「画面に出す以上のことを、何もしない」**

| 項目 | 方針 |
|---|---|
| 読むもの | 各ソースが push してきた通知ペイロード（app 名 / タイトル / 本文 / urgency / アイコン）のみ。OS の DB・ファイル・他アプリのメモリには一切触れない（macOS の私有 DB は読まない、が v1 の明確な仕様） |
| 記録しないもの | 通知の**タイトル・本文・app 名はいかなるログにも書かない**。デバッグログは `note received src=dbus len=42 urgency=normal` のようなメタデータのみ。`--debug-unsafe-log` を明示した時だけ本文ログを許可（開発者向け・README に警告） |
| 保持 | `BirdNote` はメモリ内のみ、表示終了で drop。履歴機能は意図的に持たない（§3）。クラッシュダンプに残る可能性は README の Privacy 節で正直に記載 |
| 送信しないもの | 一切のネットワーク送信なし。テレメトリなし。webhook サーバは 127.0.0.1 バインド固定（0.0.0.0 は設定でも不可、LAN 受信したい人は各自リバースプロキシ）。アップデート確認も v1 では行わない（GitHub Releases を見てもらう） |
| 権限 | macOS: 権限要求ゼロ（Accessibility も FDA も求めない）。Windows v1.1: 通知アクセスを OS ダイアログで明示取得、拒否されたら自前チャネルのみで動作継続。Linux: bus name 取得のみ |
| 検証可能性 | 上記を README の Privacy 節に列挙し、「grep しやすいコード構造」（ログ出力は 1 モジュール集約、`body` フィールドに `#[derive(Debug)]` を付けない = fmt でも漏らさない）で裏付ける |

---

## 9. 配布方法

| OS | v1 手段 | 備考 |
|---|---|---|
| macOS | Homebrew tap (`brew install saber5656/tap/notifybird`) + GitHub Releases (.dmg/.app) | 個人 OSS の初期は Apple Developer Program 未加入を想定し、ad-hoc 署名 + `xattr` 手順を README に記載。反応があれば notarization に投資 |
| Linux | GitHub Releases（AppImage / .deb）+ AUR (`notifybird-bin`) | systemd user unit を同梱。Flatpak はサンドボックスと bus own の相性検証後（v1.1 以降） |
| Windows | GitHub Releases (.msi) → v1.1 で winget + MSIX | Listener 統合に package identity が必要になるタイミングで MSIX 化 |
| 共通 | `cargo install` は非推奨と明記 | WebView/バンドルリソース同梱のため bundle 配布を正とする |

リリースは GitHub Actions（tauri-action）で 3 OS ビルドをタグ push で自動化。

---

## 10. README 構成案（英語）

1. **バナー画像**: 鳥が手紙をくわえて飛ぶロゴ + タグライン「A notification layer where a bird carries messages onto the screen.」
2. **デモ GIF（最上部・最重要）**: ① `notifybird send "Build passed ✅"` → 鳥が運んでくる 10 秒 GIF、② Linux で `notify-send` がそのまま鳥になる GIF
3. **badges**: release / license MIT / platform
4. **Install（1 行主義）**:
   - `brew install saber5656/tap/notifybird`
   - `yay -S notifybird-bin` / AppImage リンク
   - Windows: Releases リンク（v1.1 で `winget install notifybird`）
5. **Quick start**: `notifybird &` → `notifybird send "hello" "world"`（3 行以内で鳥が飛ぶ）
6. **Sources**: CLI / Webhook (`curl -X POST localhost:9999/notify -d '{...}'`) / Linux native daemon（セットアップ手順・既存デーモンとの共存注意）
7. **Platform support matrix**: OS 通知の完全スキン化は Linux ✅ / Windows 🔜 / macOS ❌（理由 1 行 + 詳細 docs リンク）— **できないことを最初から正直に書く**（issue 対応コスト削減を兼ねる）
8. **Privacy**: §8 の要約（No logging of contents, no network, localhost-only）
9. **Configuration** / **FAQ**（「macOS で Slack の通知が鳥にならないのはなぜ?」を必ず入れる）
10. **Contributing / License**

---

## 11. リスクと実装前検証項目

| 優先度 | 項目 | 内容 / 検証方法 | 失敗時の代替 |
|---|---|---|---|
| **P0** | 透過オーバーレイ + クリック透過の 3 OS 検証 | Tauri v2 で「常時クリック透過 + 吹き出し領域のみ動的にヒット有効化」の切替が滑らかにできるか。macOS のヒットテスト癖（極薄背景ワークアラウンド）と、フルスクリーンアプリ・Spaces 上での表示可否をスパイクで確認 | 吹き出し操作を諦め「表示のみ・全面クリック透過」に落とす（機能は減るが成立する） |
| **P0** | Linux デーモン代替の実地検証 | zbus で name own → `notify-send` / GNOME・KDE 実環境（VM）で受信。GNOME Shell が name を返さないケースの検出と案内フロー | v1 を「既存デーモンがない/dunst 等を止められる環境向け」と明記して出す |
| **P1** | アニメーションの CPU/GPU 常駐コスト | 鳥 3 羽同時飛行時の CPU 使用率とアイドル時 0% 維持（rAF をアイドルで完全停止）を計測。常駐ツールは電池を食った瞬間にアンインストールされる | Canvas → CSS transform 主体へ、フレームレート 30fps 上限 |
| **P1** | 殺到時ダイジェストの UX | 群れモード（§7）が実際に読めるか、うるさくないかを自分の Slack 通知で 1 週間ドッグフード | 既定を「常にダイジェスト（鳥 1 羽固定）」へ倒す |
| **P2** | Windows Listener の権限フロー (v1.1 前調査) | unpackaged アプリからの `RequestAccessAsync` 挙動と package identity 要件の確認 | MSIX 配布前提に倒す |
| **P2** | 未署名 macOS アプリの初回起動体験 | Gatekeeper 警告の突破手順が非開発者に説明可能か | Homebrew cask 経由を primary に据える |
| **P2** | 鳥アセットのライセンス | 自作 or CC0 スプライトの確保。MIT リポジトリに同梱可能なこと | 依頼制作（コストと相談）/ プレースホルダーの幾何学鳥で v1 |

---

## 12. v1 Issue 分割案（8 個）

- **#1 Set up Tauri v2 overlay window skeleton**
  - 概要: 透過・最前面・装飾なし・クリック透過のオーバーレイウィンドウと、トレイ常駐・終了メニューだけの骨格を作る。macOS のヒットテストワークアラウンドを含め、3 OS でウィンドウが成立することを最優先で確認する（リスク P0 の消化）。
  - 受け入れ条件: 3 OS で透過ウィンドウが表示され、ウィンドウ領域下のアプリをクリックできる。吹き出し矩形のみヒット有効化を切り替えられる。トレイから終了できる。
  - ラベル: `core` `platform` `P0`

- **#2 Implement notification core and NotificationSource trait**
  - 概要: `BirdNote` モデル、`NotificationSource` trait、Source Hub（mpsc 合流）、Presentation Queue（重複除去・レート制御・上限間引き）を実装する。ログに本文を出さない構造（ログモジュール集約、body の Debug 非導出）をここで固定する。
  - 受け入れ条件: モックソースから流した通知がポリシー通りに整列・間引きされるユニットテストが通る。`grep body` でログ出力箇所ゼロ。
  - ラベル: `core` `privacy`

- **#3 Add CLI source: `notifybird send`**
  - 概要: 常駐プロセスへ Unix socket / 名前付きパイプで通知を渡す薄い CLI サブコマンドを実装する。title / body / urgency / icon 指定に対応。常駐プロセス未起動時のエラーメッセージも整える。
  - 受け入れ条件: `notifybird send "t" "b"` で 3 OS で通知イベントが Hub に届く。非起動時に分かりやすいエラーを返す。
  - ラベル: `source` `cli`

- **#4 Add webhook source (localhost-only HTTP)**
  - 概要: `POST 127.0.0.1:9999/notify` で JSON を受けるソースを実装する。バインド先は 127.0.0.1 固定とし、設定でも変更不可にする（プライバシー原則）。ポートのみ設定可能。
  - 受け入れ条件: curl で通知が届く。外部インターフェースで LISTEN していないことをテストで担保。不正 JSON は 400 で落ちずに継続。
  - ラベル: `source` `privacy`

- **#5 Build bird flight animation engine**
  - 概要: スプライトシート + Canvas による状態機械（FlyIn → Perch → Bubble → FlyAway）を実装する。ベジェ飛行パス・着地フレア・吹き出しの開閉を含む。アイドル時に描画ループを完全停止し常駐コストをゼロにする。
  - 受け入れ条件: 通知 1 件で一連の演出が再生される。鳥 3 羽同時でも破綻しない。アイドル時 CPU 使用率が計測上 ~0%。吹き出しホバーでタイマーが止まり、クリックで dismiss できる。
  - ラベル: `animation` `ui` `P0`

- **#6 Implement Linux D-Bus notification daemon source**
  - 概要: zbus で `org.freedesktop.Notifications` を own し、`Notify` / `CloseNotification` / `GetCapabilities` / `GetServerInformation` と `NotificationClosed` シグナルを実装する。既存デーモン検出時は奪わずに案内を出す。systemd user unit を同梱する。
  - 受け入れ条件: dunst 等を止めた GNOME / KDE VM で `notify-send` が鳥になる。`replaces_id` で吹き出しが差し替わる。name 取得失敗時に CLI/webhook モードへフォールバックし、その旨を表示する。
  - ラベル: `source` `linux` `P0`

- **#7 Handle notification bursts: flock mode and rate limits**
  - 概要: 同時多発時の並列 3 羽・4 件以上のダイジェスト（群れモード）・ソース別レートリミット・DND トグルを実装する。§7 の表を仕様とする。
  - 受け入れ条件: 20 件連投テストで鳥が最大羽数を超えず、ダイジェストに件数と app 内訳が出る。DND 中は演出が止まり、解除後にダイジェストで追いつく。
  - ラベル: `core` `ux`

- **#8 Ship v1: packaging, CI release, and README with demo GIF**
  - 概要: tauri-action による 3 OS ビルドのリリース CI、Homebrew tap / AppImage / .deb / .msi の生成、§10 構成の英語 README（バナー・デモ GIF 2 本・1 行インストール・Platform matrix・Privacy 節）を整備して v1.0.0 をタグリリースする。
  - 受け入れ条件: タグ push で 3 OS の成果物が Releases に並ぶ。`brew install` から鳥が飛ぶまで README のコピペだけで到達できる。README 最上部でデモ GIF が再生される。
  - ラベル: `release` `docs` `ci`

---

## 参考資料（調査ソース一覧）

- macOS
  - [9to5Mac: Apple addresses privacy concerns around Notification Center database in macOS Sequoia](https://9to5mac.com/2024/09/01/security-bite-apple-addresses-privacy-concerns-around-notification-center-database-in-macos-sequoia/)
  - [Csaba Fitzl: Sequoia で通知 DB が Group Containers 配下へ移動](https://x.com/theevilbit/status/1811758367045537990)
  - [Objective-See: the 'dark' side of (macOS) notifications](https://objective-see.org/blog/blog_0x2E.html)
  - [Late Night Software forum: Parsing Notifications in macOS Sequoia](https://forum.latenightsw.com/t/parsing-notifications-in-macos-sequoia/5001)
  - [Chrome for Developers: Moving to the native notification system on macOS](https://developer.chrome.com/blog/native-mac-os-notifications)
- Windows
  - [UserNotificationListener Class - Microsoft Learn](https://learn.microsoft.com/en-us/uwp/api/windows.ui.notifications.management.usernotificationlistener?view=winrt-26100)
  - [Notification listener: Access all notifications - Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/design/shell/tiles-and-notifications/notification-listener)
- Linux
  - [ArchWiki: Desktop notifications](https://wiki.archlinux.org/title/Desktop_notifications)
  - [Kevin Locke: Resolving Desktop Notifications D-Bus Service Conflicts](https://kevinlocke.name/bits/2020/04/12/resolving-desktop-notifications-dbus-service-conflicts/)
  - [godbus issue #253: Eavesdrop is deprecated](https://github.com/godbus/dbus/issues/253)
  - [GNOME Discourse: BecomeMonitor for notifications](https://discourse.gnome.org/t/use-gdbus-to-eavesdrop-notifications-using-becomemonitor/22952)
  - [Red Hat Bugzilla #1748326: Eavesdropping is deprecated and ignored](https://bugzilla.redhat.com/show_bug.cgi?id=1748326)
- 実装技術
  - [CrabNebula: Building and Distributing a Desktop Pet with Tauri](https://crabnebula.dev/blog/building-a-desktop-pet-with-tauri/)
  - [Tauri v2: Window Customization](https://v2.tauri.app/learn/window-customization/)
  - [Tauri issue #13070: Transparent Window Support Click-Through](https://github.com/tauri-apps/tauri/issues/13070)
