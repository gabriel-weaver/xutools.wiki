<script type="text/javascript">

  var _gaq = _gaq || [];
  _gaq.push(['_setAccount', 'UA-32788022-1']);
  _gaq.push(['_trackPageview']);

  (function() {
    var ga = document.createElement('script'); ga.type = 'text/javascript'; ga.async = true;
    ga.src = ('https:' == document.location.protocol ? 'https://ssl' : 'http://www') + '.google-analytics.com/ga.js';
    var s = document.getElementsByTagName('script')[0]; s.parentNode.insertBefore(ga, s);
  })();

</script>

( [Home](Home) | **[Documentation](Documentation)** | [News](News) | [Blog](Blog) )
# XUTools:  eXTended UNIX Text-Processing Tools - Documentation

## Install XUTools
### Prerequisites
*  [Python 2.7.1](http://www.python.org/download/releases/2.7.1/)
*  [Pyparsing 1.5.6](http://sourceforge.net/projects/pyparsing/)
*  [Numpy 1.6.2](http://sourceforge.net/projects/numpy/).  If you are installing on 64-bit Windows,
then use [these installers](http://www.lfd.uci.edu/%7Egohlke/pythonlibs/#numpy) instead.

### Installation (Windows 7)
First, we are going to install the prerequisites.
* Install Python.
* Open the command prompt.  If you have installed Python at the default location,
then add Python to the path: ``PATH C:\Python27;%PATH%``
* Unzip the Pyparsing file to extract the ``pyparsing-1.5.6`` directory.  From within
this directory, run ``python setup.py install``.
* Double click on the Numpy installer

Now, we are ready to install XUTools
* Download [XUTools](https://github.com/gabriel-weaver/xutools/zipball/v0.4.7)
* Unzip the zip file 
* For notation purposes, let XUTOOLS_HOME denote the unzipped XUTools directory.  
You can move XUTOOLS_HOME to somewhere that you want to install XUTOOLS.
* ``C:> cd $XUTOOLS_HOME
* Run the test suite:  ``python .src\run_test_suite.py``.  All of the test cases should pass.  Currently, you should see 
a some output that corresponds to visual verification of behavior.  This is bad test
writing and will be fixed.
* Add xutools to the path.  ``PATH C:\XUTOOLS_HOME\src\xutools\cmd;%PATH%``
* Add the xutools modules to PYTHONPATH. ``C:> set PYTHONPATH=%PYTHONPATH%;C:\XUTOOLS_HOME\src``
* Try some of the usage EXAMPLES for [xugrep(1)](https://github.com/gabriel-weaver/xutools/wiki/xugrep1),
[xuwc(1)](https://github.com/gabriel-weaver/xutools/wiki/xuwc1), and [xudiff(1)](https://github.com/gabriel-weaver/xutools/wiki/xudiff1).  Please note that the example data files reside in XUTOOLS_HOME.
* You are ready to go!  Stay tuned for more.


### Installation (OS X/Linux)
* Download [XUTools](https://github.com/gabriel-weaver/xutools/zipball/v0.4.7)
* Unzip the zip file if OS X does not do so for you automatically.
* For notation purposes, let XUTOOLS_HOME denote the unzipped XUTools directory.
You can move XUTOOLS_HOME to somewhere that you want to install XUTOOLS (``/usr/local/``)
* ``$ cd XUTOOLS_HOME``
* ``$ make test``.  All of the test cases should pass.  Currently, you should see 
a some output that corresponds to visual verification of behavior.  This is bad test
writing and will be fixed.
* ``$ export PATH=$PATH:$XUTOOLS_HOME/src/xutools/cmd``
* ``$ export PYTHONPATH=$PYTHONPATH:$XUTOOLS_HOME/src/``
* Try some of the usage EXAMPLES for [xugrep(1)](https://github.com/gabriel-weaver/xutools/wiki/xugrep1),
[xuwc(1)](https://github.com/gabriel-weaver/xutools/wiki/xuwc1), and [xudiff(1)](https://github.com/gabriel-weaver/xutools/wiki/xudiff1).  Please note that the example data files reside in XUTOOLS_HOME.
* You are ready to go!  Stay tuned for more.

## XUTools API
To Be Done...

---
<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/3.0/"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-nc-sa/3.0/88x31.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" href="http://purl.org/dc/dcmitype/Text" property="dct:title" rel="dct:type">XUTools Wiki</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="https://github.com/gabriel-weaver/xutools/wiki" property="cc:attributionName" rel="cc:attributionURL">Gabriel A. Weaver</a> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/3.0/">Creative Commons Attribution-NonCommercial-ShareAlike 3.0 Unported License</a>.