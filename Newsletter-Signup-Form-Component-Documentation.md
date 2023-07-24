# Overview of Newsletter Signup Component in its Current State 

## User interaction 

To use this feature in its current state, user goes to the website and clicks on the box that reads `Click here to join our newsletter!`. Once user clicks on this, they are redirected to a page that hosts a mailchimp form asking them to input the following: 

- email address
- first name 
- last name 
- what they would like to receive updates about? (i.e., New open opportunities or All updates) [right now there are only these two options but this can easily be changed]

The component right now looks as follows: 

![Screen Shot 2023-07-24 at 2 43 14 PM](https://github.com/thepolicylab-projectportals/project-portal-theme/assets/76955330/5a167028-93dc-4d47-8a3e-8cb40feef5da)

![Screen Shot 2023-07-24 at 2 43 14 PM](https://github.com/thepolicylab-projectportals/project-portal-theme/assets/76955330/29bb0da1-c7ff-413c-b890-d6712cda253e)

## Admin interaction 

First thing admin needs to do is create what's called a **signup form** in mailchimp. To do so, you will first need to make sure you have a mailchimp account (if you do not have one, please visit: https://mailchimp.com). Once you have an account, log in and go to the **Audience** tab on the far left-hand side, then under it click **Signup Forms** followed by **Form builder**. Once you have navigated here you will then see your signup form along with the url associated with this form right above it. This url is important, as this is the url that will be entered into the Netlify CMS so that the component renders and uses the appropriate form. Below is a screenshot of where you can find the url for your form. 

![Screen Shot 2023-07-24 at 2 57 03 PM](https://github.com/thepolicylab-projectportals/project-portal-theme/assets/76955330/da0b3e97-a256-473b-9e4f-99b8e75cf02f)



1. Typescript component for newsletter signup feature 
2. Currently, the component shows up at the footer of the webpage - this has been done for the example-site but 
3. For the actual federal website there has been talk/mention of placing this component in other locations - need to check in with David Yokum and folks at agency to determine this 
4. The newsletter feature can be found on the git branch entitled `397-mail-chimp-email-feature` 
4. Component is linked to form on MailChimp 
