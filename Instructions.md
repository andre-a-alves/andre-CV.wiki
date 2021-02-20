This project is designed as a LaTeX class. Therefore, as long as the user has a complete LaTeX installation, all that should be necessary is to have the .cls file in the same folder as the .tex document being used for the CV/resume. This class extends the standard LaTeX `article` class.

# Declaring Class and Options
The first thing you should do in your document is declare the the document class as "andre-cv" with

`\documentclass[<options>]{andre-cv}`

The following options may be added:
* Font - The following options will change the document's font
  * `sourcesanspro` - default - Source Sans Pro
  * `roboto` - Roboto
  * `firasans` - Fira Sans
* Format - The following will affect the document's resume and cover letter format, including paper size
  * `Euro` - default - A4 paper size, German CV, and German cover letter format that roughly adheres to the DIN 5008 format
  * `US` - Letter paper size, US Resume, and US cover letter format
* Font size - the following are the font size options
  * `10pt` - 10 point font
  * `11pt` - default - 11 point font
  * `12pt` - 12 point font


