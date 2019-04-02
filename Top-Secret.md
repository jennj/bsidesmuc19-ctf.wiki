The problem "Top Secret" had the following description:

***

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

***

Going to the web page in the description, I saw a password field. I tried some basic SQL injection and command injection attacks, but they I had a suspicion that the code snippet had something to do with finding the flag. Searching by php and in_array and exploit, I found the following web page with an interesting description concerning php type juggling: https://www.netsparker.com/blog/web-security/php-type-juggling-vulnerabilities/.

Reading through the description, it looked like I needed to be able to submit an array with a specific type. I needed to inspect what was being transferred, so I started up Burp and proxied the requests to see what actually was being passed.



