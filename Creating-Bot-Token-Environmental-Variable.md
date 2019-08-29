<h1>Create the Bot Token Environmental Variable</h1>
<p>
You will need to create the Bot Token Environmental Variable that will store your discord bot API token. It is important that you keep this token secret and as such you will not add it to the configuration files, but rather store it locally on your server for access.
<br />
<br />
You can temporarily set your environmental variable with the following command
<br />
<code>export sage_rec_api_token="YOUR_TOKEN_HERE"</code>
<br />
<br />
Keep in mind that this is only temporary and will be cleared and lost upon logging out, rebooting, shutting the server down. To combat this issue, you will want to make your Bot Token Environmental Variable persistent. 
</p>
<p>
Please note, for the sake of this documentation, we will assume your are using one of the most common shells available, BASH. If you are not using BASH, you may need to look up how to set a persistent environmental variable in the shell that you are using. 
</p>
<p>
Edit the file <code>.bashrc</code> most commonly found within in your home directory. You may also be able to access the file using the following location<code>~/.bashrc</code>
<br />
At the bottom of the .bashrc file, add the following code:
<br />
<code># SageRecovery API-token</code>
<br />
<code>export sage_rec_api_token="YOUR_BOT_TOKEN_HERE"</code>
</p>
<p>
Now you will need to make sure the system loads the file and is aware of the new environmental variable. You can do this a few ways. The easiest is to source the file using the command
<br />
<code>source ~/.bashrc</code>
<br />
<br />
If this does not work, try logging out and re-logging into your server
</p>