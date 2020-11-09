关于Js debounce 函数小结

一、前言　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　
> 之前做项目时处理一个键盘弹起时弹框全屏展示的效果，当时监听键盘弹起然后进行后续操作，但是发现有的手机出现了闪屏效果，后来想到了是因为频繁触发导致的，所以写这篇文章记录下。以下场景往往由于事件频繁被触发，因而频繁执行DOM操作、资源加载等重行为，导致UI停顿甚至浏览器崩溃。
> 1. window对象的resize、scroll事件
> 2. 拖拽时的mousemove事件
> 3. 射击游戏中的mousedown、keydown事件
> 4. 文字输入、自动完成的keyup事件
> 实际上对于window的resize事件，实际需求大多为停止改变大小n毫秒后执行后续处理；而其他事件大多的需求是以一定的频率执行后续处理。针对这两种需求就出现了debounce和throttle两种解决办法。

二、什么是debounce　　　　　　　　　　　　　　　　　　　　　　　　　　　　
>    1. 定义<br/>
> 　　如果用手指一直按住一个弹簧，它将不会弹起直到你松手为止。也就是说当调用动作n毫秒后，才会执行该动作，若在这n毫秒内又调用此动作则将重新计算执行时间。
>   2. 实现<br/>
> 正常情况下实现监听input事件!
![](https://raw.githubusercontent.com/wiki/devilxi/xrh_advanced/images/debounce1.gif)
> >     window.onload = function (){
> >         let inputDom = document.getElementById('input-dom');
> >         inputDom.addEventListener('input',function (e){
> >             console.log(this.value);
> >         });
> >     };
>debounce实现监听input事件!
> >     window.onload = function (){
> >         let inputDom = document.getElementById('input-dom');
> >         //debounce方法
> >         function debounce(fn,delay){
> >             let timer;
> >             return function (){
> >                 let context = this;
> >                 let args = arguments;
> >                 clearTimeout(timer);
> >                 timer = setTimeout(function (){
> >                     fn.apply(context,args);
> >                 },delay)
> >             }
> >         }
> >         //处理抖动效果
> >         inputDom.addEventListener('input',debounce(function (){
> >             console.log(this.value);
> >         },500));
> >     };
