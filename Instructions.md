This project is designed as a LaTeX class. Therefore, as long as the user has a complete LaTeX installation, all that should be necessary is to have the .cls file in the same folder as the .tex document being used for the CV/resume. This class extends the standard LaTeX `article` class.

# Declaring Class and Options
The first thing you should do in your document is declare the the document class as "andre-cv" with

`\documentclass[<options>]{andre-cv}`

The following options may be added to the class declaration. Default selections are bolded below.
* Font - The following options will change the document's font
  * **`sourcesanspro` - Source Sans Pro**
  * `roboto` - Roboto
  * `firasans` - Fira Sans
* Format - The following will affect the document's resume and cover letter format, including paper size
  * **`Euro` - A4 paper size, German CV, and German cover letter format that roughly adheres to the DIN 5008 format**
  * `US` - Letter paper size, US Resume, and US cover letter format
* Font size - the following are the font size options
  * `10pt` - 10 point font
  * **`11pt` - 11 point font**
  * `12pt` - 12 point font

# Preamble Declarations
The following declarations should be made in the preamble before `\begin{document}`. Declaring these parameters enables the use of commands given in the next section to simplify and automate creation of your document.

* `\SetName{<name>}`
  * Insert your name. Whatever you enter can be called with `\DisplayName`
* `\SetTown{<current town>}`
  * Insert your current city. Whatever you enter can be called with `\DisplayTown`
* `\SetAddressOne{<street address>}`
  * Insert the first line of your address; your street address. Whatever you enter can be called with `\DisplayAddressOne`
* `\SetAddressTwo{<second address line>}`
  * Insert the second line of your address; your town, zip code, state, etc. Whatever you enter can be called with `\DisplayAddressTwo`
* `\SetAddressThree{<second address line>}`
  * Insert the third line of your address. Whatever you enter can be called with `\DisplayAddressThree`
* `\SetEmail{<your email address>}`
  * Insert your email address. Whatever you enter can be called with `\DisplayEmail`, and the displayed email address will by a hyperlink to email you
* `\SetGithub{<your GitHub profile name>}`
  * Insert your GitHub profile name. For example, a GitHub URL of https://www.github.com/andre-a-alves would be entered as `andre-a-alves`. Whatever you enter can be displayed with `\DisplayGithub` or `\DisplayGithubIcon`, with the difference being that the second command will include a GitHub icon to the left of your display name. Both options will create a hyperlink to your GitHub profile
* `\SetLinkedIn{<your LinkedIn URL name>}`
  * Insert your LinkedIn URL name. For example, a LinkedIn URL of https://www.linkedin.com/in/andre-a-alves would be entered as `andre-a-alves`. Whatever you enter can be displayed with `\DisplayLinkedIn` or `\DisplayLinkedInIcon`, with the difference being that the second command will include a LinkedIn icon to the left of your display name. Both options will create a hyperlink to your LinkedIn profile
* `\SetPhone{<your phone number>}`
  * Insert your phone number. Note that German numbers should be entered as `0123 456789` or `+49 123 456789` according to the DIN 5008. US standard practice is simple `123-456-7890` or `1-234-567-8910` per convention. Whatever your enter can be called with `\DisplayPhone`
* `\SetCitizenship{<nationality>}`
  * Insert your citizenship/nationality. Whatever you enter can be called with `\DisplayCitizenship`
* `\SetDPOB{<date and place of birth}`
  * Insert your date and place of birth. According to the DIN 5008, the ISO standard date of YYYY-MM-DD is preferred. Whatever your enter can be called with `\DisplayDPOB`

# US-Specific Command
Since the US resume has a heading on every resume page, the header needs to be created. There is no default header. Use the below command to create the header.
* `\MakeHeader{<first line>}{<second line>}{<third line>}`
  * Insert the information you would like to appear on the first, second, and third line of your header. Use of automated filling in is recommended. A sample command is as follows:
```
\MakeHeader
    {\DisplayName}
    {\DisplayEmail~$\cdot$~\DisplayPhone}
    {\DisplayTown \hspace*{3mm} \color{accentColor} \DisplayGithubIcon \hspace*{3mm} \DisplayLinkedInIcon}
```

# Euro-Specific Command
Since the German CV does not have a heading, a header needs to be included on the first page. The header can be inserted using the below command
```
\DisplayHeader
    {<subheading>}
    {<location of your picture>}
```
The subheading will appear below your name. Please make sure your picture is saved as a square. Any square image will fill the space appropriately without any warping. You details such as name, address, phone number, etc. will automatically be read from the parameters set in the preamble.
