The problem "Top Secret" had the following description:
We found a jabber log with this message:
<br>
<br>
Hey, this is Captain Crypto.
<br >
<br>
Yesterday I stumbled onto this <a href="http://challenges.ctfd.io:30019/">top secret web page</a> of my good friends from the cyber police. Like everything they do, it was pretty easy to crack open. From what I remember there was some poorly coded PHP looking similar to:

<code>
if (password in array("password1","password2",...))<br>
    { grant_access; }<br>
else <br>
    { echo "wrong pw"; }<br>
</code>
<br>
<br>
They just hardcoded some passwords there, and no hashing is involved. You should get in pretty fast.
<br>
<br>
BTW inside I left a very important message for you.
<br>
<br>
Cheers<br>
<i>Your Captain</i>
