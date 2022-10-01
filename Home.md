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
# 上傳到網站
* git remote add origin https://github.com/test/XXX.git  (把xx.git網址加入設定為 origin 變數名 )
* git remote (會列出所有已加入的 目前只加入 origin)

當你將本機端的 Git 加入到遠端的 repository 像是 GitHub …等，
若之後你又另外建立新的的 repository 或是要將它搬移至其他遠端數據庫
例如 GitLab。此時要刪除原本的 remote origin 該怎麼做？

解決方法
1 . Change the URI (URL) for a remote Git repository

第一個方法直接用指令修改 remote 遠端數據庫的位置(URL)
git remote set-url origin git://new.url.here

2 . Delete remove origin
第二個方法是使用指令刪除舊有的 remote
To remove a remote:

git remote remove origin


* git push -u origin master (-u 是把後面的字串設定為預設值 git push -u  遠端 (origin) 本地端(master)第一次使用 設定預設值
* git push (前一步驟已透過 -u 設定= 預設origin master,所以後面可以省去) 第二次以後下載用

***

git pull 指令就是由 git fetch (當push 後資料夾存在時pull更新資料用)將檔案從遠端抓取下來，並使用 git fetch 指令將最新進度加到當前的分支。

因此我們可以記得：

👉 git pull = git fetch + git fetch 

總結｜Pull 指令是去上限抓東西下來(Fetch)，並更新本機的進度（Merge）

> Git 和 GitHub 是兩個有關聯但不同的東西，Git 是一種版本管理的工具, 如同svn, 微軟的team foundation server。
> GitHub 則是一個網站提供免費的空間讓你擺放你程式的Source Code (原始碼)___
> 不過免費是有條件的，只要用免費的方案，Source code 就會是Open的, 大家都可以下載與觀看，如果不要Open, 那就使用付費方案吧。

***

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