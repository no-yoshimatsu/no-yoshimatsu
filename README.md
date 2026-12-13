# Forge Applications by n.y

Stable Diffusion WebUI向けに、画像を生成し、できた画像を整理して見返すまでの作業を支える拡張を制作しています。
Forge Neoを主な対象とし、WindowsのEasyForgeNeoで開発・検証しています。

I build Stable Diffusion WebUI extensions for generating, organizing, and reviewing images. Forge
Neo is my primary compatibility target, and I develop and test on EasyForgeNeo for Windows.

************************************************

## 動作確認環境 · Tested environments

以下の掲載ツールは、Windows実機で次の4環境の動作を確認しています。
確認した操作や条件は、作品ごとの配布案内に記載します。

The tools below have been tested on Windows in these four WebUIs.
Tested workflows and conditions vary by tool and are detailed in each project's release notes.

- AUTOMATIC1111（A1111）
- Stable Diffusion WebUI Forge
- Forge Neo
- EasyForgeNeo

**A1111で導入不要**　Folder SearchとVAE / Text Encoder Responsive Fix。
この2本の修正パッチは、上記のForge系3環境で確認済みです。

**A1111 exceptions.** Folder Search and VAE / Text Encoder Responsive Fix are for the
three Forge-based WebUIs listed above. A1111 users can skip both patches.

************************************************

## 制作実績 · Projects

以下は、動作する版を制作した作品です。
Extra Networks Drawerは公開準備中です。
公開・配布の予定は作品ごとに異なり、一般配布を予定していないものもあります。
入手先は、配布を始めた作品から掲載します。

These projects have working builds. Extra Networks Drawer is being prepared for release.
Availability varies by project. Some projects are kept private. I add download links as projects
become available.

| 作品・ツール · Tool | 説明 · Description |
| --- | --- |
| **Extra Networks Drawer** | モデル一覧（Extra Networks）を画面右側の開閉式パネルに配置します。 LoRAやチェックポイントを探しながら、プロンプト、生成設定、生成中のプレビューを同じ画面で確認するための、Stable Diffusion WebUI向けUI拡張です。<br><br>A Stable Diffusion WebUI interface extension that places the Extra Networks model browser in a collapsible right-hand panel. Browse LoRAs and checkpoints in the same workspace as your prompt, generation settings, and live preview. |
| **Gallery** | 生成画像のフォルダー閲覧、ファイル整理、画像に記録された生成設定の確認を、WebUI内の一つの画面で行うエクスプローラー風のファイル管理拡張です。<br><br>An Explorer-style file manager inside the WebUI that brings folder browsing, file management, and image generation metadata into one view. |
| **Slideshow** | WebUIの画像出力フォルダー（Images）に保存済みの画像を別ウィンドウで再生し、LIVEモードでは新しく生成された画像も自動で再生対象に加えます。 複数フォルダーの連続再生にも対応したスライドショー拡張です。<br><br>A slideshow extension that plays saved images from the WebUI’s image output folders in a separate window. LIVE mode automatically adds newly generated images to playback. It can also play images across multiple folders in sequence. |
| **Continuous Generate** | 画像生成を自動で繰り返す、Stable Diffusion WebUI用の連続生成ツールです。実行時間と生成セット数にそれぞれ上限を設定できます。1セット内のバッチ回数（Batch count）の設定上限を999に広げる「Batch Count 999」も同梱予定です。<br><br>A Stable Diffusion WebUI tool that automatically repeats image generation. Set separate limits for runtime and the number of generation sets. The planned bundle includes Batch Count 999, which raises the maximum Batch count setting to 999 per set. |
| **Floating View** | WebUI上部のメインタブ（`txt2img`、`img2img` など）を切り替えても、生成中のプレビューを表示し続けるフローティングパネルです。移動・サイズ変更・折りたたみと、プレビューだけをブラウザーの表示領域いっぱいに広げる表示に対応します。<br><br>A floating panel that keeps the live generation preview visible as you switch between main tabs within the WebUI, such as `txt2img` and `img2img`. Move, resize, or collapse the panel, or expand just the preview to fill the browser’s content area. |

************************************************

