# 扫雷攻略

## 日常技巧

### 快速展开安全区，
如果当一个数字周围的标记地雷的个数大于等于这个数字，点击这个数字可以快速确认周围未开通的安全区.**但是，如果雷标记错了，一定会GG**
因此，一定要先点数字，在标雷，确保标记正确

## 简单排雷技巧，
优先点击标记为1的数字，如果周围已经确定有一个雷点，点1会快速展开周围的所有安全区。依次点2,3,4，

## 1，区域排重法确定雷点或者安全区
<br><img width="541" alt="WeChatWorkScreenshot_f537ed54-e87c-433f-a42d-9ff0f194ec7a" src="https://github.com/JiinGalaxy/minesweeper/assets/58282996/cd7aa2d5-f9b4-4d4a-8388-ea74d843fbef">
<br>如上图所示，3周围已经有两个雷了，还差一个，下面的2已经有1个雷了，还差一个，那么3的左边两个和2的左边的上两个，会有一个雷，那么2下面的3个一定是安全区。
<br><img width="325" alt="image" src="https://github.com/JiinGalaxy/minesweeper/assets/58282996/b39294dd-0bff-4dc2-8f45-7f922b0f6f3c">
<br>相反，6的周围已经有了3个雷，但是有4个区域没有打开，左边下面的4只有两个共用共空间，这个空间只有1颗雷，那么6的右上两个一定是雷。如下图：
<br><img width="204" alt="image" src="https://github.com/JiinGalaxy/minesweeper/assets/58282996/d0467f17-b5c7-4d61-a530-844202f029e9">
<br>类似的，红框中1周围有一个1个雷，下面的3已经探出一个雷，还有两个，共用的空间有一个，那么3的右下一定是雷。
<br><img width="377" alt="image" src="https://github.com/JiinGalaxy/minesweeper/assets/58282996/80af7460-44ea-4dac-b072-054322e42019">
<br>再继续，下面的4周围有3个了，下面的4也有三个，两个4的公共区域有一颗雷，那么非公共区域一定是安全的。
<br><img width="228" alt="image" src="https://github.com/JiinGalaxy/minesweeper/assets/58282996/7a6a5fe7-131d-4eac-9b0a-e325dc4ebdb7">

<br><img width="280" alt="image" src="https://github.com/JiinGalaxy/minesweeper/assets/58282996/25f29b39-5ad1-41e0-8885-985b38479fe7">
<br>最后,下图红框中上面的1，与中间的1，有2个公共区域，所以雷一定在上面的2个公共区域里，所以中间的1的右下一定安全的。
<br><img width="601" alt="image" src="https://github.com/JiinGalaxy/minesweeper/assets/58282996/d19e2cbf-b97d-40d4-8a30-ee7ef8ae4e76">

<br><img width="522" alt="image" src="https://github.com/JiinGalaxy/minesweeper/assets/58282996/64b0265c-9af5-4697-930c-cdea3394f4bc">
<br>有此可知，3的最后两个雷在哪里，并排出下面的1的那个雷，推导出上面的雷在哪里。如下图：
<br><img width="454" alt="image" src="https://github.com/JiinGalaxy/minesweeper/assets/58282996/aea98404-6701-4fc1-af39-d193d1b74d34">

## 2，几种固定的排雷套路：
<br>1. 如下图顶层1221的分布，红框内从上向下数的第二个2的右边一定是雷。原因见第一节.
<br>下面的1周围又不会再有其他的雷，所以第一个2的旁边也是雷，标记后，可以放心点开上下两个1。
<br>![image](https://github.com/JiinGalaxy/minesweeper/assets/58282996/be2e6b8d-c17b-4e14-a904-0f0ad8bc7cb0)
<br>2. 如下图，红框内的顶层112，2的旁边一定不是雷，2的右上与右下都是雷
<br>![image](https://github.com/JiinGalaxy/minesweeper/assets/58282996/03b535cd-ecff-4bc2-868f-52e4ac15a913)
<br>3. 如下两张图，4的右边会有两个雷，而4上边的2只会有一个雷，那么4的右下一定是雷，所以4下面的3的右边和右下一定不是雷。
<img width="394" alt="image" src="https://github.com/JiinGalaxy/minesweeper/assets/58282996/9c725ad9-6b1b-4c4f-a48d-e8ce1548bd14">
<img width="352" alt="image" src="https://github.com/JiinGalaxy/minesweeper/assets/58282996/56e46920-3381-4b3f-9c72-2a03c90301aa">

## 3，假设枚举
<br>1. 如下图，右边的3的周围有一颗雷，如果这个3的下面是雷，那么左边的3，的下面和左边不会有雷，不满足4的条件，因此右边的3下面一定不是雷。
<img width="354" alt="image" src="https://github.com/JiinGalaxy/minesweeper/assets/58282996/b69bb82d-8022-4931-bf88-b20171e4fd36">
<img width="371" alt="image" src="https://github.com/JiinGalaxy/minesweeper/assets/58282996/cb6f0092-7951-4d8a-b439-7ba88bc8eb2a">
<br>随后，右边3的左下和右下一定是雷，标记后可以点左边的3，展开左下，从而定位4的最后一颗雷在左下，同时4左边的两个2的条件也满足，可以继续展开。
<img width="304" alt="image" src="https://github.com/JiinGalaxy/minesweeper/assets/58282996/65b04d29-5d6f-4688-89e1-30a4d57b726a">




