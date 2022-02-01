Add a phone number to your Twitter account if you haven't already. 

Log into the Twitter developer portal on the account that will retweet ( https://developer.twitter.com/en/portal/dashboard )

Fill out the details for your account, if required. 

Create a new project/app and write down all of the keys and what their names are.  

On the left, under Project & Apps, select your new app. 

Navigate to "User authentication settings"  
click "Set up"  
Select "OAuth1.0a"
Select "Read and Write"
Type anything for the callback url and website url, for example: `https://twitter.com`
Save

At the top of the page, click Keys and tokens
Under "Access Token and Secret" click "Generate" and write down the keys and what their names are. 

Your bot comes with a configuration called `config.json`

Open the file and insert all of the keys at the appropriate parts of the file. 

Here you can also change other settings for your bot, if applicable. 