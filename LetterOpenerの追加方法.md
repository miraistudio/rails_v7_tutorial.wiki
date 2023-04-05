1. gemの追加
Gemfileのdevelopmentグループに以下のgemを追加します
```
gem 'letter_opener_web'
```
実際に追加すると、こんな感じになります
```
group :development do
  ...
  gem 'letter_opener_web'
end
```

2. gemをインストール
Gemfileに追加したletter_opener_webをインストールするために、以下のコマンドを実行します
```
make bundle
```

3. routes.rbの編集
letter_openerを利用できるようにするために、routes.rbにルーティングを追加します
```
if Rails.env.development?
  mount LetterOpenerWeb::Engine, at: "/letter_opener"
end
```

4. environmentsの編集
`environments/development.rb`のファイル末尾に以下の内容を追加します
```
config.action_mailer.default_url_options = { host: 'localhost', port: 3000 }
config.action_mailer.delivery_method = :letter_opener_web
```

5. RailsServerの再起動
RailsServerを起動している場合は、一度サーバーを落として立ち上げます。
```
make down
make up  // ログとかを見たい場合はこっち
make upd // バックグラウンドで起動させたい場合はこっち