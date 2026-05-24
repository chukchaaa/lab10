# Лабораторная работа 10

## Тема
Изучение процесса создания и конфигурирования виртуальной среды разработки с использованием Vagrant.

## Ход выполнения

### 1. Установка Vagrant и VirtualBox

На хост-системе (Windows) установлены:
- **VirtualBox** (последняя версия)
- **Vagrant** (последняя версия)

Проверка установки:

```powershell
vagrant version
Installed Version: 2.4.9
Latest Version: 2.4.9
```
### 2. Создание Vagrantfile
Инициализирован новый проект:

```powershell
vagrant init bento/ubuntu-22.04
```
Создал файл Vagrantfile со следующим содержимым:

```ruby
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
  config.vm.network "public_network", bridge: "Intel(R) Wireless-AC 9560"
  config.vm.synced_folder('shared', '/vagrant', type: 'virtualbox')

  config.vm.provider "virtualbox" do |vb|
    vb.gui = false
    vb.memory = "2048"
    vb.cpus = 2
  end

  config.vm.provision "shell", inline: $script, privileged: true

  config.ssh.extra_args = "-tt"
end
### 3. Запуск виртуальной машины
```powershell
vagrant up
    ...
    default: SSH username: vagrant
    default: SSH auth method: password
    default:
    default: Inserting generated public key within guest...
    default: Removing insecure key from the guest if it's present...
    default: Key inserted! Disconnecting and reconnecting using new SSH key...
==> default: Machine booted and ready!
```
### 4. Проверка статуса
```powershell
vagrant status
Current machine states:

default                   running (virtualbox)
```

### 5. Просмотр проброшенных портов
```powershell
vagrant port

22 (guest) => 2222 (host)
```
### 6. Подключение к виртуальной машине по SSH
```powershell
vagrant ssh
```
Внутри VM выполнены проверки:

```bash
lsb_release -a
No LSB modules are available.
Distributor ID: Ubuntu
Description:    Ubuntu 22.04.5 LTS
Release:        22.04
Codename:       jammy
```
```bash
docker --version
Docker version 29.1.3, build 29.1.3-0ubuntu3~22.04.2
```

### 7. Управление снапшотами
Создание снапшота:

```powershell
vagrant snapshot push
==> default: Snapshotting the machine as 'push_1779663288_3382'...
==> default: Snapshot saved!
```
Просмотр списка снапшотов:

```powershell
vagrant snapshot list
==> default:
push_1779663288_3382
```

### 8. Выключение и восстановление VM
Выключение:

```powershell
vagrant halt
```
Проверка статуса после выключения:

```powershell
vagrant status
Current machine states:

default                   poweroff (virtualbox)
```
Восстановление из снапшота:

```powershell
vagrant snapshot pop
==> default: Restoring the snapshot 'push_1779663288_3382'...
==> default: Deleting the snapshot 'push_1779663288_3382'...
==> default: Snapshot deleted!
==> default: Checking if box 'bento/ubuntu-22.04' version '202510.26.0' is up to date...
==> default: Resuming suspended VM...
==> default: Booting VM...
==> default: Waiting for machine to boot. This may take a few minutes...
    default: SSH address: 127.0.0.1:2222
    default: SSH username: vagrant
    default: SSH auth method: password
==> default: Machine booted and ready!
```
Проверка статуса после восстановления:

```powershell
vagrant status
Current machine states:

default                   running (virtualbox)
```
