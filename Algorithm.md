
算法
二分查找(非递归)
二分查找算法(非递归)介绍 
前面我们讲过了二分查找算法，是使用递归的方式，下面我们讲解二分查找算法的非递归方式 

二分查找法只适用于从有序的数列中进行查找(比如数字和字母等)，将数列排序后再进行查找 

二分查找法的运行时间为对数时间 O(㏒₂n) ，即查找到需要的目标位置最多只需要㏒₂n 步，假设从[0,99]的 队列(100 个数，即 n=100)中寻到目标数 30，则需要查找步数为㏒₂100 , 即最多需要查找 7 次( 2^6 < 100 < 2^7) 14.1.2 

二分查找算法(非递归)代码实现 
数组 {1,3, 8, 10, 11, 67, 100}, 编程实现二分查找， 要求使用非递归的方式完成 

思路在将查找算法的时候讲过

代码

package com.yanlaoge.binarysearchnorecursion;
​
/**
 * @ClassName: BinarySearchNoRecur
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/22 15:00
 **/
public class BinarySearchNoRecur {
    public static void main(String[] args) {
        int[] arr = {1,3,8,10,11,67,100};
        int index = binarySearch(arr, 1);
        System.out.println("下标: "+ index);
    }
​
​
    /**
     * @Description:  非递归二分查找
     * @Date:  2019/11/22
     * @Param: [arr, target]
     * @return:  int
     */
    public static int binarySearch(int[] arr,int target){
        int left = 0;
        int right = arr.length-1;
        while (left <=right){
            int mid = (left + right) /2;
            if(arr[mid] == target){
                return mid;
            }else if(target < arr[mid]){
                right = mid -1;
            }else if(target > arr[mid]){
                left = mid +1;
            }
        }
        return -1;
    }
}
​
分治
分治算法介绍 
分治法是一种很重要的算法。字面上的解释是“分而治之”，就是把一个复杂的问题分成两个或更多的相同或 相似的子问题，再把子问题分成更小的子问题……直到最后子问题可以简单的直接求解，原问题的解即子问题 的解的合并。这个技巧是很多高效算法的基础，如排序算法(快速排序，归并排序)，傅立叶变换(快速傅立叶变 换)…… 

分治算法可以求解的一些经典问题 

二分搜索 

大整数乘法 

棋盘覆盖 

合并排序

快速排序 

线性时间选择 

最接近点对问题 

循环赛日程表 

汉诺塔 

分治算法的基本步骤
 分治法在每一层递归上都有三个步骤： 

分解：将原问题分解为若干个规模较小，相互独立，与原问题形式相同的子问题 

解决：若子问题规模较小而容易被解决则直接解，否则递归地解各个子问题 

合并：将各个子问题的解合并为原问题的解。 

 

分治(Divide-and-Conquer(P))算法设计模式
1574427515479

分治算法最佳实践-汉诺塔 
 汉诺塔的传说 

	汉诺塔：汉诺塔（又称河内塔）问题是源于印度一个古老传说的益智玩具。大梵天创造世界的时候做了三根金 刚石柱子，在一根柱子上从下往上按照大小顺序摞着 64 片黄金圆盘。大梵天命令婆罗门把圆盘从下面开始按大小 顺序重新摆放在另一根柱子上。并且规定，在小圆盘上不能放大圆盘，在三根柱子之间一次只能移动一个圆盘。

	 假如每秒钟一次，共需多长时间呢？移完这些金片需要 5845.54 亿年以上，太阳系的预期寿命据说也就是数百 亿年。真的过了 5845.54 亿年，地球上的一切生命，连同梵塔、庙宇等，都早已经灰飞烟灭。 

 汉诺塔游戏的演示和思路分析

如果是有一个盘， A->C 如果我们有 n >= 2 情况，

我们总是可以看做是两个盘 1.最下边的盘 2. 上面的盘

先把 最上面的盘 A->B 

把最下边的盘 A->C 

把 B 塔的所有盘 从 B->C  

代码实现

package com.yanlaoge.hanoitower;
​
/**
 * @ClassName: Hanoitower
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/22 19:24
 **/
public class Hanoitower {
    public static void main(String[] args) {
        hanoiTower(5,'A','B','C');
    }
​
    public static void hanoiTower(int num ,char a, char b, char c){
        //如果只有一个盘
        if(num == 1){
            System.out.println("第1个盘从 "+a+" -> "+c);
        }else{
            //如果n>2的情况,我们总是可以看做两个盘   1是最下面的一个盘, 2是上面的所有盘
            //1. 把最上面的盘  A->B
            hanoiTower(num -1,a,c,b);
            //2. 把最下面的盘  A->C
            System.out.println("第"+num+"个盘从 "+a+ " -> "+c);
            //3. 把B塔所有的盘从 B->C ;  移动过程使用到a塔
            hanoiTower(num-1,b,a,c);
        }
    }
}
​
​
动态规划算法 
应用场景
 背包问题：有一个背包，容量为 4 磅 ， 现有如下物品 

1574653942045

要求达到的目标为装入的背包的总价值最大，并且重量不超出

要求装入的物品不能重复 

动态规划算法介绍 
动态规划(Dynamic Programming)算法的核心思想是：将大问题划分为小问题进行解决，从而一步步获取最优解 的处理算法 

动态规划算法与分治算法类似，其基本思想也是将待求解问题分解成若干个子问题，先求解子问题，然后从这 些子问题的解得到原问题的解。 

与分治法不同的是，适合于用动态规划求解的问题，经分解得到子问题往往不是互相独立的。 ( 即下一个子 阶段的求解是建立在上一个子阶段的解的基础上，进行进一步的求解 ) 

动态规划可以通过填表的方式来逐步推进，得到最优解 

动态规划算法最佳实践-背包问题 
 背包问题：有一个背包，容量为 4 磅 ， 现有如下物品 

1574653942045

要求达到的目标为装入的背包的总价值最大，并且重量不超出 

要求装入的物品不能重复 

思路分析和图解 
背包问题主要是指一个给定容量的背包、若干具有一定价值和重量的物品，如何选择物品放入背包使物品的价 值最大。其中又分 01 背包和完全背包(完全背包指的是：每种物品都有无限件可用) 

这里的问题属于 01 背包，即每个物品最多放一个。而无限背包可以转化为 01 背包。 

算法的主要思想，利用动态规划来解决。每次遍历到的第 i 个物品，根据 w[i]和 v[i]来确定是否需要将该物品 放入背包中。即对于给定的 n 个物品，设 v[i]、w[i]分别为第 i 个物品的价值和重量，C 为背包的容量。再令 vi 表示在前 i 个物品中能够装入容量为 j 的背包中的最大价值。则我们有下面的结果： 

vi=v0=0; //表示 填入表 第一行和第一列是 0 

当 w[i]> j 时：vi=vi-1 // 当准备加入新增的商品的容量大于 当前背包的容量时，就直接使用上一个 单元格的装入策略 

当 j>=w[i]时： vi=max{vi-1, v[i]+vi-1]} // 当 准备加入的新增的商品的容量小于等于当前背包的容量, // 装入的方式: vi-1： 就是上一个单元格的装入的最大值 v[i] : 表示当前商品的价值 vi-1] ： 装入 i-1 商品，到剩余空间 j-w[i]的最大值 当 j>=w[i]时： 

1574654452257

代码实现 
package com.yanlaoge.dynamic;
​
/**
 * @ClassName: KnapsackProlem
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/24 17:20
 **/
