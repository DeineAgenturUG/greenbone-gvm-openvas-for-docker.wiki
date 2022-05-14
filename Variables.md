### Environment variables

#### Other options that can be changed in the docker run command:

```
--volume ./storage/postgres-db:/opt/database 
--volume ./storage/openvas-plugins:/var/lib/openvas/plugins
--volume ./storage/gvm:/var/lib/gvm 
--volume ./storage/ssh:/etc/ssh
``` 

| RUN Arguments     	                                                                                                                                                                           | Description                                                                                                                                                                                                                                                     	 |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `--volume ./storage/postgres-db:/opt/database` <br/> `--volume ./storage/openvas-plugins:/var/lib/openvas/plugins`<br/>`--volume ./storage/gvm:/var/lib/gvm`<br/>`--volume ./storage/ssh:/etc/ssh`  	 | This is for creating a persistent volume so you don't lose your data when you update the container. You can modify the host side (gvm-data) but it needs to mount to /data in the container.                                                                    	 |
| `--name gvm`              	                                                                                                                                                                           | Obviously you can name it whatever you\'d like. The rest of the documentation will assume that you\'ve named it gvm like we did in our example.                                                                                                                 	 |
| `--publish 8080:9392`     	                                                                                                                                                                           | This is the port designation for the WebUI.                                                                                                                                                                                                                     	 |
| `--publish 8081:8081`     	                                                                                                                                                                           | This is the port designation for the Supervisor WebUI -> Don't make it public to the internet!                                                                                                                                                                  	 |
| `--publish 2222:22`       	                                                                                                                                                                           | This is required if you would like to run the distributed scanner setup. This allows the remote scanner to connect back to the host over SSH. For security reasons, shell access is not allowed. This is only for the remote sensor to communicate with the GVM. 	 |
| `--publish 5432:5432`     	                                                                                                                                                                           | This opens up access for database management tools to connect to the postgresql database and do advanced reporting, create graphs, etc.                                                                                                                         	 |                                                                                                                                                                                                                                                     

You can use any ports you'd like on the host side (left side) but the container side must use the ports specified.


ℹ️ You should know that checks like Log4Shell only work with Network-Mode `host` or with a `ipvlan` or `macvlan`.


These settings can be set in the docker command line with the --env parameter, or edited in the docker-compose file.

| Name                 | Description                                                                                                                                   | Default Value                      |
|----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| `USERNAME`           | Default admin username                                                                                                                        | `admin`                            |
| `PASSWORD `          | Default admin password                                                                                                                        | `adminpassword`                    |
| `PASSWORD_FILE`      | Default no password file for Docker Swarm Secrets - if set PASSWORD is ignored                                                                |                                    |
| `DB_PASSWORD`        | This sets the postgres DB password                                                                                                            | `none`                             |
| `DB_PASSWORD_FILE`   | Default no password file for Docker Swarm Secrets - if set DB_PASSWORD is ignored                                                             |                                    |
| `SSHD`               | This needs to be set to true if you are using the remote scanner Options: `YES/NO` (Deprecated values: `true,TRUE,false,FALSE`)               | `NO`                               |
| `TZ`                 | Timezone name for a list look here: https://en.wikipedia.org/wiki/List_of_tz_database_time_zones                                              | `Etc/UTC`                          |
| `RELAYHOST`          | The IP address or hostname to send emails through.                                                                                            | `172.17.0.1` (default docker Host) |
| `SMTPPORT`           | The TCP port for the `RELAYHOST`                                                                                                              | `25`                               |
| `AUTO_SYNC`          | Synchronization at container start and periodically                                                                                           | `YES`                              |
| `AUTO_SYNC_ON_START` | Synchronization at container start (only together with `AUTO_SYNC` == `YES`).  Options: `YES/NO` (Deprecated values: `true,TRUE,false,FALSE`) | `YES`                              |
| `HTTPS`              | Use HTTPS for the web interface. Use HTTP if `NO` Options: `YES/NO` (Deprecated values: `true,TRUE,false,FALSE`)                              | `YES`                              |
| `CERTIFICATE`        | Use the Path to your SSL-Certificate                                                                                                          |                                    |
| `CERTIFICATE_KEY`    | Use the Path to your SSL-Certificate Private Key                                                                                              |                                    |
| `OPT_PDF`            | Install deps for PDF Reports (texlive) on first start                                                                                         | `0`                                |
| `GSAD_HSTS_ENABLE`            | Enable `--http-sts`  | `YES`                                |
| `GSAD_HSTS_MAX_AGE`            | Set `--http-sts-max-age` | `31536000`                                |
| `GSAD_FRAME_OPTS`            | Set GSAD `--http-frame-opts` | `SAMEORIGIN`                                |
| `GSAD_CSP`            | Set GSAD `--http-csp` | `default-src 'self' 'unsafe-inline'; img-src 'self' blob:; frame-ancestors 'self'`                                |
| `GSAD_PER_IP_CONN_LIMIT`            | Set GSAD `--per-ip-connection-limit` | `10`                                |
| `GSAD_CORS`            | Set GSAD `--http-cors` | not set by default - use GSAD default    |

Deprecated are now all values of `true,TRUE,false,FALSE`. The support for them will be removed after the 01.07.2022.
