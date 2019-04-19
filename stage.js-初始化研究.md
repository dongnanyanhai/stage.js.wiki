stage.js 官方文档中关于初始化的介绍比较简单，从代码分析，stage.js的初始化有下面几种情况


#### 第一，未指定canvas；

未指定canvas给stage.js时，stage.js会自动建立一个canvas附加到document下，并且这个canvas的宽高为屏幕可是区域100%

在这种情况下，可以通过 stage.viewbox(width,height,mode = 'in-pad'); 来设定宽高比例。

width 和 height 可以直接填设计稿的宽高尺寸，stage.js会根据浏览器window.devicePixelRatio值的大小，计算最终的实际尺寸。让开发者可以不用自己手动处理高分屏（高DPI）问题。

当width和height直接填设计稿的宽高时，页面上的其他图片、精灵，宽高可以直接按设计稿内的尺寸填写，不用再做转换计算。

需要注意的是：

* 仅当width 和 height 都为“数值”类型时，viewbox才会生效；
* 当宽、高都不为0时，stage.js自动根据浏览器展示范围宽高进行调整，或以宽为准进行计算，或以高为准进行计算，stage.viewbox(1080,1920);；
* 当宽不为0，高为0时，以宽为准进行计算，stage.viewbox(1080,0);
* 当宽为0，高不为0时，以高为准进行计算，stage.viewbox(0,1920);

```
Stage(function(stage) {
  // 仅当width 和 height 都为“数值”类型时，viewbox才会生效；
  // 当宽、高都不为0时，stage.js自动根据浏览器展示范围宽高进行调整，或以宽为准进行计算，或以高为准进行计算
  // stage.viewbox(1080,1920);
  // 当宽不为0，高为0时，以宽为准进行计算
  // stage.viewbox(1080,0);
  // 当宽为0，高不为0时，以高为准进行计算
  // stage.viewbox(0,1920);
});
```


#### 第二，提供canvas id；

可以通过Stage(callback,{canvas;"game"});的方式，让stage.js使用ID为game的canvas。在这种情况下，

如果为canvas指定了具体的宽高属性，例如：

```<canvas id="game" width="200" height="200"></canvas>```

或：
```<canvas id="game" style="width: 100px;height: 100px;"></canvas>```

或：
```<canvas id="game" style="width: 100%;height: 100%;"></canvas>```

则stage.js将会直接将canvas的宽高各乘以window.devicePixelRatio，然后在浏览器进行展示。

这个时候stage内的图片、精灵，其宽高需要开发者自行计算（自行乘以window.devicePixelRatio）。

```
<canvas id="game"></canvas>
<script type="text/javascript">
    Stage(function(stage) {
    },{
        canvas:'game'
    });
</script>
```
