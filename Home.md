1. #define和const定义常量的区别
1）#define宏定义没有类型，编译时不会进行类型检查。const有具体的类型，会进行类型检查。
2）#define在预处理阶段展开。const在编译运行阶段使用。
3）#define仅仅是展开，不会分配内存。const会分配内存。
4）const定义的常量在内存中只有一份拷贝。而#define在内存中有多个拷贝，展开几次就有几个。
`      #define PI 3.14
      double i = PI //分配一次内存
      double j = PI //又分配一次内存
      const double PAI = 3.14
      double m = PAI //分配内存
      double n = PAI //不分配内存`