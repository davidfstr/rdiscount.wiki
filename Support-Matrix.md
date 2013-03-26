Bug reports that fall outside this support matrix might not be considered.

Compatibility notes below refer to the latest **RDiscount 2.0.7.x**.

* **Ruby** - latest major & previous major
    * **2.0.x**
        * 2.0.0
            * OK
    * **1.9.x**
        * 1.9.3
            * OK on 1.9.3p362
            * Broken on 1.9.3p194
        * 1.9.2 (UNSUPPORTED)
            * Broken on 1.9.2p320. ([#48](https://github.com/rtomayko/rdiscount/issues/48))
* **Platform**
    * **OS X** - latest major & previous major
        * OS X 10.8 Mountain Lion
            * **Untested**
        * OS X 10.7 Lion
            * OK
    * **Windows** - latest major & previous major
        * Windows 8
            * **Untested**
        * Windows 7
            * OK (on HEAD)
            * ~~**Broken on 1.9.3p392** ([#83](https://github.com/rtomayko/rdiscount/issues/83))~~
        * Windows Vista (UNSUPPORTED)
            * Untested
        * Windows XP (UNSUPPORTED)
            * *Use `gem install --version=1.6.8 rdiscount` to install the last RDiscount for XP.*
            * Broken on 1.9.3p392 (RubyInstaller, DevKit-tdm-32-4.5.2)
    * **Linux (Ubuntu or Debian)** - latest major & previous major
        * Ubuntu 12
            * OK