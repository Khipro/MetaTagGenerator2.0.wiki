Meta Tag Generator
Overview
The meta tag generator is an internal tool intended to help improve the accuracy of website metadata. This application is meant to replace the present model of handwritten metatags, which will help minimize the chances of errors and lead to increased productivity. The application is still a work in progress and will be fine-tuned in the future. This report contains a brief overview of the application build, its features, and its immediate and future developments.

Application Framework
This is a stand-alone single application that is built on React Java Script with Node.js in the back end. It is a dynamic web page with the ability to be operational in multiple screen sizes including cellphones.
The User Interface on the current build MetaTagGenerator 2.0 is using some features of Material UI. And a working build is being presently available in a GitHub Repository https://github.com/Khipro/MetaTagGenerator2.0
This application is not yet hosted in any server, therefore currently the application can only be run in the local machine by following proper steps of React script installation. The application will work best on Google Chrome due to React framework compatibility. But this does not mean it will not work on other browsers. Present testing shows the application works equally well on Microsoft Edge’s latest browser (Version 83.0.478.37). 
The application is soft coded to be flexible and accommodate updates in future. All of the prerequisites are open source, which minimizes dependencies and allows flexibility.
Features and Operations
•	The application supports generation of English and French metadata tags
•	The input language is selected by user with a radio button.
•	The required fields (*) need to be filled for the application to generate the complete script.
•	The present application is set to take 8 inputs.
•	If the optional inputs are left blank, then the application accommodates it to the proper code. This is also in accordance with the user language selection.
•	The content creator switches between English and French content names on selection. For example (Government of Canada, Statistics Canada) and (Gouvernement du Canada, Statistique Canada)
•	The app maintains the proper input formatting for the dates by using drop down date menu.
•	If the URL is left blank, then the according tag line is removed.
•	On submit, the application shows the user if there is an empty input required boxes with red error display message.
•	The application used cookies to show previously filled inputs.
•	The clear button clears all the input boxes.
•	The application allows copy and paste in the input boxes.
•	The tool also allows modification of all the input parameters.
•	Language selection can be modified during any time of the tag generation.
•	If the input field for keyword (controlled) and (uncontrolled) are left blank, then the final tag changes to none or nul based on user language selection.
•	The final code includes Adobe Analytics tags.
•	The input values correspond to the specific tags on submission.
•	The input data remains on the boxes which can be edited. It gets cleared with the clear button or a page refresh. 
•	On clicking the input boxes, previous input fields are shown in a drop down. This is done with the use of cookies. Cookies must be allowed in the browser to have this operation.
Work to be done for advancement
•	Input checks. Present build does not check input data validation. It takes input without checking for errors. It will be updated in the next build.
•	Provide users error message for improper input.
•	Limit character input length depending on fields. 
•	Include components like:
> a)	Instructions
> b)	Disclaimers
> c)	Link to the metadata validator
> d)	Contact information to the Search Solutions Unit
•	Incorporate StatsCan theme.
•	Host the build on an internal server.
•	Code clean up and commenting.
Future Works
•	French version of the application.
•	Make the webpage accessible.
•	Able to have the final code available to downloaded.
•	Make a separate pop up window with the final tags upon proper submission.
