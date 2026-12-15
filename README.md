# GeoMKY（GMK1）- Lua

> 基于 Androlua 的移动端几何工具：`交互式几何作图` · `几何命题验证` · `编程绘图与动画`

创作于 2024 年，我对**经典几何**以及**圆锥曲线**开始着迷，同时很向往 **[纪念碑谷](https://zh.wikipedia.org/wiki/%E7%BA%AA%E5%BF%B5%E7%A2%91%E8%B0%B7_(%E6%B8%B8%E6%88%8F))** 的乌托邦

<div style="display: flex; align-items: center; gap: 16px;">
  <img src="media/monument-valley-video-1ghtm.jpg" alt="纪念碑谷" width="120">
  <div>
    <h3>纪念碑谷</h3>
    <p>神奇建筑与奇妙几何体相结合，配合神秘与清新的画面和宁静悠远的音乐，组建了一座奇幻的纪念碑迷宫</p>
  </div>
</div>


## 屏幕截图！

<p align="center">
  <img src="media/2-1.jpeg" width="30%"/>
  <img src="media/2-2.jpeg" width="30%" />
  <img src="media/1-1.jpeg" width="23.5%" />
</p>




<div style="display: flex; align-items: center; gap: 16px;">
  <img src="media/gmk_0_tv.jpg" alt="纪念碑谷" width="255">
  <div>
    <h3>在电视机上运行</h3>
    <p>神奇建筑与奇妙几何体相结合，配合神秘与清新的画面和宁静悠远的音乐，组建了一座奇幻的纪念碑迷宫</p>
  </div>
</div>

## 我的探索


<table>
  <tr>
    <td><img src="media/0-4.jpeg" width="380" alt=""></td>
    <td valign="middle">
      <img src="media/gmk_0_board.jpg" width="400" alt=""><br><br>
      <img src="media/IMG_20261215_171359.jpg" width="400" alt="">
    </td>
  </tr>
</table>


## 特性！

- **交互式几何画布**：点、直线、圆、椭圆、抛物线、双曲线及中点、交点、角平分线、切线、三点圆等工具；触屏拖动、缩放、对象属性
- **序列化** ：JSON
- **稳定的交点分支**：通过圆上的 θ、直线上的 λ 参数索引与排序，使交点标签在连续运动中保持稳定不跳变。
- **GPL 几何命题语言**：用接近自然语言的 `$ @ ! ?` 四类语句描述对象、约束、排除条件与待验证结论，随机生成大量模型进行验证并给出通过率。
- **可编程绘图画布**：内置 Lua 编辑器与绘图库，支持曲线、圆锥曲线、函数、动画、滑块、物理质点
- **MathForest 数学引擎**：向量、直线、圆、圆锥曲线、复数、方程、随机、物理与统计库，服务于几何画布、证明与编程
- **UI**：Material Design 3 界面、深浅色模式、中英文切换、文件管理、加载我们官方 Demo 与彩蛋~~~

## 展品手册！（由 DeepSeek 带领参观）

完整的功能梳理、核心新意、优势分析、历史定位与源码导览见：

**[doc/exhibits.md](doc/exhibits.md)**

## 我没有放弃！

- [GMK2 -- Duo-Star/gmk2](https://github.com/Duo-Star/gmk2)（Flutter 重构，已弃用） 
- [GMK3 -- Duo-Star/gmk3](https://github.com/Duo-Star/gmk3)（Rust + egui/wgpu，基于复齐次坐标与射影视角的圆锥曲线几何环境）
