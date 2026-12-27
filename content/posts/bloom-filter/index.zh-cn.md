---
title: "Bloom Filter：用概率换空间"
date: 2026-06-18T00:00:00-04:00
categories: ["notes"]
tags:
  - "algorithms"
  - "probabilistic data structures"
  - "distributed systems"
---

{{< katex >}}

你有没有想过，浏览器是怎么在建立连接、加载页面之前，就知道一个网站可能有问题的？其实你每次点开链接，它都会先检查这个URL是否在一个内置的恶意黑名单里。这里我们就假设黑名单里有1000万个URL。

把这1000万个URL全部存进本地的 `HashSet`，查询又快又准，但字符串本身加上对象和哈希表的开销，轻松就要占用**超过1 GB内存**。在笔记本上为钓鱼网站检查专门留出这么多内存都嫌多，更别说手机了。把名单放在远程服务器上可以省下内存，但每点一次链接都要走一次网络往返，还得把URL发给服务器。

**Bloom filter**通过放弃精确的“存在性”判断，同时避开了这两个问题。它不存储URL本身，而是使用一个紧凑的比特数组。在1%的误判率下，这1000万个URL只需要大约**12 MB**。

用这种过滤器检查一个URL，只会得到两种结果之一：

- **一定不存在。** 不会有假阴性（false negative），所以黑名单里的URL永远不会漏网。对于99%的安全点击，浏览器无需任何网络请求，直接加载页面。
- **可能存在。** 所有黑名单URL，加上1%的安全点击，会触发一次远程检查来获得准确结论，而不是直接拦截。

换句话说，过滤器并不做最终判断。它只是让几乎所有安全的URL跳过网络检查。

## 手算一个小过滤器 {#a-small-filter-by-hand}

我们用两个虚构的URL作为黑名单。准备一个长度为10的比特数组，初始全部为0。对每个URL，用 \\(k=3\\) 个哈希函数算出数组中的三个索引。

```text
index:  0 1 2 3 4 5 6 7 8 9
bits:   0 0 0 0 0 0 0 0 0 0
```

假设 `evil.example.com` 算出来是2、7、8。添加这个URL，只需把这三位设为1。

```text
ADD("evil.example.com") -> {2, 7, 8}

index:  0 1 2 3 4 5 6 7 8 9
bits:   0 0 1 0 0 0 0 1 1 0
```

第二个URL `phish.example.com` 算出来是1、7、9。同样把这几位设为1。

```text
ADD("phish.example.com") -> {1, 7, 9}

index:  0 1 2 3 4 5 6 7 8 9
bits:   0 1 1 0 0 0 0 1 1 1
```

第7位被设置了两次，所以一共有五个1。我们从来不记录哪一位是由哪个URL设置的。

检查一个链接时，算出同样的三个索引，然后查看对应的位：

- `evil.example.com` → `{2, 7, 8}`：**可能有害（真阳性）。** 三位都是1。服务器确认匹配，浏览器拦截页面。
- `news.example.com` → `{2, 4, 9}`：**安全（真阴性）。** 第4位是0，浏览器跳过服务器检查，直接加载页面。
- `bank.example.com` → `{1, 7, 8}`：**可能有害？！（假阳性）。** 三位都是1，浏览器需要先和服务器再确认一次，才能加载页面。

为什么 `bank.example.com` 会得到“可能”？`phish.example.com` 设置了第1位，两个黑名单URL都设置了第7位，`evil.example.com` 设置了第8位。它们一起凑齐了一个我们从没添加过的URL的全部三个索引。

这种情况多久发生一次？十位里有五位是1。假设每个哈希函数均匀随机地选一个位置。对于一个没添加过的URL，每个位置是1的概率是 \\(5/10=1/2\\)。如果三次选择相互独立，三位全是1的概率为

$$
\left(\frac{1}{2}\right)^3
=\frac{1}{8}
=12.5\%.
$$

也就是说，平均每检查八个不在黑名单上的安全URL，就有一个会触发回退检查，另外七个完全不用走网络。这个12.5%只是针对这个10位快照的粗略估计。后面我们会推导一个公式，来估计过滤器的误判率。

下面是两种操作的伪代码。

```text
ADD(x):
  for each hash h_i:
    bits[h_i(x)] = 1

MAY_CONTAIN(x):
  for each hash h_i:
    if bits[h_i(x)] == 0:
      return false
  return true
```

实际中，通常只需要一到两个哈希值，就能推算出所有要检查的位。

{{< accordion >}}
{{< accordionItem title="为什么不会有假阴性" >}}

要让过滤器告诉我们 `evil.example.com` 不在黑名单上，需要什么条件？

