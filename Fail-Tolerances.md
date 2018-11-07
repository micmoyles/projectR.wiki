`api-1-service_1_fcfc4e7fe78f | 172.18.0.6 - - [07/Nov/2018 09:02:32] "GET /hello/patrick HTTP/1.0" 200 -
api-2-service_1_6789cdc891b3 | 172.18.0.6 - - [07/Nov/2018 09:02:32] "GET /hello/patrick HTTP/1.0" 200 -
projectr_database-container_1_2aae54302dbc exited with code 137
database-container_1_2aae54302dbc | 181107  9:02:35  InnoDB: Waiting for the background threads to start
database-container_1_2aae54302dbc | 181107  9:02:36 InnoDB: 5.5.62 started; log sequence number 1608770
database-container_1_2aae54302dbc | 181107  9:02:36 [Note] Server hostname (bind-address): '0.0.0.0'; port: 3306
database-container_1_2aae54302dbc | 181107  9:02:36 [Note]   - '0.0.0.0' resolves to '0.0.0.0';
database-container_1_2aae54302dbc | 181107  9:02:36 [Note] Server socket created on IP: '0.0.0.0'.
database-container_1_2aae54302dbc | 181107  9:02:36 [Warning] 'proxies_priv' entry '@ root@d3dcfe4bc0c8' ignored in --skip-name-resolve mode.
database-container_1_2aae54302dbc | 181107  9:02:36 [Note] Event Scheduler: Loaded 0 events
database-container_1_2aae54302dbc | 181107  9:02:36 [Note] mysqld: ready for connections.
database-container_1_2aae54302dbc | Version: '5.5.62'  socket: '/tmp/mysql.sock'  port: 3306  MySQL Community Server (GPL)
api-3-service_1_18ff42c9c661 | 172.18.0.6 - - [07/Nov/2018 09:02:36] "GET /hello/patrick HTTP/1.0" 200 -
api-1-service_1_fcfc4e7fe78f | 172.18.0.6 - - [07/Nov/2018 09:02:36] "GET /hello/patrick HTTP/1.0" 200 -
api-2-service_1_6789cdc891b3 | 172.18.0.6 - - [07/Nov/2018 09:02:37] "GET /hello/patrick HTTP/1.0" 200 -`