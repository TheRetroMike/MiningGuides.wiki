<div class="text-center">
    <div class="k-card">  
        <div class="k-card-body text-lg text-left">
            <hr />
            Postgres is a database engine that many applications use for running. In this guide, we'll cover getting the database engine running, as well as a web management UI, known as PGAdmin, for managing it
            <br /><br />
            <h5><strong>NOTE: </strong>This walkthrough assumes you are running a system on Ubuntu Linux and are already connected to a shell window either directly on the system or via a SSH session</h5>
            <hr />
            <ol>
                <li>
                    <p>
                        We'll start by first making sure we have our packages up to date and then install docker
                        <pre><code>sudo apt update -y
sudo apt install docker.io -y</code></pre>
                    </p>
                </li>
                <li>
                    <p>
                        Next, we'll create a folder to storage our database in. I'll be placing this at /data path. You may want to replace that path if you have multiple drives with different mount points.
                        <pre><code>sudo mkdir /data
sudo mkdir /data/.postgres
sudo mkdir /data/.postgres/data</code></pre>
                    </p>
                </li>
                <li>
                    <p>
                        Now that we have our data folder, we can setup and run the docker container for the Postgres Database Engine.
                        <pre><code class="language-sh">sudo docker run -d --name postgres --restart always --log-opt max-size=10m -p 5432:5432 -e POSTGRES_USER=admin -e POSTGRES_PASSWORD=P@ssw0rd -e POSTGRES_DB=master -v /data/.postgres/data:/var/lib/postgresql/data postgres</code></pre>
                        <p>
                            Let's break down the arguments that we are specifying here:
                            <ul>
                                <li>
                                    <strong>-d</strong> - This tells the system to start the container in detached mode and run in the background
                                </li>
                                <li>
                                    <strong>--name postgres</strong> - This specifes a unique name for the container
                                </li>
                                <li>
                                    <strong>--restart always</strong> - This tells the container to auto restart if it's ever stopped or on reboot of the system
                                </li>
                            <li>
                                <strong>--log-opt max-size=10m</strong> - Defines container max log file size of 10MB. Once that limit it reached, older log files will be purged/rotated to prevent the log file from being too large
                            </li>
                            <li>
                                <strong>-p 5432:5432</strong> - This maps port 5432 on the host system to port 5432 of the container. Postgres runs on port 5432 by default and it's recommended to leave this at 5432, unless you want to run multiple instances of Postgres on the same system.
                            </li>
                            <li>
                                <strong>-e POSTGRES_USER=admin</strong> - This defines the default admin user account for the Postgres Database Engine
                            </li>
                            <li>
                                <strong>-e POSTGRES_PASSWORD=P@ssw0rd</strong> - This defines the default admin user account's password for the Postgres Database Engine
                            </li>
                            <li>
                                <strong>-e POSTGRES_DB=master</strong> - This defines the default system database for the Postgres Database Engine
                            </li>
                            <li>
                                <strong>-v /data/.postgres/data:/var/lib/postgresql/data</strong> - Defindes the volume mapping to store postgress data into the /data/.postgres/data folder
                            </li>
                            </ul>
                        </p>
                    </p>
                    <br />
                </li>
                <li>
                    <p>
                        Now that the Postgres engine is installed and running, we can setup and run the PGAdmin Web UI
                        <pre><code class="language-sh">sudo docker run -d --name pgadmin --restart always --log-opt max-size=10m -p 81:80 -e PGADMIN_DEFAULT_EMAIL=admin@admin.com -e PGADMIN_DEFAULT_PASSWORD=P@ssw0rd dpage/pgadmin4</code></pre>
                    <p>
                        Let's break down the arguments that we are specifying here:
                        <ul>
                            <li>
                                <strong>-d</strong> - This tells the system to start the container in detached mode and run in the background
                            </li>
                            <li>
                                <strong>--name pgadmin</strong> - This specifes a unique name for the container
                            </li>
                            <li>
                                <strong>--restart always</strong> - This tells the container to auto restart if it's ever stopped or on reboot of the system
                            </li>
                            <li>
                                <strong>--log-opt max-size=10m</strong> - Defines container max log file size of 10MB. Once that limit it reached, older log files will be purged/rotated to prevent the log file from being too large
                            </li>
                            <li>
                                <strong>-p 81:80</strong> - This maps port 81 on the host system to port 80 of the container. This allows us to run something else on port 80, while still being able to access the PG Admin Web UI by navigating to http://127.0.0.1:81 where 127.0.0.1 is the IP address of your system.
                            </li>
                            <li>
                                <strong>-e PGADMIN_DEFAULT_EMAIL=admin@admin.com</strong> - This defines the default admin user login account
                            </li>
                            <li>
                                <strong>-e PGADMIN_DEFAULT_PASSWORD=P@ssw0rd</strong> - This defines the default admin user login account's password
                            </li>
                        </ul>
                    </p>
                    <br />
                </li>
                <li>
                    Now we can navigate to the Web UI at http://127.0.0.1:81 replacing 127.0.0.1 with the IP address of your system.
                    <ol>
                    <li>
                        Login with credentials:
                        <ul>
                            <li>
                                Username: admin@admin.com
                            </li>
                                <li>
                                    Password: P@ssw0rd
                                </li>
                        </ul>
                    </li>
                    <li>
                        Right click on Servers
                    </li>
                        <li>
                            Select Register -> Server
                        </li>
                        <li>
                            On the General Tab, populate the Name field (i.e., Postgres)
                        </li>
                        <li>
                            On the Connection Tab:
                            <ul>
                                <li>
                                    Populate the Host Name field with the IP Address of the server (i.e., 127.0.0.1 or 192.168.1.45)
                                </li>
                                <li>
                                    Populate the username with admin
                                </li>
                                <li>
                                    Populate the password with P@ssw0rd
                                </li>
                                <li>
                                    Toggle Save Password on if you want the connection password to persist
                                </li>
                                <li>
                                    CLick Save
                                </li>
                                <li>
                                    In the server tree view, expand "Postgres" and then databases. You can now create new logins and databases and run queries on the existing databases
                                </li>
                            </ul> 
                        </li>
                    </ol>
                    <br />
                </li>
            </ol>
            <br />
            Congrats, you now have the Postgres Database Engine setup and ready for use. You can connect to it from applications using the IP address and port 5432
            <br />
            <hr />
        </div>
    </div>
</div>