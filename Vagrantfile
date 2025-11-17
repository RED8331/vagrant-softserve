# -*- mode: ruby -*-
# vi: set ft=ruby :

# Vagrantfile для навчального проєкту SoftServe.
# Опис: створює віртуальну машину Ubuntu 22.04 з приватною IP-адресою
# і базовими ресурсами (CPU/RAM).

Vagrant.configure("2") do |config|

  # 1. Який образ (box) використовуємо
  config.vm.box = "bento/ubuntu-22.04"

  # 2. Налаштування приватної мережі (private_network)
  # VM буде доступна з хоста за IP 192.168.33.10
  config.vm.network "private_network", ip: "192.168.33.10"

  # 3. Синхронізована папка (synced_folder):
  # Локальна папка проєкту => /vagrant-data в гості
  config.vm.synced_folder ".", "/vagrant-data"

  # 4. Налаштування провайдера VirtualBox
  config.vm.provider "virtualbox" do |vb|
    vb.name   = "softserve-vagrant-ubuntu"
    vb.memory = 2048   # 2 GB RAM
    vb.cpus   = 1      # 1 CPU
  end

  # 5. Проста провізія (provision) — встановлюємо Apache всередині VM
  config.vm.provision "shell", inline: <<-SHELL
    sudo apt-get update -y
    sudo apt-get install -y apache2
    sudo systemctl enable apache2
    sudo systemctl restart apache2
  SHELL
end
