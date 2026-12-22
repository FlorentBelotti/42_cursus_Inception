<div align="left">

### 42_cursus_Inception![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)

![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/nginx-%23009639.svg?style=for-the-badge&logo=nginx&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress-%23117AC9.svg?style=for-the-badge&logo=WordPress&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white)
![Shell](https://img.shields.io/badge/shell-%23121011.svg?style=for-the-badge&logo=gnu-bash&logoColor=white)

<nav>

### Summary![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)

<ul>
    <li><a href="#introduction">Introduction</a></li>
    <li><a href="#common-instructions">Common Instructions</a></li>
    <li><a href="#mandatory-part">Mandatory Part</a></li>
    <li><a href="#code-overview">Code Overview</a></li>
    <li><a href="#conclusion">Conclusion</a></li>
    <li><a href="#thanks">Thanks</a></li>
</ul>
</nav>

### Introduction![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="introduction">

<div align="justify">

The **Inception** project is part of the System Administration curriculum at 42. Its primary goal is to deepen students' understanding of Docker by requiring them to virtualize multiple services within a personal virtual machine. Each service is implemented in a dedicated Docker container, adhering to best practices and modern configurations such as `TLSv1.2/TLSv1.3` and environment variable management.

The project aims to provide hands-on experience with Docker, enhancing students' knowledge in containerization, system networking, and application deployment.

</div>
</section>

### Common Instructions![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="common-instructions">

<ul>
    <li>The project must be done on a virtual machine.</li>
    <li>All the files required for the configuration must be placed in a <code>srcs</code> folder.</li>
    <li>A <code>Makefile</code> at the root of the repository must set up the whole application, building the Docker images with <code>docker-compose.yml</code>.</li>
    <li>Each Docker image must have the same name as its service, and each service runs in a dedicated container.</li>
    <li>Containers are built from the penultimate stable version of Alpine or Debian. One Dockerfile is written per service: pulling ready-made images (other than Alpine or Debian) is forbidden, and so is the <code>latest</code> tag.</li>
</ul>
</section>

### Mandatory Part![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="mandatory-part">

<div align="justify">

The **Mandatory Part** of the Inception project requires the creation of a mini-infrastructure using Docker containers. Each service must be isolated in its dedicated container, configured following best practices, and interconnected via a custom Docker network.

Here are the specific requirements:

- **NGINX container:**
  - Acts as the entry point for the infrastructure.
  - Configured to use **TLSv1.2** or **TLSv1.3** exclusively.
  - Listens on **port 443** only.

- **WordPress container:**
  - Configured with **php-fpm** but without NGINX integration.
  - Stores its data in a dedicated volume.

- **MariaDB container:**
  - Serves as the database for WordPress.
  - Requires secure credentials, managed using `.env` variables and/or Docker secrets.
  - The WordPress database has two users, one of them being the administrator (whose username must not contain "admin").

- **Persistent Volumes:**
  - One for the WordPress database.
  - One for WordPress files.

- **Docker Network:**
  - Links all the containers securely.
  - The `network_mode: host` and deprecated features like `--link` are prohibited.

- **Local Domain Setup:**
  - Configured as `login.42.fr` (replace "login" with your username).
  - Points to your machine's local IP.

Additional Constraints:
- Avoid infinite loops (`while true`, `sleep infinity`, etc.) in entrypoints or scripts.
- Do not expose sensitive information like passwords in Dockerfiles.
- Use environment variables and, optionally, Docker secrets for security.
- All containers must restart automatically in case of failure.

</div>
</section>

### Code Overview![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="code-overview">

<h3>Orchestration</h3>
<ul>
    <li><code>Makefile</code>: <code>make</code> adds <code>fbelotti.42.fr</code> to <code>/etc/hosts</code> (with <code>hostsed</code>), creates the data folders in <code>/home/fbelotti/data/</code> and starts the stack with <code>docker compose up -d --build</code>. <code>make down</code> removes the host entry and stops the stack. <code>make clean</code> deletes the data folders, then every container, image, volume and network on the machine, not only the project's ones.</li>
    <li><code>docker-compose.yml</code>: builds the three services from <code>srcs/</code>, connects them through the <code>inception</code> bridge network and declares two volumes bound to <code>/home/fbelotti/data/mariadb</code> and <code>/home/fbelotti/data/wordpress</code>. Only NGINX publishes a port (443). Each service reads its variables from <code>.env</code>, which is not committed.</li>
</ul>

<h3>NGINX</h3>
<ul>
    <li><code>srcs/nginx/Dockerfile</code>: Debian Bullseye image with NGINX and OpenSSL. A self-signed certificate (RSA 4096, valid 365 days) is generated at build time.</li>
    <li><code>srcs/nginx/conf/nginx.conf</code>: listens on 443 with <code>ssl_protocols TLSv1.2 TLSv1.3</code>, serves the WordPress volume and forwards <code>.php</code> requests to <code>wordpress:9000</code> through FastCGI.</li>
</ul>

<h3>WordPress</h3>
<ul>
    <li><code>srcs/wordpress/Dockerfile</code>: Debian Bullseye image with php7.4-fpm and its extensions, WordPress 6.0 (French release) and WP-CLI.</li>
    <li><code>srcs/wordpress/conf/www.conf</code>: the php-fpm pool, listening on port 9000.</li>
    <li><code>srcs/wordpress/conf/auto_config.sh</code>: waits for MariaDB, creates <code>wp-config.php</code>, installs WordPress with its administrator and adds a second user with the editor role. If <code>wp-config.php</code> already exists, the installation is skipped.</li>
</ul>

<h3>MariaDB</h3>
<ul>
    <li><code>srcs/mariadb/Dockerfile</code>: Debian Bullseye image with <code>mariadb-server</code>.</li>
    <li><code>srcs/mariadb/conf/custom-50-server.conf</code>: makes the server listen on <code>0.0.0.0:3306</code> so the WordPress container can reach it.</li>
    <li><code>srcs/mariadb/conf/mariadb.sh</code>: starts a temporary server, creates the database and grants its users from the <code>.env</code> values, then shuts it down and restarts <code>mysqld_safe</code> in the foreground.</li>
</ul>

<h3>Setup</h3>
<ol>
    <li>Clone this repository and navigate to the root directory.</li>
    <li>Ensure Docker and Docker Compose are installed on your machine.</li>
    <li>Create a <code>.env</code> file at the root with the variables used by the scripts: <code>DOMAIN_NAME</code>, <code>MDB_DATABASE</code>, <code>MDB_USER</code>, <code>MDB_PASSWORD</code>, <code>MDB_ROOT_PASSWORD</code>, <code>WP_TITLE</code>, <code>WP_ADMIN_USER</code>, <code>WP_ADMIN_PASSWORD</code>, <code>WP_ADMIN_EMAIL</code>, <code>WP_USER</code>, <code>WP_USER_EMAIL</code> and <code>WP_USER_PASSWORD</code>.</li>
    <li>Run the project setup using <code>make all</code>, then open <code>https://fbelotti.42.fr</code>.</li>
    <li>Stop it with <code>make down</code>, or clean everything with <code>make clean</code>.</li>
</ol>
</section>

### Conclusion![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="conclusion">

<div align="justify">

The **Inception** project goes far beyond simply learning how to use Docker and Docker Compose. It offers an opportunity to delve into configuration files, scripts, and the inner workings of containers. By understanding these components, students gain a comprehensive view of what happens when a container is launched and how to customize it at a low level.

In this sense, Inception proves invaluable as it bridges the gap between theoretical knowledge and practical application. The project not only teaches containerization but also fosters a deeper understanding of system operations and infrastructure design.

</div>
</section>

### Thanks![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="thanks">

<p>
To <a href="https://github.com/Beorlor">Beorlor</a>: who introduced me to the stakes of the subject.
</p>
<p>
To <a href="https://github.com/ThomasRibalta">Thomas Ribalta</a>: who provided guidance on the project's structure.
</p>
</section>

</div>
