PJFry is a library for evaluating one loop tensor integral form-factors.

### Introduction
The algorithms in this library are based on the results of [[http://arxiv.org/abs/1009.4436]]

Please cite **[[arXiv:1009.4436 [hep-ph]|http://arxiv.org/abs/1009.4436]]** if you use PJFry in scientific publications.

### Getting Started

1. download the latest stable source code from the repository by `git clone https://github.com/Vayu/PJFry.git`
2. check the [[INSTALL|https://github.com/Vayu/PJFry/blob/master/INSTALL]] file for detailed explanations of the building procedure
3. run `autoreconf -f -i` (you will need **autoconf** and **automake** programs)
4. run `./configure && make && make install`

Note: instead of the latest stable source code, you may also like to try:
1. one of the available **Releases/Tags** at [[https://github.com/Vayu/PJFry/releases]]
2. one of the older packaged source code releases (which you can then unpack using e.g. `tar xjf pjfry-x.y.z.tar.bz2`) from the **Download Packages** section at [[https://github.com/Vayu/PJFry/downloads]]

---
The wiki content is licensed under [[Creative Commons Attribution-ShareAlike License|http://creativecommons.org/licenses/by-sa/3.0/]]