Mailchimp is an email marketing service that provides features such as email list management, campaign tracking, and email design templates. It is primarily used by businesses to create and manage email marketing campaigns.

Nodemailer, on the other hand, is a Node.js module for sending emails. It provides a simple and easy-to-use interface for sending emails with Node.js applications.

Both Mailchimp and Nodemailer are popular in their respective domains. If you want to implement email marketing campaigns for your business, then Mailchimp would be a better choice. If you simply need to send emails from your Node.js application, then Nodemailer is the way to go.

In terms of ease of implementation, Nodemailer is relatively straightforward to use, while Mailchimp may require more setup and configuration.

**If you just want to implement subscribing with entering the email address and hitting the subscribe button, then you can use Mailchimp.**

## Steps to implement Mailchimp subscription:

1. First, create an account on the Mailchimp website and login to your account.
2. Create a new audience (list) where the subscribers will be added.
3. Go to the audience settings and select "Signup forms".
4. Choose "Embedded forms" and select the fields you want to include in your form.

Example, below I have got the code
`<!-- Begin Mailchimp Signup Form -->`
`<link href="//cdn-images.mailchimp.com/embedcode/classic-071822.css" rel="stylesheet" type="text/css">`
`<style type="text/css">`
	`#mc_embed_signup{background:#fff; clear:left; font:14px Helvetica,Arial,sans-serif;  width:600px;}`
	`/* Add your own Mailchimp form style overrides in your site stylesheet or in this style block.`
	   `We recommend moving this block and the preceding CSS link to the HEAD of your HTML file. */`
`</style>`
`<div id="mc_embed_signup">`
    `<form action="https://github.us13.list-manage.com/subscribe/post?u=aaea64cc1ee1331667d23188f&amp;id=59759678dc&amp;f_id=001cafe2f0" method="post" id="mc-embedded-subscribe-form" name="mc-embedded-subscribe-form" class="validate" target="_blank" novalidate>`
        `<div id="mc_embed_signup_scroll">`
        `<h2>Subscribe</h2>`
        `<div class="indicates-required"><span class="asterisk">*</span> indicates required</div>`
`<div class="mc-field-group">`
	`<label for="mce-EMAIL">Email Address  <span class="asterisk">*</span>`
`</label>`
	`<input type="email" value="" name="EMAIL" class="required email" id="mce-EMAIL" required>`
	`<span id="mce-EMAIL-HELPERTEXT" class="helper_text"></span>`
`</div>`
	`<div id="mce-responses" class="clear foot">`
		`<div class="response" id="mce-error-response" style="display:none"></div>`
		`<div class="response" id="mce-success-response" style="display:none"></div>`
	`</div>    <!-- real people should not fill this in and expect good things - do not remove this or risk form bot signups-->`
    `<div style="position: absolute; left: -5000px;" aria-hidden="true"><input type="text" name="b_aaea64cc1ee1331667d23188f_59759678dc" tabindex="-1" value=""></div>`
        `<div class="optionalParent">`
            `<div class="clear foot">`
                `<input type="submit" value="Subscribe" name="subscribe" id="mc-embedded-subscribe" class="button">`
                `<p class="brandingLogo"><a href="http://eepurl.com/iqcrd2" title="Mailchimp - email marketing made easy and fun"><img src="https://eep.io/mc-cdn-images/template_images/branding_logo_text_dark_dtp.svg"></a></p>`
            `</div>`
        `</div>`
    `</div>`
`</form>`
`</div>`
`<script type='text/javascript' src='//s3.amazonaws.com/downloads.mailchimp.com/js/mc-validate.js'></script><script type='text/javascript'>(function($) {window.fnames = new Array(); window.ftypes = new Array();fnames[0]='EMAIL';ftypes[0]='email';fnames[1]='FNAME';ftypes[1]='text';fnames[2]='LNAME';ftypes[2]='text';fnames[3]='ADDRESS';ftypes[3]='address';fnames[4]='PHONE';ftypes[4]='phone';fnames[5]='BIRTHDAY';ftypes[5]='birthday';}(jQuery));var $mcj = jQuery.noConflict(true);</script>`
`<!--End mc_embed_signup-->`


5. Copy the embed code and paste it in the index.html file where you want to display the form.
6. Next, install the "mailchimp-api-v3" npm package by running the command npm install mailchimp-api-v3 in the terminal.
7. In the index.js file, import the mailchimp API and configure the API key and list ID.

`const Mailchimp = require('mailchimp-api-v3')`
`const apiKey = 'your-mailchimp-api-key'`
`const listId = 'your-mailchimp-list-id'`

const mailchimp = new Mailchimp(apiKey)
8. In the form submit function, use the mailchimp API to add the email to the list.

`const subscribe = async (email) => {`
  `try {`
    `const result = await mailchimp.request({`
      `method: 'post',`
      `path: `/lists/${listId}/members`,`
      `body: {`
        `email_address: email,`
        `status: 'subscribed'`
      `}`
    `})`
    `console.log(result)`
  `} catch (error) {`
    `console.log(error)`
  `}`
`}`
9. Call the subscribe function with the email entered by the user in the form.

Note-
**You can create a new list in Mailchimp and get its List ID by following these steps:**

* Log in to your Mailchimp account.
* Click on the "Audience" tab at the top of the page.
* Click on "All contacts" dropdown and select "Create a new audience".
* Follow the steps to create a new audience and click "Save".
* Go back to the "Audience" tab and click on the audience you just created.
* Click on the "Settings" dropdown and select "Audience fields and |MERGE| tags".
* Scroll down to the "Audience ID" section and you will find your List ID.
* You can use this List ID in your Node.js project to subscribe users to this list using Mailchimp API.

**what will be your-mailchimp-api-key?**

Your Mailchimp API Key is a unique identifier for your Mailchimp account that allows you to access Mailchimp's API. You can find your API Key in your Mailchimp account under the API Keys section. To create or view your API Key, log in to your Mailchimp account, go to your Account settings, and then click on the Extras dropdown menu and select API Keys. From there, you can create a new API Key or copy an existing one.

**To find your Mailchimp API Key, follow these steps:**

* Login to your Mailchimp account.
* Click on your profile name in the top right corner and select "Account".
* Click on "Extras" and then select "API Keys".
* If you have an API key already, you will see it listed. If not, click the "Create A Key" button to generate a new API key.
Your API key will be a string of characters that you will need to copy and paste into your Node.js project where you want to use the Mailchimp API.


## **References:**
1. https://mailchimp.com/help/add-a-signup-form-to-your-website/ 
2. https://mailchimp.com/help/getting-started-audience/
3. https://youtu.be/6jKpsVWrTLQ


