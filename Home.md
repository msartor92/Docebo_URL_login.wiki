# Docebo URL Login
It's a module for [Drupal](https://www.drupal.org/) core version 7.x, I've create it to login my user from [Docebo](www.docebo.com) LMS "URL SSO Advanced" function. Permit to login an user in you web site with a specific link address like the example below. 


[yourdestdomain.com/link?timestamp=1442310597&username=your_name&email=your_name%40yor_domain.com&hash=zVu6uLYeU2T8ChduyqbcXB0VEnM%3D]()

All parameters needed, username and email must be same of Drupal user.

To install this module must create a folder inside /sites/all/modules, ofyour Drupal installation, named docebo_url_login and copy inside this repository files (docebo_url_login.info, docebo_url_login.module). After you can go to module section of your admin page to enable the module.

![alt tag](https://photos-2.dropbox.com/t/2/AABYCGGMZskVNgDcQYHg4saVjrnGZEOeCPCZeBrX_a7_Jw/12/60824696/png/32x32/3/1450026000/0/2/moduli.png/EOnZiy8Yk5MCIAcoBw/h5DFie7x2adDQjEEmR3hxFtlsnnaau4IIF5P2GmvKMI?size_mode=3&size=1024x768)

After you have enable the module, set the secret key in the module config page. Secret key must be the same you has configured in the software that create the link. 

![](https://photos-6.dropbox.com/t/2/AACP-5RPkVb3Ox3WzONXerP8OtaGAottnFo_uVLB22zzCQ/12/60824696/png/32x32/3/1450026000/0/2/key.png/EOnZiy8Yk5MCIAcoBw/bIH2jkWwQNMPOu2b8rd1RSwa1FXutMVRYFfCFb-69ZE?size_mode=3&size=1024x768)

Hash is calcuted using Base64 encode within HMAC SHA-1 in this way
`base64_encode(hash_hmac('sha1', '1442313852' . 'staff.docebo' . 'staff.docebo@dfdfd.df', 'testdocebo123', true));`