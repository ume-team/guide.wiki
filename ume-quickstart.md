一 开发PC机环境需求如下，开发前请确认本地机器上的如下软件及版本。<br>
 1.开发IDE工具：Eclipse 4.6 或以上版本 <br>
 2.Oracle JDK 1.7 或以上版本 <br>
 3.Apache Maven 3.3.9 或以上版本 <br>

二 在Eclipse中配置Maven集成环境
 1.Maven集成设置
   从Eclipse的菜单选择[Winfow] >[Perferences]>[Maven]>[Insrallations] 点击窗口右侧的[Add...]按钮，<br>
   在弹出窗口中用[Directory...]选择Maven的的安装路径， 例如“C:\Program Files\apache-maven-3.3.9”，<br>
   点击[OK] 在返回的[Perferences]>[Maven]>[Insrallations]窗口中将刚刚追加的Maven项目选中<br>
  （注意不要选择Eclipse自带的EMBEDMBEDDED项目），点击[OK]<br>
   接下来进入Eclipse的菜单选择[Perferences]>[Maven]>[User Setting]<br>
   在窗口右侧的[User Settings (open file):]栏目，用Browse按钮来指定想要使用的Maven的配置文件，<br>
    默认是: {Maven安装目录}/apache-maven-3.3.9/conf/settings.xml ，然后点击[Apply]后点击[OK]完成设置<br>

 2.导入UME框架的Maven脚手架[ume-archetype-catalog]<br>
   打开 [Preferences]-[Maven]-[Archetypes]，点击窗口右侧的 [Add Remote Catalog…]，<br>
   在弹出对话框中的[Catalog File:] 栏输入：<br>
    https://raw.githubusercontent.com/ume-team/ume-repository/master/ume-archetype-catalog.xml<br>
   [Description:] 栏输入“ume-archetype-catalog”,点击 [Apply] - [OK]。<br>

三 使用UME框架的Quickstart脚手架快速创建项目原型<br>
  1.在Eclipse的菜单里选择 [Window]>[File]>[New]>[Other], 在弹出的窗口中选择 [Maven]>[Maven Project]，点击 [Next]<br>
  2.选择项目所属的工作区，然后点击 [Next]<br>
    稍等片刻，在接下来的archetype窗口中选择[ume-quickstart-boot-archetype]，点击[Next]<br>
    输入要建立项目的如下必要信息：<br>
    <li> Group Id（通常是package名）
    <li> Artifact Id（通常是项目名）
    <li> Package（默认是[Group Id].[Artifact Id]，可根据项目需求修改为实际名称）
    <li> Version（默认是0.0.1，可根据项目需求修改为实际名称）
   点击[Finish]后， 等待项目自动Build完成（第一次Maven Build需要从远程服务器下载各个依赖库文件，请耐心等待）<br>
   Build完后，确认Eclipse中该项目无任何编译错误信息出现<br><br><br>
  3.启动&运行项目<br>
    运行前可根据需求在如下属性配置文件中修改WEB服务器的参数 <br>
    例如在 [src/main/resources/application.properties]中根据实际需求更改：<br>
    <li>server.contextPath=/ume-quickstart-boot<br>
    <li>server.port=8080<br>
   4.运行Maven编译<br>
     选择项目后鼠标右键点击，弹出菜单中选择 [Run As] > [Maven install]<br>
     install成功后，右键点击[src/main/java/org/umeframework/quickstart/Application.java]，<br>
     选择[Run As] > [Java Application]启动WEB服务器。<br>
   5.WEB服务器启动成功后，请开发根目录下的[readme.txt]，根据说明进行预置服务的测试验证。

