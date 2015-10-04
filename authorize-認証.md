ざっくりと

1. ローカルで公開鍵-秘密鍵のペアを作成 `ssh-keygen -t rsa `
2. サーバに送る `scp ~/.ssh/id_rsa.pub pollseed@192.168.33.101:~.ssh/`
3. .sshアクセス権を変更 `sudo chmod 700 .ssh`
4. authorized_keysに変更 `mv ~/.ssh/id_rsa.pub ~/.ssh/authorized_keys`
5. 秘密鍵アクセス権を変更 `sudo chmod 600 ~/.ssh/authorized_keys`
6. ローカルからアクセス `ssh -i ~/.ssh/id_rsa pollseed@192.168.33.101`

あとはrootログインとパスワードログインを禁止しておく
```.sh
# vi /etc/ssh/sshd_config
PermitRootLogin no
PermitEmptyPasswords no
PasswordAuthentication no

# sshクライアント再起動
/etc/rc.d/init.d/sshd restart 
```