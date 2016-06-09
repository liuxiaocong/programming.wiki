android youtube sdk应该是我用过所有sdk中最多坑的了，包括出错提示错误，不允许overlay，fragment跳转如何处理等等，折腾了一周终于把大部分问题解决，实现了自定义control bar，大小缩放，fragment切换等，在此记录一下，希望大家少走弯路，先看看最终实现的效果:
<br /><br />
<img src="https://github.com/liuxiaocong/programming/blob/master/2.1.png" width="450"/>
<img src="https://github.com/liuxiaocong/programming/blob/master/2.2.png" width="450"/>
<img src="https://github.com/liuxiaocong/programming/blob/master/2.3.png" width="450"/>

#####android中播放youtube视频有三种方法：
1 sdk播放，根据官方教程：https://developers.google.com/youtube/android/player/ ， 会遇到unauthorized overlay问题，即不能有任何view覆盖在youtube视频上，否则视频会暂停，在后面有详细的解决方案。

2 浏览器播放，由于android自带的webview无法支持视频自动播放（需要人为点击），而且存在一些兼容问题，需要额外加载chrome core库，一下子导致apk大小上升20m，带来的好处是兼容性好，没有unauthorized overlay问题，也很少各种奇葩问题。

3 用其他播放器播放，跳过youtube sdk，需要实现从youtube抓取实际视频地址的功能，例如这个地址“https://r3---sn-htgx20capj-npol.googlevideo.com/videoplayback?key=yt6&sver=3&pcm2cms=yes&upn=QBU5meXNZhM&source=youtube&expire=1464018037&lmt=1458219489713083&ipbits=0&ratebypass=yes&mime=video%2Fmp4&requiressl=yes&id=o-ALV3E9Otpa6vIYEpokACBti4VzcvNRLPaIg9FUYHL6rn&sparams=dur%2Cid%2Cinitcwndbps%2Cip%2Cipbits%2Citag%2Clmt%2Cmime%2Cmm%2Cmn%2Cms%2Cmv%2Cpcm2cms%2Cpl%2Cratebypass%2Crequiressl%2Csource%2Cupn%2Cexpire&fexp=9405960%2C9408215%2C9412858%2C9416126%2C9416891%2C9422526%2C9422596%2C9428398%2C9429854%2C9431012%2C9433096%2C9433386%2C9433651%2C9433946%2C9434499%2C9435849%2C9435876%2C9436019%2C9436915%2C9437158&ms=au&itag=18&initcwndbps=4113750&dur=235.218&mv=m&mt=1463996262&pl=24&mn=sn-htgx20capj-npol&mm=31&ip=101.100.176.125&signature=B68DE1402BA136DF40618797CA78617750431058.756632D2EB499C2B2AEBD325AAA05E5D2869B5F8”网上有很多开源库做这个，可以自己找找，可以避免遇到youtube sdk的各种奇葩问题，坏处是体验受到影响，速度肯定没有官方的好，而且有可能某些视频不能播放。

如果不在意那20m，用第二种方法比较好，我自己项目的是用第一种方法实现的，下面来说说遇到的坑和解决方法：

######1 调试时正常，编译出来无法用：
这时候需要设置你的proguard，因为youtube sdk是反向寻找youtube app里面一些类来实现播放，具体proguard代码为：
~~~~
-keep class com.google.android.youtube.** { *; }
-keep class com.google.api.** { *; }
-keepattributes *Annotation* # Needed by google-api-client
-keepattributes Signature # Needed by google-api-client
-keepattributes EnclosingMethod
~~~~

######2 官方fragment demo在6.0手机下无法使用：
需要把以下fragment加载代码
~~~~
<fragment
      android:name="com.google.android.youtube.player.YouTubePlayerFragment"
      android:id="@+id/youtube_fragment"
      android:layout_width="match_parent"
      android:layout_height="wrap_content"/>
~~~~
换成
~~~~
mYouTubePlayerFragment = new YouTubePlayerFragment();
getFragmentManager().beginTransaction()
                .replace(R.id.youtube_player_fragment_container, mYouTubePlayerFragment)
                .commit();
~~~~

######3 多个fragment下有youtube视频，后加载的黑屏：
每次fragment不可见时，需要从activity remove掉，之后再重新加载回来，同时重新initialize一下youtube播放器
~~~~
if(mGuestVideoPlayContainer.getVisibility() == View.VISIBLE) {
     try {
         getFragmentManager().beginTransaction()
               .remove(mFragmentGoLiveYoutubePlay)
               .commit();
          } catch (Exception e) {
            }
      mGuestVideoPlayContainer.setVisibility(View.GONE);
}
顺便说一声， mYouTubePlayerFragment.initialize(key,...)传递的key没有什么意义，不要为空就行了。
~~~~

######4 照个官方教程弄，最后search功能无法使用
这是一个大坑，虽然是android sdk去调用，但是key需要用browser的key：
<br />
<img src="https://github.com/liuxiaocong/programming/blob/master/2.4.png" width="600"/>
<br />
用下面android的是不行的

######5 CHROMELESS model下隐藏progress bar
需要自己在onBuffering时进行progress bar的隐藏，先通过ViewGroup ytView = (ViewGroup) mYouTubePlayerFragment.getView();取得fragment的根节点，然后遍历寻取progressBar进行隐藏：
~~~~
 private ProgressBar findProgressBar(View view) {
        if (view instanceof ProgressBar) {
            return (ProgressBar) view;
        } else if (view instanceof ViewGroup) {
            ViewGroup viewGroup = (ViewGroup) view;
            for (int i = 0; i < viewGroup.getChildCount(); i++) {
                ProgressBar res = findProgressBar(viewGroup.getChildAt(i));
                if (res != null) return res;
            }
        }
        return null;
    }
 @Override
        public void onBuffering(boolean b) {
            ViewGroup ytView = (ViewGroup) mYouTubePlayerFragment.getView();
            ProgressBar progressBar;
            try {
                ViewGroup child1 = (ViewGroup) ytView.getChildAt(0);
                ViewGroup child2 = (ViewGroup) child1.getChildAt(3);
                progressBar = (ProgressBar) child2.getChildAt(2);
            } catch (Throwable t) {
                progressBar = findProgressBar(ytView);
            }

            int visibility = b ? View.VISIBLE : View.INVISIBLE;
            if (progressBar != null) {
                progressBar.setVisibility(visibility);
            }
        }
~~~~
######6 最后说下unauthorized overlay的问题，也是大家最常遇到和想解决的