**1. Scroll 组件上拉加载派发一次以后，就不再派发了？**

A: 在一次上拉加载事件派发之后，只有当 data 数据发生了变化，或者调用了示例方法 forceUpdate 时，才会确定这一次上拉加载处理完成了，从而开始下一次上拉加载操作的监听。

**2. 有年月日选择器组件吗？**

A: 因为年月日选择器可以用 CascadePicker 级联选择器组件比较方便的实现，所以目前没有专门做一个年月日选择器。关于如何用 CascadePicker 实现可以参考我们示例中写的 [data-picker](https://github.com/didi/cube-ui/blob/dev/example/components/date-picker.vue)。
