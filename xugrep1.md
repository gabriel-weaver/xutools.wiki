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
## <a id="NAME"></a> NAME
xugrep - Extract strings in the language of grammar production

## <a id="SYNOPSIS"></a> SYNOPSIS
**xugrep** _xupath_ _file_ **...**

## <a id="DESCRIPTION"></a> DESCRIPTION
xugrep(1) generalizes grep(1); xugrep(1) extracts all strings that match an XUPath from 
one or more files.

Traditional grep(1) extracts all lines in a file that contain strings in the language
of a regular expression.  grep(1) outputs a sequence of strings that match a regular expression with 
some amount of surrounding context expressed in lines.  The positions of those strings are line numbers.

xugrep(1) generalizes that class of languages that we can practically extract on the UNIX command line
from regular to context-free.

The xupath specifies that language of the strings to extract.  

All files are processed in the order specified.

## <a id="OPTIONS"></a> OPTIONS
The current version of xugrep(1) does not have any options.

## <a id="FILES"></a> FILES
## <a id="ENVIRONMENT"></a> ENVIRONMENT

## <a id="DIAGNOSTICS"></a> DIAGNOSTICS
Currently there are no error codes.  In future releases, however, we will be thinking more carefully about
error codes and how to report these errors back to the calling environment.

## <a id="BUGS"></a> BUGS
There are likely plenty as this release of xugrep(1) incorporates a new API for text corpora.  Bug reports are welcomed, we want to make these tools as strong as possible.

## <a id="EXAMPLES"></a> EXAMPLES
### <a id="EXAMPLES.Cisco IOS"></a> Cisco IOS
* ``xugrep "/builtin:file/ios:interface" ./data/test/cisco_ios/router.v1.example ./data/test/cisco_ios/router.v2.example | sort -k 1``.  Extract all Cisco IOS interface blocks from within both files.  Sort the results by the file from which the interfaces were extracted.
* ``xugrep "/builtin:file/ios:interface/builtin:line" ./data/test/cisco_ios/router.v1.example | sort -k 3 | sort -k 2 | sort -k 1``.  Extract the lines per interface within the Cisco IOS router configuration file.  Sort the results by line number, then by interface, then by the file from which they were extracted.
* ``xugrep "/builtin:file/ios:interface/builtin:line[re:testsubtree('access-group','e')]"  ./data/test/cisco_ios/router.v1.example | sort -k 3 | sort -k 2 | sort -k 1``.  Extract the lines per interface within the Cisco IOS router configuration file that contain a reference to the term 'access-group'.  Sort the results by line number, then by interface name, then by the file from which they were extracted.

### <a id="EXAMPLES.TEI XML"></a> TEI XML
* ``xugrep "/builtin:file/tei:section" ./data/test/tei_xml/section.tei.v1.xml``.  Extract the sections within this security policy encoded in TEI XML.
* ``xugrep "/builtin:file/tei:section/tei:subsection" ./data/test/tei_xml/section.tei.v1.xml``.  Extract the subsections and report them relative to section and file names.
* ``xugrep "/tei:subsubsection" ./data/test/tei_xml/section.tei.v1.xml``.  Extract the subsubsections from the TEI XML security policy.
* ``xugrep "/tei:subsubsection[re:testsubtree('Globus','e')]" ./data/test/tei_xml/section.tei.v1.xml``.  Extract the subsubsections that contain the term 'Globus' from the TEI-XML security policy.

## <a id="AUTHOR"></a> AUTHOR
Gabriel A. Weaver

## <a id="SEE_ALSO"></a> SEE ALSO
grep(1), [xudiff(1)](xudiff1), [xupath(1)](xupath1), [xuwc(1)](xuwc1).

---
<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/3.0/"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-nc-sa/3.0/88x31.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" href="http://purl.org/dc/dcmitype/Text" property="dct:title" rel="dct:type">XUTools Wiki</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="https://github.com/gabriel-weaver/xutools/wiki" property="cc:attributionName" rel="cc:attributionURL">Gabriel A. Weaver</a> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/3.0/">Creative Commons Attribution-NonCommercial-ShareAlike 3.0 Unported License</a>.