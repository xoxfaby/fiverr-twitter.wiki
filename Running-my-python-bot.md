To run the bot, navigate to the folder you have extracted the bot files to and type 

python3.9 twitter_bot.py

To have the bot stop and restart automatically, I recommend using systemd.   
Tutorial for systemd: https://medium.com/@benmorel/creating-a-linux-service-with-systemd-611b5c8b91d6  
An example service file that I use can be found at https://github.com/xoxfaby/fiverr-twitter/blob/main/example.service

Depending on your linux distribution, you might need to use something else to start the bot, I use debian where systemd is used. 