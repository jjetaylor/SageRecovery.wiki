<h1>
Systemd Service Commands
</h1>
<p>
<b>
You must run the commands from an elevated command prompt
</b>
</p>

<p>
To check the status of the service run the following from an elevated prompt: <br />
<code>
sudo systemctl status sagerec.service
</code>
</p> 

<p>
To Enable the service to run on server start and create the systemd service link:
<br />
<code>
systemctl enable <Full Path to sagerec.service>/sagerecovery/sagerec.service
</code>
<br />
Example:
<code>
systemctl enable /home/username/sagerecovery/sagerec.service
</code>
</p>

<p>
To start the service:
<br />
<code>
sudo systemctl start sagerec.service
</code>
</p>


<p>
To stop the service:
<br />
<code>
sudo systemctl stop sagerec.service
</code>
</p>