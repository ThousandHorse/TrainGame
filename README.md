# TrainGame

列車の上で障害物を避ける、Unity製のゲーム。

## ゲームの流れ

```mermaid
sequenceDiagram
  actor P as プレイヤー
  participant G as ゲーム
  participant T as 列車
  P->>G: スタートボタンを押す
  G-->>P: カウントダウンを表示
  G->>T: 発車
  P->>G: 左右移動とジャンプで障害物を避ける
  G-->>P: 残りの駅数を表示
  alt 終着駅に到着
    G-->>P: クリアを表示
  else 障害物に4回衝突
    G-->>P: ゲームオーバーと到達駅数を表示
  end
```
