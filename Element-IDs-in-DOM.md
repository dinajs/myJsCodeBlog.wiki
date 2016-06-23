#Element IDs should be unique within the entire document.


NEVER have two elements of same type have same id, this will make referencing a specific DIV impossible if there are more than one  with the same ID.

Although some coders tend to use same id in different element types like:

`div#foo`
`span#foo`
`a#foo`

it is still bad practice.