public class KnapsackProlem {
    public static void main(String[] args) {
        int[] w = {1,4,3};  //物品重量
        int[] val = {1500,3000,2000};  // 物品价值
        int m = 4;  // 背包重量
        int n = val.length; // 物品个数
​
        //创建二维数组
        // v[i][j] 表示在前i个物品中能够装入容量为j的背包中的最大值, 简单讲就是上一个类型,能放的最大值
        int[][] v = new int[n+1][m+1];
        // 记录商品放入情况数组
        int[][] path = new int[n+1][m+1];
​
        //将第一个行和第一列置为0
        //默认为0,不用处理也可以
        for (int i = 0; i <v.length ; i++) {
            v[i][0] = 0;
        }
        for (int i = 0; i < v[0].length; i++) {
            v[0][i] = 0;
        }
​
​
        //开始处理
        //从1开始
        for (int i = 1; i < v.length; i++) {
            for (int j = 1; j <v[0].length; j++) {
                if(w[i-1]>j){//因为是从1开始, 如果取w数组的第一个应该要-1
                    //当放入的商品大于当前背包重量,就直接使用上一个策略
                    v[i][j] = v[i-1][j];
                }else{
                    //v[i][j] = Math.max(v[i-1][j],val[i-1] +v[i-1][j-w[i-1]]);
                    if(v[i-1][j] < v[i-1][j] + val[i-1] +v[i-1][j-w[i-1]]){
                        //插入后面的商品
                        v[i][j] = v[i-1][j] + val[i-1] +v[i-1][j-w[i-1]];
                        path[i][j] = 1;
                    }else{
                        v[i][j] = v[i-1][j];
                    }
                }
            }
        }
​
        //打印一下
        //需要逆向遍历, 因为前面每次放入时都会path插入, 而我们只想要最后一次的
        int i = path.length -1;
        int j = path[0].length -1;
        while (i>0 && j>0){
            if(path[i][j] ==1){
                System.out.println("第"+i+"个商品放入背包");
                j -= w[i-1];
            }
            i--;
        }
    }
}
​
KMP算法
字符串匹配问题 
 字符串匹配问题：

有一个字符串 str1= ""硅硅谷 尚硅谷你尚硅 尚硅谷你尚硅谷你尚硅你好""，和一个子串 str2="尚硅谷你尚硅 你" 

现在要判断 str1 是否含有 str2, 如果存在，就返回第一次出现的位置, 如果没有，则返回-1 

暴力匹配算法 
 如果用暴力匹配的思路，并假设现在 str1 匹配到 i 位置，子串 str2 匹配到 j 位置，则有: 

如果当前字符匹配成功（即 str1[i] == str2[j]），则 i++，j++，继续匹配下一个字符 

如果失配（即 str1[i]! = str2[j]），令 i = i - (j - 1)，j = 0。相当于每次匹配失败时，i 回溯，j 被置为 0。 

用暴力方法解决的话就会有大量的回溯，每次只移动一位，若是不匹配，移动到下一位接着判断，浪费了大量 的时间。(不可行!) 

暴力匹配算法实现. 

package com.yanlaoge.kmp;
​
/**
 * @ClassName: ViolenceMatch
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/24 19:39
 **/
public class ViolenceMatch {
    public static void main(String[] args) {
        String s1 = "鬼鬼鬼 尚硅谷你尚硅 尚硅谷你尚硅谷你尚硅你好";
        String s2 = "尚硅谷你尚硅你";
        int i = violenceMatch(s1, s2);
        System.out.println(i);
    }
​
    public static int violenceMatch(String str1,String str2){
        //转为字符数组
        char[] s1 = str1.toCharArray();
        char[] s2 = str2.toCharArray();
​
        //两个的长度
        int s1Len = s1.length;
        int s2Len = s2.length;
​
        //两个下标
        int i = 0;
        int j = 0;
​
        //循环比较
        while (i< s1Len && j < s2Len){
            if(s1[i] == s2[j]){
                i++;
                j++;
            }else{
                //让i回到匹配成功的下一个位置
                i = i - (j-1);
                //j重置
                j=0;
            }
        }
​
        if(j==s2Len){
            return i - j ;
        }
        return -1;
    }
}
​
KMP 算法介绍 
KMP 是一个解决模式串在文本串是否出现过，如果出现过，最早出现的位置的经典算法 

Knuth-Morris-Pratt 字符串查找算法，简称为 “KMP 算法”，常用于在一个文本串 S 内查找一个模式串 P 的 出现位置，这个算法由 Donald Knuth、Vaughan Pratt、James H. Morris 三人于 1977 年联合发表，故取这 3 人的 姓氏命名此算法. 

KMP 方法算法就利用之前判断过信息，通过一个 next 数组，保存模式串中前后最长公共子序列的长度，每次 回溯时，通过 next 数组找到，前面匹配过的位置，省去了大量的计算时间 

参考资料：https://www.cnblogs.com/ZuoAndFutureGirl/p/9028287.html 

KMP 算法最佳应用-字符串匹配问题 
字符串匹配问题：

有一个字符串 str1= "BBC ABCDAB ABCDABCDABDE"，和一个子串 str2="ABCDABD" 

现在要判断 str1 是否含有 str2, 如果存在，就返回第一次出现的位置, 如果没有，则返回-1 

要求：使用 KMP 算法完成判断，不能使用简单的暴力匹配算法. 

思路分析图解
 举例来说，有一个字符串 Str1 = “BBC ABCDAB ABCDABCDABDE”，判断，里面是否包含另一个字符串 Str2 = “ABCDABD”？ 

1.首先，用 Str1 的第一个字符和 Str2 的第一个字符去比较，不符合，关键词向后移动一位  

1574655000484

2.重复第一步，还是不符合，再后移 

1574655013150

3.一直重复，直到 Str1 有一个字符与 Str2 的第一个字符符合为止 

15746550364734.接着比较字符串和搜索词的下一个字符，还是符合。 

1574655060324

5.遇到 Str1 有一个字符与 Str2 对应的字符不符合 

1574655082326

6.这时候，想到的是继续遍历 Str1 的下一个字符，重复第 1 步。(其实是很不明智的，因为此时 BCD 已经比较过了， 没有必要再做重复的工作，一个基本事实是，当空格与 D 不匹配时，你其实知道前面六个字符是”ABCDAB”。 KMP 算法的想法是，设法利用这个已知信息，不要把”搜索位置”移回已经比较过的位置，继续把它向后移，这 样就提高了效率。) 

1574655111683

7.怎么做到把刚刚重复的步骤省略掉？可以对 Str2 计算出一张《部分匹配表》，这张表的产生在后面介绍 

1574655135309

8.已知空格与 D 不匹配时，前面六个字符”ABCDAB”是匹配的。查表可知，最后一个匹配字符 B 对应的”部分 匹配值”为 2，因此按照下面的公式算出向后移动的位数： 移动位数 = 已匹配的字符数 - 对应的部分匹配值 因为 6 - 2 等于 4，所以将搜索词向后移动 4 位。 

9.已知空格与 D 不匹配时，前面六个字符”ABCDAB”是匹配的。查表可知，最后一个匹配字符 B 对应的”部分 匹配值”为 2，因此按照下面的公式算出向后移动的位数： 移动位数 = 已匹配的字符数 - 对应的部分匹配值 因为 6 - 2 等于 4，所以将搜索词向后移动 4 位。 

1574655164098

10.因为空格与 A 不匹配，继续后移一位。 

1574655187735

11.逐位比较，直到发现 C 与 D 不匹配。于是，移动位数 = 6 - 2，继续将搜索词向后移动 4 位。

1574655232668 

12.逐位比较，直到搜索词的最后一位，发现完全匹配，于是搜索完成。如果还要继续搜索（即找出全部匹配）， 移动位数 = 7 - 0，再将搜索词向后移动 7 位，这里就不再重复了。 

1574655254716

 13.介绍《部分匹配表》怎么产生的 先介绍前缀，后缀是什么 

1574655280141

 “部分匹配值”就是”前缀”和”后缀”的最长的共有元素的长度。以”ABCDABD”为例，

”A”的前缀和后缀都为空集，共有元素的长度为 0；

”AB”的前缀为[A]，后缀为[B]，共有元素的长度为 0；

