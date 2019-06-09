https://sleele.com/2018/10/31/用fbpatcher驱动uhd630/

<!-- wp:heading -->
<h2>前文</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>本文是针对有一定黑苹果基础的用户，教程不会太细，没有探索精神和折腾能力的请绕道</p>
<!-- /wp:paragraph -->

<!-- wp:heading -->
<h2>下载FBPatcher</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>首先是FBPatcher的下载地址：<a href="https://www.insanelymac.com/forum/topic/335018-intel-fb-patcher-v157/">https://www.insanelymac.com/forum/topic/335018-intel-fb-patcher-v157/</a></p>
<!-- /wp:paragraph -->

<!-- wp:heading -->
<h2>FBPatcher设置</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>打开FBPatcher，按照如下顺序设置</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":500} -->
<figure class="wp-block-image"><img src="https://sleele.com/wp-content/uploads/2019/05/6fd309c7ly1fwrm1umjbpj20m00t4n1l-1.jpg" alt="" class="wp-image-500"/><figcaption>值设置和图片红框处一致</figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":501} -->
<figure class="wp-block-image"><img src="https://sleele.com/wp-content/uploads/2019/05/6fd309c7ly1fwrm1cxb16j20m00t4tex-1.jpg" alt="" class="wp-image-501"/><figcaption>我勾选了什么就勾选什么，最后再点击generate path</figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":502} -->
<figure class="wp-block-image"><img src="https://sleele.com/wp-content/uploads/2019/05/6fd309c7ly1fwrm1gqzhqj20p407yn47-1.jpg" alt="" class="wp-image-502"/><figcaption>导出</figcaption></figure>
<!-- /wp:image -->

<!-- wp:heading -->
<h2>Clover Configurator设置</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>这俩页和我设置一样，然后进行接下来操作</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Boot Args添加引导参数：</p>
<!-- /wp:paragraph -->

<!-- wp:code -->
<pre class="wp-block-code"><code>igfxcflbklt=force</code></pre>
<!-- /wp:code -->

<!-- wp:image {"id":503} -->
<figure class="wp-block-image"><img src="https://i1.wp.com/sleele.com/wp-content/uploads/2019/05/6fd309c7ly1fwsr7f1752j21kw0vqwq7-1.jpg?fit=1024%2C571&amp;ssl=1" alt="" class="wp-image-503"/><figcaption>按图中填写igfxcflbklt=force</figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":504} -->
<figure class="wp-block-image"><img src="https://i2.wp.com/sleele.com/wp-content/uploads/2019/05/6fd309c7ly1fwrma1icdej21kw0vqtoo.jpg?fit=1024%2C571&amp;ssl=1" alt="" class="wp-image-504"/><figcaption>这一页和我设置一样，然后进行接下来操作</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>用Clover Configurator打开导出的config.plist文件，把红框出所有的内容复制到自己EFI中的config.plist，也勾选的和我图片中的一致</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":505} -->
<figure class="wp-block-image"><img src="https://i1.wp.com/sleele.com/wp-content/uploads/2019/05/6fd309c7ly1fwrmcip6ywj21kw0vq4hs.jpg?fit=1024%2C571&amp;ssl=1" alt="" class="wp-image-505"/><figcaption>把红框出所有的内容复制到自己EFI中的config.plist内</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>最后再上图右边红框处Devices/Properties添加：</p>
<!-- /wp:paragraph -->

<!-- wp:code -->
<pre class="wp-block-code"><code>enable-cfl-backlight-fix参数设置为01000000</code></pre>
<!-- /wp:code -->

<!-- wp:heading -->
<h2>最后保存重启即可</h2>
<!-- /wp:heading -->

<!-- wp:image {"id":506} -->
<figure class="wp-block-image"><img src="https://sleele.com/wp-content/uploads/2019/05/6fd309c7ly1fwrmepfuvuj20m00t4aef.jpg" alt="" class="wp-image-506"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>重启后打开FBPatcher，如果和上图一致说明驱动成功，教程--完</p>
<!-- /wp:paragraph -->