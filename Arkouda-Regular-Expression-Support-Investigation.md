Notes/documentation of efforts for [Issue #894](https://github.com/Bears-R-Us/arkouda/issues/894): investigate parallel application of regex to ak.Strings arrays

## Getting started with re2 in Chapel:

Set the environment variable `export CHPL_REGEXP` to `re2`
```shell
export CHPL_REGEXP=re2
```
navigate to where chapel is located and run `make`

## Getting started with re2 in Python:
install re2 python wrapper package with conda or pip
```shell
conda install re2
```

and install re2 by following instructions [here](https://github.com/google/re2/wiki/Install) or using `apt-get install libre2-dev`
```shell
git clone https://code.googlesource.com/re2
cd re2
make
make test
make install
make testinstall
```

## Example Chapel program
```C
module RegexExample {
  use IO;
  use Regexp;

  proc main () throws {
    writeln("String Example:");
    var strRegexp = compile("a+");
    var practiceString: string = "aaaabaaaba";
    for i in strRegexp.matches(practiceString) {
      var match: reMatch = i[0];
      if match {
        writeln(match);
        var offset: byteIndex = match.offset;
        var size: int = match.size;

        // two ways to access match: using `this` or directly indexing with offsets and size
        writeln(practiceString.this(match));
        writeln(practiceString[offset..#size]);
      }
    }
    writeln("End String Example \n");

    writeln("Bytes Example:");
    var byteRegexp = compile(b"a+");
    var practiceBytes: bytes = b"aaaabaaaba";
    for i in byteRegexp.matches(practiceBytes) {
      var match: reMatch = i[0];
      if match {
        writeln(match);
        var offset: byteIndex = match.offset;
        var size: int = match.size;

        // two ways to access match: using `this` or directly indexing with offsets and size
        writeln(practiceBytes.this(match));
        writeln(practiceBytes[offset..#size]);
      }
    }
    writeln("End Bytes Example");
  }
}
```

```shell
$ chpl -o regex RegexExample.chpl
$ ./regex
String Example:
(matched = true, offset = 0, size = 4)
aaaa
aaaa
(matched = true, offset = 5, size = 3)
aaa
aaa
(matched = true, offset = 9, size = 1)
a
a
End String Example

Bytes Example:
(matched = true, offset = 0, size = 4)
aaaa
aaaa
(matched = true, offset = 5, size = 3)
aaa
aaa
(matched = true, offset = 9, size = 1)
a
a
End Bytes Example
```

## Initial Approach Idea
* Have users build an `re2` regex in python (make re2 a dependency) and send that over as JSON to reconstruct `re2` regex on the chapel side
* Apply search/match against each string in a segstring object in a data parallel fashion
* Return position (offset and size) and/or value (as SegString) of matches


## Resources
* Chapel documentation on regexp (built on google-re2): https://chapel-lang.org/docs/modules/standard/Regexp.html
* re2 github: https://github.com/google/re2/
* re2 PyPI wrapper: https://pypi.org/project/google-re2/
* re2 conda-forge: https://anaconda.org/conda-forge/re2

