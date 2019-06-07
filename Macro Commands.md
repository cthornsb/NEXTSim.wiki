# Searching for Macro Commands

If you installed with the `-DBUILD_TOOLS_CMDSEARCH=ON` option, you may
use the command search executable to print all the currently defined
NEXTSim macro commands.

```bash
nextCmdSearch [options] [str1 str2 ...]
```

Called with no options, the executable will output **all** commands.
If one or more search strings are specified \(*str1* *str2*, etc\)
then a case-sensitive search will be done and all commands containing
one or more of the search strings will be displayed. If the `-v`
flag is passed, details about each command will also be displayed.
For example

```bash
nextCmdSearch -v Position trace
```

produces the following output

![nextCmdSearch output](images/cmdSearchOutput.png "nextCmdSearch output")
