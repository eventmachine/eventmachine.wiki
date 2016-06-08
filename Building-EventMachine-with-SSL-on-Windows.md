To compile EM with SSL on Windows one needs to have OpenSSL libraries and headers from http://slproweb.com/products/Win32OpenSSL.html

Make sure you download bigger package described as "Recommended for software developers by the creators of OpenSSL" - it should contain lib/MinGW and include/openssl subdirectories

Download and installed it to preferred directory for example C:\OpenSSL

To compile the gem from source with SSL use following command:

    rake compile -- --with-ssl-dir=c:/OpenSSL

To compile it with SSL using bundler issue following command before installing the bundle:

    bundle config build.eventmachine --with-ssl-dir=c:/OpenSSL
    
The above works fine from 1.0.8

The above no longer works for **1.2.x**. See [#614](https://github.com/eventmachine/eventmachine/issues/614).