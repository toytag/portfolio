---
title: "Bloom Filters: Trading Certainty for Space"
date: 2026-06-18T00:00:00-04:00
categories: ["notes"]
tags:
  - "algorithms"
  - "probabilistic data structures"
  - "distributed systems"
---

{{< katex >}}

Every time you click a link, a browser needs to check whether the URL is on a blocklist of millions of malicious URLs (say, 10 million) before loading the page.

Putting all 10 million URLs in a local `HashSet` gives fast, exact lookups, but storing the strings along with object and hash-table overhead easily takes over **1 GB of RAM**. That is too much memory to dedicate to phishing checks on a laptop, let alone a phone. Keeping the list on a remote server avoids the memory cost, but then every link click requires a network round-trip and sends the URL to the server.

A **Bloom filter** avoids both problems by giving up exact positive answers. Instead of storing the URLs themselves, it uses a compact bit array. At a 1% false-positive rate, those 10 million URLs fit in about **12 MB**.

Checking a URL against the filter gives one of two results:

- **Definitely absent.** There are no false negatives, so a blocklisted URL will never slip past. For 99% of safe clicks, the browser loads the page immediately with no network call.
- **Maybe present.** Every blocklisted URL, plus 1% of safe clicks, triggers a remote check for an exact verdict instead of blocking blindly.

In other words, the filter does not make the final decision. It just skips the network check for almost all safe URLs.

## A Small Filter by Hand {#a-small-filter-by-hand}

Let's use two made-up URLs for our blocklist. We'll use an array of 10 bits, initially all set to 0. For each URL, we use \\(k=3\\) hash functions to calculate three indices in the array.

```text
index:  0 1 2 3 4 5 6 7 8 9
bits:   0 0 0 0 0 0 0 0 0 0
```

Suppose we get 2, 7, and 8 for `evil.example.com`. To add the URL, we simply set these three bits to 1.

```text
ADD("evil.example.com") -> {2, 7, 8}

index:  0 1 2 3 4 5 6 7 8 9
bits:   0 0 1 0 0 0 0 1 1 0
```

For the second URL, `phish.example.com`, we get 1, 7, and 9. Again, we set these bits to 1.

```text
ADD("phish.example.com") -> {1, 7, 9}

index:  0 1 2 3 4 5 6 7 8 9
bits:   0 1 1 0 0 0 0 1 1 1
```

Bit 7 was set twice, leaving five 1s in total. We never record which URL set which bit.

To check a link, we compute the same three indices and inspect those bits:

- `evil.example.com` → `{2, 7, 8}`: **Maybe bad (true positive).** All three bits are 1. The server confirms the match, so the browser blocks the page.
- `news.example.com` → `{2, 4, 9}`: **Good (true negative).** Bit 4 is 0, so the browser skips the server check and loads the page.
- `bank.example.com` → `{1, 7, 8}`: **Maybe bad?! (false positive).** All three bits are 1, so the browser needs to double-check with the server before loading the page.

Why did `bank.example.com` get a “maybe”? `phish.example.com` set bit 1, both blocklisted URLs set bit 7, and `evil.example.com` set bit 8. Together they covered all three indices for a URL we never added.

How often does this happen? Five of the ten bits are 1. Suppose each hash function picks a position uniformly at random. For a URL we haven't added, each position has a \\(5/10=1/2\\) chance of holding a 1. If the three choices are independent, the chance that all three bits are 1 is

$$
\left(\frac{1}{2}\right)^3
=\frac{1}{8}
=12.5\%.
$$

So if we check eight safe URLs that aren't on the blocklist, on average one triggers a fallback check and seven skip the network altogether. That 12.5% is just a quick estimate for this specific 10-bit snapshot. Later we'll derive a formula to estimate how often our filter gives a false positive.

Here's the pseudocode for both operations.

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

In practice, one or two hash values are often enough to work out which bits to check.

{{< accordion >}}
{{< accordionItem title="Why there are no false negatives" >}}

What would it take for the filter to tell us that `evil.example.com` isn't on the blocklist?

At least one of bits 2, 7, and 8 would have to be 0. We set all three to 1 when we added `evil.example.com`. We can add as many other URLs as we like, and the worst they can do to those three bits is set them to 1 again.

The same argument works for every item we add. As long as we check the same positions and never clear a bit, `MAY_CONTAIN` always returns true for an item we've inserted.

