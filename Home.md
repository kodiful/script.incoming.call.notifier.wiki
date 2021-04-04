## Kodiアドオン：着信通知クライアント

ひかり電話などのIP電話への着信を通知します。 
着信時に、発信元をKodiの通知（Notification）機能を使ってKodi画面上に表示します。
電話帳にない発信元番号はウェブ検索され、検索結果を発信元として通知します。
[USB-CEC Adapter](http://kodiful.com/#usbcec)と組み合わせれば、着信時にテレビをKodi画面に強制的に切り替えて通知を受けることができます。

### 外部プログラムのインストール

IP電話ルータ等のSIPサーバと通信するために、Kodi 19 “Matrix” 以降のバージョンをご利用の方はpjsua2.pyを、Kodi 18 “Leia” 以前のバージョンをご利用の方はpjsua.pyを事前にインストールしてください。インストール後、[アドオン設定（SIP設定）](3.アドオン設定（SIP設定）#pjsuapyのパス)でpjsua2.py（pjsua.py）のパスを指定してください。

pjsua2.pyのインストール手順は[こちら](https://www.pjsip.org/docs/book-latest/html/intro_pjsua2.html#building-pjsua2)。
configureは--enable-sharedオプションなしで実行してください。

<pre>
./configure
make dep
make
cd pjsip-apps/src/swig
make
make install
</pre>

pjsua2.pyは、macOSでは以下のパスにインストールされます。

<pre>
(ホームディレクトリ)/Library/Python/(3.x)/lib/python/site-packages/pjsua2.py
</pre>

pjsua.pyのインストール手順は[こちら](https://trac.pjsip.org/repos/wiki/Python_SIP/Build_Install)。

<pre>
./configure
make dep
make
cd pjsip-apps/src/python
sudo make
</pre>

pjsua.pyは、macOSでは以下のパスにインストールされます。

<pre>
/Library/Python/(2.x)/site-packages/pjsua.py
</pre>

### メール通知、LINE通知の利用について

メール通知を利用する場合は、事前に[電子メールクライアント](http://kodiful.com/email/)をインストールしてください。
LINE通知を利用する場合は、事前に[LINE Notifyハンドラ](http://kodiful.com/line/)をインストールしてください。



### 起動時の通知

[外部プログラムをインストール](Home#外部プログラムのインストール)して、[アドオン設定（SIP設定）](3.アドオン設定（SIP設定）)を行った後、Kodi本体を再起動してください。IP電話ルータ等のSIPサーバとの通信に問題がなければ、Kodi本体起動後に _Registered as SIP client_ の通知がなされます。

![起動成功時の通知](img/registration_succeeded.png)

SIPサーバとの通信に問題がある場合は _SIP registration failed (nnn)_ の通知がなされます。カッコ内に表示されるSIPステータスコード _nnn_ を手がかりとして、[アドオン設定（SIP設定）](3.アドオン設定（SIP設定）)、SIPサーバの設定等を確認してください。

![起動失敗時の通知](img/registration_error.png)

### 発信元番号検索

発信元番号は以下の順番に検索されます。

* 電話帳
* キャッシュ
* ウェブ

#### 電話帳

番号とこれに対応する名前を電話帳として管理しています。
[着信履歴のコンテクストメニュー](1.着信履歴（起動画面）#着信履歴のコンテクストメニュー)から[電話帳](2.電話帳)を表示できます。
電話帳への登録は[アドオン設定（電話帳）](4.アドオン設定（電話帳）)をご覧ください。
[着信履歴のコンテクストメニュー](1.着信履歴（起動画面）#着信履歴のコンテクストメニュー)から電話帳へ登録することもできます。

#### キャッシュ

電話帳にない発信元番号はウェブ検索されますが、その結果はキャッシュに保存され、次に同じ番号から着信があった場合、ウェブ検索することなく保存されている情報を表示します。
キャッシュのクリアは[アドオン設定（その他）](5.アドオン設定（その他）#キャッシュをクリアする)をご覧ください。

#### ウェブ

電話帳やキャッシュにない発信元番号はウェブ検索されます。
ウェブ検索は、[アドオン設定（その他）](5.アドオン設定（その他）#番号検索スクリプトのパス)で指定する番号検索スクリプトで[カスタマイズ](#発信元番号検索のカスタマイズ)できますが、番号検索スクリプトを指定しない場合は[電話帳ナビ（www.telnavi.jp）](https://www.telnavi.jp)で発信元番号が検索されます。
検索結果はキャッシュに保存され、次に同じ番号から着信があった場合、ウェブ検索することなく保存されている情報を表示します。

ウェブ検索にあたっては以下にご注意ください。

* ウェブ検索時には発信元番号が検索先に通知されます。
* ウェブ検索は検索先サイトの利用条件にしたがってください。番号検索スクリプトを指定しない場合は[電話帳ナビ（www.telnavi.jp）](https://www.telnavi.jp)で発信元番号が検索されます。同サイトの[サイト利用規約](https://www.telnavi.jp/agreement/)、[免責事項](https://www.telnavi.jp/qualification/)、[個人情報保護方針](https://www.telnavi.jp/privacy/)に同意の上でご利用ください。

### 発信元番号検索のカスタマイズ

番号検索スクリプトとして、発信元番号の数字列（文字列）から発信者を検索する関数 _search_ をPythonで記述したファイルを _customsearch.py_ として指定してください。 
 _search_ は発信元番号の数字列（文字列）を引数とし、検索結果文字列（検索結果がない場合は _None_ ）を返す関数です。

#### _customsearch.py_ サンプルソース
<pre>
import re
from urllib.request import urlopen
from bs4 import BeautifulSoup

def search(key):
    # 番号案内ページのURL
    url = 'https://www.telnavi.jp/phone/%s' % key
    # ページ読み込み
    res = urlopen(url)
    status = res.getcode()
    if status == 200:
        # タグ抽出
        html = res.read()
        soup = BeautifulSoup(html, 'html.parser')
        title = soup.find('title').get_text()
        # 電話番号0312345678の情報は？｜電話番号検索の電話帳ナビ
        # 電話番号0353211111は東京都／本庁代表
        m = re.match(r'^電話番号([0-9]+)は(.*)$', title)
        if m:
            name = m.group(2)
        else:
            name = None
    else:
        name = None
    res.close()
    return name
</pre>