AI機能を実装してみました。
超音波センサーの値から、人のいるいないを判断するようにしました。
電流センサーも同様に実装してみました。

コマンド
sudo apt install python3-sklearn
cd ~/rmc-ia-cloud
git pull origin master
python3 usonic_learning.py
# 学習データ採取のため、時間かかります。

python3 usonic_test.py 値
# 値の部分をテストしたい値にしてください。 （編集済み） 