”ABC”的前缀为[A, AB]，后缀为[BC, C]，共有元素的长度 0；

”ABCD”的前缀为[A, AB, ABC]，后缀为[BCD, CD, D]，共有元素的长度为 0；

”ABCDA”的前缀为[A, AB, ABC, ABCD]，后缀为[BCDA, CDA, DA, A]，共有元素为”A”，长度为 1； 

”ABCDAB”的前缀为[A, AB, ABC, ABCD, ABCDA]，后缀为[BCDAB, CDAB, DAB, AB, B]，共有元素为”AB”， 长度为 2；

”ABCDABD”的前缀为[A, AB, ABC, ABCD, ABCDA, ABCDAB]，后缀为[BCDABD, CDABD, DABD, ABD, BD, D]，共有元素的长度为 0。 

14.”部分匹配”的实质是，有时候，字符串头部和尾部会有重复。比如，”ABCDAB”之中有两个”AB”，那么 它的”部分匹配值”就是 2（”AB”的长度）。搜索词移动的时候，第一个”AB”向后移动 4 位（字符串长度- 部分匹配值），就可以来到第二个”AB”的位置 

1574655356616

代码实现
package com.yanlaoge.kmp;
​
import java.util.Arrays;
​
/**
 * @ClassName: KMPAlgorithm
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/25 9:21
 **/
public class KMPAlgorithm  {
​
​
    public static void main(String[] args) {
        String str1 = "BBC ABCDAB ABCDABCDABDE";
        String str2 = "ABCDABD";
        int[] next = kmpNext(str2);
        int i = kmpSearch(str1, str2, next);
        System.out.println(i);
​
    }
​
    public static int kmpSearch(String str1,String str2,int[] next){
        //遍历
        for (int i = 0,j=0; i < str1.length(); i++) {
            //两个字符不相等的情况下, 改变j的位置
            //核心修改
            while (j>0 && str1.charAt(i) != str2.charAt(j) ){
                j = next[j-1];
            }
​
            //判断,如果字符相等,j移动
            if(str1.charAt(i) == str2.charAt(j)){
                j++;
            }
            //如果j == str2.length,则说明完成了
            if(j == str2.length()){
                return i - j +1; // 因为最后一次遍历,i并没有++, 所以需要+1
            }
        }
        return -1;
    }
​
​
    public static int[] kmpNext(String dest){
        //创建一个next 数组保存部分匹配值
        int[] next = new int[dest.length()];
        next[0] = 0; //sh如果字符串长度为1,部分匹配值就是0
        for (int i=1,j=0; i <dest.length() ; i++) { //i=1, 从1下标开始, 因为前面0已经设置了 ,j 代表的是匹配值
            //当dest.charAt(i) != dest.charAt(j)时,需要从next[j-1]获取新的j
            //直到dest.charAt(i) == dest.charAt(j)才退出
            while (j>0 && dest.charAt(i) != dest.charAt(j)){
                j = next[j-1]; //取上一个j的匹配值
            }
            if(dest.charAt(i) == dest.charAt(j)){
                j++;
            }
            next[i] = j;
        }
        return next;
    }
​
}
​
贪心算法 
应用场景 
集合覆盖问题:

 	假设存在下面需要付费的广播台，以及广播台信号可以覆盖的地区。 如何选择最少的广播台，让所有的地区 都可以接收到信号 

1574732762330

贪心算法介绍 
贪婪算法(贪心算法)是指在对问题进行求解时，在每一步选择中都采取最好或者最优(即最有利)的选择，从而 希望能够导致结果是最好或者最优的算法 

贪婪算法所得到的结果不一定是最优的结果(有时候会是最优解)，但是都是相对近似(接近)最优解的结果 

贪心算法最佳应用-集合覆盖 
假设存在如下表的需要付费的广播台，以及广播台信号可以覆盖的地区。 如何选择最少的广播台，让所有 的地区都可以接收到信号 

1574732762330

思路分析
 如何找出覆盖所有地区的广播台的集合呢，使用穷举法实现,列出每个可能的广播台的集合，这被称为幂集。假 设总的有 n 个广播台，则广播台的组合总共有

	 2ⁿ -1 个,假设每秒可以计算 10 个子集， 如图: 

1574732878895

 

使用贪婪算法，效率高: 

目前并没有算法可以快速计算得到准备的值， 使用贪婪算法，则可以得到非常接近的解，并且效率高。选择 策略上，因为需要覆盖全部地区的最小集合: 

