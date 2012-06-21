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
**xugrep [--r2]** _xupath_ _file_ **...**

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
_--RE_
If set to LE, this tells our tool to escape newlines within each of the result strings so that each 
match fits neatly on a single line.  In future implementations, a practitioner should be able to specify how to 
escape the newline since different characters are meaningful to different file formats.

## <a id="FILES"></a> FILES
Currently, the xugrep(1) command operates on hard-coded grammars.  In future releases, however,
it will operate on grammars in the XUPATH.

## <a id="DIAGNOSTICS"></a> DIAGNOSTICS
Currently there are no error codes.  In future releases, however, we will be thinking more carefully about
error codes and how to report these errors back to the calling environment.

## <a id="EXAMPLES"></a> EXAMPLES
### <a id="EXAMPLES.C"></a> C
* ``xugrep --R2=LE "//cspec:function" ./data/test/c/example.v1.c``.  Extract all C function blocks from this source file.  
List one result per line.
* ``xugrep "//cspec:function" ./data/test/c/example.v1.c``.  Extract all C function blocks from this source file.
* ``xugrep "//builtin:line" ./data/test/c/example.v1.c``.  Extract all lines from this C source file.
* ``xugrep "//cspec:function/builtin:line" ./data/test/c/example.v1.c``.  Extract all C function blocks from this source file 
and then extract all lines within each function.

### <a id="EXAMPLES.Cisco IOS"></a> Cisco IOS
* ``xugrep --R2=LE "//ios:interface" ./data/test/cisco_ios/router.v1.example``.  Extract all Cisco IOS interface blocks from this source file.
* ``xugrep --R2=LE "//ios:interface/builtin:line" ./data/test/cisco_ios/router.v1.example``.  Extract all lines from the context of Cisco IOS interface blocks.
* ``xugrep --R2=LE "//ios:interface/builtin:word" ./data/test/cisco_ios/router.v1.example``.  Extract all words within the context of Cisco IOS interface blocks.
* ``xugrep --R2=LE "//ios:vlan" ./data/test/cisco_ios/router.v1.example``.  Extract all vlans in the Cisco IOS router

## <a id="BUGS"></a> BUGS
There are likely plenty of bugs as this is the first release of xugrep(1).

## <a id="AUTHOR"></a> AUTHOR
Gabriel A. Weaver

## <a id="SEE_ALSO"></a> SEE ALSO
grep(1), [xudiff(1)](xudiff1), [xuwc(1)](xuwc1).

---
<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/3.0/"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-nc-sa/3.0/88x31.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" href="http://purl.org/dc/dcmitype/Text" property="dct:title" rel="dct:type">XUTools Wiki</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="https://github.com/gabriel-weaver/xutools/wiki" property="cc:attributionName" rel="cc:attributionURL">Gabriel A. Weaver</a> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/3.0/">Creative Commons Attribution-NonCommercial-ShareAlike 3.0 Unported License</a>.
