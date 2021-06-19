| Functions        |  Syntax     | Variables                     | File handles | Misc                         |
|------------------|-------------|-------------------------------|--------------|------------------------------|
| -A               | __DATA__    | $!                            | ARGV         | %+                           |
| -B               | __END__     | $"                            | ARGVOUT      | %-                           |
| -b               | __FILE__    | $#                            | STDERR       | 1                            |
| -C               | __LINE__    | $$                            | STDIN        | 2                            |
| -c               | __PACKAGE__ | $%                            | STDOUT       | 3                            |
| -d               | and         | $&                            |              | 4                            |
| -e               | cmp         | $'                            |              | 5                            |
| -f               | continue    | $(                            |              | 6                            |
| -g               | CORE        | $)                            |              | 7                            |
| -k               | do          | $*                            |              | 8                            |
| -l               | else        | $+                            |              | 9                            |
| -M               | elsif       | $,                            |              | :bytes                       |
| -O               | eq          | $-                            |              | :crlf                        |
| -o               | exp         | $.                            |              | :mmap                        |
| -p               | for         | $/                            |              | :perlio                      |
| -r               | foreach     | $0                            |              | :pop                         |
| -R               | ge          | $:                            |              | :raw                         |
| -S               | gt          | $;                            |              | :stdio                       |
| -s               | if          | $<                            |              | :unix                        |
| -T               | le          | $=                            |              | :utf8                        |
| -t               | lock        | $>                            |              | :win32                       |
| -u               | lt          | $?                            |              | @F                           |
| -w               | m           | $@                            |              | _                            |
| -W               | ne          | $[                            |              | __DIE__                      |
| -X               | no          | $\                            |              | __WARN__                     |
| -x               | or          | $]                            |              | a                            |
| -z               | package     | $^                            |              | abs2rel                      |
| abs              | q           | $^A                           |              | ACCUMULATOR                  |
| accept           | qq          | $^C                           |              | ARG                          |
| alarm            | qr          | $^CHILD_ERROR_NATIVE          |              | b                            |
| atan2            | qw          | $^D                           |              | back                         |
| AUTOLOAD         | qx          | $^E                           |              | basename                     |
| BEGIN            | s           | $^ENCODING                    |              | BASETIME                     |
| bind             | sub         | $^F                           |              | begin                        |
| binmode          | tr          | $^H                           |              | builder                      |
| bless            | unless      | $^I                           |              | can                          |
| break            | until       | $^L                           |              | can_ok                       |
| caller           | while       | $^M                           |              | canonpath                    |
| chdir            | xor         | $^N                           |              | carp                         |
| CHECK            | y           | $^O                           |              | case_tolerant                |
| chmod            |             | $^OPEN                        |              | catdir                       |
| chomp            |             | $^P                           |              | catfile                      |
| chop             |             | $^R                           |              | catpath                      |
| chown            |             | $^RE_DEBUG_FLAGS              |              | CHILD_ERROR                  |
| chr              |             | $^RE_TRIE_MAXBUF              |              | CHILD_ERROR_NATIVE           |
| chroot           |             | $^S                           |              | CLEAR                        |
| close            |             | $^T                           |              | CLOSE                        |
| closedir         |             | $^TAINT                       |              | cluck                        |
| connect          |             | $^UNICODE                     |              | cmp_ok                       |
| cos              |             | $^UTF8LOCALE                  |              | COMPILING                    |
| crypt            |             | $^V                           |              | confess                      |
| dbmclose         |             | $^W                           |              | copy                         |
| dbmopen          |             | $^WARNING_BITS                |              | cp                           |
| defined          |             | $^WIDE_SYSTEM_CALLS           |              | croak                        |
| delete           |             | $^X                           |              | curdir                       |
| DESTROY          |             | $_                            |              | cut                          |
| die              |             | $`                            |              | DATA                         |
| dump             |             | $a                            |              | DEBUGGING                    |
| each             |             | $ACCUMULATOR                  |              | DELETE                       |
| END              |             | $ARG                          |              | devnull                      |
| endgrent         |             | $ARGV                         |              | diag                         |
| endhostent       |             | $b                            |              | dirname                      |
| endnetent        |             | $BASETIME                     |              | EFFECTIVE_GROUP_ID           |
| endprotoent      |             | $CHILD_ERROR                  |              | EFFECTIVE_USER_ID            |
| endpwent         |             | $COMPILING                    |              | EGID                         |
| endservent       |             | $DEBUGGING                    |              | ENCODING                     |
| eof              |             | $EFFECTIVE_GROUP_ID           |              | end                          |
| eval             |             | $EFFECTIVE_USER_ID            |              | ENV                          |
| exec             |             | $EGID                         |              | eq_array                     |
| exists           |             | $ERRNO                        |              | eq_hash                      |
| exit             |             | $EUID                         |              | eq_set                       |
| fcntl            |             | $EVAL_ERROR                   |              | ERRNO                        |
| fileno           |             | $EXCEPTIONS_BEING_CAUGHT      |              | EUID                         |
| flock            |             | $EXECUTABLE_NAME              |              | EVAL_ERROR                   |
| fork             |             | $EXTENDED_OS_ERROR            |              | EXCEPTIONS_BEING_CAUGHT      |
| format           |             | $FORMAT_FORMFEED              |              | EXECUTABLE_NAME              |
| formline         |             | $FORMAT_LINE_BREAK_CHARACTERS |              | EXISTS                       |
| getc             |             | $FORMAT_LINES_LEFT            |              | EXTEND                       |
| getgrent         |             | $FORMAT_LINES_PER_PAGE        |              | EXTENDED_OS_ERROR            |
| getgrgid         |             | $FORMAT_NAME                  |              | fail                         |
| getgrnam         |             | $FORMAT_PAGE_NUMBER           |              | FETCH                        |
| gethostbyaddr    |             | $FORMAT_TOP_NAME              |              | FETCHSIZE                    |
| gethostbyname    |             | $GID                          |              | file_name_is_absolute        |
| gethostent       |             | $INPLACE_EDIT                 |              | fileparse                    |
| getlogin         |             | $INPUT_LINE_NUMBER            |              | fileparse_set_fstype         |
| getnetbyaddr     |             | $INPUT_RECORD_SEPARATOR       |              | find                         |
| getnetbyname     |             | $LAST_MATCH_END               |              | finddepth                    |
| getnetent        |             | $LAST_PAREN_MATCH             |              | FIRSTKEY                     |
| getpeername      |             | $LAST_REGEXP_CODE_RESULT      |              | FORMAT_FORMFEED              |
| getpgrp          |             | $LIST_SEPARATOR               |              | FORMAT_LINE_BREAK_CHARACTERS |
| getppid          |             | $MATCH                        |              | FORMAT_LINES_LEFT            |
| getpriority      |             | $MULTILINE_MATCHING           |              | FORMAT_LINES_PER_PAGE        |
| getprotobyname   |             | $NR                           |              | FORMAT_NAME                  |
| getprotobynumber |             | $OFMT                         |              | FORMAT_PAGE_NUMBER           |
| getprotoent      |             | $OFS                          |              | FORMAT_TOP_NAME              |
| getpwent         |             | $ORS                          |              | freeze                       |
| getpwnam         |             | $OS_ERROR                     |              | GETC                         |
| getpwuid         |             | $OSNAME                       |              | GetOptions                   |
| getservbyname    |             | $OUTPUT_AUTO_FLUSH            |              | GID                          |
| getservbyport    |             | $OUTPUT_FIELD_SEPARATOR       |              | head1                        |
| getservent       |             | $OUTPUT_RECORD_SEPARATOR      |              | head2                        |
| getsockname      |             | $PERL_VERSION                 |              | head3                        |
| getsockopt       |             | $PERLDB                       |              | head4                        |
| glob             |             | $PID                          |              | HOME                         |
| gmtime           |             | $POSTMATCH                    |              | INC                          |
| goto             |             | $PREMATCH                     |              | INPLACE_EDIT                 |
| grep             |             | $PROCESS_ID                   |              | INPUT_LINE_NUMBER            |
| hex              |             | $PROGRAM_NAME                 |              | INPUT_RECORD_SEPARATOR       |
| index            |             | $REAL_GROUP_ID                |              | is                           |
| INIT             |             | $REAL_USER_ID                 |              | is_deeply                    |
| int              |             | $RS                           |              | ISA                          |
| ioctl            |             | $SUBSCRIPT_SEPARATOR          |              | isa                          |
| join             |             | $SUBSEP                       |              | isa_ok                       |
| keys             |             | $SYSTEM_FD_MAX                |              | isnt                         |
| kill             |             | $UID                          |              | item                         |
| last             |             | $WARNING                      |              | LAST_MATCH_END               |
| lc               |             | $|                            |              | LAST_MATCH_START             |
| lcfirst          |             | $~                            |              | LAST_PAREN_MATCH             |
| length           |             | %!                            |              | LAST_REGEXP_CODE_RESULT      |
| link             |             | %^H                           |              | LAST_SUBMATCH_RESULT         |
| listen           |             | %ENV                          |              | like                         |
| local            |             | %INC                          |              | LIST_SEPARATOR               |
| localtime        |             | %OVERLOAD                     |              | LOGDIR                       |
| log              |             | %SIG                          |              | longmess                     |
| lstat            |             | @+                            |              | MATCH                        |
| map              |             | @-                            |              | mkdtemp                      |
| mkdir            |             | @_                            |              | mkpath                       |
| msgctl           |             | @ARGV                         |              | mkstemp                      |
| msgget           |             | @INC                          |              | mkstemps                     |
| msgrcv           |             | @LAST_MATCH_START             |              | mktemp                       |
| msgsnd           |             |                               |              | move                         |
| my               |             |                               |              | MULTILINE_MATCHING           |
| next             |             |                               |              | mv                           |
| not              |             |                               |              | NEXTKEY                      |
| oct              |             |                               |              | no_upwards                   |
| open             |             |                               |              | NR                           |
| opendir          |             |                               |              | OFS                          |
| ord              |             |                               |              | ok                           |
| our              |             |                               |              | OPEN                         |
| pack             |             |                               |              | ORS                          |
| pipe             |             |                               |              | OS_ERROR                     |
| pop              |             |                               |              | OSNAME                       |
| pos              |             |                               |              | OUTPUT_AUTOFLUSH             |
| print            |             |                               |              | OUTPUT_FIELD_SEPARATOR       |
| printf           |             |                               |              | OUTPUT_RECORD_SEPARATOR      |
| prototype        |             |                               |              | over                         |
| push             |             |                               |              | pass                         |
| quotemeta        |             |                               |              | PATH                         |
| rand             |             |                               |              | path                         |
| read             |             |                               |              | PERL5DB                      |
| readdir          |             |                               |              | PERL5DB_THREADED             |
| readline         |             |                               |              | PERL5LIB                     |
| readlink         |             |                               |              | PERL5OPT                     |
| readpipe         |             |                               |              | PERL5SHELL                   |
| recv             |             |                               |              | PERL_ALLOW_NON_IFS_LSP       |
| redo             |             |                               |              | PERL_DEBUG_MSTATS            |
| ref              |             |                               |              | PERL_DESTRUCT_LEVEL          |
| rename           |             |                               |              | PERL_DL_NONLAZY              |
| require          |             |                               |              | PERL_ENCODING                |
| reset            |             |                               |              | PERL_HASH_SEED               |
| return           |             |                               |              | PERL_HASH_SEED_DEBUG         |
| reverse          |             |                               |              | PERL_ROOT                    |
| rewinddir        |             |                               |              | PERL_SIGNALS                 |
| rindex           |             |                               |              | PERL_UNICODE                 |
| rmdir            |             |                               |              | PERL_VERSION                 |
| say              |             |                               |              | PERLDB                       |
| scalar           |             |                               |              | PERLIO                       |
| seek             |             |                               |              | PERLIO_DEBUG                 |
| seekdir          |             |                               |              | PERLLIB                      |
| select           |             |                               |              | PID                          |
| semctl           |             |                               |              | plan                         |
| semget           |             |                               |              | pod                          |
| semop            |             |                               |              | POP                          |
| send             |             |                               |              | POSTMATCH                    |
| setgrent         |             |                               |              | PREMATCH                     |
| sethostent       |             |                               |              | PRINT                        |
| setnetent        |             |                               |              | PRINTF                       |
| setpgrp          |             |                               |              | PROCESS_ID                   |
| setpriority      |             |                               |              | PROGRAM_NAME                 |
| setprotoent      |             |                               |              | PUSH                         |
| setpwent         |             |                               |              | RE_DEBUG_FLAGS               |
| setservent       |             |                               |              | RE_TRIE_MAXBUF               |
| setsockopt       |             |                               |              | READ                         |
| shift            |             |                               |              | READLINE                     |
| shmctl           |             |                               |              | REAL_GROUP_ID                |
| shmget           |             |                               |              | REAL_USER_ID                 |
| shmread          |             |                               |              | rel2abs                      |
| shmwrite         |             |                               |              | require_ok                   |
| shutdown         |             |                               |              | rmscopy                      |
| sin              |             |                               |              | rmtree                       |
| sleep            |             |                               |              | rootdir                      |
| socket           |             |                               |              | RS                           |
| socketpair       |             |                               |              | safe_level                   |
| sort             |             |                               |              | SHIFT                        |
| splice           |             |                               |              | shortmess                    |
| split            |             |                               |              | SIG                          |
| sprintf          |             |                               |              | skip                         |
| sqrt             |             |                               |              | SKIP:                        |
| srand            |             |                               |              | SPLICE                       |
| stat             |             |                               |              | splitdir                     |
| state            |             |                               |              | splitpath                    |
| study            |             |                               |              | STORE                        |
| substr           |             |                               |              | STORESIZE                    |
| symlink          |             |                               |              | SUBSCRIPT_SEPARATOR          |
| syscall          |             |                               |              | SUBSEP                       |
| sysopen          |             |                               |              | SYSTEM_FD_MAX                |
| sysread          |             |                               |              | TAINT                        |
| sysseek          |             |                               |              | tempdir                      |
| system           |             |                               |              | tempfile                     |
| syswrite         |             |                               |              | thaw                         |
| tell             |             |                               |              | TIEARRAY                     |
| telldir          |             |                               |              | TIEHANDLE                    |
| tie              |             |                               |              | TIEHASH                      |
| tied             |             |                               |              | TIESCALAR                    |
| time             |             |                               |              | tmpdir                       |
| times            |             |                               |              | tmpfile                      |
| truncate         |             |                               |              | tmpnam                       |
| uc               |             |                               |              | TODO:                        |
| ucfirst          |             |                               |              | todo_skip                    |
| umask            |             |                               |              | UID                          |
| undef            |             |                               |              | UNICODE                      |
| UNITCHECK        |             |                               |              | unlike                       |
| unlink           |             |                               |              | unlink0                      |
| unpack           |             |                               |              | UNSHIFT                      |
| unshift          |             |                               |              | UNTIE                        |
| untie            |             |                               |              | updir                        |
| use              |             |                               |              | use_ok                       |
| utime            |             |                               |              | UTF8CACHE                    |
| values           |             |                               |              | UTF8LOCALE                   |
| vec              |             |                               |              | VERSION                      |
| wait             |             |                               |              | WARNING                      |
| waitpid          |             |                               |              | WARNING_BITS                 |
| wantarray        |             |                               |              | WIN32_SLOPPY_STAT            |
| warn             |             |                               |              | WRITE                        |
| write            |             |                               |              |                              |
