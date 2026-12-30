# Flora-Alex 的主页和网页作品

网站的根 <https://flora-alex.github.io/> 是个人主页：学习、工作和做过的项目，中文英文能切，网址后面加 `#en` 直接看英文。

另外这里放的是能直接在浏览器里打开的小网页、小应用。点开就能用，不用下载，也不用注册。

## 现在有的

| | 作品 | 是什么 | 链接 |
|---|---|---|---|
| <img src="today-you-are/icon-192.png" width="48" alt=""> | **[今天你是一只猫](https://flora-alex.github.io/today-you-are/)** | 每天换一个身份的小游戏，一共七天：手机上左右滑；电脑上是一本摊开的书，用鼠标或键盘左右选 | [全部解锁试玩 (?all)](https://flora-alex.github.io/today-you-are/?all) · [源码](https://github.com/Flora-Alex/today-you-are) |

## 这个仓库怎么放

- 根上的 `index.html` 是个人主页，手写的一页，样式和脚本都在里面，不用打包。
- 一个文件夹是一个作品，对应一个网址：`today-you-are/` 就是 `https://flora-alex.github.io/today-you-are/`。
- 作品的文件夹里只有打包好的成品，由 GitHub Pages 直接发出去。想看代码、提问题，去各自的源码仓库。
- 都是纯前端的网页，没有后台服务器。进度这类数据只存在你自己的浏览器里，换个浏览器就看不到了。

要加新的作品：

1. 新建一个文件夹，名字用小写英文，几个词之间用 `-` 连，把打包好的文件放进去。
2. 在上面的表里加一行。
3. 根目录的 `.nojekyll` 是空文件，别删：有它在，GitHub Pages 会把文件原样发出去，不再加工一遍。
