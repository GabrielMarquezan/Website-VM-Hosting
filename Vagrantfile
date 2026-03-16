Vagrant.configure("2") do |config|

  config.vm.box = "eurolinux-vagrant/centos-stream-9"

  config.vm.network "private_network", ip: "192.168.33.10"

  config.vm.network "public_network"

  config.vm.provider "virtualbox" do |vb|
    vb.memory = "1024"
    vb.cpus = "1"
  end
  
  config.vm.provision "shell", inline: <<-SHELL
    sudo -i
    yum install httpd -y
    systemctl start httpd
    systemctl enable httpd
    cd /tmp/
    wget https://www.tooplate.com/zip-templates/2154_split_portfolio.zip
    unzip 2154_split_portfolio.zip
    cd 2154_split_portfolio
    cp -r * /var/www/html
    systemctl restart httpd
    systemctl stop firewalld
    systemctl disable firewalld
  SHELL
end
