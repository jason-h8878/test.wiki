Welcome to the test wiki! Dec 1st, 2022 Edit by Jason
* ls (列出目前目錄檔案清單)
* git init
* git status (觀看目前狀態)
* git add . (All 指目前目錄下所有檔案)
* git add hello.txt (指定文檔)
* git commit -m "First commit"(這一次修改了什麼)
* git log (看看歷史紀錄)

***
# 從網站下載到本地端
git clone https://github.com/test/XXX.git(code/https)
***
# 從本地端上傳到網站遠端
* git remote add origin https://github.com/test/XXX.git  (把xx.git網址加入設定為 origin 變數名 )
* git remote (會列出所有已加入的 目前只加入 origin)

當你將本機端的 Git 加入到遠端的 repository 像是 GitHub …等，
若之後你又另外建立新的的 repository 或是要將它搬移至其他遠端數據庫
# 例如 GitLab。此時要刪除原本的 remote origin 該怎麼做？

## 解決方法
1 . Change the URI (URL) for a remote Git repository

第一個方法直接用指令修改 remote 遠端數據庫的位置(URL)
git remote set-url origin git://new.url.here

2 . Delete remove origin
第二個方法是使用指令刪除舊有的 remote
To remove a remote:

### git remote remove origin

# 從本地端推上網路遠端伺服器
* git push -u origin master (-u 是把後面的字串設定為預設值 git push -u  遠端 (origin) 本地端(master)第一次使用 設定預設值
* git push (前一步驟已透過 -u 設定= 預設origin master,所以後面可以省去) 第二次以後下載用

***
# 多人協作再次確認自己是最新版本，從遠端再次下載(已存資料夾)更新
git pull 指令就是由 git fetch (當push 後資料夾存在時pull更新資料用)將檔案從遠端抓取下來，並使用 git fetch 指令將最新進度加到當前的分支。

因此我們可以記得：

👉 git pull = git fetch + git fetch 

總結｜Pull 指令是去上限抓東西下來(Fetch)，並更新本機的進度（Merge）

## 多人版控時情境：

A團長與B哥兩人差不多同時在 GitHub 上下載了一份檔案準備進行開發。因為A團長動作比較快寫好專案了，因此已經先 Push 到 GitHub 上。結果後來B哥終於完成他負責的部分，準備要上傳到 GitHub 的時候 ....

「Why～～為何推不上去」B哥崩潰的想、砸鍵盤。

### 方法一｜先拉再推

看到崩潰的B哥，管理員查看情況，才發現原來是發生了「git pull 衝突」。

於是乎，管理員找到了解決辦法告訴B哥：

「B哥～～不用擔心啦～～讓我來告訴你怎麼解決吧！」

「你可以使用先拉再推的方式」

「再一次執行將遠端的資料拉下來，這樣A團長上傳的進度也會加到你的本地端，解決你比較舊的問題，這時候你就可以再把你的專案推出去了」

💡 執行程式碼：

$ git pull --rebase
--rebase 參數表示「內容抓下來之後請使用 Rebase 方式合併。

### 方法二｜誰管你先，就要按照我的來！

在遠方的C姐看到B哥和管理員兩人待在一起討論，忍不住好奇心也跑過來看。了解大致情況後，C姐也告訴B哥說他也有個辦法，不過還是不推薦啦！畢竟有點可怕（C姐的魔力控制的比較不好ＱＱ...）

「你可以不要理會規則呀！直接使用 -f 參數，告訴 Git 強制將你的檔案推上去，這樣你就可以順利將檔案推上去啦！不過....這也會把A團長上傳的檔案給覆蓋掉啦....如果你們兩個不會爭執就好....」

### 💡 執行程式碼：

$ git push -f
$ git push -force
-f 參數或 -force 參數都可以使用。

--

B哥聽到原來有這些方法後，心情很開心，他最後選擇了第一個方法，也才避免魔法界可能發生的腥風血雨戰爭，守護和平是當前重要的事。

補充說明 ｜git push -f 指令

此指令的好處是在於它可以無視規則，你想推就推，但也因為這樣，容易導致專案管理的難處。

因此使用這指令時要非常小心，要知道自己在做什麼。

使用時機：

整理歷史紀錄
只有自己一個人專案時可使用
啟動保護機制
--

為了魔法世界的和平，還是要好好跟其他組員溝通啦！
如果真的被蓋掉了，那就請之前前一個進度的組員，再一次將正確的進度強迫推上去就可以了！

***

* Git 和 GitHub 是兩個有關聯但不同的東西，Git 是一種版本管理的工具, 如同svn, 微軟的team foundation server。
* GitHub 則是一個網站提供免費的空間讓你擺放你程式的Source Code (原始碼)___
* 不過免費是有條件的，只要用免費的方案，Source code 就會是Open的, 大家都可以下載與觀看，如果不要Open, 那就使用付費方案吧。

***
### git clone

clone 指令會把線上的專案，「整個」複製一份到你的電腦裡，並且在你的電腦裡建立相對應的標案及目錄（包括 .git 目錄），通常這個指令只會在一開始的時候使用，clone 之後要再更新的話，通常是執行 git fetch 或 git pull 指令。

### git fetch

假設遠端節點叫做 origin，當執行 git fetch 指令的時候，Git 會比對本機與遠端（在這邊就是 origin）專案的差別，會「下載 origin 上面有但我本機目前還沒有」的內容下來，並且在本地端形成相對應的分支。

不過，fetch 指令只做下載，並不會進行合併。

### git pull

pull 指令其實做的事情跟 fetch 是一樣的，差別只在於 fetch 只有把檔案抓下來，但 pull 不只抓下來，還會順便進行合併。也就是說，本質上，git pull 其實就等於 git fetch 加上 merge 指令。

### git checkout [master] or [main] 
兩個資料夾分別下載兩個支線branch  1.master 2. main checkout內容即時改變

<img width="1000" alt="github" src="https://user-images.githubusercontent.com/70691395/193440032-32278334-bd51-4d98-912a-f860514b04f8.png">


<img width="1000" alt="螢幕擷取畫面 2022-10-02 142628" src="https://user-images.githubusercontent.com/70691395/193441103-552d50d9-78a7-4968-997f-a6843846d1b6.png">


所以我們就直接在bash底下操作了 https://progressbar.tw/posts/3

https://github.com/twtrubiks/Git-Tutorials

github基本教學 - 從無到有 https://www.youtube.com/watch?v=py3n6gF5Y00

Windows: git bash

Linux : shell bash

4. 執行Git Bash
如果想查詢自己在哪個目錄的話, 可以使用指令 pwd
列出資料夾底下所有的檔案 可以用ls

$ ls

MinGW預設是不支援中文, 所以你會看到很多XXXX開頭的檔案

C:\Users\david\OneDrive\桌面\Test1

清空文字可以下 clear

$ clear

 
進入資料夾就是 cd

比方進入桌面

$ cd  Desktop

使用git bash 進入我們建的Test123

$ cd Desktop

$ cd Test1

5. 將Test1 初始化, 變成git Repo, 也就是git 的倉庫

$ git init     
6. 將 Readme.txt 加入版本管理

$ git add Readme.txt      (指令意義: 將Readme.txt "的改變" 加入版本管理)

或是可以改下這個指令

$ git add -f --all               (指令意義: 將目前所在的資料夾裡 "所有的檔案" "的改變" 強制 加入版本管理)

這裡用"的改變" 是因為, git add 指令不完全是, 將某個檔案加入版本管理

而是看目前git的記錄 和 目標檔案的內容有沒有差異 

有的話就會加進去, 而我們因為剛初始化, 所以git 裡面沒有紀錄

因此比對的結果會是整個檔案都不在, 加入整個檔案.

$ ls     <!--資料夾底下輸入查詢指令 -->

$ ls -al   <!-- 加al 此資料夾下查包含隱藏檔 -->

$ git status查詢，查詢狀態會告訴你