遍历所有的广播电台, 找到一个覆盖了最多未覆盖的地区的电台(此电台可能包含一些已覆盖的地区，但没有关 系）

将这个电台加入到一个集合中(比如 ArrayList), 想办法把该电台覆盖的地区在下次比较时去掉。 

重复第 1 步直到覆盖了全部的地区 

 

分析的图解

1574732982352

代码实现
package com.yanlaoge.greedy;
​
import javax.sound.midi.Soundbank;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.HashSet;
import java.util.Map;
​
/**
 * @ClassName: GreedyAlogrithm
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/26 7:51
 **/
public class GreedyAlogrithm {
    public static void main(String[] args) {
        //创建电台,放入到map
        Map<String, HashSet<String>> broadcasts = new HashMap<>();
        //将电台放入map
        HashSet<String> hashSet1 = new HashSet<>();
        hashSet1.add("北京");
        hashSet1.add("上海");
        hashSet1.add("天津");
​
        HashSet<String> hashSet2 = new HashSet<>();
        hashSet2.add("广州");
        hashSet2.add("北京");
        hashSet2.add("深圳");
​
        HashSet<String> hashSet3 = new HashSet<>();
        hashSet3.add("成都");
        hashSet3.add("上海");
        hashSet3.add("深圳");
​
        HashSet<String> hashSet4 = new HashSet<>();
        hashSet4.add("上海");
        hashSet4.add("天津");
​
        HashSet<String> hashSet5 = new HashSet<>();
        hashSet5.add("杭州");
        hashSet5.add("大连");
​
        //放入map
        broadcasts.put("k1",hashSet1);
        broadcasts.put("k2",hashSet2);
        broadcasts.put("k3",hashSet3);
        broadcasts.put("k4",hashSet4);
        broadcasts.put("k5",hashSet5);
​
        //准备一个存放所有地区的set
        HashSet<String> allAreas = new HashSet<>();
        allAreas.add("北京");
        allAreas.add("天津");
        allAreas.add("上海");
        allAreas.add("广州");
        allAreas.add("深圳");
        allAreas.add("成都");
        allAreas.add("杭州");
        allAreas.add("大连");
​
        //创建一个list集合, 存放选择的电台
        ArrayList<String> selects = new ArrayList<>();
​
        //定义一个临时集合, 在遍历过程中,存放遍历过程中的电台覆盖的地区和当前还没有覆盖的地区的交集
        HashSet<String> tempSet = new HashSet<>();
        //定义一个maxKey,保存在一次遍历过程中,能够覆盖最大未覆盖地区对应的key
        //如果maxKey不为null,就假如到selects里面
        String maxKey = null;
​
        //开始处理
        while (allAreas.size() > 0){
            //每次处理时都要清空
            maxKey = null;
            //取出电台
            for (String key : broadcasts.keySet()){
                //每次都需要情况temp
                tempSet.clear();
                HashSet<String> areas = broadcasts.get(key);
                tempSet.addAll(areas);
                //球 tempset 和 allAreas的交集
                tempSet.retainAll(allAreas);
                //如果当前这个集合包含的为覆盖地区的数量,比maxKey指向的结合的地区还多,就重新设置maxKey
                //核心 tempSet.size() > broadcasts.get(maxKey).size()
                //每次选择最优的
                if(tempSet.size() > 0 && (maxKey == null || tempSet.size() > broadcasts.get(maxKey).size()  )){
                    maxKey = key;
                }
            }
​
            if(maxKey != null){
                //将maxKey添加到选中的电台
                selects.add(maxKey);
                //删除已经选中的
                allAreas.rem oveAll(broadcasts.get(maxKey));
            }
        }
        System.out.println("结果: "+selects);
    }
}
​
贪心算法注意事项和细节 
贪婪算法所得到的结果不一定是最优的结果(有时候会是最优解)，但是都是相对近似(接近)最优解的结果 

比如上题的算法选出的是 K1, K2, K3, K5，符合覆盖了全部的地区 

但是我们发现 K2, K3,K4,K5 也可以覆盖全部地区，如果 K2 的使用成本低于 K1,那么我们上题的 K1, K2, K3, K5 虽然是满足条件，但是并不是最优的. 

普里姆算法
应用场景 
 修路问题 

1574741624922

有胜利乡有 7 个村庄(A, B, C, D, E, F, G) ，现在需要修路把 7 个村庄连通 

各个村庄的距离用边线表示(权) ，比如 A – B 距离 5 公里

问：

	如何修路保证各个村庄都能连通，并且总的修建公路总里程最短?

思路: 

	将 10 条边，连接即可，但是总的里程数不是最小. 正确的思路，就是尽可能的选择少的路线，并且每条路线最小，保证总里程数最少. 

最小生成树 
 修路问题本质就是就是最小生成树问题， 先介绍一下最小生成树(Minimum Cost Spanning Tree)，简称 MST。 给定一个带权的无向连通图,如何选取一棵生成树,使树上所有边上权的总和为最小,这叫最小生成树

N 个顶点，一定有 N-1 条边 

包含全部顶点 

N-1 条边都在图中

求最小生成树的算法主要是普里姆算法和克鲁斯卡尔算法 

1574750006737

普里姆算法介绍 
 普利姆(Prim)算法求最小生成树，也就是在包含 n 个顶点的连通图中，找出只有(n-1)条边包含所有 n 个顶点的 连通子图，也就是所谓的极小连通子图 普利姆的算法如下 

设 G=(V,E)是连通网，T=(U,D)是最小生成树，V,U 是顶点集合，E,D 是边的集合

若从顶点 u 开始构造最小生成树，则从集合 V 中取出顶点 u 放入集合 U 中，标记顶点 v 的 visited[u]=1 

若集合 U 中顶点 ui 与集合 V-U 中的顶点 vj 之间存在边，则寻找这些边中权值最小的边，但不能构成回路，将 顶点 vj 加入集合 U 中，将边（ui,vj）加入集合 D 中，标记 visited[vj]=1 

重复步骤②，直到 U 与 V 相等，即所有顶点都被标记为访问过，此时 D 中有 n-1 条边 

提示: 单独看步骤很难理解，我们通过代码来讲解，比较好理解. 

图解普利姆算法 

1574750062004

普里姆算法最佳实践(修路问题) 
1574741624922

有胜利乡有 7 个村庄(A, B, C, D, E, F, G) ，现在需要修路把 7 个村庄连通

各个村庄的距离用边线表示(权) ，比如 A – B 距离 5 公里 

问：如何修路保证各个村庄都能连通，并且总的修建公路总里程最短?

思路分析
首先创建一个邻接矩阵的图,图类 有多少个顶点,顶点与其他顶点的权重,也就是一个二维数组

准备工作

需要一个数组,记录顶点是否访问

需要一个minWeight记录每次循环获取的最小权重值

需要2个变量, 当minweight重新赋值时,需要记录他的坐标

将当前顶点置为已访问

prim算法的结果是n -1 一次,  所以我们要循环n-1,每次都找出一个权重最小的

以当前节点,对比其他没有访问的节点, 如果这个值小于minWeight就重新赋值,直到循环结束

根据坐标打印节点

代码实现 
package com.yanlaoge.prim;
​
import javax.sound.midi.Soundbank;
import java.time.chrono.IsoChronology;
import java.util.Arrays;
import java.util.GregorianCalendar;
​
/**
 * @ClassName: PrimAlogrithm
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/26 9:44
 **/
public class PrimAlogrithm {
    public static void main(String[] args) {
        char[] data = new char[]{'A','B','C','D','E','F','G'};
        int verxs = data.length;
        //1000表示不连通
        int[][] weight = new int[][]{
                {10000,5,7,10000,10000,10000,2},
                {5,10000,10000,9,10000,10000,3},
                {7,10000,10000,10000,8,10000,10000},
                {10000,9,10000,10000,10000,4,10000},
                {10000,10000,8,10000,10000,5,4},
                {10000,10000,10000,4,5,10000,6},
                {2,3,10000,10000,4,6,10000}
        };
        //创建MGruph对象
        MGraph mGraph = new MGraph(verxs);
        //创建一个MinTree对象
        MinTree minTree = new MinTree();
        minTree.createGraph(mGraph,verxs,data,weight);
        minTree.show(mGraph);
        minTree.prim(mGraph,1);
    }
}
​
class MinTree{
​
    /**
     * @Description:  创建邻接矩阵
     * @Date:  2019/11/26
     * @Param: graph 图对象
     * @Param: vertx 图对应的顶点个数
     * @Param: data  图的各个顶点的值
     * @Param: weight 图的邻接矩阵
     * @return:  void
     */
    public void createGraph(MGraph graph, int verxs, char[] data, int[][] weight){
        int i , j ;
        for (i = 0;i< verxs;i++){
            graph.data[i] = data[i];
            for(j = 0;j <verxs ;j++){
                graph.weight[i][j] = weight[i][j];
            }
        }
    }
​
    public void show(MGraph graph){
        for (int[] link : graph.weight){
            System.out.println(Arrays.toString(link));
        }
    }
​
    /**
     * @Description:  得到最小生成树
     * @Date:  2019/11/26
     * @Param: graph 图
     * @Param: v 起始顶点
     * @return:  void
     */
    public void prim(MGraph graph,int v){
        //创建一个数组,记录已经访问的节点
        int[] visited = new int[graph.verxs];
        //标记当前节点,置为已访问
        visited[v] = 1;
        //定义一个存储当前最小的边
        int minWeight = 10000;
        //保存下标
        int h1 = 0;
        int h2 = 0;
        //因为prim 算法的结果是 顶点-1 条边, 所以我们需要循环 顶点-1 次,每次得出的就是每天边
        for (int k = 1;k<graph.verxs ; k++) {
            //循环遍历,看那条边离节点近
            for (int i = 0; i < graph.verxs; i++) {
                for (int j = 0; j < graph.verxs; j++) {
                    if(visited[i] == 1 && visited[j] == 0 && graph.weight[i][j] < minWeight){
                        minWeight = graph.weight[i][j];
                        h1 = i;
                        h2 = j;
                    }
                }
            }
            //如果找到,就将这个节点保存并输出
            System.out.println("边<"+graph.data[h1]+","+graph.data[h2]+"> 权值 : "+ minWeight);
            //输出完之后,需要将h2置为已访问
            visited[h2] = 1;
            //重置minWeight,下次循环使用
            minWeight = 10000;
        }
    }
​
​
}
​
class MGraph{
    int verxs; // 顶点个数
    char[] data; // 节点值
    int[][] weight; //存放边,  邻接矩阵
​
    public MGraph(int n){
        this.verxs = n;
        data = new char[n];
        weight = new int[n][n];
    }
​
    @Override
    public String toString() {
        return "MGraph{" +
                "verxs=" + verxs +
                ", data=" + Arrays.toString(data) +
                ", weight=" + Arrays.toString(weight) +
                '}';
    }
}
​
克鲁斯卡尔算法
应用场景-公交站问题 
1574816775960

某城市新增 7 个站点(A, B, C, D, E, F, G) ，现在需要修路把 7 个站点连通

各个站点的距离用边线表示(权) ，比如 A – B 距离 12 公里 

问：如何修路保证各个站点都能连通，并且总的修建公路总里程最短? 

克鲁斯卡尔算法介绍 
克鲁斯卡尔(Kruskal)算法，是用来求加权连通图的最小生成树的算法。 

基本思想：按照权值从小到大的顺序选择 n-1 条边，并保证这 n-1 条边不构成回路 

具体做法：首先构造一个只含 n 个顶点的森林，然后依权值从小到大从连通网中选择边加入到森林中，并使森 林中不产生回路，直至森林变成一棵树为止 

克鲁斯卡尔算法图解说明 
 以城市公交站问题来图解说明 克鲁斯卡尔算法的原理和步骤： 

 在含有 n 个顶点的连通图中选择 n-1 条边，构成一棵极小连通子图，并使该连通子图中 n-1 条边上权值之和达到 最小，则称其为连通网的最小生成树。 

1574817704386

 例如，对于如上图 G4 所示的连通网可以有多棵权值总和不相同的生成树 

1574817721141

 以上图 G4 为例，来对克鲁斯卡尔进行演示(假设，用数组 R 保存最小生成树结果)。 

1574817909995

1574817925056

 第 1 步：将<E,F>边加入 R 中。 

	边<E,F>的权值最小，因此将它加入到最小生成树结果 R 中。 

第 2 步：将边<C,D>加入 R 中。 

	上一步操作之后，边<C,D>的权值最小，因此将它加入到最小生成树结果 R 中。 

第 3 步：将边<D,E>加入 R 中。 

	上一步操作之后，边的<D,E>权值最小，因此将它加入到最小生成树结果 R 中。

第 4 步：将边<B,F>加入 R 中。 

	上一步操作之后，边的<C,E>权值最小，但会<C,E>和已有的边构成回路；因此，跳过边<C,E>。同理，跳 过边<C,F>。将边<B,F>加入到最小生成树结果 R 中

 第 5 步：将边<E,G>加入 R 中。 

	上一步操作之后，边<E,G>的权值最小，因此将它加入到最小生成树结果 R 中。

 第 6 步：将边<A,B>加入 R 中。 

	上一步操作之后，边<F,G>的权值最小，但<F,G>会和已有的边构成回路；因此，跳过边<F,G>。同理，跳 过边<B,C>。将<A,B>边加入到最小生成树结果 R 中。 

此时，最小生成树构造完成！它包括的边依次是：   <E,F>  <C,D>  <D,E> <B,F> <E,G> <A,B> 。

克鲁斯卡尔算法分析
  根据前面介绍的克鲁斯卡尔算法的基本思想和做法，我们能够了解到，克鲁斯卡尔算法重点需要解决的以下两个问 题： 

	问题一 对图的所有边按照权值大小进行排序。 

	问题二 将边添加到最小生成树中时，怎么样判断是否形成了回路。 

问题一很好解决，采用排序算法进行排序即可。 

问题二，处理方式是：记录顶点在"最小生成树"中的终点，顶点的终点是"在最小生成树中与它连通的最大顶点"。 然后每次需要将一条边添加到最小生存树时，判断该边的两个顶点的终点是否重合，重合的话则会构成回路。 

如何判断是否构成回路

1574818420503

在将<E,F><C,D><D,E> 加入到最小生成树R之中后,

C的终点是F

D的终点是F

E的终点是F

F的终点是F

 关于终点的说明： 

就是将所有顶点按照从小到大的顺序排列好之后；某个顶点的终点就是"与它连通的最大顶点"。 2

因此，接下来，虽然是权值最小的边。但是 C 和 E 的终点都是 F，即它们的终点相同，因此，将 加入最小生成树的话，会形成回路。这就是判断回路的方式。也就是说，我们加入的边的两个顶点不能都指向同一 个终点，否则将构成回路。【后面有代码说明】 

克鲁斯卡尔最佳实践-公交站问题 
 看一个公交站问题： 

有北京有新增 7 个站点(A, B, C, D, E, F, G) ，现在需要修路把 7 个站点连通 

各个站点的距离用边线表示(权) ，比如 A – B 距离 12 公里 

问：如何修路保证各个站点都能连通，并且总的修建公路总里程最短? 

代码实现

package com.yanlaoge.kruskal;
​
import javax.sound.midi.Soundbank;
import javax.swing.plaf.basic.BasicSplitPaneUI;
import javax.swing.text.EditorKit;
import java.rmi.MarshalException;
import java.security.spec.ECGenParameterSpec;
import java.util.Arrays;
​
/**
 * @ClassName: KruskalCase
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/26 15:39
 **/
public class KruskalCase {
​
    private int edgeNum;  // 边的个数
    private char[] vertexs; // 顶点数组
    private int[][] matrix;  // 邻接矩阵
    private static final int INF = Integer.MAX_VALUE;
​
    public static void main(String[] args) {
        char[] vertexs = new char[]{'A','B','C','D','E','F','G'};
        int[][] matrix = {
                {0,12,INF,INF,INF,16,14},
                {12,0,10,INF,INF,7,INF},
                {INF,10,0,3,5,6,INF},
                {INF,INF,3,0,4,INF,INF},
                {INF,INF,5,4,0,2,8},
                {16,7,6,INF,2,0,9},
                {14,INF,INF,INF,8,9,0}
        };
​
        KruskalCase kruskalCase = new KruskalCase(vertexs, matrix);
        kruskalCase.showMatrix();
​
//        EData[] edges = kruskalCase.getEdges();
//        System.out.println(Arrays.toString(edges));
//        kruskalCase.sortEdges(edges);
//        System.out.println("排序之后");
//        System.out.println(Arrays.toString(edges));
​
        kruskalCase.kruskal();
    }
​
    public void kruskal(){
        //准备
        int index = 0; // 表示最后结果的数组的索引
        int[] ends = new int[edgeNum]; // 用于保存"已有最小生成树" 中每个顶点在最小生成树中的终点
        //创建结果集
        EData[] res = new EData[edgeNum];
        //获取图中 所有边的集合,
        EData[] edges = getEdges();
        System.out.println(Arrays.toString(edges));
        //进行排序
        sortEdges(edges);
//        System.out.println(Arrays.toString(edges));
        //遍历edges数组,将边值最小的添加到最小生成树,在添加时,判时是否为回路,
        for (int i = 0; i <edgeNum; i++) {
            //获取第一条边的顶点(起点)
            int p1 = getPostion(edges[i].start);
            //获取第一条边的第二个顶点
            int p2 = getPostion(edges[i].end);
            //获取第一个顶点在ends数组中的终点
            int m = getEnd(ends, p1);
            //获取第二个顶点在ends数组中的终点
            int n = getEnd(ends, p2);
            //判断两个终点是否相同,也就是是否构成回路
            if(m != n) {
                //如果不相同就
                //修改m的终点为n  例如: <E,F> [0,0,0,0,5,0,0,0,0,0,0]  5 代表的是n
                //不用设置m的终点, 因为在获取end时,做了判断, 如果为0就返回自身
                ends[m] = n;
                // 添加到到结果集
                res[index++] = edges[i];
            }
        }
​
        System.out.println("结果: " + Arrays.toString(res));
​
    }
​
    /**
     * @Description:  对边进行排序
     * @Date:  2019/11/26
     * @Param: [edatas]
     * @return:  void
     */
    private void sortEdges(EData[] edatas){
        for (int i = 0; i < edatas.length -1; i++) {
            for (int j = 0; j < edatas.length -1 -i; j++) {
                if(edatas[j].weight > edatas[j+1].weight){
                    EData temp = edatas[j];
                    edatas[j] = edatas[j+1];
                    edatas[j+1] = temp;
                }
            }
        }
    }
​
    /**
     * @Description:  获取图中额边,放到EData[] 数组中
     * @Date:  2019/11/26
     * @Param: []
     * @return:  com.yanlaoge.kruskal.EData[]
     */
    public EData[] getEdges(){
        //创建一个个数组,存放
        EData[] edges = new EData[edgeNum];
        //数组的下标
        int index = 0;
        for (int i = 0; i <matrix.length; i++) {
            for (int j = i+1; j < matrix.length; j++) { // i+1 不和自己比较
                if(matrix[i][j] != INF){
                    edges[index++] = new EData(vertexs[i], vertexs[j],matrix[i][j]);
                }
            }
        }
​
        return edges;
    }
​
​
    /**
     * @Description:  获取下标为i的顶点的终点,用于判断终点是否相同
     * @Date:  2019/11/26
     * @Param: ends 数组记录的是各个顶点对应的终点是哪个,ends数组在遍历中,逐步形成
     * @Param: i  顶点对应的下标
     * @return:  int
     */
    private int getEnd(int[] ends, int i){
        while (ends[i] != 0){
            i = ends[i];
        }
        return i;
    }
​
    /**
     * @Description:  根据传入的顶点,返回顶点的下边,找不到返回-1
     * @Date:  2019/11/26
     * @Param: [ch]
     * @return:  int
     */
    public int getPostion(char ch){
        for (int i = 0; i < vertexs.length; i++) {
            if(vertexs[i] == ch){
                return i;
            }
        }
        return  -1;
    }
​
    /**
     * @Description:  初始化工作
     * @Date:  2019/11/26
     * @Param: [vertexs, martrix]
     * @return:
     */
    public KruskalCase(char[] vertexs,int[][] martrix){
        int len = vertexs.length;
        this.vertexs  = new char[len];
        //初始化顶点数组
        for (int i = 0; i < len; i++) {
            this.vertexs[i] = vertexs[i];
        }
​
        //初始化邻接矩阵
        this.matrix = new int[len][len];
        for (int i = 0; i < len; i++) {
            for (int j = 0; j < len; j++) {
                this.matrix[i][j] = martrix[i][j];
            }
        }
​
        //统计边
        for (int i = 0; i < len; i++) {
            for (int j = i+1; j < len; j++) {
                if(this.matrix[i][j] != INF){
                    this.edgeNum ++;
                }
            }
        }
    }
​
    /**
     * @Description:  显示临街矩阵
     * @Date:  2019/11/26
     * @Param: []
     * @return:  void
     */
    public void showMatrix(){
        for (int i = 0; i < vertexs.length; i++) {
            for (int j = 0; j < vertexs.length; j++) {
                System.out.printf("%12d",matrix[i][j]);
            }
            System.out.println();
        }
    }
}
​
​
class EData{
    char start;
    char end;
    int weight;
​
    public EData(char start, char end, int weight) {
        this.start = start;
        this.end = end;
        this.weight = weight;
    }
​
    @Override
    public String toString() {
        return "EData{" +
                "<" + start +
                ", " + end +
                "> = " + weight +
                '}';
    }
}
迪杰斯特拉算法
应用场景-最短路径问题 
 看一个应用场景和问题： 

1574838925904

战争时期，胜利乡有 7 个村庄(A, B, C, D, E, F, G) ，现在有六个邮差，从 G 点出发，需要分别把邮件分别送到 A, B, C , D, E, F 六个村庄 

各个村庄的距离用边线表示(权) ，比如 A – B 距离 5 公里 

问：如何计算出 G 村庄到 其它各个村庄的最短距离? 4) 如果从其它点出发到各个点的最短距离又是多少? 

