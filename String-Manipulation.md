The Kayki.StringUtils package provides a set of useful functions for manipulating strings in C#. Whether you need to reverse a string, count words, remove accents, or extract substrings safely, this package has you covered.

## Available Functions
### 1. Reverse
The Reverse function allows you to reverse the characters in a string.

```cs
using Kayki.StringUtils;

string reversed = StringHelper.Reverse("hello"); // Output: "olleh"
```
### 2. Word Count
The WordCount function counts the number of words in a string.

```cs
using Kayki.StringUtils;

int wordCount = StringHelper.WordCount("Hello World"); // Output: 2
```
### 3. Remove Accents
The RemoveAccents function removes accents from characters in a string.

```cs
using Kayki.StringUtils;

string withoutAccents = StringHelper.RemoveAccents("Café"); // Output: "Cafe"
```
### 4. Safe Substring
The SafeSubstring function safely extracts a substring from a string based on the provided start index and length.

```cs
using Kayki.StringUtils;

string safeSubstring = StringHelper.SafeSubstring("Hello World", 6, 5); // Output: "World"
```
## Example Usage
Here's how you can use these string manipulation functions in your code:

```cs
using Kayki.StringUtils;

string input = "Hello, this is a sample string.";

string reversed = StringHelper.Reverse(input);
int wordCount = StringHelper.WordCount(input);
string withoutAccents = StringHelper.RemoveAccents(input);
string safeSubstring = StringHelper.SafeSubstring(input, 7, 4);
```