 # EXL50U Diagnostics code collabration
该项目用于在诊断组之间进行代码协作和互检，从而提高整体处理数据的效率。代码一共分为两个大文件夹，分别是common code，用于存放通用的程序代码，第二部分的diagnostics用于存放不同诊断系统的专用代码，可能不适用于所有诊断类型。

## **common code 存储通用的程序**
- checkData **检查数据常用函数**
  - changedata 选中figure中的曲线，直接进行更改，包括smooth.加减乘除等操作
  - comparedata对比不同炮号，不同通道的数据
  - parameter 对一炮当中的多个通道数据进行绘制，可以绘制多个subplot,每个subplot可以绘制多条曲线。
- **downloaddata**
  - downloaddata 主函数，下载mdsplus数据库中对应通道的数据，包括时间，值，单位字符串，时间信息等，可以同时下载多个通道的数据。
  - extractMultipleStrings 下载数据子函数，用于从一堆字符串中解析通道名称
  - chnscan 扫描当前放电炮号下，所有存储在mdsplus数据库中的通道名称，并把通道名称数据存储在该目录的data文件夹下。
  - mds** mdsplus 官方程序
- **filter**
  - applyFilter 对时间序列数据应用不同类型的滤波，包括低通，高通，带通，带阻；
  - filterexample, 样本数据，说明如何应用滤波程序和实际的效果展示
  - autoSpectroscopy 对时间序列数据进行自功率谱的计算和绘图
  - autospectrum 计算时间序列的自功率谱
- **plotFunctions**
  - drawprofile 直接从数据库下载数据并绘制多通道阵列数据，可以绘制一维，二维，三维,并截取其中一个时间段进行剖面绘制。
  - fillall 在figure中两个横坐标中进行阴影填充
  - lineall 在figure中，绘制多条参考线
  - liney   在figure中两个纵坐标中进行阴影填充
  - manyplot 对多个炮号的通用
- **Strings** 字符串处理函数
  -parsenums 用于解析字符串中的数字
  -extractMultipleStrings 返回字符串中的数据库通道名称

  - 
- ViewPathDrawing 绘制50U诊断光路的函数,GUI显示
  
diagnostics
