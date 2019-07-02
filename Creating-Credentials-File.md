<h1>Create the Credentials File</h1>
<p>
You will need to create the credentials file you will put all of your PPI(personal protected information) into. The template is found here
<code>
templates/creds.tmpl
</code>

<br />

You will need to copy the <code>creds.tmpl</code> to the parent directory(same folder as main.py) and then edit it to add the information needed. 
</p>

<p>
To copy the file run the following command from within the <code>templates</code> directory:
<br />
<code>cp creds.tmpl ../creds.py</code>
</p>
<p>
Edit the file <code>creds.py</code> with your favorite text editor and add your Discord Bot token at the end of the following line replacing the text "Your_Bot_Token_Goes_Here": 
<br />
<code>api_token = "Your_Bot_Token_Goes_Here"</code>
<p>