迪杰斯特拉(Dijkstra)算法介绍 
 	迪杰斯特拉(Dijkstra)算法是典型最短路径算法，用于计算一个结点到其他结点的最短路径。它的主要特点是以 起始点为中心向外层层扩展(广度优先搜索思想)，直到扩展到终点为止。

 

迪杰斯特拉(Dijkstra)算法过程 
设置出发顶点为 v，顶点集合 V{v1,v2,vi...}，v 到 V 中各顶点的距离构成距离集合 Dis，Dis{d1,d2,di...}，Dis 集合记录着 v 到图中各顶点的距离(到自身可以看作 0，v 到 vi 距离对应为 di)

从 Dis 中选择值最小的 di 并移出 Dis 集合，同时移出 V 集合中对应的顶点 vi，此时的 v 到 vi 即为最短路径 

更新 Dis 集合，更新规则为：比较 v 到 V 集合中顶点的距离值，与 v 通过 vi 到 V 集合中顶点的距离值，保留 值较小的一个(同时也应该更新顶点的前驱节点为 vi，表明是通过 vi 到达的) 

重复执行两步骤，直到最短路径顶点为目标顶点即可结束 

迪杰斯特拉(Dijkstra)算法最佳应用-最短路径 
1574838925904

战争时期，胜利乡有 7 个村庄(A, B, C, D, E, F, G) ，现在有六个邮差，从 G 点出发，需要分别把邮件分别送到 A, B, C , D, E, F 六个村庄

