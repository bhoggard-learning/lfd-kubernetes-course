Vagrant.configure("2") do |config|
  # Base box for libvirt (Ubuntu 22.04, maintained)
  config.vm.box = "generic/ubuntu2204"

  # Shared provider configuration for both nodes
  config.vm.provider :libvirt do |lv|
    lv.memory = 8192   # MB
    lv.cpus = 2
  end

  # Shared provisioning script
  provision_script = <<-SHELL
    sudo swapoff -a
    sudo sed -i '/ swap / s/^/#/' /etc/fstab
    sudo systemctl disable --now ufw
    sudo systemctl stop apparmor
    sudo systemctl disable --now apparmor
  SHELL

  # Control Plane Node
  config.vm.define "cp-node" do |cp|
    cp.vm.hostname = "cp-node"
    cp.vm.network "private_network", type: "static", ip: "192.168.56.10"
    cp.vm.provision "shell", inline: provision_script
  end

  # Worker Node
  config.vm.define "worker-node" do |worker|
    worker.vm.hostname = "worker-node"
    worker.vm.network "private_network", type: "static", ip: "192.168.56.11"
    worker.vm.provision "shell", inline: provision_script
  end
end
