# Codex引き継ぎメモ：ｲﾜﾐﾁ v0.2 MVP

## 最重要

このアプリは普通のワークアウト管理アプリではありません。中心は「登る・走るを予定し、実行を軽く保存し、継続をイワミチ劇場で可視化する」ことです。

通常UIはシンプル、劇場だけキャラを濃くしてください。

## 表記ルール

- キャラ名は原則半角カタカナ：`ｲﾜﾐﾁ`, `ﾐｽﾞｷ`
- ただし画面タイトル `イワミチ劇場` は全角のまま
- 絵文字は禁止。既存HTML内のアイコンはSVG線アイコン
- 絵文字の混入は品質NG

## 画像ルール

- ｲﾜﾐﾁの顔は出さない
- 背景画像は `assets/theater/` 配下
- 上半分にテキストが乗るため、CSSで暗めオーバーレイをかけている
- 画像追加時も上半分余白・下半分主題が基本

## データ設計

予定：`plans`
記録：`logs`
同日同種目は `logs[].entries[]` に追加する。別ログに分けない。

ポイントは初回だけ。

- 予定あり初回：+2
- 予定外初回：+1
- 2回目以降：0
- 未実行確定：-5

## 2026-07-04 ホームレビュー反映

- 下部ナビの大きさは現状維持。ユーザー体感でちょうど良い。
- ヘッダーは中央英字 `IWAMICHI`。サブタイトルは表示しない。
- ホームのコメント欄は、左に顔非公開のｲﾜﾐﾁ線アイコン、右上に `ｲﾜﾐﾁ`、右下にベルトコンベアコメント。
- コメント本文の先頭には `ｲﾜﾐﾁ：` を入れない。
- ベルトコンベアは右から左へ流し、流れ切った後は巻き戻しを見せず消えて先頭復帰。
- 今日欄は `今日の予定／実績登録`。`追加` タイルは廃止し、`登る` / `走る` の2タイル。予定なしでも押すと予定外実績登録へ進む。
- 保存済み表示は予定/予定外問わず `保存済み`。
- 今週欄のタイトルは `今週の予定`。カレンダーと同じ色丸表現を使い、予定/実績を反映する。
- メーターは上に `-100` と `+100`、左右端に `悪` と `善`。
- 全体デザインはやや重く、今後「洗練版ホームデザインコンペ」を検討。

## 触るなら優先度高い改善

1. 日付詳細モーダルのUI改善
2. 劇場エピソードの増量とスコア帯連動
3. 画像選択ロジックをsceneType + scoreBand + intensityで細分化
4. PWA化
5. テストケース整備
6. データ削除時のplan/log整合性の設計確定
7. モバイルSafariでの表示QA

## 現MVPの割り切り

- 動画保存、スクショ入力は未実装ジョークのみ
- 記録削除時、ポイントは戻さない
- 記録削除後のリンク済み予定はcompletedのまま残す。二重減点防止のため
- テーマ「ﾐｽﾞｷサイド」は未解放表示のみ

## Review 2 home/calendar updates
- Home main card title now includes today's date, e.g. `7月4日　予定／実績登録`.
- The home main card is treated as the hero action area and has slightly stronger visual weight.
- The point meter no longer shows `現在 n pt` below the bar; the current score is displayed above the meter knob as `npt`.
- Calendar day cells should not use square frames; the visual language is date numbers inside circular activity indicators only, with a ring for today.
- Calendar grid spacing was tightened to avoid right-edge overflow on mobile.
- The home weekly display imports the same circular date indicator style as the calendar.
- The MVP explanatory note below the calendar was removed.

## Review 3 / Concept A implementation note
- User selected Concept A from the home design competition.
- Implemented only the Home screen visual direction first, before applying it to save/detail/settings screens.
- Home now uses a stronger cyber/pixel-game style: angular clipped cards, dotted grid texture, orange glow, and a hero today registration card.
- Keep the bottom nav size as-is; user explicitly said it feels comfortable.
- The 登る tile icon must remain a non-emoji human climber icon, facing left, climbing an overhanging/approximately 130° wall. Do not revert it to a mountain icon.
- Meter label should be `ｲﾜﾐﾁメーター`.

## Review 4 / save screen and IWAMICHI image assets
- Home action tiles should have visible angular borders. The prior version looked visually blended into the background.
- Icon direction: SVG competition Set C. Use simple, geometric, implementation-friendly SVG icons. 登る = left-facing climber on ~130° overhanging wall. 走る = clean forward runner.
- `assets/iwamichi/` contains four selected IWAMICHI sprites:
  - `base.jpg`: default IWAMICHI
  - `low.jpg`: 肩落ち
  - `normal.jpg`: ふつう
  - `good.jpg`: 胸張り
- IWAMICHI’s face is still private/non-visible. Do not replace these with face-visible characters.
- Save screens were compacted:
  - Run: no date field; top-centered screenshot import button; 3-column row for distance/time/pace; mood badges; memo; save.
  - Climb: no date field; default type = ジム; place field; mood badges; 4-wide extras row; centered video button; memo; save.
- Run distance uses select wheel style values up to 99km. Time is `HH:MM` as hours/minutes, not minutes/seconds. Pace calculation must treat `00:18` as 18 minutes.
- Mood values remain internal keys `low / normal / good`; labels are `肩落ち / ふつう / 胸張り`.


## Review5-1 Home + Registration updates
- Home panel frames: connected chamfered frame style; IWAMICHI comment image released from inner square.
- Outdoor climb logs now receive an orange star marker on calendar/week dots.
- Registration screens: title and point chips removed. Mood choices are icon-only IWAMICHI badges.
- Climb: 「追加でやったこと」 renamed to 「筋トレ追い込み」.
- Run: HH:MM time input formatting fixed; pace readout updates without forcing input re-render.
