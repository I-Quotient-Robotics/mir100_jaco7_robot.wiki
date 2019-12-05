1. 参照[快速启动](https://github.com/I-Quotient-Robotics/mir100_jaco7_robot/wiki/快速启动)教程完成建图。
2. 修改导航加载地图：修改mir_navigation下navigation.launch中地图名称。
3. 设置导航点：\
3.1 关闭建图相关节点，启动导航节点，初始化位置，控制机器人移动到预设位置。\
3.2 查看amcl_pose消息，得到机器人位姿：rostopic echo /amcl_pose\
3.3 在mir100_jaco7_app.yaml中修改导航点,Standby：home点；pick：抓取点；plack：放置点
4. 注意：\
4.1 导航点不能离障碍物太近，并且在移动抓取中机械臂的臂长有限，导航点距离桌子的距离需要调整（不同桌高距离不同）\
4.2 不同桌高需要调整机械臂的位姿