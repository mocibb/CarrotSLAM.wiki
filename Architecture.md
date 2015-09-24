# 总体设计

目前讨论内容的摘要。
 
## Q: 是否使用ros?*
A: 不使用ros, 因为ros依赖太多。

## Q: 采用哪种语言开发?*
A: 因为大部分SLAM算法是用C++开发的，所以开发语言选用C++11。

## Q: 必要的类库*
其中✱是基础类库，不带✱是可选的类库。
* ✱cmake:项目编译链接
* ✱opencv:图像视觉处理库
* ✱Eigen:线性代数矩阵运算库
* ✱sophus:李代数运算库
* ✱suitesparse:稀疏矩阵运算库
* ✱ceres-solver:非线性最小二乘求解库
* ✱gtest:自动化测试库
* ✱glog:日志库
* pcl:三维点云处理库
* g2o:图优化
* gtsam:图优化
* TORO:图优化

## Q: 必要的模块*
1. visual odometry 模块
  * 输入：rgb+d
  * 输出：相机相对于前一帧的位姿
  * 该模块包括：feature detection和descriptor，vo的算法

2. mapping 
  * 输入：rgb+d
  * 输出：点云地图

3. graph optimization
  * 输入：相机的位姿约束
  * 输出：优化以后的位姿约束
  * 该模块需要可以选择不同的优化方法，例如g2o，TORO等。

4. loop closure 
  * 输入：rgb+d 
  * 输出：节点间的约束

## Q: 模块间如何传递数据?*
待讨论，未确定。
备选方式如下：
* 李其乐：用队列实现。
* 黄毅然：感觉需要提供异步，模块之间用的data stream传递。
* 谈笑：基类+模板的方式，适应不同的数据结构，统一接口就行

## 可以参考libmv的设计 ---冯兵*