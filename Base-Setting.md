# migration

- create
  - restaurants 店舗
  - foods メニュー
  - line_foods　　仮注文
  - orders 注文

xxx_create_line_foods.rb

`t.references :food, null: false, foreign_key: true`

- 外部キーを定義
  - モデル間のリレーションを辿る際の基準となるキー
    - Food : LineFoodは1:1、その基準となるのはfood.id
      - 外部キーであるfood_idというカラムがline_foodテーブルに生成。同様にrestaurantやorderに対しても外部キーを持っている