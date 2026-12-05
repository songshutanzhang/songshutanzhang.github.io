---
layout: post
title: 地球表面有多荒芜？
subtitle: 如果在地球上随机选择一个重生点，你几乎不带任何物资降临到那里，能够存活下来的概率有多大？
date: 2023-06-18 17:30:00 +0800
author: Squirrel King
cover: /assets/img/wechat/earth-surface-wilderness/cover.jpg
tags:
- 地理
- Google Earth
- Python
wechat_source: https://mp.weixin.qq.com/s/OmCBZWNgvDr3mZ_9AP1-gg
wechat_account: Squirrel Team
---

<div class="wechat-source-body" markdown="0">
<p>地球表面有多荒芜？人类宜居区分布有多稀疏？</p>
<p>如果在地球上随机选择一个点，几乎不带任何物资降临到那里，你能够存活下来的概率有多大？</p>
<p>在本文中，我们将结合Python 与 Google Earth来解答这一问题。<br/></p>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/01.webp" href="/assets/img/wechat/earth-surface-wilderness/01.webp"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/01.webp"/></a></figure>
<p>我们将在地球表面随机选择 20 个点，统计它们的可生存性。</p>
<p>为了完成这一实验，我们首先需要随机生成 20 个经纬度坐标。为此，我们提出了两个方案：</p>
<p>方案一：</p>
<p>使用 CASIO991 计算器，第一步在 -90～90 内取随机数，决定纬度；第二个则在 -180～180 内取随机数，决定经度。然后用正负来定义南北和东西半球。</p>
<p>这是一个十分容易想到、简单易行的方法。但是它有一个致命的缺陷——众所周知，越靠近两极，经纬坐标越密，如此等可能地抽取坐标值，会导致两极地区远远更容易被抽到。事实上，已有人对此进行过尝试，并绘制了一张抽到的坐标点的图，与球表面真正的随机点图作一对比：</p>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/02.png" href="/assets/img/wechat/earth-surface-wilderness/02.png"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/02.png"/></a></figure>
<p>因此，为了保证实验的严谨性，我们设计了方案二：</p>
<p>使用 Python 程序随机生成坐标。其中核心的随机部分的程序如下（其余还有一些坐标的格式化输出等部分，此处略去）：</p>
<section><pre><code class="language-python">from math import asin, pi
from random import uniform


def degree(ang):
    return ang * 180 / pi


def sphere_point_picking():
    lo = uniform(-180, 180)
    la = degree(asin(uniform(-1, 1)))
    return la, lo


if __name__ == '__main__':
    for i in range(100):
        print(sphere_point_picking())

