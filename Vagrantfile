$script = <<-SCRIPT
sudo apt update
sudo apt install docker.io -y
sudo docker pull ubuntu:22.04
sudo docker create -ti --name fastide ubuntu:22.04 bash
sudo docker cp fastide:/home/developer /home/
sudo useradd developer
sudo usermod -aG sudo developer
echo "developer:developer" | sudo chpasswd
sudo chown -R developer /home/developer
SCRIPT

Vagrant.configure("2") do |config|
  config.vm.boot_timeout = 600
  config.ssh.username = "vagrant"
  config.ssh.password = "vagrant"

  config.vagrant.plugins = ["vagrant-vbguest"]

  config.vm.box = "bento/ubuntu-22.04"
  config.vm.network "public_network"
  config.vm.synced_folder('shared', '/vagrant', type: 'virtualbox')

  config.vm.provider "virtualbox" do |vb|
    vb.gui = false
    vb.memory = "2048"
  end

  config.vm.provision "shell", inline: $script, privileged: true

  config.ssh.extra_args = "-tt"

end