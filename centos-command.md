# まずは、isoのリンク集(official)
http://ftp.jaist.ac.jp/pub/Linux/CentOS/

# 再起動
```.sh
sudo reboot
```

# シャットダウン
```.sh
/sbin/shutdown -h now
```

# よく使うコマンド
```.sh
# yum更新
sudo yum update

# iptables
## 確認
sudo iptables -L
## 設定削除
sudo iptables -F
## 保存
sudo service iptables save
```

# yumの設定
```.sh
# c
sudo yum -y install gcc
# gdb系step
debuginfo-install glibc-2.12-1.166.el6_7.3.x86_64
```