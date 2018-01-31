
Markdown has two types of links: inline and reference. For both types of links, the text you want to display to the user is placed in square brackets. For example, if you want your link to display the text “GitHub”, you write \[GitHub\] to produce this: [GitHub]

To create an inline link, create a set of parentheses immediately after the brackets and write your URL within the parentheses. e.g., \[GitHub\](https://github.com/). Relative paths are allowed in inline links.

To create a [[reference link|internal-ref]], use two sets of square brackets. \[\[my internal link|internal-ref\]\] will link to the internal reference [[my internal link|internal-ref]].

Asterisks (\*) and underscores (\_) are treated as emphasis and are wrapped with an \<em\> tag, which usually displays as italics in most browsers. Double asterisks (\*\*) or double underscores (\_\_) are treated as bold using the \<strong\> tag. To create italic or bold text, simply wrap your words in single/double asterisks/underscores. For example, \*\*My double emphasis text\*\* becomes **My double emphasis text**, and \*My single emphasis text\* becomes *My single emphasis text.*

To create inline spans of code, simply wrap the code in backticks \(\`\). Markdown will turn \`myFunction\` into `myFunction`.

Markdown image syntax looks a lot like the syntax for links; it is essentially the same syntax preceded by an exclamation point (!). For example, if you want to link to an image at https://github.com/unicorn.png with the alternate text My Unicorn, you would write \!\[My Unicorn\]\(https://github.com/unicorn.png\).

If you want to create a link that displays the actual URL, markdown allows you to quickly wrap the URL in \< and \> to do so. For example, the link https://github.com/ is easily produced by writing \<https://github.com/\>.

If you want to use a special Markdown character in your document (such as displaying literal asterisks), you can escape the character with the backslash (\\). Markdown will ignore the character directly after a backslash.
