#2016Spring 協同產品設計實習 (Introduction to Collaborative Product Design and Practices)

1. 以協同方式完成 http://chiamingyen.github.io/kmolab/blog/xie-tong-chan-pin-she-ji-shi-xi-de-wang-ji-2d-xie-tong-hui-tu.html 後, 將各組 OpenShift 對應連結回報到 http://2015fallhw.github.io/cdw2/ gh-pages 頁面

2. http://2015fallhw.github.io/cdw2/ gh-pages 頁面中必須包含:

    各組對應的 Task1 繪圖在各組 OpenShift 程式上的連結

    各組與 Task1 對應的 OnShape 3D 零組件繪圖 https://cmsimply-cadlab.rhcloud.com/images/Roller_Chain.png

參考資料:
https://cmsimply-cadlab.rhcloud.com/get_page?heading=2016springCD

基本的任務與流程:

1. 確定所有組員都能將任務執行結果回報到 2015fallhw/cdw2 的  gh-pages 分支

cdw2 repo gh-pages

repo fork & pull request (forward & reverse)

git checkout -b scrum-2-gh-pages gh-pages

git pull https://github.com/scrum-2/cdw2.git gh-pages

gh-pages -> two buttons (disqus)


2. 確定所有組員在各自的 home/.ssh 目錄中都有對應的 id_rsa private key, 而且能將 2015fallhw/cdw2/ 的 master 分支, 提交推送到各組的 Openshift 應用程式

openshift python3 application <- settings

home/.ssh/id_rsa  <- puttygen, pageant, filezilla (python.log)

3. 確定所有組員都能夠各自或協同完成零件繪圖 (2d 位於 Github 與 OpenShift, 3d 零組件位於 Onshape.


