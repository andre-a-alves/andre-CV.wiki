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
* `\SetXing{<your Xing URL name>}`
  * Insert your Xing URL name. For example, a Xing URL of https://www.xing.com/profile/Andre_Alves12 would be entered as `Andre\_Alves12`. Whatever you enter can be displayed with `\DisplayXing` or `\DisplayXingIcon`, with the difference being that the second command will include a Xing icon to the left of your display name. Both options will create a hyperlink to your Xing profile
* `\SetHomepage{<your homepage URL minus https://>}`
  * Insert your homepage URL without https://. For example, a URL of https://www.andre-a-alves.com would be entered as `www.andre-a-alves.com`. Whatever you enter can be displayed with `\DisplayHomepage` or `\DisplayHomepageIcon`, with the difference being that the second command will include an icon to the left of your display name. Both options will create a hyperlink to your homepage
* `\SetPhone{<your phone number>}`
  * Insert your phone number. Note that German numbers should be entered as `0123 456789` or `+49 123 456789` according to the DIN 5008. US standard practice is simple `123-456-7890` or `1-234-567-8910` per convention. Whatever your enter can be called with `\DisplayPhone`
* `\SetCitizenship{<nationality>}`
  * Insert your citizenship/nationality. Whatever you enter can be called with `\DisplayCitizenship`
* `\SetMaritalStatus{<status>}`
  * Insert your marital status. Whatever you enter can be called with `\DisplayMaritalStatus`
* `\SetFamilySize{<family size>}`
  * Insert your family size. Whatever you enter can be called with `\DisplayFamilySize`
* `\SetDPOB{<date and place of birth}`
  * Insert your date and place of birth. According to the DIN 5008, the ISO standard date of YYYY-MM-DD is preferred. Whatever your enter can be called with `\DisplayDPOB`
### Accent Color
The default accent color is called Ultramarine Blue. Any color can be used, but they will need to first be defined and then assigned to `accentColor`. The following colors are preprogrammed as options
* UltramarineBlue: 2E5EFF
* YellowGreen: 36AB00
* Fuchsia: F500E4
* Tangerine: F58B00
* ElectricViolet: 8B00F5
* Coquelicot: F53900
* Rose: FF0F80

New colors can be defined and named using `\definecolor{<name>}{HTML}{<hex value>}`. Once a color is named, or if the color is preprogrammed, the accent color can be changed with `\colorlet{accentColor}{<color name>}`.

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

# Euro-Specific Commands
Since the German CV does not have a heading, a header needs to be included on the first page. The header can be inserted using the below command
```
\DisplayHeader
    {<subheading>}
    {<location of your picture>}
```
To change the size of your picture, enter the following command in the preamble, specifying the display size. The default display size is 6cm.
```
\ChangePictureWidth{<size>}
```
The subheading will appear below your name. Please make sure your picture is saved as a square. Any square image will fill the space appropriately without any warping. Any details you have declared in the preamble will be included in the header in the following order:
* Address
* Phone Number
* Email
* Citizenship
* DPOB
* Marital Status
* Family Size
* Github Profile
* LinkedIn Profile
* Xing Profile
* Home Page


# Document Commands
The following commands should be used within your document to create your CV/Resume and optional cover letter.

* `\MakeCoverLetter{}{}{}{}{}{}{}{}{}`
  * This command creates your cover letter (see further details below). Each entry accepts standard LaTeX notation. So for example, to provide three a three line address, you can enter `123 Main Street\\Anytown, NY 12345\\USA`
```
\MakeCoverLetter
	{<your name>}
	{<your address>}
	{<your recipient>}
	{<the address of your recipient>}
	{<the subject for your letter>}	
	{<your greeting/opening>}
	{<the body of your cover letter>}
	{<your salutation>}
	{<location of an image of your signature>}
```

* `\cvsection{<section name>}{<section contents>}`
  * This command creates a CV/resume section. The section will be named whatever name you provide it. The contents should be entered as standard LaTeX code. The class currently functions properly with the following contents:
    * Any number of `\cventry`
    * A `\cvsectionlist`
    * A `\cvpara`

* `\cventry{}{}{}{}{}`
  * This command creates a standard CV entry that would be expected in an education or experience section.
    * The final parameter is best either left blank or made a `\cvitemize`
    * For German CV's, if the GPA is to be included, it is recommended to include it in the institution line following a `\hfill` command. For example `Awesome University \hfill GPA 1.0`. This will right justify the GPA on the same line as the institution
    * It is recommended dates be entered with tilde spaces to keep months and years together, as in `Jan~2019 - Feb~2020`
```
	\cventry
		{<date range>}
		{<position or degree>}
		{<institution or company>}
		{<location>}
		{<contents>}
```

* `\cvitemize{<your list>}`
  * This command creates a bulleted list. Enter each bullet as an `\item`
* `\cvsectionlist{<entries>}`
  * This command creates a section of simple lists. This is recommended for either a skills section or listing personal projects. It is intended for each entry inside the section list to be a `\cvlistitem`
* `\cvlistitem{<title>}{<description/contents>}{<URL for hyperlink - can be blank, but must be included>}`
  * designed to be used together with `\cvsectionlist`
* `\cvpara{}`
  * This command is intended to allow for a freely written section, such as a summary or objective section
* `\DisplaySignature{<location of signature file>}{<city>}`
  * Since German CVs should be signed and include the city, this command will include your signature, the date, and your city

