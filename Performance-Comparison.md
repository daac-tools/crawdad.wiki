This wiki shows the experimental results in time- and memory-efficiency of crawdad and other Rust libraries.

# Experimental setup

## Datasets

We use 675K Japanese words from [UniDic](https://ccd.ninjal.ac.jp/unidic/) as a set of keys.

To measure running times of exact match, we randomly sample 1K queries from the UniDic words.

To measure running times of multiple pattern match, we use lines from [I Am a Cat (by Soseki Natsume)](https://www.aozora.gr.jp/cards/000148/card789.html) available at Aozora Bunko as search texts.

## Implementations

We compare the following implementations

- [crawdad](https://github.com/daac-tools/crawdad) (v0.1.1, this library)
  - Trie
  - MpTrie
- [yada](https://github.com/takuyaa/yada) (v0.5.0)
- [fst](https://github.com/BurntSushi/fst) (v0.4.7)
- [daachorse](https://github.com/daac-tools/daachorse) (v0.4.1)
  - bytewise
  - charwise

## Machine

The following is the specification of the used machine:

- CPU: Intel(R) Core(TM) i7-8086K CPU @ 4.00GHz
- Memory: 64GiB
- OS: CentOS Linux release 7.5.1804 (Core)

# Experimental result

The benchmark code can be found [here](https://github.com/daac-tools/crawdad/tree/main/bench).

EM and MPM indicate exact match and multiple pattern match, respectively.

| Implementation | EM (ns/query) | MPM (us/line) | Build (sec) | Memory (MiB) |
|---|---:|---:|---:|---:|
| crawdad::Trie | **23** | 3.0 | 3.4 | 9.3 |
| crawdad::MpTrie | 41 | 3.9 | 7.5 | 11.0 |
| yada | 55 | 5.3 | 0.9 | 9.4 |
| fst | 271 | 24.0 | **0.2** | **2.8** |
| daachorse (bytewise) | n/a | 4.9 | 0.6 | 34.7 |
| daachorse (charwise) | n/a | **2.8** | 2.5 | 28.8 |