githubのアカウントを作成済みであると前提して進めます。

* ダウンロード
https://gitforwindows.org/　
からダウンロード、インストール

* 公開鍵、秘密鍵を生成

  1.コマンドで鍵を入れるフォルダに移動
   $ cd ~/.ssh

  2.鍵を生成
   $ssh-keygen -t rsa
   (３回エンターキーを押してください)

  3.GitHubへ公開鍵の設定

    * https://github.com/settings/sshへアクセス

    * New SSH Key をクリック
      * titileは何でもいいです。
      * Keyの中身は生成した鍵の値を入力してください。
      * $ pbcopy < ~/.ssh/id_rsa.pub (Mac)
      * $ clip < ~/.ssh/id_rsa.pub (Windows)　でクリップボードにコピーできます。

  4.接続テスト
     * $ ssh -T git@github.com
     * Hi (account名)! You've successfully authenticated, but GitHub does not provide shell access.　と表示されればOKです。

・参照元(うまく行かないときは下記を参照して下さい)
https://qiita.com/shizuma/items/2b2f873a0034839e47ce