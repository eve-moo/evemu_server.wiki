**unfinished**

After you compiled the server, there are a few steps necessary to correctly set it up.

1. Create directory structure
create ../etc and copy eve-server.xml and log.ini in it
create ../log
create ../image_cache
create ../server_cache

2. Setup the Database

Unable to connect to the database: Can't connect to local MySQL server through socket '/tmp/mysql.sock' (2)
- check your mysql connection details in eve-server.xml
- change <database><host>localhost</host></database> to <database><host>127.0.0.1</host></database>. this forces mysql to use tcp/ip instead of sockets