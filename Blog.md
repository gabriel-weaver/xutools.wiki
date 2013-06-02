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

( [Home](Home) | [Documentation](Documentation) | [News](News) | **[Blog](Blog)** )
# XUTools:  eXTended UNIX Text-Processing Tools - Blog

## XUTools Ourea (Oὔρεα):  6.1.2013
The goal of this release was to refactor the previous implementation
to use the ``xutools.corpus`` module.  The goal of this module is to allow
practitioners to formalize textual analysis techniques as operations
on a language (a set of strings).  So far we have implemented XUGrep
and XUWc using this abstraction.  In the future, we will refactor
XUDiff to use this library as well.  In this release we focused
primarily on Cisco IOS and TEI-XML data sets.  Finally, we reworked
the man pages to include examples as well as a description of xupath
and the XUTools Grammar Library.

We named this release Oὔρεα as much of it was developed in the
mountains of Hanover, NH during my Ph.D thesis.  Thank you to [Sean
W. Smith](http://www.cs.dartmouth.edu/~sws/) (my advisor), [Rakesh B. Bobba](http://www.ece.illinois.edu/directory/profile.asp?rbobba), [Thomas H. Cormen](http://www.cs.dartmouth.edu/~thc/), [Doug
McIlroy](http://www.cs.dartmouth.edu/~doug/), and [Daniel Rockmore](http://www.cs.dartmouth.edu/~rockmore/) for their help and guidance through this
process.

We want this release (with the corpus-as-language abstraction) to
provide a strong foundation upon which to extend these tools in the
future.



---
<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/3.0/"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-nc-sa/3.0/88x31.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" href="http://purl.org/dc/dcmitype/Text" property="dct:title" rel="dct:type">XUTools Wiki</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="https://github.com/gabriel-weaver/xutools/wiki" property="cc:attributionName" rel="cc:attributionURL">Gabriel A. Weaver</a> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/3.0/">Creative Commons Attribution-NonCommercial-ShareAlike 3.0 Unported License</a>.