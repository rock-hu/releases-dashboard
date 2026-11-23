# Logback 1.6.8

## release on 20261119
## description
## changes
2026-11-19 Release of logback version 1.6.8

• <code>JsonEncoder</code> now always writes valid JSON, whatever the combination  

of <code>with*</code> options. All strings, including logger names and stack  

trace elements, are now escaped.

• In the output of <code>JsonEncoder</code>, null values are now written as  

<code>null</code> instead of <code>"null"</code>, and numeric and boolean arguments as  

JSON numbers and booleans. Markers are written by name. Consumers  

relying on the previous format may need to be updated.

• <code>JsonEncoder</code> admits the new <em>withCallerData</em> option, disabled by  

default.

• The new <code>JsonEventReader</code> class reads the output of <code>JsonEncoder</code>  

back into logging events. It accepts output written by logback  

versions since 1.3.8 and adds no new dependency.

• Fixed <code>KryoDecoder</code> looping forever on certain damaged  

streams. <code>KryoDecoder</code> can now start decoding at any epoch header  

and stop early via <code>decodeWhile</code>.

• A bit-wise identical binary of this version can be reproduced by  

building from <a href="https://github.com/qos-ch/logback">source code</a> at commit <a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/qos-ch/logback/commit/2f625e4c587b6bd33aa3e97576c040cb03140c8d/hovercard" href="https://github.com/qos-ch/logback/commit/2f625e4c587b6bd33aa3e97576c040cb03140c8d"><tt>2f625e4</tt></a>  

associated with the tag <code>v_1.6.8</code>. The release was built using Java  

"21" 2023-10-17 LTS build 21.0.1.+12-LTS-29 under Linux Debian 11.6.

