# Docebo URL Login
It's a module for [Drupal](https://www.drupal.org/) core version 7.x, I've create it to login my user from [Docebo](www.docebo.com) LMS "URL SSO Advanced" function. Permit to login an user in you web site with a specific link address like the example below. 

[youjrdestdomain.com/link?timestamp=1442310597&username=your_name&email=your_name%40yor_domain.com&hash=zVu6uLYeU2T8ChduyqbcXB0VEnM%3D]()
All parameters needed, username and email must be same of Drupal user.

To install this module must create a folder inside /sites/all/modules, ofyour Drupal installation, named docebo_url_login and copy inside this repository files (docebo_url_login.info, docebo_url_login.module). After you can go to module section of your admin page to enable the module.
![alt tag](https://drive.google.com/file/d/0B-SbOpoXpY-6Wkt0SWRVbzRfbWc/view?usp=sharing)

After you have enable the module, set the secret key in the module config page. Secret key must be the same you has configured in the software that create the link. 
![alt tag](https://drive.google.com/file/d/0B-SbOpoXpY-6UE00UUhhWjk3bk0/view?usp=sharing)


Hash is calcuted using Base64 encode within HMAC SHA-1 in this way
`base64_encode(hash_hmac('sha1', '1442313852' . 'staff.docebo' . 'staff.docebo@dfdfd.df', 'testdocebo123', true));`