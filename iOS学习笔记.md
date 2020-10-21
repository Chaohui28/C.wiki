1. UIViewController
视图控制器，管理视图View层级结构。
自身包含View，可以理解为一个容器。

2. ViewController生命周期
1)init
2)viewDidLoad
3)viewWillAppear
4)viewDidAppear
5)viewWillDisappear
6)viewDidDisappear
7)Dealloc

3. UIView负责页面内的内容呈现
使用基础的UIViewController管理多个UIView，也可以负责不同页面的切换。

4. UITabBarController
负责管理多个UIViewController的切换，通过点击底部对应按钮，选中对应需要展示的UIViewController

5. UINavigationController
通过栈来管理页面间的跳转，通常只展示栈顶页面，操作包括Push/Pop

