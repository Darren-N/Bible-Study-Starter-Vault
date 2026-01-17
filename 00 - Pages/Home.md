# Bible Study Vault

#### Bible Study
```button
name Open Bible
type link
action obsidian://open?vault=Bible%20Study%20Vault&file=Bible%20Hub.base
```
^button-4pek

```button
name New Bible Chapter Note
type note({Chapter Name} - Study, vsplit) template
action New Chapter Study
folder 01 - Notebook/02 - Chapter Studies
prompt true
```
^button-q3zc

#### Create Source Notes

```button
name New Book Note
type note(My New Note, vsplit) template
action New Book
folder 02 - Resources/02 - Books
prompt true
```
^button-qkzr

```button
name New PDF Note
type note(My New Note, vsplit) template
action New PDF
folder 02 - Resources/03 - PDFs
prompt true
```
^button-vqxy

#### Add to Notebook
```button
name New Notecard
type note(My New Note, tab) template
action New Notecard
folder 01 - Notebook/03 - Notecards
prompt true
```
^button-dbto

```button
name New Bespoke Note
type note(My New Note, tab) template
action New Bespoke Note
folder 01 - Notebook/04 - Bespoke Notes
prompt true
```
^button-afc2

#### Daily Journal

```button
name Open Daily Note
type command
action Periodic Notes: Open daily note
```
^button-lobr