第2、7、8位中至少有一位是0。但我们在添加 `evil.example.com` 时已经把这三位都设成了1。之后再添加多少其他URL都行，它们对这三位最多也只能再设一次1。

同样的论证对每个添加过的元素都成立。只要检查的是同样的位置，并且从不清零，`MAY_CONTAIN` 对任何插入过的元素都会返回true。

当然，我们还得确保读取方真的能看到这些写入。过期的副本、丢失的磁盘写入、数据竞争，或者在更新完成之前就发布，都可能导致假阴性。删除元素时把共享的位清零的bug也会。只要处理好这些细节，就只有两种可能的回答。

```text
false  -> definitely absent
true   -> possibly present
```

{{< /accordionItem >}}
{{< /accordion >}}

## 计算误判率 {#calculating-false-positive-rate}

前面的12.5%是数1数出来的。但我更想在*构建*过滤器之前就知道该分配多少内存。来看看能不能估计出最后会有多少个1。

- \\(m\\) 是数组的比特数。
- \\(n\\) 是互不相同的元素个数。
- \\(k\\) 是哈希函数的个数。

如果每个哈希函数都从 \\(m\\) 位中均匀随机地选一位，选中某个特定位的概率是 \\(1/m\\)。于是错过这一位的概率是

$$
1-\frac{1}{m}.
$$

添加 \\(n\\) 个URL，一共要执行 \\(kn\\) 次“把某一位设为1”的操作。只要至少有一次写入命中，这一位最终就是1。假设各次选择相互独立，得到

$$
\Pr[\text{bit=1}]
=1-\left(1-\frac{1}{m}\right)^{kn}
\approx 1-e^{-kn/m}.
$$

这个常见的近似来自 \\(\lim_{x\to\infty}(1-1/x)^x=e^{-1}\\)。

对一个没添加过的URL，假阳性意味着 `MAY_CONTAIN` 中的 \\(k\\) 次检查读到的都是1。把这些检查视为相互独立，有

$$
\Pr[\text{假阳性}]
\approx \left(1-e^{-kn/m}\right)^k.
$$

## 选择哈希函数的个数 {#choosing-the-number-of-hashes}

显然存在一个最优点。只用一个哈希函数，一次哈希冲突就会造成假阳性。用得太多，几乎所有位都是1，什么都可能被判为存在。

在过滤器大小和URL数量固定时，估计的误判率在下面这一点取到最小：

$$
k_{\mathrm{opt}}=\frac{m}{n}\ln 2.
$$

{{< accordion >}}
{{< accordionItem title="展开推导" >}}

固定 \\(m\\) 和 \\(n\\)，把 \\(k\\) 当作连续变量，记误判率估计为 \\(f(k)=(1-e^{-kn/m})^k\\)。要知道增加哈希函数时误判率是下降还是上升，就看它导数的符号。取对数可以把指数拿下来，所以 \\(\ln f(k)\\) 更好求导。它的导数是 \\(f'(k)/f(k)\\)，由于 \\(f(k)\\) 为正，与 \\(f'(k)\\) 同号。

$$
\frac{d}{dk}\ln f(k)
=\ln(1-e^{-kn/m})+\frac{kn}{m}\frac{e^{-kn/m}}{1-e^{-kn/m}}.
$$

令 \\(u=e^{-kn/m}\\)。令导数为零，得到

$$
(1-u)\ln(1-u)=u\ln u.
$$

当 \\(u=1-u\\)，即 \\(u=1/2\\) 时两边相等。代回去得到

$$
e^{-k_{\mathrm{opt}}n/m}=\frac{1}{2}
\quad\Longrightarrow\quad
k_{\mathrm{opt}}=\frac{m}{n}\ln 2.
$$

导数在 \\(k_{\mathrm{opt}}\\) 之前为负，之后为正。误判率先降后升，所以 \\(k_{\mathrm{opt}}\\) 处取到最小值。

把这个值代回之前的估计，得到仍为0的位所占的比例。

$$
e^{-k_{\mathrm{opt}}n/m}=e^{-\ln 2}=\frac{1}{2}.
$$

大约一半的位是0，一半是1。我们的小例子也恰好是这个比例。

于是误判率约为

$$
\Pr[\text{假阳性}]
\approx \left(\frac{1}{2}\right)^{k_{\mathrm{opt}}}
=e^{-(m/n)(\ln 2)^2}
\approx (0.6185)^{m/n}.
$$

{{< /accordionItem >}}
{{< /accordion >}}

每个URL分到的比特数决定了 \\(k_{\mathrm{opt}}\\)。实际中，我会试一下它两侧的整数，看哪个在哈希计算和回退检查上的总开销更小。

## 为1000万个URL确定过滤器大小 {#sizing-the-filter-for-10-million-urls}

