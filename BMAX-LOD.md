## BMAX LOD
BMAX模型是由许多不同颜色的立方体组成的模型。

- 对于高模要对同材质的同面多边形合并
- 生成多个LOD模型
- 最终保存到ParaX文件中

代码为扩展ParacraftMod
- https://github.com/tatfook/BMaxToParaXExporter
- 同时翻译到NPLRuntime中的BMaxParser.cpp

## 合并同面算法

对每一个方块的每一个面， 如果之前没有记录过。 向四周的属于同骨骼的方块寻找相连的最大的长方形面。 并合并为一个面， 对于合并的面做标记。直到所有的面都被标记。 

这个算法的复杂度为 CxNx6。 N为方块数， 6为6个面。 

## LOD算法
生成多个ParaX文件，每个为一个LOD，生成一个XML文件。 
每个层级多少面，可以用参数控制。 一般我们最多生成3个LOD。
LOD1, LOD2, LOD3.  
- LOD1为原始无损面数。 
- LOD2默认为2000面以下, 只有当LOD1大于2000面时才启用。
- LOD3默认为500面以下


算法概要：
- 每次缩小一半,也就是方块体积缩小2x2x2=8倍。每个2x2x2=8的空间有大于或等于4个块，算成1块， 否则算空。 如果有方块， 颜色按照色彩最多的方块计算。
- 最后再放大，合并同面即可。 
- 不停的缩小一半，直到符合某个LOD的面数要求（每个LOD都是合并面后，决定是否需要再做下一个级别的LOD）
- 注意1： 骨骼的处理: 每个骨骼的区域单独LOD， 不影响其它骨骼，直到骨骼所在区域在某个LOD消失

> work on scripting side first. C++ is only used for automatic LOD when loading complex bmax models.