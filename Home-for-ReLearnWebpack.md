<p>今天 webpack HMR 原型终于配出来了（老子终于也有资格说 XXXX 是个好东西了）</p>
<p>这里留点备注，既可以方便自己回顾，也可以替有缘人指点一下迷津（也许可去做一个从零开始学 webpack 的系列小教程）</p>
<p>学 webpack，有很重要的几点需要首先理解清楚</p>
<p>在部署项目的时候，一般在服务器上让部署者直接执行 webpack（或 gulp build, npm run build），生成我们的目标 bundle</p>
<p>但是在本地进行开发的时候，不可能改了一两行代码就执行一次编译与生成 bundle，尤其对于具备一定规模的正式项目，不用多解释</p>
<p>于是，开发环境（也就是能够在修改一两行代码后很自动化、快速地对应到目标文件，甚至做到 HMR）的合理部署显得非常重要</p>
<p>主要还是得安利 webpack-dev-server</p>

<p>这里不讲最最基本的几个<code>loader</code>，也不讲 webpack 能够通过<code>entry</code>指定去打包文件</p>
<p>先不提 react-hot-loader</p>

<p>（之前主要也是不理解，踩坑踩得要死要活）</p>
<p>在大概是看到官方文档前，一直并不晓得 webpack-dev-server 运行时内容不会真的编译到 dist</p>
<p>这同样意味着，运行时，它也不会读取 dist 下内容（可通过<code>contentBase</code>指定目标dir）</p>
<p>因为为了达到快速编译的目的，它原理是将编译的内容都暂存在内存当中</p>

<p>webpack-dev-server 搞清楚，配清楚了，react-hot-loader 只不过就是加个依赖、加个 loader 的事情</p>
