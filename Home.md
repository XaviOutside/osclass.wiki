MIGRATION_OSCLASS_2_DOCKER

How to migrate current Osclass installation to docker infrastructure. The infrastructure consist of two Docker containers. One Mysql database container and another about Apache2/PHP Application.

Prerequisites:

Install docker (refer to docker documentation for different distros)
Create a Osclass backup.
Create a database backup.
Steps:

Download scripts:

# git clone https://github.com/XaviOutside/MIGRATION_OSCLASS_2_DOCKER.git

Replace Osclass backup (backup_osclass.tar.gz) in osclass directory.

Replace Database backup (backup.mysql.sql) in osclass directory.

Execute installation script:

# sh INSTALL.sh

Open web browser in the url: http://your_ip_docker_machine