# 总体设计

目前讨论内容的摘要。
 
## Q: 是否使用ros?
A: 不使用ros, 因为ros依赖太多。

## Q: 使用什么操作系统？
A: 为了减少麻烦，建议使用ubuntu 14.04。

## Q: 采用哪种语言开发?
A: 因为大部分SLAM算法是用C++开发的，所以开发语言选用C++11。

## Q: 必要的类库
其中✱是基础类库，不带✱是可选的类库。
* ✱[CMake 3.3](http://www.cmake.org):项目编译链接
* ✱[opencv 2.4.11] (http://opencv.org/):图像视觉处理库
* ✱[Eigen 3.2.5](http://eigen.tuxfamily.org/index.php?title=Main_Page):线性代数矩阵运算库
* ✱[sophus 0.9a](https://github.com/strasdat/Sophus):李代数运算库
* ✱[suitesparse 4.4.5](http://faculty.cse.tamu.edu/davis/suitesparse.html):稀疏矩阵运算库
* ✱[ceres-solver 1.11.0rc2](http://ceres-solver.org/):非线性最小二乘求解库
* ✱[gtest](https://github.com/google/googletest):自动化测试库
* ✱[glog](https://github.com/google/glog):日志库
* ✱[doxygen](http://www.doxygen.nl/)：程序注释转换工具
* [pcl 1.7](http://www.pointclouds.org):三维点云处理库
* [g2o](https://github.com/RainerKuemmerle/g2o):图优化
* [gtsam 3.2.1](https://collab.cc.gatech.edu/borg/gtsam):图优化
* [TORO](http://www2.informatik.uni-freiburg.de/~stachnis/toro/html/main.html):图优化


ubuntu下安装必要的包

> sudo apt-get install libopencv-dev libboost-all-dev libgoogle-glog-dev libgtest-dev libgflags-dev 
libsuitesparse-dev

在Linux下编译
> ./build.sh 

## Q: 必要的模块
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

## Q: 模块间如何传递数据?
待讨论，未确定。
备选方式如下：
* 李其乐：用队列实现。
* 黄毅然：感觉需要提供异步，模块之间用的data stream传递。
* 谈笑：基类+模板的方式，适应不同的数据结构，统一接口就行

## 可以参考libmv的设计 ---冯兵

## VSLAM常用的测试集
* [tum](https://vision.in.tum.de/data/datasets/rgbd-dataset) 室内，RGBD，有POSE真值
* [ICL-NUIM](http://www.doc.ic.ac.uk/~ahanda/VaFRIC/iclnuim.html) 室内，RGBD，有POSE和MAP真值
* [KITTI VO](http://www.cvlibs.net/datasets/kitti/eval_odometry.php) 室外，双目，有POSE真值