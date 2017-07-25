1. css 的class 可以通过空格来 组合多个css 样式
```
.user-img {
    font-size: 0px;
    vertical-align: middle;
}

<img src="" alt="text" class="user-img"/>
```

2. 解决一个div下一个图片和一个文案的垂直 居中布局
![](http://024028.oss-cn-hangzhou-zmf.aliyuncs.com/uploads/wealth_release/yebprod/137c1485e5f6f9346772334484430390/image.png)

<div>
<img/ class="user-img">
<label/>
</div>

对，就是使用
```
font-size: 0px;
vertical-align: middle;
```
oh yeah