I often get asked the same questions with the same exact answers and I wanted to make a quick guide so we can save some time in the process. I don’t always have time to answer questions, and I don’t want anyone to feel like they’re being ignored. So here we go.   

If you require any help because you are not receiving rewards, these will be the first steps I will make you go through, and I will ask you for confirmation that you have done them. So start here and don't try to get a shortcut. Discord

#1 Question - _Can you help me? I’m not getting any rewards in game!_
----------------------
9/10 times this is happening because your NuVotifier is not setup correctly. My plugin does literally nothing if NuVotifier is not receiving votes. So please ensure NuVotifier is functioning otherwise you won’t get any action from SeriousVote (SV). 

### How do I find out if it's NuVotifier causing an issue?
This one is pretty easy, run a test vote to your server. First you will need to enable debug mode in NuVotifier.   
To enable debug mode: 
1. Go to your NuVotifier config folder. Edit the **Config.yml**. 
2. You are going to set the line with debug to `debug: true`. 
3. Save the file and restart your server. _(If you decided to use Serious-NuVotifier you can just do `/nvreload`)_    


Debug mode should now be enabled and you should see more output on your console. After you have that set up we will be firing a test vote to the server.

I like using https://mctools.org/votifier-tester just for its simplicity but I have also used other tools including local ones. Double and triple check to make sure the server information you put in the form fields is correct!!!! Send the vote and check your console for the output. A successful vote will show output like the output below. Upon restarting / reloading you will also see that NuVotifier loaded in debug mode.
![Example of server successfully receiving a vote](https://i.imgur.com/OBg9CPu.png)   
If you get output like the below, it means your public key is incorrect. The easiest way to fix this is to delete your **/rsa** folder and restart the server, it will generate new keys. Make sure to copy them exactly with no space before or after!   
![Example of server with broken rsa keys](https://i.imgur.com/97RtDUZ.png)

If you get no output at all, it means your network configuration is incorrect! This part is ***EXTREMELY*** Important. Here's a list of things you should look out for.
1. `host` Should either be 0.0.0.0 or 127.0.0.1 under almost all circumstances, unless you have a specific networking infrastructure and you know what you are doing, in which case it's unlikely you are looking for help here. 
2. `port` This one is usually the biggest problem because most people don't use the correct port.
    1. If you are hosting from home, you can use any port available on your computer, but you must _Port forward_ that port to your computer, otherwise you won't get any votes.
    2. If you are hosting from a MC host (BeastNode, Apex, Creeper, etc..) you will usually have to get which port you use from your server host. They will be able to provide you a information on what port to use. Often times they already provide a port for you to use which you can look up in your panel.
    3. For any server make sure your firewall is allowing those ports open. I will not be providing documentation on how to do that as there are thousands of possibilities.

3. `disable-v1-protocol` Should be false. Basically no one supports "v2" AFAIK, and there's no real need to use it. 
4. `forwarding` Unless you are setting up bungee or something, you can leave it as none. Those setups are more complex and you should be looking at the actual NuVotifier / Votifier documentation for that.    


#### For the other 1/10 times, the issue stems from a broken config. This is pretty straightforward:
1. Make sure you are saving your file with Unix Line Endings.
    1. If you use **Notepad++** you can change that from the menus. _Edit > EOL Conversion > Unix_
    2. If you use **VS Code** you can change it at the lower bottom. In the status area there will be some text that either says CRLF or LF. You can click there to make sure you are selecting LF.
2. Make sure you have a closing quote/parentheses/brace for every quote/parentheses/brace you place down. Make sure you have commas between items in a list. Etc..
3. It's a big config I know, I'll be working on improving it's ease of use. Look at the config guide for help on where to start.

If you require any help because you are not receiving rewards, these will be the first steps I will make you go through, and I will ask you for confirmation that you have done them. So start here and don't try to get a shortcut. [Discord](https://discord.gg/wH6r8Vm)