Of course, we still have to make sure the reader sees those writes. A stale replica, a lost write to disk, a data race, or publishing an update before it's complete can all give us a false negative. So can a bug that clears a shared bit when we delete an item. Assuming we get those details right, we have two possible answers.

```text
false  -> definitely absent
true   -> possibly present
```

{{< /accordionItem >}}
{{< /accordion >}}

## Calculating the False-Positive Rate {#calculating-false-positive-rate}

We got 12.5% earlier by counting the 1s. I'd like to know how much memory to allocate *before* I build the filter, though. Let's see if we can estimate how many 1s we'll end up with.

- \\(m\\) is the number of bits in the array.
- \\(n\\) is the number of distinct items.
- \\(k\\) is the number of hash functions.

If each hash function picks one of the \\(m\\) bits uniformly at random, the chance of picking a particular bit is \\(1/m\\). So the chance of missing that bit is

$$
1-\frac{1}{m}.
$$

Adding \\(n\\) URLs means setting a bit to 1 a total of \\(kn\\) times. A particular bit ends up as 1 if at least one write hits it. Assuming the choices are independent, we get

$$
\Pr[\text{bit is 1}]
=1-\left(1-\frac{1}{m}\right)^{kn}
\approx 1-e^{-kn/m}.
$$

This well-known approximation follows from \\(\lim_{x\to\infty}(1-1/x)^x=e^{-1}\\).

For a URL we haven't added, a false positive means all \\(k\\) checks in `MAY_CONTAIN` read a 1. Treating those checks as independent gives

$$
\Pr[\text{false positive}]
\approx \left(1-e^{-kn/m}\right)^k.
$$

## Choosing the Number of Hash Functions {#choosing-the-number-of-hashes}

Clearly, there's an optimal point. With just one, a single hash collision can trigger a false positive. With too many, almost every bit is 1 and anything can be positive.

For a fixed filter size and number of URLs, the estimated false-positive rate is lowest at

$$
k_{\mathrm{opt}}=\frac{m}{n}\ln 2.
$$

{{< accordion >}}
{{< accordionItem title="Show the derivation" >}}

With \\(m\\) and \\(n\\) fixed, treat \\(k\\) as continuous and write our false-positive estimate as \\(f(k)=(1-e^{-kn/m})^k\\). To see where the rate falls or rises as we add hash functions, we look at the sign of its derivative. Taking the log brings the exponent down, so \\(\ln f(k)\\) is easier to differentiate. Its derivative is \\(f'(k)/f(k)\\), which has the same sign as \\(f'(k)\\) because \\(f(k)\\) is positive.

$$
\frac{d}{dk}\ln f(k)
=\ln(1-e^{-kn/m})+\frac{kn}{m}\frac{e^{-kn/m}}{1-e^{-kn/m}}.
$$

Let \\(u=e^{-kn/m}\\). Setting the derivative to zero gives

$$
(1-u)\ln(1-u)=u\ln u.
$$

The two sides match when \\(u=1-u\\), so \\(u=1/2\\). Substituting back gives

$$
e^{-k_{\mathrm{opt}}n/m}=\frac{1}{2}
\quad\Longrightarrow\quad
k_{\mathrm{opt}}=\frac{m}{n}\ln 2.
$$

The derivative is negative before \\(k_{\mathrm{opt}}\\) and positive after it. The false-positive rate falls and then rises, so \\(k_{\mathrm{opt}}\\) gives the minimum.

Plugging this value into our earlier estimate gives the fraction of bits that are still 0.

$$
e^{-k_{\mathrm{opt}}n/m}=e^{-\ln 2}=\frac{1}{2}.
$$

About half the bits should be 0 and half should be 1. We happened to get that split in our little example, too.

That gives us a false-positive rate of about

$$
\Pr[\text{false positive}]
\approx \left(\frac{1}{2}\right)^{k_{\mathrm{opt}}}
=e^{-(m/n)(\ln 2)^2}
\approx (0.6185)^{m/n}.
$$

{{< /accordionItem >}}
{{< /accordion >}}

The number of bits per URL determines \\(k_{\mathrm{opt}}\\), and in practice I'd try the integers on either side to see which costs less overall in hashing and fallback checks.

## Sizing the Filter for 10 Million URLs {#sizing-the-filter-for-10-million-urls}

How much memory do we need for **10 million URLs** at a **1% false-positive rate**?

Plug \\(k_{\mathrm{opt}}=(m/n)\ln 2\\) into the false-positive formula and set the estimate equal to our **1% target**.

