# Public key authentication - an introduction 

<div style="margin-left:0mm;margin-right:0mm;">Public key authentication is an alternative means of identifying yourself to a login server, instead of typing a password. It is more secure and more flexible, but more difficult to set up. </div>

<div style="margin-left:0mm;margin-right:0mm;">In conventional password authentication, you prove you are who you claim to be by proving that you know the correct password. The only way to prove you know the password is to tell the server what you think the password is. This means that if the server has been hacked, or ''spoofed'', an attacker can learn your password. {{anchor|i1}} </div>

<div style="margin-left:0mm;margin-right:0mm;">Public key authentication solves this problem. You generate a ''key pair'', consisting of a public key (which everybody is allowed to know) and a private key (which you keep secret and do not give to anybody). The private key is able to generate ''signatures''. A signature created using your private key cannot be forged by anybody who does not have that key; but anybody who has your public key can verify that a particular signature is genuine. {{anchor|i5}} {{anchor|i4}} {{anchor|i3}} {{anchor|i2}} </div>

<div style="margin-left:0mm;margin-right:0mm;">So you '''generate a key pair '''on your own computer, and you '''copy the public key to the server'''. Then, when the server asks you to prove who you are, PuTTY can generate a signature using your private key. The server can verify that signature (since it has your public key) and allow you to log in. Now if the server is hacked or spoofed, the attacker does not gain your private key or password; they only gain one signature. And signatures cannot be re-used, so they have gained nothing. </div>

<div style="margin-left:0mm;margin-right:0mm;">There is a problem with this: if your private key is stored unprotected on your own computer, then anybody who gains access to ''that'' will be able to generate signatures as if they were you. So they will be able to log in to your server under your account. For this reason, your private key is usually ''encrypted'' when it is stored on your local machine, using a passphrase of your choice. In order to generate a signature, PuTTY must decrypt the key, so you have to type your passphrase. {{anchor|i7}} {{anchor|i6}} </div>

<div style="margin-left:0mm;margin-right:0mm;">This can make public-key authentication less convenient than password authentication: every time you log in to the server, instead of typing a short password, you have to type a longer passphrase. One solution to this is to use an ''authentication agent'', a separate program which holds decrypted private keys and generates signatures on request. PuTTY's authentication agent is called Pageant. When you begin a Windows session, you start Pageant and load your private key into it (typing your passphrase once). For the rest of your session, you can start PuTTY any number of times and Pageant will automatically generate signatures without you having to do anything. When you close your Windows session, Pageant shuts down, without ever having stored your decrypted private key on disk. Many people feel this is a good compromise between security and convenience. See [pageant.html#C9 chapter 9] for further details. </div>

<div style="margin-left:0mm;margin-right:0mm;">{{anchor|i9}} {{anchor|i8}} There is more than one public-key algorithm available. The most common are RSA and ECDSA, but others exist, notably DSA (otherwise known as DSS), the USA's federal Digital Signature Standard. The key types supported by PuTTY are described in [puttygen-keytype.html#S8.2.2 section 8.2.2]. {{anchor|i10}} {{anchor|i11}} {{anchor|i12}} {{anchor|i13}} </div>

# Public key authentication - How To  

## Using putty/pageant

### Step 1: Create a private/public key-pair.

Start PuTTYgen. The following window appears:

[[Image:Image1.png|none]]

Generate a key pair by pressing the button Generate.

The window will show as:

{{clear}}
[[Image:Image2.png|none]]

Do not forget to move the mouse over the blank area!


After some time the window will look like this:

{{clear}}
[[Image:Image3.png|none]]

Enter the key passphrase fields. DO NOT FORGET THE KEY PASSPHRASE. Write it down or save in your favorite password vault 

Save public key and Save private key


### Step 2. Copy public key to server.

Save the public key text. For every server/user combination you want to use with PuTTY add this text to the file <tt>$HOME/.ssh/authorized_keys</tt> 

OpenSSH must be installed on the server

### Step 3. Configure PuTTY

Open PuTTY. You see the Session tab:

{{clear}}
[[Image:Image4.png|none]]


Load a saved session. (So you know the connection worked)

Click Connection>SSH and select Auth

{{clear}}
[[Image:Image5.png|none]]


Click button Browse to add the private key file for authentication

{{clear}}
[[Image:Image6.png|none]]


Browse to the directory with your privatekey file, select the correct file and click Open


{{clear}}
[[Image:Image7.png|center]]

The private key file is configured.

Do NOT click the Open button in the Configuration window. 

First go back to the Sessions Tab by clicking Sessions. Then you can save the configuration:


{{clear}}
[[Image:Image8.png|center]]


### Step 4. Start and Configure Pageant (PuTTY authentication agent).

You do not want to enter the passphrase every time you connect to a server. Pageant takes care of this by saving the private keys and passphrases. Only the first time you use a key file Pageant will ask for the passphrase. 

Windows only:

The simplest way to use Pageant is to start it up when you start your PC. 

Create a shortcut to Pageant in the Start-Up directory:


Press the Windows logo key +R, type shell:startup, then select OK. This opens the Startup folder 

In the Startup Folder: Right-click and select New > Shortcut

Type in or Browse to the path of pageant.exe, e.g. <tt>“C:\Program Files\PuTTY\pageant.exe”</tt>. and click OK

In the next window enter a name, e.g. “Startup Pageant” and click OK

To add the keyfiles on startup we can add them to the command in the shortcut.

Right-click on the shortcut and select Properties 

Add to the target in the Shortcut tab the path(s) of the private key file(s)

Full example: <tt>"C:\Program Files\PuTTY\pageant.exe" "C:\ssh\privatekey.ppk</tt>" 

{{clear}}
[[Image:Image10.png|none]]

On windows startup, <tt>'''pageant.exe'''</tt> will be started, the private key file will be added and you will be asked to enter the passphrase.


### Step 5. Use PuTTY

Open PuTTY and connect to the server.



