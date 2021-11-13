WPGPT version for the documentation: **1.4** <br>
Source file: [src/js/wpgpt-checks.js](https://github.com/vlad-timotei/wpgp-tools/blob/main/src/js/wpgpt-checks.js)

## wpgpt_run_checks( original, translated )
This runs when called by `wpgpt_check_all_translations()` at page load and `wpgpt_check_this_translation()` when a translation is submitted.

### A. Placeholders
The following checks will happen, in this **order** and next checks in this list will be **skipped** if one of them is true:

1. If original placeholders > translated placeholders &rarr; Warning: Missing/broken placeholders.

2. If translated placeholders > original placeholders &rarr; Warning: Additional placeholders.

3. If original placeholders !== translated placeholders &rarr; Warning: Possible broken placeholders.

### B. Start character 
The following checks will happen, in this **order** and next checks in this list will be **skipped** if one of them is true:

1. If first translated character is `' '` and first original character is not `' '` &rarr; Warning: Additional start space

2. If first original character is `' '` and first translated character is not `' '` &rarr; Warning: Missing start space

### C. End character
If original end character is **different** than translation end character, then the following checks will happen, in this **order** and next checks in this list will be **skipped** if one of them is true:

1. If translation ends with space &rarr; Warning: Additional end space

2. If translation ends with Tab &rarr; Warning: Additional end tab

3. If original ends with space &rarr; Warning: Missing end space

4. If original ends with Tab &rarr; Warning: Missing end tab

5. If original ends with `:` &rarr; Warning: Missing end colon

6. If translation ends with `:` &rarr;Warning:  Additional end colon 

7. If original ends with `?` &rarr; Warning: Missing end question mark

8. If original ends with `!` &rarr; Warning: Missing end exclamation mark 

9. If original ends with `.` and **none** of these are true &rarr; Warning: Missing end period symbol
     - [x] translation ends with period symbol ( `.` or user defined)
     - [x] original `".` is  translated as `."` (a character - period symbol swap)
      *`"` can be any non-alpha-non-numeric symbol such as `) ' " ” ] }`*
     - [x] original `</tag>.` is  translated as `.</tag>`  (a tag - period symbol swap) 
     - [x] original end `...` is translated as `…` 
 
10. If translation ends with a period symbol ( `.` or user defined) and  **none** of these are true <br> &rarr; Warning: Additional end period symbol
     - [x] original ends end with `.`
     - [x] original `."` is translated as `".` (period symbol - character swap)
      *`"` can be any non-alpha-non-numeric symbol such as `) ' " ” ] }`*
     - [x] original `.</tag>` is translated as `</tag>.` (period symbol - tag swap) 
     - [x] original end  `…`  is translated as  `...`

### D. Others
#### D.1 Double spaces
- double spaces in original > double spaces in translated &rarr; Notice: Missing double spaces.
- double spaces in translated > double spaces in original &rarr; Warning: Additional double spaces.

#### D.2 Warning words
If a user defined word is found in translation &rarr; Warning: Using *this bad word*.

#### D.3 Match symbol count
If a user defined symbol count is not matching between original and translated &rarr; Warning: Missing/Additional *this symbol*.
Note: User can define other structures here, such as `https://`

#### D.4 Tag spaces

It checks if there are:
1. any character after a `</a>` (closing tag) that is not:
- dot (or other period symbol) `。.।։។။།`
- ending quote: `"'"`
- one of these: `! , ? :`
- a space or a break line char
- another tag starting with `<`
- an ending parenthesis `) ]`

2. any character before a `<a>` (opening tag) that is not:
- opening quote `"'„"`
- a space or a breaking line char
- another tag ending with `>`
- an opening parenthesis `( [`

3. a space right after the opening tag `<a>`

4. a space right before the closing tab `</a>`

| regex | info |
| ----- | ----- |
| ``[^"'`„“([>/\s]+<[^>/]+>`` | Missing space before start tag if needed |
| `<[^>/]+>\s` | Additional space after start tag |
| ``<\/[^>]+>[^.,!?:。।։។။།۔"'`”)\]+</\s]`` | Missing space after end tag if needed |
| `\s<\/[^>]+>` | Additional space before end tag |

### E. Romanian checks

| var  | regex | info | details | 
| ------------- | ------------- | ------------- | ------------- |
| not_ro_diacritics  | `/[ãşţ]/ig`  | Find globally, case insensitive any of the chars inside `[]`  | &nbsp;  |
| not_ro_quotes  | `/(?<!=)"(?:[^"<=>]*)"\|(?<!=)'(?:[^'<=>]*)'/g;`  | Find globally strings, using a non-capturing group  | doesn't start with `=`   |
| &nbsp;  | &nbsp;  | &nbsp;  |  next, have `"`  |
| &nbsp;  | &nbsp;  | &nbsp;  |  next, don't have `"`, `=`, `<` nor `>` in any of the following characters  |
| &nbsp;  | &nbsp;  | &nbsp;  |  ends with `"`  |
| &nbsp;  | &nbsp;  | &nbsp;  |  OR  |
| &nbsp;  | &nbsp;  | &nbsp;  |  doesn't start with `=`  |
| &nbsp;  | &nbsp;  | &nbsp;  |  next, have `'`  |
| &nbsp;  | &nbsp;  | &nbsp;  |  next, don't have `'`, `=`, `<` nor `>` in any of the following characters  |
| &nbsp;  | &nbsp;  | &nbsp;  |  ends with `'`  |
| not_ro_ampersand  | `/[&](?!.{1,7}?[;=])/g`  | Find globally strings, using negative lookahead and lazy matching  | starts with `&`   |
| &nbsp;  | &nbsp;  | &nbsp;   |  doesn't have `;` nor `=` after 1 to 7 characters  |
| &nbsp;  | &nbsp;  | &nbsp; |  `;` is for HTML entities AND `=` is for URL parameters  |

## return
{ <br>
&nbsp; &nbsp; 'warnings': warnings_results, <br>
&nbsp; &nbsp;   'notices': notices_results, <br>
&nbsp; &nbsp;   'highlight_me': highlight_me <br>
};
