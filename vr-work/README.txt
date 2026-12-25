A-Frame 入門「表示デバイスと最終制作」 サンプル一式
====================================================

使い方
------
1. PC で見る：このフォルダを VS Code で開き，html を Live Server（Go Live）で開く
2. スマホ・Quest で見る：Live Server（http://127.0.0.1:5500）はその PC の中だけ。
   フォルダの中身を GitHub のリポジトリにアップロードし，GitHub Pages で公開した
   https://ユーザー名.github.io/リポジトリ名/ を開く（VR とスマホのセンサーは https のときだけ使える）
3. index.html は「作品リンク集」。発表会では works に全員の URL を書き足して使う

ファイル
--------
index.html           作品リンク集（サンプル一覧。発表会用に URL を書き足せる）
showcase.html        デバイス比較：PC・スマホ・Quest で見比べる。VR / AR ボタン，レーザーで押せる箱，AR で環境を隠す
vr_ready.html        VR でも押せる：マウス用 cursor ＋ 左右の laser-controls（押せる物に class="clickable"）
phone_look.html      スマホで見回す：360° 写真の中でリングを 4 つ探す（iPhone の許可画面を日本語に）
stats.html           重さをはかる：stats.html?n=1000 のように箱の数を変えて FPS を見る
robot_anywhere.html  前回のコメント回答：ロボットのどこを押しても全部の関節が動く（emit で配る）
conveyor.html        前回のコメント回答：同じ dur・linear・delay だけずらして等間隔に流す
final-starter/       最終制作のスターター（index.html と README.md）。このフォルダの中身を自分のリポジトリへ
企画書テンプレート.txt  最終制作の企画書（Classroom に提出）

VR / MR 対応の 3 つの書き足し
------------------------------
1. <a-scene xr-mode-ui="XRMode: xr">          … VR ボタンと AR（パススルー）ボタンを出す
2. <a-entity laser-controls="hand: right" raycaster="objects: .clickable; far: 10"></a-entity>
                                               … Quest のコントローラーでクリック（左手用も同様）
3. <a-entity id="environment" hide-on-enter-ar> … 空・床・木を親ごと AR で隠す（y = 0 が本物の床）

GitHub Pages で公開する（ブラウザだけでできる）
------------------------------------------------
1. github.com でアカウントを作る（ユーザー名は URL になる。本名でなくてよい）
2. 右上の「＋」→ New repository → 名前（半角英数字）→ Public → README を追加 → Create repository
3. Add file → Upload files → ファイルをドラッグ＆ドロップ → Commit changes
   （ブラウザからは 1 ファイル 25 MB まで，一度に 100 ファイルまで）
4. Settings → Pages → Source「Deploy from a branch」→ Branch「main」「/ (root)」→ Save
5. 数分（最大 10 分ほど）で「Visit site」。URL は https://ユーザー名.github.io/リポジトリ名/
   ・index.html が入口。ほかのファイルは …/showcase.html のように名前を付ける
   ・ファイル名は大文字・小文字まで一致させる（Photo.JPG と photo.jpg は別物）
   ・公開＝世界中から見える。学籍番号・本名・顔写真は載せない

先生の Quest デモ
-----------------
このフォルダの中身を先生のリポジトリに置き，Quest ブラウザで …/showcase.html を開く。
右下の VR ボタン → レーザーでプレゼント箱 → いったん出て AR ボタン（Quest 3 / 3S）→ 部屋の床にロボット。
座って体験する。気分が悪くなったらすぐ外す。

画像ファイルと出典
------------------
earth.jpg    地球の地図 … NASA Blue Marble（パブリックドメイン）
moon.jpg     月の地図 … NASA SVS / LRO（パブリックドメイン）
pano360.jpg  360° 写真 "meadow_2" … Poly Haven（CC0）
  NASA        https://visibleearth.nasa.gov/ ，https://svs.gsfc.nasa.gov/
  Poly Haven  https://polyhaven.com/

参考（A-Frame 1.8.0 公式ドキュメント）
--------------------------------------
VR Headsets & WebXR Browsers  https://aframe.io/docs/1.8.0/introduction/vr-headsets-and-webxr-browsers.html
Interactions & Controllers    https://aframe.io/docs/1.8.0/introduction/interactions-and-controllers.html
Best Practices                https://aframe.io/docs/1.8.0/introduction/best-practices.html
Hosting & Publishing          https://aframe.io/docs/1.8.0/introduction/hosting-and-publishing.html
xr-mode-ui                    https://aframe.io/docs/1.8.0/components/xr-mode-ui.html
laser-controls                https://aframe.io/docs/1.8.0/components/laser-controls.html
hide-on-enter-ar              https://aframe.io/docs/1.8.0/components/hide-on-enter-ar.html
stats                         https://aframe.io/docs/1.8.0/components/stats.html
GitHub Pages クイックスタート  https://docs.github.com/ja/pages/quickstart
