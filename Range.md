# Range

### Usage

`+range <min> <max> <input>`

Checks if input is within the parameters. Outputs "1" if

true, "0" if false. EXAMPLE: `call range.bat 1 10 5` returns "1"

Use call when using a program other than SECMD.bat

Variable is stored as `SRangeC`

`+range 1 10 5`

returns 1

`+range 1 10 11`

returns 0

`call C:\SECMD\JigglyBits\range.bat 1 10 5`

returns 1