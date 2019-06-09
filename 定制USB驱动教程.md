https://sleele.com/2019/06/07/使用hackintool定制黑苹果usb驱动/


<!-- wp:heading -->
<h2>前言</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>昨晚研究了一下，花了半小时定制了UBS驱动，总的来说，在目前的系统10.14.5下，还是非常简单的，由于macOS升级后可能会导致USB失效，所以，在即将到来的新版macOS，定制USB迫在眉睫</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>之所以要现在定制USB，是因为，目前在10.14.5下，去除USB端口数量补丁还有效，不需要复杂的操作即可轻松定制，如果后续更新，去除USB端口数量补丁失效时再定制，那就非常麻烦了</p>
<!-- /wp:paragraph -->

<!-- wp:heading -->
<h2>准备工作</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>需要这两个APP，本文不是新手教程，需要一定的黑苹果基础</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Hackintool.app</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Clover Configurator.app</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>打开去除USB端口数量补丁</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":617} -->
<figure class="wp-block-image"><img src="https://i2.wp.com/sleele.com/wp-content/uploads/2019/06/image-4.png?fit=1024%2C560&amp;ssl=1" alt="" class="wp-image-617"/></figure>
<!-- /wp:image -->

<!-- wp:syntaxhighlighter/code -->
<pre class="wp-block-syntaxhighlighter-code">Comment: USB port limit patch #1 10.14.x modify by DalianSky(credit ydeng)
Name: com.apple.iokit.IOUSBHostFamily
Find: 83FB0F0F
Replace: 83FB3F0F
MatchOS: 10.14.x

Comment: USB port limit patch #2 10.14.x modify by DalianSky(credit PMHeart)
Name: com.apple.iokit.IOUSBHostFamily
Find: 83E30FD3
Replace: 83E33FD3
MatchOS: 10.14.x

Comment: USB Port limit patch #3 10.14.x modify by DalianSky(credits PMheart)
Name: com.apple.driver.usb.AppleUSBXHCI
Find: 83FB0F0F
Replace: 83FB3F0F
MatchOS: 10.14.x

Comment: USB Port limit patch #4 10.14.x modify by DalianSky(credits PMheart)
Name: com.apple.driver.usb.AppleUSBXHCI
Find: 83FF0F0F
Replace: 83FF3F0F
MatchOS: 10.14.x</pre>
<!-- /wp:syntaxhighlighter/code -->

<!-- wp:paragraph -->
<p>重启，USB能够正常使用后，准备开始定制USB</p>
<!-- /wp:paragraph -->

<!-- wp:heading -->
<h2>定制USB</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>打开Hackintool.app</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":618} -->
<figure class="wp-block-image"><img src="https://i1.wp.com/sleele.com/wp-content/uploads/2019/06/image-5.png?fit=1024%2C747&amp;ssl=1" alt="" class="wp-image-618"/></figure>
<!-- /wp:image -->

<!-- wp:image {"id":620} -->
<figure class="wp-block-image"><img src="https://i2.wp.com/sleele.com/wp-content/uploads/2019/06/image-7.png?fit=1024%2C315&amp;ssl=1" alt="" class="wp-image-620"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>我的是已经定制完的，没有定制的话，会有很多条，打开文本编辑器，和USB3.0优盘，2.0优盘（如果没有2.0的优盘，就拿鼠标键盘来吧）插入USB上，插入后会变成绿色，记录下来，每插一个USB口就记录一次，直到所有的USB都插入过并记录下来</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>注意：macOS系统的USB端口数量为15个，所以我们要保证USB端口数量要在15个及以内，USB3.0要占用两个端口，操作时，UBS3端口要拿一个USB3设备插入一次，一个2.0设备插入一次，记录下来。不过如果所有的USB端口都设置为3.0，会不够用，这时就需要取舍了，我是机箱前面板为USB3.0，后置全部2.0</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>这是我的，你们可以参照这个格式来记录</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":619} -->
<figure class="wp-block-image"><img src="https://i2.wp.com/sleele.com/wp-content/uploads/2019/06/image-6.png?fit=1024%2C849&amp;ssl=1" alt="" class="wp-image-619"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>内置USB，比如蓝牙占用的USB端口，要设置为internal，typc要正反插（插完后转180度再插入，看端口是否变换，没变化就是TypeC+Sw，有变化的就是TypeC</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>之后删除没有没有被记录下来的端口，注意不要保留的数量不要超过15个，用不上的USB或者对速度没要求，比如鼠标键盘打印机就设置为2.0吧</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":621} -->
<figure class="wp-block-image"><img src="https://i1.wp.com/sleele.com/wp-content/uploads/2019/06/image-8.png?fit=1024%2C747&amp;ssl=1" alt="" class="wp-image-621"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>多检查检查，确保需要的USB都被记录了，没有问题后就可以导出了</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":622} -->
<figure class="wp-block-image"><img src="https://i2.wp.com/sleele.com/wp-content/uploads/2019/06/image-9.png?fit=1024%2C747&amp;ssl=1" alt="" class="wp-image-622"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>会生产4个文件，不过我们只需要用到其中的三个，把这三个文件放入EFI分区的EFI/CLOVER/ACPI/patched 中</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":623} -->
<figure class="wp-block-image"><img src="https://sleele.com/wp-content/uploads/2019/06/image-10.png" alt="" class="wp-image-623"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>之后禁用去除USB端口数量补丁，重启电脑</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":624} -->
<figure class="wp-block-image"><img src="https://i0.wp.com/sleele.com/wp-content/uploads/2019/06/image-11.png?fit=1024%2C560&amp;ssl=1" alt="" class="wp-image-624"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>至此USB定制教程结束，全程不会超过20分钟吧，实操起来开始很简单的</p>
<!-- /wp:paragraph -->

<!-- wp:heading -->
<h2>QA</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Q：为什么不用USBPorts.kext</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>A：USBPorts.kext很有可能在系统更新后失效，还是SSDT更加靠谱，基本是升级无忧</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Q：如果我后序要更改端口类型怎么做</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>A：简单的改变类型，比如USB3改成internal，不需要从头做，直接更改即可</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>如果改的多的话，打开去除USB端口数量补丁从头再来吧</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Q：定制USB有什么好处么</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>A：最大的好处就是可以让睡眠唤醒都正常，不用担心系统升级，如果你遇到了睡眠唤醒异常，失效，不妨定制一下USB</p>
<!-- /wp:paragraph -->