各个村庄的距离用边线表示(权) ，比如 A – B 距离 5 公里 

问：如何计算出 G 村庄到 其它各个村庄的最短距离?

如果从其它点出发到各个点的最短距离又是多少? 

使用图解的方式分析了迪杰斯特拉(Dijkstra)算法 思路 

思路图解
1574839064775

创建一个类,   包含书否访问数组,  前驱节点数组,  顶点距离数组, 三个数组都是动态修改的,每次顶点访问时,如果有更优的值就修改

访问数组:  记录顶点是否访问

前驱节点: 保存每个节点 到自己的最短的上一个节点. 每次更新节点信息时,都有可能会修改.

顶点距离数组:  记录出发顶点到其他所有顶点的距离,每次更新节点信息, 如果找到更近的会修改,最后的结果也就是这个数组

指点一个起始点,遍历该起始点的连接顶点信息

设置起始顶点到他所能连接顶点对应的数组信息 例如: 他所 能连接的顶点 的 前驱的节点 就指向 起始顶点, 

当前距离 = 获取出发顶点到index顶点的距离   +  从index顶点到当前遍历的顶点的距离

如果 当前距离 小于 出发顶点到当前遍历节点的距离, 就更新   数组信息

更新当前遍历顶点的前驱节点为出发顶点

更新出发顶点到当前遍历顶点的距离  为 当前距离

当起始节点的所有能到的顶点访问完之后, 从访问数组中找到一个最小并且没有访问的顶点, 继续执行(3)步,当然,其中的起始顶点就变为当前新的顶点

通过不断的循环,最后 顶点距离的数组就是结果

代码实现
package com.yanlaoge.dijkstra;

import java.awt.geom.Area;
import java.rmi.MarshalException;
import java.text.SimpleDateFormat;
import java.util.Arrays;

/**
 * @ClassName: DijkstraAlgorithm
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/27 9:22
 **/
public class DijkstraAlgorithm {
    public static void main(String[] args) {
        char[] vertexs ={'A','B','C','D','E','F','G'};
        int[][] matrix = new int[vertexs.length][vertexs.length];
        final int N = 65535;
        matrix[0] = new int[]{N,5,7,N,N,N,2};
        matrix[1] = new int[]{5,N,N,9,N,N,3};
        matrix[2] = new int[]{7,N,N,N,8,N,N};
        matrix[3] = new int[]{N,9,N,N,N,4,N};
        matrix[4] = new int[]{N,N,8,N,N,5,4};
        matrix[5] = new int[]{N,N,N,4,5,N,6};
        matrix[6] = new int[]{2,3,N,N,4,6,N};

        Graph graph = new Graph(vertexs, matrix);
        graph.show();
        graph.dsj(6);
        graph.showDijkstra();
    }
}

class Graph{
    private char[] vertexs;
    private int[][] matrix;
    private  VisitedVertex vv;

    public Graph(char[] vertexs, int[][] matrix){
        this.vertexs = vertexs;
        this.matrix = matrix;
    }

