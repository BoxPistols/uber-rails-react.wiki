# Dev

## Rails

- `rails _6.1.4.4_ new uber-rails-react --api --skip-bundle`

## base migration

- create
  - restaurants 店舗
  - foods メニュー
  - line_foods　　仮注文
  - orders 注文

xxx_create_line_foods.rb

- rails g migration CreateRestaurants
```ruby
      t.string :name, null: false
      t.integer :fee, null: false, default: 0
      t.integer :time_required, null: false
```
- rails g migration CreateFoods
```ruby
      t.references :restaurant, null: false, foreign_key: true
      t.string :name, null: false
      t.integer :price, null: false
      t.text :description, null: false
```
- rails g migration CreateLineFoods
```ruby
      t.references :food, null: false, foreign_key: true
      t.references :restaurant, null: false, foreign_key: true
      t.references :order, foreign_key: true
      t.integer :count, null: false, default: 0
      t.boolean :active, null: false, default: false
```
- rails g migration CreateOrders
```ruby
t.integer :total_price, null: false, default: 0
```


`t.references :food, null: false, foreign_key: true`

- 外部キーを定義
  - モデル間のリレーションを辿る際の基準となるキー
    - Food : LineFoodは1:1、その基準となるのはfood.id
      - 外部キーであるfood_idというカラムがline_foodテーブルに生成。同様にrestaurantやorderに対しても外部キーを持っている


- `bundle exec rails db:migrate`