</code></pre></section>
<p>可以看见，程序中并没有直接抽取坐标纬度，而是先在 [-1, 1] 中随机生成了一个实数，再用 arcsin 函数将该实数映射到坐标纬度值。这样相当于用 arcsin 这一函数校正了之前的问题。至于这一操作的原理，各位不妨来看看如下的数学推导过程：</p>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/03.png" href="/assets/img/wechat/earth-surface-wilderness/03.png"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/03.png"/></a></figure>
<p>原理其实不难理解：</p>
<p>因为在球体中，经线长相等，纬线长不等，由赤道向两极地区递减。因此，抽取的在某一纬度的可能结果数，会反比于纬线的长度。</p>
<p>举个例子，取足够多个点，因为赤道的长度是60°纬线长的两倍，所以说点分布在赤道的密度将是分布在60°纬线上的一半。</p>
<p>大家知道，纬线的长度等于球心角的余弦值，乘上赤道的周长，如下图：</p>
<figure class="post-figure"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/04.png" href="/assets/img/wechat/earth-surface-wilderness/04.png"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/04.png"/></a></figure>
<p>我们现在想要得到概率相等的结果，也就是分布在各条纬线上点的密度相同，那么我们应当使某一纬度上可能的结果数与该纬度的余弦值成正比。</p>
<p>于是，我们对概率表达式进行求导，使其正比于余弦值。</p>
<p>解方程，得到一个反正弦函数，也就是我们的答案。</p>
<p>------------------------------------------------------------------------</p>
<p>好了，于是我们运行程序，就得到了所需的 20 个随机坐标点：</p>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/05.jpg" href="/assets/img/wechat/earth-surface-wilderness/05.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/05.jpg"/></a></figure>
<p>为了更加直观地进行实验，我们将其记录下来：</p>
<section><pre><code class="language-text">30°6'41" N  142°24'54" W
32°33'57" N  69°35'46" E
6°53'46" N  95°28'17" W
16°56'14" S  15°51'50" W
5°7'48" N  10°24'43" W
29°12'36" S  80°7'14" E
6°26'50" N  172°48'7" W
36°48'7" N  48°21'5" E
4°58'27" S  8°55'40" E
27°35'12" N  126°0'36" E
19°9'20" S  3°20'42" W
35°12'26" N  9°46'37" W
61°35'5" N  151°29'28" W
21°23'56" N  21°31'31" E
32°51'26" S  66°14'9" W
32°47'30" N  89°12'37" E
71°20'37" N  150°42'3" W
59°26'54" S  25°47'47" E
31°42'45" N  24°25'22" W
52°9'23" N  170°58'6" E
</code></pre></section>
<p>注：这里其实保留小数的“度”的形式也可以。只是我一开始以为自己的 Google Earth 不能对经纬度进行搜索，才把它们都化成了“度、分、秒”的整数形式。</p>
<p>接下来，我们将每个生成的点依次输入Google Earth中（顺带一提，Google Earth中也有随机取点功能，不过Google似乎意识到了地球的荒芜，取的点都是确认有人类踏足过的景点或聚居区），探索我们是否能存活——</p>
<p>①：30°6'41" N  142°24'54" W</p>
<p>开幕雷击，我们降落在了一片汪洋大海的中央。</p>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/06.jpg" href="/assets/img/wechat/earth-surface-wilderness/06.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/06.jpg"/></a></figure>
<p>在这里，距离你最近的人类有大约10km远——不过是在天上，因为这里有一条连接美国西海岸与夏威夷的繁忙的航线。好消息是海面比较平静，有渺茫的可能被路过的飞机船只注意到，但仍几乎无生还的可能。</p>
<p>➱ 环境指数：★✰✰✰✰</p>
<p>➱ 人居指数：✰✰✰✰✰</p>
<p>➱ 存活指数：✰✰✰✰✰</p>
<p>②：32°33'57" N  69°35'46" E</p>
<p>似乎落在了一片农田中。</p>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/07.jpg" href="/assets/img/wechat/earth-surface-wilderness/07.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/07.jpg"/></a></figure>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/08.jpg" href="/assets/img/wechat/earth-surface-wilderness/08.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/08.jpg"/></a></figure>
<p>这里是一处巴基斯坦的田野，但似乎看起来离最近的大城市和人口聚集点都有一定距离。卫星图显示周边有人类活动痕迹和简易建筑物，存活的几率还是很大的。</p>
<p>➱ 环境指数：★★★✰✰</p>
<p>➱ 人居指数：★★★✰✰</p>
<p>➱ 存活指数：★★★★✰</p>
<p>③：6°53'46" N  95°28'17" W</p>
<p>又是一片汪洋大海，位于危地马拉的西南方。</p>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/09.jpg" href="/assets/img/wechat/earth-surface-wilderness/09.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/09.jpg"/></a></figure>
<p>此处风浪仍较为平静，但几无生还可能。</p>
<p>➱ 环境指数：★✰✰✰✰</p>
<p>➱ 人居指数：✰✰✰✰✰</p>
<p>➱ 存活指数：✰✰✰✰✰</p>
<p>④：16°56'14" S  15°51'50" W</p>
<p>这个点让我们看到了大西洋的广阔~</p>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/10.jpg" href="/assets/img/wechat/earth-surface-wilderness/10.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/10.jpg"/></a></figure>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/11.jpg" href="/assets/img/wechat/earth-surface-wilderness/11.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/11.jpg"/></a></figure>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/12.jpg" href="/assets/img/wechat/earth-surface-wilderness/12.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/12.jpg"/></a></figure>
<p>该点位于大西洋生长边界附近，可能会有一些中脊岛。距离图上已找到最近的岛屿 973 km（其实这可能都不是岛屿，毕竟只是称为 Hill ）。值得注意的是，此处距离陆地较远，海面开阔，也没有稳定的环流系统常年控制。因此该处海浪肆虐，风暴频发，毫无生还可能。</p>
<p>➱ 环境指数：✰✰✰✰✰</p>
<p>➱ 人居指数：✰✰✰✰✰</p>
<p>➱ 存活指数：✰✰✰✰✰</p>
<p>⑤：5°7'48" N  10°24'43" W</p>
<p>离陆地稍微靠近了一些，大约在大陆坡的位置。</p>
<figure class="post-figure"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/13.jpg" href="/assets/img/wechat/earth-surface-wilderness/13.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/13.jpg"/></a></figure>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/14.jpg" href="/assets/img/wechat/earth-surface-wilderness/14.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/14.jpg"/></a></figure>
<p>距离最近的陆地约53km，如果能见度好，并且游泳技术过硬，还是有上岸的机会的。不过这类地形通常多发离岸风，暗流和近岸海雾，会掐灭大部分人的生还希望。根据卫星地图，上岸之后有一块较大的人类聚居区，是城镇的可能性很大。不过非洲西海岸常年的战争，混乱的治安，各种病毒和较为恶劣的环境也会降低生存的几率。</p>
<p>➱ 环境指数：★✰✰✰✰</p>
<p>➱ 人居指数：★★✰✰✰</p>
<p>➱ 存活指数：★✰✰✰✰</p>
<p>⑥：29°12'36" S  80°7'14" E</p>
<p>这个点则是让我们看到了印度洋的广阔！</p>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/15.jpg" href="/assets/img/wechat/earth-surface-wilderness/15.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/15.jpg"/></a></figure>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/16.jpg" href="/assets/img/wechat/earth-surface-wilderness/16.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/16.jpg"/></a></figure>
<p>距离收录的最近岛屿 1912 km！比北京到上海的距离(约1400km)还要远。同时，此处靠近西风漂流带，海况十分恶劣，毫无生还可能。</p>
<p>➱ 环境指数：✰✰✰✰✰</p>
<p>➱ 人居指数：✰✰✰✰✰</p>
<p>➱ 存活指数：✰✰✰✰✰</p>
<p>⑦：6°26'50" N  172°48'7" W</p>
<p>说巧不巧，这个点又让我们看到了太平洋的广阔！XD</p>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/17.jpg" href="/assets/img/wechat/earth-surface-wilderness/17.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/17.jpg"/></a></figure>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/18.jpg" href="/assets/img/wechat/earth-surface-wilderness/18.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/18.jpg"/></a></figure>
<p>但不得不说，太平洋中的岛屿还是比较多的，该点距豪兰岛 816 km。海况同样不尽如人意，毫无生还可能。</p>
<p>➱ 环境指数：✰✰✰✰✰</p>
<p>➱ 人居指数：✰✰✰✰✰</p>
<p>➱ 存活指数：✰✰✰✰✰</p>
<p>⑧：36°48'7" N  48°21'5" E</p>
<p>与前几处相比，这里简直已经是伊甸园了。</p>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/19.jpg" href="/assets/img/wechat/earth-surface-wilderness/19.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/19.jpg"/></a></figure>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/20.jpg" href="/assets/img/wechat/earth-surface-wilderness/20.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/20.jpg"/></a></figure>
<p>这是伊朗西北部一处农庄的花园，如果尊重当地宗教习俗的话，相信你会很好地存活下来。</p>
<p>➱ 环境指数：★★★✰✰</p>
<p>➱ 人居指数：★★★★✰</p>
<p>➱ 存活指数：★★★★✰</p>
<p>⑨：4°58'27" S  8°55'40" E</p>
<p>又出现在非洲西海岸的海里。</p>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/21.jpg" href="/assets/img/wechat/earth-surface-wilderness/21.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/21.jpg"/></a></figure>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/22.jpg" href="/assets/img/wechat/earth-surface-wilderness/22.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/22.jpg"/></a></figure>
<p>不过这里距离最近的陆地 254 km，这下是真无论如何游不过去了。</p>
<p>➱ 环境指数：✰✰✰✰✰</p>
<p>➱ 人居指数：✰✰✰✰✰</p>
<p>➱ 存活指数：✰✰✰✰✰</p>
<p>接下来的第十、十一、十二、十七、十八、十九、二十次随机点均出现在海洋中（滑动查看）：<span style="text-align:center"></span></p>
<section><section><section style="text-align:center"><section><section style="text-align:right"><section><section style="text-align:center"></section></section></section></section></section></section></section>
<section><section><section style="text-align:center"><section><section style="text-align:right"><section></section></section></section></section></section></section>
<section><section><section style="text-align:center"><section><section style="text-align:right"><section><section><section><section style="text-align:center"><section><section style="text-align:right"><section><section style="text-align:center"></section></section></section><section><section><section><section><section><section><section><section style="text-align:center"><figure class="post-figure"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/23.jpg" href="/assets/img/wechat/earth-surface-wilderness/23.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/23.jpg"/></a></figure></section></section><section><section style="text-align:center"><figure class="post-figure"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/24.jpg" href="/assets/img/wechat/earth-surface-wilderness/24.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/24.jpg"/></a></figure></section></section><section><section style="text-align:center"><figure class="post-figure"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/25.jpg" href="/assets/img/wechat/earth-surface-wilderness/25.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/25.jpg"/></a></figure></section></section><section><section style="text-align:center"><figure class="post-figure"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/26.jpg" href="/assets/img/wechat/earth-surface-wilderness/26.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/26.jpg"/></a></figure></section></section><section><section style="text-align:center"><figure class="post-figure"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/27.jpg" href="/assets/img/wechat/earth-surface-wilderness/27.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/27.jpg"/></a></figure></section></section><section><section style="text-align:center"><figure class="post-figure"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/28.jpg" href="/assets/img/wechat/earth-surface-wilderness/28.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/28.jpg"/></a></figure></section></section><section><section style="text-align:center"><figure class="post-figure"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/29.jpg" href="/assets/img/wechat/earth-surface-wilderness/29.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/29.jpg"/></a></figure></section></section><section><section style="text-align:center"><figure class="post-figure"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/30.jpg" href="/assets/img/wechat/earth-surface-wilderness/30.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/30.jpg"/></a></figure></section></section><section><section style="text-align:center"><figure class="post-figure"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/31.jpg" href="/assets/img/wechat/earth-surface-wilderness/31.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/31.jpg"/></a></figure></section></section></section></section><section><section><section style="text-align:center"><p><svg aria-label="插图" role="img" viewBox="0 0 221.44 83.81" width="50"><g><g><polygon fill="rgb(250,224,74)" points="0.43 83.81 47.46 83.81 75.67 40.65 48.51 0 0.56 0 27.87 40.89 0 83.52 0.43 83.81"></polygon><polygon fill="rgb(62,62,62)" points="73.32 83.81 120.35 83.81 148.56 40.65 121.4 0 73.44 0 100.75 40.89 72.89 83.52 73.32 83.81"></polygon><polygon fill="rgb(62,62,62)" points="146.21 83.81 193.24 83.81 221.44 40.65 194.29 0 146.33 0 173.64 40.89 145.78 83.52 146.21 83.81"></polygon></g></g></svg></p></section></section><section><section><p>落在海洋上的七个点，毫无生还的希望</p></section></section><section><section></section></section></section></section></section></section></section></section></section></section></section></section></section></section></section></section></section>
<p style="text-align:center"><em>这些地区的三个指数毫无疑问都是零蛋。</em></p>
<p>接下来，我们继续探索其余出现在陆地上的点——</p>
<p>⑬：61°35'5" N  151°29'28" W</p>
<p>这白茫茫的一片是什么？</p>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/32.jpg" href="/assets/img/wechat/earth-surface-wilderness/32.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/32.jpg"/></a></figure>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/33.jpg" href="/assets/img/wechat/earth-surface-wilderness/33.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/33.jpg"/></a></figure>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/34.jpg" href="/assets/img/wechat/earth-surface-wilderness/34.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/34.jpg"/></a></figure>
<p>这里是一片亚寒带针叶林边缘，位于美国的阿拉斯加地区交通重镇安克雷奇周围的雪山之中，人类聚集地较为密集。这里可能随时都有雪崩的风险，还会有一些诸如北美灰狼和黑熊等捕食者虎视眈眈。这里见证了多起航空事故，也见证了幸存者们互帮互助咬牙坚守最终获救的佳话，同时也是贝爷曾经来野外生存的地方。不知你能否像他们一样活下来呢？</p>
<p>➱ 环境指数：★★✰✰✰</p>
<p>➱ 人居指数：★★★✰✰</p>
<p>➱ 存活指数：★★✰✰✰</p>
<p>⑭：21°23'56" N  21°31'31" E</p>
<p>这次我们来到了《小王子》作者曾经被困数日的撒哈拉沙漠。</p>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/35.jpg" href="/assets/img/wechat/earth-surface-wilderness/35.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/35.jpg"/></a></figure>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/36.jpg" href="/assets/img/wechat/earth-surface-wilderness/36.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/36.jpg"/></a></figure>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/37.jpg" href="/assets/img/wechat/earth-surface-wilderness/37.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/37.jpg"/></a></figure>
<p>这里最近的地标是东北北方向 25.9km 距离的一座寺庙。</p>
<p>以每公里走 10 分钟的速度计，这就意味着我们需要依循准确的方向行进四个多小时才能到达一座人造建筑旁。</p>
<p>好寺庙？好似喵！</p>
<p>要不，就祝愿能遇到一个骆驼商队，将我们救出吧。</p>
<p>➱ 环境指数：✰✰✰✰✰</p>
<p>➱ 人居指数：★✰✰✰✰</p>
<p>➱ 存活指数：✰✰✰✰✰</p>
<p>⑮：32°51'26" S  66°14'9" W</p>
<p>这一次是阿根廷的潘帕斯草原。</p>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/38.jpg" href="/assets/img/wechat/earth-surface-wilderness/38.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/38.jpg"/></a></figure>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/39.jpg" href="/assets/img/wechat/earth-surface-wilderness/39.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/39.jpg"/></a></figure>
<p>选择方向仍然很重要，往西走，翻过山岭，就是农田；而往东走就会遇上一望无垠的荒野。不过这都是上帝视角下观察所得出的结论，真正降落到那时所有人都不会有如此清晰的头绪。</p>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/40.jpg" href="/assets/img/wechat/earth-surface-wilderness/40.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/40.jpg"/></a></figure>
<p>但放大卫星图仔细看，这里位于一个河谷中央。根据生存经验，选择沿着河谷走才是最好的方法，这样很快就能找到人类的踪迹。这里可能会有毒虫猛兽的出没，也有可能遇到意想不到的滑坡和崩塌，但如果运气不差且拥有一定野外生存基础的话还是可以活下来的。</p>
<p>➱ 环境指数：★★★✰✰</p>
<p>➱ 人居指数：★★✰✰✰</p>
<p>➱ 存活指数：★★✰✰✰</p>
<p>⑯：32°47'30" N  89°12'37" E</p>
<p>这次来到了我国的青藏高原。大地上镶嵌着宝石般的湖泊，景色一定很美。</p>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/41.jpg" href="/assets/img/wechat/earth-surface-wilderness/41.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/41.jpg"/></a></figure>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/42.jpg" href="/assets/img/wechat/earth-surface-wilderness/42.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/42.jpg"/></a></figure>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/43.jpg" href="/assets/img/wechat/earth-surface-wilderness/43.jpg"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/43.jpg"/></a></figure>
<p>但可惜的是，这里是中国四大无人区之一——羌塘无人区。此处虽说人烟稀少，但是有很多水源和食物资源，有一定生存技能的人还是有机会获救的。不过对大部分人来说，落在这要走出去仍是一个无解的命题。值得注意的是该处位于无人区的南缘，而且近年来进藏旅游业也有所发展，不知具体生存条件如何？</p>
<p>➱ 环境指数：★★✰✰✰</p>
<p>➱ 人居指数：✰✰✰✰✰</p>
<p>➱ 存活指数：★✰✰✰✰</p>
<p>------------------------------------------------------------------------</p>
<p>由此可见，在偌大一个地球上能够生存的机会只是少数。</p>
<p>六次陆地、十四次海洋，基本符合海洋在地表 71% 的占比。</p>
<p>十五次毫无生还机会，三次需要贝爷般的技能和开挂般的运气，而只有两次可以放心生存！</p>
<p>并且，这二十次中几乎没有落在人口大于十万的聚居区周围一百公里的范围内。（安克雷奇例外，人口略高于30万）由此看出想要落在现代化城市中是概率极小的事情。</p>
<p>地球表面有 71% 的海洋、10% 的山地、13% 的高原、3% 的平原和 3% 的丘陵和盆地，人类生活于陆地，多居于平原和丘陵。我们的生存空间极小，是符合常理的。</p>
<p>但在日常生活中，我们一般都默认了自己属于城市。大多数日子里，我们都两点一线地通勤，往返于一个个熟悉的角落。科技互联网的发达和生活的无忧让我们觉得我们无处不在于地球上的每个地方。街道纵横，高楼林立，穿梭其中，总给我们一种在地球上随便选一个点都能落在城市中的错觉。</p>
<p>显然这是片面的，除了我们所创造的电磁信号在这颗星球上几乎无处不在之外，我们和我们几乎所有的产物都被限制在一个很小的空间中。我们不该麻木地默认我们仅属于自己的城市，自己的国家，自己的物种，甚至自己的星球。我们需要一个不同的视角，来重新认识这个星球，甚至这个星球以外的茫茫宇宙，以拓宽我们的眼界。</p>
<p>城市虽多，占地虽大，面积总量却不如人类活动总面积的一个零头；混凝土建筑物虽多得难以置信，但仍不及地球树木总数的万分之一；人类数量虽已居于所有物种的前列，却也只是陆生生物甚至哺乳动物总个体数的沧海一粟......这就像整数之于有理数，有理数之于无理数之间的关系一样，山外有山，天外有天，无穷匮也。</p>
<p><br/>了解到自身的渺小，才能更清楚地认识自我。作为这个星球上最有能力改造自然的物种，我们所肩负的责任也是巨大的。我们要做的就是面对大自然常怀一颗敬畏之心，珍惜如今我们还拥有的自然资源以及生存环境，并合理使用它们。</p>
<p>------------------------------------------------------------------------</p>
<p>补充阅读：地理投影以及卡尔·萨根的实验</p>
<p>从古至今，人类始终在圆与方的冲突中夹缝求生。从化圆为方问题的不可解，到计算机用边数极多的正多边形来近似模拟圆，人们总是在解决圆与方不兼容的各种麻烦。</p>
<p>而球体，作为圆的promax版，更是难上加难。直接与地球打交道的地理学就是如此，除了本文中取随机点的兜圈子的过程，地理学家对描述球体的尝试也是如此：墨卡托投影、高斯-克吕格投影、汉麦尔-埃托夫投影、古蒂等面积投影……都是各种地图投影的类型，但没有哪一种能将地球表面全真地展现出来。</p>
<p><a href="http://mp.weixin.qq.com/s?__biz=MzI1NTA2MzYxMg==&amp;mid=2650087396&amp;idx=4&amp;sn=202472b39e410a3178a3fe076f1b0a0d&amp;chksm=f23a1cb7c54d95a14cf7692348210af2badd3f476772b784bf9f900bbeec86b06b9d76feae5f&amp;scene=21#wechat_redirect">科普 | 25种地图投影类型：视觉参考指南</a><br/></p>
<p>（冷知识：高德地图、百度地图、平面谷歌地图等等，凡是手机上看得到的地图，用的基本上都是 Web 墨卡托投影。）</p>
<p>墨卡托投影会将靠近两极的区域放大，就像下图这样：</p>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/44.gif" href="/assets/img/wechat/earth-surface-wilderness/44.gif"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/44.gif"/></a></figure>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/45.png" href="/assets/img/wechat/earth-surface-wilderness/45.png"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/45.png"/></a></figure>
<p>------------------------------------------------------------------------</p>
<p>美国天文学家卡尔·萨根认为，若想知道人类能否探测到地外文明，不如先将矛头对准自己，看看能否“探测”到地球文明。因此，他曾组织过这样一个实验：当时有一颗探测器正要借助地球的引力弹弓，因而抵近了地球。卡尔·萨根便借此机会向地球表面随机拍摄了两张照片，看这两张照片上，能否检测出地球文明的踪迹。很可惜，两张照片，一张拍到了南极洲，一张拍到澳大利亚的沙漠。</p>
<p>这与我们的实验是有异曲同工之妙的。它在体现出搜寻地外文明之困难，展现出地球表面的荒芜的同时，也体现了人类在地球上的渺小。</p>
<figure class="post-figure" style="text-align:center"><a data-fancybox="gallery" data-original="/assets/img/wechat/earth-surface-wilderness/46.png" href="/assets/img/wechat/earth-surface-wilderness/46.png"><img alt="" decoding="async" loading="lazy" src="/assets/img/wechat/earth-surface-wilderness/46.png"/></a></figure>
</div>

<p class="wechat-source-credit">原文发表于 <a href="https://mp.weixin.qq.com/s/OmCBZWNgvDr3mZ_9AP1-gg">Squirrel Team 微信公众号</a>。</p>
