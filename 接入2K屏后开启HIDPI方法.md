https://sleele.com/2018/09/27/mac接入2k屏后开启hidpi/

<!-- wp:heading {"level":1} -->
<h1>一键开启 macOS HiDPI</h1>
<!-- /wp:heading -->

<!-- wp:heading -->
<h2>说明</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p> 此脚本的目的是为中低分辨率的屏幕开启 HiDPI 选项，并且具有原生的 HiDPI 设置，不需要 RDM 软件即可在系统显示器设置中设置</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>macOS 的 DPI 机制和 Windows 下不一样，比如 1080p 的屏幕在 Windows 下有 125%、150% 这样的缩放选项，而同样的屏幕在 macOS 下，缩放选项里只是单纯的调节分辨率，这就使得在默认分辨率下字体和UI看起来很小，降低分辨率又显得模糊</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>同时，此脚本也可以通过注入修补后的 EDID 修复闪屏，或者睡眠唤醒后的闪屏问题，当然这个修复因人而异</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>开机的第二阶段 logo 总是会稍微放大，因为分辨率是仿冒的</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>设置：</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":535,"linkDestination":"custom"} -->
<figure class="wp-block-image"><a href="https://github.com/xzhih/one-key-hidpi/blob/master/img/preferences.jpg"><img src="https://i2.wp.com/sleele.com/wp-content/uploads/2019/05/preferences.jpg?fit=1024%2C766&amp;ssl=1" alt="" class="wp-image-535"/></a></figure>
<!-- /wp:image -->

<!-- wp:heading -->
<h2><a href="https://github.com/xzhih/one-key-hidpi/blob/master/README-zh.md#%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95"></a>使用方法</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>在终端输入以下命令回车即可</p>
<!-- /wp:paragraph -->

<!-- wp:preformatted -->
<pre class="wp-block-preformatted">sh -c "$(curl -fsSL https://raw.githubusercontent.com/xzhih/one-key-hidpi/master/hidpi-zh.sh)"</pre>
<!-- /wp:preformatted -->

<!-- wp:image {"id":536,"linkDestination":"custom"} -->
<figure class="wp-block-image"><a href="https://github.com/xzhih/one-key-hidpi/blob/master/img/run-zh.jpg"><img src="https://i1.wp.com/sleele.com/wp-content/uploads/2019/05/run-zh.jpg?fit=1024%2C971&amp;ssl=1" alt="" class="wp-image-536"/></a></figure>
<!-- /wp:image -->

<!-- wp:heading -->
<h2><a href="https://github.com/xzhih/one-key-hidpi/blob/master/README-zh.md#%E6%81%A2%E5%A4%8D"></a>恢复</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>如果使用此脚本后，开机无法进入系统，请到恢复模式中或使用 clover&nbsp;<code>-x</code>&nbsp;安全模式进入系统 ，使用终端删除&nbsp;<code>/System/Library/Displays/Contents/Resources/Overrides</code>&nbsp;下删除显示器 VendorID 对应的文件夹，并把 backup 文件夹中的备份复制出来。</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>具体命令如下：</p>
<!-- /wp:paragraph -->

<!-- wp:preformatted -->
<pre class="wp-block-preformatted">$ cd /Volumes/你的系统盘/System/Library/Displays/Contents/Resources/Overrides<br>
$ VendorID=$(ioreg -l | grep "DisplayVendorID" | awk '{print $8}')<br>
$ Vid=$(echo "obase=16;$VendorID" | bc | tr 'A-Z' 'a-z')<br>
$ rm -rf ./DisplayVendorID-$Vid<br>
$ cp -r ./backup/* ./</pre>
<!-- /wp:preformatted -->