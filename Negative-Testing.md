Negative testing will be testing the system using negative data and showing how gracefully it can handle errors 

This definition goes in 3 parts. 

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:dt="uuid:C2F41010-65B3-11d1-A29F-00AA00C14882"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=OneNote.File>
<meta name=Generator content="Microsoft OneNote 15">
</head>

<body lang=en-GB style='font-family:Calibri;font-size:11.0pt'>
<!--StartFragment-->

<div style='direction:ltr'>

Definition | Example
-- | --
Firstly,   you have a system | A login screen with password input field
Secondly,   this system can only be interacted with in a certain way | The password input field can only accept any   alphanumeric characters with a length of 4 to 10
Thirdly,   we now interact it in a way that the system will deem unacceptable, and we   observe if something bad will happen | I try to input "1@3" and/or   "hippopotamus"



</div>
<p style='margin:0in;font-family:Calibri;font-size:11.0pt' lang=en-US>&nbsp;</p>

<!--EndFragment-->
</body>

</html>

And that is Negative testing. Using back the same examples, 

⚠️ If the system did not return an error message, but allow the incorrect action to go through, then it has FAILED the test.

✅ If the system handles the error with an error message on what should be done, then it has handled it GRACEFULLY.

❌ If the system crash and the user is unable to access the system again, then it is a CATASTROPHIC failure.

