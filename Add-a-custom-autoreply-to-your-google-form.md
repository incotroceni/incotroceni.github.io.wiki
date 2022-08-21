Google forms can send an autoreply after someone fills in a form only if you make it mandatory for all users to log into their google account when filling out the form 😞 

As an alternative, you can use the [Form notifications add on](https://workspace.google.com/marketplace/app/form_notifications/573009629797) to send a custom email response if the user fills in a certain email field in your form. The email is a text based email, there isn't much room for customizing its layout and it also includes a custom footer from the add on.

A more custom option is available, by using the google scripts feature, like so:
- add a new google form
- set the responses to be saved in a new excel document
- go to `Extensions` -> `Apps Script`
- create an html file that should hold the html version of the email you want to send:
```
<!DOCTYPE html>
<html>
  <head>
    <base target="_top">
  </head>
  <body>
    Hello world!
  </body>
</html>
```
- write some custom code that will be run each time a person fills in your form (= a new row is added in the excel sheet):
```
function sendConfirmationEmail() {
  var spreadSheet = SpreadsheetApp.getActiveSheet();
  var data = spreadSheet.getDataRange().getValues();

  var indexOfLastEntry = data.length - 1; // THE INDEX OF THE LAST INSERTED ROW
  var lastEntry = data[indexOfLastEntry]; // READS THE LAST INSERTED ROW

  var emailAddress = lastEntry[INDEX_OF_EMAIL_QUESTION]; 

  var subject = 'EMAIL SUBJECT';

  let htmlTemplate = HtmlService.createTemplateFromFile("NAME OF HTML FILE WITH EMAIL CONTENT");
  let emailMsg = htmlTemplate.evaluate().getContent();

  MailApp.sendEmail({
        to: emailAddress,
        subject: subject,
        htmlBody: emailMsg
      });
}
```
- add a trigger with event `From spreadsheet -> On form submit` and function to run `sendConfirmationEmail`