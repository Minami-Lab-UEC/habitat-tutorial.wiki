# habitat-tutorial Wiki
なんか適当にわかったこと載せてって

## わかったこと
とりあえず適当に載せてってね。あとで体系化します。
- config/benchmarkのyamlにタスクの設定ファイルあります
  - config/habitat下にあるyamlは違います

- 設定ファイルはデフォルトで[habitat-lab/habitat/config/default_structured_configs.py](https://github.com/facebookresearch/habitat-lab/blob/main/habitat-lab/habitat/config/default_structured_configs.py)です。これに[habitat.config.get_config()](https://aihabitat.org/docs/habitat-lab/habitat.config.html#get_config)でyamlファイルの設定を追加していきます。