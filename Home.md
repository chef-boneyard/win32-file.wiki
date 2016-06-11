## The win32-file gem

The win32-file gem reopens the core File class, adding several new methods, while also redefining certain existing methods.

### File.basename

This was redefined because, in our opinion, the MRI version did not handle root paths properly. Our contention is that the basename of a root path is itself, i.e. getting less than the `//server/share` path doesn't make sense because `//server` (or even just `/`) is not a valid path.

In addition, our version automatically converts all forward slashes to back slashes, whereas MRI will simply mix and match depending on what the arguments were.

    # MRI
    File.basename("C:/")       # => /
    File.basename("//foo/bar") # => //foo

    # win32-file
    File.basename("C:/")       # => "C:\\"
    File.basename("//foo/bar") # => "\\\\foo\\bar"

### File.dirname

This was originally redefined for the same reasons that `File.basename` was redefined. However, at some point in the Ruby 2.x lifecycle it was modified, and now behaves nearly the same as the win32-file gem. The only exception is that the win32-file gem converts all forward slashes to backslashes.

### File.join

Identical to the MRI method except that it converts all forward slashes to backslashes.

### File.split

This was modified because of the change to `File.basename` above, and root path handling in general.

    # MRI
    File.split("C:/")       # => ["C:/", "/"]
    File.split("//foo/bar") # => ["//foo/bar", "/"]

    # win32-file
    File.split("C:/")       # => ["C:/", ""]
    File.split("//foo/bar") # => ["/foo/bar", ""]

### File.long_path

This converts a file in 8.3 format into the full path name.

    File.long_path("C:/SOMEFI~1.txt") # => "C:/somefile.txt"

### File.short_path

This converts a long file name into 8.3 format.

    File.short_path("C:/documentation.doc" # => "C:/docume~1.doc"