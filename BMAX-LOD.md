## BMAX LOD
BMAX模型是由许多不同颜色的立方体组成的模型。

- 对于高模要对同材质的同面多边形合并
- 生成多个LOD模型
- 最终保存到ParaX文件中

代码为扩展ParacraftMod
- https://github.com/tatfook/BMaxToParaXExporter
- 同时翻译到NPLRuntime中的BMaxParser.cpp

## 合并同面算法

对每一个方块的每一个面， 如果之前没有记录过。 向四周寻找相连的最大的长方形。 并合并为一个面， 对于合并的面做标记。

这个算法的复杂度为 CxNx6。 N为方块数， 6为6个面。 
