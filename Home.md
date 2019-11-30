[readme.md](https://github.com/buuli/awt-/blob/master/README.md)# AWT编程之布局管理器
### 1.边框布局管理器（BorderLayout）
      BorderLayout是Frame、Window、Dialog的默认布局管理器。
      边框布局管理器将窗口分为5个部分：North、South、East、West、Center,
      值得注意的一点是边：框布局管理器不要求5个区域都有组件，在没有组件的情况下中间（Center）的区域自动扩张去占领未添加组建的区域，
      以理解成中间是一潭水在外围没有阻碍的情况下流过去。还有值得注意的一点是：在一个区域添加多个组件，后添加的组件会覆盖前面的组件。
      
      BorderLayout的构造方法：
      （1）BorderLayout()  无参的构造方法，在组件之间没有间隙。
      （2）BorderLayout(int h, int v)  有参的构造方法，h组件之间的横向距离，v组件之间的纵向距离（单位px）

### 2.流式布局管理器（FlowLayout）
      FlowLayout是Panel、Applet的默认布局管理器。流式布局管理器将组件按照从左到右、从上到下放置的规律进行定位。
      FlowLayout与其它的布 
      局管理器不同的地方是：他他不会去限制组件的大小，允许他们有自己的最佳大小。
      
      FlowLayout的构造方法：
      （1）FlowLayout()  无参的构造方法，使用默认的居中对齐方式和默认5像素水平、垂直间隔排列组件。
      （2）FlowLayout(int align) 带参的构造方法，使用默认的5像素水平、垂直间隔，参数代表组件的对齐方式。当然“align”的值是固定的是 
          FlowLayout.LEFT、FlowLayout.RIGTH、FlowLayout.CENTER，其含义是指定在一行的组件位置是：居左对齐、居右对齐、居中对齐
      （3）FlowLayout(int align,int h,int v)  带参的构造方法，align居中方式，h水平组件距离、v垂直组件的间距。

### 3.卡片布局管理器（CardLayout）
      CardLayout布局管理器将容器分层，每层显示空间占据整个容器的大小，但每层只允许放放一个组件

     （1）CardLayout()  无参的构造方法，其默认的间距值是0.
     （2）CardLayout(int h,int v)  带参的构造方法，指定水平、垂直组件间距.

### 4.网格布局管理器（GridLayout）
      GridLayout布局管理器，可以规定组件的行和列。
      (1) GridLayout() 无参，创建默认值的网格布局。即每个组件占据一行一列。
      (2) GridLayout(int row,int col,int hgap,int vgap) 有参，创建有指定行和列的组件，并且指定间距。
### 5.网格包布局管理器（GridBagLayout）

### 6.盒布局管理器（BoxLayout）