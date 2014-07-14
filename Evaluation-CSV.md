I used to use
[FileLib::readCsv()](https://github.com/dereuromark/tools/blob/master/Lib/Utility/FileLib.php) - and FileLib::readCsvFromString.
But that proofed to be difficult with custom settings and more complex CSV files.
So I use this only for internal and small files.

In general it is better to use the more advanced PHP wrapper libs around it.

I evaluated:
- https://github.com/thephpleague/csv (very advanced)
- https://github.com/goodby/csv (also quite advanced)
- https://github.com/kzykhys/PHPCsvParser (looks good)
- https://github.com/ockam/php-csv (simple)
- https://github.com/swt83/php-csv (simple)

And went with the first one.
I mainly liked the idea of filtering.