$$
\Pr[\text{false positive}]\approx \left(1-e^{-k_{\mathrm{opt}}n/m}\right)^{k_{\mathrm{opt}}} = \left(\frac{1}{2}\right)^{(m/n)\ln 2} = 1\%.
$$

Take the log and solve for \\(m\\) with \\(n=10{,}000{,}000\\) and a target false-positive rate of **1%**.

$$
m\approx-\frac{n\ln\Pr[\text{false positive}]}{(\ln 2)^2}
\approx 96{,}000{,}000\text{ bits}.
$$

That's **9.6 bits per URL**, or **12 MB** for the whole filter. The optimal \\(k\\) is about 6.65, so we use **7 hash functions** and get an estimated false-positive rate of **0.997%**.

| Representation | Memory | Lookup time | False-positive rate |
| --- | ---: | :---: | ---: |
| `HashSet` of URLs | 1+ GB | `O(1)` avg. | 0% |
| Sorted 32-bit hashes | 40 MB | `O(log n)` | ≈ 0.23% |
| Sorted 64-bit hashes | 80 MB | `O(log n)` | ≈ 0.000000000054% |
| Bloom filter, 44 hashes | **80 MB** | `O(1)` | ≈ 0.0000000000044% |
| Bloom filter, 13 hashes | **24 MB** | `O(1)` | ≈ 0.01% |
| Bloom filter, 7 hashes | **12 MB** | `O(1)` | ≈ 1% |

The trade-off is clear here. For the same **10 million URLs**, going from **12 MB to 24 MB** brings the estimated false-positive rate from **1% to 0.01%**.

![Estimated false-positive rates for 10 million URLs on a logarithmic scale. At 40 MB, sorted 32-bit hashes give 0.23%. At 80 MB, the Bloom filter gives 4.4 × 10⁻¹²% and sorted 64-bit hashes give 5.4 × 10⁻¹¹%. The memory axis breaks after 100 MB to show a HashSet of URL strings at 1+ GB with zero false positives.](memory-vs-false-positives-dark.png)

{{< accordion >}}
{{< accordionItem title="Side note: Do modern browsers still use Bloom filters?" >}}

Early versions of Chromium used a Bloom filter for Google Safe Browsing, but modern browsers have moved to other structures. The [Safe Browsing v4 Update API](https://developers.google.com/safe-browsing/v4/local-databases) uses sorted SHA-256 hash prefixes, most of them four bytes long. Google can send additions and removals as incremental updates. A standard Bloom filter can't safely delete an entry because other entries may share its bits.

For a v4 server check, the browser sends a matching prefix and compares the returned full hashes locally. A short prefix reveals less than the full URL, though the server may still be able to guess the URL from the prefix. The same fallback protocol could work with a Bloom filter.

An early design of **CRLite**, Firefox's system for checking HTTPS certificate revocation, used a cascade of Bloom filters:

- **Layer 1** stores all revoked certificates.
- **Layer 2** stores the valid certificates that Layer 1 falsely flagged.
- **Layer 3** stores the revoked certificates that Layer 2 falsely flagged, and so on.

Mozilla used Certificate Transparency logs to enumerate the certificates covered by each filter. For that set, the correction layers made revocation checks exact and let Firefox run them offline. Firefox now uses [Clubcard](https://github.com/mozilla/crlite) for CRLite.

{{< /accordionItem >}}
{{< /accordion >}}

## Summary {#summary}

A Bloom filter is useful because its errors only go in one direction. Trading a small, tunable false-positive rate for a bit array shrinks a gigabyte-scale blocklist down to megabytes. We still pay for an extra server check on `bank.example.com`, while `news.example.com` loads locally without touching the network.

## References {#references}

- Michael Mitzenmacher and Eli Upfal, *Probability and Computing*, Section 5.5.3, [Cambridge University Press](https://doi.org/10.1017/CBO9780511813603.006).
- Burton H. Bloom, "Space/Time Trade-offs in Hash Coding with Allowable Errors," [Communications of the ACM, 1970](https://doi.org/10.1145/362686.362692).
- Google Safe Browsing API v4, [Local Databases](https://developers.google.com/safe-browsing/v4/local-databases).
- James Larisch et al., "CRLite: A Scalable System for Pushing All TLS Revocations to All Browsers," [IEEE Symposium on Security and Privacy, 2017](https://doi.org/10.1109/SP.2017.17).
