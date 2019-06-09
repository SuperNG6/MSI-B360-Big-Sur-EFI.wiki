https://sleele.com/2019/01/30/time-machine/

<!-- wp:image {"id":327} -->
<figure class="wp-block-image"><img src="https://sleele.com/wp-content/uploads/2019/01/image-18.png" alt="" class="wp-image-327"/></figure>
<!-- /wp:image -->

<!-- wp:heading -->
<h2>前言</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>昨天晚上总算解决了每次Time Machine备份都很大的这个问题，导致我的硬盘总是无法休眠并导致路由器长期满载</p>
<!-- /wp:paragraph -->

<!-- wp:heading -->
<h2>解决办法</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>一位大神开发了个工具可以查看Time Machine每次备份的文件，并展示对比</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>工具地址：<a href="https://github.com/nlfiedler/timedog">https://github.com/nlfiedler/timedog</a><br></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>下载后在terminal中进入工具目录</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p></p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":323} -->
<figure class="wp-block-image"><img src="https://i1.wp.com/sleele.com/wp-content/uploads/2019/01/image-14.png?fit=1024%2C32" alt="" class="wp-image-323"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>  运行命令</p>
<!-- /wp:paragraph -->

<!-- wp:syntaxhighlighter/code {"language":"bash"} -->
<pre class="wp-block-syntaxhighlighter-code">./timedog -d 5 -l</pre>
<!-- /wp:syntaxhighlighter/code -->

<!-- wp:paragraph -->
<p>等待一段时间后会出现对比结果和被备份的文件地址，手动排查即可</p>
<!-- /wp:paragraph -->

<!-- wp:quote -->
<blockquote class="wp-block-quote"><p>比方说我的是因为Aria2 log的问题（这个log不停更新，每次Time Machine都会备份一次，导致每次备份都会特别大，我的备份频率是每小时备份一次）</p></blockquote>
<!-- /wp:quote -->

<!-- wp:image -->
<figure class="wp-block-image"><img src="https://wx4.sinaimg.cn/mw690/6fd309c7ly1fznqvf96g9j2152018aba.jpg" alt=""/><figcaption><br></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":325} -->
<figure class="wp-block-image"><img src="https://i0.wp.com/sleele.com/wp-content/uploads/2019/01/image-16.png?fit=1024%2C416" alt="" class="wp-image-325"/><figcaption>显示结果大概是这样子的</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>另外很多朋友每次备份很大的原因很可能是虚拟机文件，可以在Time Machine中排出虚拟机文件所在的文件夹</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":324} -->
<figure class="wp-block-image"><img src="https://sleele.com/wp-content/uploads/2019/01/image-15.png" alt="" class="wp-image-324"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p></p>
<!-- /wp:paragraph -->