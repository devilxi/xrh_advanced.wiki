# JS实现一个简易的Toast提示功能
* **背景：**
今天需要写一个原生的注册页面有一个Toast提示功能，将代码的实现部分进行记录，写的可能有缺陷以供参考。
*  **原理：**
> 1. 创建一个DOM元素给DOM元素设置样式
> 1. 设置提示文案和时间
> 1. 最后移除DOM元素，利用定时器
*  **实现代码**
>     function Toast(msg,duration){
>         //1、判断是否上一次创建的元素还在【防止重复生成DOM元素】
>         let toastDivBox = document.getElementById('toast-div');
>         if(toastDivBox) return ;
>         //2、对时间进行处理
>         duration=isNaN(duration)?3000:duration;
>         //3、创建一个DOM节点
>         let toastDOM = document.createElement('div');
>         toastDOM.innerHTML = msg;
>         toastDOM.style.cssText="";
>         toastDOM.className = 'toast';
>         toastDOM.id = 'toast-div';
>         document.body.appendChild(toastDOM);
>         //4、设置延迟销毁DOM节点
>         setTimeout(function() {
>             let toastDivBox = document.getElementById('toast-div');
>             if(toastDivBox) toastDivBox.remove();
>         }, duration);
>     }
>     window.onload = function (){
>         let buttonToastDom = document.getElementById('button-toast');
>         buttonToastDom.addEventListener('click',function (){
>             Toast('这是一个Toast',2000);
>         });
>     };