## GitHub 使用最短路径.  

1. 极简思路    
	* 上传 `本地库` 改动到 `集体库`.    
        * 下拽 `集体库` 合并到 `本地库`.      
		
2. 实操.  
	* 在 GitHub 建立 `集体库`.    
	* 和本地连通.    
	* 改动本地库 `代码 or 文档` 并上传.    

## 开始!      

#### 1. 在 GitHub 建立集体库.    
1. 打开 [GitHub][1],  并注册账号.     
2. 点击绿色按钮 `New repository`, 在 GitHub 上新建 `集体库`.    
3. 选择 `public`, 并且勾选上 `Initialize this repository with a README`, 这样会新建一个 README.md  文件, 用来让你描述这个项目的目的. → 然后 `Create repository` 就完成了在 GitHub 上建立实体库.     

> 到这一步, 每个人可以把你的库 fork 走, 相当于把你的库 copy 了一份到自己的 GitHub 中. 他们可以选择基于你的库做一些新的东西, or 更改一些你的 bug, 通过 pull request 的方式帮你 debug.    

#### 2. 和本地连通.  
在 GitHub 建立了库之后, 你会发现, 你的库里已经有了一个 README.md 文件, 但是不用管它. 让他摆在那里就好. 问题是, 你怎么把 GitHub  的东西弄到你的本地呢?    

看一下页面右方, 有一个绿色的按钮: `Clone and download`. 点击那个按钮, 你就会发现, 出现了一个下拉框. 我们有三种方法把这个库下载到本地.     

1. 点 Open in Desktop.     
> 这是一个可视化操作平台, 不详细讲了.    

2. 点击 Download ZIP.    
> 这是一个非常麻烦且复杂的路径. 不建议用这么浪费时间的方式, 于是跳过.     

3. 复制那个网址.   
> 网址的右边有个小按钮, 点击一下, 就已经复制了网址了.   

现在, 打开 windows or Mac  的终端, 输入: `git clone [网址]`. 比如, 我的 **4kGarden 库的网址是**: git@github.com:YixuanFranco/4Kgarden.git  

那我就在终端里, 输入: `git clone git@github.com:YixuanFranco/4Kgarden.git`, 刚刚 GitHub 里的库就成功的下载到本地了.   

#### P.S: 一点点终端知识...
**但是这个库到底下载到哪里去了? 这个需要你有一点点终端基础.   **  
1. 当你打开终端的时候, 无论是 windows 还是 linux, 你都可以输入 `pwd`, 来看看你当前所处的路径. 比如, 我的结果是:  
> /Users/Yixuan

2. 那么, 想看看 `Yixuan` 这个文件夹底下都有什么文件 or 文件夹, 我只需要输入 `ls`, 那么, `Yixuan` 底下有什么文件和文件夹就都会显示出来(除了隐藏文件)
> ls

3. 比如, 我想要进入 `桌面`, 我应该怎么办呢? 输入: `cd Desktop` 就可以了.  
> cd Desktop

4. 好, 我再次看看自己在哪个路径里, 用我们上面学到过了 `pwd`, 得到的答案是:   
> /Users/Yixuan/Desktop

5. 所以, 在终端中进入你想要进入的文件夹, 再把 GitHub 上的库用代码下载下来就可以了.  

#### 3. 改动本地库 `代码 or 文档` 并上传.    
到这里就容易啦! 当你改动了本地文件后…一共敲这么几个代码, 就可以把它推送到 GitHub 上了.   
1. git add -A   
2. git commit -m “ 描述一下你到底改了什么”  
3. git push   

简单的说, 大部分时间, 你需要的就是这三行代码.   

但是! 如果你的小伙伴, 已经把你们的 `集体库` 改动了…你就得先用 `git pull` 把他的改动下载下来, 本地 合并 or 改动一下再 push 到 GitHub 上.   

学习需要时间, 如果你的 Git  新手, 先跑通本地和 GitHub  的通道, 再去学习详细的版本管理, 就会容易很多了. 现在学太多也没什么意义.   



[1]:	https://github.com/