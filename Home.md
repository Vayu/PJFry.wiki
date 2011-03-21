PJFry is a library for evaluating one loop tensor integral form-factors.

##Introduction
The algorithms in this library are based on the results of [[http://arxiv.org/abs/1009.4436]]

Please cite **[[arXiv:1009.4436v3|http://arxiv.org/abs/1009.4436]] [hep-ph]** if you use PJFry in scientific publications.

##Getting Started

### Use prepackaged source
1. Get the packaged source code release from **Download Packages** section at [[https://github.com/Vayu/PJFry/downloads]]
2. unpack `tar xjf pjfry-x.y.z.tar.bz2`
2. run `./configure && make && make install`
4. check INSTALL file for the explanation of `./configure` parameters.

### Use code repository
1. get complete code repository by `git clone git://github.com/Vayu/PJFry.git`
2. run `autoreconf -i` (you will need **autoconf** and **automake** programs)
3. run `./configure && make && make install`
4. check INSTALL file for the explanation of `./configure` parameters.

---
The wiki content is licensed under [[Creative Commons Attribution-ShareAlike License|http://creativecommons.org/licenses/by-sa/3.0/]]