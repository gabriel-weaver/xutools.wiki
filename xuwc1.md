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
xuwc - Count the number of strings in the language of a grammar production.

## <a id="SYNOPSIS"></a> SYNOPSIS
**xuwc [_--count_][_--re\_count_][_--context_][_--re\_context_]** _xupath_ _file_ **...**

## <a id="DESCRIPTION"></a> DESCRIPTION
xuwc(1) generalizes wc(1) to count the number of strings in the language of an xupath.  

Traditional wc(1) counts the number of words, lines, characters, or bytes 
contained in each input file or standard input.

xuwc(1) generalizes wc(1) to count strings in the language of an xupath and to report
those counts relative to language-specific contexts.

The xupath specifies the strings to count as well as the context in which to report counts.
When no options are specified xuwc(1) will count the number of matches to the xupath within the
file.

All files are processed in the order specified.

## <a id="OPTIONS"></a> OPTIONS
_--count_
The production references that we should count.  By default, this is the final step in the provided
xupath.  However, this may also be set to builtin:byte, builtin:character, builtin:word, or builtin:line.  

_--count\_regexp_
Count the number of occurrences in the language of this regular expression.  We currently use Python
regular expressions but this may change.

_--context_
The context in which to report counts.  By default, this is the file.  However, it could be any step of
the xupath.  If one uses the count option, however, context should be set to the final step in the xupath.

_--re\_context_
One could imagine (emphasis on imagine) specifying a regular expression that defines a context in which
to report counts.  This is not implemented.

## <a id="FILES"></a> FILES
Currently, the xuwc(1) command operates on hard-coded grammars.  In future releases, however, it will operate
on grammars in the XUPATH.  

## <a id="ENVIRONMENT"></a> ENVIRONMENT
_XUPATH_.  The path at which the xutools grammar library resides.

## <a id="DIAGNOSTICS"></a> DIAGNOSTICS
Currently there are no error codes.  In future releases, however, we will be thinking more carefully about
error codes and how to report these errors back to the calling environment.

## <a id="EXAMPLES"></a> EXAMPLES
### <a id="EXAMPLES.C"></a> C
* ``xuwc "//cspec:function" ./data/test/c/example.v1.c``.  Count the number of functions in the C source file.

### <a id="EXAMPLES.Cisco IOS"></a> Cisco IOS
* ``xuwc "//ios:interface" ./data/test/cisco_ios/router.v1.example``.  Count the number of Cisco IOS interfaces in the router configuration file.  
* ``xuwc --count=builtin:line --context=ios:interface "//ios:interface/builtin:line" ./data/test/cisco_ios/router.v1.example``.  Count the number of lines within each interface
* ``xuwc --count=builtin:byte --context=builtin:line "//ios:interface/builtin:line" ./data/test/cisco_ios/router.v1.example``.  Count the number of bytes within each line.

## <a id="BUGS"></a> BUGS
There are likely plenty of bugs as this is the first release of xuwc(1).

## <a id="AUTHOR"></a> AUTHOR
Gabriel A. Weaver

## <a id="SEE_ALSO"></a> SEE ALSO
wc(1), [xudiff(1)](xudiff1), [xugrep(1)](xugrep1).

---
<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/3.0/"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-nc-sa/3.0/88x31.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" href="http://purl.org/dc/dcmitype/Text" property="dct:title" rel="dct:type">XUTools Wiki</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="https://github.com/gabriel-weaver/xutools/wiki" property="cc:attributionName" rel="cc:attributionURL">Gabriel A. Weaver</a> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/3.0/">Creative Commons Attribution-NonCommercial-ShareAlike 3.0 Unported License</a>.
