芝士一篇小教程，有关于MC的render，如果有需要可以来看看。<br>
本篇围绕着在kubejs中的使用来讲。<br><br>
如果看完仍有不明白的或者对render有更多想法的<br>
欢迎来kjs交流群`665153457`寻找我`忆然`

# RenderEvent
在这里我会介绍部分有关于render的event<br>

*   RenderGuiEvent<br>
这是对于hud的渲染,具有Pre和Post的子类<br>
一般在这个事件里面绘制属于自己的hud<br>
```js
let $RenderGuiEvent$Pre = Java.loadClass("net.minecraftforge.client.event.RenderGuiEvent$Pre")
let $RenderGuiEvent$Post = Java.loadClass("net.minecraftforge.client.event.RenderGuiEvent$Post")
```

*   ScreenEvent<br>
1. ScreenEvent$Render<br>
这是对于屏幕的渲染,具有Pre和Post的子类<br>
一般除了游戏界面,你的设置,背包,甚至聊天栏和主菜单都会过这个事件<br>
2. ScreenEvent$BackgroundRendered<br>
在对于屏幕的渲染结束后执行<br>
用于在背景上方但在工具提示下方绘制<br>
```js
let $ScreenEvent$Render$Pre = Java.loadClass("net.minecraftforge.client.event.ScreenEvent$Render$Pre")
let $ScreenEvent$Render$Post = Java.loadClass("net.minecraftforge.client.event.ScreenEvent$Render$Post")
let $ScreenEvent$BackgroundRendered = Java.loadClass("net.minecraftforge.client.event.ScreenEvent$BackgroundRendered")
```

* RenderLivingEvent<br>
这是对于实体的渲染,具有Pre和Post的子类<br>
需要注意的一点是这里的y往下是正方向<br>
```js
let $RenderLivingEvent$Pre = Java.loadClass("net.minecraftforge.client.event.RenderLivingEvent$Pre")
let $RenderLivingEvent$Post = Java.loadClass("net.minecraftforge.client.event.RenderLivingEvent$Post")
```

<br>
更多event正在赶来...<br>
少女祈祷中...
<br>



# PoseStack
PoseStack的获取一般是从GuiGraphics获取`GuiGraphics.pose()`<br>
有部分event也会直接提供PoseStack<br>
* pushPose/popPose<br>
这个在我看来就是创建一个沙盒环境。<br>
在pushPose和popPose中间对PoseStack的操作不会影响外面。<br>
```js
    PoseStack.pushPose()
    PoseStack.popPose()
```

* translate<br>
修改渲染的中心坐标<br>
对于渲染的缩放与旋转都是依据中心坐标来的<br>
```js
    //填写的是三维坐标(X ,Y ,Z )
    PoseStack.translate(0 ,10 ,0)
```

* scale<br>
相对中心坐标进行缩放<br>
在需要一些高精度的坐标(因为坐标不支持小数)渲染的时候一般可以考虑将缩放写小,实际大小写大获得更精细的渲染<br>
```js
    //可以控制三个方向的缩放(X ,Y ,Z )
    PoseStack.scale(2 ,2 ,1 )
```

* mulPose<br>
相对中心坐标进行旋转<br>
一般需要使用四元数`Quaternionf`进行旋转<br>
`这里仅演示简单的相对于Z轴的旋转的代码`<br>
```js
    //在屏幕上绘制时一般不需要考虑X和Y轴的旋转
    //这个方法使用的是弧度制的旋转(即360° == 2 * PI)
    //因为Math里面的PI有未知的问题,这里使用了kjs提供的KMath
    PoseStack.mulPose(new Quaternionf().rotateLocalZ(KMath.PI / 4))
```



# GuiGraphics<br>
**在这里会介绍常用的3个GuiGraphics的使用方法**<br>
一般event会直接提供GuiGraphics<br>
若未提供则可以去loadclass去new一个<br>
```js
let $GuiGraphics = Java.loadClass("net.minecraft.client.gui.GuiGraphics")
/*如果发现使用三个参数进行new $GuiGraphics报错请尝试加入这些代码
    let GuiGraphics$Class = $GuiGraphics.__javaObject__
    let GuiGraphics$Constructors = GuiGraphics$Class.getDeclaredConstructors()
    GuiGraphics$Constructors.forEach(Constructor=>{
        Constructor.setAccessible(true)
    })
*/
    //在事件里面
    let GuiGraphics = new $GuiGraphics(Client ,event.getPoseStack() ,Client.renderBuffers().bufferSource())
```

* 绘制矩形<br>
`GuiGraphics.fill(x1,y1,x2,y2,color)`<br>
x1,y1,x2,y2 : 没什么好说的,两组坐标<br>
color : 需要传入int,因为kjs的color有问题,我建议使用Java的Color类<br>
详情可见后面的实际使用处<br>
```js
GuiGraphics.fill(
    -30, -30,
    30, 30,
    //此处的方法为我自己封装的函数
    getColorWithRGBA(255, 255, 0, 100)
)
```