    public void show(){
        for (int[] link : matrix) {
            System.out.println(Arrays.toString(link));
        }
    }

    public void showDijkstra(){
        vv.show();
    }

    /**
     * @Description:  迪杰斯特拉
     * @Date:  2019/11/27
     * @Param: [index]
     * @return:  void
     */
    public void dsj(int index){
        vv = new VisitedVertex(vertexs.length, index);
        //更新当前节点
        update(index);
        //循环遍历所有顶点
        for (int i = 0; i <vertexs.length ; i++) {
            //获取新的访问顶点
            index = vv.updateArr();
            //更新节点
            update(index);
        }
        
    }

    /**
     * @Description:  更新顶点信息
     * @Date:  2019/11/27
     * @Param: [index]
     * @return:  void
     */
    private void update(int index){
        int len =0;
        //遍历邻接矩阵matrix[index] 行
        for (int j=0;j< matrix[index].length;j++){
            //出发顶点到index顶点的距离 +  从index顶点到j顶点的距离之和
            len = vv.getDis(index) + matrix[index][j];
            //如果j顶点没有被访问过,并且 len 小于出发 顶点到j顶点的距离,就需要更新
            if(!vv.in(j) && len < vv.getDis(j)){
                vv.updatePre(j,index); // 更新j顶点的前驱节点为j
                vv.updateDis(j,len); // 更新出发顶点到j点的距离
            }
        }
    }
}

class VisitedVertex{
    //记录各个顶点是否访问过, 1表示访问过, 0,未访问
    public int[] alread_arr;
    //每个下标对应的值未前一个顶点的下标,
    public int[] pre_visited;
    //记录出发顶点到其他所有顶点的距离
    public int[] dis;

    /**
     * @Description: 初始化
     * @Date:  2019/11/27
     * @Param: lenght 顶点个数
     * @Param: index  出发顶点
     * @return:
     */
    public VisitedVertex(int length,int index){
        alread_arr = new int[length];
        pre_visited = new int[length];
        dis = new int[length];
        //初始化
        Arrays.fill(dis,65535);
        //设置出发顶点已被访问
        alread_arr[index] = 1;
        //将自己设为0
        dis[index] = 0;
    }


    /**
     * @Description:  判断顶点是否被访问
     * @Date:  2019/11/27
     * @Param: [index]
     * @return:  boolean
     */
    public boolean in(int index){
        return alread_arr[index] == 1;
    }
    
    /**
     * @Description:  更新出发顶点到index顶点距离
     * @Date:  2019/11/27
     * @Param: [index, len]
     * @return:  void
     */
    public void updateDis(int index , int len){
        dis[index] = len;
    } 
    
    /**
     * @Description:  更新pre这个顶点的前驱顶点为index顶点
     * @Date:  2019/11/27
     * @Param: [pre, index]
     * @return:  void
     */
    public void updatePre(int pre , int index){
        pre_visited[index] = pre;
    }

    /**
     * @Description:  返回出发顶点到index 的距离
     * @Date:  2019/11/27
     * @Param: [index]
     * @return:  int
     */
    public int getDis(int index){
        return dis[index];
    }

    /**
     * @Description:  继续选择并返回新的访问顶点,比如G完了之后,  就是A最为新的顶点访问
     * @Date:  2019/11/27
     * @Param: []
     * @return:  int
     */
    public int updateArr(){
        int min = 65535,index = 0;
        //遍历已访问数组,查找没有访问的,并且值小于min
        //循环结束,就找到了最小值
        for (int i = 0; i < alread_arr.length; i++) {
            if(alread_arr[i] ==0 && getDis(i) < min){
                min = dis[i];
                index = i;
            }
        }
        //取出之后,置为已访问
        alread_arr[index] = 1;
        return index;
    }


    public void show(){
        System.out.println("=========================");
        System.out.println(Arrays.toString(alread_arr));
        System.out.println(Arrays.toString(pre_visited));
//        System.out.println(" = "+Arrays.toString(dis));
        char[] vertexs ={'A','B','C','D','E','F','G'};
        for (int i = 0; i <vertexs.length; i++) {
            System.out.print(vertexs[i]+"("+dis[i]+") ");
        }
    }
}

弗洛伊德算法
弗洛伊德(Floyd)算法介绍 
和 Dijkstra 算法一样，弗洛伊德(Floyd)算法也是一种用于寻找给定的加权图中顶点间最短路径的算法。该算法 名称以创始人之一、1978 年图灵奖获得者、斯坦福大学计算机科学系教授罗伯特·弗洛伊德命名

弗洛伊德算法(Floyd)计算图中各个顶点之间的最短路径 

迪杰斯特拉算法用于计算图中某一个顶点到其他顶点的最短路径。 

弗洛伊德算法 VS 迪杰斯特拉算法：迪杰斯特拉算法通过选定的被访问顶点，求出从出发访问顶点到其他顶点 的最短路径；弗洛伊德算法中每一个顶点都是出发访问点，所以需要将每一个顶点看做被访问顶点，求出从每 一个顶点到其他顶点的最短路径。 

弗洛伊德(Floyd)算法图解分析 
	设置顶点 vi 到顶点 vk 的最短路径已知为 Lik，顶点 vk 到 vj 的最短路径已知为 Lkj，顶点 vi 到 vj 的路径为 Lij， 则 vi 到 vj 的最短路径为：min((Lik+Lkj),Lij)，vk 的取值为图中所有顶点，则可获得 vi 到 vj 的最短路径

至于 vi 到 vk 的最短路径 Lik 或者 vk 到 vj 的最短路径 Lkj，是以同样的方式获得 

图解

1574849914100

1574849932049

 弗洛伊德算法的步骤： 

	第一轮循环中，以 A(下标为：0)作为中间顶点【即把 A 作为中间顶点的所有情况都进行遍历, 就会得到更新距离表 和 前驱关系】， 距离表和前驱关系更新为： 

1574850821605

 分析如下： 

	以 A 顶点作为中间顶点是，B->A->C 的距离由 N->9，同理 C 到 B；C->A->G 的距离由 N->12，同理 G 到 C

更换中间顶点，循环执行操作，直到所有顶点都作为中间顶点更新后，计算结束 

1574853033343

1574853097366

 
弗洛伊德(Floyd)算法最佳应用-最短路径 
1574853197202

胜利乡有 7 个村庄(A, B, C, D, E, F, G) 

各个村庄的距离用边线表示(权) ，比如 A – B 距离 5 公里 

问：如何计算出各村庄到 其它各村庄的最短距离? 

package com.yanlaoge.floyd;

import java.security.spec.DSAGenParameterSpec;
import java.util.Arrays;

/**
 * @ClassName: FloydAlogrithm
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/27 16:11
 **/
public class FloydAlogrithm {
    public static void main(String[] args) {
        char[] vertex ={'A','B','C','D','E','F','G'};
        int[][] matrix = new int[vertex.length][vertex.length];
        final int N = 65535;
        matrix[0] = new int[]{0,5,7,N,N,N,2};
        matrix[1] = new int[]{5,0,N,9,N,N,3};
        matrix[2] = new int[]{7,N,0,N,8,N,N};
        matrix[3] = new int[]{N,9,N,0,N,4,N};
        matrix[4] = new int[]{N,N,8,N,0,5,4};
        matrix[5] = new int[]{N,N,N,4,5,0,6};
        matrix[6] = new int[]{2,3,N,N,4,6,0};
        Graph graph = new Graph(vertex.length, matrix, vertex);
        graph.floyd();
        graph.show();
    }
}

class Graph{
    private char[] vertex; //顶点数组
    private int[][] dis;   // 保存各个顶点出发到其他顶点的距离
    private int[][] pre;   // 保存到达目标的前驱顶点