**1000万个URL**、**1%误判率**，需要多少内存？

把 \\(k_{\mathrm{opt}}=(m/n)\ln 2\\) 代入误判率公式，并令估计值等于**1%的目标**。

$$
\Pr[\text{假阳性}]\approx \left(1-e^{-k_{\mathrm{opt}}n/m}\right)^{k_{\mathrm{opt}}} = \left(\frac{1}{2}\right)^{(m/n)\ln 2} = 1\%.
$$

取对数，代入 \\(n=10{,}000{,}000\\) 和**1%**的目标误判率，解出 \\(m\\)。

$$
m\approx-\frac{n\ln\Pr[\text{假阳性}]}{(\ln 2)^2}
\approx 96{,}000{,}000\text{ bits}.
$$

也就是**每个URL 9.6比特**，整个过滤器**12 MB**。最优的 \\(k\\) 约为6.65，所以我们用**7个哈希函数**，估计误判率为**0.997%**。

| 表示方式 | 内存 | 查询时间 | 误判率 |
| --- | ---: | :---: | ---: |
| URL的 `HashSet` | 1+ GB | 平均 `O(1)` | 0% |
| 排序的32位哈希 | 40 MB | `O(log n)` | ≈ 0.23% |
| 排序的64位哈希 | 80 MB | `O(log n)` | ≈ 0.000000000054% |
| Bloom filter，44个哈希 | **80 MB** | `O(1)` | ≈ 0.0000000000044% |
| Bloom filter，13个哈希 | **24 MB** | `O(1)` | ≈ 0.01% |
| Bloom filter，7个哈希 | **12 MB** | `O(1)` | ≈ 1% |

这里的取舍一目了然。同样是**1000万个URL**，从**12 MB增加到24 MB**，估计误判率就从**1%降到0.01%**。

![1000万个URL在对数坐标下的估计误判率。40 MB时，排序的32位哈希为0.23%。80 MB时，Bloom filter为4.4 × 10⁻¹²%，排序的64位哈希为5.4 × 10⁻¹¹%。内存轴在100 MB之后截断，以显示占用1+ GB、零误判的URL字符串HashSet。](memory-vs-false-positives-dark.png)

{{< accordion >}}
{{< accordionItem title="题外话：现代浏览器还在用Bloom filter吗？" >}}

早期版本的Chromium在Google Safe Browsing中使用了Bloom filter，但现代浏览器已经换成了其他结构。[Safe Browsing v4 Update API](https://developers.google.com/safe-browsing/v4/local-databases) 使用排序后的SHA-256哈希前缀，大多数只有四个字节。Google可以以增量更新的方式下发新增和删除。而标准的Bloom filter没法安全地删除条目，因为其他条目可能共享它的位。

在v4的服务器检查中，浏览器发送匹配到的前缀，然后在本地比对返回的完整哈希。短前缀比完整URL透露的信息更少，不过服务器仍有可能根据前缀猜出URL。同样的回退协议也可以配合Bloom filter使用。

**CRLite** 是Firefox用来检查HTTPS证书吊销的系统，它的早期设计使用了级联Bloom filter：

- **第1层**存储所有被吊销的证书。
- **第2层**存储被第1层误判的有效证书。
- **第3层**存储被第2层误判的吊销证书，依此类推。

Mozilla利用证书透明度（Certificate Transparency）日志枚举出每个过滤器覆盖的证书。对于这个集合，纠错层让吊销检查变得精确，并且Firefox可以离线完成检查。Firefox现在的CRLite使用的是 [Clubcard](https://github.com/mozilla/crlite)。

{{< /accordionItem >}}
{{< /accordion >}}

## 总结 {#summary}

Bloom filter之所以有用，是因为它的错误只会朝一个方向发生。用一个比特数组换取一个很小且可调的误判率，就能把GB级别的黑名单压缩到MB级别。`bank.example.com` 仍然需要多一次服务器检查，而 `news.example.com` 完全不碰网络，在本地直接加载。

## 参考文献 {#references}

- Michael Mitzenmacher and Eli Upfal, *Probability and Computing*, Section 5.5.3, [Cambridge University Press](https://doi.org/10.1017/CBO9780511813603.006).
- Burton H. Bloom, "Space/Time Trade-offs in Hash Coding with Allowable Errors," [Communications of the ACM, 1970](https://doi.org/10.1145/362686.362692).
- Google Safe Browsing API v4, [Local Databases](https://developers.google.com/safe-browsing/v4/local-databases).
- James Larisch et al., "CRLite: A Scalable System for Pushing All TLS Revocations to All Browsers," [IEEE Symposium on Security and Privacy, 2017](https://doi.org/10.1109/SP.2017.17).
