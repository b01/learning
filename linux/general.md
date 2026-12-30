# General

Notes for in general everyday shelling.

Be sure to also check out [Bash Features] for all your Bashy needs!

## Case Statements

### In Array

If your items are stored in a space-delimited variable, pad both the list and
the search target with spaces inside a case statement to ensure exact word
matches (preventing partial matches like app matching apple):

```shell
items="apple banana cherry"
target="banana"

case " $items " in
    *" $target "*)
        echo "Found $target"
        ;;
    *)
        echo "$target not found"
        ;;
esac
```

## For Loop

Because spaces are part of the shell's default Internal Field Separator ($IFS),
leaving the variable unquoted in the loop header forces the shell to split it
into separate items.

```shell
items="apple banana cherry"

for item in $items
do
    echo "${item}"
done
```

If you are using Bash and your string might contain wildcards (*, ?) or
tabs/newlines you do not want to split on, convert the string into an array
first using read -ra, as shown in

```shell
#!/bin/bash
items="apple banana *.txt"

# Split strictly on spaces into an array without globbing
IFS=' ' read -r -a item_array <<< "$items"

for item in "${item_array[@]}"
do
    echo "${item}"
done
```


## Unix Philosophy

1. Write programs that do one thing and do it well.
2. Write programs to work together.
3. Write programs to handle text streams, because that is a universal interface.

## passwd

-S, --status
Display account status information. The status information
consists of 7 fields. The first field is the user's login
name. The second field indicates if the user account has a
locked password (L), has no password (NP), or has a usable
password (P). The third field gives the date of the last
password change. The next four fields are the minimum age,
maximum age, warning period, and inactivity period for the
password. These ages are expressed in days.

## Split String into Variables

```shell
read IP4 IP6 <<< "$(hostname -I)"
echo ${IP4}
echo ${IP6}
```

The `<<<` redirects the content of the output to read's standard input.

## Tar Usage

To tar a directory, use the command to create an uncompressed archive, or to
create a compressed gzip archive. The flag creates, shows progress, defines
the file name, and compresses.

Create a .tar.gz archive (compressed):

```shell
tar -czvf archive.tar.gz /path/to/directory
```

Key Options Breakdown

`-c` - Create a new archive.
`-v` - Verbose; list files as they are processed.
`-f` - Filename; specifies the name of the archive file.
`-z` - Compress with gzip.

Extract a tar file use `tar -xvf archive.tar`.

## While Loops

Loop through lines in a file

```shell
# Make a test file.
cat <<TXT | tee test-input-01.txt
01 02 03
04
05 06 07
TXT

# Loop over the file.
while read var1 var2 var3
do
   echo "var1 = ${var1}, var2 = ${var2}, var3 = ${var3}"
done < test-input-01.txt
```

`read` will read each word into a variable
`while` will loop on every newline and end on EOF.
Input is taken after `done`.
The structure of the look is also important:+
```shell
while <test>
do
    <commands>
done <optional>
```

## Send Output to File and Stdout

```shell
echo "Salam" | tee -a /var/log/worker.log
```

## Vim

Run one of these commands inside your active Vim session by pressing `:`
followed by the command:

* `:set mouse=` – Completely disables Vim's mouse handling. The terminal will
  regain control of the mouse, letting you highlight and copy text natively.
* `:set mouse-=a` – Removes mouse support from all modes. (Note: This may not
  work on certain modern Debian/Ubuntu-based distributions where default
  configurations override it).

Or you can disable Visual Mode permanently in `vi ~/.vimrc`.

```text
set mouse=
```

NOTE: You can hold the "SHIFT" key to temporarily use the mouse to copy text.

---

[Bash Features]: https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html