    public Graph(int len ,int[][] matrix,char[] vertex){
        this.vertex = vertex;
        this.dis = matrix;
        this.pre = new int[len][len];
        //初始化pre表,默认值就是当前下标,也就是自己
        for (int i = 0; i < len; i++) {
            Arrays.fill(pre[i],i);
        }
    }

    /**
     * @Description:  弗洛伊德算法
     * @Date:  2019/11/27
     * @Param: []
     * @return:  void
     */
    public void floyd(){
        int len = 0; // 保存距离值
        //遍历中间顶点
        for (int k = 0 ; k< dis.length;k++){
            //遍历起始顶点
            for (int i = 0; i < dis.length; i++) {
                //遍历到达姐顶点
                for (int j = 0; j < dis.length; j++) {
                    //获取len
                    len = dis[i][k] + dis[k][j] ;// 从i求经过k的到j 路径值
                    //判断当前经过的路径值是否小于前一次值,如果小于, 就重新赋值
                    if(len < dis[i][j]){
                        //更新路径值
                        dis[i][j] = len;
                        //更新前驱表
                        pre[i][j] = pre[k][j];
                    }
                }
            }
        }
    }


    /**
     * @Description:  显示
     * @Date:  2019/11/27
     * @Param: []
     * @return:  void
     */
    public void show(){
        char[] vertex ={'A','B','C','D','E','F','G'};
        for (int k = 0; k< dis.length; k++){
            for (int i = 0; i < dis.length; i++) {
                System.out.print(vertex[pre[k][i]] + " ");
            }
            System.out.println();
            for (int i = 0; i < dis.length; i++) {
                System.out.print("("+vertex[k]+"到"+vertex[i]+"路径"+dis[k][i]+ ") ");
            }
            System.out.println();
            System.out.println();
        }
    }
}
马踏棋盘算法
马踏棋盘算法介绍
马踏棋盘算法也被称为骑士周游问题

将马随机放在国际象棋的 8×8 棋盘 Board0～7的某个方格中，马按走棋规则(马走日字)进行移动。要求 每个方格只进入一次，走遍棋盘上全部 64 个方格 

游戏演示: http://www.4399.com/flash/146267_2.htm 

1574908564899

马踏棋盘算法分析
马踏棋盘问题(骑士周游问题)实际上是图的深度优先搜索(DFS)的应用。 

如果使用回溯（就是深度优先搜索）来解决，假如马儿踏了 53 个点，如图：走到了第 53 个，坐标（1,0），发 现已经走到尽头，没办法，那就只能回退了，查看其他的路径，就在棋盘上不停的回溯…… 

思路分析
1574908652451

 

创建棋盘,也就是一个二维数组

将当前位置置为已访问, 并且设置步数

然后根据当前位置, 查找出一个还可以走的步数的集合  next 

然后遍历next数组,  进行递归查找,  传入下一步时,需要+1  :  step +1

最后完成之后, 需要判断是否完成

判断步数step是否小于棋盘大小,并且,表示棋盘完成的变量为false

需要将当前位置重置, 也就是没有访问, 提现回溯

优化思路

分析第一种方式的问题，并使用贪心算法（greedyalgorithm）进行优化。解决马踏棋盘问题. 

	

	每次查找都得都是从下一个集合数量最少的开始

1574908674540

代码 实现 
package com.yanlaoge.horse;

import java.awt.*;
import java.util.ArrayList;
import java.util.Arrays;


/**
 * @ClassName: HorseChessboard
 * @Description:
 * @Author: niunan
 * @Create: 2019/11/27 19:20
 **/
public class HorseChessboard {
    private static int X; // 棋牌 列
    private static int Y; // 棋盘 行
    private static boolean[] visited; //记录棋盘格各个位置是否被访问
    private static boolean finished; // 标记棋盘所有位置是否都被访问

    public static void main(String[] args) {
        X = 8;
        Y = 8;
        int row = 1;
        int column = 1;
        int[][] chessborad = new int[X][Y];
        visited = new boolean[X * Y];
        long start = System.currentTimeMillis();
        traversalChessboard(chessborad,row-1,column-1,1);
        long end = System.currentTimeMillis();
        System.out.println("耗时: "+(end-start)+" ms");

        for (int[] rows : chessborad) {
            System.out.println(Arrays.toString(rows));
        }
    }

    /**
     * @Description:  骑士周游算法
     * @Date:  2019/11/28
     * @Param: chessboard 棋盘
     * @Param: row 当前步在棋盘的 行
     * @Param: column 当前步在棋盘的 列
     * @Param: step 第几步,初始为1
     * @return:  void
     */
    public static void traversalChessboard(int[][] chessboard,int row , int column,int step){
        //先将当前位置置为已访问
        chessboard[row][column] = step;
        //row * X + column  =  当前骑士的位置并置为已访问
        visited[row * X + column] = true;
        //获取当前位置可以走的部署
        ArrayList<Point> ps = next(new Point(column, row));
        //优化: 对当前位置下一个位置的数组,进行进行非递减排序;
        //贪心算法:  每个取最少的进行
        sort(ps);
        //循环遍历可以走的位置
        while (!ps.isEmpty()) {
            //如果位置没有访问过,就递归访问
            //取出一个位置
            Point p = ps.remove(0);
            //判断是否访问
            if(!visited[p.y * X + p.x]){
                traversalChessboard(chessboard,p.y,p.x, step+1);
            }
        }
        //循环结束, 判断当前棋盘是否有效,
        //如果无效,将当前位置置为未访问
        //也就是需要回溯
        if(step < X*Y && !finished){
            chessboard[row][column] = 0;
            visited[row * X + column] = false;
        }else{
            finished = true;
        }
    }

    /**
     * @Description:  根据当前位置,计算马儿还能走哪些位置
     * @Date:  2019/11/27
     * @Param: [currPoint]
     * @return:  java.util.ArrayList<java.awt.Point>
     */
    public static ArrayList<Point> next(Point currPoint){
        //存放集合
        ArrayList<Point> ps = new ArrayList<>();
        Point p1 = new Point();
        //判断能否走5的位置
        if((p1.x = currPoint.x -2)>= 0 && (p1.y = currPoint.y -1)>=0 ){
            ps.add(new Point(p1));
        }
        //判断能否走6的位置
        if((p1.x = currPoint.x -1)>= 0 && (p1.y = currPoint.y -2)>=0 ){
            ps.add(new Point(p1));
        }
        //判断能否走7的位置
        if((p1.x = currPoint.x +1) < X && (p1.y = currPoint.y -2)>=0 ){
            ps.add(new Point(p1));
        }
        //判断能否走0的位置
        if((p1.x = currPoint.x +2) < X && (p1.y = currPoint.y -1)>=0 ){
            ps.add(new Point(p1));
        }
        //判断能否走1的位置
        if((p1.x = currPoint.x +2) < X && (p1.y = currPoint.y +1) < Y ){
            ps.add(new Point(p1));
        }
        //判断能否走2的位置
        if((p1.x = currPoint.x +1) < X && (p1.y = currPoint.y +2) < Y ){
            ps.add(new Point(p1));
        }
        //判断能否走3的位置
        if((p1.x = currPoint.x -1)>=0 && (p1.y = currPoint.y +2) < Y ){
            ps.add(new Point(p1));
        }
        //判断能否走4的位置
        if((p1.x = currPoint.x -2)>=0 && (p1.y = currPoint.y +1) < Y ){
            ps.add(new Point(p1));
        }

        return ps;
    }

    /**
     * @Description:  根据当前这一步的下一步数组,就进行非递减排序
     * @Date:  2019/11/28
     * @Param: [ps]
     * @return:  void
     */
    public static void sort(ArrayList<Point> ps){
        ps.sort((Point o1, Point o2)->{
            int count1 = next(o1).size();
            int count2 = next(o2).size();
            if(count1 < count2){
                return -1;
            }else if( count1 ==count2){
                return 0;
            }else{
                return 1;
            }
        });
    }
}

