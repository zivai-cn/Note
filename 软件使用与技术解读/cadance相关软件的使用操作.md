# 0、器件英文名称
保险丝：fuse
电容：cap np(无极性)，pol(有极性)

# 一、原理图绘制
![](assets/cadance相关软件的使用操作/file-20261207154735081.png)

文件结构：
![](assets/cadance相关软件的使用操作/file-20261207155043643.png)
schematic下包含page（页面）。
library是文件包含的器件库。扩展名：.olb  

页面大小：options-schematic page properties。


自动吸附的设置：
![](assets/cadance相关软件的使用操作/file-20261207155727432.png)

器件的部分引脚没有显示出：右键，edit Part，再对相应引脚操作：![](assets/cadance相关软件的使用操作/file-20261207160411484.png)


快捷键：
（1）P：Place Part。如果相应的器件库没有加载，可以手动打开文件夹添加。找不到器件，可以在下面的搜索框搜索。
![](assets/cadance相关软件的使用操作/file-20261207155339059.png)
（2）H和V：V：上下镜像，H左右镜像。  
（3）G：Place Ground。  
![](assets/cadance相关软件的使用操作/file-20261207160019400.png)  
![](assets/cadance相关软件的使用操作/file-20261207160030969.png)  
![](assets/cadance相关软件的使用操作/file-20261207160513714.png)（网络标签）  
![](assets/cadance相关软件的使用操作/file-20261207160709445.png)  （总线前端）  
![](assets/cadance相关软件的使用操作/file-20261207160826530.png)（总线末端）  
命名规范：  
![](assets/cadance相关软件的使用操作/file-20261207160919222.png)
![](assets/cadance相关软件的使用操作/file-20261207161148216.png)连接符号。R键旋转。该标识具备跨页能力。且具备导线命名的最高优先级。  
![](assets/cadance相关软件的使用操作/file-20261207161459616.png)  
![](assets/cadance相关软件的使用操作/file-20261207161634118.png)插入图片的操作：导航栏place——picture。

# 二、绘制器件封装
打开界面：File-new-library。右键save as 进行重命名。右键new part，建立新器件。  
![](assets/cadance相关软件的使用操作/file-20261207163344041.png)  
place-place array 可以批量添加引脚。选中引脚，右键edit pins，可以批量修改引脚内容。
