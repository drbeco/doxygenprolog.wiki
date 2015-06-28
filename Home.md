#Wiki for DoxygenProlog: pl2dox

## A Prolog filter for Doxygen

### Example 1, Family Tree:

Non-stripped source code and doxygen site for a classical example of a genealogy tree.

[Family Tree](http://beco.cc/guru/dox/prolog/family/)

####Doxygen (1.8.8) configuration file

~~~
#---------------------------------------------------------------------------
# Options that deserve a second look
#---------------------------------------------------------------------------
PROJECT_NAME            = "Family tree"
PROJECT_NUMBER          = 1.0
PROJECT_BRIEF           = "A simple PROLOG template"
PROJECT_LOGO            = "boxe-80x80.jpg"
OPTIMIZE_OUTPUT_FOR_C   = NO
QUIET                   = YES
SOURCE_BROWSER          = YES
GENERATE_HTML           = YES
GENERATE_LATEX          = YES
GENERATE_MAN            = NO
INPUT                   = README.md groups.dox familia.pl
OUTPUT_DIRECTORY        = doc
HAVE_DOT                = YES
ALIASES                += inexample="\par Example\n\code"
ALIASES                += endinexample="\endcode\n"
ALIASES                += debug="\cond DEBUG\n"
ALIASES                += enddebug="\endcond\n"
EXTRACT_ALL             = YES
EXTRACT_STATIC          = YES
JAVADOC_AUTOBRIEF       = YES
FILE_PATTERNS           = *.pl *.prolog
FILTER_PATTERNS         = *.pl="pl2dox"
USE_MDFILE_AS_MAINPAGE  = README.md
EXTENSION_MAPPING      += pl=c
STRIP_CODE_COMMENTS     = NO
#QT_AUTOBRIEF            = YES
#MAN_EXTENSION           = .3
#GENERATE_RTF            = YES
#SHOW_INCLUDE_FILES      = NO
#ENABLED_SECTIONS        = DEBUG SKIPCODE
#OUTPUT_LANGUAGE         = Brazilian
~~~

### Example 2, The Wumpus World:

Non-stripped source code and doxygen site. Another classic. An skeleton for you to start.

[Wumpus World](http://beco.cc/guru/dox/prolog/cabecadura/)

####Doxygen (1.8.8) configuration file

Basically the same as above.
