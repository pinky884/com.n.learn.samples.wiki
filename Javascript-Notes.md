**Comparing date with string**

`var date = new Date("1999/12/31);`
`date == "1999/12/31";`

gives false value because toString() of Date object returns date as "Fri Dec 31 1999 00:00:00 GMT-0800"

In order to compare date with String, we need to write a custom function that returns date in the acceptable format.
Eg:

``function dateYMD(date){`
   `return date.getFullYear() + '/' + (date.getMonth() + 1) + '/' + date.getDate();`
`}`

`var today = new Date("1999/12/31");`

`"1999/12/31" == dateYMD(today);`
```



