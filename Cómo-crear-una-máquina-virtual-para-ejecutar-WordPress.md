## Software Necesario

El primer paso es instalar [Vagrant](https://www.vagrantup.com), que nos facilita la tarea de crear y modificar máquinas virtuales, y [VirtualBox](https://www.virtualbox.org) que se encarga de ejecutar la máquina virtual y compartir los recursos de nuestro equipo con el entorno virtual.

Para instalar estas dos herramientas debemos visitar las páginas de descargas de cada proyecto y descargar los instaladores adecuados para el sistema operativo que tenemos en nuestro computador:

* Vagrant ([Download](https://www.vagrantup.com/downloads.html))
* VirtualBox ([Download](https://www.virtualbox.org/wiki/Downloads))

## Creando una máquina virtual con Vagrant

1. Crea un directorio `wordcamp-bogota-2018` para almacenar los archivos del proyecto.
1. Crea un directorio `public_html` dentro de `wordcamp-bogota-2018`. Más adelante utilizaremos este directorio para almacenar los archivos de WordPress.
1. Crea un archivo `Vagrantfile` (sin extensión) dentro de `wordcamp-bogota-2018` con el siguiente contenido:

    ```ruby
    # -*- mode: ruby -*-
    # vi: set ft=ruby :

    # All Vagrant configuration is done below. The "2" in Vagrant.configure
    # configures the configuration version (we support older styles for
    # backwards compatibility). Please don't change it unless you know what
    # you're doing.
    Vagrant.configure("2") do |config|
      # The most common configuration options are documented and commented below.
      # For a complete reference, please see the online documentation at
      # https://docs.vagrantup.com.

      # Every Vagrant development environment requires a box. You can search for
      # boxes at https://vagrantcloud.com/search.
      config.vm.box = "centos/7"

      # Disable automatic box update checking. If you disable this, then
      # boxes will only be checked for updates when the user runs
      # `vagrant box outdated`. This is not recommended.
      # config.vm.box_check_update = false

      # Create a forwarded port mapping which allows access to a specific port
      # within the machine from a port on the host machine. In the example below,
      # accessing "localhost:8080" will access port 80 on the guest machine.
      # NOTE: This will enable public access to the opened port
      # config.vm.network "forwarded_port", guest: 80, host: 8080

      # Create a forwarded port mapping which allows access to a specific port
      # within the machine from a port on the host machine and only allow access
      # via 127.0.0.1 to disable public access
      # config.vm.network "forwarded_port", guest: 80, host: 8080, host_ip: "127.0.0.1"

      # Create a private network, which allows host-only access to the machine
      # using a specific IP.
      config.vm.network :private_network, id: 'primary', ip: '192.168.25.4'

      # Create a public network, which generally matched to bridged network.
      # Bridged networks make the machine appear as another physical device on
      # your network.
      # config.vm.network "public_network"

      # Share an additional folder to the guest VM. The first argument is
      # the path on the host to the actual folder. The second argument is
      # the path on the guest to mount the folder. And the optional third
      # argument is a set of non-required options.
      config.vm.synced_folder "public_html", "/var/www/html/wordcamp-bogota.test", :mount_options => [ "dmode=775", "fmode=774" ]

      # Provider-specific configuration so you can fine-tune various
      # backing providers for Vagrant. These expose provider-specific options.
      # Example for VirtualBox:
      #
      config.vm.provider :virtualbox do |v|
        v.customize ["modifyvm", :id, "--memory", 1024]
        v.customize ["modifyvm", :id, "--cpus", 1]
        v.customize ["modifyvm", :id, "--natdnshostresolver1", "on"]
        v.customize ["modifyvm", :id, "--natdnsproxy1", "on"]

        # see https://github.com/hashicorp/vagrant/issues/7648
        v.customize ['modifyvm', :id, '--cableconnected1', 'on']

        v.customize ["modifyvm", :id, "--rtcuseutc", "on"]
        v.customize ["modifyvm", :id, "--audio", "none"]
        v.customize ["modifyvm", :id, "--paravirtprovider", "kvm"]
      end
     
      # SSH Agent Forwarding
      #
      # Enable agent forwarding on vagrant ssh commands. This allows you to use ssh keys
      # on your host machine inside the guest. See the manual for `ssh-add`.
      config.ssh.forward_agent = true
      
      # SSH Key Insertion
      #
      # This is disabled, we had several contributors who ran into issues.
      # See: https://github.com/Varying-Vagrant-Vagrants/VVV/issues/1551
      config.ssh.insert_key = false

      # View the documentation for the provider you are using for more
      # information on available options.

      # Enable provisioning with a shell script. Additional provisioners such as
      # Puppet, Chef, Ansible, Salt, and Docker are also available. Please see the
      # documentation for more information about their specific syntax and use.
      config.vm.provision "file", source: "wordpress.conf", destination: "/tmp/wordpress.conf"

      config.vm.provision "shell", inline: <<-SHELL
        yum -y install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
        yum -y install http://rpms.remirepo.net/enterprise/remi-release-7.rpm

        yum -y install yum-utils epel-release

        yum -y install nginx

        yum -y install mariadb-server mariadb

        yum-config-manager --enable remi-php72

        yum -y install php php-fpm php-mcrypt php-cli php-gd php-curl php-mysql php-ldap php-zip php-fileinfo

        sed -i -e "s/ default_server//" /etc/nginx/nginx.conf
        sed -i -e "s/;cgi.fix_pathinfo=1/cgi.fix_pathinfo=0/" /etc/php.ini
        sed -i -e "s|listen = 127.0.0.1:9000|listen = /var/run/php-fpm/php-fpm.sock|" /etc/php-fpm.d/www.conf
        sed -i -e "s/;listen.owner = nobody/listen.owner = nginx/" /etc/php-fpm.d/www.conf
        sed -i -e "s/;listen.group = nobody/listen.group = nginx/" /etc/php-fpm.d/www.conf
        sed -i -e "s/SELINUX=enforcing/SELINUX=disabled/" /etc/selinux/config

        mv /tmp/wordpress.conf /etc/nginx/conf.d/wordpress.conf

        systemctl start nginx
        systemctl enable nginx

        systemctl start mariadb
        systemctl enable mariadb

        sudo systemctl start php-fpm
        sudo systemctl enable php-fpm

        setenforce Permissive

        mysql -uroot -e 'CREATE DATABASE wordpress;'
        mysql -uroot -e "GRANT ALL PRIVILEGES ON wordpress.* TO wordpress@localhost IDENTIFIED BY 'password';"

        curl -O https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar
        chmod +x wp-cli.phar
        sudo mv wp-cli.phar /usr/local/bin/wp
      SHELL

      config.vm.provision "shell", privileged: false, inline: <<-SHELL
        cd /var/www/html/wordcamp-bogota.test
        wp core download
        wp config create --dbname=wordpress --dbuser=wordpress --dbpass=password
        wp core install --url=http://192.168.25.4/ --title="WordCamp Bogotá 2018" --admin_user=admin --admin_password=password --admin_email=admin@localhost.test
      SHELL
    end
    ```
1. Crea un archivo `wordpress.conf` dentro de `wordcamp-bogota-2018` con el siguiente contenido:

   ```nginx
    server {
        listen 80 default_server;
        server_name wordcamp-bogota.test;

        root /var/www/html/wordcamp-bogota.test;
        index index.php index.html index.htm;

        location / {
            index index.php index.html;
            try_files $uri $uri/ /index.php$is_args$args;
        }

        charset utf-8;

        location ~ \.php$ {
            try_files $uri =404;
            fastcgi_pass unix:/var/run/php-fpm/php-fpm.sock;
            fastcgi_index index.php;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
            include fastcgi_params;
        }
    }
   ```
1. Abrir una terminal o línea de comandos (Cmd, PowerShell, etc) y ejecutar:

    ```bash
    cd /path/to/wordcamp-bogota-2018 # Reemplazar aquí el path correcto.
    vagrant up
    ```

    La ejecución de este comando pueda tardar varios minutos, debido a que Vagrant primero debe descargar una imagen de CentOS 7 que utilizará como base para crear la máquina virtual.

    Una vez la máquina virtual es creada, Vagrant ejecuta las últimas líneas del archivo `Vagrantfile` que contienen un par de scripts para instalar y configurar Nginx, PHP, MySQL y WordPress.

Cuando el comando del último paso termine de ejecutarse exitosamente, podremos acceder a una nueva instalación de WordPress visitando http://192.168.25.4/. Pueden ingresar al dashboard utilizando las siguientes credenciales:

* Username: admin
* Password: password