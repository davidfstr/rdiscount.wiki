Bug reports that fall outside this support matrix might not be considered.

Compatibility notes below refer to the latest **RDiscount 2.0.7.x**.

* **Ruby** - latest major & previous major
    * **2.3.x**
        * 2.3.0 - *verified by Travis-CI on Linux*
            * OK
    * **2.2.x**
        * 2.2.2 - *verified by Appveyor on 64-bit Windows*
            * OK
        * 2.2.0 - *verified by Travis-CI on Linux*
            * OK
    * **2.1.x**
        * 2.1.5 - *verified manually on Windows 7 with 32-bit Ruby via RubyInstaller*
            * OK
        * 2.1.0 - *verified by Travis-CI on Linux*
            * OK
    * **2.0.x**
        * 2.0.0 - *verified by Travis-CI on Linux*
            * OK
    * **1.9.x**
        * 1.9.3 - *verified by Travis-CI on Linux*
            * OK on 1.9.3p362
            * Broken on 1.9.3p286
            * Broken on 1.9.3p194
        * 1.9.2 (UNSUPPORTED)
            * Broken on 1.9.2p320. ([#48](https://github.com/rtomayko/rdiscount/issues/48))
* **Platform**
    * **OS X** - latest major & previous major
        * OS X 10.10 Yosemite
            * Untested
        * OS X 10.9 Mavericks
            * OK
        * OS X 10.8 Mountain Lion
            * OK
        * OS X 10.7 Lion
            * OK
    * **Windows** - latest major & previous major
        * Windows 8.1
            * Untested
        * Windows 8
            * OK
        * Windows 7
            * OK
        * Windows Vista (UNSUPPORTED)
            * Untested
        * Windows XP (UNSUPPORTED)
            * Untested
    * **Linux (Ubuntu or Debian)** - latest major & previous major
        * Ubuntu 14.04 LTS
            * Untested
        * Ubuntu 12.04 LTS
            * OK