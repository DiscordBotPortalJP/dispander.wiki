# パッケージの配布手順

1. 動作確認をする
2. setup.py の version を書き換える
3. `python3 setup.py sdist bdist_wheel
4. `python3 -m twine upload dist/*`
5. [Releases](https://github.com/DiscordBotPortalJP/dispander/releases) に登録

[【Python】PyPI に自作パッケージを登録する手順まとめ | Qrunch（クランチ）](https://qrunch.net/@1ntegrale9/entries/W6v8wO0w4U1Uhzxo?ref=qrunch)