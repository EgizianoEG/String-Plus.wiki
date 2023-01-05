++++
<div class="Header" align="center"><h1>Validator</h1></div>
<div class="Description" align="center">
    <p>
        The Validator Sub-Library is a collection of functions designed to check and validate strings. It provides a range of checks for various characteristics.
		<br/>
		These functions are useful for verifying the correctness and suitability of strings in various contexts.
    </p>
</div>
<br/>
++++

== Module Functions:

=== IsNumeric

*Purpose:* This function checks if the given string `Str` represents a numeric value. It returns `true` if the string is a numeric value, `false` otherwise. This function considers a numeric value as a string that can be converted to a number type, such as integer, float, or double.

*Syntax:* `IsNumeric(Str: string) -> boolean`

.*Parameters:*
- `Str`: The input string to check.

.*Retruns:*
- `boolean`: `true` if the input string represents a numeric value, `false` otherwise.

*Code Example:*
```lua
print(String.IsNumeric("123"))   -- Output: true
print(String.IsNumeric("-123"))  -- Output: true
print(String.IsNumeric("1.23"))  -- Output: true
print(String.IsNumeric("5e9"))   -- Output: true

print(String.IsNumeric("12 3"))  -- Output: false
print(String.IsNumeric("a123"))  -- Output: false
print(String.IsNumeric("123a"))  -- Output: false
print(String.IsNumeric(""))      -- Output: false
```

++++
<br/>
++++

=== IsInteger

*Purpose:* This function checks if the given string, Str, represents an integer value.

*Syntax:* `IsInteger(Str: string) -> boolean`

.*Parameters:*
- `Str`: The string to be checked.

.*Retruns:*
- `boolean`: A boolean value indicating whether the given string represents an integer value or not. If the string represents an integer value, the function returns `true`, otherwise it returns `false`.

*Code Example:*
```lua
print(String.IsInteger("123"))    -- Output: true
print(String.IsInteger("-456"))   -- Output: true
print(String.IsInteger("0"))      -- Output: true

print(String.IsInteger(""))       -- Output: false
print(String.IsInteger("123.4"))  -- Output: false
print(String.IsInteger("abc"))    -- Output: false
```

++++
<br/>
++++

=== IsAlpha

*Purpose:* checks if a string consists only of alphabetical characters and spaces. It returns a boolean value indicating whether the string is made up of only alphabetical characters and spaces or not.

*Syntax:* `IsAlpha(Str: string) -> boolean`

.*Parameters:*
- `Str`: The string to be checked.

.*Retruns:*
- `boolean`: A boolean value indicating whether the string is made up of only alphabetical characters or not.

*Code Example:*
```lua
print(String.IsAlpha("Hello"))  -- Output: true
print(String.IsAlpha("HELLO"))  -- Output: true
print(String.IsAlpha("AbCd EfG")) -- Output: true

print(String.IsAlpha(""))           -- Output: false
print(String.IsAlpha("12345"))      -- Output: false
print(String.IsAlpha("Hello123!"))  -- Output: false
print(String.IsAlpha("AbCdEfG1"))   -- Output: false
```

++++
<br/>
++++

=== IsAlphaNum

*Purpose:* A function that checks if a given string `Str` is alphanumeric or not. An alphanumeric string is a string that consists of only letters (a-z, A-Z) and digits (0-9) along with spaces if there any.

*Syntax:* `IsAlphaNum(Str: string) -> boolean`

.*Parameters:*
- `Str`: The string to be checked.

.*Retruns:*
- `boolean`:  a boolean value of `true` if the given string is alphanumeric and `false` if it's not.

*Code Example:*
```lua
print(String.IsAlphaNum("Abc123"))  -- Output: true
print(String.IsAlphaNum("Hello123"))  -- Output: true
print(String.IsAlphaNum("1234567890"))  -- Output: true
print(String.IsAlphaNum("Hello World"))  -- Output: true

print(String.IsAlphaNum("@#!$"))          -- Output: false  (Contains Punctuation Characters)
print(String.IsAlphaNum("Hello World!"))  -- Output: false  (Contains a Punctuation Character "!")
```

