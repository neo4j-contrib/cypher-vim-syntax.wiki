Hello!

Thanks for this plugin.  How are the cyntax colors set (through vim, itself, or perhaps the tcomment p;ugin, that I also have installed)?

A comment: the syntax highlighting does not appear to work for "numbered" files, e.g:
 
    glycolysis.3.cypher

but does work for

    glycolysis3.cypher

Except for the naming, the files are identical.  I'm guessing that issue is due to file name globbing, via this line:

    autocmd BufNewFile,BufRead *.cypher setfiletype cypher

