Welcome to the marine-evolution-docs Wiki!

# About 🧬 🐚 🐠 🐙 🐳 🌊

* The marine-evolution server is currently available for all members of the [Marine Evolution & Ecology](https://www.naturalis.nl/en/science/marine-evolution-ecology) group at Naturalis.

* Users must have login and email accounts @naturalis.nl. 

# Create account generating ssh key pair (Mac/Linux only)

* Choose a username (recommended: based on your first and last name)

* On your terminal type: **ssh-keygen -t ecdsa -b 521 -C <your_username>@marine-evolution.naturalis.io**

* Enter a file in which to save the private key (default: ~/.ssh/id_ecdsa)

* Set a password 

* Send an e-mail with your username and public key to paula.rsilva@naturalis.nl

* You will receive a confirmation email saying that your username and public key have been added to the server

# Login to the server using the SSH protocol

* Install and connect to eduvpn: [https://naturalis.eduvpn.nl/portal/home](https://naturalis.eduvpn.nl/portal/home). For help on edupvn please contact support@naturalis.nl

* On the terminal type: ssh -i <your_path>/.ssh/<your_private_key> <your_username>@marine-evolution.naturalis.io and enter your password

* If you have problems connecting to the server please contact paula.rsilva@naturalis.nl

# FTP client - transfers files to/from the server

* Mac/Windows - Cyberduck Client [https://cyberduck.io/](https://cyberduck.io/)

* Windows/Mac/Linux - Filezilla Client [https://filezilla-project.org/download.php?type=client](https://filezilla-project.org/download.php?type=client)

These are our recommendations but any FTP client should work.
