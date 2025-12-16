- 作者：FavourHong
- 邮箱：20170237402@mail.sdufe.edu.cn
- 公众号：虹鹄山庄


写在前面 {-}
===

关于 Markdown 及编辑器的知识可以参阅 [@sec:sec1]，需要注意的是 VScode 下载安装（@sec:sec6）；关于Pandoc的知识点可以参考[@sec:sec2]；剩下的部分需要讲了`pandoc--crossref` 在图片（[@sec:sec3]）、表格（@sec:sec4）和数学公式（[@sec:sec5]）四个方面的具体用法。

# Markdown 及编辑器 {#sec:sec1}

## Markdown 编辑器 —— VScode

关于 VScode，可以在其[官网](https://code.visualstudio.com/)下载；或使用「包管理器」一键安装`choco install vscode`。关于「包管理器」的具体使用，可以参阅我的个人公众号推文👉👉[虹鹄山庄 |「一行代码」打通软件的安装的所有需求：Windows 系统缺失的包管理器 Chocolatey](https://mp.weixin.qq.com/s/FpW6Wm-BZV7TvZt6A3T81A) （[备用地址 | 少数派](https://sspai.com/post/65933)）

### VScode 下载及安装 {#sec:sec6}

# Pandoc {#sec:sec2}

Pandoc 是加州大学伯克利分校哲学系教授 [John MacFarlane](https://johnmacfarlane.net/) 于2006年使用 Haskell 语言编写的一款跨平台、自由开源及命令行界面的标记语言转换工具。由于支持的格式众多，Pandoc 也被誉为文本转换界的「瑞士军刀」。点击[这里](https://pandoc.org/diagram.jpg)你将会看到那张著名 Pandoc 支持的文件格式图。

# 图片测试 {#sec:sec3}

## 图片一：本地图片

[@fig:fig_OLS]源于[连玉君老师课件](https://www.lianxh.cn/)

![OLS图解](.\OLS.png){#fig:fig_OLS}

## 图片二：网络图片

[@fig:fig_PRA]源于[Beck(2010) Big_Bad_Banks](https://doi.org/10.1111/j.1540-6261.2010.01589.x)；关于图床的知识请见[这里](https://sspai.com/post/65716)

![平行性假设](https://gitee.com/primary_rainbow/images20201215/raw/master/img/20210412185509.png){#fig:fig_PRA}


# 表格 {#sec:sec4}
## 表格一

[@tbl:des]为研究中的描述性统计。

:描述性统计 {#tbl:des}

| variable | N    | mean  | sd    | min   | p50   | max   |
| -------- | ---- | ----- | ----- | ----- | ----- | ----- |
| price    | 74   | 6165  | 2949  | 3291  | 5007  | 16000 |
| mpg      | 74   | 21.30 | 5.786 | 12    | 20    | 41    |
| rep78    | 69   | 3.406 | 0.990 | 1     | 3     | 5     |
| headroom | 74   | 2.993 | 0.846 | 1.500 | 3     | 5     |
| trunk    | 74   | 13.76 | 4.277 | 5     | 14    | 23    |
| weight   | 74   | 3019  | 777.2 | 1760  | 3190  | 4840  |
| length   | 74   | 187.9 | 22.27 | 142   | 192.5 | 233   |
| wlr      | 74   | 15.83 | 2.450 | 11.46 | 16.09 | 21.03 |
| mean len | 74   | 187.9 | 0     | 187.9 | 187.9 | 187.9 |
| dum len  | 74   | 0.527 | 0.503 | 0     | 1     | 1     |

## 表格二

由[@tbl:reg]可以看出，房屋心理价格与住房居住时间呈现显著的正向关系，并在5%的水平下通过检验。

|              |  房屋心理价格 |     |         |        |         |
| --------     | ----    | -----   | -----   |   ----- |   ----- |
|              | (1)	 | (2)	   | (3)	 | (4)	   | (5)     |
| 住房居住时间	| 0.285** |	0.287**	| 0.311** |	0.272** | 0.264** |
|              |(2.31)   |(2.36)   |(2.57)   |(2.25)   |(2.18)   |
|组织生活参与度 |         | 4.984** |5.430**  | 5.172** | 5.146** |
|		       |         |(2.35)   |(2.58)   |	(2.48) |(2.47)   |
|收入水平	    |        |          |-4.026** |	-4.106**|-4.169** |
|              |		|	       |(-2.17)  |	(-2.24)|(-2.27)  |
|建房投入时间	|		 |          |         |14.515** |15.884** |
|			   |	    |          |         |(2.11)   |(2.24)   |
|建房投入精力	|		 |          |         |         |-6.887   |
|			   |		|          |         |         |(-0.84)  |
|样本量        |	163	 |  163     |    163  | 163     |	163  |
|R2|	0.026|	0.053|	0.074|	0.094|	0.092|
|F|  5.335	|5.512	|5.329	|5.196	|4.291|

:基准回归 {#tbl:reg}




# 公式 {#sec:sec5}

[@eq:eq1]和[@eq:eq2]，见下面

$$
y_{i t}=\left\{\begin{array}{ll}
\mu_{i}+\beta_{1}^{\prime} x_{i t}+\varepsilon_{i t}, & q_{i t} \leqslant \gamma \\
\mu_{i}+\beta_{2}^{\prime} x_{i t}+\varepsilon_{i t}, & q_{i t}>\gamma
\end{array} i=1,2, \ldots, n\right.
$${#eq:eq1}

$$\int_{0}^{1} x dx = \left[ \frac{1}{2}x^2 \right]_{0}^{1} = \frac{1}{2}$$   {#eq:eq2}


