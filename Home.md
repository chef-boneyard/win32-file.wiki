## The win32-file gem

The win32-file gem reopens the core File class, adding several new methods, while also redefining certain existing methods.

### File.basename

This was redefined because, in our opinion, the MRI version did not handle root paths properly. Our contention is that the basename of a root path is itself, i.e. getting less than the `//server/share` path doesn't make sense because `//server` (or even just `/`) is not a valid path.

In addition, our version automatically converts all forward slashes to back slashes.

    # MRI
    File.basename("C:/")       # => /
    File.basename("//foo/bar") # => //foo

    # win32-file
    File.basename("C:/")       # => "C:\\"
    File.basename("//foo/bar") # => "\\\\foo\\bar"