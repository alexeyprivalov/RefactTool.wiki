This small simple tool helps to decompose a large c project using pre-generated ctags file.
Lets explain this using turbo httpd: https://acme.com/software/thttpd/ source code:

1. First of all create directory tree like this:

```    
    ---libhttp
         |-libhttpd.c
         |-ctags.txt <empty file>
         |-file_map.txt <empty file>
         |-namespace_map.txt <empty file>
    ---refact_out
         |-<empty>
    ---refact_tools
         |-ctags.walker.pl
         |-ExtractFnc.pm
         |-ExtractVars.pm
```
    
2. Generate ctags file:
```
   cd refact_tools
   ctags -f ../libhttpd/ctags1.txt ../libhttpd/libhttpd.c
```

3. Create namespace and file mapping for ctag objects:
```
file_map.txt:
/httpd_/	libhttp
/send_/	libhttp
/str/	libhttp
/cgi/	libhttp
/mime/	libhttp
/auth/	libhttp
/.+/	libutil
```
(It should be TAB between regexp and target)
```
namespace_map.txt:
/httpd_/	httpserver
/send_/	transmit
/str/	string
/cgi/	cgi
/mime/	mime
/auth/	auth
/.+/	utils
```

4. And generate new code..
```
./ctags.walker.pl ../libhttpd/ctags.txt ../libhttpd/file_map.txt ../libhttpd/namespace_map.txt
```
5. Result should be like this:
![](https://1drv.ms/i/s!AoOONsezBS0UgtMVfuPBzHBvfi801w)