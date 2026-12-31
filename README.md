# Forge Applications by n.y

[日本語](#日本語) · [English](#english)

> 表示が不自然なときは、ブラウザーの翻訳メニューで「原文を表示」または元の言語を選んでください。
>
> If the text looks wrong, choose “Show original” or select the original language in your browser’s translation menu.

## 日本語

Stable Diffusion WebUI向けに、画像生成や生成画像の整理を支える拡張を個人で制作しています。正式な互換対象はForge Neoで、開発と実機検証にはWindowsのEasyForgeNeoを使っています。

[Stable Diffusion WebUI拡張｜Forge Applications by n.y](https://pilandok-vdwhm5.my.canva.site/forge-applications-active-tab-10) · [YouTubeチャンネル](https://www.youtube.com/@forgeapps-n.y)

[Stable Diffusion WebUI拡張一覧](https://pilandok-vdwhm5.my.canva.site/forge-applications-active-tab-10/page-9) · [Stable Diffusion WebUIの無料拡張と同梱ツール](https://pilandok-vdwhm5.my.canva.site/forge-applications-active-tab-10/free-extensions)

### 販売・無料配布

**Extra Networks Drawer**  
Extra Networks Drawerは、LoRAなどのモデル一覧を画面の右側に開く拡張です。プロンプトや生成設定を見ながらモデルを探せます。Checkpoint MergerやCivitai Helperを使っているときも、その画面を開いたまま一覧を見られます。

Expand thumbnailsでモデル一覧を横に広げ、一度に多くのサムネイルを見比べられます。サムネイルの大きさや画像の表示位置も調整できます。WebUI標準のモデル情報をカード一覧と並べて表示し、仕切りを動かして読みやすい幅に調整できます。Expand galleryで生成結果の欄をブラウザーの横幅いっぱいに広げ、生成した画像を大きく確認できます。

- [BOOTHで購入 · 480円・ZIPダウンロード](https://booth.pm/ja/items/9343795?utm_source=github&utm_medium=referral&utm_campaign=extra_networks_drawer)
- [Extra Networks Drawer公式ガイド・導入手順（日本語）](https://pilandok-vdwhm5.my.canva.site/forge-applications-active-tab-10/drawer-web) · [総合デモ](https://youtu.be/dReBnJXHYC4)
- WindowsのAUTOMATIC1111（A1111）、Stable Diffusion WebUI Forge、Forge Neo、EasyForgeNeoで基本動作を確認しました。検証バージョンと導入手順はBOOTHの商品説明に記載しています。
- **v0.1.1**で、同梱ファイルの不足によるCivitai Browser Neo連携の起動エラーを修正しました。Windowsの公式Forge Neo 2.34とEasyForgeNeo（Forge Neo 2.34）で、起動とtxt2img・img2imgのNetworks開閉を確認しました。
- **v0.1.3**で、Checkpoint Mergerの右側のDrawerで検索欄と並べ替えボタンが隠れる問題を修正しました。Windows 11の公式Forge Neo、EasyForgeNeo、Stable Diffusion WebUI Forge、AUTOMATIC1111で、img2imgから切り替えても表示されることを確認しました。

**無料配布中のツール**

- [Active Tab Highlight](https://github.com/no-yoshimatsu/sd-webui-active-tab-highlight/releases/tag/v0.1.0) — 選択中のメインタブと対応するサブタブを白く強調します。[Active Tab Highlight公式ガイド・実演（日本語）](https://pilandok-vdwhm5.my.canva.site/forge-applications-active-tab-10/active-tab-highlight-) [日本語デモ](https://youtu.be/hLgrO06vNrk)
- [Prompt Toolbar Layout Fix](https://github.com/no-yoshimatsu/sd-webui-prompt-toolbar-layout-fix/releases/tag/v0.1.0) — 狭い画面でPrompt All-in-Oneのツールバーやカテゴリ欄が重なる問題を修正します。 [日本語デモ](https://youtu.be/_uR4zos01uE)
- [Prompt Color Picker Scroll Fix](https://github.com/no-yoshimatsu/sd-webui-prompt-color-picker-scroll-fix/releases/tag/v0.1.0) — タグの色を変えた後に一覧が消える問題と、色選択パレットによるスクロールの重さを修正します。 [日本語デモ](https://youtu.be/vaDK7nhIEQ0)

### Drawerの同梱ツールと追加オプション

販売用ZIPには、任意で導入できる補助ツールを3本収録しています。

- **Folder Search** — フォルダー選択時はその中のモデルに絞り、検索欄への入力時はフォルダーをまたいでファイル名を検索します。
- **VAE / Text Encoder Responsive Fix** — 狭い画面でVAEやText Encoderの選択欄、候補一覧のはみ出しを抑えます。
- **Blank Selection Fix** — ボタンの通常クリックと、ラベルのドラッグによる文字選択を両立します。

Folder SearchとVAE / Text Encoder Responsive FixはForge系向けです。A1111では導入不要です。

**Drawer Favorites（別売予定・240円）**  
Drawer Favoritesは、よく使うモデルを見つけやすくする、Drawerの追加オプションです。カードに★を付けたり、ピン留めしたり、使わないカードを隠したりできます。好きな順番に並べ替えることもでき、カードの並び順だけを保存して、別のパソコンやWebUIで戻せます。使うモデルは、移行先にも別途用意してください。購入希望が十分に集まればBOOTHで別売します。希望登録に支払いや購入義務はありません。[Drawer Favorites公式ガイド・動作確認・購入希望（日本語）](https://pilandok-vdwhm5.my.canva.site/forge-applications-active-tab-10/favorites-)

v0.1.2では、txt2img／img2imgで保存したCUSTOM順を、対象タブがある環境でCheckpoint Merger、Civitai Helper、CivitAI Browser NeoのDrawerにも反映できます。Windows 11の公式Forge Neo 2.34、EasyForgeNeo 2.34、Stable Diffusion WebUI ForgeでCheckpointsの保存順を確認しました。AUTOMATIC1111ではCheckpoint Mergerで確認しました。

v0.1.3では、Textual Inversionの子フォルダーごとに、カードを好きな順番に並べ替えて保存できます。Windows 11の4環境で確認しました。

### 開発・検証中の制作実績

- **Gallery** — WebUI内でフォルダーを閲覧し、生成画像と生成設定を確認しながらファイルを整理します。
- **Slideshow** — 生成画像を別ウィンドウで再生します。複数フォルダーの連続再生に対応し、LIVEでは新しい生成画像も再生に加わります。
- **Continuous Generate** — 実行時間と生成セット数に上限を設けて画像生成を繰り返します。Batch Count 999は、1セット内のバッチ回数の設定上限を広げる同梱予定のツールです。
- **Floating View** — メインタブを切り替えても生成プレビューを表示する、移動・拡大縮小・折りたたみが可能なパネルです。

Gallery／Slideshow向けには、再生リストを保存する **Browse Option**、形式の追加やPDF表示に対応する **Media Option**、再生ウィンドウをまとめて操作する **Remote Option**、保存先フォルダーを開いて対象ファイルを選択する **Standard Explorer Foreground** も制作しています。

Gallery、Slideshow、Browse Option、Media Option、Remote Optionの配布準備を進めています。2026年12月28日に、Windows 11の公式Forge Neo 2.34、EasyForgeNeo 2.34、AUTOMATIC1111 v1.10.1、元のStable Diffusion WebUI Forgeで、PDFを削除し、別のJPEGの削除をキャンセルしてからUndoでPDFを復元する操作を確認しました。

[Ko-fiで開発を支援する](https://ko-fi.com/noyoshimatsu)（任意）

## English

I build extensions for generating and organizing images in Stable Diffusion WebUI. Forge Neo is the primary compatibility target. I develop and test on EasyForgeNeo for Windows.

[Stable Diffusion WebUI Extensions | Forge Applications by n.y](https://pilandok-vdwhm5.my.canva.site/forge-applications-active-tab-10/english) · [YouTube channel](https://www.youtube.com/@forgeapps-n.y)

[Stable Diffusion WebUI Extension Catalog](https://pilandok-vdwhm5.my.canva.site/forge-applications-active-tab-10/extension-catalog) · [Free Stable Diffusion WebUI Extensions](https://pilandok-vdwhm5.my.canva.site/forge-applications-active-tab-10/free-extensions-english)

### Available now

**Extra Networks Drawer**  
Extra Networks Drawer opens your LoRA and other model lists on the right. Find models while keeping your prompts and generation settings in view. You can also browse the list without leaving Checkpoint Merger or Civitai Helper.

Use Expand thumbnails to widen the model grid and compare more thumbnails at once. Adjust thumbnail size and image position to suit your view. Read the WebUI’s built-in model details beside the card list. Drag the divider to give the details more room. Use Expand gallery to give the generation results the full browser width and get a larger view of the images you generated.

- [Buy on BOOTH · ¥480 JPY digital download](https://booth.pm/en/items/9343795?utm_source=github&utm_medium=referral&utm_campaign=extra_networks_drawer)
- [Extra Networks Drawer official guide and installation (English)](https://pilandok-vdwhm5.my.canva.site/forge-applications-active-tab-10/drawer-guide-english-web) · [Full English demo](https://youtu.be/iHnX0AiiHcQ)
- Basic operation was tested on Windows with AUTOMATIC1111 (A1111), Stable Diffusion WebUI Forge, Forge Neo, and EasyForgeNeo. The BOOTH listing covers the tested versions and installation steps.
- **v0.1.1** restores the missing compatibility file that caused a startup error in the Civitai Browser Neo integration. The package was tested on Windows with official Forge Neo 2.34 and EasyForgeNeo running Forge Neo 2.34 for startup and opening and closing Networks in txt2img and img2img.
- **v0.1.3** fixes hidden search and sort controls in the right Drawer on Checkpoint Merger. On Windows 11, we verified that the controls remain visible when switching from img2img in official Forge Neo, EasyForgeNeo, Stable Diffusion WebUI Forge, and AUTOMATIC1111.

**Free downloads**

- [Active Tab Highlight](https://github.com/no-yoshimatsu/sd-webui-active-tab-highlight/releases/tag/v0.1.0) — Highlights the selected main tab and supported subtabs in white. [Active Tab Highlight official guide and demo (English)](https://pilandok-vdwhm5.my.canva.site/forge-applications-active-tab-10/active-tab-highlight-english) [English demo](https://youtu.be/JTNDuK_zIUk)
- [Prompt Toolbar Layout Fix](https://github.com/no-yoshimatsu/sd-webui-prompt-toolbar-layout-fix/releases/tag/v0.1.0) — Fixes overlapping or overflowing Prompt All-in-One toolbars and category controls in narrow layouts. [English demo](https://youtu.be/N2sreAaQAus)
- [Prompt Color Picker Scroll Fix](https://github.com/no-yoshimatsu/sd-webui-prompt-color-picker-scroll-fix/releases/tag/v0.1.0) — Fixes disappearing tags after a color change and reduces scrolling overhead from color pickers. [English demo](https://youtu.be/x1frKzqIOcA)

### Tools included with Drawer and the Favorites add-on

The Drawer ZIP includes three optional helper extensions.

- **Folder Search** — Shows models in the selected folder when browsing and searches filenames across folders when you type in the search box.
- **VAE / Text Encoder Responsive Fix** — Keeps the VAE and Text Encoder selectors and their dropdowns within the available width on narrow layouts.
- **Blank Selection Fix** — Lets you drag to select button label text while retaining normal click behavior.

Folder Search and VAE / Text Encoder Responsive Fix are for Forge-based WebUIs. A1111 users can skip them.

**Drawer Favorites (planned separate add-on, ¥240 JPY)**  
Drawer Favorites is an add-on that makes your models easier to find. Star or pin the cards you use often, and hide cards you rarely need. You can also rearrange the cards and save just their order, then restore it on another computer or WebUI. Set up the model files separately on the destination. A separate BOOTH release depends on how many people register their interest. Registration is free and carries no obligation to buy. [Drawer Favorites official guide, compatibility checks, and interest registration (English)](https://pilandok-vdwhm5.my.canva.site/forge-applications-active-tab-10/favorites-english)

In v0.1.2, the Drawer can use the CUSTOM order saved in txt2img or img2img in Checkpoint Merger, Civitai Helper, and CivitAI Browser Neo when those tabs are available. We confirmed the saved Checkpoints order on Windows 11 in official Forge Neo 2.34, EasyForgeNeo 2.34, and Stable Diffusion WebUI Forge. We also verified Checkpoint Merger on AUTOMATIC1111.

v0.1.3 lets you arrange and save the card order for each Textual Inversion subfolder. We verified this on four Windows 11 setups.

### Projects in development and testing

- **Gallery** — Browse folders, manage images, and inspect generation settings from the WebUI.
- **Slideshow** — Play images from one or more folders in a separate window. LIVE mode adds newly generated images to playback.
- **Continuous Generate** — Repeat generation with limits on runtime and the number of generation sets. Batch Count 999 is a planned companion that raises the maximum batch count per set.
- **Floating View** — Keep the live preview visible when switching main tabs. The panel can be moved, resized, or collapsed.

Related tools include **Browse Option** for saved playlists, **Media Option** for additional file formats and PDF viewing, **Remote Option** for managing slideshow windows, and **Standard Explorer Foreground** for opening the containing folder and selecting the file in Windows Explorer.

The Gallery bundle is in preparation. On December 28, 2026, I verified PDF deletion, cancellation of a separate JPEG deletion, and PDF restoration with Undo on Windows 11 in official Forge Neo 2.34, EasyForgeNeo 2.34, AUTOMATIC1111 v1.10.1, and the original Stable Diffusion WebUI Forge.

[Support development on Ko-fi](https://ko-fi.com/noyoshimatsu) (optional)
