# Yap Shell Reference

## Commands

You enter commands in Yap just like you do in any other shell. Type the command followed by any arguments; hit enter to execute:


```
yap> ls
yap> ls -G path/to/program
yap> ./a_program
```

## Pipes

Yap supports the standard notion of UNIX pipelines with the `|` character:

```
yap> cat foo.txt | grep -v bar | sort
```

## Conditionals

Yap supports logical AND and logical OR via the `&&` and `||` operators:

```
yap> script/pass && script/do_something_else
yap> script/fail || script/do_not_do_this
```

## Groups

Yap supports grouping a commands/expressions together using parentheses:

```
yap> (prog1 && (prog2 || prog3))
```

## Redirection

```
Shell language: redirection
# STDIN
yap> script/howdy < foo.txt

# STDOUT
yap> echo foo > foo.txt
yap> echo bar 1> bar.txt


#STDERR
yap> script/wazzup 2> errors.txt


# STDOUT and STDERR (different places)
yap> script/wazzup 1> output.txt 2> errors.txt


# NOT YET IMPLEMENTED
yap> script/wazzup 2>&1 output.txt
yap> echo baz >> baz.txt
```

## Environment variables

```
Shell language: env vars
# Current shell, passed to programs, no exporting
yap> FOO=foo
yap> echo $FOO
foo

# Current statement doesn't change previously defined FOO variable
# as seen by the output of the second echo statement
yap> FOO=bar echo $FOO ; echo $FOO
bar
foo

# doesn't have to be upper case
yap> a=b b=c
yap> echo $a $b
b c
```

## Shell expansions

```
# variable expansion
yap> FOO=bar
yap> echo $FOO    # expands to: echo bar
yap> echo "$FOO"  # expands to: echo "bar"
yap> echo '$FOO'  # no expansion in single quotes: echo '$FOO'


# tilde expansion (home directory expansion)
yap> cd ~    # expands to: cd /Users/zdennis
yap> echo ~  # expands to: echo /Users/zdennis
yap> echo "~"  # no expansion in double quotes: echo ~
yap> echo '~'  # no expansion in single quotes: echo ~


# word expansion
yap> echo a_{1,2,3,4}  # expands to: echo a_1 a_2 a_3 a_4
yap> echo "a_{1,2,3,4}"  # no expansion in double quotes: echo a_{1,2,3,4}
yap> echo 'a_{1,2,3,4}'  # no expansion in single quotes: echo a_{1,2,3,4}


# alias expansion (occurs only when looking for a command)
yap> alias ls='ls -G'
yap> alias rbfiles="ls *.rb"
yap> rbfiles # expands to 'ls *.rb', then expands again to: 'ls -G *.rb'
file1.rb
file2.rb
file3.rb
yap> echo rbfiles # does not occur when the alias is in argument position
rbfiles
```

## Command Substitutions

```
# This will send the output of 'cat' to the 'echo' command
yap> echo `cat file.txt`
```

Command substitutions behave differently in Yap then they do Bash or ZSH.

In yap, variable expansion occurs, but not tilde, word, or alias:

```
bash> FOO=bar
yap> echo '$FOO ~ a_{1,2} *' > yap.txt
yap> echo `cat yap.txt`
bar ~ a_{1,2} *
yap> cat yap.txt
$FOO ~ a_{1,2} *
```

In bash, globbing occurs, but not variable, tilde, or word expansion:

```
bash> FOO=bar && export FOO
bash> echo '$FOO ~ a_{1,2} *' > bash.txt
bash> echo `cat bash.txt`
$FOO ~ a_{1,2} file1 file2 file3
bash> cat bash.txt
$FOO ~ a_{1,2} *
```

In zsh, not even globbing is supported:

```
zsh> FOO=bar && export FOO
zsh> echo '$FOO ~ a_{1,2} *' > zsh.txt
zsh> echo `cat zsh.txt`
$FOO ~ a_{1,2} *
zsh> cat zsh.txt
$FOO ~ a_{1,2} *
```

## Multiline input

```
# unterminated quotes request additional input
# while keeping new lines intact
yap> echo "this is
> not done
> yet
> ok, done."
this is
not done
yet
ok, done.

# backslash indicates to treat multiple lines
# as a single line of input, no newlines
yap> echo this is \
> a great \
> day.
this is a great day.
```


## Tab Completion

Yap supports tab completion. The default tab completion is intelligent enough to distinguish between completing commands and arguments.

```
Shell language: tab completion
# when searching commands
#   - builtins
#   - user-defined functions
#   - aliases
#   - executables found in $PATH
#   - environment variables if leading $
yap> some_[tab]



# when searching arguments
#   - files in pwd
#   - directories in pwd
#   - environment variables if leading $
yap> some_program [tab]
```

## Repetition

Yap does not have the notion of a for loop. Instead, Yap provides the following ways to repetition and iteration structures:

```
# the simple form
yap> 2.times: echo foo
foo
foo


# the whole statement
yap> 2.times: echo foo ; echo baz
foo
baz
foo
baz

# parameterized
yap> 2.times as n: echo $n
1
2

# shadowing
yap> n=blargy
yap> 1.times as n: echo $n
1
yap> echo $n
blargy
```

### Repetition with blocks

```
# the simple form
yap> 2.times { echo foo } ; echo done
foo
foo
done

# parameterized
yap> 2.times { |n| echo $n } ; echo done
1
2
done

# shadowing
yap> n=blargy
yap> 1.times { |n| echo $n }
1
yap> echo $n
blargy
```


## Blocks

Yap can also utilize blocks for any command invocation.

```
# can come after any command
yap> ls *.rb {|f| echo $f }
file1.rb
file2.rb
file3.rb


# can be used to step thru files in groups (based on number of parameters
# provide to the block). Here we do two at a time:
yap> ls * { |file1, file2| echo file1 file2  }
file1 file2.rb
file3.txt file4.log
file5.yml
```


## Ranges

```
# just like ruby ranges, but no triple-dot non-inclusive range :(
yap> (0..1): echo foo
foo
foo

# parameterized
yap> (0..1) as n: echo $n
0
1

# w/block
yap> (0..1) { echo hi }
hi
hi

# w/block parameters
yap> (0..1) { |n| echo $n }
0
1

# w/block parameters
yap> (0..2) { |n, o| echo $n $o }
0 1
2
```

## Multi-line input

Yap supports two forms of multi-line input: lines ending with a backslash `\` and lines ending with an non-terminated quote.

When using a backslash for continuation Yap will executing all input given  on the first line that does not end with backslash:

```
yap> echo foo \
> bar \
> baz
foo
bar
baz
```

When using a non-terminated quote for continuation Yap will end on the first line that terminates the quote:

```
yap> echo "foo
> bar
> baz"
foo
bar
baz
```

## Aliases

Yap maintains a persisted list of aliases for you. Here's how to set an alias:

```
# this automatically persists the alias to disk as well
yap> alias foo="echo bar"
yap> foo
bar

# open a new yap instance
yap> foo
bar

# to list aliases
yap> alias
```

## Job Scheduling

Yap has very basic job scheduling. Jobs can be backgrounded using `Ctlr-Z` and resumed with the `fg` command:

```
yap> ./infinite-script-printing-a-dot-a-second
..............
<Ctrl-Z>
yap> fg
....
```
