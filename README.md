# Flora-Alex 的网页作品

这里放的是能直接在浏览器里打开的小网页、小应用。点开就能用，不用下载，也不用注册。

## 现在有的

| | 作品 | 是什么 | 链接 |
|---|---|---|---|
| <img src="today-you-are/icon-192.png" width="48" alt=""> | **[今天你是一只猫](https://flora-alex.github.io/today-you-are/)** | 手机上玩的小游戏：每天换一个身份，左右滑着过完一天，一共七天 | [全部解锁试玩 (?all)](https://flora-alex.github.io/today-you-are/?all) · [源码](https://github.com/Flora-Alex/today-you-are) |

## 这个仓库怎么放

- 一个文件夹是一个作品，对应一个网址：`today-you-are/` 就是 `https://flora-alex.github.io/today-you-are/`。
- 这里只有打包好的成品，由 GitHub Pages 直接发出去。想看代码、提问题，去各自的源码仓库。
- 都是纯前端的网页，没有后台服务器。进度这类数据只存在你自己的浏览器里，换个浏览器就看不到了。

要加新的作品：

1. 新建一个文件夹，名字用小写英文，几个词之间用 `-` 连，把打包好的文件放进去。
2. 在上面的表里加一行。
3. 根目录的 `.nojekyll` 是空文件，别删：有它在，GitHub Pages 会把文件原样发出去，不再加工一遍。
