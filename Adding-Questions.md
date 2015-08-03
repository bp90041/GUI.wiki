To create questions, you will use a .yml text format. Examples are included within the Github GUI folder.
You must adhere strictly to the format otherwise compilation errors will occur.

Start with:`survey:`,and press enter

Each `question` must start with  "_space_"  "_dash_"  "_question_:"  "_space_"  "_TYPE IN ALL UPPERCASEyour question_"

It must then have  "_double spaces_"  "`answer:`"  "_space_"  "_[answers, separated, by, commas]_"

Note: Make sure questions and answers are within quotation marks.

Finally it must end with "_double spaces_" "`type:`" "_space_"  "_TYPE IN ALL UPPERCASE_"

The following types are supported: Radio Buttons (`RADIO`), Buttons (`BUTTONS`), Checkboxes (`CHECK`), Sliders (`SLIDE`), and Textboxes (`TEXT`)

In special cases of Textboxes, the following syntax should be known: 
The string in question will become the question label (just like all other question types). However, the string in answers will be the preliminary message shown within the textbox. 