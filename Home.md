Welcome to the chatgpt-plus wiki!
# wiki简介
本wiki的全部内容旨在教会一个完全的新手村小白（连梯子都没见过）变成学会使用chatgpt 3.5，进而进阶到会充值token以及gpt4的新手村进阶高手。
对于一个新手村小白来说，我们每天都在各种碎片化的短视频，文章甚至各种美其名曰教你玩转gpt的课程中见到各种关于chatgpt的神话，但当我们真正想要去学会使用这么一个工具的时候却苦恼于几乎大多数碎片化的“教程”都在教我们用一些第三方基于chatgpt的api开发出来的小项目，而不是真的在使用gpt。
如果你也有这样类似是烦恼，或者你是一个已经注册并且享受了gpt 3.5福利的新手村小高手，但却苦于不知道如何充值token或者gpt 4来支持自己的开发，那你们就找对地方了，这个wiki值得你好好看一下。
内容：chatgpt理论上和我们日常使用的各个软件或者游戏一样，你只要知道如何能访问ta的官网，知道如何注册，知道哪些操作需要花钱，知道需要如何充值，知道如何高质量玩转gpt，就能称得上会用gpt，称得上新手村的高手了
所以我们的内容分为：①科学访问官网  ②如何注册/拥有一个chatgpt账号 ③哪些操作是花费token的 ④如何充值/定义gpt plus

## step 1:科学访问官网
我是一个新手村的小白，别人都明摆着告诉我了chatgpt的官网就是https://openai.com/，我也打不开QAQ
很明显你缺少能爬进去人家openai后庭院的梯子，没梯子你还想看后庭花？？？想得美
关于梯子呢，我只简单的教两个通用的中转站分别给Windows玩家和mac/ios 玩家
###  Windows的梯子---clash for Windows
Windows玩家基本上只需要一个可以订阅vpn节点的窗口或者说中转站就可以让你的电脑连接上代理，代理节点帮助你去看到外面的新鲜空气。这个中转站叫做clash for windows，配置clash for Windows的教程开始之前，先解释一下中转站的原理（直接跳过也不影响使用）：现在的问题是你手中的pc链接不了外网的练接，假设我就叫做代理，巧了我的电脑可以看外网，那你是不是可以叫我把你想看的内容发给你。你可以把clash理解为连接你的pc和我（代理）的pc的中转站，有了这个中转站，你想看的内容在你的pc上运行的时候实际上是我代理把我设备上范问得到的内容通过这个中转站“发送”到你的pc，呈现出来，这样你就能看到了。既然这样，在代理上访问网站的过程需要网络服务费，代理“发送”给你的过程也需要服务费，所以你需要付费订阅一个节点（代理）来弥补他这部分网络服务费。（这个解释过程只是为了让小白形象理解一下，和计算机网络的结构不对应一致）
详细教程：
①下载clash for windows
Ⅰ下载地址：clash的GitHub仓库：[clash GitHub仓库](https://github.com/Fndroid/clash_for_windows_pkg/releases)
进入仓库后找到对应自己电脑版本的文件下载，可以看到下述文件
![image](https://user-images.githubusercontent.com/121808973/234341599-bfe2b3f4-0891-4e16-88eb-c47945e6f110.png)
找到我圈起来的.exe结尾的最新版本下载，下载完按照即可。
Ⅱ配置clash
第一步：先对clash的基础设置进行配置
![image](https://user-images.githubusercontent.com/121808973/234342458-3d41f66e-1c48-4179-b624-4ed56f4fad94.png)

主要是在基础配置这里，首先点左边功能栏的第一个板块是主页，然后第二步打开局域网设置（方便后面的高级玩法），第三步打开系统代理开关。（我图示的是汉化版的界面和你们下载的原生版的界面是对应的）
Ⅲ导入节点--连接--爬入openai的后庭院
1，在导入节点之前需要先去找到合适的vpn代理提供商，订阅他们的节点，然后导入clash就可以连接到国外的节点了。
为了给真正的小白做示范，我这里找了一个廉价的vpn作为示范：[示范的vpn链接](https://mxwljsq.xyz/auth/register?code=edcz)
在找到的vpn中购买完节点套餐之后找到每一个vpn都会有的快捷导入节点的快捷键栏，such as QWQ：
![image](https://user-images.githubusercontent.com/121808973/234344430-d816b65e-5b3a-465e-85b2-619cf699a991.png)
之后你的粘贴板就会有一大段url链接
2，导入到clash
打开clash选择配置这一栏：
![image](https://user-images.githubusercontent.com/121808973/234344820-b0a01657-a2d3-4d27-b160-793ee7e21ddf.png)
在配置栏最上面输入粘贴板的url，之后点下载，紧接着你就能看到和我一样多了一个文件夹，双击让绿色的状态光标停在这个文件前面
![image](https://user-images.githubusercontent.com/121808973/234345255-bc321595-132d-41d9-88bd-0030f1a90e3a.png)
3，链接代理
![image](https://user-images.githubusercontent.com/121808973/234345463-4a345b2a-880e-417d-bdd9-471fd428dcc1.png)
①选择左边功能栏的代理栏，然后选择右上角的全局（global），接着在下面的节点列表选择非亚洲节点！！！！注意，要正常使用chatgpt一定要选择非亚洲节点！！！


完成以上操作，作为一名Windows新手村的小白你就获得了第一个装备---梯子，接着就可以来爬进人家openai的后庭院了QWQ!!!

### MAC/IOS玩家看here---梯子

