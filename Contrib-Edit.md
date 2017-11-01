In order to edit a contribution (as well as to create/delete),
you have to be logged in, and you have to have sufficient permissions for the contribution in question.

# Towards the contribution data
The best way to start is to go to 
[My Items](https://dariah-beta.dans.knaw.nl/data/contrib/mylist)
under contributions.

All contributions that you have created are listed here.

![i](Shots/Contrib-Edit1.png)

Use the plus sign to create a new contribution.

Use the down-angle to open an existing contribution.

If you have multiple contributions open, you can close them all by using the double up-angle.

If you have opened your contribution, you see it in read-only view:

![i](Shots/Contrib-Edit2.png)

In this view you see
* a pencil button: this will open an edit form for the whole contribution;
* a trash button: this will delete your contribution

Note that links in descriptive fields are clickable.

Note also that values from a limited value set are also clickable.
You will be taken to the list of all possible values.
Just play around a little, and use the back button of your browser to return.

Below the field you see a list of assessments for this contribution.

In general, when this application shows you an item for which so-called *details* exist,
you will see those details below the fields of the icon,
together with controls to ad/remove details.

# Towards the edit form
Let's open an edit form by clicking the pencil button.

![i](Shots/Contrib-Edit3.png)

## Several kinds of fields
Have a look at the various types of fields in which you can enter information:

* **multiple/single choice fields**:
  you select one or more values from a given list of values.
  If the list is long, you can start typing to narrow down the choices, before you click on a choice.
  Some lists accept new values (e.g. the keywords list). Just type a new value and click as indicated
  in the picture.
  ![i](Shots/Contrib-Edit4.png)
* **markdown fields**:
  most extended stretches of text use markdown fields. You can enter formatted text, with bold, italic,
  bulleted lists, numbered lists, section headings, images and hyperlinks, by means of a very simple
  syntax. Markdown is the new language on the web to write down your narrative,
  without being distracted by the quirks of HTML or word-processors such as Word.
  Here is a [list of what you can do](https://guides.github.com/features/mastering-markdown/#syntax). 
  When you are editing a Markdown field, there will appear a cheatsheet just below your field:
  ![i](Shots/Contrib-Edit6.png)
  And when you click the markdown icon, you see how your formatted text will appear to the readers.
  ![i](Shots/Contrib-Edit7.png)

* **other fields**:
  Note that fields either accept a single value, or a list of values. If a field accepts a list,
  there are controls to add/remove members of the list.
  If a field expects a number, it will notify you if your input is not a number.
  Some fields may use custom checks to help you enter proper values.

# Saving your changes
As soon as you have changed a value somewhere, the background of that value
will change color, to indicate that the value is *dirty*, i.e. different from the value
stored in the database.

![i](Shots/Contrib-Edit5.png)

You will also get an orange save button at the top left of your form.
If you click it, all changes to your form will be saved.

You can also undo your changes before saving: the form will be restored to the last-saved values.
