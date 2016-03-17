## :tiger: Step 7: Using python to slice and dice text cont.
> The objective for this text manipulation is to produce a csv that can be imported by another email program.

###### A header row.
* The schema of the file in this case is straight forward.

`First name | Last name | email`

> The schema above is given as a table format with `|` (pipes) given to separate the fields. For adding a header to a csv what needs to go into the file is...

`fname,lname,email`

> This is the first step in our script so *DON'T* just copy paste out of the doc. You want to write the python code that will consistently produce the header row when running.

* To achieve this part just write the first row as a header.
* Take a stab at using File I/O to create a file and write a header row.
* You should use the `'w'` flag to create a file if it does not exist.
* In the first pass you can do this step in a script format.

```
with open('emails.txt', 'w') as the_file:
    the_file.write("fname,lname,email")
```

* After you get it working put the step into a function so it can be called when necessary.
* As a function.

```
def write_header(fname):
    with open(fname, 'w') as the_file:
        the_file.write("fname,lname,email")
```

###### Single entry per line.
* In this step the long string needs to be split into individual lines.
* If you are thinking in terms of functions what is the input and what is the output?

```python
def convert_string_of_emails_to_list_of_emails(outlook_dl_string):
    """
    Converts incoming string of emails into a list by splitting semi-colons into new lines.
    """
    #Need to transform this guy ---> outlook_dl_string and set it to this guy ---> list_of_name_mail_combinations
    return list_of_name_mail_combinations
```

```python
def convert_string_of_emails_to_list_of_emails(outlook_dl_string):
    """
    Converts incoming string of emails into a list by splitting semi-colons into new lines.
    """
    list_of_name_mail_combinations = outlook_dl_string.split(";")
    return list_of_name_mail_combinations
```

* This is nice, but we have some whitespace problems.
* To fix this we can use a handy function on the string class called `.strip()`

```python
emails = convert_string_of_emails_to_list_of_emails("<the emails>")
clean_emails = []
for email in emails:
    clean_emails = email.strip()
```

###### Split on firstname / lastname.

| First Name    | Last name     | Email                 |
| ------------- | ------------- |-----------------------|
| Fistname      | Lastname      | fastname@expedia.com  |
| Fistname2     | Lastname2     | fastname2@expedia.com |

* We are missing...
   1. A header row.
   2. Single entry per line.
   3. Split on firstname / lastname.
   4. Extract email from <>.

###### Extract email from <>.

***
[[ Prev | week07_topic01 ]]