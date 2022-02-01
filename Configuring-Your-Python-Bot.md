Log into the Twitter developer portal on the account that will retweet ( https://developer.twitter.com/en/portal/dashboard )

Create a new project, add an app, write down all of the keys 

In your new app, navigate to "User authentication settings"  
click "Set up"  
Select "OAuth1.0a"
Select "Read and Write"
Type anything for the callback url and website url
Save

On the top, click Keys and tokens
Regenerate the Access Token and Secret with the new permissions and write them down. 

Your bot comes with a configuration called `config.json`

Open the file and insert all of the keys at the appropriate parts of the file. 

Here you can also change other settings for your bot, if applicable. 