# Encrypt environment variables with Travis CI

## step 1

`gem install travis --no-rdoc --no-ri`

## step 2

We will use `travis encrypt`.

In the example below, two variables `PHP_JSON_LOGGER_SLACK_TOKEN` and `PHP_JSON_LOGGER_SLACK_CHANNEL` are encrypted.

`travis encrypt PHP_JSON_LOGGER_SLACK_TOKEN=SecretToken PHP_JSON_LOGGER_SLACK_CHANNEL=#test-channel`

## step 3

Write to `.travis.yml`.

```
env:
  global:
    secure: "Write the result of `travis encrypt`."
```

### links
- [LaravelでMonologを使って、SlackにERROR通知する](https://qiita.com/bumptakayuki/items/f6a311bea5bf560b6b86)
- [MonologのSlackHandlerに、サーバー情報および実行時の環境情報（$_SERVERの各情報）を出力させるには](https://qiita.com/imunew/items/4255b683b56f7d36707e)
- [Travis CIのslack通知のtokenを暗号化](https://christina04.hatenablog.com/entry/2018/02/09/090753)
