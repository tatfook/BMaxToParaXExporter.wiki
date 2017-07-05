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

## 合并同面算法细节
* 类似面：指可见的相邻的同色并且属于同一个骨骼的未使用的面
* 说明：将类似面合并成一个尽可能大的矩形，再把矩形沿对角线分割成2个三角形，以减少最后x文件的三角形总量。
* 思路：从模型边界开始，遍历每个node的可见且未使用的面（IsFaceNotUse），先横向延伸寻找类似面，找出最长的x乘1矩形，更新矩形左下与右下的两个node，再尝试纵向延伸寻找类似面，找出最大的x乘y的矩形，这个过程中所有被包括在这个矩形里的面都标记为已用（SetFaceUsed）,一直重复此过程直到所有面都已经标记。
* 调用：直接调用MergeCoplanerBlockFace函数

### Rectangle模型类
* 初始化：4个BMaxNode, 经常会是同一个node
* 说明：矩形类，维护4个角（左上，左下，右上，右下）4个BMaxNode，最后根据索引取出4个边界顶点沿对角线生成2个三角形，写入x文件中。

### MergeCoplanerBlockFace函数
* 输入：所有nodes。
* 输出：生成的Rectangle数组
* 说明：合并同面入口函数，遍历所有node的所有面，如果是可见的面，就调用FindCoplanerFace


### FindCoplanerFace函数
* 输入：Rectangle数组的引用，node:当前的node，nFaceIndex:当前是哪个面
* 说明：用这个node去初始化一个Rectangle(当前4个node是同一个)，从4个方向（上下左右）去合并类似的面（调用FindNeighbourFace），然后把Rectangle添加到Rectangle的数组

### FindNeighbourFace函数
* 输入：当前retangle，i:方向，nFaceIndex:当前是哪个面
* 说明：以右这个方向为例，先取出rectangle的右下（x1,y1,z1）和右上(x2,y2,z2)这两个node（如果是面对屏幕的面则y1=y2，z1=z2，其他方向的面同理会有两个坐标相同），从（x1,y1,z1）到(x2,y2,z2)之间的所有面分别去寻找右边的node的面，判断是否是类似面，如果所有的面右边都是类似面的话，就可以把右上的node和右下的node向右延伸一格，然后rectangle的两个node，矩形从x*y变成(x+1)*y），重复这个步骤，直到右边不能延伸为止
