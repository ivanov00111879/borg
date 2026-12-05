Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu-26"
  config.vm.boot_timeout = 900

  # Сервер резервного копирования
  config.vm.define "backup" do |backup|
    backup.vm.hostname = "backup"
    backup.vm.network "private_network", ip: "192.168.11.160"

    # Создаем и подключаем второй диск на 2 ГБ
    backup.vm.provider "virtualbox" do |vb|
      vb.name = "otus-backup"
      vb.memory = "1024"
      vb.cpus = 1
      unless File.exist?("./backup_disk.vdi")
        vb.customize ["createmedium", "disk", "--filename", "./backup_disk.vdi", "--size", 2048]
      end
      vb.customize ["storageattach", :id, "--storagectl", "VirtIO Controller", "--port", 1, "--device", 0, "--type", "h>
    end
  end

  # Клиентский сервер
  config.vm.define "client" do |client|
    client.vm.hostname = "client"
    client.vm.network "private_network", ip: "192.168.11.150"
    client.vm.provider "virtualbox" do |vb|
