Vagrant.configure("2") do |config|
  # Define common settings for both VMs
  config.vm.box = "generic/ubuntu2204"  # Ubuntu 22.04, libvirt compatible

  # Control Plane Node
  config.vm.define "cp-node" do |cp|
    cp.vm.hostname = "cp-node"
    cp.vm.network "private_network", type: "static", ip: "192.168.56.10"

    cp.vm.provider :libvirt do |lv|
      lv.memory = 8192       # memory in MB
      lv.cpus = 2
    end

    cp.vm.provision "shell", inline: <<-SHELL
      sudo swapoff -a
      sudo sed -i '/ swap / s/^/#/' /etc/fstab
      sudo systemctl disable --now ufw
      sudo systemctl stop apparmor
      sudo systemctl disable --now apparmor
    SHELL
  end

  # Worker Node
  config.vm.define "worker-node" do |worker|
    worker.vm.hostname = "worker-node"
    worker.vm.network "private_network", type: "static", ip: "192.168.56.11"

    worker.vm.provider :libvirt do |lv|
      lv.memory = 8192
      lv.cpus = 2
    end

    worker.vm.provision "shell", inline: <<-SHELL
      sudo swapoff -a
      sudo sed -i '/ swap / s/^/#/' /etc/fstab
      sudo systemctl disable --now ufw
      sudo systemctl stop apparmor
      sudo systemctl disable --now apparmor
    SHELL
  end
end
