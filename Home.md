## Requirement

Paracraft是我们自主研发的3D编辑工具

- BMAX为Paracraft中的一种XML格式的保存方块数据的文件格式
- ParaX为NPL Runtime中的一种二进制动画文件格式（包含骨骼动画）

本需求需要使用NPL语言开发Paracraft的一个Mod插件， 将选择的电影方块（BMAX文件或内存对象)转化为ParaX二进制文件。ParaX文件可导入Paracraft作为3D人物模型使用。


## References
- http://www.paracraft.cn/  : see bmax model tutorial video 
- https://github.com/LiXizhi/NPLRuntime/wiki
- http://wikicraft.cn/wiki/mod/packages : see STLExporter
- ParaX models: 
  - https://github.com/LiXizhi/NPLRuntime/blob/master/Client/trunk/ParaEngineClient/ParaXModel/XFileCharModelParser.h
  - https://github.com/LiXizhi/NPLRuntime/blob/master/Client/trunk/ParaEngineClient/3dengine/ParaXSerializer.h