## 紹介ページと実演動画 · Website and demos

| 作品・ツール · Tool | 説明 · Description |
| --- | --- |
| **Extra Networks Drawer** | 日英の機能紹介ページを準備中です。 動画は日英それぞれの総合デモと機能別デモを用意しています。<br><br>Japanese and English product pages are in preparation. Full demos and individual feature videos have been produced in both languages. |
| **Active Tab Highlight** | 日英の紹介ページと、選択中のタブがどう見えるかを紹介する短い実演動画を用意しています。<br><br>Japanese and English project pages and short demos show how the selected tab is highlighted. |

実演動画の掲載先は、YouTubeチャンネル **Forge Applications by n.y**（@forgeapps-n.y）です。
紹介ページと個別動画へのリンクは、一般向けに案内できるURLが決まり次第ここに掲載します。

The demos are for the **Forge Applications by n.y** YouTube channel (@forgeapps-n.y). Links to each
product page and video will be added here as they become available.

************************************************

## 追加オプションと修正パッチ · Add-ons and fixes

### Extra Networks Drawer用 · For Extra Networks Drawer

| 作品・ツール · Tool | 説明 · Description |
| --- | --- |
| **Drawer Favorites** | モデルカードに★やピン留めを付け、お気に入りだけの表示、フォルダー内での手動並べ替え、不要なカードの非表示を追加するDrawerのモデル整理オプションです。<br><br>A model organizer add-on for Drawer. Star or pin model cards, show favorites only, reorder cards within a folder, and hide cards you don’t want to see.<br><br>販売未定・予定価格240円。購入希望が十分に集まった場合のみ販売します。メールアドレスだけで登録でき、支払いや購入義務はありません。発売が決まった場合は、BOOTHの購入リンクをメールで1回お送りします。メールアドレスは希望者数の集計と発売案内にのみ使用し、販売を見送った場合は削除します。<br>[Drawer Favoritesの詳しい紹介・購入希望の登録](https://pilandok-vdwhm5.my.canva.site/forge-applications-active-tab-10/favorites-)<br>Release undecided, planned price ¥240. We’ll release the add-on only if enough people register. All you need to register is an email address. There’s no payment or obligation to buy. If we decide to launch, we’ll email you the BOOTH purchase link once. We’ll use your email only to count interested buyers and send the launch notice, and we’ll delete it if we decide against releasing the add-on.<br>[About Drawer Favorites and interest registration](https://pilandok-vdwhm5.my.canva.site/forge-applications-active-tab-10/favorites-english) |
| **Folder Search** | Forge系の標準モデル検索で、選んだフォルダー名やパスが検索語として扱われ、その中のモデルだけに絞りきれない場合があります。 フォルダー選択ではその中に絞り、検索欄への入力では全フォルダーからファイル名を探すようにする検索修正パッチです。<br><br>A patch for built-in model search in affected Forge builds, where selecting a folder can use its name or path as a text query. It limits the list to the selected folder when you choose one and searches filenames across folders when you type. |
| **VAE / Text Encoder Responsive Fix** | 画面が狭くなったとき、VAEとText Encoderの選択欄や候補一覧が画面の右にはみ出す問題を直す、Forge系WebUI向けのレイアウト修正パッチです。<br><br>A layout patch for Forge-based WebUIs that keeps the VAE and Text Encoder selectors and their dropdown lists from extending past the right edge when the page narrows. |
| **Blank Selection Fix** | Networksなどのボタンで、ラベルをドラッグして文字を選ぶ操作と、クリックしてパネルを開閉する操作が干渉する問題を直すマウス操作の修正パッチです。<br><br>A mouse interaction patch for buttons such as Networks. It prevents dragging to select the label text from interfering with the click that opens or closes the panel. |

### Gallery／Slideshow用 · For Gallery and Slideshow

| 作品・ツール · Tool | 説明 · Description |
| --- | --- |
| **Browse Option** | 再生したいファイルやフォルダーを選んで再生リストを作り、選択内容と再生順を次回も使えるように保存する、スライドショー用の再生リスト拡張です。<br><br>A playlist add-on for Slideshow. Choose files and folders to play, then save the selection and its playback order for later. |
| **Media Option** | JPEG、WebP、GIF、BMP、AVIF、SVGなど、PNG以外の画像形式に対応を広げるGallery／Slideshow用オプションです。 PDFもページ単位で表示します。<br><br>An add-on for Gallery and Slideshow that adds support for non-PNG formats such as JPEG, WebP, GIF, BMP, AVIF, and SVG. It also displays PDFs page by page. |
| **Remote Option** | Windowsの小窓から、複数のスライドショーウィンドウを画面上の枠に並べたり、まとめて最小化・復帰したりする、スライドショー用のウィンドウ管理リモコンです。<br><br>A compact Windows controller for managing Slideshow windows. Arrange multiple windows in a layout, minimize them together, and restore them in place. |
| **Standard Explorer Foreground** | GalleryのStandardタブで選んだ画像の保存先を開き、そのファイルを選択した状態でWindowsのエクスプローラーを前面に出す連携ツールです。<br><br>A Windows Explorer integration for the Gallery Standard tab. It opens the selected image’s folder and brings Explorer to the foreground with that file selected. |

**同梱ツール**  
Extra Networks Drawerの販売用ZIPには、Folder Search、Blank Selection Fix、VAE / Text Encoder Responsive Fixを任意導入の補助ツールとして追加料金なしで収録しています。Standard Explorer ForegroundはGalleryに追加料金なしで同梱予定です。

**Package inclusions**  
The Extra Networks Drawer ZIP includes Folder Search, Blank Selection Fix, and VAE / Text Encoder Responsive Fix as optional tools at no extra charge. Standard Explorer Foreground is planned for the Gallery package at no extra charge.

************************************************

## 単体無料ツール · Free standalone tools

次の3本は、単体で無料配布しています。各ツールの対応環境と導入方法は、個別のREADMEをご覧ください。

These three tools are available as free standalone downloads. See each repository’s README for tested configurations and installation instructions.

| 作品・ツール · Tool | 説明 · Description |
| --- | --- |
| **[Active Tab Highlight](https://github.com/no-yoshimatsu/sd-webui-active-tab-highlight)** | 選択中のメインタブとサブタブを白く強調して、いま開いている画面を見分けやすくするタブ表示拡張です。<br><br>A tab-highlighting extension that makes the selected main tab and subtab white so it’s easy to see which view is open. |
| **[Prompt Toolbar Layout Fix](https://github.com/no-yoshimatsu/sd-webui-prompt-toolbar-layout-fix)** | 画面幅の変化に伴い、Prompt All-in-Oneのヘッダーやカテゴリ欄が重なったり横にはみ出したりする問題を補正するレイアウトパッチです。<br><br>A layout patch that prevents Prompt All-in-One headers and category controls from overlapping or overflowing when the prompt area changes width. |
| **[Prompt Color Picker Scroll Fix](https://github.com/no-yoshimatsu/sd-webui-prompt-color-picker-scroll-fix)** | Prompt All-in-Oneで、ブラウザーの保存領域が満杯だと色変更後にタグ一覧が消える問題と、閉じた色選択パレットの位置計算でページのスクロールが重くなる問題を直す修正パッチです。<br><br>A patch for Prompt All-in-One that keeps the tag list visible after a color change when browser storage is full. It also reduces page scrolling overhead from position calculations for closed color pickers. |

************************************************

## 開発を支援する · Support development

[Ko-fiで開発を支援する](https://ko-fi.com/noyoshimatsu)（任意）

[Support development on Ko-fi](https://ko-fi.com/noyoshimatsu) with an optional tip.

<!-- GitHub Bio 日英どちらかを使用
JA: Stable Diffusion WebUI向けにGallery、Slideshow、Continuous Generate、Drawer、Floating Viewを制作。WindowsでA1111、Stable Diffusion WebUI Forge、Forge Neo、EasyForgeNeoを検証。
EN: Tools for Stable Diffusion WebUI. Gallery, Slideshow, Continuous Generate, Drawer, Floating View. Windows tests on A1111, WebUI Forge, Forge Neo, EasyForgeNeo.
-->