* 绘制材质<br>
`GuiGraphics.blit(ResourceLocation,X,Y,Z,U,V,W,H,SizeX,SizeY)`<br>
ResourceLocation: 材质路径<br>
X,Y,Z : X,Y定义的是图片左上角的坐标,Z在屏幕上绘制时可以直接理解为深度<br>
U,V : 我的理解是材质裁剪开始的坐标<br>
W,H : 显示的材质大小<br>
SizeX,SizeY : 设置材质大小，一般设置为图片的尺寸，如果和图片尺寸于填写不一致，会拉伸<br>
```js
GuiGraphics.blit(
    ResourceLocation('minecraft:textures/item/potion.png'),
    -40, -30, 5,
    0, 0,
    16, 16,
    16, 16
)
```

* 绘制文字<br>
`GuiGraphics.drawString(Font,String,X,Y,Color,Shadow)`<br>
Font : 字体,一般填入Client.font即可<br>
X,Y : 渲染文字的左下坐标<br>
Color : 也是int的颜色,设置文字的渲染颜色<br>
Shadow : 是个布尔值,控制是否渲染文字阴影<br>
```js
//此处如此写drawString是为了标注清楚,否则因为参数指向多个方法会报错
GuiGraphics["drawString(net.minecraft.client.gui.Font,java.lang.String,float,float,int,boolean)"](
    Client.font,
    "Hello World",
    0, 0,
    getColorWithRGBA(0, 0, 0, 100),
    false
)
```


# 实际使用
这里提供一个在hud上面绘制一个矩形的,一个文字和一个材质的例子<br>
这里因为kjs的color有问题,于是我自己写了一个获取颜色的函数
```js
let $Color = Java.loadClass('java.awt.Color')
/**
 * 输入RGBA RGB为0-255 A为0-100 (为什么A不是255，因为我觉得透明度是百分制好一点)
 * @param {number} R 
 * @param {number} G 
 * @param {number} B 
 * @param {number} A 
 * @returns {number}
 */
function getColorWithRGBA(R, G, B, A) {
    return new $Color(R / 255, G / 255, B / 255, A / 100).getRGB()
}
```
使用forgeevent
```js
//ForgeEvents需要在Startup
//先判断是否为客户端环境，若在服务器使用则会崩掉服务器
//当然做服务器的时候不加入这个(指脚本)也可以
if (Platform.isClientEnvironment())
    ForgeEvents.onEvent("net.minecraftforge.client.event.RenderGuiEvent$Pre",event => {
    //若使用eventjs可以在Client使用这个,替换掉上面两行
    //NativeEvents.onEvent("net.minecraftforge.client.event.RenderGuiEvent$Pre",event => {
        let GuiGraphics = event.getGuiGraphics()
        let PoseStack = GuiGraphics.pose()
        let Window = Client.getWindow()

        //先创建一个沙盒环境，避免影响正常渲染
        PoseStack.pushPose()
        建议这样创建一个作用域来方便理清结构: {
            //对应着xyz轴，在hud上的渲染中心点为左上角，往下是y轴正，往右是x轴正
            //此处是将渲染中心移到屏幕中心
            PoseStack.translate(Window.getGuiScaledWidth() / 2, Window.getGuiScaledHeight() / 2, 0)
            //相对于中心点进行缩放
            PoseStack.scale(2, 2, 2)

            PoseStack.pushPose()
            {
                //进行旋转，使用角度为弧度制，即45度为PI/4
                PoseStack.mulPose(new Quaternionf().rotateLocalZ(KMath.PI / 4))
                //绘制一个矩形，起始坐标为-30,-30，结束坐标为30,30
                GuiGraphics.fill(
                    -30, -30,
                    30, 30,
                    getColorWithRGBA(255, 255, 0, 100)
                )
            }
            PoseStack.popPose()

            PoseStack.pushPose()
            {
                PoseStack.mulPose(new Quaternionf().rotateLocalZ(KMath.PI / 8))
                PoseStack.translate(-15, -10, 0)
                //因为笨牛无法准确识别参数所以需要标注参数使用["方法名(参数,...参数)"]
                //不然就等着你的游戏...BOOM!
                GuiGraphics["drawString(net.minecraft.client.gui.Font,java.lang.String,float,float,int,boolean)"](
                    Client.font,
                    //这里填写想要显示的文本，需要是字符串
                    "Hello World",
                    //渲染的坐标
                    0, 0,
                    getColorWithRGBA(0, 0, 0, 100),
                    //这个是是否开启文字阴影
                    false
                )
            }
            PoseStack.popPose()

            PoseStack.pushPose()
            {
                GuiGraphics.blit(
                    ResourceLocation('minecraft:textures/item/potion.png'),
                    //坐标xyz，z在这里理解为深度即可，xy定义的是图片左上角的位置
                    -40, -30, 5,
                    //U V，我的理解是材质裁剪开始的坐标
                    0, 0,
                    //W H，显示的材质大小
                    16, 16,
                    //设置材质大小，一般设置为图片的尺寸，如果和图片尺寸于填写不一致，会拉伸
                    16, 16
                )
            }
            PoseStack.popPose()

        }
        //结束创建
        PoseStack.popPose()
    })
```