++++
<br/>
++++

=== IsBlank

*Purpose:* Checks if the given string is blank or empty.

*Syntax:* `IsBlank(Str: string) -> boolean -> boolean`

.*Parameters:*
- `Str`: A string to check if it is blank or not.

.*Retruns:*
- `boolean`: A boolean value indicating whether the given string is blank or not. A string is considered blank if it consists only of whitespace characters or is empty.

*Code Example:*
```lua
print(String.IsBlank(""))      -- Output: true
print(String.IsBlank("   "))   -- Output: true
print(String.IsBlank("\t\t    \n"))   -- Output: true

print(String.IsBlank("abc"))   -- Output: false
print(String.IsBlank("a b c")) -- Output: false
```

++++
<br/>
++++

=== IsUpper

*Purpose:* Checks if the provided string is uppercase. It returns a boolean value indicating if the string is uppercase or not.

*Syntax:* `IsUpper(Str: string) -> boolean`

.*Parameters:*
- `Str`: A string to check if it is upper-case or not.

.*Retruns:*
- `boolean`: `true` if the input string does Not contain any lower-case characters, otherwise, the returned value is `false`.

*Code Example:*
```lua
print(String.IsUpper("HELLO WORLD!")) -- Output: true
print(String.IsUpper("HELLO  WORLD")) -- Output: true
print(String.IsUpper("HELLO WORD! @911")) -- Output: true

print(String.IsUpper("123"))          -- Output: false (Conains Only Numbers)
print(String.IsUpper("HELLO World!")) -- Output: false (The string contains lower-case characters)
print(String.IsUpper("hello world"))  -- Output: false (The string is all lower-case)
```

++++
<br/>
++++

=== IsLower

*Purpose:* Checks if the provided string is lowercase. It returns a boolean value indicating if the string is lowercase or not.

*Syntax:* `IsLower(Str: string) -> boolean`

.*Parameters:*
- `Str`: A string value to be checked.

.*Retruns:*
- `boolean`: A boolean value indicating if the provided string is lower-case or not.

*Code Example:*
```lua
print(String.IsLower("hello"))        -- Output: true
print(String.IsLower("hello123"))     -- Output: true
print(String.IsLower("hello, @911"))  -- Output: true

print(String.IsLower(""))        -- Output: false
print(String.IsLower("123"))     -- Output: false
print(String.IsLower("HELLO"))   -- Output: false
```

++++
<br/>
++++

=== IsTagged

*Purpose:* This function checks whether a given string is possibly tagged or not.

*Syntax:* `IsTagged(Str: string) -> boolean`

.*Parameters:*
- `Str`: The string to check.
- `FullMatch` (Optional): A boolean value indicating whether the given string should be entirely tagged or just be a part of it. The default value is true.

.*Retruns:*
- `boolean`: A boolean value indicating whether the given string is possibly tagged or not.

*Code Example:*
```lua
print(String.IsTagged("Hello World"))  -- Output: false
print(String.IsTagged("### Hello World"))  -- Output: false (Somewhat tagged but the FullMatch is on)
print(String.IsTagged("##### World"))      -- Output: false (FullMatch is on)

print(String.IsTagged("############"))     -- Output: true (The entire string is tagged)
print(String.IsTagged("Hello ### World", false))    -- Output: true
print(String.IsTagged("Hello World #####", false))  -- Output: true
```

++++
<br/>
++++

=== IsTagged

*Purpose:* This function checks whether a given string is possibly tagged or not. +
A string is considered tagged if it is only contains hashtags `"\#"` if `FullMatch` is `true` or `nil`, also, considered tagged if it contains three or more hashtags in sequence `"###"` while `FullMatch` is `false`.

