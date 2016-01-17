**Unable to connect to the database: Can't connect to local MySQL server through socket '/tmp/mysql.sock' (2)**
- check your mysql connection details in eve-server.xml
- change <database><host>localhost</host></database> to <database><host>127.0.0.1</host></database>. this forces mysql to use tcp/ip instead of sockets

**Segmentation Fault** right after starting the server
- check the folder setup (etc, log, server_cache and image_cache)