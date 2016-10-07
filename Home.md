
Tinker初入门总结
1、配置gradle
1）gradle 配置分为APP build.gradle 和项目中的build.gradle 
2）App中的build.gradle 把demo中的gradle配置全部拷贝进来，主要修改的地方就是历史对比APK路径和名称。
ext {
    //for some reason, you may want to ignore tinkerBuild, such as instant run debug build?
    tinkerEnabled = true
    //you should bak the following files
    //old apk file to build patch apk
    tinkerOldApkPath = "${bakPath}/a.apk"
    //proguard mapping file to build patch apk
    tinkerApplyMappingPath = "${bakPath}/a-mapping.txt"
    //resource R.txt to build patch apk, must input if there is resource changed
    tinkerApplyResourcePath = "${bakPath}/a.txt"
}
3）项目中的build.gradle 
classpath ('com.tencent.tinker:tinker-patch-gradle-plugin:1.6.2')

4）App中的build.gradle 涉及的引入包是：
compile('com.tencent.tinker:tinker-android-lib:1.6.2')
compile 'com.android.support:multidex:1.0.0'

5）我们在配置完成gradle 以后有时候会报“tinkerId is not set!!!”这样的错误，这是因为“String gitRev = 'git rev-parse --short HEAD'.execute().text.trim()”这一句的原因造成的，没有配置git导致的，从网上查到的资料写死，直接返回自定义的编码；而我的解决方案就是配置git，直接把该项目上传到github上去，就完成了。
6）有时候还经常忘记改APP中的build.gradle APPID

7）编译最好直接用gradle 编译

2、配置SO文件
1）配置SO文件，就是把demo中的libs中的armeabi文件夹中的so文件拷贝到项目中的libs\armeabi文件夹下，
2）如果在项目中存在jniLibs，需要把整个armeabi文件夹中的SO文件全部拷贝到libs中去
以前可能项目是通过jnilibs加装SO文件，但是现在是通过libs加装
3、配置Application
在tinker的demo中，没有application ，是动态生成的，主要原因是为了防止被反编译后，浏览查看；
但是，有时候项目中需要在application 中预加载一下配置，比如imageloader 的配置。
Tinker也提供了自定义的application 配置：

1）其中，红色边框的是我们需要修改成自己的包名路径
2）在AndroidManifest.xml中配置自己的Application
3）为了让Application生效，还需要注释SampleApplicationLike中的代码

3）预加载代码可以在下边的方法中执行和获取Application对象




4、包的配置
在创建demo和引入实际项目中，在腾讯提供的tinker中的demo的包都是有用的，我全部引入进来。



5、打包命令

a)gradle clean
b)gradle assembleRelease
c)gradle tinkerPatchRelease


6、总结：在自己创建demo中，如果直接通过androidStudio打包，或者执行tinkerPatchRelease任务，是无法生成补丁包的，最好是通过gradle 命令来生成，具体配置可以参考：腾讯提供的配置文档：https://github.com/Tencent/tinker/wiki

