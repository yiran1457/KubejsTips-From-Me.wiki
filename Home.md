芝士一篇小教程，有关于MC的render，如果有需要可以来看看。<br>
本篇围绕着在kubejs中的使用来讲。

# RenderEvent
在这里我会介绍部分有关于render的event<br>

* RenderGuiEvent<br>
这是对于hud的渲染,具有Pre和Post的子类<br>
一般在这个事件里面绘制属于自己的hud<br>
```js
let $RenderGuiEvent$Pre = Java.loadClass("net.minecraftforge.client.event.RenderGuiEvent$Pre")
let $RenderGuiEvent$Post = Java.loadClass("net.minecraftforge.client.event.RenderGuiEvent$Post")
```

* ScreenEvent<br>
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
这是对于屏幕的渲染,具有Pre和Post的子类<br>
需要注意的一点是这里的y往下是正方向<br>
```js
let $RenderLivingEvent$Pre = Java.loadClass("net.minecraftforge.client.event.RenderLivingEvent$Pre")
let $RenderLivingEvent$Post = Java.loadClass("net.minecraftforge.client.event.RenderLivingEvent$Post")
```

# PoseStack
## PushPose/PopPose
这个在我看来就是创建一个沙盒环境。<br>
在pushPose和popPose中间对PoseStack的操作不会影响外面。<br>
```js
    PoseStack.pushPose()
    PoseStack.popPose()
```

# 实际使用
这里提供一个在hud上面绘制一个矩形的,一个文字和一个材质的例子<br>
这里因为kjs的color一样的问题,于是我自己写了一个获取颜色的函数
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

```