*Syntax:* `IsTagged(Str: string) -> boolean`

.*Parameters:*
- `Str`: The string to check.
- `FullMatch` (Optional): A boolean value indicating whether the given string should be entirely tagged or just be a part of it. The default value is true.

.*Retruns:*
- `boolean`: A boolean value indicating whether the given string is possibly tagged or not.

*Code Example:*
```lua
print(String.IsTagged("Hello World"))  -- Output: false
print(String.IsTagged("### Hello World"))  -- Output: false (Somewhat tagged but the FullMatch is on)
print(String.IsTagged("##### World"))      -- Output: false (FullMatch is on)

print(String.IsTagged("############"))     -- Output: true (The entire string is tagged)
print(String.IsTagged("Hello ### World", false))    -- Output: true
print(String.IsTagged("Hello World #####", false))  -- Output: true
```

++++
<br/>
++++

=== IsASCII

*Purpose:* Checks if a given string Str is an ASCII string or not. +
An ASCII string is a string that only contains ASCII characters, which are a set of 128 characters (0-127) defined in the ASCII standard.

*Syntax:* `IsASCII(Str: string) -> boolean`

.*Parameters:*
- `Str`: The string to check.

.*Retruns:*
- `boolean`: A boolean value indicating whether the input string `Str` consists only of ASCII characters (code points 0-127).

*Code Example:*
```lua
print(String.IsASCII(""))                -- Output: true
print(String.IsASCII("Hello, World!"))   -- Output: true
print(String.IsASCII("Hello, World!\n")) -- Output: true
print(String.IsASCII("Héllo, World!"))   -- Output: false (é is not an ascii character)
```

++++
<br/>
++++

=== IsPalindrome

*Purpose:* Used to determine if a given string is a palindrome. A palindrome is a word, phrase, number, or other sequence of characters that reads the same backward as forward.

*Syntax:* `IsPalindrome(Str: string, CaseSensitive: boolean?) -> boolean`

.*Parameters:*
- `Str`: The input string to check.
- `CaseSensitive` (Optional): A boolean value indicating whether the check should be case-sensitive or not. The default value is false.

.*Retruns:*
- `boolean`: A boolean value indicating whether the string is a palindrome or not.

*Code Example:*
```lua
print(String.IsPalindrome("Level"))        -- Output: true
print(String.IsPalindrome("racecar"))      -- Output: true
print(String.IsPalindrome("racecar", true)) -- Output: true
print(String.IsPalindrome("Madam", false)) -- Output: true

print(String.IsPalindrome("Madam", true))  -- Output: false
print(String.IsPalindrome("hello", true))  -- Output: false
```

++++
<br/>
++++

=== IsTitle

*Purpose:* Used to determine if a given string is a palindrome. A palindrome is a word, phrase, number, or other sequence of characters that reads the same backward as forward.

*Syntax:* `IsTitle(Str: string, Strict: boolean?) -> boolean`

.*Parameters:*
- `Str`: A string to check if it is a title.
- `Strict` (Optional): A boolean value that indicates whether to check if all words in the exception table are lowercase words except for the first character. If Strict is not provided, it is set to false by default.

.*Retruns:*
- `boolean`: A boolean value indicating whether Str is a title.

*Code Example:*
```lua
print(String.IsTitle("The Quick Brown Fox")) -- Output: true
print(String.IsTitle("The Quick Brown Fox", true)) -- Output: true
print(String.IsTitle("The Quick Brown Fox", false)) -- Output: true
print(String.IsTitle("The Catcher in the Rye", true)) -- Output: true
print(String.IsTitle("The Catcher in the Rye", false)) -- Output: true

print(String.IsTitle("The Quick brown Fox")) -- Output: false
print(String.IsTitle("the Quick Brown Fox")) -- Output: false
print(String.IsTitle("A man, a plan, a canal, Panama!", false)) -- Output: false
```